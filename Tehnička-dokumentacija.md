# 5. Specifikacija korisničkih zahtjeva

## 5.1. Uvod

### 5.1.1 Svrha dokumenta
Ovaj dokument je namijenjen mentoru projekta i članovim projektnog tima. Svrha tehničke dokumentacije je pružanje detaljne i kvalitetne razrade korisničkih zahtjeva, općenite namjene projekta i softvera uz temeljitu specifikaciju programskog proizvoda. Tehnička dokumentacija će biti korištena od strane korisnika aplikacije, ali će također biti korisna svim sudionicima na projektu jer će razvojnom timu dati uvid u funkcionalne i nefunkcionalne zahtjeve aplikacije, te pobliže opisati razvojnu okolinu u kojoj razvijaju programski proizvod.
<br>
<br>

### 5.1.2. Opseg
Svrha razvoja ovog programskog proizvoda je razviti desktop aplikaciju za krajnje korisnike koji su zaposleni unutar tvrtki koje se bave poljoprivredom i obrađivanjem zemlje. Sustav bi služio za upravljanje radnim zadacima zaposlenika unutar firme, podjelom psolova, praćenje izvršenosti radnih naloga. Također će omogućiti praćenje resursa unutar tvrtke poput polja, farmi, silosa, popunjenosti njihovih kapaciteta, datuma sadnje i žetve polja, vozila koja su u vlasništu tvrtke kao i priključke koje ta vozila koriste za obavljanje radova na zemlji.
<br>
<br>

### 5.1.3. Definicije, akronimi, skraćenice 
PL - presentation layer <br>
DAL - data access layer <br>
BLL - business logic layer <br>
EL - entity layer <br>
<br>
<br>

### 5.1.4. Reference

1. Stranica na kojoj je dan primjer kako implementirati RestAPI servis u .NET frameworku. <br>
link: https://learn.microsoft.com/en-us/aspnet/web-api/overview/web-api-routing-and-actions/create-a-rest-api-with-attribute-routing

2. Stranica na kojoj je dan primjer kako implementirati RestAPI klijent. <br>
link: https://levelup.gitconnected.com/best-practices-when-consuming-an-api-through-c-and-net-9807348b16b

3. Linkovi na primjere implmentacije Time based One Time Password-a -> TOTP za dvorazinksu autentifikaciju. <br>
   Za upravljanje jednokratnim lozinkama koristimo mobilnu aplikaciju FreeOTP+. <br>
link: https://www.aspsnippets.com/Articles/4606/Implement-2-Factor-Authentication-TOTP-using-Microsoft-Authenticator-App-in-ASPNet <br>
link: https://gist.github.com/exceedsystem/6d67a7354aaea14c307c895f621a896b
<br>

### 5.1.5. Struktura dokumenta
Unutar ovog dokumenta se nalazi detaljan opis perspektive razvijanog programskog proizvoda. Dalje će biti definirane same funkcije proizvoda i karakteristike korisnika uz moguća ograničenja koja utječu na razvoj programskog rješenja. Također će biti definirane određene pretpostavke i ovisnosti. Navedeni će biti funkcionalni i nefunkcionalni zahtjevi, izgled samog softvera, njegova uporaba i ostale važne značajke vezane uz izrađeni softver. 
<br>
<br>

## 5.2. Općeniti opis


### 5.2.1. Perspektiva proizvoda
AgroManager je aplikacija koja je zamišljena da radi potupuno samostalno i neovisno. Aplikacija će se izvoditi na računalu krajnjeg korisnika. Aplikacija je zamišljena da se koristi u administrativnom i korisničkom načinu rada ovisno o ulozi prijavljenog korisnika unutar aplikacije. Baza podataka je zamišljena na način da bude dijeljena između administratora i krajnjih korisnika. Ova aplikacija nije zamišljena za interakciju s nekim drugim vanjskim sustavima, nego je predviđena da obavlja sve dalje navedene funkcionalnosti, za koje je namijenjena u potpunosti samostalno.
<br>
<br>

### 5.2.2. Funkcije proizvoda
Glavne funkcije koje će AgroManager softversko rješenje imati su:
<br>
* Prijava korisnika i početna stranica
* Upravljanje silosima
* Praćenje kapaciteta silosa
* Upravljanje farmama
* Praćenje kapaciteta farme
* Upravljanje zaposlenicima
* Upravljanje poslovima
* Praćenje radnog učinka
* Upravljanje vozilima i priključcima
* Zauzimanje vozila i priključaka 
* Upravljanje poljima
* Praćenje povijesti polja
<br>
<br>

### 5.2.3. Karakteristike korisnika
Aplikaciju AgroManager moći će koristiti unaprijed dogovorene tvrtke koje će "kupiti" pravo na korištenje softvera. Korisnici u ulozi administratora odnosno moderatora moći će dodavati novi sadržaj unutar softverskog rješenja, imati ćemo 3 različita tipa korisnika, a to su _vlasnik, administrator i običan korisnik (zaposlenik)_. Za sva 3 tipa korisnika potrebna je prijava u samu aplikaciju pomoću svojih korisničkih podataka koji su im dodijeljeni od strane vlasnika. Administratori će imati mogućnost dodavanja, ažuriranja, brisanja: uzgojnih kultura, polja, farmi, silosa, vozila, radnih naloga, priključaka za vozila. S druge strane vlasnik će imati mogućnost dodavanja, ažuriranja i brisanja svega što i administrator i još: poslova, korisnika. Običan korisnik će koristiti aplikaciju samo kako bi pratio raspoložive resurse za odrađivanje dodijeljenih poslova unutar radnih naloga na kojima je on naznačen od strane administratora ili vlasnika. Svaki korisnik s višom razinom prava će u konačnici imati prošireni spektar mogućnosti u odnosu na korisnika s nižom razinom prava.
<br>
<br>

### 5.2.4. Ograničenja
AgroManager nije zamišljen da prikazuje i omogućuje svoje funkcionalnosti nekome tko nije registriran unutar sustava same aplikacije. Kako bi netko mogao pristupiti vlasnik ga mora ručno dodati u popisu zaposlenika unutar same aplikacije te se onda novoregistriranom korisniku njegovi podaci za pristup aplikaciji šalju putem e-maila. Upravo zbog toga, ova aplikacija će biti u skladu sa Zakonom o zaštiti osobnih podataka, te će osigurati čuvanje i sigurnost osobnih podataka svih korisnika koji se registriraju za korištenje ovog softverskog rješenja.
<br>
<br>

### 5.2.5. Pretpostavke i ovisnosti
Nisu predviđene nikakve velike sustavne promjene koje će zahtijevati promjenu korištenih tehnologija. Također cilja se na to da se aplikacija ne nadograđuje nakon izlaska konačne, testirane verzije.
<br>
<br>

### 5.2.6. Ostalo
Nije potrebno definirati ostale aspekte problemske domene i softverskog rješenja.
<br>
<br>

## 5.3. Funkcionalni zahtjevi

Identifikator | F01
------------- | ---
Zahtjev | Sustav će omogućiti prijavu svi korisnika u aplikaciju, pod uvijetom da imaju kreirani korisnički račun. Nakon prijave korisnika se vodi na početnu stranicu prema tipu korisnika.
Obrazloženje | Funkcionalnost prijave omogućava korisnicima siguran pristup sustavu aplikacije, čime se osigurava da su podaci i funkcionalnosti dostupni samo ovlaštenim osobama. Sigurnost se povećava korištenjem OTP lozinke koju korisnik dobiva nakon što skenira QR kod. Nakon uspješne prijave, aplikacija korisnika prebacuje na personaliziranu početnu stranicu, koja prikazuje najrelevantnije podatke prilagođene njegovoj ulozi u sustavu (administrator, vlasnik ili zaposlenik). Ova funkcionalnost osigurava sigurnost, prilagođeni korisnički doživljaj i brzi pristup ključnim informacijama, što doprinosi učinkovitosti korištenja aplikacije.
Način provjere | Funkcionalnost će se smatrati ispravnom ako korisnik može unijeti ispravne vjerodajnice za prijavu, nakon čega sustav verificira te podatke i omogućava pristup aplikaciji. Po uspješnoj prijavi, korisnik mora biti preusmjeren na početnu stranicu prilagođenu njegovoj ulozi, s prikazom najrelevantnijih podataka. Sustav mora ispravno upravljati neuspješnim prijavama, uključujući prikaz odgovarajućih poruka o greškama (npr. netočne vjerodajnice). Svaka neovlaštena prijava mora biti spriječena, a korisnički podaci moraju ostati zaštićeni.
Prioritet [1-5] | 1
Izvor | - 

Identifikator | F02
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja silosima ključna je za učinkovito praćenje i administraciju resursa unutar sustava. Omogućavanjem dodavanja, uređivanja, pregledavanja i brisanja silosa u realnom vremenu, korisnicima se osigurava centralizirana kontrola i ažurnost podataka. Funkcionalnost također podržava optimizaciju kapaciteta i resursa.
Način provjere | Funkcionalnost će se smatrati ispravnom ako korisnici mogu dodavati nove silose s točnim podacima, pregledavati detalje postojećih silosa, uređivati njihove informacije, te ih brisati prema potrebi. Sustav mora validirati unose, odbaciti neispravne podatke, i osigurati da samo ovlašteni korisnici imaju pristup administraciji silosa. Sve promjene moraju se točno pohranjivati i odmah reflektirati u sustavu.
Prioritet [1-5] | 1
Izvor | - 

Identifikator | F03
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost praćenja kapaciteta silosa osigurava korisnicima uvid u trenutnu razinu popunjenosti svakog silosa i preostali raspoloživi kapacitet te uređivanje istog. Čime se optimizira iskorištenje prostora i smanjuje rizik od preopterećenja ili neiskorištenosti silosa.
Način provjere | Funkcionalnost se smatra ispravnom ako sustav prikazuje trenutnu razinu popunjenosti i preostali kapacitet za svaki silos u stvarnom vremenu. Promjene u popunjenosti (npr. dodavanje ili uklanjanje sadržaja) odmah se reflektiraju u prikazanim podacima. Korisnici mogu jasno vidjeti i razumjeti podatke o kapacitetu kroz pregledno korisničko sučelje. Sustav osigurava valjanost podataka, tj. ne dopušta prikaz popunjenosti iznad maksimalnog kapaciteta silosa ili negativnu količinu unutar silosa. Performanse sustava ostaju stabilne pri velikom broju ažuriranja podataka za više silosa istovremeno.
Prioritet [1-5] | 2
Izvor | - 

Identifikator | F04
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja farmama omogućuje korisnicima učinkovitu administraciju farmi unutar sustava. Dodavanjem, pregledavanjem, uređivanjem i brisanjem podataka o farmama, korisnici dobivaju potpunu kontrolu nad relevantnim informacijama kao što su veličina farme, vrsta farme, broj životinja ili kultura.
Način provjere | Funkcionalnost će se smatrati ispravnom ako korisnici mogu dodavati nove farme s točnim podacima, pregledavati sve relevantne informacije o postojećim farmama, uređivati te podatke i spremati promjene, kao i brisati farme koje više nisu aktivne. Sve promjene moraju se odmah reflektirati u sustavu, a podaci trebaju ostati dosljedni i ispravno organizirani u bazi podataka. Sustav također treba osigurati da korisnički unos prolazi validaciju kako bi se spriječili neispravni ili nepotpuni podaci.
Prioritet [1-5] | 2
Izvor | - 

Identifikator | F05
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost praćenja kapaciteta farme omogućuje korisnicima praćenje i upravljanje kapacitetima u vezi s brojem životinja, biljnih kultura ili drugih resursa na farmi. Korištenjem ažuriranih podataka o trenutnoj popunjenosti i preostalim kapacitetima, korisnici mogu optimizirati operativne procese, kao što su distribucija resursa, planiranje resursa i raspored aktivnosti na farmi.
Način provjere | Funkcionalnost će se smatrati ispravnom ako sustav ispravno prikazuje trenutnu popunjenost i preostale kapacitete u pogledu broja životinja, biljnih kultura ili drugih resursa na farmi. Podaci o kapacitetima moraju se automatski ažurirati u stvarnom vremenu prema promjenama na farmi, a korisnici moraju imati jasno vidljive informacije o trenutnoj popunjenosti. Sustav također mora provoditi validaciju podataka kako bi osigurao da popunjenost ne premašuje maksimalne kapacitete farme, te mora omogućiti korisnicima donošenje informiranih odluka o optimizaciji resursa.
Prioritet [1-5] | 2 
Izvor | - 

Identifikator | F06
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja zaposlenicima omogućuje vlasniku sustava jednostavno dodavanje i brisanje zaposlenika, kao i pregled i uređivanje njihovih osnovnih podataka poput kontakt informacija. Ova funkcionalnost omogućava održavanje ažurnih i točnih podataka o zaposlenicima, što je ključno za pravilnu organizaciju rada. Time se olakšava upravljanje ljudskim resursima i omogućuje brže donošenje odluka u vezi s rasporedima, zadacima i razvojem zaposlenika.
Način provjere | Funkcionalnost će se smatrati ispravnom ako sustav omogućava uspješno dodavanje novih zaposlenika, unos i uređivanje njihovih osnovnih podataka, te brisanje zaposlenika prema potrebi i pretraživanje po korisničkom imenu. Podaci moraju biti točno pohranjeni i ažurirani u sustavu. Također, sustav treba osigurati da samo vlasnik može uređivati ili brisati podatke zaposlenika.
Prioritet [1-5] | 1 
Izvor | - 

Identifikator | F07
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja poslovima omogućuje učinkovito dodavanje novih poslova s jasno definiranim podacima, te pregled svih poslova. Također omogućuje brisanje i uređivanje postojećih poslova, te pretraživanje po njihovom nazivu. Ovo nam omogućuje lako dodavanje poslova zaposlenicima, kasnije unutar sekcije radni nalozi.
Način provjere | Funkcionalnost će se smatrati ispravnom ako sustav omogućuje dodavanje novih poslova s definiranim podacima te omogućuje pregled, brisanje i pretraživanje tih poslova.
Prioritet [1-5] | 1 
Izvor | - 

Identifikator | F08
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja radnim nalozima omogućuje korisnicima da dobivaju zadatke koje trebaju rješiti.
Način provjere | Funkcionalnost će se smatrati dovršenom kada korisnici mogu pristupiti radnim nalozima, pregledati tko treba na kojim radnom nalogu raditi i koji posao mora obavljati. Ti radni nalozi moraju se moći brisati ili uređivati od strane admina.
Prioritet [1-5] | 4
Izvor | - 

Identifikator | F09
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja vozilima i priključcima omogućuje administratorima i vlasnicima učinkovito upravljanje svim vozilima i priključcima unutar sustava. Kroz ovu funkcionalnost, korisnici mogu dodavati nova vozila i priključke unosom ključnih podataka, kao i pregledavati detalje svakog vozila i priključka, poput specifikacija, statusa i dostupnosti. Također, omogućuje ažuriranje podatak o vozilima i priključcima te omogućava brisanje onih koji su otpisani. Ova funkcionalnost doprinosi optimizaciji resursa i boljoj koordinaciji, osiguravajući da se vozila i priključci koriste na najefikasniji način, uz pravovremenu ažuriranost podataka.
Način provjere | Funkcionalnost će se smatrati ispravnom ako administrator ili vlasnik može uspješno dodati nova vozila i priključke unosom svih relevantnih podataka u sustav. Podaci o vozilima i priključcima moraju biti ispravno pohranjeni i dostupni za pregledanje. Kod ažuriranje vozila i priključaka dohvaćeni podaci moraju biti točni, a ako je korisnik promijenio neki podatak on mora biti promijenjen i bazi podataka, te korisnik mora dobiti povratnu informaciju o uspješnosti ažuriranje. Također, Sustav mora omogućiti brisanje vozila i priključaka koji su otpisani, uz osiguranje da se svi podaci o vozilu ili priključku uklone iz baze podataka nakon brisanja
Prioritet [1-5] | 1
Izvor | - 

Identifikator | F10
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost omogućuje zaposlenicima da odaberu jedno od dostupnih vozila. Ako je vozilo slobodno, aplikacija ih preusmjerava na formu za upravljanje priključcima. Na toj formi zaposlenik može spojiti ili odspojiti potrebne priključke s odabranog vozila. Ova funkcionalnost osigurava jednostavan i organiziran proces pripreme vozila za obavljanje zadatka, smanjujući vrijeme provedeno u manualnom koordiniranju resursa i omogućujući pravovremeno izvršenje poslova.
Način provjere | Funkcionalnost će se smatrati ispravnom ako sustav omogućuje zaposleniku odabir samo dostupnih vozila nakon dodjele posla. Kada je vozilo odabrano, aplikacija mora točno prebaciti korisnika na formu za priključke, gdje može spojiti ili odspojiti priključke bez grešaka. Sustav mora ispravno ažurirati dostupnost vozila i priključaka u stvarnom vremenu, reflektirajući zauzetost vozila i eventualne promjene u konfiguraciji priključaka.
Prioritet [1-5] | 2
Izvor | - 

Identifikator | F11
------------- | ---
Zahtjev | 
Obrazloženje | Funkcionalnost upravljanja poljima omogućuje administratorima i vlasnicima detaljno upravljanje svim poljima na farmi. Kroz ovu funkcionalnost, administratori i vlasnik mogu pretraživati postojeća polja, dodavati nova, te unositi ključne informacije kao što su veličina polja, geografska lokacija, tip tla, te specifične poljoprivredne karakteristike. Ova funkcionalnost također uključuje mogućnost brisanja polja koja nisu u upotrebi, a interaktivna karta (biti će dodana kasnije) omogućuje vizualnu identifikaciju svih polja, što olakšava njihovu koordinaciju i praćenje stanja na terenu.
Način provjere | Funkcionalnost će se smatrati ispravnom ako administrator ili vlasnik može uspješno pretraživati postojeća polja, dodavati nova polja s potrebnim informacijama (veličina, lokacija, tip tla, itd.), te uređivati podatke o tim poljima. Sustav mora omogućiti jednostavno brisanje polja koja više nisu u funkciji. Interaktivna karta mora ispravno prikazivati sve polja na farmi, omogućujući korisnicima vizualnu identifikaciju pozicija polja. Svi uneseni podaci moraju biti točni i ažurirani u stvarnom vremenu, a sve promjene moraju biti odmah reflektirane u sustavu.
Prioritet [1-5] | 1
Izvor | - 

Identifikator | F12
------------- | ---
Zahtjev | 
Obrazloženje |  Funkcionalnost praćenja povijesti polja omogućuje korisnicima detaljan pregled svih prethodnih aktivnosti i kultura na svakom polju. Ova funkcionalnost omogućava bilježenje i pregled važnih informacije kao što su datumi sadnje i žetve, korištene tehnike obrade tla itd. Praćenje tih podataka pomaže u analizi učinka različitih kultura na kvalitetu tla i ukupnu rodnost. Ovi podaci također omogućuju bolje planiranje rotacije kultura, smanjujući rizik od iscrpljivanja tla i razvoja specifičnih bolesti. Na temelju tih informacija, administratori i vlasnici mogu donositi informirane odluke za optimizaciju rodnosti i održivosti poljoprivrednih operacija, čime se poboljšava dugoročna produktivnost farmi. 
Način provjere | Funkcionalnost će se smatrati ispravnom ako korisnik može zabilježiti sve relevantne podatke o prošlim kulturama i radnjama na svakom polju, te brisati i uređivati iste. Korisnici moraju moći lako pregledati povijest svih aktivnosti na polju, a podaci moraju biti točni i ažurirani u stvarnom vremenu.
Prioritet [1-5] | 2
Izvor | - 

## 5.4. Nefunkcionalni zahtjevi

### 5.4.1. Izgled softvera 
AgroManager aplikacija će implementirati interakciju putem grafičkog korisničkog sučelja. Sve funkcionalnosti aplikacije odvijat će se unutar formi razvijenih u Visual Studio okruženju, koristeći WPF okvire. Elementi korisničkog sučelja moraju biti pregledni, intuitivni i precizno prikazivati sve funkcionalnosti bez mogućnosti zabune. Dizajn sučelja slijedit će formalan i profesionalan stil, osiguravajući jasnoću i dosljednost u korisničkom iskustvu.

### 5.4.2. Upotrebljivost softvera
Aplikacija AgroManager bit će dizajnirana tako da učinkovito prepoznaje i otklanja sve potencijalne pogreške koje se mogu pojaviti tijekom svakodnevnog korištenja. Jednostavnost dizajna omogućiti će korisniku lako snalaženje bez potrebe za prethodnim poznavanjem sučelja, omogućavajući lako pamćenje funkcionalnosti i jednostavno rukovanje aplikacijom. Cilj je osigurati pristupačnost i intuitivnost, pri čemu će krivulja učenja biti blaga. Korištenje aplikacije neće zahtijevati složene sekvence naredbi, čineći rad s njom ugodnim i ponovljivim bez poteškoća.

### 5.4.3. Performanse softvera
Sustav će biti dostupan neprekidno, 24 sata dnevno, 7 dana u tjednu, tijekom cijele godine, osiguravajući potpunu dostupnost u svakom trenutku. Njegova funkcionalnost bit će optimizirana za brzu obradu podataka, omogućavajući korisnicima nesmetano dodavanje, čitanje i ažuriranje podataka bez nepotrebnog čekanja. Ključni prioritet sustava je učinkovito izvršavanje operacija nad podacima u najkraćem mogućem vremenu.

### 5.4.4. Izvođenje softvera i okruženje
AgroManager će biti razvijen kao samostalna aplikacija koja se izvodi u Windows okruženju koristeći WPF okvire za grafičko korisničko sučelje. Pored desktop aplikacije, izrađivat će se i mobilna verzija aplikacije u Android Studio okruženju, kako bi se omogućila dostupnost funkcionalnosti na mobilnim uređajima. Sustav će biti optimiziran za rad na standardnim računalnim konfiguracijama i Android uređajima, osiguravajući nesmetano izvođenje svih funkcionalnosti. Aplikacija će omogućiti rad bez stalne internet veze, osim prilikom sinkronizacije baze podataka i ažuriranja podataka na poslužitelju.

### 5.4.5. Sigurnost i privatnost
AgroManager će strogo slijediti sve zakonske odredbe vezane uz zaštitu osobnih podataka, uključujući GDPR regulative. Pristup aplikaciji bit će moguć samo registriranim korisnicima, čime se osigurava ograničavanje pristupa podacima. Redovita ažuriranja i sigurnosne provjere dodatno će minimizirati rizike od neovlaštenog pristupa i gubitka podataka.

## 5.5. Skice zaslona

![AgroManagerLoginScreen](https://github.com/user-attachments/assets/12b16a3a-12d5-4e72-aa66-f1c7155be90b)
![Farme2AgroManager](https://github.com/user-attachments/assets/8cf131b9-50a4-49b0-8c0a-6a2da00ffed9)
![Silosi2AgroManager](https://github.com/user-attachments/assets/b784b928-5482-4b07-b1be-68349886bb0e)
![Polja2AgroManager](https://github.com/user-attachments/assets/3237150b-129d-4f43-adfe-360f7f65ee8a)
![Vozila2AgroManager](https://github.com/user-attachments/assets/d5da6623-cd22-45de-855c-558b7d09d590)
![Prikljucci2AgroManager](https://github.com/user-attachments/assets/5fafb5ac-73a5-46d4-9078-7c4ab4ac9203)
![RadniNalozi2AgroManager](https://github.com/user-attachments/assets/01b27d14-7dd0-44c3-a643-6e96a85d41fc)
![RadniNaloziStavka2AgroManager](https://github.com/user-attachments/assets/f1b70c76-9674-4cd0-a620-2f4365c5d630)
![Zaposlenici2AgroManager](https://github.com/user-attachments/assets/c089dd00-0d15-49a3-8e4d-6a384eca6695)
![Poslovi2AgroManager](https://github.com/user-attachments/assets/7106eab2-2228-44bf-8fab-e923564c43cf)
![RadniUcinak2AgroManager](https://github.com/user-attachments/assets/3cd0b8c9-fd7d-4a4e-a764-5b665417b49b)

# 6. Dizajn softverskog sustava 
![RPP ERA model_finalni](https://github.com/user-attachments/assets/3bb93c10-3297-40d4-98c0-3b6fe78f61b3)



Entitet | Opis
------ | -----------------------------------------------------
Poduzeće |Tablica Poduzeće identificira svako poduzeće pomoću primarnog ključa Poduzece_id. Sadrži osnovne informacije poput naziva, vlasnika, telefona i e-maila, pri čemu su naziv, telefon i e-mail jedinstveni.
Farma |Tablica Farma identificira farme pomoću primarnog ključa Farma_id. Sadrži lokaciju, površinu, broj zaposlenih i status farme. Također, sadrži vanjski ključ Poduzece_id, povezujući je s tablicom Poduzeće.
Silos |Tablica Silos koristi Silos_id kao primarni ključ i prati popunjenost, kapacitet i dostupnost silosa. Povezana je s tablicama Farma i Uzgojna_kultura pomoću vanjskih ključeva Farma_id i Uzgojna_kultura_id.
Korisnik |Tablica Korisnik identificira korisnike pomoću primarnog ključa Korisnik_OIB. Sadrži osnovne podatke poput imena, prezimena, korisničkog imena, lozinke, e-maila i položenih kategorija. Također, sadrži vanjske ključeve Poduzece_id i Tip_korisnika_id, čime se povezuje s tablicama Poduzeće i Tip_korisnika.
Tip korisnika |Tablica Tip_korisnika određuje vrste korisnika unutar sustava pomoću primarnog ključa Tip_korisnika_id. Sadrži atribute Pozicija, Razina_prava i Opis_pozicije, koji definiraju prava i uloge korisnika.
Korisnici_na_radnom_nalogu | Povezna tablica između Korisnik i Radni_nalog koja sadrži složeni primarni ključ (Korisnik_OIB, Radni_nalog_id). Povezuje korisnike s radnim nalozima.
Radni_nalog | Tablica Radni_nalog koristi Radni_nalog_id kao primarni ključ za praćenje radnih naloga. Sadrži podatke o datumu kreiranja, završnom roku, datumu završetka i statusu. Povezana je s tablicom Polje pomoću vanjskog ključa Polje_id.
Stavka_radnog_naloga | Tablica Stavka_radnog_naloga koristi Stavka_radnog_naloga_id kao primarni ključ i sadrži status, razinu prioriteta i napomenu. Povezana je s tablicama Radni_nalog i Posao pomoću vanjskih ključeva Radni_nalog_id i Posao_id.
Vrsta stoke | Tablica Vrsta_stoke koristi Vrsta_stoke_id kao primarni ključ i sadrži naziv vrste stoke, koji mora biti jedinstven.
Vrste stoke na farmi | Tablica Vrsta_stoke_farma prati količinu stoke na farmama pomoću primarnog ključa Vrsta_stoke_farma_id. Sadrži vanjske ključeve Farma_id i Vrsta_stoke_id, povezujući tablicu s Farma i Vrsta_stoke.
Evidencija stoke na farmi | Tablica Evidencija_stoke_farma koristi Evidencija_stoke_farma_id kao primarni ključ i prati promjene u količini stoke na farmi. Povezana je s tablicom Vrsta_stoke_farma pomoću vanjskog ključa Vrsta_stoke_farma_id.
Posao | Tablica Posao identificira različite poslove pomoću primarnog ključa Posao_id. Sadrži opis i naziv posla, pri čemu je naziv jedinstven.
Vozilo | Tablica Vozilo koristi Registracija kao primarni ključ. Sadrži podatke o vrsti, marki, jačini motora, opisu i dostupnosti vozila. Povezana je s tablicom Poduzeće pomoću vanjskog ključa Poduzece_id.
Priključak | Tablica Prikljucak identificira priključke pomoću primarnog ključa Prikljucak_id. Sadrži podatke o dostupnosti, registraciji, marki i registraciji vozila na koje se priključak odnosi. Povezana je s tablicama Vozilo, Vrsta_prikljucka i Poduzeće pomoću vanjskih ključeva Registracija_vozila, Vrsta_prikljucka_id i Poduzece_id.
Vrsta priključka | Tablica Vrsta_prikljucka koristi Vrsta_prikljucka_id kao primarni ključ i sadrži naziv i opis vrste priključka.
Izdatnica | Tablica Izdatnica identificira izdane resurse pomoću primarnog ključa Izdatnica_id. Sadrži podatke o datumu, količini (negativna vrijednost), bilješkama te vanjske ključeve koji je povezuju s tablicama Silos, Vozilo i Korisnik.
Predatnica | Tablica Predatnica koristi Predatnica_id kao primarni ključ za evidentiranje preuzetih resursa. Sadrži podatke o datumu, količini (pozitivna vrijednost), bilješkama te vanjske ključeve povezane s tablicama Silos, Vozilo i Korisnik.
Polje | Tablica Polje identificira poljoprivredne površine pomoću primarnog ključa Polje_id. Sadrži naziv polja, lokaciju, veličinu, tip tla i vanjske ključeve Poduzece_id i Uzgojna_kultura_id, čime se povezuje s tablicama Poduzeće i Uzgojna_kultura.
Povijest_polja | Tablica **Povijest_polja** ima primarni ključ ID te vanjske ključeve poljaID i uzgojneKultureID za povezivanje sa tablicama Polje i Uzgojna_kultura. Atributi sadnja i žetva nam služe za pregled datuma kada se određena radnja radila na polju, dok atributi tehinka_obrade_tla, količina_gnojiva i rodnost_polja daju detaljniji opis tim radnjama.
Uzgojna_kultura | Tablica Uzgojna_kultura koristi Uzgojna_kultura_id kao primarni ključ te sadrži naziv uzgojne kulture, koji mora biti jedinstven.

### 6.1. Arhitektura softvera

Prilikom korištenja desktop ili mobilne aplikacije, korisnika će prvo dočekati pregled resursa poput polja, silosa, opreme ili zaposlenika, dohvaćenih iz MS SQL Server baze podataka korištenjem REST API-ja implementiranog u .NET tehnologiji. Korisnici i administratori komuniciraju s bazom podataka putem REST API-ja, koji omogućava dohvaćanje potrebnih podataka, njihovu obradu i pohranu, kako bi se osigurale zadane funkcionalnosti AgroManager aplikacije. Ova arhitektura omogućuje centralizirano upravljanje podacima, jednostavno proširivanje funkcionalnosti i sigurno razdvajanje poslovne logike od klijentskih aplikacija.
<br>

![image](https://github.com/user-attachments/assets/bf8ca418-60f5-46f7-b973-f758fd5db6c5)


### 6.1.1. Funkcionalnost F01 - Prijava korisnika i početna stranica

Naziv

Prijava korisnika i početna stranica

Opis

Omogućava prijavu sva 3 tipa korisnika u sustav. Nakon što korisnik unese korisničko ime i lozinku aplikacija će porvesti autentifikaciju i ako se unesei podaci poklapaju sa podacima u bazu korisnik će biti autoriziran za korištenje aplikacije. U suprotnom korisniku se šalje poruka da je prijava neuspiješna. Nakon što se korisnik uspješno prijavi aplikacija ga prebacuje na početnu stranicu koja je drugačija za svakog tipa korisnika i na njoj su prikazani podaci najrelevantniji za prijavljenog korisnika.

**Dijagram aktivnosti**

![Prijava](https://github.com/user-attachments/assets/ef1c39cf-c147-48f5-858b-e41e560efb56)

**Dijagram klasa**

![PrijavaIRegistracija](https://github.com/user-attachments/assets/de8d91fa-2d16-406f-9539-6ecafe6ad6d9)

**Potrebni dijelovi ERA modela**

![prijava](https://github.com/user-attachments/assets/3bcf13d8-55b9-4f96-a91d-6dbc6109c30f)

### 6.1.2. Funkcionalnost F02 - Upravljanje silosima
**Naziv**

Upravljanje silosima

**Opis**

Korisnik sustava, ako se radi o korisniku s ulogom vlasnik ili administrator će moći obavljati osnovne radnje kreiranja tj. dodavanja, ažuriranja i brisanja silosa određenoga poduzeća. Ovisno o tome što je cilj korisnika u trenutku kada pokušava izvršiti neku od navedenih funkcionalnosti unutar korisičkog sučelja aplikacije će se otvoriti forma za dodavanje ili uređivanje podataka o silosu. S druge strane ako pokuša obrisati silos sustav će ga upozoriti na posljedice izvršavanja željene radnje i pitati ga je li siguran da želi obrisati određeni silos. 

**Dijagram aktivnosti**


![Dijagram Aktivnosti F02_novi](https://github.com/user-attachments/assets/93f460d1-4de1-418a-a216-fa80430773e4)


**Dijagram klasa**

![Dijaram klasa F02 RPP ](https://github.com/user-attachments/assets/7ca5263e-fb4c-40d6-a1e2-ffa39f6daa4f)




**Potrebni dijelovi ERA modela**

![F02_era_dijelovi](https://github.com/user-attachments/assets/3f6f1144-a187-4cc1-9582-5b5ea795c55d)


### 6.1.3. Funkcionalnost F03 - Praćenje kapaciteta silosa
**Naziv**

Praćenje kapaciteta silosa

**Opis**

Korisnik nakon ulaska u prikaz svih silosa može vidjeti kapacitet svakog silosa pojedine farme. Također klikom na sami kapacitet silosa može urediti njegov trenutačni kapacitet(popunjenost). Nakon uređivanja se ažurira prikaz.

**Dijagram aktivnosti**

![DAK SILOS drawio](https://github.com/user-attachments/assets/e22aab59-16a2-47e5-b51c-b9b4a9b0682c)

**Dijagram klasa**

![DKL SILOS drawio](https://github.com/user-attachments/assets/33ee373e-3185-48c9-922c-d097b4e8ce0d)

**Potrebni dijelovi ERA modela**

![F02_era_dijelovi](https://github.com/user-attachments/assets/3f6f1144-a187-4cc1-9582-5b5ea795c55d)

### 6.1.4. Funkcionalnost F04 - Upravljanje farmama
**Naziv**

Upravljanje farmama

**Opis**

Korisnik sustava koji ima ulogu vlasnika ili administratora može izvršavati osnovne operacije poput dodavanja, ažuriranja i brisanja farmi povezanih s određenim poduzećem. Ovisno o namjeri korisnika prilikom korištenja aplikacije, otvara se forma za unos novih podataka ili izmjenu postojećih informacija o farmi. U slučaju pokušaja brisanja farme, sustav će korisnika upozoriti na moguće posljedice te zatražiti potvrdu kako bi se osiguralo da korisnik zaista želi obrisati farmu.

**Dijagram aktivnosti**

![Dijagram Aktivnosti F04](https://github.com/user-attachments/assets/cb5fce59-c96f-4e0d-857c-ce6b063fbab1)


**Dijagram klasa**

![Dijagram klasa F04_07_12](https://github.com/user-attachments/assets/0228e095-0973-4757-8e0a-14fef5cd6744)


**Potrebni dijelovi ERA modela**

![F04_i_F05_era_dijelovi](https://github.com/user-attachments/assets/fc10b4d8-5ef1-4acb-a1f3-a49a9fe61bb9)


### 6.1.5. Funkcionalnost F05 - Praćenje kapaciteta farme
**Naziv**

Praćenje kapaciteta farme

**Opis**

Svaki korisnik aplikacije neovisno o njegovoj ulozi tj. razini prava unutar aplikacije može unutar korisničkog sučelja pristupiti pregledu postojećih farmi, samim time i kliknuti na neku od njih unutar popisa kako bi dobio detaljniji prikaz informacija i podataka o farmi. Također je omogućeno pretraživanje određene farme prema njenoj lokaciji kako bi se izbjeglo nepotrebno scrollanje ako postoji veći broj farmi unutar nekog poduzeća.

**Dijagram aktivnosti**

![Dijagram aktivnosti F05](https://github.com/user-attachments/assets/68c5f39e-28e3-404e-ab6b-b5c0603d77fc)


**Dijagram klasa**

![Dijagram klasa F05_novi](https://github.com/user-attachments/assets/e378f260-0bbf-4a41-b683-7722711ff6ab)



**Potrebni dijelovi ERA modela**

![F04_i_F05_era_dijelovi](https://github.com/user-attachments/assets/fc10b4d8-5ef1-4acb-a1f3-a49a9fe61bb9)

### 6.1.6. Funkcionalnost F06 Upravljanje zaposlenicima
**Naziv**

Upravljanje zaposlenicima

**Opis**

Vlasnik može pristupiti korisničkom sučelju za zaposlenike preko navigacije. Učitavanjem forme, dohvaćaju se svi zaposlenici iz baze te se prikazuju na formu. Na vrhu forme, može se dodati novi zaposlenik. Zatim, može pretraživati zaposlenika po njegovom korisničkom imenu. Također, vlasnik može urediti korisnika ili ga obrisati klikom na određeni gumb.

**Dijagram aktivnosti**

![F06 Dijagram aktivnosti FINAL](https://github.com/user-attachments/assets/46814252-c2c1-48a5-9f13-a098ddf1e002)

**Dijagram klasa**

![F06 Dijagram klasa FINAL](https://github.com/user-attachments/assets/17a62fef-8519-427e-b063-1056e6641b80)

**Potrebni dijelovi ERA modela**

![ERA F06](https://github.com/user-attachments/assets/5e2ebc6b-f2bf-4733-be0c-77b1ad509ab9)

### 6.1.7. Funkcionalnost F07 - Upravljanje poslovima
**Naziv**

Upravljanje poslovima

**Opis**

Vlasnik može pristupiti korisničkom sučelju za poslove preko navigacije. Učitavanjem ove forme dohvaćaju se svi poslovi koji su već zapisani u bazi te se prikazuju na formi. Vlasnik može također obrisati, ažurirati i pretraživati poslove klikom na određeni gumb.

**Dijagram aktivnosti**

![F07 Dijagram aktivnosti FINAL](https://github.com/user-attachments/assets/02b3670b-9e34-476f-be02-3858f8ccafaf)

**Dijagram klasa**

![F07 Dijagram klasa FINAL](https://github.com/user-attachments/assets/f38c261d-6d54-4694-89a6-38e1291c0565)

**Potrebni dijelovi ERA modela**

![ERA F07 - 2](https://github.com/user-attachments/assets/2a1b3260-ae74-42d5-ab9c-de5363f7ae73)

### 6.1.8. Funkcionalnost F08 - Praćenje radnog učinka kroz izvršenosti radnih naloga
**Naziv**

Praćenje radnog učinka kroz izvršenosti radnih naloga

**Opis**

Vlasnik i administratori mogu pristupiti korisničkom sučelju za praćenje radnog učinka preko navigacije. Učitavanjem ove forme prikazuju se svi radni nalozi koji imaju status "Završeno". Ovdje se ne mogu uređivati više radni nalozi nego se mogu samo izbrisati po potrebi. Također, radni nalozi se mogu pretraživati po ID-u.

**Dijagram slijeda**

![F08 Dijagram slijeda2](https://github.com/user-attachments/assets/a2f46048-a0e9-4388-9529-1c25f33caae4)

**Dijagram klasa**

![F08 Dijagram klasa FINAL](https://github.com/user-attachments/assets/9e4a9cfb-ad3f-4aba-9820-f2d00e1177e6)

**Potrebni dijelovi ERA modela**

![ERA F08 - 2](https://github.com/user-attachments/assets/92463e51-d45a-4bc4-8893-f6914dc9bfd9)

### 6.1.9. Funkcionalnost F09 - Upravljanje vozilima i priključcima

Naziv

Upravljanje vozilima i priključcima

Opis

Korisnik sustava, ako se radi o korisniku s ulogom vlasnik ili administrator, će moći obavljati osnovne radnje dodavanja, ažuriranja, brisanje te detaljni pregled vozila i priključaka određenoga poduzeća. Ovisno o tome što je cilj korisnika otvoriti će formu za prikaz svih vozila ili za prikaz svih priključaka preko koji može izvršiti neku od navedenih funkcionalnosti. Prema odabiru funkcionalnsoti otvoriti će se forma u kojij će ona biti izvršena.

**Dijagram aktivnosti**

![UpravljanjeVozilimaIPrikljuccimaAktivnost](https://github.com/user-attachments/assets/e0ca8ce6-5e91-4dff-add6-13a25dcac5bc)

**Dijagram klasa**

![UpravljanjeVozilimaIPrikljuccimaKlasa](https://github.com/user-attachments/assets/def5149f-96a8-48cf-bbce-2a51155ecf27)

**Potrebni dijelovi ERA modela**

![vozila](https://github.com/user-attachments/assets/6dbb4612-5667-42e5-b312-ab201b4c38ae)

### 6.1.10. Funkcionalnost F10 - Zauzimanje vozila i priključaka

Naziv

Zauzimanje vozila i priključaka

Opis

Svi korisnici sustav imaju prava koristit ovu funkcionalnosti, ali je predviđeno specifično za zaposlenika. Zaposlenik prvo otvara formu za prikaz svih vozila gdje može zauzeti vozilo koje mi je potrebno za obavljanje posla i osloboditi vozilo kada je gotov sa poslom. Ako je zauzeo vozilo aplikacija ga prebacuje na formu gdje su prikazani svi priključci na kojoj zaposlenik odabire koje će priključke spojiti, ako su dostupni, na odabrano vozilo i odspojiti sa odabranog vozila.

**Dijagram aktivnosti**

![PreuzimanjeVozilaIPriključkaAktivnost](https://github.com/user-attachments/assets/7706150b-be5e-4dea-9de5-baecbf531c49)

**Dijagram klasa**

![PreuzimanjeVozilaIPriključkaKlasa](https://github.com/user-attachments/assets/ed4bac52-9974-419c-a224-ec93f94ca8d9)

**Potrebni dijelovi ERA modela**

![vozila](https://github.com/user-attachments/assets/60ee02ea-3412-46de-83c8-9b78ca78fe59)

### 6.1.11. Funkcionalnost F11 - Upravljanje poljima
**Naziv**

Upravljanje poljima

**Opis**

Korisniku se otvara prikaz svih polja poduzeća, te klikom na određeni gumb može brisati, dodavati i uređivati pojedino polje. Prilikom klika na gumb otvara se posebna forma u kojoj korisnik izvršava određenu funkcionalnost Također postoji i opcija za pretraživanje polja po id. Nakon dovršene funkcionalnosti se ažurira prikaz svih polja.

**Dijagram aktivnosti**

![DAK POLJA drawio](https://github.com/user-attachments/assets/3bf1173b-5254-4a46-8ecf-bc0ecb0c8e6e)

**Dijagram klasa**

![DKL POLJA drawio](https://github.com/user-attachments/assets/8c7306b3-0b78-43ab-84ef-49fe24e0bf92)

**Potrebni dijelovi ERA modela**

![ERAMODELPOLJE](https://github.com/user-attachments/assets/e24bd1f8-013a-4005-9388-030ec73df636)

### 6.1.12. Funkcionalnost F12 - Praćenje povijesti polja
**Naziv**

Praćenje povijesti polja

**Opis**

Nakon obavljenog posla na polju korisnici mogu unutar prikaza svih polja kliknuti na gumb povijest polja. Otvara se forma unutar koje korisnici imaju pregled povijesti tog polja. Unutar ove forme korisnici mogu dodavati, brisati ili ažurirati povijest polja klikom na odgovarajući gumb, nakon čega se otvara forma unutar koje obavljaju određenu funkcionalnost. Nakon toga se ažurira prikaz povijesti tog polja. 

**Dijagram aktivnosti**

![DAK POVIJEST POLJA drawio](https://github.com/user-attachments/assets/2acd289d-3fec-46bc-a198-4938e8870255)

**Dijagram klasa**

![DKL POVIJEST POLJA drawio](https://github.com/user-attachments/assets/5d5dd44d-4db5-459e-80a4-4e38c835c794)

**Potrebni dijelovi ERA modela**

![ERAMODELPOVIJEST](https://github.com/user-attachments/assets/67c392a7-5a80-4327-9807-13bd4e632c6a)