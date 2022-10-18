# Követelmények
## Use case-ek felsorolása
## Threat, Risk, Vulnerability Analysis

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


