**Tartalom**

1. [Form validáció kliensoldalon](#form-validáció)
2. [Név és email ellenőrzése](#név-és-email-ellenőrzése)
3. [Törlés, like, force private](#törlés-like-force-private)
4. [Fájlfeltöltő mezők hozzáadása](#fájlfeltöltő-mezők-hozzáadása)
5. [Feltöltés folyamatának kijelzése](#feltöltés-folyamatának-kijelzése)
6. [Kulcsszó ajánló lista](#kulcsszó-ajánló-lista)
7. [Ajax login](#ajax-login)

A `master.njk`-ba bekerült egy blokk a szkripteknek, és egy blokk a stílusoknak.

## Form validáció kliensoldalon

[Bootstrap Validatorral](https://1000hz.github.io/bootstrap-validator/) már kliensoldalon, az űrlap elküldése előtt és a szerverrel való kommunikáció nélkül ellenőrizzünk mindent, amit lehet (pl. üres-e, hossz, stb.)

A dátumok formátumát a [Moment.js](http://momentjs.com/) segítségével ellenőrizzük. Ehhez egy saját validátor eljárást adunk hozzá a Bootstrap Validatorhoz a `custom-validators.js`-ben.

**Érintett fájlok:**
- új: `public/scripts/custom-validators.js` - dátum stringek ellenőrzése
- `resources/views/forms/gallery.njk`
- `resources/views/forms/image.njk`
- `resources/views/user/loginPage.njk`
- `resources/views/user/registerPage.njk`
- `resources/views/user/settingsPage.njk`

## Név és e-mail ellenőrzése

A regisztrációs űrlapon, rögtön a név vagy az e-mail begépelése után leellenőrizzük, hogy létezik-e már ilyen nevű vagy e-mail című felhasználó. Ezt szintén a Bootstrap Validator segítségével tesszük meg, ami a szervert kérdezi ajaxszal.

**Érintett fájlok:**
- `app/Http/routes.js` - `/ajax/user/exists`
- `app/Http/Controllers/UserController.js` - `checkUserExists` controller
- `resources/views/user/registerPage.njk`

## Törlés, like, force private

A törlés, like és force private gombokat ajaxosítjuk, azaz az oldal nem töltődik újra a gombra kattintás után, hanem csak az oldal megfelelő részét módosítjuk, ha sikeres volt a művelet. A törlés előtt egy bootstrapes megerősítő ablak is megjelenik.

Természetesen ha egy adott galéria vagy kép oldalán törlünk, akkor törlés után muszáj átirányítani, hisz az oldal onnantól már nem létezik.

A kontrollerekben mindössze annyi módosult, hogy ha a kérés ajax, akkor a művelet végén nem redirectelünk, hanem 200-as kóddal elküldünk egy `ok`-t.

**Érintett fájlok:**
- `app/Http/routes.js` - ajax prefixes változatok
- `app/Http/Controllers/GalleryBrowserController.js`
- `app/Http/Controllers/GalleryManagerController.js`
- `app/Http/Controllers/ImageManagerController.js`
- új: `public/scripts/button-actions.js` - eseménykezelő függvények a gombokhoz
- új: `resources/views/galleryBrowser/confirmDialog.njk` - bootstrapes megerősítő modal dialog HTML Nunjucks makrója
- `resources/views/galleryBrowser/galleryPage.njk`
- `resources/views/galleryBrowser/galleryTable.njk`
- `resources/views/galleryBrowser/imagePage.njk`
- `resources/views/galleryBrowser/imageTable.njk`
- `resources/views/galleryBrowser/ownPage.njk`

## Fájlfeltöltő mezők hozzáadása

A képfeltöltő oldalon az oldal újratöltése és a már kiválasztott fájlok elfelejtése nélkül lehet kérni új üres fájlfeltöltő mezőket, vagy törölni a nem szükségeseket (hozzáadás gomb, törlés gombok).

**Érintett fájlok:**
- új: `public/scripts/upload.js`
- `resources/views/forms/upload.njk`

## Feltöltés folyamatának kijelzése

A feltöltést elindítva egy bootstrapes modalban megjelenik egy progress bar, amely mutatja, hány százaléknál jár az adatküldés (jQuery [Form Plugin](http://malsup.com/jquery/form/)). Az adatküldés befejeztével a modal még ott marad, amíg a szerver feldolgozza a fájlokat (tehát megvárja a szerver válaszát). Ha legalább egy képet sikerült elmenteni, akkor ugyanúgy átirányítás történik a képmódosító oldalra, ahol megjelenik a szerver által flashelt üzenet arról, hogy mely fájlokat nem sikerült feltölteni (vagy hogy a feltöltés sikeres). Ha egyetlen fájlt sem sikerült feltölteni, akkor nem történik átirányítás.

A kontrollerben csak annyit kellett módosítani, hogy ajax kérés esetén átirányítás helyett JSON-ban küldje vissza az infót.

**Érintett fájlok:**
- `app/Http/Controllers/ImageManagerController.js`
- `public/scripts/upload.js`
- `resources/views/forms/upload.njk`

## Kulcsszó ajánló lista

Galéria és kép módosításakor a kulcsszó mezőben a hozzáadott kulcsszavak címkeszerűen jelennek meg; vessző hatására címkévé változik a beírt kulcsszó. Gépeléskor a szerver ajánlásokat küld a meglévő kulcsszavakból, amiket a megjelenő listából könnyen hozzá lehet adni a mezőhöz. Már rögtön a mezőbe kattintáskor is megjelennek ajánlások: ezek a galéria és a galéria képeinek összes kulcsszavai. A [Selectize](http://selectize.github.io/selectize.js/) segítségét vettem igénybe.

**Érintett fájlok:**
- `app/Http/routes.js`
- új: `app/Http/Controllers/KeywordController.js` - az ajánlásokat keresi és küldi
- `app/Model/Gallery.js` - `.getRelatedKeywords()`
- új: `public/scripts/smart-keywords.js`
- `resources/views/forms/gallery.njk`
- `resources/views/forms/image.njk`

**Kulcsszavak hozzáadása az űrlapon:**

![Kulcsszó hozzáadás](images/story2.png)

## Ajax login

A _Login_ menüpontra kattintva megjelenik egy modal a login űrlappal. Sikeres vagy sikertelen bejelentkezés esetén nem történik átirányítás.

**Érintett fájlok:**
- `app/Http/routes.js`
- `app/Http/Controllers/UserController.js` - `.ajaxLogin(..)`
- új: `public/scripts/login.js`
- `resources/views/master.njk`