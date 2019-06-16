dodatna uputstva za pregledanje, regex

Dobrodošli u LibraryApp.

Ova aplikacija se koristi za kompletnu administraciju biblioteke, te pregledanje knjiga od strane korisnika. Administrator ima mogućnost CRUD operacija nad svim entitetima biblioteke (osim žanrova, jer se u bazi nalazi set početno definisanih žanrova, koje nema potrebe menjati, a nove je redundantno dodavati, no svakako njihov prikaz je administratoru omogućen).
Aplikacija je razdvojena u posebne sloveje, od kojih je Domain najbitniji. Zatim u arhitekturi dolazi Application sloj. Sledeći us EfDataAccess i EfCommands i sloj Applications(WebApp i Api)
Korisnik može pregledati sve postojeće knjige i putem kataloga izlistati samo knjige određenog žanra. 
Aplikacija je rađena code-first pristupom. 
Svaka knjiga ima određen ukupan broj primeraka, i broj slobodnih primeraka koji predstavlja broj primeraka koji se nalaze u biblioteci tj koji nisu uzeti. Takođe, knjiga može imati više žanrova (tabela BookGenres). Kada se napravi rezervacija za knjigu ili više knjiga (ovo je u tabeli BookReservations), čeka se da korisnik dođe fizički u biblioteku i preuzme knjige, prilikom čega bibliotekar koji ima sva prava na index stranici za prikaz svih rezervacija (/books) ima link "TookABook", na koji, kada klikne, programskom logikom sve knjige koje su vezane za tu rezervaciju imaju smanjenu vrednost za jedan za polje availableCount, i korisniku stiže mejl do kada treba da vrati knjigu/e (3 nedelje od trenutka kada je uzeo). Ovo nije isto što i dateCreated i expiryDate rezervacije, ovi označavaju samo trajanje jedne rezervacije, dok su dateTook i dateToReturn datumi vezani za uzimanje i vraćanje knjiga, respektivno. 
Web aplikacija je rađena MVC-jem i omogućava CRUD operacije nad svim entitetima. 
Api je namenjen isključivo administratoru i omogućava CRUD operacije nad svim entitetima, u slučaju hvatanja izuzetaka ili grešaka, vraćaju se odgovarajući statusni kodovi. Takođe, prilikom prikaza sadržaja tabela (npr, /books), moguće je filtrirati sadržaj po određenim kriterijumima.
Prilikom unosa bilo kog entiteta, serverskom validacijom se proverava da li uneta vrednost zadovoljava kriterijume (recimo, opis knjige ne sme prelaziti 1000 karaktera).
Takođe, poslovnim pravilima se proverava, prilikom unosa, da li takvi entiteti već postoje, recimo, ne sme se dodati knjiga čiji naziv već postoji, itd.
U API-ju, paginacija postoji za prikaz svih kjiga (/api/books).
U Swagger-u je opisano na koji način je potrebno uneti iz body-ja json string.

Link slike dizajna baze podataka:

![Dizajn baze podataka](https://i.postimg.cc/MHHP4Lv9/db.png)

