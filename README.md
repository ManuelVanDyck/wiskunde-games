# Wiskunde-games

Interactieve HTML-spellen voor de wiskundeles (4e secundair): Cirkelwijs (goniometrie) en Wortelwijs (vierkantsvergelijkingen). Elk spel is één zelfstandig bestand: open het in een browser, geen installatie of internet nodig. Werkt op laptop, tablet en telefoon.

**Speel online:** https://manuelvandyck.github.io/wiskunde-games/

## Spellen

| Map | Spel | Leerstof | Bestand |
|---|---|---|---|
| `Goniometrie/` | Cirkelwijs | De goniometrische cirkel: beeldpunt, draaien, sinus en cosinus, tangenslijn, spiegels, herleiden | [`Goniometrie/cirkelwijs.html`](Goniometrie/cirkelwijs.html) |
| `Vierkantsvergelijkingen/` | Wortelwijs | Tweedegraadsvergelijkingen oplossen: standaardvorm, ontbinding in factoren, som en product, discriminant, wortelformule, kortste methode | [`Vierkantsvergelijkingen/wortelwijs.html`](Vierkantsvergelijkingen/wortelwijs.html) |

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

## Wortelwijs

Open `Vierkantsvergelijkingen/wortelwijs.html` in een browser. Zes levels van telkens tien vragen, elk level los te kiezen:

1. **Standaardvorm**: elke vergelijking in de vorm ax² + bx + c = 0 zetten en a, b en c aflezen.
2. **Ontbinding in factoren**: gemeenschappelijke factor, verschil van twee kwadraten of merkwaardige drieterm herkennen, het nulproduct schrijven en de wortels berekenen.
3. **Som en product**: S = −b/a en P = c/a berekenen en de twee getallen met die som en dat product vinden.
4. **Discriminant**: D = b² − 4ac berekenen en uit het teken het aantal oplossingen afleiden.
5. **Wortelformule**: x = (−b ± √D)/(2a) toepassen; D < 0 geeft V = ∅.
6. **Kortste methode**: per vergelijking de kortste methode kiezen en zelf uitvoeren.

Elke vraag loopt in stappen zoals het stappenplan van de cursus: wat je moet berekenen reken je eerst op een kladblad, daarna kies of tik je het antwoord. Bij elke foute stap krijg je uitleg over de misvatting (bijvoorbeeld het minteken bij −b of de factor 4 in D), en de volledige uitwerking verschijnt regel per regel. De tekening toont de parabool met het functievoorschrift f(x) = ax² + bx + c pas nadat je de wortels hebt berekend, als controle. Een stopwatch per reeks is optioneel (standaard uit). De beste score per level en de keuze van de klok worden door de browser bewaard (localStorage).

De opbouw volgt het stappenplan en de oefeningen uit het hoofdstuk tweedegraadsvergelijkingen van de cursus functies (VBTL 4 D5). Handboeken en cursussen zelf horen niet in deze repo.

## Een spel toevoegen

Maak per leerstof een map met daarin het HTML-bestand, voeg een rij toe aan de tabel hierboven en een kaart op de landingspagina (`index.html`). Houd elk spel in één bestand zonder externe afhankelijkheden. De site wordt automatisch gepubliceerd via GitHub Pages (tak `main`, zonder Jekyll dankzij `.nojekyll`).
