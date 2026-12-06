# ☄️ Meteor becsapódás – WebXR VR szimuláció (Meta Quest 3)

Egy kb. 350 km-es kisbolygó csapódik a Földbe a Yucatán-félszigeten (a Chicxulub-kráter helyén).
A teljes szimuláció egyetlen `index.html` fájlban van (Three.js + WebXR), telepítés nem kell.

## Feltöltés GitHub Pagesre (kb. 3 perc)

1. GitHubon: **New repository** → név pl. `meteor-vr` → **Public** → Create.
2. **Add file → Upload files** → húzd be az `index.html`-t (és ha van, a `textures` mappát) → **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, mappa: `/ (root)` → **Save**.
4. 1–2 perc múlva elérhető itt: `https://<felhasználóneved>.github.io/meteor-vr/`
5. Quest 3-on nyisd meg ezt a címet a **Meta Quest Browserben** → **ENTER VR**.

> A WebXR-hez HTTPS kell – a GitHub Pages ezt automatikusan biztosítja.

## Vezérlés

| Eszköz | Művelet |
|---|---|
| Ravasz (trigger) | Újraindítás |
| Markolat (grip) | Lassítás 4× be/ki |
| Asztali gép: egér | Forgatás / zoom |
| Asztali gép: Szóköz / S | Újraindítás / lassítás |

**Tipp:** állva, a játéktér közepén indítsd. A meteor **mögötted, jobbról felülről** érkezik és kb. 1 méterre húz el a fejed mellett, ezért indulás után fordulj meg. A hang térbeli, így hallod, merről jön.

## Mit láthatsz

1. **Közeledés:** sötét, szabálytalan sziklatest bukdácsol el melletted a világűrben.
2. **Légköri belépés:** a szimuláció automatikusan lelassul. Plazmaburok, izzó csóva és füstcsík jelenik meg.
3. **Becsapódás (36°-os ferde szögben):** villanás, felszálló tűzgömb, izzó olvadt kráter és kirepülő törmelékfüggöny. A törmelék a ferde becsapódás miatt aszimmetrikusan, főleg a haladási irányba szóródik.
4. **Lökéshullám:** a felszínen terjedő front elsöpri a felhőket, mögötte tűzvihar marad.
5. **Visszahulló ejekta:** a ballisztikus pályán repülő törmelék visszatéréskor újra felizzik, és a bolygó éjszakai oldalán is vörös hőimpulzus látszik.
6. **Por- és koromfelhő:** a gomba alakú füstfelhő, majd a por fokozatosan beborítja a bolygót.

A szimuláció 75 másodperc után magától újraindul.

## Föld-textúrák

Alapesetben a kód futás közben a NASA-alapú Three.js textúrákat tölti be a jsDelivr CDN-ről: 4K nappali és éjszakai térképet, normal mapet, óceán-maszkot és felhőtérképet.
Ha teljesen offline vagy saját textúrát szeretnél, hozz létre egy `textures` mappát az `index.html` mellé, és tedd bele az alábbi fájlokat **ezekkel a nevekkel**. A kód először ezeket keresi:

| Fájlnév | Mit tartalmaz | Javasolt forrás |
|---|---|---|
| `earth_day.jpg` | nappali felszín | NASA Blue Marble / Solar System Scope (8K) |
| `earth_night.jpg` | városi fények | NASA Black Marble |
| `earth_specular.jpg` | óceán-maszk (fehér = víz) | |
| `earth_normal.jpg` | domborzati normal map | |
| `earth_clouds.png` | felhők (átlátszó PNG) | |
| `moon.jpg` | Hold | |

Ha semmi nem tölthető be, a program procedurálisan generált Földet használ, így sosem marad üres.

## Megjegyzések a valósághűségről

- **Lépték:** 1 m ≈ 3982 km. A becsapódó test a látvány kedvéért nagyított: a valódi Chicxulub-test kb. 10 km-es volt, ami ebben a léptékben csak 2,5 mm lenne.
- A **Föld forgása** és az események **időskálája** a látványhoz igazítva gyorsított, illetve a becsapódás körül lassított.
- Az egymást követő folyamatok sorrendje a nagy becsapódások tudományos modelljeit követi. Ilyen a ferde becsapódás aszimmetrikus törmelékszórása, a ballisztikus ejekta visszatéréskor bekövetkező izzása és a globális porréteg.

*Teljesítmény:* legfeljebb 9 000 izzó- és 3 500 füstrészecske. Ha Quest 3-on akadozna, az `index.html`-ben csökkentsd a `new Particles(9000, …)` és a `SphereGeometry(R, 256, 160)` értékeit.
