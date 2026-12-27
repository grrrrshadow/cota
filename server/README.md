# Server hry Decouple

Řízení veřejného multiplayer serveru hry. Je tady, protože repo forclaude je soukromé
a server stahuje bez přihlášení.

- `rizeni.txt` – co má server běžet (build, SHA, jméno, viditelnost, limity). Hlídač ho čte každých 5 minut.
- `hra-hlidac`, `hlidac-instaluj.sh` – hlídač (systemd timer na serveru).
- `hra-ovladac`, `ovladac-instaluj.sh` – ovladač serveru za HTTPS s heslem.
- Vydání `server-<číslo>` – hotový linuxový server ke stejnému commitu jako Windows build hráčů
  (workflow Build Linux server ve forclaude).

Nic tajného sem nepatří: repo je veřejné.

Přepnutí serveru na cota (jednou, na serveru jako root):

    curl -fsSL https://raw.githubusercontent.com/grrrrshadow/cota/main/server/hlidac-instaluj.sh | bash
