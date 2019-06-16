# API
API je glavni sloj projekta za komunikaciju servera i klijenta. Sadrži folder Controllers.

# Controllers
Ovaj folder sadrži kontroler za glavne tabele u bazi podataka po jedan za svaku.

Kontroler je klasa u kojoj su definisani metodi(funkcije) koji će biti pozvani u zavisnosti od vrste HTTP zahteva.

HTTP zahtev se šalje URL adresom primer: **http://api/movies**.

U svakoj metodi se nalazi pozvana komanda iz EfCommands sloja implementacije poslovne logike.
Po završetku metode, klijentu se vraća odgovarajući HTTP statusni kod koji ukazuje da li zahtev uspešno izvršen ili se desila neka greška.

U projekat je ubačena Swagger specifikacija koja pravi korisnički interfejs na osnovu metoda kontrolera i omogućava olakšano slanje zahteva serveru.

# Primer
Korisnik unosi parametre po kojoj želi da izvrši pretragu. Ukoliko ne unese dohvatiće se svi filmovi.

![getyahtev](https://i.ibb.co/34rLXsY/getzahtev.png)

Nakon klika na Execute zahtev se šalje serveru putem URL adrese **http://localhost:49891/api/Movies**.
Na osnovu rute poziva se određena metoda kontrolera.

![ctr](https://i.ibb.co/2hNwLHm/ctr.png)

Po završetku metode ukoliko se nije desila greška, korisniku se vraćaju podaci u formatu JSON-a i HTTP statusni kod 200 koji označava da je zahtev primljen i uspešno obrađen.

![respnonsejson](https://i.ibb.co/k50WkFR/response.png)

# Primer 2 - Delete
Korisnik unosi id filma kojeg želi da obriše

![ddl](https://i.ibb.co/jGjdqL3/delete.png)

metoda kontrolera

![cdelete](https://i.ibb.co/m9V10Qg/cdelete.png)

Uspešno odrađen Delete

![sccss](https://i.ibb.co/C2zxzkv/delete204.png)