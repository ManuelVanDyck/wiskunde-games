# Wiskunde-games

Interactieve HTML-spellen voor de wiskundeles (4e secundair): Cirkelwijs (goniometrie), Wortelwijs (vierkantsvergelijkingen) en Tekenwijs (tweedegraadsongelijkheden). Elk spel is één zelfstandig bestand: open het in een browser, geen installatie of internet nodig. Werkt op laptop, tablet en telefoon.

**Speel online:** https://manuelvandyck.github.io/wiskunde-games/

## Spellen

| Map | Spel | Leerstof | Bestand |
|---|---|---|---|
| `Goniometrie/` | Cirkelwijs | De goniometrische cirkel: beeldpunt, draaien, sinus en cosinus, tangenslijn, spiegels, herleiden | [`Goniometrie/cirkelwijs.html`](Goniometrie/cirkelwijs.html) |
| `Vierkantsvergelijkingen/` | Wortelwijs | Tweedegraadsvergelijkingen oplossen: standaardvorm, ontbinding in factoren, som en product, discriminant, wortelformule, kortste methode | [`Vierkantsvergelijkingen/wortelwijs.html`](Vierkantsvergelijkingen/wortelwijs.html) |
| `Tweedegraadsongelijkheden/` | Tekenwijs | Tweedegraadsongelijkheden oplossen: tekenverloop, herleiden tot nul, oplossingenverzameling op de getallenas, product van factoren, toepassingen | [`Tweedegraadsongelijkheden/tekenwijs.html`](Tweedegraadsongelijkheden/tekenwijs.html) |

## Cirkelwijs

Open `Goniometrie/cirkelwijs.html` in een browser. Hulpkaart met de oplossingsmethode (pdf, A4): [`Goniometrie/cirkelwijs-hulpkaart.pdf`](Goniometrie/cirkelwijs-hulpkaart.pdf), ook te downloaden op het startscherm van het spel. Zes levels van telkens tien vragen, elk level los te kiezen:

1. **Beeldpunt**: waar ligt het beeldpunt van een hoek tussen 0° en 360°?
2. **Draaien maar**: negatieve hoeken en meer dan één draai (hoofdwaarde).
3. **Sinus & cosinus**: cos = x-coördinaat, sin = y-coördinaat; welke hoeken horen bij een waarde?
4. **Tangenslijn**: de tangens aflezen op de raaklijn in E(1, 0).
5. **Spiegels**: verwante hoeken: −α, 180° − α, 180° + α, 90° − α en 90° + α.
6. **Herleiden**: naar het eerste kwadrant in drie stappen: verwante hoeken kiezen, scherpe hoek tikken, teken kiezen.

De leerling antwoordt door op de cirkel te tikken of een antwoord te kiezen; elke vraag geeft uitleg met de tekening. Een tijdsklok per vraag is optioneel (standaard uit). De beste score per level en de keuze van de tijdsklok worden door de browser bewaard (localStorage).

De opbouw volgt hoofdstuk 1 van de cursus goniometrie (VBTL 4 D5, meetkunde). Handboeken en cursussen zelf horen niet in deze repo.

## Wortelwijs

Open `Vierkantsvergelijkingen/wortelwijs.html` in een browser. Hulpkaart met de oplossingsmethode (pdf, A4): [`Vierkantsvergelijkingen/wortelwijs-hulpkaart.pdf`](Vierkantsvergelijkingen/wortelwijs-hulpkaart.pdf), ook te downloaden op het startscherm van het spel. Zes levels van telkens tien vragen, elk level los te kiezen:

1. **Standaardvorm**: elke vergelijking in de vorm ax² + bx + c = 0 zetten en a, b en c aflezen.
2. **Ontbinding in factoren**: gemeenschappelijke factor, verschil van twee kwadraten of merkwaardige drieterm herkennen, het nulproduct schrijven en de wortels berekenen.
3. **Som en product**: S = −b/a en P = c/a berekenen en de twee getallen met die som en dat product vinden.
4. **Discriminant**: D = b² − 4ac berekenen en uit het teken het aantal oplossingen afleiden.
5. **Wortelformule**: x = (−b ± √D)/(2a) toepassen; D < 0 geeft V = ∅.
6. **Kortste methode**: per vergelijking de kortste methode kiezen en zelf uitvoeren.

Elke vraag loopt in stappen zoals het stappenplan van de cursus: wat je moet berekenen reken je eerst op een kladblad, daarna kies of tik je het antwoord. Bij elke foute stap krijg je uitleg over de misvatting (bijvoorbeeld het minteken bij −b of de factor 4 in D), en de volledige uitwerking verschijnt regel per regel. De tekening toont de parabool met het functievoorschrift f(x) = ax² + bx + c pas nadat je de wortels hebt berekend, als controle. Een stopwatch per reeks is optioneel (standaard uit). De beste score per level en de keuze van de klok worden door de browser bewaard (localStorage).

De opbouw volgt het stappenplan en de oefeningen uit het hoofdstuk tweedegraadsvergelijkingen van de cursus functies (VBTL 4 D5). Handboeken en cursussen zelf horen niet in deze repo.

## Tekenwijs

Open `Tweedegraadsongelijkheden/tekenwijs.html` in een browser. Hulpkaart met de oplossingsmethode (pdf, A4): [`Tweedegraadsongelijkheden/tekenwijs-hulpkaart.pdf`](Tweedegraadsongelijkheden/tekenwijs-hulpkaart.pdf), ook te downloaden op het startscherm van het spel. Zes levels van telkens tien vragen, elk level los te kiezen:

1. **Tekenverloop**: nulwaarden bepalen (D < 0, D = 0, D > 0) en de tekens van f in de tekentabel zetten.
2. **Herleiden tot nul**: haakjes, termen aan beide kanten en kommagetallen naar het linkerlid brengen; daarna a, b en c aflezen.
3. **Oplossingenverzameling**: V aflezen uit een kant-en-klare tekentabel en voorstellen op de getallenas met open en gesloten eindpunten.
4. **Volledige ongelijkheid**: de hele keten: herleiden → nulwaarden → tekentabel → V.
5. **Product van factoren**: één tekentabel met een rij per factor, de nulwaarden bovenaan van klein naar groot.
6. **Toepassingen**: waar ligt de grafiek onder of boven de x-as of van een andere functie; de otter, het hert en de discus.

Elke vraag loopt in stappen zoals in §2 en §3 van de cursus: wat je moet berekenen reken je eerst op een kladblad, daarna tik je de nulwaarden en de tekens in de tabel, en stel je de oplossingenverzameling samen op de getallenas (stukken aantikken, open eindpunten ○ tot gesloten eindpunten ● aanklikken). Bij elke foute stap krijg je uitleg over de misvatting (bv. tekens omgekeerd bij a < 0, eindpunten vergeten bij ≤, V omgekeerd afgelezen), en de uitwerking groeit regel per regel. De parabool verschijnt na de nulwaarden; op het einde wordt het stuk waar de ongelijkheid geldt groen gemarkeard, recht boven V op de getallenas. Niet-gehele nulwaarden worden afgerond op twee decimalen. Een stopwatch per reeks is optioneel (standaard uit). De beste score per level en de keuze van de klok worden door de browser bewaard (localStorage).

De opbouw volgt §1.6, §2, §3 en de oefeningen uit het hoofdstuk tweedegraadsfuncties van de cursus functies (VBTL 4 D5). Handboeken en cursussen zelf horen niet in deze repo.

## Een spel toevoegen

Maak per leerstof een map met daarin het HTML-bestand, voeg een rij toe aan de tabel hierboven en een kaart op de landingspagina (`index.html`). Houd elk spel in één bestand zonder externe afhankelijkheden. De site wordt automatisch gepubliceerd via GitHub Pages (tak `main`, zonder Jekyll dankzij `.nojekyll`).
