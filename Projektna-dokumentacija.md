# 3. Plan projekta

## 3.1. Metodološki pristup
Prilikom odabira modela razvoja našeg programskog rješenja, nakon timske rasprave, došli smo do zaključka da ćemo primijeniti objedinjeni proces, specifično **_racionalni objedinjeni proces_** (Rational Unified Process, RUP). On je odličan izbor za razvoj ovog projekta jer omogućava iterativan i inkrementalan pristup koji smanjuje rizik i omogućava prilagodljivost tijekom razvoja. Kroz četiri faze: inicijalizacija, razrada, izgradnja i prijelaz, projekt sustavno napreduje. To osigurava da se ključne funkcionalnosti razvijaju u logičnim koracima. Korištenjem UML dijagrama bolje ćemo razumjeti i planirati sustav, dok se kroz iteracije dobivaju povratne informacije koje se koriste za optimizaciju i smanjenje grešaka. RUP osigurava kvalitetu integriranjem testiranja u sve četiri faze, čime se svi dijelovi sustava kontinuirano provjeravaju i poboljšavaju.

![RUP](https://github.com/user-attachments/assets/4e3f7f5c-31ee-4ddc-a12e-5d192d92e211)

## 3.2. Terminski plan projekta (inicijalna verzija)
Terminski plan projekta razvijen je koristeći alat monday.com, koji je omogućio da završeni terminski plan exportamo u Excel tablicu. Plan sadrži sve korake razvoja softverskog rješenja AgroManager, usklađene s izabranim metodološkim pristupom. Projekt je započeo 4. studenog 2024., a predviđeni datum završetka je 22. siječnja 2025., što daje procijenjeno radno trajanje od oko 266 sati, odnosno otprilike 80 dana.

Planirano je da će neki vikendi biti radni, dok će drugi biti rezervirani za odmor, s obzirom na blagdane oko Božića i Nove godine kada neće biti aktivnosti. Satnica za rad svakog člana tima postavljena je na €9, pa ukupni trošak za razvoj softvera iznosi približno €9576.

![TROŠKOVI](https://github.com/user-attachments/assets/31cc2134-9b4b-42a1-8eab-b47222692ba6)

## 3.3. Zaduženja članova tima
Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Prijava korisnika i početna stranica | Omogućava prijavu korisnika u sustav, što je ključno da bi korisnik pristupio ostatak funkcionalnosti aplikacije. Kako bi se korisnik prijavio mora unijeti OTP koji dobije skeniranjem QR koda. Nakon uspješne prijave, aplikacija korisnika prebacuje na početnu stranicu. Početna stranica će se razlikovati ovisno o tome koji se korisnik prijavio. Na početnoj stranici će biti prikazani podaci koji su najrelevantniji za prijavljenog korisnika. | Jakov Malović
F02 | Upravljanje silosima | Omogućava administraciju silosa unutar sustava. Administratori i vlasnik mogu dodavati nove silose u bazu podataka unosom ključnih informacija, pregledavati detalje o svakom silosu, uređivati podatke poput kapaciteta, lokacije ili statusa, te po potrebi brisati silose iz sustava. | Filip Markić
F03 | Praćenje kapaciteta silosa |Funkcionalnost praćenja kapaciteta silosa osigurava korisnicima uvid u trenutnu razinu popunjenosti svakog silosa i preostali raspoloživi kapacitet te uređivanje istog. Čime se optimizira iskorištenje prostora i smanjuje rizik od preopterećenja ili neiskorištenosti silosa. | David Šimičević
F04 | Upravljanje farmama | Omogućava administraciju farmi unutar sustava. Administratori i vlasnik mogu dodavati nove farme, uređivati postojeće informacije o farmama te brisati farme koje više nisu u funkciji. | Filip Markić
F05 | Praćenje kapaciteta farme | Ova funkcionalnost omogućava praćenje kapaciteta farmi u pogledu broja životinja, vrsti životinja, broja zaposlenih. Korisnici mogu vidjeti trenutno stanje i kapacitete farme, pretraživati farme, dobiti detaljan pregled podataka o svakoj od farmi. | Filip Markić
F06 | Upravljanje zaposlenicima | Obuhvaća dodavanje i brisanje zaposlenika u sustav, kao i pregled i uređivanje njihovih osnovnih podataka poput kontakt informacija. | Antonio Martinaga
F07 | Upravljanje poslovima | Pokriva dodavanje novih poslova, uređivanje i brisanje postojećih te pregled i pretraživanje poslova. Ovime omogućujemo lako dodjeljivanje poslova za sekciju radnih naloga. | Antonio Martinaga
F08 | Upravljanje radnim nalozima| Omogućava da korisnici vidiju koji poslovi su im zadani, kada im je zadano i do kada je krajnji rok. Potrebni korisnici kada obave sve što im je zadano, mogu označiti da su završili s pojedinim dijelom posla na stavki radnoga naloga, te ako je sve završeno, tek tada označavamo da je taj cijeli radni nalog izvršen. | Antonio Martinaga
F09 | Upravljanje vozilima i priključcima | Aplikacija će omogućiti praćenje vozila i priključaka unutar sustava. Administratori i vlasnik mogu dodavati nova vozila i priključke u bazu podataka unosom ključnih informacija, pregledavati detalje o svakom vozilu i priključke, ažurirati podatke o vozilima i priključcima, te po potrebi brisati vozila i priključke iz baze podataka. Cilj je omogućiti efikasno upravljanje vozilima i priključcima u stvarnom vremenu. | Jakov Malović
F10 | Zauzimanje vozila i priključaka | Zaposlenik može odabrati jedno od dostupnih vozila. Ako je vozilo dostupno aplikacija će da prebaciti na formu sa priključcima gdje će moći spojiti i odspojiti odabrani priključak sa vozila kojeg je zauzeo | Jakov Malović
F11 | Upravljanje poljima |Funkcionalnost upravljanja poljima omogućuje administratorima i vlasnicima detaljno upravljanje svim poljima na farmi. Kroz ovu funkcionalnost, administratori i vlasnik mogu pretraživati postojeća polja, dodavati nova, te unositi ključne informacije kao što su veličina polja, geografska lokacija, tip tla, te specifične poljoprivredne karakteristike. Ova funkcionalnost također uključuje mogućnost brisanja polja koja nisu u upotrebi, a interaktivna karta (biti će dodana kasnije) omogućuje vizualnu identifikaciju svih polja, što olakšava njihovu koordinaciju i praćenje stanja na terenu. | David Šimičević
F12 | Praćenje povijesti polja |Funkcionalnost praćenja povijesti polja omogućuje korisnicima detaljan pregled svih prethodnih aktivnosti i kultura na svakom polju. Ova funkcionalnost omogućava bilježenje i pregled važnih informacije kao što su datumi sadnje i žetve, korištene tehnike obrade tla itd. Praćenje tih podataka pomaže u analizi učinka različitih kultura na kvalitetu tla i ukupnu rodnost. Ovi podaci također omogućuju bolje planiranje rotacije kultura, smanjujući rizik od iscrpljivanja tla i razvoja specifičnih bolesti. Na temelju tih informacija, administratori i vlasnici mogu donositi informirane odluke za optimizaciju rodnosti i održivosti poljoprivrednih operacija, čime se poboljšava dugoročna produktivnost farmi. | David Šimičević

## 3.4. Izračun troškova
Kako je prethodno navedeno, satnica za svakog developera na projektu AgroManager iznosi €9/h. Budući da procijenjeno trajanje iznosi oko 266 sati, osnovni troškovi za razvoj softverskog rješenja iznosili bi približno €9576, bez uračunavanja dodatnih troškova kao što su najam prostora ili potrošnja struje.

Uključimo li i ostale troškove, izračun bi izgledao ovako:

* Najam prostora za rad u periodu od 80 dana - €500
* Licenciranje softverskog rješenja - €300
* Cijena računalne opreme - €1500

Zbrajanjem ovih dodatnih troškova s osnovnom cijenom od €9576, ukupni troškovi projekta dolaze na €11876. Uključimo li PDV po stopi od 25%, konačna cijena softverskog rješenja iznosi €14845.

## 3.5. Ponuda naručitelju

Ponuda naručitelju se nalazi na sljedećoj poveznici:
[AgroManager Ponuda.pdf](https://github.com/user-attachments/files/18053928/AgroManager.Ponuda.pdf)

# 4. Izvješća o provedbi