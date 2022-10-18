# Követelmények
## Use case-ek felsorolása
## Threat, Risk, Vulnerability Analysis
A veszélyforrások rendszerezéséhez a STRIDE keretrendszert vesszük alapul, így a következő abuse case-ekkel kell számolni a támadó modell kidolgozása során: 
- Megszemélyesítés (spoofing): 
  - Egy külső szereplő adminisztrátornak adja ki magát és CAFF fájlokat próbál meg törölni vagy a felhasználók személyes adatainak módosításával próbálkozik.
  - Egy külső szereplő egy létező felhasználó nevében CAFF fájlokat próbál meg feltölteni vagy kommentelni próbál már meglévő fájlokhoz.

  <u>Biztonsági megoldás:</u> A weboldalra való belépés regisztrációhoz kötött, a bejelentkezéshez pedig kétfaktoros azonosítás szükséges (jelszó + telefonos azonosítás). Továbbá minden művelet szerep alapú autentikációhoz kötött.
- Tevékenység letagadása (repudiation):
  - Egy admin szerepkörű felhasználó kitöröl egy CAFF fájlt, majd letagadja a tevékenységet.
  - Egy felhasználó kommentet ír, majd letagadja a tevékenységet.

  <u>Biztonsági megoldás:</u> Az egyes use case-ek naplózáshoz kötöttek, amely alapján visszanézhető, hogy az adott felhasználó mikor milyen műveletet végzett el.
- Hamisítás (tampering):
  - Implementációs sérülékenységek kihasználásával megváltoztatják a támadók egyes komponensek viselkedését, például hamis adatokat helyeznek el az adatbázisban.

  <u>Biztonsági megoldás:</u> A kód sebezhetőségének vizsgálata statikus és dinamikus analízis eszközök segítségével.
- Szolgáltatás-megtagadás (denial of service):
  - Túl nagy CAFF fájlt próbál feltölteni a felhasználó a rendszerbe, ezért a művelet sikertelen lesz.

  <u>Biztonsági megoldás:</u> Maximális fájlméret beállítása, és a feltölteni kívánt fájl ellenőrzése minden művelet előtt.
- Információ szivárgás (information disclosure):
  - A támadók hozzáférnek a webszerver és az autentikációs szerver közötti hálózathoz és megpróbálják ellopni a felhasználók jelszavát.

  <u>Biztonsági megoldás:</u> A jelszavak hashelve vannak tárolva mind a tárolás, mind a hálózati kommunikáció során.


# Design
## UML komponens diagram
### A rendszer struktúrája:
A rendszer hat komponensből épül fel. Az első komponens az adatbázis, amelyben három külön táblában lesznek eltárolva a felhasználói adatok, a CAFF fájlok adatai és a hozzáadott kommentek. Egy második komponens a Logger lesz, ide kerülnek eltárolásra a naplózási üzenetek. A User manager komponens a felhasználók kezelésére alkalmas. A kommentek kezelésére és a CAFF fájlokkal végzett műveletekre is egy-egy külön menedzser komponenst veszünk fel. A Parser komponens végül a CAFF fájlok elemzésére használatos.


![Component Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/Component_diagram%20(2).png)
<p align="center">A CAFF fájl menedzsment rendszer komponens diagramja UMLsec kiterjesztéssel</p>


### A felhasználók számára kilenc interfészt nyújt a rendszerünk:
* 	**Login**: a felhasználók, szerepkörtől függetlenül, ezen az interfészen keresztül tudnak egy érvényes felhasználónév-jelszó párossal belépni a rendszerbe.
* 	**Register**: ezen az interfészen keresztül lehet a rendszerbe regisztrálni egy új felhasználó névvel.
* 	**User data modify**: az adminisztrátori joggal rendelkező felhasználók ezen az interfészen keresztül tudják módosítani a rendszerbe már regisztrált felhasználók adatait.
* 	**User data query**: minden felhasználó a bejelentkezése után ezen az interfészen keresztül tudja lekérni a saját felhasználói adatait. Az adminisztrátori joggal rendelkező felhasználók más felhasználók adataihoz is hozzáférnek, lekérdezhetik azokat is.
* 	**Comment**: ezen az interfészen keresztül bármilyen felhasználó kommentet adhat hozzá egy adott CAFF fájlhoz. A feltöltött kommentek elmentésre kerülnek a rendszer adatbázisába.
* 	**CAFF delete**: az adminisztrátori joggal rendelkező felhasználók ezen az interfészen keresztül törölhetik az egyes CAFF fájlokat. A CAFF fájlok törlésekor a hozzátartozó kommentek is törlődnek.
* 	**CAFF upload**: mindkét szerepkörbe tartozó felhasználók, ezen az interfészen keresztül tölthetnek fel CAFF fájlokat a rendszerbe. A feltöltött CAFF fájlok elmentésre kerülnek a rendszer adatbázisába.
* 	**CAFF download**: mindkét szerepkörbe tartozó felhasználók, ezen az interfészen keresztül tölthetik le az egyes CAFF fájlokat.
* 	**CAFF search**: mindkét szerepkörbe tartozó felhasználók, ezen az interfészen keresztül egy szűrési szöveget megadva, kereshetnek a rendszerben eltárolt CAFF fájlok között. A szűrt lekérdezés eredményét továbbá megtekinthetik.

## UML szekvencia diagramok
# Tesztelési tervek
## Funkcionális tesztelés
## Biztonsági tesztelés


