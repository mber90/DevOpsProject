# Karta usług serwera (Zadanie 1)

| Usługa i rola | Autostart | `Restart=` | Pamięć | Cel (target) |
| :--- | :--- | :--- | :--- | :--- |
| `cron.service` – harmonogram cyklicznych zadań w tle | `enabled` | `on-failure` | ~0,52 MiB (`540672` B) | `multi-user.target` (`WantedBy=multi-user.target`) |
| `chrony.service` – klient/serwer synchronizacji czasu NTP | `enabled` | `no` | ~3,74 MiB (`3923968` B) | `multi-user.target` (`WantedBy=multi-user.target`) |
| `NetworkManager.service` – zarządzanie interfejsami i połączeniami sieciowymi | `enabled` | `on-failure` | ~15,51 MiB (`16265216` B) | `multi-user.target` (`WantedBy=multi-user.target`; dodatkowo wymagane przez `NetworkManager-wait-online.service`) |
| `systemd-journald.service` – zbieranie i indeksowanie logów systemowych | `static` | `always` | ~27,19 MiB (`28508160` B) | `sysinit.target`, `systemd-journal-flush.service`, `initrd-switch-root.target` (`WantedBy=...`) |
| `rsyslog.service` – klasyczny demon logowania systemowego | `enabled` | `on-failure` | ~3,36 MiB (`3518464` B) | `multi-user.target` (`WantedBy=multi-user.target`) |

## Dyrektywy `[Unit]` z `systemctl cat`

### `cron.service`
- `Description=Regular background program processing daemon`
- `Documentation=man:cron(8)`
- `After=remote-fs.target nss-user-lookup.target`

### `chrony.service`
- `Description=chrony, an NTP client/server`
- `Documentation=man:chronyd(8) man:chronyc(1) man:chrony.conf(5)`
- `Conflicts=openntpd.service ntp.service ntpsec.service`
- `ConditionVirtualization=|!container`
- `ConditionVirtualization=|wsl`
