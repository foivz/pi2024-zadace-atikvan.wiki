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

## 2.2.4. Dijagram aktivnosti Ocjenjivanje narudžbe
![dijagram aktivnosti 1](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/2e673400-c345-4549-ab65-321764dda837)

## 2.2.5. Dijagram klasa Ocjenjivanje narudžbe
![dijagram klasa 1](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/a29da090-8017-402c-b113-ce26cba36d68)

# 2.3. Specifikacija slučaja korištenja Izvještaj o studentskim recenzijama

## 2.3.1. Detaljna specifikacija slučaja korištenja Izvještaj o studentskim recenzijama 
 
Naziv| Opis
-|-
Naziv | Izvještaj o studentskim recenzijama.
Kratki opis | Sustav izrađuje izvještaj o studentskim recenzijama u obliku statistike na temelju u bazu pohranjenih studentskih recenzija narudžbi. Nakon izrade izvještaja, njime se koriste zaposlenici menze. Oni prema izvještaju mogu donijeti nove odluke za poboljšanje menze.
Sudionici | Studenti, zaposlenici menze.
Okidači | Studenti recenziraju narudžbe u sustavu koje nadalje sustav pretvara u izvještaj.
Preduvjet | Sustav je u bazu podataka pohranio studentske recenzije.
Stanje sustava nakon uspješnog izvršenja | Izrađen izvještaj o studentskim recenzijama kojega koriste zaposlenici menze u svrhu poboljšanja rada menze.
Iznimke | U sustavu nema pohranjene niti jedne recenzije.
Stanje sustava nakon pojave iznimke | Sustav ne izrađuje izvještaj o studentskim recenzijama.
Standardni proces | (1) Studenti recenziraju narudžbe unutar 24 sata od njezinog posluživanja. (2) U bazu podataka sustava pohranjuju se novi podaci. (3) Na temelju recenzija, sustav izrađuje izvještaj o studentskim recenzijama. (4) Zaposlenici menze  koristite se izvještajima u svrhu poboljšanja kvalitete i rada.
Alternativni proces | (1') Studenti ne recenziraju narudžbe unutar 24 sata od njezinog posluživanja. (2')  U bazu podataka sustava se ne pohranjuju novi podaci. (3') Sustav ne izrađuje novi izvještaj jer nema prethodni preduvjet. (4') Zaposlenici menze ne mogu se koristiti izvještajima u svrhu poboljšanja kvalitete i rada.

## 2.3.2. Skice ekrana uključenih u Izvještaj o studentskim recenzijama
![p10png](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/c29dddb7-8e95-4340-b496-009fcd3b7f84)
![pi8 drawio](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/d9af6744-9876-4a11-838b-73eedffe207e)

## 2.3.3. Dijagram slijeda Izvještaj o studentskim recenzijama

## 2.3.4. Dijagram aktivnosti Izvještaj o studentskim recenzijama
![dijagram aktivnosti 2](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/e293cbc2-7054-4fd6-a0c4-014fe8d69c0e)

## 2.3.5. Dijagram klasa Izvještaj o studentskim recenzijama
![dijagram klasa 2](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/465ec641-7151-421e-87fd-6157736c535b)

# 2.4. Kompletan dijagram klasa
![Kompletan dijagram klasa](https://github.com/foivz/pi2024-zadace-atikvan/assets/162182089/3ea68d96-3bdb-420a-b473-2df22dc54238)

# 2.5. Kompletan model podataka (ERA dijagram)


