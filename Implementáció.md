## 3.1. Fejlesztőkörnyezet

### Felhasznált eszközök

* [**Git**](https://git-scm.com/) verziókezelő
* [**Node.js**](https://nodejs.org) Javascript környezet
* [**AdonisJS**](http://adonisjs.com/) MVC keretrendszer
* [**Github**](https://github.com/) a projekt közzétételéhez

### Fejlesztőkörnyezet felállítása

1. [Git](https://git-scm.com/) verziókezelő telepítése  
   _[Githubon](https://github.com/) történő regisztráció ajánlott_
2. [Node.js](https://nodejs.org) környezet telepítése
3. Projekt klónozása lokális gépre: `git clone https://github.com/KisGabo/gallery-elteik.git`
4. A projektkönyvtárban a függőségek telepítése: `npm i`  
5. Kívánt adatbázisdriver telepítése, ha még nincs, pl: `npm i sqlite3`  
   _SQLite választása esetén nem kell adatbázisszolgáltatást konfigurálni_
6. `.env.example` másolása, majd átnevezése `.env`-re, és tartalmának ellenőrzése
7. Konfigurálás: `config/gallery.js` ellenőrzése  
   _Az ott beállított értékek lesznek az admin felhasználó adatai_
8. Adatbázis felépítése példaadatokkal: `npm run fresh-db-force`
9. Példa képek letöltése: `node ace storage:download`
10. App indítása: `npm start` vagy `npm run dev`

Az `npm run fresh-db-force` parancs bármikor használható, ha tiszta adatbázisra szeretnénk visszatérni. **Ekkor figyeljünk a `storage` könyvtárra,** hogy az adatbázis állapotát tükrözze. Ennek legegyszerűbb módja a könyvtár törlése, majd `node ace storage:download`.

#### SQLite adatbáziskezelő

SQLite használata esetén praktikus, ha valamivel belenézhetünk az adatbázisfájlba.

**express-admin** webszolgáltatás:

1. Telepítés: `npm i express-admin`
2. Konfigurálás / indítás: `npm run sqladmin`
   - Adatbázis típusa: `sqlite`
   - Adatbázisfájl: `database/db.sqlite`

**SQLite Studio** asztali alkalmazás:

[letöltés](http://sqlitestudio.pl/?act=download)

### Git, Heroku

**A `master` branch**re mennek a fejlesztések folyamatosan. Ha új branch kell, innen kell indítani.

**A `deploy` branch** egy [Herokun működő állapot](https://gallery-elteik.herokuapp.com/), a szükséges környezetfüggő módosításokkal. Ha a `master` megérett a közzétételre, akkor egy ~~`merge master`~~ `rebase master` történik a `deploy` ágon.

## 3.2. Könyvtárstruktúra

- `app` Alkalmazás logika
   - `Commands` ace parancsok
   - `Http` HTTP specifikus alkalmazás logika
      - `Controllers` HTTP kérések kezelése
      - `Middleware` HTTP kérések kezelése előtt végrehajtandó
   - `Listeners` Bejövő kérések figyelése
   - `Model` Modell osztályok, logika, működés
      - `Services` Komponensek
      - `Traits` Modellek kiterjesztése
- `bootstrap` Az app indulásához szükséges műveletek, konfigurációk
- `config` Az app működését befolyásoló konfigurációs fájlok
- `database` Adatbázissal kapcsolatos
   - `migrations` Adatbázis migrációk, séma meghatározása
   - `seeds` Adatbázis seederek, példa/tesztadatok beszúrása
- `providers` Providerek
- `public` A webszerver által közvetlenül kiszolgált fájlok
- `resources` Az app által felhasznált egyéb fájlok
   - `views` Nunjucks template fájlok
- `storage` Felhasználók által feltöltött képek