1. Zewnętrzne źródła danych:
- losowane numery - https://nousrandom.net/
- Trello - zapisywanie danych? (użytkowników itp)?- dokładnie jeszcze nie wiem co i w jakiej formie mógłbym tu zapisać.
2. Scheduler
- pobieranie numerów z zewnętrznego Api
3. Zapis do bazy
- użytkownicy (Imię, Nazwisko, Email) - w razie wygranej wysłanie maila
- konto (Użytkownik, Stan konta)
- archiwum kuponów (Numer losowania, Wybrane liczby
- archiwum losowań (Numer losowania, Data losowania, Wylosowane numery, Ilość wygranych) - ograniczenie do 100 pozycji
- (ukryte archiwum (Wysokość wygranej, Użytkownik)) <-- w przyszłości
- (aktywność użytkowników (łączna ilość puszczony zakładów, Suma wygranych , Kwota wydana dotychczas)) <-- w przyszłości

Frontend

Logowanie jako administrator:
- dodawanie, usuwanie, edycja kont użytkowników
- ustawianie ilości oraz częstotliwości losowanych liczb
- podgląd aktywności użytkowników i ukrytego archiwum

Logowanie jako użytkownik:
- dodawanie konta
- wybór konta
- stan konta - wstępnie nieograniczony
- puszczanie zakładów (ilość liczb - w zależności od ilości wyliczane inne stawki wygranej, ilość losowań)
- ewentualnie otrzymanie informacji o wygranej (na stronie oraz na maila)