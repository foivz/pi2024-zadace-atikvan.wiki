  <h1 align="center">Specifikacija dizajna programskog proizvoda </h1>
<h2 align="center"> Sustav za praćenje narudžbi u studentskom restoranu <h2>

<p align="right">
Kolegij: Programsko inženjerstvo <br>
Akademska godina: 2023/2024 <br>
Autor: Ada Tikvan <br>
Datum: 20/4/2024 <br>

# 2.1. Opis slučajeva korištenja
Na dijagramu slučajeva korištenja prikazani su slučajevi korištenja i njihov međusobni odnos. Središnji dio dijagrama predstavlja sustav Studentski recenziraj koji je u interakciji i sa studentima i sa zaposlenicima menze. Njihova se interakcija sa sustavom razlikuje sve do trenutka kada studenti recenziraju svoju narudžbu nakon čega se ocjena sprema u bazu podataka iz koje sustav kasnije napravi statističke izvještaje potrebne zaposlenicima menze.
![slučaj korištenja](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/bfedb162-061f-43f0-b330-10ad58b943ad)


# 2.2. Specifikacija slučaja korištenja Ocjenjivanje narudžbe

## 2.2.1. Detaljna specifikacija slučaja Ocjenjivanje narudžbe
Naziv| Opis
-|-
Naziv | Ocjenjivanje narudžbe
Kratki opis | Nakon što narudžba ima status "Posluženo" u aplikaciji studentu se omogućuje recenziranje narudžbe, odnosno ocjenjivanje ocjenom 1 do 5 i neobaveznim dodatnim komentarom.
Sudionici | Studenti
Okidači | Studenti naručuju jedan od tri dnevna menija koji kasnije ocjenjuje.
Preduvjet | Narudžba ima status "Posluženo" u aplikaciji.
Stanje sustava nakon uspješnog izvršenja | Recenzija studenta pohranjena je u bazu podataka.
Iznimke | Student nije recenzirao narudžbu unutar 24 sata od posluživanja.
Stanje sustava nakon pojave iznimke | Studentu se onemogućava recenziranje narudžbe i nema novih podataka u bazi.
Standardni proces | (1) Student se prijavljuje u aplikaciju. (2) Student odabire jedan od tri dostupna menija. (3) Student prati status svoje narudžbe putem aplikacije. (4) Student preuzima narudžbu kada ona ima status "Jelo pripremljeno". (5) Student može recenzirati narudžbu kada ona ima status "Posluženo". (6) Student recenzira narudžbu ocjenom 1-5 i neobaveznim dodatnim komentarom. (7) Sustav sprema studentovu recenziju u bazu podataka. (8) Sustav zaključava mogućnost recenziranja 24 sata nakon posluživanja.
Alternativni proces |  (1-6) Kao standardni proces, (6') Student ne recenzira narudžbu. (7') Sustav ne sprema nikakve nove podatke u bazu. (8') Sustav onemogućuje recenziranje narudžbe nakon što ona nije ocjenjena unutar 24 sata.

## 2.2.2. Skice ekrana uključenih u Ocjenjivanje narudžbe
![p11 (1)](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/27602776-440a-4572-bb6e-8bc19ca37f12)
![pi4](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/69ff84d9-dd19-4808-bd5f-a6376efeb1a6)

## 2.2.3. Dijagram slijeda Ocjenjivanje narudžbe
![ds2](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/5771b79a-b81b-400e-bb35-4643c4951ddc)

Student započinje slijed pritiskom na gumb "Ostavi recenziju", sustav tada provjerava ima li narudžbi za recenziju. Ako ima on nju prikazuje i student ostavlja recenziju, odnosno ocjene za okus, količinu i dodatni komentar. Pritiskom na gumb "Recenziraj" unosi se nova recenzija i uspostavlja veza s bazom podataka. Nakon uspostave veze, recenzija se dodaje u repozitorij recenzija i pohranjuje u bazu podataka nakon čega se veza prekida. Ukoliko je recenzija unesena student dobije poruku o unesenoj recenziji, a u suprotnom nema unesene recenzije.
## 2.2.4. Dijagram aktivnosti Ocjenjivanje narudžbe
![aktivnost1_novo](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/32f82466-aa29-48cf-923e-13932e083bee)

Interakciju u dijagramu aktivnosti započinje student. On u sustavu odabire jedan meni. Nakon odabira sustav otvara sučelje za praćenje statusa narudžbe. Sustav mijenja statuse narudžbe. Ukoliko je status narudžbe "Posluženo" sustav omogućuje recenziranje studentu, a sve dok nije taj status sustav prikazuje daljnje statuse narudžbe i onemogućuje recenziranje. Nakon što narudžba ima status "Posluženo", student odabire narudžbu koju želi recenzirati. U slučaju da student pritisne gumb "Odustani", sustav ne pohranjuje nikakve nove podatke za tu narudžbu (null). Ako student želi recenzirati narudžbu prvo daje ocjenu da okus pa za količinu. Uz ocjene, student može napisati i komentar, a ako ne želi ostavlja prazno polje. U završnom koraku student pritišće gumb "Recenziraj" pri čemu sustav pohranjuje recenziju.




## 2.2.5. Dijagram klasa Ocjenjivanje narudžbe
![nova_klasa1](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/0cb2afcd-a37f-4335-96cd-1bfd8548bfa1)

Dijagram klasa Ocjenjivanje narudžbe sadrži 6 klasa podataka.  Između klase Osoba i Student imamo generalizaciju jer je klasa Osoba poopćenje. Klasa Student sadrži JMBAG i lozinku jer student pri ulasku u sustav se mora registrirati. Nakon registracije on ostavlja recenziju koja ne bi postojala bez da ju student stvori. Recenziju ostavlja na temelju zadovoljstva svoje narudžbe koja se sastoji od jednog odabranog menija. Ukoliko recenzija postoji, ona se dohvaća i sprema u repozitorij s recenzijama.

# 2.3. Specifikacija slučaja korištenja Izvještaj o studentskim recenzijama

## 2.3.1. Detaljna specifikacija slučaja korištenja Izvještaj o kvaliteti menze
 
Naziv| Opis
-|-
Naziv | Izvještaj o kvaliteti menze
Kratki opis | Sustav izrađuje izvještaj o kvaliteti menze u obliku statistike na temelju u bazu pohranjenih studentskih recenzija narudžbi. Nakon izrade izvještaja, njime se koriste zaposlenici menze. Oni prema izvještaju mogu donijeti nove odluke za poboljšanje menze.
Sudionici | Studenti, zaposlenici menze.
Okidači | Studenti recenziraju narudžbe u sustavu koje nadalje sustav pretvara u izvještaj.
Preduvjet | Sustav je u bazu podataka pohranio studentske recenzije.
Stanje sustava nakon uspješnog izvršenja | Izrađen izvještaj o studentskim recenzijama kojega koriste zaposlenici menze u svrhu poboljšanja rada menze.
Iznimke | U sustavu nema pohranjene niti jedne recenzije.
Stanje sustava nakon pojave iznimke | Sustav ne izrađuje izvještaj o studentskim recenzijama.
Standardni proces | (1) Studenti recenziraju narudžbe unutar 24 sata od njezinog posluživanja. (2) U bazu podataka sustava pohranjuju se novi podaci. (3) Na temelju recenzija, sustav izrađuje izvještaj o studentskim recenzijama. (4) Zaposlenici menze  koristite se izvještajima u svrhu poboljšanja kvalitete i rada.
Alternativni proces | (1') Studenti ne recenziraju narudžbe unutar 24 sata od njezinog posluživanja. (2')  U bazu podataka sustava se ne pohranjuju novi podaci. (3') Sustav ne izrađuje novi izvještaj jer nema prethodni preduvjet. (4') Zaposlenici menze ne mogu se koristiti izvještajima u svrhu poboljšanja kvalitete i rada.

## 2.3.2. Skice ekrana uključenih u Izvještaj o kvaliteti menze
![p10png](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/c29dddb7-8e95-4340-b496-009fcd3b7f84)

![pi8 drawio](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/ad437d0f-20f6-49e1-8b98-a4a042f6feb7)

## 2.3.3. Dijagram slijeda Izvještaj o kvaliteti menze
![ds1](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/2434af72-328f-4c5e-b19d-f9c3a99c9f5b)

Zaposlenik menze se prijavljuje u sustav, a sustav mu nudi prikaz svih dostupnih izvješća. Zaposlenik bira Izvještaj o kvaliteti menze nakon čega sustav prikazuje sve recenzije u repozitoriju i uspostavlja se veza s bazom podataka. Baza podataka dohvaća sve recenzije ako ih ima i prekida se veza s njom. Nakon toga se izrađuje izvješće na temelju recenzija koje se prikazuje u sustavu zaposleniku.
## 2.3.4. Dijagram aktivnosti Izvještaj o kvaliteti menze
![dijagram aktivnosti 2](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/e293cbc2-7054-4fd6-a0c4-014fe8d69c0e)

Interakciju u dijagramu aktivnosti započinje zaposlenik menze prijavom u sustav. Nakon prijave odabire gumb na kojem se nalazi Izvještaj o kvaliteti menze. Sustav otvara sučelje za izvještaj. Novi se izvještaj izrađuje tako da prvo dohvaća nove recenzije. Ako novih recenzija nema, sustav ispisuje poruku o nepostojanju novih izvještaja. Ako pak one postoje, sustav obrađuje nove recenzije i izrađuje novi izvještaj. Rezultat ove aktivnosti je prikazivanje novog izvještaja kojeg zaposlenici menze dobivaju na korištenje u svrhu poboljšanja kvalitete menze.

## 2.3.5. Dijagram klasa Izvještaj o kvaliteti menze
![nova klasa2](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/c42de759-3ca5-4d39-bb09-726fa31f861c)

 Dijagram klasa Izvještaj o kvaliteti menze sadrži četiri klase. Kao i u prethodnom dijagramu klasa, između klasa Osoba i Zaposlenik imamo generalizacije jer je klasa Osoba poopćenje. Klasa zaposlenik zahtjeva nove izvještaje koji prikazuju jelo i njegovu ocjenu na temelju pohranjenih recenzija u repozitoriju.

# 2.4. Kompletan dijagram klasa
![nova klasa3](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/8286b7d1-c096-4110-8699-321cc57bbd0c)


# 2.5. Kompletan model podataka (ERA dijagram)


![ERA ](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/d57d3570-b0f1-403a-8091-eb1cc4cffb34)


ERA dijagram sadrži šest entiteta. Jedan zaposlenik menze unosi menije u formu, a svaki se meni sastoji od juhe, glavnog jela, priloga i deserta. Nadalje, meniju koji odabire student pridružuje se njegov JMBAG radi povezivanja studenta s menijem. Jedan meni može dobiti više recenzija koje sadržavaju ocjenu za okus i količinu i neobavezni dodatni komentar. Također, meni može dobiti više recenzija od više studenata pa je bitno naznačiti za svaku recenziju na kojeg se studenta i meni odnosi. Jedan meni se može pojaviti u više izvještaja. Izvještaj sadrži podatke koje je ocjene preko recenzija dobio koji meni.
