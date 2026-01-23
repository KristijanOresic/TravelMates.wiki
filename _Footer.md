Programski jezici

JavaScript (React): Verzija 19.2.0 je korištena na klijentskoj strani za razvoj dinamičkih korisničkih sučelja putem React biblioteke

package

.

Python: Verzija nije specificirana u dokumentu, ali koristi se za backend logiku (datoteka app.py u backend direktoriju), s popisom ovisnosti u requirements.txt

package

.

Radni okviri i biblioteke

Frontend:

React (verzija 19.2.0): Korišten za razvoj dinamičkog, komponentnog korisničkog sučelja. Omogućava brzo i učinkovito upravljanje stanjem i renderiranje elemenata na stranici

package

.

React Router (verzija 7.9.5): Koristi se za upravljanje navigacijom između različitih stranica u aplikaciji

package

.

Axios (verzija 1.13.1): Za slanje HTTP zahtjeva s frontend dijela aplikacije prema backend serveru

package

.

Backend:

Node.js (verzija 16+): Poslužiteljski okvir za pokretanje backend aplikacija. Verzija nije eksplicitno navedena, ali se koristi u sklopu express.js i drugih modula

package

.

Express (verzija 5.1.0): Backend framework za izradu RESTful API-ja koji omogućuje brzi razvoj servera i upravljanje HTTP zahtjevima

package

.

Passport.js i JWT (verzija 9.0.2): Za autentifikaciju i autorizaciju korisnika putem tokena i Google OAuth 2.0

package

.

bcrypt (verzija 6.0.0): Za sigurno šifriranje korisničkih lozinki

package

.

pg (verzija 8.16.3): Za rad s PostgreSQL bazom podataka

package

.

Baza podataka

PostgreSQL (verzija 13 ili novija): Korištena je kao relacijska baza podataka, specifične verzije nisu navedene, ali prema datoteci database.sql projekt koristi SQL upite za interakciju s bazom

package

.

Razvojni alati

Visual Studio Code: Korišten kao IDE za razvoj aplikacije (pretpostavljeno na temelju popularnosti među JavaScript i Python zajednicama).

Git (verzija 2.34): Korišten za verzioniranje koda, s uključivanjem predefiniranih git hook-ova za različite događaje tijekom razvoja .

Alati za ispitivanje

Jest (verzija 27): Korišten za jedinicne testove frontend aplikacije

package

.

Selenium 4.0 (ne spominje se eksplicitno, ali može biti korišten za end-to-end testiranje na frontend strani).

Alati za razmještaj

Docker (verzija 20.10): Korišten za kontenerizaciju aplikacije i omogućavanje lakše distribucije i pokretanja u različitim okruženjima

package

.

Cloud platforma

AWS: Pretpostavlja se da je aplikacija hostana na AWS platformi za bolje skaliranje i pouzdanost aplikacije u produkcijskom okruženju (nije eksplicitno navedeno u priloženim datotekama).

Obrazloženje izbora tehnologija

React je odabran zbog svoje učinkovitosti u razvoju interaktivnih korisničkih sučelja s mogućnošću ponovne upotrebe komponenti i lakoće održavanja.

Node.js i Express omogućuju brz i skalabilan razvoj API-ja, dok PostgreSQL nudi robusnu relacijsku bazu podataka koja je vrlo učinkovita za složenije upite i transakcije.

Passport.js i JWT pružaju sigurnost i jednostavnost implementacije korisničke autentifikacije.

Axios je odabran zbog svoje jednostavne upotrebe u slanju HTTP zahtjeva prema backendu.