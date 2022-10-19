# Követelmények
## Use case-ek felsorolása
 
A duplikáció elkerülése miatt a use case-ek felsorolása a [Design/UML Komponens diagram](https://github.com/sandorjozsef/CAFFEINE/wiki/H%C3%A1zi-feladat-tervez%C3%A9si-f%C3%A1zis#a-felhaszn%C3%A1l%C3%B3k-sz%C3%A1m%C3%A1ra-kilenc-interf%C3%A9szt-ny%C3%BAjt-a-rendszer%C3%BCnk) rész alatt található.

### Use case diagramok

![User Use case Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/user.png)
<p align="center">A standard felhasználó által elérhető funkciók</p>

![Admin use case diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/admin.png)
<p align="center">Az adminisztrátor felhasználó által elérhető funkciók</p>

## Assetek megjelenítése adatfolyam diagramon

![Data flow diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/dataflow.png)
<p align="center">Az alkalmazás adatfolyam diagramja</p>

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

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/regSuccess.png)
<p align="center">Sikeres regisztráció</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/regFail1.png)
<p align="center">Sikertelen regisztráció: felhasználó már létezik</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/regFail2.png)
<p align="center">Sikertelen regisztráció: érvénytelen email vagy jelszó</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/loginSuccess.png)
<p align="center">Sikeres felhasználó bejelentkezés</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/loginFail1.png)
<p align="center">Sikertelen felhasználó bejelentkezés: hibás email vagy jelszó</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/loginFail2.png)
<p align="center">Sikertelen felhasználó bejelentkezés: invalid 2-factor token</p>

![CAFF Comment Failure Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/modify_user_data_admin.png)
<p align="center">Felhasználói adatok módosítása admin jogosultságokkal</p>

![CAFF Comment Failure Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/modify_user_data_success.png)
<p align="center">Saját felhasználói adatok sikeres módosítása</p>

![CAFF Comment Failure Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/modify_user_data_fail.png)
<p align="center">Nem a saját felhasználó adatainak sikertelen módosítása</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/downloadSuccess%20(2).png)
<p align="center">Sikeres CAFF letöltés</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/downloadFail1.png)
<p align="center">Sikertelen CAFF letöltés adatbázis hiba miatt</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/downloadFail2%20(2).png)
<p align="center">Sikertelen CAFF letöltés parser hiba miatt</p>


![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/searchSuccess.png)
<p align="center">Sikeres CAFF keresés</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/searchFail1.png)
<p align="center">Sikertelen CAFF keresés adatbázis hiba miatt</p>

![Sequence Diagram](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/searchFail2.png)
<p align="center">Sikertelen CAFF keresés parser hiba miatt</p>

![CAFF Upload Successful Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/caffUploadSuccessful.png)
<p align="center">Sikeres CAFF feltöltés és mentés</p>

![CAFF Upload Failure Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/caffUploadFailure.png)
<p align="center">Sikertelen CAFF feltöltés, parse-olási hiba</p>

![CAFF Delete Successful Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/caffDelete.png)
<p align="center">Sikeres CAFF törlése a kommentekkel együtt</p>

![CAFF Comment Successful Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/commentSuccessful.png)
<p align="center">Létező CAFF kommentelése</p>

![CAFF Comment Failure Sequence](https://github.com/sandorjozsef/CAFFEINE/blob/main/Pictures/commentFailure.png)
<p align="center">Nem létező CAFF kommentelése</p>

# Tesztelési tervek
## Funkcionális tesztelés
A tesztelés ezen szakaszában a use-case diagramon feltüntetett funkcionális követelményeket fogjuk letesztelni manuálisan. Admin oldalról a user management funkcionális ellenőrzése, User oldalról pedig a CAFF fájlkezelés és az ehhez tartozó kommentelési lehetőségek ellenőrzése fog ebbe a tesztcsoportba tartozni. 
## Biztonsági tesztelés
Kódolási konvenciók:
- Elnevezési konvenciók:  
Saját, beszédes azonosítók használata, osztály, property, függvénynevek nagybetűvel, változónevek kisbetűvel, lehetőleg camelCase névkonvenciót alkalmazva. 
- Tördelési konvenciók:  
Minden fizikai sorba egy logikai sor kerül. A nagyon hosszú logikai sorok tördelése több fizikai sorba, a kód áttekinthetőségét szem előtt tartva. Több azonos típusú változó bevezetése esetén mindegyik külön sorba kerül. Hosszú műveletsorok és több részfeltételből álló összetett feltételek külön sorba tagolása. 
- Nyelvi konvenciók:  
Kizárólag angol nyelvű elnevezések használata, kerüljük a nyelvek keveredését az egységesebb forma érdekében. 
- Kommentelési konvenciók:  
Ha lehet egysoros, rövid, lényegretörő kommentek alkalmazása. Egyértelműen kikövetkeztethető dolgok kommentelésének kerülése. A kommentek nyelve is lehetőleg angol legyen. 
- Egyéb kódolási konveniók:  
A változókat lehetőleg mindig a blokk elején, együtt vezessük be. Deklarálással együtt kezdőértékek beállítása praktikus lehet. Logikai kifejezéseknél teljes zárójelezés használata akkor is, ha a nyelv nem követeli ezt meg. A behúzások mértéke egy tabulátor. A jobb áttekinthetőség érdekében üres sorok beszúrásával tagolható a programkód. 

Statikus tesztelés:
 
A statikus elemzéshez a Sonar által fejlesztett SonarLint eszközt fogjuk használni, amely segítségével fejlesztés közben segítséget kaphatunk az esetleges biztonsági problémák feltérképezéséhez, valamint használatával jól áttekinthető, kódolási konvenciókat figyelembe vevő, könnyen karbantartható kód készíthető. 

Dinamikus tesztelés:
 
A natív parser teszteléséhez a Valgrind eszközt fogjuk felhasználni, amely elsősorban memóriaszivárgás érzékeléshez és teljesítményméréshez nyújt segítséget a komponens tesztelési folyamatában. Kiemelten fontos a tesztelés ezen fázisa, hiszen ez a komponens felel a beérkező fájlok feldolgozásáért, amely potenciálisan a legnagyobb veszélyforrás lehet az alkalmazás használata közben. 


