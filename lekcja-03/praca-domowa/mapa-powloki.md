# Mapa mojej powłoki

| Polecenie | Typ / poziom hierarchii | Ścieżka / definicja | Pakiet (Ubuntu) |
| :--- | :--- | :--- | :--- |
| `cd` | Polecenie wbudowane (`builtin`) | wbudowane w `bash` (`which` nic nie zwraca) | brak (część powłoki `bash`) |
| `ls` | Alias (odwołujący się do pliku w `$PATH`) | `ls='ls --color=auto'` → `/usr/bin/ls` | `coreutils` |
| `pwd` | Polecenie wbudowane (`builtin`) | wbudowane w `bash` (istnieje też `/usr/bin/pwd`) | brak dla `builtin` (binarka: `coreutils`) |
| `mkdir` | Plik w `$PATH` | `/usr/bin/mkdir` | `coreutils` |
| `mv` | Plik w `$PATH` | `/usr/bin/mv` | `coreutils` |
