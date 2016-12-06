**Tartalom**

1. [Form validáció kliensoldalon](#form-validáció)
2. [Név és email ellenőrzése](#név-és-email-ellenőrzése)
3. [Törlés, like, force private](#törlés-like-force-private)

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