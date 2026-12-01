<h1 align="center">Great Gear Generator</h1>

<p align="center">
  <strong>Navrhni čelné evolventné súkolesie alebo zisti jeho parametre z nameraných rozmerov.</strong>
</p>

<p align="center">
  <a href="https://greatgeargenerator-bucala.surge.sh"><img alt="Otvoriť Great Gear Generator" src="https://img.shields.io/badge/Otvori%C5%A5%20aplik%C3%A1ciu-Surge-15756d?style=for-the-badge"></a>
  <a href="CHANGELOG.md#051"><img alt="Verzia rozhrania 0.5.1" src="https://img.shields.io/badge/Verzia-0.5.1-2d4855?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://github.com/bucala/GreatGearGenerator/actions/workflows/ci.yml"><img alt="Stav testov" src="https://github.com/bucala/GreatGearGenerator/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/bucala/GreatGearGenerator/actions/workflows/deploy.yml"><img alt="Stav nasadenia" src="https://github.com/bucala/GreatGearGenerator/actions/workflows/deploy.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="Licencia MIT" src="https://img.shields.io/badge/Licencia-MIT-586570"></a>
</p>

<p align="center">
  <a href="#od-merania-k-modelu">Vyskúšať príklad</a> ·
  <a href="#geometria">Geometria</a> ·
  <a href="#export">Export</a> ·
  <a href="#spustenie">Spustenie</a> ·
  <a href="#nasadenie">Nasadenie</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<a href="https://greatgeargenerator-bucala.surge.sh">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/workbench-light.png">
    <img src="docs/assets/workbench-dark.png" alt="Great Gear Generator 0.5.1 s parametrami návrhu, náhľadom súkolesia a geometrickými kontrolami">
  </picture>
</a>

Po otvorení aplikácie je aktívny režim **Z nameraného kusu**. Ak už poznáš modul a ďalšie parametre, vyber **Návrh z parametrov**. Verejná verzia počíta geometriu a vytvára exporty priamo v prehliadači.

| Režim | Čím začneš | Čo dostaneš |
| --- | --- | --- |
| **Z nameraného kusu** | Počet zubov, namerané priemery a ich tolerancia | Kandidátov modulu, uhla záberu a korekcie s odchýlkami od merania |
| **Návrh z parametrov** | Modul, počty zubov, uhol záberu, korekcie, šírka a otvory | 2D a 3D náhľad, kótovaný detail zuba, geometrické kontroly a exporty |

## Od merania k modelu

<details open>
<summary><strong>Vyskúšaj identifikáciu samostatného kolesa</strong></summary>

1. V režime **Z nameraného kusu** klikni na **Vyplniť príklad merania**. Príklad použije 24 zubov, hlavový priemer 52 mm, pätný priemer 43 mm, známy uhol 20° a toleranciu ±0,05 mm. Pole modulu zostane prázdne.
2. Klikni na **Nájsť kandidátov**. Porovnaj vypočítané priemery a ich odchýlky od merania.
3. Vyber **Preniesť kandidáta do návrhu**. Druhé koleso bude hypotetický protikus so 48 zubmi.

<details>
<summary>Odkry výsledok príkladu</summary>

Aplikácia nájde jeden prípustný kandidát s **modulom 2 mm** a korekciou `x = 0`. Po prenose ukáže pracovnú osovú vzdialenosť **72 mm** a prevod **2 : 1**.

![Výsledok identifikácie s modulom 2 mm a porovnaním nameraných priemerov](docs/assets/reverse-candidates.png)

</details>
</details>

<details>
<summary><strong>Identifikuj pár kolies alebo doplň vlastné merania</strong></summary>

Pre pár vyber **Súkolesie so známou vzdialenosťou** a zadaj oba počty zubov a nominálnu osovú vzdialenosť. Z priemerov môžeš zadať hlavový, pätný aj základný priemer z fitu evolventy. Neznáme priemery nechaj prázdne. Tolerancia platí pre každý zadaný priemer.

Aplikácia pracuje s číselnými rozmermi z merania alebo skenu. Import STL a automatické meranie skenu sú mimo rozsahu tejto verzie. Pri neznámom uhle skúša 14,5°, 20°, 25° a 30°. Aj jeden vyhovujúci kandidát platí len pre zadané merania a predpoklady vyhľadávania. [Postup reverzného návrhu](docs/REVERSE_ENGINEERING.md)

<img src="docs/assets/workbench-mobile.png" alt="Formulár merania v mobilnom rozložení" width="320">

</details>

## Geometria

V **Návrhu z parametrov** môžeš meniť modul od 0,2 do 10 mm, zadať 8 až 120 zubov na každé koleso a nastaviť rovnaký uhol záberu a šírku pre pár. Výpočet určí hlavové, rozstupové, základné a pätné priemery, pracovnú osovú vzdialenosť a súčiniteľ záberu.

| Pohľad | Ovládanie |
| --- | --- |
| **3D model** | Ťahaním otočíš kameru. Koliesko, dotykové gesto a tlačidlá ovládajú priblíženie. Animácia otáča kolesá proti sebe. |
| **2D náčrt** | Ťahaním posúvaš náčrt a tlačidlami alebo gestom meníš mierku. Pri animácii zostávajú kóty na mieste. |
| **Zub a zubová medzera** | Prepni detail pastorka a kolesa. Značky A až D prepájajú referenčné kružnice so samostatnou legendou. |

<details>
<summary><strong>Pozri svetlý 2D náčrt a kótovaný detail zuba</strong></summary>

![Svetlý 2D náčrt súkolesia s osovou vzdialenosťou a ovládaním priblíženia](docs/assets/workbench-light.png)

![Kótovaný detail zuba a medzery s legendou referenčných kružníc a ručnými rádiusmi](docs/assets/tooth-detail.png)

</details>

<details>
<summary><strong>Nastav zaoblenia a vyskúšaj ručné rádiusy</strong></summary>

V paneli **Zaoblenia modelu** zapni kruhový prechod päty, hlavy alebo hrán po šírke. Aplikácia navrhne polomery podľa geometrie. Pri voľbe **Ručne zadať rádiusy** platí každý zadaný polomer v mm pre obe kolesá a použije sa len pri príslušnom zapnutom zaoblení.

Pri predvolenom páre s 24 a 48 zubmi skús **0,4 mm** pre pätu, **0,12 mm** pre hlavu a **0,03 mm** pre hrany po šírke. Skutočne použité hodnoty uvidíš v legende zuba aj v PDF. Ak ručná hodnota nevyhovuje, aplikácia zobrazí chybu a zablokuje export.

Zaoblenie hrán po šírke zapne aj prechody päty a hlavy a podporuje najviac **60 zubov na koleso**. 3D náhľad a STEP v tomto režime vychádzajú z rovnakých CAD telies. [Rovnice, obmedzenia a kontroly rádiusov](docs/ENGINEERING.md#hlava-zuba-a-hrany-po-šírke)

</details>

Panel **Analýza návrhu** overuje riziko podrezania, evolventnú interferenciu, súčiniteľ záberu a hrúbku hlavy zuba. Zahŕňa predbežný Hertzov odhad kontaktného napätia a Lewisov odhad ohybu pre nekorigované 20° ozubenie. [Výpočtový model](docs/ENGINEERING.md)

## Export

| Súbor | Obsah | Spustenie |
| --- | --- | --- |
| **SVG** | Kótovaný rez zuba a medzery s legendou a polomermi | Vyber pastorok alebo koleso a klikni na **Stiahnuť kótovaný SVG**. |
| **PDF** | Anglická výpočtová správa s rozmermi, kontrolami, zaťažením a použitými rádiusmi | Klikni na **Výpočtová správa** pri vypočítanom návrhu. |
| **STEP** | Dve CAD telesá s otvormi a zvolenými zaobleniami | Po úspešných geometrických kontrolách povoľ návrhový STEP s aproximáciou a klikni na **Stiahnuť STEP**. |

> **Rozsah použitia.** STEP používa B-spline aproximáciu evolventy a návrhové kruhové prechody. Kóty v SVG vychádzajú z analytického výpočtu. Výsledky slúžia na predbežný návrh. Výrobná trochoida, bočná vôľa a pevnostné overenie podľa ISO 6336 / DIN 3990 sú mimo rozsahu. [Podrobnosti o presnosti a zaťažení](docs/ENGINEERING.md)

## Spustenie

**Online** otvor [Great Gear Generator][app]. Pre lokálny vývoj potrebuješ **Node.js 24** a npm.

```sh
cd frontend
npm ci
npm run dev
```

Vite vypíše adresu lokálnej aplikácie. Produkčný build vyskúšaš cez `npm run build` a `npm run preview`.

<details>
<summary><strong>Voliteľný Python backend a API</strong></summary>

Vo Windows spustí `.\scripts\start.ps1` aplikáciu na `http://127.0.0.1:8000`. Potrebuje Python 3.13, uv a Node.js 24. Frontend používa prehliadačový režim, kým ho nezostavíš s `VITE_RUNTIME=api`.

FastAPI vystavuje `GET /api/health` a požiadavky `POST /api/analyze`, `POST /api/generate-report` a `POST /api/generate-step`. Interaktívnu špecifikáciu má spustený backend na `/docs`. STEP vyžaduje `allow_approximation: true`. Voľby zaoblení majú hodnoty 0 alebo 1 a ručné hodnoty `root_radius`, `tip_radius` a `face_radius` sú v mm. [Spustenie API a prepnutie režimu](docs/DEPLOYMENT.md#voliteľný-pôvodný-python-backend)

</details>

<details>
<summary><strong>Spusti lokálne testy a over exporty</strong></summary>

Z koreňa projektu spusti Python testy, potom frontendové a prehliadačové testy.

```sh
uv sync --frozen --group dev
uv run pytest -q
uv run ruff check backend scripts
uv run ruff format --check backend scripts
cd frontend
npm ci
npm test
npm run build
npx playwright install chromium
npm run test:e2e
cd ..
uv run python scripts/verify_browser_exports.py
```

Testy pokrývajú výpočtové prípady, identifikáciu z meraní, prenos kandidáta, 2D/3D ovládanie, ručné rádiusy a export. Overenie otvorí stiahnutý STEP cez CadQuery a skontroluje PDF a SVG. Výstupy nájdeš v `output/`.

</details>

## Nasadenie

Push alebo zlúčenie do vetvy `main` spustí kontrolu a po jej úspechu nasadenie na Surge. Ručne ho spustíš cez **Run workflow → main** alebo v adresári `frontend` príkazom `npm run deploy:request`. [Deploy to Surge][deploy]

```mermaid
flowchart LR
  A["main alebo Run workflow"] --> B["Testy a build"]
  B --> C["Publikovanie na Surge"]
  C --> D["Overenie verzie a exportov"]
```

Po nasadení workflow overí zverejnený commit cez HTTPS a otestuje exporty na verejnej adrese. [Nasadená revízia](https://greatgeargenerator-bucala.surge.sh/build-info.json) · [Postup nasadenia a obnovy](docs/DEPLOYMENT.md)

## Changelog

**0.5.1** otvára merací formulár hneď pod prepínačom režimov. **0.5.0** pridala ručné rádiusy. **0.4.1 až 0.4.3** sprehľadnili výkres a pridali ovládanie 3D aj 2D pohľadu. [Úplná história verzií a súvisiacich commitov](CHANGELOG.md)

[app]: https://greatgeargenerator-bucala.surge.sh
[deploy]: https://github.com/bucala/GreatGearGenerator/actions/workflows/deploy.yml
