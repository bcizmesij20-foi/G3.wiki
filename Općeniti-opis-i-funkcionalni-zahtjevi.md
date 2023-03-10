# 2. Općeniti opis
## 2.1. Perspektiva proizvoda
Softversko rješenje kao takvo je u potpunosti samostalno te je zamjena za sadašnje korištenje tablica koje služe za evidentiranje bodova. 

## 2.2. Funkcije proizvoda 
Funkcije ovog softverskog rješenja su ograničavanje pristupa podacima(kako na primjer studenti ne bi mogli pristupati samom softverskom rješenju). Također, unos studenata, evidentiranje bodova, predlaganje ocjene te prikaz svih rezultata kontinuiranog praćenja.

## 2.3. Karakteristike korisnika
Softversko rješenje namijenjeno je za nastavnike na kolegiju "Programsko inženjerstvo". Svi nastavnici imaju ista prava i mogućnost korištenja istih funkcija softverskog rješenja, to jest svi nastavnici imaju mogućnost korištenja kompletnog sustava.

## 2.4. Ograničenja
Kao ograničenje kod stvaranja softverskog rješenja potrebno je poštovati GDPR odredbe.

## 2.5. Pretpostavke i ovisnost
Ne postoje nikakve dodatne pretpostavke i ovisnosti.
   
## 2.6. Ostalo
Ne postoje nikakvi ostali aspekti.

# 3. Funkcionalni zahtjevi

Identifikator | Funkcionalni zahtjev - 1 
------------  | ------------------- 
Zahtjev | Softversko rješenje će dozvoliti pristup samo ovlaštenim osobama, nastavnicima kolegija "Programsko inženjerstvo". 
Obrazloženje  | Softversko rješenje je namijenjeno nastavnicima kolegija "Programsko inženjerstvo" te će dopustiti samo njima da pristupe sustavu.
Način provjere | Provjera će biti obavljena na način da će se unijeti podaci, kao što su korisničko ime i lozinka, neovlaštene osobe te će pristup biti odbijen. Pri unošenju podataka ovlaštene osobe pristup sustavu će biti omogućen.
Prioriteti [1-5]  | 1 
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva 

Identifikator | Funkcionalni zahtjev - 2 
------------  | ------------------- 
Zahtjev | Softversko rješenje će imati funkciju unošenja bodova za svakog pojedinog studenta.
Obrazloženje  | Bodovi će biti evidentirani za svaki element praćenja te će se uzimati u obzir za prijedlog završne ocjene.
Način provjere | Svaki evidentiran bod treba se nalaziti u bazi podataka odnosno pohraniti u bazu podataka.
Prioriteti [1-5]  | 1 
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva 

Identifikator | Funkcionalni zahtjev - 3 
------------  | ------------------- 
Zahtjev | Softversko rješenje će predložiti ocjenu na temelju evidentiranih bodova za svakog pojedinog studenta.
Obrazloženje  | Prijedlog ocjene bit će vidljiv po završetku semestra odnosno po završetku evidentiranja svih bodova potrebnih za ocjenu.
Način provjere | Unošenje svih bodova po svakom elementu praćenja te ručna provjera ispravnosti ocjene u odnosu na definiranu bodovnu skalu.
Prioriteti [1-5]  | 3 
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva 

Identifikator | Funkcionalni zahtjev - 4
------------  | ------------------- 
Zahtjev | Softversko rješenje će imati funkciju unosa ocjene od strane nastavnika.
Obrazloženje  | Nastavnik će, nakon unosa svih bodova, imati mogućnost unosa ocjene koju smatra ispravnom.
Način provjere | Nastavnik kod funkcije unosa ocjene, unosi ocjenu i potvrđuje.
Prioriteti [1-5]  | 2 
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva

Identifikator | Funkcionalni zahtjev - 5
------------  | ------------------- 
Zahtjev | Softversko rješenje će odrediti ima li student uvjete za "potpis".
Obrazloženje  | Nakon evidentiranih svih bodova, softversko rješenje određuje je li student zadovoljio minimalne kriterije na temelju modela praćenja.
Način provjere | Nastavnik upisuje sve bodove za studenta te poznavajući model praćenja provjerava jesu li dana prava za potpis ispravna ili ne.
Prioriteti [1-5]  | 2 
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva  

Identifikator | Funkcionalni zahtjev - 6
------------  | ------------------- 
Zahtjev | Softversko rješenje će prikazati rezultate kontinuiranog praćenja rangirajući ih od najboljih do najslabijih.
Obrazloženje  | Nakon završetka kontinuiranog praćenja u sustavu će biti vidljiv popis svih studenata sa njihovim rezultatima te će biti poredani od najboljeg rezultata prema najslabijem.
Način provjere | Nastavnik provjerava postoji li popis svih studenata te je li najbolji rezultat na vrhu tablice, a najslabiji na dnu iste.
Prioriteti [1-5]  | 5
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva 

Identifikator | Funkcionalni zahtjev - 7
------------  | ------------------- 
Zahtjev | Softversko rješenje će imati mogućnost unosa studenta u sustav.
Obrazloženje  | Student koji je upisan na kolegij "Programsko inženjerstvo" pomoću opcije unosa studenta bit će unesen u sustav za evidentiranje bodova.
Način provjere | Nastavnik će unijeti studenta te on mora biti unesen i pohranjen u bazu podataka.
Prioriteti [1-5]  | 1
Izvor/Porijeklo| Specifikacija korisničkih zahtjeva 

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera neće biti realizirani svih zahtjevi već samo Funkcionalni zahtjev - 1 (Softversko rješenje će dozvoliti pristup samo ovlaštenim osobama, nastavnicima kolegija "Programsko inženjerstvo".), Funkcionalni zahtjev - 2 (Softversko rješenje će imati funkciju unošenja bodova za svakog pojedinog studenta.), Funkcionalni zahtjev - 4 (Softversko rješenje će imati funkciju unosa ocjene od strane nastavnika.) te Funkcionalni zahtjev - 7 (Softversko rješenje će imati mogućnost unosa studenta u sustav.).