Ovaj projekat sadrži kompletan opis poslovne logike celokupnog projekta.
Klase su grupisane po sledećim folderima:

1. Interfaces
2. Commands
3. DTO (Data Transfer Object)
4. Email
5. Exceptions
6. Responses
7. Searches

# Interfaces
U ovom folderu se nalaze interfejsi koje će implementirati svaka komanda iz foldera "Commands".

# Commands
U ovom folderu se nalaze generički interfejsi koji definišu ulazne i izlazne tipove za svaku komandu koja se izvršava nad bazom podataka (dohvatanje, brisanje, izmena, unos).

# Data Transfer Objcet - DTO
DTO klase su klase čija je glavna uloga prenos podataka između servera i klijenta. Jedna DTO klasa može da sadrži informacije iz više tabela, sve u zavisnosti šta klijent zahteva odnosno šta sve želi da pošalje. Ključna stvar je da se komunikacija obavlja isključivo na osnovu jednog objekta DTO klase.

# Email
O ovom folderu se nalazi klasa u kojoj je definisan način slanja e-maila klijentu.

# Exceptions
Sadrži izuzetke poslovne logike koji se "bacaju" (throw) prilikom validacije zahteva korisnika.

# Responses
Sadrži klasu koja opisuje koliko zapisa po strani treba da vrati baza podataka na osnovu korisničkog zahteva - paginacija.

# Searches
Sadrzi klasu čiji se objekat prosleđuje serveru prilikom klijentske pretrage. Klijent unosi parametre za pretragu filmova koje će server da obradi i na osnovu istih klijentu vratiti podatke.
