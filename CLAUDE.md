# CLAUDE.md

**Najpierw przeczytaj kartę projektu** `~/projects/Brain_7224/NEXUS/Vault/Projects/code-sensei/index.md`: po co i dlaczego,
stack, architektura, komendy i główna gałąź, klucz API, pułapki. Czytaj ją przed pracą nad projektem, także gdy zaczyna
ją globalny skill, zamiast zgadywać te fakty z plików (`README.md` bywa błędny). Komendy i główną gałąź bierz z karty i
nie potwierdzaj ich w `requirements.txt`; zajrzyj tam dopiero, gdy komenda zawiedzie, karta czegoś nie podaje albo
zadanie dotyczy tego pliku. Podział: fakty o projekcie są tylko w karcie, zasady pracy agenta tylko w tym pliku;
zmieniony fakt popraw w karcie, nie kopiuj go tutaj.

**Zasady pracy:**

- Nie dodawaj nowych funkcji bez wyraźnej prośby.
- Dodawaj do commita tylko wskazane pliki (`git add <plik>`), nigdy `git add .` ani `git add -A`.
- Nie commituj `.env`, `.venv/` ani zmian w `history.db` i `*.mp3`.
- Nie czytaj `.env`. Nie wyświetlaj treści `history.db` bez prośby.
