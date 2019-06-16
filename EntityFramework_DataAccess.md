U ovom projektu je ostvarena konekcija sa bazom podataka koja se nalazi na SQL Serveru.

Kako bi manipulacija celokupnom bazom podataka bila omogućena putem koda, u projektu su naknadno instalirane sledeće biblioteke (ekstenzije):

1. Microsoft.EntityFrameworkCore
2. Microsoft.EntityFrameworkCore.SqlServer 
3. Microsoft.EntityFrameworkCore.Design
4. Microsoft.EntityFrameworkCore.Tools

DbContext klasa je sastavni deo EF-a. Instanca DbContext-a predstavlja osnovni objekat za rad sa bazom podataka - objekat
baze podataka. Preko njega se podaci dodaju, menjaju, brišu i dohvataju iz baze.
