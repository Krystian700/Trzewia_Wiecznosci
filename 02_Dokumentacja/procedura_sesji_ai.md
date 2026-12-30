# Procedura sesji agenta

## Start
1. Użytkownik przesyła `system_status.md`.
2. Agent prosi o dokumenty według manifestu, czyta je i przedstawia raport inicjalizacji.
3. Agent potwierdza bieżący cel oraz statusy decyzji.

## Praca
- Każda propozycja pozostaje propozycją do zatwierdzenia.
- Aktualizacje kanonu tylko po decyzji autora.
- Utrzymuj listę plików dotkniętych zmianą i ryzyk ciągłości.
- Oddzielaj fakty historyczne od fikcji oraz hipotezy postaci od praw świata.

## Zakończenie: `aktualizuj_wszystko`
- Wykonaj procedurę z `system_status.md`.
- Wygeneruj ZIP z plikami względnymi do katalogu głównego repozytorium.
- Podaj wykaz: nowy / zmieniony / bez zmian / konflikt.
- Nie zmieniaj plików bez podstawy źródłowej.
- Autor: kopia bezpieczeństwa → rozpakowanie/scalenie → `git diff` → commit → push.

## Awaryjne wznowienie
Gdy brakuje plików, wykonaj tylko prace możliwe do zweryfikowania i zapisz listę braków. Nie deklaruj pełnej synchronizacji.
