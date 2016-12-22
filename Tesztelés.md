## Felhasználói felület tesztek

### Selenium IDE

**Az UI tesztek a [Selenium IDE](https://addons.mozilla.org/hu/firefox/addon/selenium-ide/) Firefox pluginnel készültek, és ezzel el is indíthatók.**
Ez egy olyan rendszer, ami felhasználói tevékenységet szimulál a böngészőben (pl. kattintás, gépelés, stb).

Adjuk hozzá a Firefoxhoz a fenti bővítményt. A bővítmény ablakában a _Base URL_ helyére írjuk be az app URL-jét (alapesetben `http://localhost:3333/`).

**Tesztek futtatásához** először nyissunk meg egy test suit-ot a `tests/selenium` könyvtárból: _Fájl_ >> _Open Test Suite_  
(a kiterjesztés nélküli fájlok a suite-ok, a .html fájlok pedig a test case-ek)

A bal oldali listában megjelennek a test case-ek. A _Play entire test suite_ gombbal lejátszhatjuk az összeset egymás után, a _Play current test case_ gomb pedig az aktuálisan
kijelölt teszteset elindítására szolgál.

### Tesztek

* `login-tests`: a login ablak és a bejelentkezés tesztelése
  - **Modal**: a login modal megjelenítése, eltűntetése
  - **Bad login**: hibás bejelentkezés esetén hibaüzenet megjelenése, majd eltűnése
  - **Login**: sikeres bejelentkezés esetén az üzenet megjelenése, majd a felső menüsor megváltozása
* `keyword-tests`: a kulcsszó ajánló mező tesztelése (legyünk bejelentkezve adminként!)
  - **Keywords default state**: oldalbetöltéskor a mentett kulcsszavak megjelenése, és az ajánlottak megjelenése a listában
  - **Keyword suggestion**: gépelés közben meglévő kulcssazavak ajánlása
  - **Add keywords**: kulcsszó hozzáadása listából (kattintással), majd egy nemlétező kulcsszó hozzáadása a mezőből való kikattintással (blur)
* `upload-tests`: a feltöltő űrlap tesztelése (legyünk bejelentkezve adminként!)
  - **Add-remove fields**: feltöltő mezők hozzáadása, törlése