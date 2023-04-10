| Scenarij           |
| ------------------ |
| Naslov             | S09_Dodavanje vrijednosti za metalne prozore |
| Svrha              | Osigurati da dodavanje vrijednosti u stavke panela „Proračun otvora“ radi ispravno, bez grešaka i u skladu s očekivanjem. |
| Preduvjeti         | Postoji barem jedan otvor dodan prema proračunu te je materijal okvira metal. |
| Testni slučajevi   |
| ID                 | S09_C01 |
| Opis               | Unos dimenzije metalnog okvira |
| Preduvjeti         | Odabran je metalni otvor s prikaza unesenih otvora. |
| Koraci testiranja  | 1\. Korisnik u sedmoj grupi stavki na panelu „Proračun otvora“ odabire stavku „d1[mm]“<br>2\. Korisnik unosi vrijednost veću ili jednaku od 4. |
| Očekivani rezultat | Stavka poprima unesenu vrijednost. |
| ID                 | S09_C01 |
| Opis               | Unos neispravne dimenzije metalnog okvira |
| Preduvjeti         | Odabran je metalni otvor s prikaza unesenih otvora. |
| Koraci testiranja  | 1\. Korisnik u sedmoj grupi stavki na panelu „Proračun otvora“ odabire stavku „d1[mm]“<br>2\. Korisnik unosi vrijednost manju od 4 ili veću od 2,147,483,647 |
| Očekivani rezultat | Stavka ne poprima unesenu vrijednost. |