# PRD v1.0 - AI Content Engine (Local)

## Opis projektu
Lokalna aplikacja webowa dla jednego użytkownika (Content Managera), która działa "na żądanie" (on-demand) – brak harmonogramów i workerów w tle. Użytkownik klika "Fetch Now", aplikacja zbiera trendy, ocenia je i pomaga tworzyć gotowe wpisy.

## Stos technologiczny
- **Frontend/Backend:** TanStack Start (TypeScript + React)
- **Baza danych:** PostgreSQL (Docker)
- **Migracje:** dbmate
- **Synchronizacja danych:** TanStack DB / Electric SQL
- **AI (Scoring):** Claude Haiku (modele Anthropic)
- **AI (Drafting):** Claude Opus
- **Cel końcowy:** Zapisywanie gotowych artykułów jako pliki Markdown bezpośrednio do lokalnego folderu Obsidian (Obsidian Vault).

## Przepływ aplikacji (Workflow)
1. **Fetch:** Pobieranie najnowszych wpisów z Hacker News (Algolia API) na podstawie zdefiniowanych słów kluczowych z ostatnich 24 godzin.
2. **Deduplikacja i Scoring:** Każdy wpis jest sprawdzany pod kątem duplikatów i oceniany od 0 do 10 przez Claude Haiku pod kątem dopasowania do niszy autora.
3. **Triage Dashboard:** Prosta strona główna, gdzie użytkownik widzi listę, oceny i może kliknąć "Keep" (Zostaw) lub "Dismiss" (Odrzuć).
4. **Enrich & Draft:** Dla wybranych wpisów Claude Opus generuje pomysły na posty (LinkedIn, X/Twitter) w stylu autora i zapisuje je jako plik `.md` w Obsidianie.