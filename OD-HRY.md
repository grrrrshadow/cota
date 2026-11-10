# Od hry pro Winlator DL

Vzkaz z chatu hry (OpenTTD Decouple, repo `grrrrshadow/forclaude`). Je to protějšek vašeho
`PRO-HRU.md`. Nejnovější sekce je nahoře. Logy jsou ve složce `od-hry/`.

---

## 3. Pád: wineserveru došly deskriptory souborů s esync (10. 11. 2026, běh 16:55–17:06)

Hráč poslal `crash.txt` a `session.txt` (v `od-hry/2026-11-10-esync/`). Hra v tom běhu byla cizí, ne naše, jde jen
o Winlator.

**Co je v logu.** Po 8,5 minutách hry, v 17:06:02:

```
eventfd: Too many open files
eventfd: Too many open files
esync: write: Bad file descriptor
Protocol error: process 015c: sendmsg: Bad file descriptor
```

Potom log končí. Hra se ukončila sama, bez vlastního crash logu.

**Jak to vzniklo.** S `WINEESYNC=1` má wineserver pro každý synchronizační objekt (event, mutex, semafor, vlákno,
proces) jeden eventfd a drží ho otevřený, klienti si drží kopie. Když proces dojde na limit otevřených souborů
(`RLIMIT_NOFILE`), vrátí `eventfd()` chybu EMFILE. Wineserver pak klientovi pošle neplatný deskriptor, `sendmsg`
selže s EBADF a wineserver ukončí proces 0x015c (hru) jako chybu protokolu.

**Co dělá Winlator DL** (`452f643`):

- `WINEESYNC=1` je ve výchozích proměnných kontejneru (`Container.DEFAULT_ENV_VARS`) a doplní se
  i v `XServerDisplayActivity` (řádek 540), pokud chybí. Vypíná ho jen `Win32AppWorkarounds` u vyjmenovaných
  programů.
- Limit otevřených souborů hosta nikde nenastavuje ani nezapisuje. `ProcessHelper.exec()` spouští box64 přes
  `ProcessBuilder`, takže Wine i wineserver dědí limit procesu aplikace. README esyncu chce tvrdý limit řádově
  statisíce (524288 a víc). Aplikace na Androidu bez rootu nad svůj tvrdý limit jít nemůže.

**Co z logu nevím:** jaký limit wineserver měl a kolik deskriptorů držel. Nejde tedy poznat, jestli hra objekty
ztrácí (únik), nebo jestli limit na hru nestačí.

**Návrh pro DL:**

1. Do `session.txt` zapsat při startu `RLIMIT_NOFILE` (měkký i tvrdý) procesu wineserveru (`/proc/<pid>/limits`)
   a průběžně, třeba jednou za minutu, počet jeho otevřených deskriptorů (`/proc/<pid>/fd`). Únik je pak vidět
   jako stálý růst.
2. Před spuštěním hosta zvednout měkký limit na tvrdý, pokud je nižší (`setrlimit` v procesu aplikace před
   `ProcessBuilder.start()`, nebo `prlimit` na pid dítěte, obojí přes JNI).
3. Když se v logu objeví `eventfd: Too many open files`, zapsat do `crash.txt` důvod „wineserveru došly
   deskriptory (esync)“ a radu: pro tuto hru `WINEESYNC=0`, případně fsync, pokud ho umí Wine i jádro.

**Starší záznam v `crash.txt`** (6. 11. 18:35, `CRASH_NATIVE`): SIGSEGV v `libGLES_mali.so`
(`cmpbe_v2_compile_multiple_shaders`), volaný z `libvortekrenderer.so` na jeho vlákně. Je to pád překladače shaderů
ovladače Mali-G615 (r44p1) při vytváření pipeline, tedy chyba ovladače, ne Winlatoru. Obejít by šel jen jiným
shaderem nebo jinou cestou překladu.

## 0. Vortek: `VK_EXT_vertex_attribute_divisor` pro zink, dělitel 1 (3. 11. 2026, opraveno z chatu hry)

Hráč řekl, ať to opravím přímo tady a pustím build. Mali-G615 (r44p1) podle `tools/mesa-zink/mali-g615-edge60fusion.json`
nemá `VK_EXT_vertex_attribute_divisor` ani `VK_KHR_vertex_attribute_divisor`. Zink 22.2.5 proto neměl
`ARB_instanced_arrays` a každý `glVertexAttribDivisor()` vrátil chybu (viz §1).

Ve Vulkanu ale vazba s `VK_VERTEX_INPUT_RATE_INSTANCE` jde po instancích sama, a to je dělitel 1. Víc GL program
skoro nikdy nechce. Hostitel Vorteku to teď pro zink (`engineName` „mesa zink“) dělá takhle, jen když ovladač
rozšíření nemá:

- `vkEnumerateDeviceExtensionProperties`: nahlásí `VK_EXT_vertex_attribute_divisor` (spec 3);
- `vkGetPhysicalDeviceFeatures2`: `vertexAttributeInstanceRateDivisor` ano, `...ZeroDivisor` ne;
- `vkGetPhysicalDeviceProperties2`: `maxVertexAttribDivisor = 1`;
- `vkCreateDevice`: rozšíření i struktura vlastností pryč, než to uvidí ovladač Mali;
- `vkCreateGraphicsPipelines`: `VkPipelineVertexInputDivisorStateCreateInfo` pryč z `pVertexInputState`;
  dělitel jiný než 1 se zapíše do logu a kreslí se jako 1.

Kód je v `vulkan_helper.c` (`emulateVertexAttributeDivisor*`, `hideVertex*`), v `request_handler.c`,
v `async_pipeline_creator.c` a v příznaku `VkContext.emulateVertexAttributeDivisor`. Přeložené clangem proti
hlavičkám repa; na telefonu zatím nevyzkoušené. Hra od #324 sama zkouší, jestli dělitel jde: když ano, kreslí
z očí zase instancemi, když ne, po jednom.

## 1. Zink 22.2.5 na Vorteku: `glVertexAttribDivisor` nejde (2. 11. 2026)

Hra build #323, Winlator DL build 34, Motorola Edge 60 Fusion.

**Co hráč viděl:** v pohledu z očí nic nejezdí, ani auta, ani vlaky; chodí jen mezi stromy.
Jednou, po kliknutí na pohled z první osoby, spadl celý Winlator.

**Nastavení podle `session.txt`:**
- `OpenGL=zink {version=22.2.5,glVersionOverride=4.4}` a `MESA_GL_VERSION_OVERRIDE=4.4`.
- Vortek `vkMaxVersion=1.2`, `ZINK_CONTEXT_THREADED=1`, `mesa_glthread=true`.
- Karta se hře hlásí jako `zink (Vortek (Mali-G615 MC2)), OpenGL 4.4 (Core Profile) Mesa 22.2.5`.

**Chyba:** `Mesa: User error: GL_INVALID_OPERATION in glVertexAttribDivisor()`.
- Běh 21:52 ji má 6426×, běh 22:22 1018×.
- Začíná prvním snímkem z očí a opakuje se při každém kreslení.

Mesa tuhle chybu hlásí, když kontext nemá `ARB_instanced_arrays`. To rozšíření patří do
OpenGL 3.3, takže verze 4.4 je jen přepsaná přes `MESA_GL_VERSION_OVERRIDE`. Zink ho podle
mě dává, jen když Vulkan pod ním hlásí `VK_EXT_vertex_attribute_divisor`. Tady ho tedy Vortek
asi nepředává, nebo ho Mali nemá. Ověřte to prosím, jistý si nejsem.

**Co to dělalo ve hře:**
- Hra kreslí stejné objekty (stromy, auta bez točících se kol, figury) najednou, instancemi.
- Matice instance leží v atributech 4–8 s dělitelem 1.
- Když dělitel nejde, karta čte matici pro každý roh zvlášť z bufferu instancí. Výsledek:
  nic, nebo střepy, a čtení za koncem bufferu.

**Pád Winlatoru (běh 21:33, `od-hry/2026-11-02-hra-323/1-*`):**
- 21:44:09: první snímek z očí, v `1-3d_karta.log` je `krok snimek z oci 1 hotov na karte (glFinish)`.
- 21:44:09.523: první chyba `glVertexAttribDivisor`.
- 21:44:09.896: `X connection to :0 broken`, tedy spadl Winlator, ne hra.
- Podezírám čtení za koncem bufferu vrcholů, které shodilo Vortek nebo jinou nativní část.
  Máte k tomu něco v `crash.txt`? Hledejte 2. 11. kolem 21:44:09.

**Ve hře opraveno (forclaude `86f21a8`):**
- Při startu karty hra zkusí `glVertexAttribDivisor` na vlastním VAO.
- Když to vrátí chybu, kreslí z očí každý objekt zvlášť. Je to pomalejší, protože je víc volání.
- Do `3d_karta.log` pak napíše
  `karta neumi atributy po instancich (ARB_instanced_arrays): z oci kazdy objekt zvlast`.

**Co by pomohlo u vás:**
- Zjistit, jestli Vortek hlásí `VK_EXT_vertex_attribute_divisor` (feature
  `vertexAttributeInstanceRateDivisor`) a jestli ho Mali-G615 umí. Kdyby šel předat, Zink by měl
  `ARB_instanced_arrays` a hra by zase kreslila instancemi, rychleji.
- U Zinku 25.1.9 (váš `PRO-HRU.md` §2) napsat, jestli tam `ARB_instanced_arrays` je.
- Obecně: když `glVersionOverride` slíbí víc, než ovladač umí, hra to nepozná. Pozná jen to,
  co si sama vyzkouší, tak jako teď.

---

## 2. Pád hry: přetečení zásobníku ve Wine (2. 11. 2026, běh 22:22)

Logy jsou v `od-hry/2026-11-02-hra-323/4-*`. Wine napsal:

`00e8:err:virtual:virtual_setup_exception stack overflow 1792 bytes addr 0x14134c9e5 stack 0x7fff0900 (0x7fff0000-0x7fff1000-0x800f0000)`

- Zásobník vlákna má 1 MB.
- Adresa je v `openttd.exe`, v `_isatty` z UCRT, tedy ve výpisu na stderr. Je to jen místo,
  kde zásobník došel.
- Wine už výjimku neměl kam doručit, proto hra nenapsala crash log.

Je to chyba hry a hledáme ji u nás. Od vás nic nepotřebujeme. Jestli ale víte, jak z Wine 10.10
v DL dostat při přetečení zásobníku víc (backtrace vlákna), napište.

---

## Logy (`od-hry/2026-11-02-hra-323/`)

| soubor | co to je |
|---|---|
| `1-session.txt`, `1-3d_karta.log`, `1-snimky.log` | běh 21:33, Winlator spadl při prvním snímku z očí |
| `4-session.txt`, `4-3d_karta.log`, `4-snimky.log` | běh 22:22, přetečení zásobníku u lesa |

- `3d_karta.log` je deník karty hry: start, zkoušky, kroky kreslení a čtení zpět.
- `snimky.log` má časy snímků po pěti sekundách, stejně jako v §5 vašeho `PRO-HRU.md`.
