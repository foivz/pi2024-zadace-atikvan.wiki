  <h1 align="center">Specifikacija dizajna programskog proizvoda </h1>
<h2 align="center"> Sustav za praćenje narudžbi u studentskom restoranu <h2>

<p align="right">
Kolegij: Programsko inženjerstvo <br>
Akademska godina: 2023/2024 <br>
Autor: Ada Tikvan <br>
Datum: 20/4/2024 <br>

# 2.1. Opis slučajeva korištenja
Na dijagramu slučajeva korištenja prikazani su slučajevi korištenja i njihov međusobni odnos. Središnji dio dijagrama predstavlja sustav Studentski recenziraj koji je u interakciji i sa studentima i sa zaposlenicima menze. Njihova se interakcija sa sustavom razlikuje sve do trenutka kada studenti recenziraju svoju narudžbu nakon čega se ocjena sprema u bazu podataka iz koje sustav kasnije napravi statističke izvještaje potrebne zaposlenicima menze.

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
Standardni proces | (1) Student se prijavljuje u aplikaciju. (2) Student odabire jedan od tri dostupna menija. (3) Student prati status svoje narudžbe putem aplikacije. (4) Student preuzima narudžbu kada ona ima status 
Alternativni proces | e

## 2.2.2. Skice ekrana uključenih u Ocjenjivanje narudžbe

## 2.2.3. Dijagram slijeda Ocjenjivanje narudžbe

## 2.2.4. Dijagram aktivnosti Ocjenjivanje narudžbe

## 2.2.5. Dijagram klasa Ocjenjivanje narudžbe

# 2.3. Specifikacija slučaja korištenja Izvještaj o studentskim recenzijama

## 2.3.1. Detaljna specifikacija slučaja korištenja Izvještaj o studentskim recenzijama 
 
Naziv| Opis
-|-
Naziv | Sustav će omogućiti odabir jednog od tri dnevna menija studentima.
Kratki opis | Zaposlenik menze ručno unosi tri dnevna menija koja je izvukao iz baze podataka. Studenti mogu naručiti jedan cijeli meni.
Sudionici | Svaki dnevni meni treba biti pohranjen u bazu podataka i vidljiv na aplikaciji od 11 do 20 sati nakon čega se briše.
Okidači | 1
Preduvjet | Korisnički zahtjevi, voditelj menze
Stanje sustava nakon uspješnog izvršenja | a
Iznimke | e
Stanje sustava nakon pojave iznimke | e
Standardni proces | r
Alternativni proces | e

## 2.3.2. Skice ekrana uključenih u Izvještaj o studentskim recenzijama

## 2.3.3. Dijagram slijeda Izvještaj o studentskim recenzijama

## 2.3.4. Dijagram aktivnosti Izvještaj o studentskim recenzijama

## 2.3.5. Dijagram klasa Izvještaj o studentskim recenzijama

# 2.4. Kompletan dijagram klasa

# 2.5. Kompletan model podataka (ERA dijagram)


