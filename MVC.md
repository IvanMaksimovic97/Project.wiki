# MVC
MVC je glavni sloj projekta za komunikaciju servera i klijenta pored API-ja. Sadrži foldere Controllers, Models, Views.

Folder Views sadrži folder sa nazivom kontrolera u kom se nalaze cshtml stranice za svaki View.

Kontroler je klasa u kojoj su definisani metodi(funkcije) koji će biti pozvani u zavisnosti od vrste HTTP zahteva.

HTTP zahtev se šalje URL adresom primer: http://Movies.

U svakoj metodi se nalazi pozvana komanda iz EfCommands sloja implementacije poslovne logike. Po završetku metode, klijentu se vraća odgovarajući "View" u zavisnosti od zahteva i da li se izvršio.

Za razliko od API-ja, MVC ima ugradjen korisnički interfejs kojeg kod sam generiše na osnovu DTO klase.

# Primer Insert
Korisnik unosi podatke za novi film i bira glumce iz liste koji glume u tom filmu.
Podaci se pre slanja validiraju anotacijama, ukoliko su validni prosleđuju se serveru, u suprotnom korisniku se ispisuje greška ispod polja.

![insert](https://i.ibb.co/f4WwQ4H/cm.png)

kontroler

![create](https://i.ibb.co/JFMW5qz/cmm.png)