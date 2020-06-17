A mobile applikáció a helyszínen dolgozók számára könnyíti meg a munkafolyamatok elvégzését.

# Bejelentkezés

A helyszínen használt applikáció egy bejelentkezéssel indul, ami alapján azonosításra kerül a felhasználó és a neki megfelelő felületetre lép be.

## Főképernyő

- **Képernyőképek**



- **Képernyő felépítése:**
  - Navigációs sáv
  - &#39;Felhasználónév&#39; beviteli mező
  - &#39;Jelszó&#39; beviteli mező
  - &#39;Belépés&#39; gomb
- **Funkcionalitás:**
  - A felhasználó a funkciót az appba belépve éri el, a belépéshez megadja a szükséges adatokat (felhasználónév és jelszó) és a &#39;Belépés&#39; gombra tappolva azonosításra kerül
  - Sikeres azonosítát követően az alkalmazás a felhasználóhoz kapcsolt funkcionalitás (Beléptetés, Forgalomirányítás, Fizetés, Mintavétel) főoldalára navigálja a felhasználót
  - Sikertelen azonosítát követően az alkalmazás a Sikertelen bejelentkezés képernyőre navigálja a felhasználót

Sikertelen bejelentkezés:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_3d03528cea0c43a9.png)

- **Képernyő felépítése:**
  - Újra próbálom gomb
- **Funkcionalitás:**
  - A felhasználó sikertelen azonosítást követően éri el a funkciót
  - Az &#39;Újra Próbálom&#39; gomb megnyomásával &#39;Bejelentkezés&#39; képernyőre navigálja a felhasználót

# Beléptetés:

A Beléptető felületet a helyszínen a bejáratnál álló beengedő ember használja. Azonosítja az érkezőket és aktív regisztráció esetén beengedi őket. A QR kód beolvasásával a képernyőn megjelennek az illető adatai és fényképes igazolványa felmutatásával a beengedés előtt azonosítania kell magát. Ekkor a beengedő személyzet összeegyezteti az adatokat, eltérés/elírás esetén lehetősége van módosítani a személy nevét és igazolvány számát.

&#39;Main Screen - QR beolvasása&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_74b7daa1237bb9f3.png)

- **Képernyő felépítése:**
  - Navigációs sáv
  - Kamera indítása gomb
  - Kód manuális bevitele gomb
  - Kijelentkezés gomb
- **Funkcionalitás**
  - A &#39;Beléptetés&#39; jogosultsággal rendelkező felhasználó a funkciót a bejelentkezés után éri el
  - A &#39;Kamera indítása&#39; gombra tappolva az alkalmazás a QR olvasó felületre, a &#39;QR beolvasás - kamera&#39; lépernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - &#39;Kijelentkezés&#39; gombra tappolva kijelentkezteti és a &#39;Bejelentkezés&#39; képernyőre navigálja a felhasználót

&#39;QR beolvasás - kamera&#39; képernyő:

- **Képernyőképek**
- ![](RackMultipart20200617-4-99pi4q_html_dd18838c1a9c6102.png)
- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Kamera
  - &#39;Kód manuális bevitele&#39; gomb
- **Funckcionalitás:**
  - A &#39;Beléptetés&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Kamera indítása&#39; gombra tappolva éri el
  - Amennyiben QR kódot talál, az olvasó kamerája automatikusan felismeri és azonosítja azt, a képernyőn megjelenik az &#39;eredmény&#39; - 4 kimenetele lehet:
    - Aktív regisztrációhoz kötött kód esetén az appplikáció a &#39;Regisztrált&#39; képernyőre navigálja a felhasználót
    - Létező, de már lejárt regisztrációhoz kötött kód esetén a &#39;Lejárt regisztráció&#39; képernyőre navigálja a felhasználót
    - Nem létező regisztrációhoz kötött kód esetén a &#39;Nem regisztrált&#39;&#39; képernyőre navigálja a felhasználót
    - Amennyiben aktív regisztrációhoz kötött kódrol van szó, de a kódban szereplő lokáció azonosítója nem egyezik az adott állomás helyszín azonosítójával, a &#39;Téves helyszín&#39; képernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Manuális bevitel&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_7ac5cd24f9900717.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - &#39;Személy azonosító&#39; beviteli mező
  - &#39;Keresés&#39; gomb
- **Funckcionalitás:**
  - A &#39;Beléptetés&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Main Screen - QR beolvasása&#39; képernyőn vagy a &#39;QR beolvasás - kamera&#39; képernyőn található &#39;Kód manuális bevitel&#39; gombra tappolva éri el
  - A felhasználó a kereséshez megadja a szükséges adatot (9 jegyű kód) és a &#39;Keresés&#39; gombra tappolva az azonosításra kerül
  - Az azonosításnak a fent említett 4 féle kimenetele lehet
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Regisztrált&#39; képernyő:

- **Képernyőképek**
- ![](RackMultipart20200617-4-99pi4q_html_b2f92a9176b1edec.png)
- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv ( **Regsztrált** /Nem regisztrált/Lejárt regisztráció/Téves helyszín)
  - Regisztráció adatai (Regisztrált személy neve, Személyi igazolvány száma, Választott időpont, Vizsgálat típusa)
  - &#39;Adatok módosítása&#39; gomb
  - &#39;Új keresés&#39; gomb
- **Funckcionalitás:**
  - Aktív regisztrációhoz kötött kód esetén az appplikáció a &#39;Regisztrált&#39; képernyőre navigálja a felhasználót
  - Az &#39;Adatok módosítása&#39; gombra tappolva az applikáció a &#39;Regisztrált - Módosítás&#39; képernyőre navigálj a felhasználót, ahol módosíthatja a regisztrációhoz kapcsolt adatok egy részét (Regisztrált személy neve, Személyi igazolvány száma)
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Regisztrált - Módosítás&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_c0f44cf080e9c68.png)

- **Képernyő felépítése:**
  - Navigációs sáv
  - Állapotjelző sáv ( **Regsztrált** /Nem regisztrált/Lejárt regisztráció/Téves helyszín)
  - &#39;Regisztrált személy neve&#39; beviteli mező - előre kitöltve, de módosítható
  - &#39;Személyi igazolvány száma&#39; beviteli mező - előre kitöltve, de módosítható
  - &#39;Adatok mentése&#39; gomb
  - &#39;Mégsem&#39; gomb
- **Funckcionalitás:**
  - Amennyiben aktív regisztrációhoz kötött kódrol van szó, a &#39;Regisztrált&#39; képernyőn található &#39;Adatok módosítása&#39; gombra tappolva az applikáció a &#39;Regisztrált - Módosítás&#39; képernyőre navigálja felhasználót, ahol módosíthatja a regisztrációhoz kapcsolt adatok egy részét
  - A beviteli mezőkben található adatokat módosíthatja a felhasználó, majd az &#39;Adatok mentése&#39; gombra tappolva mentheti módosításait - ezek frissítésre kerülnek az adatbázisban is - ekkor az applikáció a &#39;Regisztrált&#39; képernyőre navigálja a felhasználót, ahol már a módosított adatokat láthatja
  - A &#39;Mégsem&#39; gombra tappolva a módosítások nem kerülnek mentésre, az applikáció a &#39;Regisztrált&#39; képernyőre navigálja a felhasználót

&#39;Lejárt regisztráció&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_da144fa4ae5e9060.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv (Regsztrált/Nem regisztrált/ **Lejárt regisztráció** /Téves helyszín)
  - Beolvasott/megadott kód (Megadott egyedi azonosító)
  - &#39;Új keresés&#39; gomb
- **Funckcionalitás:**
  - Létező, de már lejárt regisztrációhoz kötött kód esetén a &#39;Lejárt regisztráció&#39; képernyőre navigálja a felhasználót
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Nem regisztrált&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_8316bd26a9444e02.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv (Regsztrált/ **Nem regisztrált** /Lejárt regisztráció/Téves helyszín)
  - Beolvasott/megadott kód (Megadott egyedi azonosító)
  - &#39;Új keresés&#39; gomb
- **Funckcionalitás:**
  - Nem létező regisztrációhoz kötött kód esetén a &#39;Nem regisztrált&#39;&#39; képernyőre navigálja a felhasználót
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Téves helyszín&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_f7e2f11c26576574.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv (Regsztrált/Nem regisztrált/Lejárt regisztráció/ **Téves helyszín** )
  - Regisztráció adatai (Regisztrált személy neve, Személyi igazolvány száma, Választott helyszín - megkülönböztető színnel jelölve, Választott időpont, Vizsgálat típusa)
  - &#39;Új keresés&#39; gomb
- **Funckcionalitás:**
  - Amennyiben aktív regisztrációhoz kötött kódrol van szó, de a kódban szereplő lokáció azonosítója nem egyezik az adott állomás helyszín azonosítójával, a &#39;Téves helyszín&#39; képernyőre navigálja a felhasználót
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

# Forgalomirányítás

A Forgalomirányító (fizetés meglétét ellenőrző) felületet a helyszínen lévő &quot;terelő&quot; ember használja, aki belépés után ellenőrzi és tereli az autókat rendszám alapján, hogy a helyes sorban állnak e - itt két sáv van fizetés szerint szétválasztva. Akik már elintézték a fizetést online (egyben fizetnek az egyutt regisztrált emberek) mehetnek a várakozó sávba, akik pedig nem, azokat elküldi a fizetős sávba, ahol paypass segítségével a helyszínen tudnak fizetni.

&#39;Main Screen - Rendszám keresése&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_bbf8bad9f9220043.png)

- **Képernyő felépítése:**
  - Navigációs sáv
  - &#39;Rendszám&#39; beviteli mező
  - &#39;Keresés&#39; gomb
  - &#39;Kijelentkezés&#39; gomb
- **Funkcionalitás**
  - A &#39;Forgalomirányító&#39; jogosultsággal rendelkező felhasználó a funkciót a bejelentkezés után éri el
  - A kereséshez megadja a jármű rendszámát és a &#39;Keresés&#39; gombra tappolva az azonosításra kerül
    - Amennyiben a megadott rendszámhoz tartozó, az adott napra szóló összes regisztráció &#39;Fizetett&#39; státuszban van, az applikáció a &#39;Fizetett&#39; képernyőre navigálja a felhasználót
    - Ellenkező esetben, ha a megadott rendszámhoz tartozó, az adott napra szóló regisztrációk között található &#39;Nem fizetett&#39; státuszú regisztráció is, akkor a &#39;Nem fizetett&#39; képernyőre navigálja a felhasználót
  - &#39;Kijelentkezés&#39; gombra tappolva kijelentkezteti és a &#39;Bejelentkezés&#39; képernyőre navigálja a felhasználót

&#39;Fizetett&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_c93d4e37de7619f4.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv ( **Fizetve** /Nem fizetett)
  - Regisztráció adatai (Rendszám)
  - &#39;Új keresés&#39; gomb
- **Funkciolanitás:**
  - Amennyiben a megadott rendszámhoz tartozó, az adott napra szóló összes regisztráció &#39;Fizetett&#39; státuszban van, az applikáció a &#39;Fizetett&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Rendszám keresése&#39; képernyőre navigálja a felhasználót
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - Rendszám keresése&#39; képernyőre navigálja a felhasználót

&#39;Nem fizetett&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_4a8be07a0fcb38db.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv (Fizetve/ **Nem fizetett** )
  - Regisztráció adatai (Rendszám)
  - &#39;Új keresés&#39; gomb
- **Funkciolanitás:**
  - Amennyiben a megadott rendszámhoz tartozó, az adott napra szóló regisztrációk között található &#39;Nem fizetett&#39; státuszú regisztráció is, akkor a &#39;Nem fizetett&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Rendszám keresése&#39; képernyőre navigálja a felhasználót
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - Rendszám keresése&#39; képernyőre navigálja a felhasználót

# Fizetés

A Fizettető felületet a helyszínen, - fizetős sáv - a helyszíni fizetés, valamint beutaló meglétének rögzítésére használják. A QR olvasó segítségével azonosítják (és bankkártyával paypassal fizettetik) egyesével az autóban ülő regisztrált személyeket. A fizettető állomásnál dolgozó a beolvasást és fizetést követően rögzíti a helyszíni fizetést. Beutalóval érkező személy esetén a mintavétel ingyenes, a beutaló meglétét és érvényességét ezen az állomáson a ellenőrzik TAJ szám alapján. Fontos, hogy ezen az appon keresztul nem történik fizetés (csak annak rögzítése), a helyszínen terminált használnak.

&#39;Main Screen - QR beolvasása&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_74b7daa1237bb9f3.png)

- **Képernyő felépítése:**
  - Navigációs sáv
  - Kamera indítása gomb
  - Kód manuális bevitele gomb
  - Kijelentkezés gomb
- **Funkcionalitás**
  - A &#39;Fizettetés&#39; jogosultsággal rendelkező felhasználó a funkciót a bejelentkezés után éri el
  - A &#39;Kamera indítása&#39; gombra tappolva az alkalmazás a QR olvasó felületre, a &#39;QR beolvasás - kamera&#39; képernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - &#39;Kijelentkezés&#39; gombra tappolva kijelentkezteti és a &#39;Bejelentkezés&#39; képernyőre navigálja a felhasználót

&#39;QR beolvasás - kamera&#39; képernyő:

- **Képernyőképek**
- ![](RackMultipart20200617-4-99pi4q_html_dd18838c1a9c6102.png)
- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Kamera
  - &#39;Kód manuális bevitele&#39; gomb
- **Funckcionalitás:**
  - A &#39;Fizettetés&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Kamera indítása&#39; gombra tappolva éri el
  - Amennyiben QR kódot talál, az olvasó kamerája automatikusan felismeri és azonosítja azt, a képernyőn megjelenik az &#39;eredmény&#39; - 2 kimenetele lehet:
    - Fizetett státuszú regisztrációhoz kötött kód esetén az applikáció a &#39;Fizetett&#39; képernyőre navigálja a felhasználót
    - Nem fizetett státuszú regisztrációhoz kötött kód esetén az applikáció a &#39;Nem fizetett&#39; képernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Manuális bevitel&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_7ac5cd24f9900717.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - &#39;Személy azonosító&#39; beviteli mező
  - &#39;Keresés&#39; gomb
- **Funckcionalitás:**
  - A &#39;Fizettetés&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Main Screen - QR beolvasása&#39; képernyőn vagy a &#39;QR beolvasás - kamera&#39; képernyőn található &#39;Kód manuális bevitel&#39; gombra tappolva éri el
  - A felhasználó a kereséshez megadja a szükséges adatot (9 jegyű kód) és a &#39;Keresés&#39; gombra tappolva az azonosításra kerül
  - Az azonosításnak a fent említett 2 féle kimenetele lehet
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Nem fizetett&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_fdc5259ff261f283.png) ![](RackMultipart20200617-4-99pi4q_html_efd1889d1a262a54.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv ( **Nem fizetett** /Fizetve)
  - Regisztráció adatai (Regisztrált személy neve, Születési dátum)
  - Radiobutton
    - Helyszíni fizetés megtörtént (+Fizetett összeg, Számla száma beviteli mező)
    - Beutalóval érkezett (+TAJ kártya száma)
  - &#39;Mentés&#39; gomb
- **Funckcionalitás:**
  - Nem fizetett státuszú regisztrációhoz kötött kód esetén az applikáció a &#39;Nem fizetett&#39; képernyőre navigálja a felhasználót
  - A radiobutton segítségével a felhasználó kiválaszthatja a fizetés módját
    - Helyszíni fizetés esetén a &#39;Helyszíni fizetés megtörtént&#39; opcióra tappolva megjelenik a fizetett összeg és egy beviteli mező, ahova a helyszínen kiállított számla számát írhatja be
    - &#39;Beutalóval érkezett&#39; opcióra tappolva megjelenik a regisztrációhoz kötött TAJ szám, így a beutaló érvényessége könnyen ellenőrizhető
  - A &#39;Mentés&#39; gombra tappolva a felhasználó rögzíti a választott fizetési módot és visszatérhet a &#39;Main Screen - QR beolvasása&#39; képernyőre
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Fizetett&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_fc729bbe026c6312.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Állapotjelző sáv ( **Fizetve** /Nem fizetett)
  - Regisztráció adatai (Regisztrált személy neve)
  - &#39;Új keresés&#39; gomb
- **Funkciolanitás:**
  - Fizetett státuszú regisztrációhoz kötött kód esetén az applikáció a &#39;Fizetett&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Rendszám keresése&#39; képernyőre navigálja a felhasználót
  - Az &#39;Új keresés&#39; gombra tappolva a kezdőképernyőre, a &#39;Main Screen - Rendszám keresése&#39; képernyőre navigálja a felhasználót

# Mintavétel

A Mintavételi felületet a helyszínen lévő egészségügyi dolgozók használják a személyek és a mintavételi eszközök párosítására. A QR olvasó segítségével azonosítják egyesével az autóban ülő regisztrált személyeket. Egy személy azonosítása után a mintavételi csövet hasonlóképp, vonalkód segítségével beolvassák, így a személyhez rendelve a mintát. Ez a gyakorlatban két kód beolvasását, tárolását és együttes mentését jelenti a rendszerben.

&#39;Main Screen - Személy QR beolvasása&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_8f65fe3b1c04ec1b.png)

- **Képernyő felépítése:**
  - Navigációs sáv
  - Kamera indítása gomb
  - Kód manuális bevitele gomb
  - Kijelentkezés gomb
- **Funkcionalitás**
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a bejelentkezés után éri el
  - A &#39;Kamera indítása&#39; gombra tappolva az alkalmazás a QR olvasó felületre, a &#39;QR beolvasás - kamera&#39; lépernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - &#39;Kijelentkezés&#39; gombra tappolva kijelentkezteti és a &#39;Bejelentkezés&#39; képernyőre navigálja a felhasználót

&#39;QR beolvasás - kamera&#39; képernyő:

- **Képernyőképek**
- ![](RackMultipart20200617-4-99pi4q_html_dd18838c1a9c6102.png)
- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Kamera
  - &#39;Kód manuális bevitele&#39; gomb
- **Funckcionalitás:**
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Kamera indítása&#39; gombra tappolva éri el
  - Amennyiben QR kódot talál, az olvasó kamerája automatikusan felismeri és azonosítja azt, a képernyőn megjelenik az &#39;eredmény&#39; - 3 kimenetele lehet:
    - Aktív regisztrációhoz kötött kód esetén az applikáció a &#39;Regisztrált&#39; képernyőre navigálja a felhasználót
    - Aktív regisztrációhoz kötött kód esetén a &#39;Minta rögzítése&#39; képernyőre navigál
    - Nem létező regisztrációhoz kötött kód esetén a &#39;Nem regisztrált&#39;&#39; képernyőre navigálja a felhasználót
    - Nem fizetett státuszú regisztrációhoz kötött kód esetén az applikáció a &#39;Nem fizetett&#39; képernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Manuális bevitel&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_677eb17d0c6db3ff.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - &#39;Személyazonosító&#39; beviteli mező
  - &#39;Tovább&#39; gomb
- **Funckcionalitás:**
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Main Screen - QR beolvasása&#39; képernyőn vagy a &#39;QR beolvasás - kamera&#39; képernyőn található &#39;Kód manuális bevitel&#39; gombra tappolva éri el
  - A felhasználó a kereséshez megadja a szükséges adatot (9 jegyű kód) és a &#39;Tovább&#39; gombra tappolva az azonosításra kerül
  - Az azonosításnak a fent említett 3 féle kimenetele lehet
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Személy QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Minta rögzítése&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_a95edf7a505b4024.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Kamera indítása gomb
  - Kód manuális bevitele gomb
- **Funkcionalitás**
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a személy QR kóddal történő azonosítása után éri el
  - A &#39;Kamera indítása&#39; gombra tappolva az alkalmazás a vonalkód olvasó felületre, a &#39;Vonalkód beolvasása&#39; képernyőre navigálja a felhasználót
  - A &#39;Kód manuális bevitele&#39; gombra tappolva a &#39;Minta - Manuális bevitel&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Személy QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Vonalkód beolvasása&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_5d9b535d59685ad4.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Kamera
  - &#39;Kód manuális bevitele&#39; gomb
- **Funckcionalitás:**
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Kamera indítása&#39; gombra tappolva éri el
  - Amennyiben volnalkódot talál, az olvasó kamerája automatikusan felismeri és azonosítja azt és az &#39;Összefoglaló&#39; képernyőre navigálja a felhasználót

&#39;Minta - Manuális bevitel&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_7638ca275b32fd55.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Minta azonosító&#39; beviteli mező
  - &#39;Tovább&#39; gomb
- **Funckcionalitás:**
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a &#39;Minta rögzítése&#39; képernyőn vagy a &#39;Vonalkód beolvasása&#39; képernyőn található &#39;Kód manuális bevitel&#39; gombra tappolva éri el
  - Kód rögzítéséhez a felhasználó megadja a szükséges adatot (9 jegyű kód) és a &#39;Tovább&#39; gombra tappolva az azonosításra kerül és az applikáció az &#39;Összefoglaló&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Személy QR beolvasása&#39; képernyőre navigálja a felhasználót

&#39;Összefoglaló&#39; képernyő:

- **Képernyőképek**

![](RackMultipart20200617-4-99pi4q_html_721242b10525f965.png) ![](RackMultipart20200617-4-99pi4q_html_9c164ec5211352e2.png)

- **Képernyő felépítése:**
  - Navigációs sáv visszanyíllal
  - Mintavétel adatai (Személy neve, Születési dátum, Minta sorszáma)
  - &#39;X&#39; gomb - minta törlése
  - &#39;Rögzítés és mentés&#39; gomb
  - &#39;Új minta hozzáadása&#39; gomb - Inaktív
- Funkcionalitás
  - A &#39;Mintavétel&#39; jogosultsággal rendelkező felhasználó a funkciót a személy QR kódja és a minta vonalkód beolvasása után éri el
  - A felhasználónak az &#39;X&#39; gombra tappolva lehetősége van a megadott minta sorszámát törölni, így új mintát tud rögzíteni. Ekkor az &#39;Új minta hozzáadása&#39; gomb aktívvá válik.
  - Amennyiben az eredetileg rögzített minta törlésre kerül, elérhetővé válik az &#39;Új minta hozzáadása&#39; gomb, amivel a felhasználó visszatérhet a &#39;Minta rögzítése&#39; képernyőre
  - A &#39;Rögzítés és mentés gomb&#39; a mintavétel adatainak rögzítése és mentése után a kezdőképernyőre, a &#39;Main Screen - Személy QR beolvasása&#39; képernyőre navigálja a felhasználót
  - A visszanyíl a kezdőképernyőre, a &#39;Main Screen - Személy QR beolvasása&#39; képernyőre navigálja a felhasználót