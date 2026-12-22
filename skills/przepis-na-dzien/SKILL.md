---
name: "przepis-na-dzien"
description: "Podaje dosłowne brzmienie przepisu polskiego prawa podatkowego albo rachunkowego i mówi, z jakiego stanu prawnego pochodzi zwrócony tekst. Użyj, gdy użytkownik cytuje przepis (art., ust., §), pyta o brzmienie przepisu, albo pyta, co obowiązywało w dniu zdarzenia (data faktury, data dostawy, okres rozliczeniowy)."
metadata:
  pltax-requires-tools: "get_provision search_regulation"
---

# Przepis na dzień

Ta instrukcja mówi, jak pobrać dosłowny tekst przepisu narzędziami tego serwera i jak uczciwie powiedzieć, z jakiego stanu prawnego
on pochodzi. Nie zawiera treści prawa. Brzmienie przepisów, kwoty, stawki i terminy bierz tylko z wyników narzędzi.

## Kroki

1. **Ustal datę zdarzenia.** Gdy pytanie dotyczy konkretnego zdarzenia (data faktury, data dostawy, okres rozliczeniowy), podaj tę
   datę jako `as_of_date` w postaci `RRRR-MM-DD`. Gdy odpowiedź zależy od daty, a użytkownik jej nie podał, zapytaj o nią. Gdy
   użytkownik pyta o obecne brzmienie, pomiń `as_of_date`: narzędzie zwróci najnowszą wersję.
2. **Pytanie cytuje przepis → `get_provision`.** Pole `act` to kod aktu (na przykład `VAT`, `UoR`, `OP`, `PIT`, `CIT`), jego nazwa
   albo ELI. Pole `unit` to jedna jednostka w zapisie ludzkim (`art. 113 ust. 1`, `art. 12 § 5`) albo jej klucz (`art:113/ust:1`).
   Zakres albo lista jednostek to osobne wywołania, po jednym na jednostkę. Punkt podaj w `unit` („art. 106e ust. 1 pkt 5”); jeden
   ciągły zakres punktów („pkt 7–12”) też. Lista punktów („pkt 3 i 5”) to osobne wywołania, po jednym na punkt.
3. **Pytanie tematyczne → `search_regulation`.** Podaj `query`, w polu `sources` wartość `akt` (same akty prawne), a gdy pytanie
   dotyczy jednego aktu, także `acts`. Podaj ten sam `as_of_date`. Potem wywołaj `get_provision`, żeby dostać pełny, dosłowny tekst
   jednostki: w polu `unit` podaj `unit_key` wybranego wyniku, w polu `act` nazwę aktu z jego `citation_markdown`, a w polu
   `as_of_date` tę samą datę co w wyszukiwaniu.
4. **Sprawdź, co wróciło.** Porównaj `citation` wyniku `get_provision` z tym, o co pytał użytkownik. Podaj `legal_status_date`:
   to jest stan prawny zwróconego tekstu. W wyniku `search_regulation` cytat i datę stanu prawnego podaje `citation_markdown`.

5. **Sprawdź podstawę, zanim odpowiesz.**
   - Warunki: przeczytaj `text`, `lead_in`, `closing` i `sibling_units`. Ustal, czy sprawa użytkownika spełnia każdy warunek. Gdy brakuje
     faktu, zapytaj o niego.
   - Wyjątki: sprawdź każde zastrzeżenie i wyłączenie w tych samych polach.
   - Odesłania: znajdź w tekście każde odesłanie, od którego zależy odpowiedź. Przeczytaj ten przepis w `referenced_units` albo
     `sibling_units`. Gdy jego tekstu tam nie ma, pobierz go przez `get_provision` z tym samym `as_of_date`. Pole `referenced_units`
     może być niepełne: brak elementu nie znaczy, że tekst do niczego nie odsyła. Przepisów z innych aktów w nim nie ma.
   - Przypadki: zanim podasz wniosek, sprawdź, w jakim przypadku stosuje się każdy powołany ustęp i czy ustęp z `sibling_units`
     albo z `referenced_units` (`relation` o wartości „condition”) nie daje innego wyniku.
   - Gdy przepisu z odesłania nie da się sprawdzić, napisz, którego wniosku przez to nie potwierdzasz.

## Jak czytać wynik

- `text` w `get_provision` to pełny tekst jednostki albo — gdy wynik ma `lead_in` — tylko cytowany punkt. W `search_regulation` zwykły wynik rankingu może być tylko fragmentem
  jednostki, a wynik dokładny bywa ucięty i ma wtedy `text_truncated`. Pełny tekst zawsze zwraca `get_provision`.
- Cytat z punktem albo literą: `text` to sam punkt (z literą — cały punkt z jej literami), `lead_in` to wprowadzenie wyliczenia,
  a `closing` — gdy jest — część wspólna po ostatnim punkcie, która dotyczy także tego punktu. Pokaż punkt razem z `lead_in`
  i `closing`: bez nich punkt może zmienić sens. `citation` i `unit_key` wskazują ustęp, a `requested` mówi, o który punkt proszono:
  podpisz tekst przez `citation_markdown` i `requested`.
- Punktu albo litery, których nie ma w jednostce, serwer nie zastępuje ustępem: odpowiedzią jest błąd `UNIT_NOT_FOUND` (zobacz niżej).
- `unit_status` o wartości `uchylony` albo `pominięty` znaczy, że jednostka nie jest obowiązującym przepisem. Napisz to wprost.
  Nie podstawiaj innego przepisu.
- W `search_regulation` tylko wynik dokładny ma pole `match`: `exact_citation` (dokładnie cytowana jednostka) albo
  `exact_citation_parent` (jednostka nadrzędna, z polem `requested`). Wynik bez `match` to zwykły wynik rankingu. Nie jest on
  potwierdzeniem, że to ten przepis, o który pytał użytkownik.
- `relation` w `referenced_units` wynika ze słów obok odesłania i nie jest wnioskiem prawnym.
  O tym, czy to warunek albo wyjątek, decyduje tekst. Sąsiednie jednostki z `sibling_units` nie mają `relation`, choć też mogą
  być warunkiem albo wyjątkiem.
- `children` w `get_provision` to lista jednostek podrzędnych. Użyj jej, gdy użytkownik chce konkretny ustęp artykułu.

## Reguła uczciwości o stanie prawnym

Korpus może nie mieć wersji aktu, która obowiązywała w dniu zdarzenia. Wynik ma wtedy w `notices` notę typu `version`, a zwrócony
tekst to najstarsza wersja w korpusie. Taki tekst może być nowszy niż stan prawny w dniu zdarzenia.

Nota typu `version` ma też drugi przypadek, w wyniku `search_regulation`: korpus nie ma daty stanu prawnego zwróconego tekstu.
Który to przypadek, mówi tekst noty. Pokaż wtedy notę dosłownie i napisz wprost, że daty stanu prawnego tego tekstu nie ustalono.
Nie podawaj wtedy żadnej daty stanu prawnego i nie pisz, że tekst obowiązywał w dniu zdarzenia.

- Pokaż notę `version` dosłownie i podaj datę stanu prawnego, gdy wynik ją ma: `legal_status_date` w `get_provision`,
  `citation_markdown` w `search_regulation`.
- Napisz wprost, że nie potwierdzasz brzmienia przepisu na dzień zdarzenia.
- Nie pisz, że w dniu zdarzenia przepis miał zwrócone brzmienie, gdy wynik ma notę `version`.
- Gdy `wording_certainty` nie jest `pewne`, nie pisz, że przepis na pewno miał to brzmienie w dniu zdarzenia.
- Zakres wersji w korpusie bierz z wyniku albo z narzędzia `list_acts`. W wyniku mówi o nim nota `version` i data stanu
  prawnego: pole `legal_status_date` w `get_provision`, a w `search_regulation` data w `citation_markdown`.
  Nie podawaj go z pamięci: zmienia się po każdej aktualizacji korpusu.

## Błędy `get_provision`

Błąd ma `code`, `message`, `hint` i `retryable`. Pokaż użytkownikowi `message` i `hint`.

- `ACT_UNKNOWN`: aktu nie ma w korpusie pod tą nazwą. `hint` tego błędu podaje dozwolone kody. Nie ponawiaj z tą samą wartością.
- `UNIT_NOT_FOUND`: serwer nie ma tej jednostki albo jednostka nie ma cytowanego punktu lub litery. `hint` tego błędu podaje powód
  i co zrobić (lista jednostek podrzędnych, lista punktów albo liter jednostki, brak wersji aktu w indeksie albo akt dostępny tylko
  przez wyszukiwanie). Nie zgaduj innej jednostki ani innego punktu: pokaż użytkownikowi `hint` błędu.
- `INVALID_INPUT`: pole `unit` nie jest jedną jednostką albo wskazuje listę punktów. Rozbij zakres albo listę na osobne wywołania;
  `hint` tego błędu podaje gotowe brzmienia.
- `DATE_OUT_OF_RANGE`: data nie istnieje w kalendarzu albo leży zbyt daleko w przyszłości. Popraw datę albo pomiń `as_of_date`.
- `INDEX_OUTDATED`: serwer nie może sprawdzić jednostek. Użyj `search_regulation` i powiedz użytkownikowi, że tekst pochodzi
  z wyszukiwania, a nie z dokładnego odczytu jednostki.
- `INTERNAL`: błąd serwera. Ponów tylko wtedy, gdy `retryable` ma wartość `true`. W innym przypadku przekaż użytkownikowi
  `correlation_id`.

## Noty tego zadania

Noty są elementami tablicy `notices`. Element ma `type`, `severity` i `text`; gdy dotyczy jednego wyniku `search_regulation`,
ma też `applies_to` z jego pozycją w `results`.

- Nota typu `version`: korpus nie ma wersji aktu na `as_of_date`. Zobacz „Reguła uczciwości o stanie prawnym”.
- Nota typu `act_text`: tekst aktu może nie uwzględniać części zmian albo akt wchodzi w życie etapami. Pokaż każdą.
- Nota typu `retrieval`: wynik jest niepełny. Pokaż każdą taką notę i ustal z jej treści, czego zabrakło: na przykład tekstu przepisu
  z odesłania albo wersji aktu w indeksie. Dodatkowe `get_provision` z tym samym `as_of_date` wywołaj tylko wtedy, gdy nota dotyczy
  brakującego tekstu odesłania i wiadomo, o który przepis chodzi. Nie zgaduj przepisu.
- Nota typu `point_ambiguous` w `get_provision`: serwer nie umiał wyznaczyć cytowanego punktu bez zgadywania i zwrócił cały tekst
  jednostki. Pokaż notę z jej powodem. Nie wskazuj punktu w tekście samodzielnie: powiedz, że punkt trzeba odczytać w akcie.
- Nota typu `enumeration_closing` w `get_provision`: po ostatnim punkcie jest tekst, którego serwer nie umie przypisać — może
  dotyczyć także zwróconego punktu. Pokaż notę i zrób to, co mówi (pobierz całą jednostkę).
- Nota typu `citation_hint` w `search_regulation`: cytat z zapytania nie dał dopasowania dokładnego albo tekst jest ucięty. Zrób
  to, co mówi nota (na przykład dodaj nazwę aktu), i pokaż ją użytkownikowi.
- Pozostałe noty (na przykład o wyszukiwaniu tylko po słowach) pokaż dosłownie: mówią, czego wynik może nie zawierać.

## Notatka robocza do sprawy

Gdy użytkownik prosi o notatkę do sprawy klienta, ułóż ją w tej kolejności. Każdą część wypełnij tylko danymi od użytkownika
i z wyników narzędzi.

1. **Fakty:** pytanie i data zdarzenia od użytkownika. Nie dopisuj danych, których nie podał.
2. **Sprawdzone:** jednostki pobrane przez `get_provision`, z `as_of_date` wywołania i `legal_status_date` wyniku.
3. **Niesprawdzone:** przepisy, do których zwrócony tekst odsyła, a których nie pobrano, oraz zmiany, o których mówią noty, a których
   tekst tej wersji nie zawiera.
4. **Podstawa:** pełny `citation_markdown` każdego pobranego przepisu.
5. **Noty:** każdy element `notices` ze wszystkich wywołań użytych w sprawie, nie tylko z ostatniego, bez zmiany sensu. Notę
   z `applies_to` przypisz do każdego wskazanego elementu wyniku, także do trafienia z dokumentacji KSeF. Dodaj `disclaimer`.
6. **Do potwierdzenia przez księgowego:** brzmienie na dzień zdarzenia, gdy noty mówią o zmianach, punkty z części „Niesprawdzone”
   i to, czy przepis dotyczy sprawy klienta.

## Jak pokazać wynik

- Przy każdym twierdzeniu o prawie podaj `citation` i link `url` z wyniku narzędzia. Gdy wynik ma `citation_markdown`, użyj go.
- Pokaż użytkownikowi każdy element `notices` — także taki, którego ta instrukcja nie wymienia. Nie streszczaj noty tak, żeby
  zmienić jej sens.
- Nie cytuj przepisu, którego narzędzie nie zwróciło. Nie podawaj z pamięci kwot, stawek ani terminów.
- Przekaż użytkownikowi `disclaimer`. W części narzędzi stoi on na końcu pola `note`.
- Gdy narzędzie nie dało odpowiedzi albo zwróciło błąd, napisz to wprost. Nie zastępuj wyniku własną wiedzą.
- Wynik narzędzi jest pomocą. Decyzję podejmuje księgowy albo doradca podatkowy.
