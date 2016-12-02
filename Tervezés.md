## 2.1. Oldaltérkép

- Főoldal
- Galériák böngészése
  - Galéria megtekintése
- Képek böngészése
  - Kép megtekintése
- ~~Kulcsszavak listája~~
- Felhasználók listája
  - Adatlap megtekintése
- Regisztráció
- Bejelentkezés

### Bejelentkezett felhasználóknak

- Saját galériák böngészése
  - Galéria megtekintése
  - Képfeltöltés
- Felhasználói beállítások
- Kijelentkezés

## 2.2. Végpontok

- `GET /` Főoldal
- `GET /login` Bejelentkező oldal
- `POST /login` Bejelentkezés
- `GET /logout` Kijelentkezés
- `GET /register` Regisztrációs oldal
- `POST /register` Regisztrációs adatok elküldése
- `GET /user` Tagok listázása
- `GET /user/:id` Tag adatlapja
- `GET /user/:id/moderator` Moderátor jog adása vagy elvétele
- `GET /usersettings` Felhasználói beállítások
- `POST /usersettings` Felhasználói beállítások mentése

- `GET /gallery` Galériák listázása
- `GET /gallery/add` Új galéria hozzáadásának űrlapja
- `POST /gallery/add` Új galéria mentése
- `GET /gallery/:id` Galéria képeinek listázása
- `GET /gallery/:id/edit` Galéria módosító űrlap
- `POST /gallery/:id/edit` Galéria módosítása
- `GET /gallery/:id/delete` Galéria törlése
- `GET /gallery/:id/upload` Képfeltöltő űrlap
- `POST /gallery/:id/upload` Képfeltöltés
- `GET /own` Tag saját gyűjteménye

- `GET /image` Összes kép listázása
- `GET /image/:id` Kép oldalának megtekintése
- `GET /image/:id/edit` Kép módosító űrlap
- `POST /image/:id/edit` Kép módosítása
- `GET /image/:id/delete` Kép törlése
- `GET /image/:id/like` Kép kedvelése
- `GET /image/:id/force` Kép priváttá állítása moderátor által
- `GET /image/:id/original` Kép eredeti változata (jpg)
- `GET /image/:id/medium` Kép közepes méretű változata (jpg)
- `GET /image/:id/thumb` Kép kisméretű változata (kép)

- `GET /keyword/:id/gallery` Kulcsszóhoz tartozó galériák listázása
- `GET /keyword/:id/image` Kulcsszóhoz tartozó képek listázása

## 2.3. Design

**Főoldal**

![Főoldal](images/page-main.png)

**Profiloldal** (bejelentkezve)

![Profiloldal](images/page-profile.png)

**Galéria oldal** (saját)

![Galéria oldal](images/page-gallery.png)

**Kép oldal** (saját)

![Kép oldal](images/page-image.png)

## 2.4. Osztálymodell

### 2.4.1. Komponensdiagram (szerűség)

![Komponensdiagram](images/component.png)

### 2.4.2. Adatmodell

![Adatmodell](images/data.png)

### 2.4.3. Adatbázismodell

![Adatbázismodell](images/database.png)

### 2.4.4. Állapotdiagramok

**Kép láthatósága**

![Kép láthatóságának állapotai](images/image-state.png)
