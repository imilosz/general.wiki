# Organizacja pracy na Github

Ten dokument zawiera zasady i instrukcje dot. organizacji pracy projektowej na Github. 

## JĘZYK
Używamy **języka polskiego** zarówno w ISSUE jak i PULL REQUEST.
Powód: Mieszanie języka angielskiego i polskiego jest bez sensu. Większość z nas jest przyzwyczajonych do pisania po angielsku, ale skoro w teamie są sami Polacy to nie ma powodu pisać po angielsku. Nie dotyczy to kodu w którym wszystko piszemy po angielsku.


## ZAŁOŻENIA PROJEKTU
Opis projektu, jego celów, background, notatki, brief (jeśli projekt będzie zewnętrzny) będzie podany w wiki danego repo. Wszelkie linki, do dokumentacji projektu, stworzonej poza githubem (googleDocs, invisionapp.com) będą również umieszczone w wiki repo, aby ułatwić dostęp.

## MILESTONES 
będą dzieliły projekt na fazy (w razie takiej potrzeby).

## ISSUES:
* Zawsze przed zmianami należy utworzyć ISSUE (jeżeli jeszcze nie ma odpowiedniego), w którym według templatki opisujemy zmiany, które zamierzamy wprowadzić (jeżeli nie ma templatki trzeba to zgłosić leadowi).
Skutek: Lepsza komunikacja między członkami zespołu.
* issues mogą się do siebie wzajemnie odwoływać poprzez wpisanie w opisie #nrIssue np. #2 - podlinkowuje do issue nr 2. jest to użyteczne, bo można dzięki temu utrzymać jasne relacje pomiędzy issues i śledzić zależności pomiędzy issues
* rozwiązane issues należy zamykać - zamyka je osoba testująca po stwierdzeniu, że issue jest poprawnie rozwiązane oraz przesuwa issue na tablicy Kanban do odpowiedniej kolumny. Jesli wynik testu jest negatywny - nadalemy odpowiedni label (Not approved) i cofamy issue do kolumny To do.
* jeśli istnieje potrzeba dołączenia dłuższego opisu, dokumentu zewnętrznego - używamy opcji podlinkowania
etykiety (labels) dołączane do issue ułatwiają identyfikację issue i umożliwiają wyszukiwanie tematyczne. Labels to prosty i skuteczny sposób strukturalizowania issues - natychmiast daje pojęcie o rodzaju i statusie problemu. Jest to sposób wydajny i elastyczny, ponieważ labels można na bieżąco kreować w zależności od potrzeb. 
Do każdego ISSUE dołączamy odpowiednie etykiety opisujące wprowadzane przez nas zmiany. Zakładka Labels.
Skutek: Łatwiejsza orientacja w ISSUES. Labels:
  * dotyczące zakresu/statusu issue:
    * backend 
    * frontend
    * mobile
    * bug
    * bugfix
    * feature
  * dotyczące statusu prac:
    * In progress
    * Waiting for merge
    * Awaiting review
    * Awaiting comment
    * Approved
    * Not approved 
    * Incorrect
    * Suspended
    * Layout needed
  * dotyczące priorytetyzacji: 
    * !!! - najwyzszy priorytet
    * !!
    * !
* Każdy ISSUE przypisujemy do projektu w którym wprowadzamy zmiany. Zakładka Projects.
Skutek: Możemy używać ISSUE na tablicy projektowej.
* Przypisujemy milestones dla każdego issue w celu grupowania i koncentrowania issues w blokach czasowych - jesli zostaly wyznaczone
* Jeżeli zabieramy się za dane ISSUE sprawdzamy czy nikt nie jest do niego przypisany i jeżeli tak jest, oznaczamy siebie. Zakładka Assignees.
Skutek: Lepsza komunikacja w zespole, nie tracimy czasu na prace nad tym samym zadaniem.
* Po dodaniu ISSUE przechodzimy do tablicy projektu (Projects/aktualny_projekt). Dodajemy tutaj nasze ISSUE do odpowiedniej kolumny. Patrz nizej.
Skutek: Łatwe trackowanie zadan.
* W czasie pracy nad ISSUE przenosimy go do odpowiednich kolumn, aby pokazać reszcie zespołu jak idą prace.
* Wszystkie uwagi odnosnie danego ISSUE piszemy w komentarzach, nie w wiadomości prywatnej na slacku. W ten sposób wszyscy mogą się udzielić w dyskusji i wyrazić swoją opinie.
* proszę się zapoznać z https://guides.github.com/features/issues/

## PULL REQUESTS:
* W każdym PR dodajemy odpowiednie etykiety.
Skutek: Łatwiejsza orientacja w PRach.
* Każdy PR musi mieć krótki opis co zostało zaimplementowane oraz w jaki sposób. Musi również zostać zlinkowany do odpowiedniego ISSUE,  według templatki (jeżeli nie ma - zgłosić leadowi). jeśli nie ma issue, to jest przyjętą praktyką tworzenie go pod PR.
Skutek: Nie trzeba się powtarzać z opisem zmian.
* Żadnego PR nie dodajemy do projektu (tylko odpowiadający mu ISSUE), aby nie robić zamieszania. 
Skutek: Na tablicy są tylko ISSUES.
* Jeżeli w PR dodajemy jakąś funkcjonalność, która ma dosyć specyficzny sposób użycia powinniśmy zrobić odpowidni wpis w Wiki i link do opisu załączyć w PR, aby reszta zespołu mogła bez problemu jej używać. Wiki powinno być prowadzone w języku polskim.

## BRANCHE
* Branch powinien być nazwany według konwencji przyjętej w projekcie. np. feature/nazwa-funkcjonalności.
* Jedna uwaga ogólna:
Jeżeli dodajemy funkcjonalność zależną od zmiennej środowiskowej (process.env) powinniśmy o tym powiadomić reszte zespołu poprzez odpowiedni wpis w README /Wiki oraz dodać link w PR do opisu. Dzięki temu unikniemy niepotrzebnego szukania po całym kodzie użytych zmiennych.


## Tablica KANBAN - Projects
* w zakładce Projects będzie widoczna tablica Kanban z kolumnami odpowiadającymi statusom issues w projekcie:
  * To do
  * In progress
  * CR
  * Done
  * To be tested
  * Testing
  * Approved
* stworzone Issues będą dodawane do tablicy, a następnie wraz z postępem prac nad nimi ich status ma być aktualizowany poprzez przerzucanie ich do kolejnych kolumn
* issues będą umieszczane w tabeli “To do” od góry najpilniejsze, żeby było wiadomo co brać jako kolejne po skończeniu obecnego taska
* osobą odpowiedzialną za przesunięcie danego issue do kolumny prezentującej aktualny status jest osoba pracująca nad danym issue
* jeśli ktoś przejmuje issue (np tester do testowania) to powinien siebie przypisać do niego ale nie usuwać kogoś, kto jest za issue odpowiedzialny
* możliwe jest również dodawanie notatek (‚Add a note to this column’) do kolumn.
