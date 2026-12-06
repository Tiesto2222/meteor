# 🚀 Orbitális védelem – WebXR űrhajós játék (Meta Quest 3)

Külső nézetes űrhajós lövöldözős játék a Föld körüli pályán. Te irányítod a kis vadászgépet, az ellenséges hajók hullámokban érkeznek feléd.
A teljes játék egyetlen `index.html` fájl (Three.js + WebXR).

## Feltöltés GitHub Pagesre
1. GitHub → **New repository** (pl. `orbit-vr`, **Public**).
2. **Add file → Upload files** → `index.html` → **Commit changes**.
3. **Settings → Pages** → Branch: `main`, `/ (root)` → **Save**.
4. Quest 3 → Meta Quest Browser → `https://<felhasználóneved>.github.io/orbit-vr/` → **ENTER VR**.

## Irányítás
| Quest 3 | Asztali gép | Művelet |
|---|---|---|
| Bal kar (thumbstick) | WASD / nyilak | Hajó mozgatása |
| Jobb (vagy bal) ravasz | Szóköz | Lézer (enyhe célrásegítéssel) |
| Markolat (grip) | E | Önirányító rakéta (területi sebzés) |
| B / Y gomb | – | Hajó középre állítása a fejmagasságodhoz |
| Ravasz a játék végén | Enter | Új játék |

## Játékmenet
- **Portyázók** (vörös, 3 pengés): kígyózva rontanak rád, és közelről lőnek. 1 találat elég.
- **Ágyúnaszádok** (borostyán, 4 pengés, a 2. hullámtól): megállnak előtted, oldalaznak és sorozatban tüzelnek. 4 találat kell.
- Ütközés: −30 páncél, lövedéktalálat: −12.
- Minden hullám végén +25 páncél és +2 rakéta jár. A hullámok egyre gyorsabbak és sűrűbbek.
- A rekord a böngészőben tárolódik.

## Kényelem
A hajód mozog, te állsz: a „repülés” érzetét a szembe áramló űrpor adja, így nincs mesterséges kameramozgás, ami VR-rosszullétet okozhatna. Ülve is játszható; ilyenkor nyomd meg a B/Y gombot a hajó magasságának beállításához.

## Föld-textúrák
A Föld-textúrákat (4K nappali/éjszakai térkép, normal map, óceánmaszk, felhők) futás közben a jsDelivr CDN-ről tölti be a program.
Offline vagy saját textúrához tedd az `index.html` mellé egy `textures/` mappába ezeket: `earth_day.jpg`, `earth_night.jpg`, `earth_specular.jpg`, `earth_normal.jpg`, `earth_clouds.png`, `moon.jpg`.
