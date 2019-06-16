# Projekat implementacije poslovne logike

Sadrži komande za crud operacije za sve tabele u bazi podataka (dohvatanje, brisanje, izmena, unos).

Svaka komanda implementira interfejs koji joj odgovara imenom, ulaznim i izlaznim tipovima podataka sa kojim radi, nalaze u Application.Commands...

Kada korisnik pošalje zahtev serveru, poziva se odgovarjuća komanda koja će obraditi podatke, vratiti ih nazad korisniku ili izvršiti neku izmenu nad bazom podataka u zavisnosti od samog zahteva.