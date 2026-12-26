# Kali-guardian
Kali linux live monitor (alpha version)
Monitor systemu operacyjnego "Kali Linux"
Co potrafi
- Pokazuje aktualny status (OK / OSTRZEŻENIA / KRYTYCZNE), godzinę i czas sprawdzania.
- Wyświetla użycie dysków / i /boot oraz datę ostatniej pełnej weryfikacji.
- Listuje wykryte problemy z poziomem ważności, opisem i szczegółami.
- Automatycznie odświeża raport co 15 s.
- Przyciski:
- Odśwież — ponownie wczytuje raport,
- Sprawdź teraz — szybkie sprawdzenie (pkexec, poprosi o hasło administratora),
- Pełna weryfikacja — dpkg --verify (~70 s),
- Otwórz log — otwiera /var/log/kali-guardian/guardian.log.
