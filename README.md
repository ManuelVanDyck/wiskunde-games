# Wiskunde-games

Interactieve HTML-spellen voor de wiskundeles (4e secundair). Elk spel is één zelfstandig bestand: open het in een browser, geen installatie of internet nodig. Werkt op laptop, tablet en telefoon.

**Speel online:** https://manuelvandyck.github.io/wiskunde-games/

## Spellen

| Map | Spel | Leerstof | Bestand |
|---|---|---|---|
| `Goniometrie/` | Cirkelwijs | De goniometrische cirkel: beeldpunt, draaien, sinus en cosinus, tangenslijn, spiegels, herleiden | [`Goniometrie/cirkelwijs.html`](Goniometrie/cirkelwijs.html) |

## Cirkelwijs

Open `Goniometrie/cirkelwijs.html` in een browser. Zes levels van telkens tien vragen, elk level los te kiezen:

1. **Beeldpunt**: waar ligt het beeldpunt van een hoek tussen 0° en 360°?
2. **Draaien maar**: negatieve hoeken en meer dan één draai (hoofdwaarde).
3. **Sinus & cosinus**: cos = x-coördinaat, sin = y-coördinaat; welke hoeken horen bij een waarde?
4. **Tangenslijn**: de tangens aflezen op de raaklijn in E(1, 0).
5. **Spiegels**: verwante hoeken: −α, 180° − α, 180° + α, 90° − α en 90° + α.
6. **Herleiden**: naar het eerste kwadrant in drie stappen: verwante hoeken kiezen, scherpe hoek tikken, teken kiezen.

De leerling antwoordt door op de cirkel te tikken of een antwoord te kiezen; elke vraag geeft uitleg met de tekening. Een tijdsklok per vraag is optioneel (standaard uit). De beste score per level en de keuze van de tijdsklok worden door de browser bewaard (localStorage).

De opbouw volgt hoofdstuk 1 van de cursus goniometrie (VBTL 4 D5, meetkunde). Handboeken en cursussen zelf horen niet in deze repo.

## Een spel toevoegen

Maak per leerstof een map met daarin het HTML-bestand, voeg een rij toe aan de tabel hierboven en een kaart op de landingspagina (`index.html`). Houd elk spel in één bestand zonder externe afhankelijkheden. De site wordt automatisch gepubliceerd via GitHub Pages (tak `main`, zonder Jekyll dankzij `.nojekyll`).
