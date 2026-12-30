# Zadanie 4: Usługa pod nadzorem i pod limitem (`kurs-bezpieczna.service`)

- Status: `active (running)`, `enabled` (dowiązanie w `/etc/systemd/system/multi-user.target.wants/kurs-bezpieczna.service`), `Main PID: 4740` (`/bin/sleep 3600`).
- Użytkownik: `kurs-app` (`ps -p 4740 -o pid,user,group,comm,args` -> `4740 kurs-app kurs-app sleep /bin/sleep 3600`).

## Potwierdzenie zabezpieczeń
1. **Dedykowany użytkownik systemowy** (`User=kurs-app`, `Group=kurs-app`)
   - Polecenie: `systemctl show kurs-bezpieczna.service -p User -p Group` oraz `ps -p 4740 -o pid,user,group,comm,args`
   - Wynik: `kurs-app` / `kurs-app`.
2. **Limit pamięci** (`MemoryMax=67108864` / `64M`)
   - Polecenie: `systemctl show kurs-bezpieczna.service -p MemoryMax` oraz `systemctl status kurs-bezpieczna.service`
   - Wynik: `67108864` bajtów (`max: 64M`, bieżące użycie `352K`).
3. **Limit procesora** (`CPUQuota=25%`)
   - Polecenie: `systemctl show kurs-bezpieczna.service -p CPUQuotaPerSecUSec`
   - Wynik: `CPUQuotaPerSecUSec=250ms`.
4. **Własny katalog tymczasowy** (`PrivateTmp=yes`)
   - Polecenie: `systemctl show kurs-bezpieczna.service -p PrivateTmp` oraz `ls -ld /tmp/systemd-private-*-kurs-bezpieczna.service-*`
   - Wynik: `PrivateTmp=yes`, katalog `/tmp/systemd-private-18cbb16748ce458d9fa095f06653b760-kurs-bezpieczna.service-ByrZTI`.
5. **Zakaz podnoszenia uprawnień** (`NoNewPrivileges=yes`)
   - Polecenie: `systemctl show kurs-bezpieczna.service -p NoNewPrivileges` oraz `grep -i NoNewPrivs /proc/4740/status`
   - Wynik: `NoNewPrivileges=yes`, `NoNewPrivs: 1`.
