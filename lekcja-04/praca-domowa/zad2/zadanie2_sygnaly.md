# Zadanie 2: Eksperyment z sygnałami (`kurs-demo.service`)

## 1. `systemctl stop`
- Stan końcowy: `inactive (dead)`
- Logi:
  - `Stopping kurs-demo.service - Usługa demonstracyjna kursu DevOps...`
  - `kurs-demo.service: Deactivated successfully.`
  - `Stopped kurs-demo.service - Usługa demonstracyjna kursu DevOps.`

## 2. `systemctl kill --signal=SIGTERM`
- Stan końcowy: `inactive (dead)` (PID `5782`, `code=killed, signal=TERM`)
- Logi:
  - `kurs-demo.service: Sent signal SIGTERM to main process 5782 (sleep) on client request.`
  - `kurs-demo.service: Deactivated successfully.`

## 3. `systemctl kill --signal=SIGKILL`
- Stan końcowy: `active (running)` (nowy PID `5821`, poprzedni `5806` ubity `status=9/KILL`)
- Logi:
  - `kurs-demo.service: Sent signal SIGKILL to main process 5806 (sleep) on client request.`
  - `kurs-demo.service: Killed unit cgroup '/system.slice/kurs-demo.service' with SIGKILL on client request.`
  - `kurs-demo.service: Main process exited, code=killed, status=9/KILL`
  - `kurs-demo.service: Failed with result 'signal'.`
  - `kurs-demo.service: Scheduled restart job, restart counter is at 1.`
  - `Started kurs-demo.service - Usługa demonstracyjna kursu DevOps.`

## 4. Wyjaśnienie różnicy (`SIGKILL` vs `stop`)
Jednostka ma `Restart=on-failure` oraz `RestartSec=5`. `systemctl stop` to planowe zatrzymanie przez `systemd`, więc po zakończeniu nie uruchamia restartu (`inactive (dead)`). `SIGKILL` kończy proces natychmiastowo z wynikiem `signal` (`9/KILL`), co `systemd` traktuje jako awarię i po odczekaniu `RestartSec` uruchamia usługę ponownie (`active (running)` z nowym PID).
