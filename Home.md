1.

|Identifikator |    FZ-1
|------------- | --------------------- |
|Zahtjev    | Softver treba imati prijavu za pristup aplikaciji |
|Obrazloženje |  Softver treba ograničiti pristup aplikaciji neautoriziranim osobama tako da pri pokretanju zahtijeva korisničko ime i lozinku. Pri unosu ispravnih podataka korisniku se dopušta ulazak u aplikaciju. Svaki korisnik se prijavljuje jedinstvenim identifikatorom koji će biti zabilježen kad radi unos i promjenu podataka. Ovisno o prijavi, korisnik ima pristup predmetima za koje ima ovlasti. Unos krivih podataka javlja grešku, nakon 10 krivih unosa, korisnički račun se zaključava te mu više nije moguće pristupiti dok to administrator ne omogući, unos ispravnih podataka resetira brojač na nulu.|
|Način provjere    | Pokretanje aplikacije i unos ispravnog korisničkog imena i lozinke pokreće aplikaciju, aplikacija prikazuje predmete za koje korisnik ima ovlasti i kod uređivanja podataka zabilježena je promjena s korisnikovim imenom. Pokretanje aplikacije i unos neispravnih podataka javlja grešku te traži ponovni unos podataka za prijavu. Pokretanje aplikacije i unos neispravnih podataka 10 puta zaključava aplikaciju i ne dozvoljava ponovni pokušaj prijave. |
|Prioritet [1-5]    | 1 |
|Izvor   | Korisnički zahtjevi|