## 1.1. Célkitűzés

### 1.1.1. Projektindító dokumentum

**Ez egy egyszerű, kezdetleges képfeltöltő oldal.**

Regisztráció után a felhasználó **galériákat hozhat létre**, és azokba **képeket tölthet fel**. Az app **.zip fájlokat** is kezel.

A galériáknak és a képeknek lehet **címet, leírást adni**, be lehet állítani nekik a **készítés dátumát**. Az app az **EXIF** adatokkal rendelkező .jpg fájlokból kiolvassa a készítés dátumát.

Egy galéria vagy kép lehet **publikus**, amit minden látogató láthat; vagy lehet **privát**, amit csak senki más nem láthat.

A galériákhoz és képekhez **kulcsszavak rendelhetők**, és azok alapján (is) lehet keresni. Meg lehet nézni egy adott kulcsszóhoz tartozó összes képet is.

A képeket lehet **kedvelni**, egy felhasználó kedvelései mindenki számára láthatók, és a képeknél megjelennek azok, akik kedvelték.

A látogatók **böngészhetik** a publikus galériákat és képeket, és **kereshetnek** bennük.

A **moderátorok** egy nem szalonképesnek ítélt képet **priváttá tehetnek**, amely többé nem állítható vissza publikusra a felhasználó által.

Az **adminisztrátor** ezen felül **adhat vagy elvehet moderátori jogot**.

### 1.1.2. Funkcionális elvárások

* Regisztráció
* Publikus galériák, képek listázása
* Galériák, képek közti keresés (kulcsszó, dátum, név alapján)
* Találatok rendezése
* Felhasználók listázása
* Felhasználó adatlapjának megtekintése a galériáival és kedvelt képeivel
* Kép megtekintéseinek és kedveléseinek megjelenítése
* Képeknél kulcsszavak megjelenítése
* Kulcsszavakhoz tartozó galériák és képek listázása
* ~~Legtöbbet használt kulcsszavak listázása~~

#### Tagok által elérhető funkciók

* Saját galériák böngészése
* Galéria létrehozása, módosítása, törlése
* Galériához tartozhat:
  - név
  - leírás
  - dátum (tól-ig)
  - kulcsszavak
* A galéria lehet publikus vagy privát
  - A láthatóság állítása esetén a képeinek láthatósága is módosul


* Kép feltöltése galériába, kép módosítása, törlése
* Több kép feltöltése egyszerre
  - egyenként
  - zip állományban
* Egy képhez tartozhat:
  - cím
  - leírás
  - dátum - exif adatból automatikusan beállítódik
  - kulcsszavak
  - ~~személynevek (a képbeli pozícióval együtt tárolva)~~
    * ~~a képen kattintva kijelölhető az adott személy~~
* Egy kép lehet publikus vagy privát
  - Publikus galériában néhány kép priváttá tehető
  - Privát galériában néhány kép publikussá tehető
* ~~Képek keresése személyek alapján~~

#### Moderátorok általát elérhető funkciók

* Nem szalonképes publikus képek véglegesen priváttá állítása

#### Adminisztrátor

* Felhasználóknak moderátori jog adása
* Felhasználóktól moderátori jog elvétele

### 1.1.3. Nem funkcionális elvárások

* Felhasználóbarát, egyszerű, letisztult felület
* Keresési eredmények gyors megjelenítése
* Jelszavas azonosítás, jelszavak biztonságos tárolása
* Feltöltött képekhez közepes méretű és thumbnail képek generálása
* Privát képek biztonságos elrejtése a látogatók elől

## 1.2. Szakterületi fogalomjegyzék

* **galéria**: összefüggő képek csoportja
* **kulcsszó**: egy rövid (1-2 szavas) kifejezés, amely összefüggésbe hozható egy galériával vagy képpel
* **.zip fájl**: tömörített, több fájlt összefogó archívum
* **exif adat**: képfájlokban lévő, a képre vonatkozó információk

## 1.3. Use-case modell

### 1.3.1. Szerepkörök

* **vendég**: nem regisztrált látogató, a publikus galériákat böngészheti
* **tag**: regisztrált és bejelentkezett látogató, aki saját galériáit menedzselheti, és kedvelhet képeket
* **moderátor**: ellenőrzi a publikus képeket, és elrejtheti a nem megfelelőeket
* **adminisztrátor**: moderátori jogot adhat vagy elvehet

## 1.3.2. Use-case modell

![Use-case diagram](images/usecase.png)

### 1.3.3. Képfeltöltés menete

![Képfeltöltés menete](images/story.png)
