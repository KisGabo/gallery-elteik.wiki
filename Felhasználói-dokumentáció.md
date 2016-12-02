**Telepítés:** lásd [Fejlesztőkörnyezet felállítása](Implementáció#fejlesztőkörnyezet-felállítása)

**Indítás:** az `npm start` kiadása után töltsd be a böngészőben az oldalt  
(alapértelmezetten `http://localhost:3333`)

**Tartalom**

1. [Regisztráció, bejelentkezés](#regisztráció-bejelentkezés)
2. [Képek böngészése](#képek-böngészése)
   * [Galériák és képek szűrése](#galériák-és-képek-szűrése)
3. [Kulcsszavak](#kulcsszavak)
4. [Galériák kezelése](#galériák-kezelése)
5. [Képek feltöltése](#képek-feltöltése)
6. [Képek kezelése](#képek-kezelése)
7. [Kulcsszavak megadása](#kulcsszavak-megadása)
8. [Moderátorok lehetőségei](#moderátorok-lehetőségei)
9. [Az adminisztrátor lehetőségei](#az-adminisztrátor-lehetőségei)

## Regisztráció, bejelentkezés

**Az oldalra képet feltölteni csak regisztráció (és bejelentkezés) után lehet.**

**Regisztrációhoz** kattints a jobb felső sarokban a _Regisztráció_ lehetőségre. Az űrlap elküldése után tag vagy az oldalon, és automatikusan bejelentkeztet a rendszer,
így el is kezdhetsz [galériákat létrehozni](#galériák-kezelése) és [képeket feltölteni](#képek-feltöltése). Regisztrációkor a neved és e-mail címed kötelező megadni, illetve választanod kell egy jelszót,
melyet később a bejelentkezéshez használsz.

Ha esetleg nem vagy belépve, akkor a jobb felső sarokban lévő _Login_ lehetőséget választva **beléphetsz**.

Lehetőséged van a **jelszavad és a bemutatkozásod módosítására**. Ezt a *Beállítások*ra kattintva tudod megtenni.

## Képek böngészése

A **főoldalon** láthatók a legfrissebb galériák, valamint a legfrissebb és legkedveltebb képek.

A felső főmenüben a **Galériák** alatt látható az összes publikus galéria. A **Képek** menüpontban galériáktól függetlenül lehet böngészni az összes publikus képet.

Képek listázásakor a kiskép alatt lévő hüvelykujj ikon mellett a kedvelések száma, a szem ikon mellett pedig a megtekintések száma látható.

A képlistában egy képre kattintva megtekintheted a **kép nagyobb változatát**, és a kép adatait. Az eredeti képfájl a képre kattintva érhető el vagy tölthető le.
Bejelentkezés után ezen az oldalon van lehetőséged **kedvelni** a képet a _Like_ gombbal. Kedvelés után a kép megjelenik a profilod alatt. A _Következő kép_ gomb
a kép galériájában lévő következő képre ugrik.

A **Felhasználók** oldalon látható a tagok listája. Az appban bárhol egy tag nevére kattintva megtekinthetjük a profilját, ahol többek közt láthatók a galériái
és a kedvelt képei. A saját profilod bejelentkezés után a jobb felső sarokban megjelenő nevedre kattintva érhető el.

### Galériák és képek szűrése

**Egyes oldalakon leszűkíthető a megjelenő galériák vagy képek listája a lista feletti szűrők és keresési opciók megadásával. Ugyanitt a listát rendezni is tudod.**

A galériák és képek közt egyaránt szűrhetsz **kulcsszavakra**. A _szűrés kulcsszavakra_ mezőbe írj be egy kulcsszót, vagy vesszővel elválasztva akár többet is.
Ekkor csak olyan találatokat fogsz látni, melyek tartalmazzák legalább az egyik keresett kulcsszót. Fontos, hogy pontosan írd be a kulcsszavakat.

A galériák közt kereshetsz **név szerint** is a _galéria neve_ mezőben. Azokat a galériákat kapod eredményül, melyek nevében szerepel az általad megadott kifejezés.

A képek közt kereshetsz a **készítés dátuma** alapján egy dátum (év.hó.nap.) beírása és a keresés módjának megadása után (pontos egyezés, csak régebbi, csak újabb).

A _Lássuk_ gomb szűri és rendezi a találatok a megadott adatok alapján.

## Kulcsszavak

A galériákhoz és képekhez kulcsszavak tartozhatnak. Ezek rövid szavak, kifejezések, melyek az adott galériához / képhez kapcsolódnak.

A kulcsszavak megkönnyítik a rendszerezést és a keresést.

Az oldalon bárhol egy kulcsszóra kattintva megnézheted, mely galériák és képek tartoznak hozzá. A galériák és képek külön vannak listázva, ezek közt a lista feletti
gombokkal tudsz váltani.

## Galériák kezelése

**A galériákba tudsz képeket feltölteni. Egy galériára tekinthetsz eseményként (pl. egy kirándulás), vagy akár simán csak összefüggő képek gyűjtőhelyeként (pl. autós képek).**

**Új galéria létrehozásához** a _Saját gyűjtemény_ oldalon kattints az _Új galéria_ gombra. Meglévő galériát **módosítani, törölni** a _Saját gyűjtemény_ listában, illetve
a konkrét galéria oldalán tudsz a megfelelő gombokkal.

A galériának nevet kell adni, a többi adat megadása opcionális. A kezdő és befejező dátumokat akkor érdemes megadni, ha a galéria egy eseményt reprezentál.
Lásd még: [Kulcsszavak](#kulcsszavak), [Kulcsszavak megadása](#kulcsszavak-megadása)

Ha egy galéria **publikus**, akkor az abba feltöltött képek alapértelmezetten publikusak lesznek; **privát** galéria esetén privátok. A képek láthatósága egyenként is állítható
a galéria láthatóságától függetlenül. **Viszont ha a galéria láthatóságát átállítod, akkor az összes képének láthatósága annak megfelelően változik.**

## Képek feltöltése

**Kép feltöltéséhez legalább egy [galériát létre kell hozz](#galériák-kezelése), hisz a képeket galériákba lehet menteni.**

**Feltöltéshez** a _Saját gyűjtemény_ oldalon a kívánt galéria melletti _Feltöltés_ gombra kattints. A megjelenő oldalon a fájl mezőbe válaszd ki a fájlokat, melyeket fel
szeretnél tölteni. Több fájlt is kijelölhetsz, illetve a _Még egy fájl_ gombbal egy új feltöltő mezőt kérhetsz, ha a böngésződ nem támogatja több fájl kijelölését,
vagy különböző könyvtárakból szeretnél fájlt választani.

Fontos, hogy a kiválasztott fájlok megfeleljenek az oldalon olvasható szabályoknak. A rendszer csak **JPG** képeket kezel. **ZIP** fájlban több képet is fel lehet
tölteni egyszerre.

A feltöltés megkezdéséhez kattints a _Feltöltés_ gombra. A felül megjelenő állapotsáv mutatja, hogy hol tart a feltöltés. A feltöltés után egy kis időbe telik,
amíg a rendszer ellenőrzi és feldolgozza a képeket, esetleg kibontja a ZIP fájlokat. Ha legalább egy képet sikerült elmenteni, akkor a képmódosító oldalra kerülsz.

A szerver **kiolvassa a képfájlokból a kép készítésének dátumát**, ha tudja. Ezen felül **készít egy közepes méretű és egy kisméretű (_thumbnail_) képet** is az adatforgalom
csökkentése céljából. A képek láthatósága alapértelmezetten a galéria láthatóságával egyezik meg.

Ha esetleg nincs engedélyezve a Javascript a böngészőben, akkor is működik a feltöltés. Ilyenkor a fájlválasztó feletti mezőben kell megadni, hogy hány fájl mezőre
van szükséged. Fontos, hogy ha változtatod a mezők számát, az eddig kiválasztott fájlok eltűnnek az űrlapról.

## Képek kezelése

A meglévő képeket **módosítani, törölni** a galéria oldalán lévő képlistában, vagy egy adott kép oldalán tudod a megfelelő gombokra kattintva.

A képeknek nem kötelező címet adni. Lásd még: [Kulcsszavak](#kulcsszavak), [Kulcsszavak megadása](#kulcsszavak-megadása)

Ha a képet **privátra állítod egy publikus galériában**, akkor a kép egyszerűen eltűnik a látogatók elől, és csak neked jelenik meg a listákban.
Ennek a fordítottjára is lehetőséged van, azaz beállíthatod a **képet publikusra egy privát galériában**. Ekkor a kép kereshető lesz többiek számára,
azaz megjelenik a képlistákban, viszont a galéria továbbra sem. Ezt a lehetőséget akkor érdemes használni, ha egy amúgy személyes galériában van
egy-két kép, ami olyan jól sikerült, hogy muszáj megosztani :)

A (főleg újonnan feltöltött) képek adatainak megadását könnyítheti meg a _Mentés után a következő kép módosítása_ opció az űrlap alatt.

## Kulcsszavak megadása

A kulcsszavakat vesszővel elválasztva kell megadni. Amint vesszőt gépelsz, a kulcsszó hozzáadódik a mezőhöz. A mezőben a kulcsszavak közt a megszokott módon
mozgathatod a kurzort, és törölheted ki őket.

Gépelés közben megjelennek javaslatként a hasonló nevű, már (akár mások által) használt kulcsszavak. Az ajánló listában a fel-le nyilakkal lépkedhetsz,
és az enter leütésével adhatod gyorsan hozzá a kiválasztott kulcsszót a listához.

Ha épp nem kezdtél bele egy kulcsszó gépelésébe, akkor megjelennek javaslatként a galéria és a képeinek kulcsszavai.

Ha esetleg nincs engedélyezve a Javascript a böngészőben, akkor sima szövegmezőbe írhatod a kulcsszavakat vesszővel elválasztva.

## Moderátorok lehetőségei

**A moderátorok feladata priváttá állítani a nem szalonképesnek ítélt képeket.**

Ha egy képet egy moderátor privátra állít, akkor az többet nem tehető publikussá.

Ezt a képlistáknál, vagy egy adott kép oldalán a megfelelő gombra kattintva lehet megtenni.

## Az adminisztrátor lehetőségei

**Az adminisztrátor moderátori jogot adhat vagy elvehet tagoktól.**

Ezt a _Felhasználok_ oldalán lehet megtenni.

**Telepítéskor létrejön az adminisztrátor felhasználó is a `/config/gallery.js` konfigurációs fájl beállításai alapján.**  
Az alapértelmezett adatok: `admin@admin.com` / `pwd`
