# Zadanie 3: Dziennik na stałe

## Konfiguracja (`/etc/systemd/journald.conf`)
- `20:Storage=persistent`
- `27:SystemMaxUse=300M`
- `35:MaxRetentionSec=30d`

## Zajętość dziennika
- Przed zmianami: `118M`
- Po restarcie: `122.5M`
- Różnica (Δ): `+4.5M`

## Weryfikacja katalogu i bootów
- Katalog `/var/log/journal` istnieje (`drwxr-sr-x+ 3 root systemd-journal 4096 Dec 16 21:25 /var/log/journal`).
- Poprzedni boot (`-1`, `fc1c2f1b9af743f0a1430383f6c49e90`) jest dostępny w `journalctl -b -1`, z wpisami zamknięcia do `Dec 30 19:26:38 UTC ubuntu systemd-journald[6248]: Journal stopped`.
