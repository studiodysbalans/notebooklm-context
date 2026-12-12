# Protokół kontekstu z NotebookLM

Założenia skilla, który daje asystentowi AI pamięć projektu z NotebookLM
bez zapychania okna kontekstu.

## Zasada

Jedno celowane zapytanie na początku sesji. Zero w trakcie. Jedna aktualizacja noty na końcu.

## Notebooki

| Rola | Kiedy odpytywać |
|------|-----------------|
| Roboczy (domyślny) | aktywne projekty, bieżący status |
| Archiwalny / szerszy kontekst | tylko gdy roboczy nie ma odpowiedzi |
| Tematyczny | tylko dla swojego projektu |
| Zawieszony | tylko na wyraźne polecenie użytkownika |

## Start sesji

1. Ustal temat ("Z czym dzisiaj pracujemy?").
2. Wybierz notebook.
3. Zadaj jedno konkretne pytanie, np. "Jaki jest status FAQ na stronie i co zostało?".
   Nie: "Daj mi pełny kontekst".
4. Pracuj z tym, co wróciło.

## Koniec sesji

1. Znajdź istniejącą notę na ten temat.
2. Zaktualizuj ją. Nową twórz tylko dla naprawdę nowego tematu.
3. Trzymaj ją krótką.

## Format noty

```
## STATUS: [aktywny / zawieszony / zamknięty]
[Jedno zdanie, co to jest]

## Kluczowe decyzje
- [decyzja i krótkie dlaczego]

## Pliki
- [ścieżki]

## Następny krok
[jeden konkretny krok]
```

## Czego nie zapisywać

- historii rozmowy
- kodu i snippetów (są w plikach)
- duplikatów istniejących not
- list zmian technicznych (tylko decyzje i status)
