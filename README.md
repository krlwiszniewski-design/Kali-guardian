# Kali Guardian

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Rolling-557C94?logo=kalilinux&logoColor=white)](https://www.kali.org/)

**Kali Guardian** to lekki, otwarty monitor systemu dla Kali Linux. Działa w tle (systemd timer), regularnie sprawdza stan systemu i zapisuje przejrzysty raport JSON oraz dziennik. W repozytorium znajduje się również prosty interfejs graficzny GTK3.

> **Status:** alpha — projekt jest we wczesnej fazie rozwoju. Testuj i zgłaszaj problemy.

![Zrzut ekranu Kali Guardian](Screenshot_2026-12-26_13_02_31.png)

## Co sprawdza?

- istnienie krytycznych ścieżek, plików i katalogów systemowych,
- obecność obrazu jądra i initrd (`/boot/vmlinuz-*`, `/boot/initrd.img-*`),
- bezpieczne uprawnienia `/etc/shadow` i `/etc/gshadow`,
- zajętość miejsca oraz inode dla `/` i `/boot`,
- spójność bazy pakietów (`dpkg --audit`),
- nieaktywne lub błędne jednostki systemd (`systemctl --failed`),
- błędy w dzienniku systemd z ostatnich 24 godzin (z konfigurowalnym filtrem znanych szumów),
- **dzienną głęboką weryfikację integralności pakietów** (`dpkg --verify`, z limitem czasu).

## Interfejs graficzny

- status (`WSZYSTKO OK` / `OSTRZEŻENIA` / `KRYTYCZNE`) oraz czas ostatniego i pełnego sprawdzenia,
- paski zajętości dysku `/` i `/boot` (miejsce i inode),
- lista wykrytych problemów wraz z detalami,
- przyciski **Odśwież**, **Sprawdź teraz**, **Pełna weryfikacja**, **Otwórz log**,
- automatyczne odświeżanie co 15 sekund.

## Instalacja

Wymagania: Kali Linux z systemd, Python 3 z biblioteką standardową; dla GUI dodatkowo `python3-gi` i `gir1.2-gtk-3.0`.

```bash
sudo install -m 755 kali-guard/kali-guardian /usr/local/sbin/kali-guardian
sudo install -m 755 kali-guard/kali-guardian-gui /usr/local/bin/kali-guardian-gui

sudo install -d -m 755 /etc/kali-guardian /var/lib/kali-guardian /var/log/kali-guardian
sudo install -m 644 kali-guard/config.json /etc/kali-guardian/config.json

sudo install -m 644 kali-guard/kali-guardian.service /etc/systemd/system/kali-guardian.service
sudo install -m 644 kali-guard/kali-guardian.timer /etc/systemd/system/kali-guardian.timer

sudo install -m 644 kali-guard/kali-guardian.desktop /usr/share/applications/kali-guardian.desktop
sudo install -m 644 kali-guard/kali-guardian.svg /usr/share/icons/hicolor/scalable/apps/kali-guardian.svg

sudo systemctl daemon-reload
sudo systemctl enable --now kali-guardian.timer
```

Sprawdzenie ręczne:

```bash
sudo kali-guardian check --verbose
sudo kali-guardian check --full --verbose
sudo kali-guardian status --verbose
```

Timer domyślnie uruchamia szybkie sprawdzenie co 15 minut; pełny `dpkg --verify` wykonuje się raz na 24 h (pierwszy przebieg może potrwać ok. 70 s).

## Pliki i ścieżki

| Ścieżka | Przeznaczenie |
|---|---|
| `/usr/local/sbin/kali-guardian` | program monitorujący |
| `/usr/local/bin/kali-guardian-gui` | interfejs GTK3 |
| `/etc/kali-guardian/config.json` | konfiguracja |
| `/var/lib/kali-guardian/last-report.json` | ostatni raport (JSON) |
| `/var/lib/kali-guardian/state.json` | stan i alerty |
| `/var/log/kali-guardian/guardian.log` | dziennik |
| `/etc/systemd/system/kali-guardian.{service,timer}` | jednostki systemd |

## Konfiguracja

Wszystkie ustawienia znajdują się w `/etc/kali-guardian/config.json` — progi dysku i inode, lista ścieżek krytycznych, filtry dziennika oraz parametry głębokiej weryfikacji `dpkg`.

Po zmianie konfiguracji nie trzeba restartować timera — następne sprawdzenie użyje nowych ustawień.

## Bezpieczeństwo i prywatność

Kali Guardian nie wysyła danych na zewnątrz. Raporty i logi pozostają lokalnie; program nie modyfikuje plików systemowych, a jedynie je sprawdza i zapisuje własny stan w `/var/lib/kali-guardian` oraz `/var/log/kali-guardian`.

## English summary

**Kali Guardian** is a lightweight, open-source system and security monitor for Kali Linux. It runs periodically via a systemd timer, checks critical paths, kernel/initrd presence, permissions, disk and inode usage, package database health, failed units and recent journal errors, and performs a daily `dpkg --verify` integrity check. A simple GTK3 desktop interface is included.

## Licencja

Projekt udostępniany na licencji [MIT](LICENSE).
