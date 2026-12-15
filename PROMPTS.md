# EcoSort – repozytorium promptów

Projekt zaliczeniowy kursu vibecodingu · wersja końcowa 3.0

Poniższy zestaw to chronologiczna, skrócona redakcja poleceń na podstawie rzeczywistych etapów projektu. Nie jest dosłownym eksportem historii rozmów. Poszczególne polecenia opisują wymagania projektowe, a nie poświadczenie wykonania każdego testu.

## Prompt 1. Koncepcja i pierwszy prototyp

Stwórz polskojęzyczną aplikację internetową EcoSort, która pomaga studentom oraz mieszkańcom akademików i bloków w Warszawie poprawnie segregować odpady. Użytkownik wpisuje nazwę odpadu, otrzymuje wskazanie odpowiedniego miejsca odbioru, krótką instrukcję przygotowania odpadu i uzasadnienie. Oprzyj odpowiedzi na oficjalnych zasadach warszawskiej segregacji.

Przygotuj interaktywną scenę 3D z budynkiem mieszkalnym i pięcioma pojemnikami: niebieskim na papier, żółtym na metale i tworzywa sztuczne, zielonym na szkło, brązowym na bioodpady oraz czarnym na odpady zmieszane. W przypadku odpadów specjalnych pokaż odpowiedni punkt odbioru. Umożliwiaj obracanie sceny, podświetlanie pojemników i animowane otwieranie pokryw.

Zaprojektuj zakładki Asystent, Zasady segregacji oraz Moje postępy. Zastosuj jasną, minimalistyczną stylistykę z zielonymi akcentami. Przyznawaj 10 EcoPoints za potwierdzenie segregacji i zapisuj postępy lokalnie. Punkty mają charakter edukacyjny, a potwierdzenia są deklaracją użytkownika.

## Prompt 2. Baza wiedzy o odpadach

Przygotuj uporządkowaną bazę odpadów spotykanych w codziennym życiu. Uwzględnij opakowania po żywności, papier, szkło, kosmetyki, środki czystości, elektroodpady, baterie, leki, tekstylia i odpady przekazywane do PSZOK. Skup się na praktycznych przykładach, takich jak opakowanie po parówkach, karton po mleku, papierek po drożdżówce i opakowanie po serze.

Każdy rekord powinien zawierać stabilny identyfikator, nazwę, synonimy, kategorię, instrukcję przygotowania, uzasadnienie, źródła oraz status pewności klasyfikacji. Przy odpadach niejednoznacznych zastosuj pytania pomocnicze. Jeżeli nie można potwierdzić klasyfikacji, nie zgaduj. Rozróżnij bezpośrednie potwierdzenie w źródłach od wnioskowania na podstawie reguły materiałowej. Korzystaj z oficjalnych źródeł Warszawy i administracji publicznej.

Przygotuj zgodne ze sobą pliki JSON i XLSX oraz mechanizm kontroli integralności danych.

## Prompt 3. Integracja bazy i walidacja

Zintegruj przygotowaną bazę v1.0 z istniejącą aplikacją bez utraty dotychczasowych funkcji. Oczekiwane parametry wydania: 452 rekordy, 744 synonimy, 26 reguł decyzyjnych, 99 wariantów odpowiedzi i 14 identyfikatorów kategorii. Zachowaj blokadę automatycznej klasyfikacji dla 48 rekordów wymagających weryfikacji.

Sprawdź strukturę JSON, unikalność identyfikatorów, zgodność odwołań, obsługę reguł decyzyjnych i rzeczywiste liczby rekordów. Nie zastępuj kompletnej bazy niepełną zawartością. Jeżeli ograniczenia importu uniemożliwiają wczytanie całego załącznika, nie generuj brakujących rekordów. Zachowaj poprzednią działającą wersję i postępy użytkownika. Przygotuj aplikację z bazą osadzoną w HTML, tak aby nie wymagała ręcznego importu przy uruchomieniu.

## Prompt 4. Przebudowa interfejsu i grafiki 3D

Rozwijaj istniejącą aplikację, zamiast tworzyć ją od nowa. Dopracuj hierarchię wizualną, nawigację, wyszukiwarkę, karty wyników i responsywny układ. Zastosuj spokojną, naturalną kolorystykę i czytelną typografię. Najważniejszym elementem ma być szybkie znalezienie właściwego miejsca odbioru.

Rozbuduj scenę osiedla w stylu premium stylized low-poly. Dodaj realistyczniejsze proporcje pojemników, chodniki, roślinność, detale architektoniczne oraz miękkie cienie. Stwórz spójne wizualnie modele PSZOK, apteki, punktu zbiórki baterii, elektroodpadów i tekstyliów. Nie zasłaniaj pojemników dekoracjami. Zachowaj płynne animacje, sterowanie kamerą i widok zastępczy bez WebGL.

Wyświetlaj pełną nazwę „Metale i tworzywa sztuczne”. Usuń niezrozumiałe komunikaty techniczne. Przy pytaniu o papierek po drożdżówce zastąp nienaturalną odpowiedź „Powlekany lub nie wiem” prostszym sformułowaniem, zachowując bezpieczeństwo klasyfikacji.

## Prompt 5. Grywalizacja i EcoQuiz

Rozbuduj istniejący system EcoPoints, zachowując jego edukacyjny charakter. Dodaj pięć poziomów: Początkujący (0 EP), Świadomy mieszkaniec (100 EP), Mistrz segregacji (300 EP), Ekobohater (750 EP) i Legenda recyklingu (1500 EP).

Dodaj system odznak, statystyki, serie aktywnych dni, dzienne wyzwania oraz zakładkę Quizy. Quiz dnia ma zawierać pięć pytań, po 20 EP za poprawną odpowiedź, z wyjaśnieniami i źródłami. Dodatkowe ćwiczenia nie powinny umożliwiać wielokrotnego zdobywania tej samej nagrody. Nie wykorzystuj niepewnych klasyfikacji jako pytań z jednoznaczną odpowiedzią.

Zapisuj postępy lokalnie, blokuj wielokrotne naliczanie punktów za to samo potwierdzenie i zapewnij bezpieczne resetowanie postępów. Nie wprowadzaj mikropłatności, losowych nagród ani fikcyjnych danych o wpływie na środowisko.

## Prompt 6. Rozwijające się osiedle (2.4)

Połącz system poziomów z istniejącą scenerią 3D. Na każdym kolejnym poziomie automatycznie odblokowuj nowe elementy, zachowując wszystkie poprzednie dekoracje:

- Poziom 1: podstawowe osiedle i pięć pojemników.
- Poziom 2: ławki, donice, rabaty i krzewy.
- Poziom 3: stojaki rowerowe, rowery i dodatkowe drzewa.
- Poziom 4: panele fotowoltaiczne, ogród społecznościowy i budki dla ptaków.
- Poziom 5: pergola, zielony fragment dachu i dodatkowa roślinność.

Nie zmieniaj układu pojemników ani modeli specjalistycznych. Nowe elementy nie mogą utrudniać segregacji. Dodaj sekcję „Moje osiedle”, pasek postępu, informację o kolejnej nagrodzie i podgląd pięciu etapów. Podgląd nie może przyznawać punktów ani odblokowywać dekoracji. Respektuj ograniczenie animacji i nie powtarzaj powiadomień o awansie po odświeżeniu strony.

## Prompt 7. Personalizacja i ustawienia (2.4.1)

Usuń przykładowe zapytania pod wyszukiwarką oraz zbędne informacje techniczne. Zastąp publiczny panel importowania bazy panelem ustawień. Nie usuwaj wewnętrznych mechanizmów walidacji.

Dodaj motyw jasny, ciemny i systemowy, trzy kroje czcionki, trzy rozmiary tekstu, ograniczenie animacji oraz możliwość wyłączenia powiadomień o osiągnięciach. Tryb ciemny powinien zachować naturalne odcienie zieleni oraz odpowiedni kontrast. Nie zmieniaj kolorów modeli pojemników.

Zapisuj ustawienia niezależnie od postępów. Dodaj osobne przywracanie ustawień domyślnych i reset postępów wymagający potwierdzenia. Sprawdź przewijanie panelu na telefonie, obsługę klawiaturą i działanie wszystkich zakładek w obu motywach.

## Prompt 8. Audyt merytoryczny (2.5.0)

Przeanalizuj bazę v1.0 oraz wszystkie reguły decyzyjne, instrukcje przygotowania odpadów i pytania quizowe. W pierwszej kolejności sprawdź 48 niepewnych rekordów, następnie pozostałe rekordy. Korzystaj z aktualnych oficjalnych źródeł, w szczególności Segreguj na 5, Warszawa 19115 i gov.pl. Nie deklaruj potwierdzenia bez rzeczywistego dostępu do źródła.

Zwróć szczególną uwagę na opakowania wielomateriałowe, papier zabrudzony, żywność, oleje, chemikalia, leki, baterie i opakowania kaucyjne. Nie dodawaj zbędnych czynności przygotowawczych. Uprość język, zachowując precyzję. Sprawdź, czy każde pytanie quizowe ma jedną uzasadnioną odpowiedź.

Przygotuj raport audytu, tabelę zmian i proponowaną bazę v1.1 w JSON oraz XLSX. Zachowaj oryginalne identyfikatory i archiwalną bazę v1.0. Pozostaw blokady tam, gdzie klasyfikacja jest niepewna. Przed aktywacją przedstaw wyniki kontroli do akceptacji.

## Prompt 9. Inteligentna wyszukiwarka i aktualizacja bazy (2.5.1)

Wdróż zaakceptowaną bazę v1.1 i dostosuj walidator do nowej wersji. Oczekiwane parametry: 452 rekordy, 744 synonimy, 26 reguł, 99 wariantów odpowiedzi oraz 22 rekordy wymagające weryfikacji. Nie wyłączaj zabezpieczeń.

Rozbuduj normalizację zapytań: obsługuj polskie znaki i ich brak, wielkość liter, interpunkcję, typowe odmiany wyrazów, potoczne nazwy i pełne pytania. Zachowaj informacje o materiale, zabrudzeniu i kaucji. Nadaj priorytet dokładnym nazwom i synonimom przed dopasowaniem przybliżonym. Przy literówkach proponuj potwierdzenie, a przy niejednoznacznych zapytaniach zadawaj pytania pomocnicze. Nie klasyfikuj nieznanych odpadów na siłę.

Przetestuj m.in. „kartno po mleku”, „butelka”, „olej”, „świetlówka”, „opakowanie po serze” i „odłamek meteorytu”. Rozwiąż konflikt synonimów świetlówki. Wprowadź poprawki quizów ustalone podczas audytu. Zachowaj dotychczasowe postępy i ustawienia.

Sprawdź wszystkie nazwy, synonimy, osiągalne ścieżki decyzyjne i blokady klasyfikacji oraz dodatkowy zestaw realistycznych zapytań. Raportuj rzeczywiste wyniki testów, rozróżniając poprawne dopasowanie, sugestię, pytanie pomocnicze i odmowę klasyfikacji.

## Prompt 10. Wersja końcowa EcoSort 3.0

Przygotuj istniejącą aplikację do publikacji. Napraw zawijanie napisów „Wyczyść” i „Wybierz”. Usuń techniczne informacje o podstawie klasyfikacji, pozostawiając instrukcje, uzasadnienia, odnośniki i ostrzeżenia. Sprawdź działanie na telefonach oraz w motywie ciemnym. Nie dodawaj nowych funkcji.

Sprawdź zarządzanie zasobami Three.js, błędy konsoli, obsługę braku WebGL, przełączanie zakładek i trwałość zapisu postępów. Zachowaj kompletną bazę, wszystkie modele, quizy, odznaki i ustawienia. Przygotuj pełny i kompaktowy HTML oraz plik index.html do publikacji. Kompaktowa wersja ma zachować integralność danych; rozważ wcześniejszą kompilację JSX i bezstratną kompresję bazy. Przetestuj uruchomienie na statycznym HTTPS i w iframe. Opisz rzeczywiście wykonane testy oraz ograniczenia.

## Prompt 11. Kontrola końcowa i publikacja

Uruchom podgląd końcowej wersji EcoSort 3.0. Sprawdź poprawność ładowania aplikacji, dostępność bibliotek, integralność osadzonej bazy i działanie wszystkich zakładek. Jeżeli wystąpi błąd, zdiagnozuj jego przyczynę na podstawie konsoli JavaScript. Nie usuwaj zabezpieczeń klasyfikacji ani nie zastępuj rzeczywistych danych danymi demonstracyjnymi.

Sprawdź wyszukiwanie odpadów, pytania pomocnicze, animacje pojemników, quizy, EcoPoints, rozwój osiedla i ustawienia wyglądu. Przygotuj aplikację do publikacji w Google Sites. Zachowaj wszystkie funkcjonalności i upewnij się, że strona jest dostępna pod adresem przeznaczonym do udostępnienia.

## Oficjalne źródła wykorzystywane w projekcie

- https://segregujna5.um.warszawa.pl/
- https://warszawa19115.pl/
- https://um.warszawa.pl/
- https://www.gov.pl/web/klimat
- https://eli.gov.pl/eli/DU/2021/906/ogl

[Działająca aplikacja EcoSort](https://sites.google.com/student.uw.edu.pl/ecosort/full-page-embed)
