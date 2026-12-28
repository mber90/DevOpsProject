# Rozdzielone dzienniki (stdout vs stderr)

Polecenie testowe: `ls /tmp /tmp/nie_istnieje_xyz`

| Wariant | Polecenie | Co widać na ekranie | Co trafia do pliku |
| :--- | :--- | :--- | :--- |
| 1. Ekran / ekran | `ls /tmp /tmp/nie_istnieje_xyz` | stdout + stderr | brak pliku |
| 2. Plik (stdout) / ekran (stderr) | `ls /tmp /tmp/nie_istnieje_xyz > out-only.txt` | stderr | `out-only.txt`: tylko listing `/tmp` |
| 3. Ekran (stdout) / plik (stderr) | `ls /tmp /tmp/nie_istnieje_xyz 2> err-only.txt` | stdout | `err-only.txt`: tylko błąd dla `/tmp/nie_istnieje_xyz` |
| 4. Wspólny plik | `ls /tmp /tmp/nie_istnieje_xyz &> combined.txt` | nic | `combined.txt`: listing `/tmp` i błąd |

## Po czym poznać, który wariant zadziałał
- **Po zachowaniu terminala:** wariant 4 nie wypisuje nic; warianty 2 i 3 pokazują tylko jeden z dwóch strumieni.
- **Po zawartości plików:** `out-only.txt` zawiera nazwy plików/katalogów, `err-only.txt` zawiera komunikat błędu (`No such file or directory` / `Nie ma takiego pliku ani katalogu`), a `combined.txt` ma oba.
- **Po kodzie wyjścia (`$?`):** `ls` kończy się kodem niezerowym (np. `2`), ponieważ jeden z argumentów nie istnieje — przekierowanie nie zmienia samego faktu błędu polecenia.
