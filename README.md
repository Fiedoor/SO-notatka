## Fork()

- Bez warunku fork() - tworzy proces potomny z każdego działającego procesu
- z warunkiem np: `if (fork()==0) fork()` tworzy procesy potomne od prcesów które spełnią dany warunek

**Wartości zwracane:**

- 0 w procesie potomnym
- pid procesu potomnego w procesie macierzystym
- -1 dla błędu utworzenia procesu potomnego

**Przykład użycia:**

`if(fork()!=0): fork() lub fork()>0` - tworzy proces potomny tylko dla procesu macierzystego

`if(fork()==0):fork()` - tworzy proces potomny dla każdego procesu poza PM

**pause()** - pauzuje proces, nie są z niego potem tworzone procesy potomne

**execip()** - proces zmienia się w program podany w argumencie i _Odpina_ się od całej reszty, nie wykonuje pozostałego kodu

### Porównanie procesów: UNIX (fork) vs Windows (CreateProcess)

| Cecha                    | UNIX / Linux (`fork`)                                                                                                                       | Windows (`CreateProcess`)                                                                                              |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------- |
| **Model powstawania**    | **Klonowanie:** Proces potomny jest niemal identyczną kopią rodzica (ten sam kod, dane, otwarte pliki).                                     | **Nowy byt:** Proces startuje "od zera". Trzeba mu wskazać plik `.exe`, który ma zostać uruchomiony.                   |
| **Dziedziczenie danych** | **Kopiowanie przy zapisie (CoW):** Potomek widzi zmienne rodzica z momentu podziału (stan pamięci jest współdzielony do czasu modyfikacji). | **Brak bezpośredniego dziedziczenia:** Nowy proces ma własną, czystą przestrzeń adresową; nie widzi zmiennych rodzica. |
| **Priorytety**           | **Im niższa wartość, tym wyższy priorytet** (skala _nice_: od -20 do 19).                                                                   | **Im wyższa wartość, tym wyższy priorytet** (klasy od _Idle_ do _Realtime_ / wartości 0-31).                           |
| **Główna funkcja**       | `fork()`                                                                                                                                    | `CreateProcess()`                                                                                                      |
| **Efektywność**          | **Bardzo szybki:** Dzięki mechanizmowi klonowania tylko zmienianych danych (Copy-on-Write).                                                 | **Relatywnie wolniejszy:** Wymaga stworzenia wszystkich struktur od zera i załadowania pliku z dysku.                  |

## Algorytmy przydziału taktów procesora

**Wywłaszaczenie** - przerwanie wykonywania prcesu na rzecz wykonania procesu o wyższym priorytecie

- ### SJF (Shortest Job First)

  Procesy są ustawiane w kolejce według taktów potrzebnych do całkowitego wykonania, począwszy od procesu który potrzebuje ich najmniej. Proces wykonuje się do końca.

  **Możliwe jest nieskończone blokowanie**

- ### RR (Round Robin) / Rotacyjny

  Każdy proces dostaje równą ilość taktów niezależenie od tego czy skończy się w jednym cyklu czy nie. Gdy zmiena się ilość procesów czas jest rozdzielany jeszcze raz.

  _Jeśli proces zakończy się w mniej taktów niż ma przydzielone to jego czas się skraca i zaczyna się następny proces (procesor nie czeka bez sensu)_

- ### Priorytetowy

  Procesy wykonują od największego do najmniejszego priorytetu.

  Może wystąpić w wersji z wywłaszczeniem lub bez. **Może wystąpić nieskończone blokowanie**

- ### SRTF (Shortest Remaining Time First) - SJF z wywłaszczeniem

  Procesy są ustawiane w kolejce na podstawie ilości taktów potrzebnej do zakończenia procesu.

  Po wywłaszczeniu proces trafia do kolejki na podstawie reszty taktów które zostały do jego zakończenia.

> _W przypadku gdy 2 algorytmy mają ten sam priorytet/czas wykonania najpierw kończymy ten który rozpoczął się jako pierwszy(tak, wszystko sprowadza się do FIFO)_

## Algorytmy zarządzania pamięcią RAM

- ### Optymalny (magiczna kula)

  Jeśli ramka jest pełna zapisujemy nową stronę w miejsce strony która nie będzie używana najdłużej.

  _Niemożliwy do implementacji bo wymaga znajomości zapotrzebowania na dane w przyszłości_

- ### LRU (Least Recently Used)
  Nową stronę zapisujemy w miejsce strony najdłużej nieużywanej.
- ### LFU (Least Frequently Used)
  Każda strona w pamięci ma swój licznik(początkowo 0):
  - Licznik zwiększamy gdy następuje odwołanie do strony już obecnej w ramce (po usunięciu licznik się resetuje)
  - Jeśli musimy zastąpić którąś stronę zastępujemy tą która ma **najmniejszy** licznik
- ### MFU (Most Frequently Used)
  Każda strona w pamięci ma swój licznik(początkowo 0):
  - Licznik zwiększamy gdy następuje odwołanie do strony już obecnej w ramce (po usunięciu licznik się resetuje)
  - Jeśli musimy zastąpić którąś stronę zastępujemy tą która ma **największy** licznik
- ### FIFO/FCFS (First In First Out / First Come First Served)
  KAŻDY WIE CZYM JEST FIFO
- ### Algorytm Drugiej Szansy
  - Każda strona wpisana w ramkę zaczyna z wartością 1 (immunitetem).
  - Jeśli musimy którąś zastąpić przechodzimy od góry po ramce (lub zaczynamy od miejsca w którym ostatnio zastąpiliśmy stronę):
    - jeśli strona ma 1 zmieniamy to na 0 (zdejmujemy immunitet)
    - jeśli strona ma 0 zapisujemy nową na jej miejsce

### Czym jest LBS:

LBS (Liczba Błędów Strony) to ilość odwołań do strony której nie ma w ramce, innymi słowy wczytywanie strony do ramki/podmiana strony w ramce na inną

## Informacje o systemie plików

- Wzór na efektywny czas dostępu

  > ECD = (1-p) \* czas_dostępu_do_pamięci + czas_wymiany_strony \* p

  p - prawdopodobieństwo wystąpienia błędu strony (tego że zasobu nie ma w pamięci)

- Co jest w węźle w UNIX:
  - Prawa dostępu
  - rozmiar pliku
  - wskaźnik do bloków dyskowych na których jest zapisany plik
  - typ pliku
  - Uprawnienia
  - data ostatniego odczytu/zapisu
- Plik rozrzedzony - plik w którym zamiast ciągów zer informacja o nich jest zapisana w metadanych co zmniejsza jego rozmiar na dysku

  zamiast: `10110100011000000000000000000000101101101110101000000000000000000000000000001011010110`

  mamy: `10110100011(18 zer)101101101110101(28 zer)1011010110`

  Informacja o zerach zajmuje mniej miejsca niż zapisanie tych zer, oszczędność miejsca rośnie razem z długością ciągu zer, ilością takich pustych przestrzeni i rozmiarem całego pliku.

  Przez to plik ma 2 rozmiary:
  - fizyczny - ile zajmuje na dysku
  - logiczny - ile powinien zajmować gdyby zera zostały w niezmienionej formie

  _Powyższy przykład jest czysto teoretyczny, w praktyce pliki są dzielone na klastry np. po 4kb i jeśli cały klaster to zera jest on przerabiany na metadane._

- EFS - mechanizm szyfrowania konkretnych plików i folderów "w locie" w systemie plików NTFS, dzięki któremu dostęp do konkretnego zasobu ma tylko zalogowany użytkownik (admin też jest blokowany przy próbie dostępu). W momencie zapisu plik jest od razu szyfrowany a przy próbie odczytu przez właściciela jest odszyfrowywany bez potrzeby wpisywania hasła

- Alternatywne strumienie danych - sposób zmiany zawartości pliku w systemie NTFS bez zmiany jego rozmiaru na dysku, dodatkowe dane są zapisywane w metadanych widzianych tylko przez system plików
  - domyślinym strumieniem danych jest `plik::$data`
  - alternatywne strumienie obsługujemy przez: `plik:nazwa_strumienia`

  **Jak to działa w praktyce?** Do przestrzeni na dysku dopisywana jest ukryta zawartość jako część metadanych niewidzialnych np. dla eksploratora plików liczącego rozmiar

  **Ważne!:** Ten mechanizm działa tylko w systemie NTFS, dir widzi tylko rozmiar pliku, bez ADS

- Lista DACL (Discretionary Access Control List) - lista uprawnień do danego pliku folderu (Np. użytkownik X ma prawa do odczytu i wykonania)
- Lista SACL (System Access Control List) - określa jakie działania na pliku mają być zapisane w logu (Np. zapisz jeśli użytkownik A modyfikował plik)
- MFT (Master File Table) - tablica systemowa przechowująca informacje o plikach (metadane)

## Algorytmy sterowania głowicą dysku HDD

**Łączny dystans który przebyła głowica** - suma odległości między kolejnymi miejscami odczytu danych po kolejności obranej przez algorytm oraz przeskoku z końca na początek

- ### SSTF (Shotrtest Seek Time First)
  Kolejność odczytu danych zależy od odległości od aktualnego miejsca w którym znajduje się głowica - może dojść do blokowania
  > Np: Jeśli głowica znajduje się na cylindrze 47, najpierw pójdzie do 51 zamiast 12
- ### FIFO (znowu)
  Kolejność odczytu danych zależy od kolejności wysłania zamówień na operacje dyskowe
- ### SCAN
  Głowica wraca od aktualnego miejsca na początek (po drodze zbiera dane), po czym idzie na koniec (także zbierając dane)
- ### C-SCAN
  Głowica idzie do końca od aktualnego miejsca (zbierając dane), przeskakuje na początek (bez odczytu) i idzie znowu na koniec
- ### C-LOOK
  Głowica idzie od aktualnego miejsca w kierunku końca aż napotka skrajne zamówienie, wraca w kierunku początku do zamówienia najbliżej początka po czym znowu idzie w kierunku końca do skrajnego

## Algorytm bankiera - zarządzanie zasobami przez procesor

### [Film objaśniający](https://www.youtube.com/watch?v=lMNrmDUJ3GY)

## Semafory

Mechanizm sysnchronizacji działania procesów, zapewnia m.in. brak jednoczesnego odczytu i zapisu w tym samym miejscu w pamięci.

### Funkcje semaforów:

- **Wait(sem_id) (P)** czekająca/zamykająca - czekaj aż semafor o danym ID będzie otwarty po czym go zamknij
- **Signal(sem_id) (S)** otwierająca - otwórz dany semafor

Jak procesy mają walczyć o pierwszeństwo to muszą być oba na tym samym semaforze i mieć `wait()` w tym samym czasie.

## Zakleszczenia

Zakleszczenie może wystąpić, gdy zostaną spełnione jednocześnie cztery warunki konieczne (tzw. warunki Coffmana):

- Wzajemne wykluczanie (zasób może być używany tylko przez jeden proces).

- Przetrzymywanie i oczekiwanie (proces trzyma zasób i czeka na kolejny).

- Brak wywłaszczeń (zasobu nie można odebrać procesowi siłą).

- Czekanie cykliczne (zamknięty łańcuch procesów oczekujących na siebie nawzajem) - nie występuje przy konkretnej kolejności odczytu zasobów

Zasoby systemu:

- czas CPU - można wywłaszczyć
- RAM/pamięć virtualna - można wywłaszczyć przy stronicowaniu na żądanie
- Dysk
