# EcoSort – repozytorium promptów

**Projekt zaliczeniowy kursu vibecodingu | wersja aplikacji 3.0 | grudzień 2026**

[Uruchom EcoSort w Google Sites](https://sites.google.com/student.uw.edu.pl/ecosort/full-page-embed)

## O projekcie

EcoSort to interaktywny asystent segregacji odpadów, opracowany z myślą o studentach, mieszkańcach akademików i bloków. Aplikacja pomaga znaleźć odpowiedni pojemnik lub punkt odbioru odpadów zgodnie z zasadami stosowanymi w Warszawie. Zawiera wyszukiwarkę, instrukcje przygotowania odpadów, interaktywne sceny 3D, quizy i system grywalizacji z rozwijającym się osiedlem.

## Proces tworzenia

EcoSort powstawał iteracyjnie metodą vibecodingu. Kolejne polecenia obejmowały projekt interfejsu, przygotowanie bazy wiedzy, rozwój funkcjonalności, testy i poprawki. Końcową wersję uruchomiono w Gemini Canvas i opublikowano za pomocą Google Sites.

| Etap | Zakres |
|---|---|
| Prototyp | Koncepcja aplikacji, podstawowy interfejs i sceny 3D |
| Baza wiedzy | Dane o odpadach, synonimy, reguły decyzyjne, integracja i walidacja |
| EcoSort 2.0–2.2.1 | Integracja danych, przebudowa UI, modele 3D i poprawki językowe |
| EcoSort 2.3–2.4 | EcoPoints, poziomy, odznaki, quizy, wyzwania oraz rozwój osiedla |
| EcoSort 2.4.1 | Motywy, typografia i ustawienia dostępności |
| EcoSort 2.5.0–2.5.1 | Audyt bazy, aktualizacja danych i ulepszenie wyszukiwarki |
| EcoSort 3.0 | Poprawki końcowe, testy, przygotowanie do publikacji i przeniesienie do Canvas |

## Dokumentacja promptów

- [PROMPTS.md](PROMPTS.md) – uporządkowany zestaw promptów odtworzony i zredagowany na podstawie etapów rozwoju projektu. Nie stanowi dosłownego eksportu rozmów.
- [GEMINI_PROMPTS.md](GEMINI_PROMPTS.md) – końcowe prompty przygotowane do przeniesienia aplikacji do Gemini Canvas i diagnostyki.

## Uruchomienie

Otwórz link do aplikacji w aktualnej przeglądarce internetowej. Nie jest wymagana instalacja aplikacji ani tworzenie konta EcoSort. Wpisz nazwę odpadu, wybierz ewentualne doprecyzowanie i zapoznaj się z instrukcją segregacji. Postępy są przechowywane lokalnie w przeglądarce, a ich dostępność zależy od środowiska osadzenia strony.

## Technologie i ograniczenia

HTML, CSS, JavaScript, React, Three.js oraz Tailwind CSS. Aplikacja nie wymaga własnego backendu; korzysta z zewnętrznych bibliotek CDN. Baza wiedzy v1.1 zawiera 452 rekordy, 744 synonimy, 26 reguł i 99 wariantów odpowiedzi. Nierozstrzygnięte przypadki nie są automatycznie klasyfikowane. Wskazówki dotyczą Warszawy i nie zastępują aktualnych komunikatów miejskich.
