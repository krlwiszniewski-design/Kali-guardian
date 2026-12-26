# Kali Guardian — pełna kopia

Program monitorujący w tle system Kali Linux: brakujące pliki i katalogi
systemowe, uprawnienia wrażliwych plików, zajętość dysku/inodów, błędy
`dpkg --audit`, nieudane jednostki systemd, błędy w journalu (priorytet <= 3)
oraz dzienna głęboka weryfikacja pakietów `dpkg --verify`.

## Zawartość

- `kali-guardian` — główny program w Pythonie 3 (tylko biblioteka standardowa)
- `config.json` — konfiguracja (ścieżki, progi, wyrażenia ignorowane)
- `kali-guardian.service` — jednostka systemd typu oneshot
- `kali-guardian.timer` — timer uruchamiający sprawdzanie co 15 minut
- `examples/last-report.json` — przykładowy raport z ostatniego sprawdzenia
- `examples/state.json` — przykładowy stan (alerty, terminy)
- `examples/guardian.log` — przykładowy log

## Ścieżki w zainstalowanym systemie

| Element | Ścieżka |
|---|---|
| Program | `/usr/local/sbin/kali-guardian` |
| Konfiguracja | `/etc/kali-guardian/config.json` |
| Stan i raport | `/var/lib/kali-guardian/{state.json,last-report.json}` |
| Log | `/var/log/kali-guardian/guardian.log` |
| Usługa / timer | `/etc/systemd/system/kali-guardian.{service,timer}` |

## Użycie

```sh
/usr/local/sbin/kali-guardian check --verbose   # szybkie sprawdzenie
/usr/local/sbin/kali-guardian check --full      # wymuś dpkg --verify (~69 s)
/usr/local/sbin/kali-guardian status --verbose  # ostatni raport
/usr/local/sbin/kali-guardian check --json      # wynik w JSON
systemctl status kali-guardian.timer
systemctl list-timers kali-guardian.timer
journalctl -u kali-guardian.service
```

## Instalacja kopii na innym systemie Kali

```sh
sudo install -m 755 kali-guardian /usr/local/sbin/kali-guardian
sudo install -d -m 755 /etc/kali-guardian /var/lib/kali-guardian /var/log/kali-guardian
sudo install -m 644 config.json /etc/kali-guardian/config.json
sudo install -m 644 kali-guardian.service kali-guardian.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kali-guardian.timer
```

## Konfiguracja

- `deep_check.ignore_regex` — wzorce linii `dpkg --verify`, które mają być
  pomijane (domyślnie m.in. świadomie usunięty `/etc/cron.d/sysstat`).
- `journal.ignore_regex` — znane, nieszkodliwe komunikaty PAM/keyring/obexd.
- Progi dysku: ostrzeżenie 85%, krytyczny 92% (inody: 90%/95%).
- `deep_check.interval_hours` — częstotliwość głębokiej weryfikacji pakietów.

## Interfejs graficzny (Kali Guardian GUI)

- Uruchomienie: skrót **Kali Guardian** na pulpicie, wpis w menu aplikacji lub polecenie `kali-guardian-gui`.
- Okno pokazuje status (`WSZYSTKO OK` / `OSTRZEŻENIA` / `KRYTYCZNE`), czas ostatniego sprawdzenia, użycie dysków (`/` i `/boot`), stan głębokiej weryfikacji `dpkg` oraz listę wykrytych problemów z detalami.
- Przyciski:
  - **Odśwież** – ponownie wczytuje `/var/lib/kali-guardian/last-report.json` (okno samo odświeża się też co 15 s).
  - **Sprawdź teraz** – uruchamia szybkie sprawdzenie przez `pkexec` (system poprosi o hasło administratora).
  - **Pełna weryfikacja** – uruchamia `kali-guardian check --full` przez `pkexec` (może potrwać ok. minutę).
  - **Otwórz log** – otwiera `/var/log/kali-guardian/guardian.log`.
- Pliki źródłowe GUI: `/usr/local/bin/kali-guardian-gui`, `/usr/share/applications/kali-guardian.desktop`, `/usr/share/icons/hicolor/scalable/apps/kali-guardian.svg`.
