---
name: wrap
description: Zamknięcie sesji z zapisem do NotebookLM. Używaj, gdy użytkownik pisze "/wrap", "zamykamy sesję" albo "zapisz ustalenia".
---

# /wrap

Jedna nota, tylko to, co przyda się w następnej sesji.

## Kroki

1. Zbierz z sesji: decyzje z krótkim "dlaczego", ważne pliki, jeden następny krok.
2. Poszukaj w roboczym notebooku noty na ten temat.
3. Pokaż użytkownikowi treść noty i poczekaj na zgodę.
4. Zaktualizuj istniejącą notę. Nową twórz tylko dla nowego tematu.
5. Potwierdź jednym zdaniem, co i gdzie zapisano. Jeśli zapis się nie udał, powiedz to.

## Format noty

```
## STATUS: [aktywny / zawieszony / zamknięty]
[Jedno zdanie, co to jest]

## Kluczowe decyzje
- [decyzja i dlaczego]

## Pliki
- [ścieżki]

## Następny krok
[jeden konkretny krok]
```

## Nie zapisuj

- przebiegu rozmowy
- kodu i snippetów
- haseł, kluczy, danych osobowych
- rzeczy, które już są w notach
