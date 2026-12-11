# The TCG Plug – koppeling

Dit programma zet betaalde bestellingen uit Shopify (TikTok én webshop) automatisch in de wachtrij van het kluis-dashboard, toont de TikTok live-chat en print labels op de Dymo.

## Eenmalig instellen

1. **Node.js installeren.** Download de LTS-versie van https://nodejs.org en installeer met de standaardinstellingen.
2. **DYMO Connect installeren** via https://www.dymo.com/online-support.html, en daarna pas de Dymo met USB aansluiten.
3. **Deze map uitpakken**, bijvoorbeeld op het bureaublad van de stream-pc.
4. **Een Shopify-app aanmaken** (alleen leesrechten voor bestellingen):
   - Log in op Shopify en open via je profielmenu het **Dev Dashboard** (of ga naar https://dev.shopify.com/dashboard).
   - Maak een nieuwe app aan, bijvoorbeeld "TCG Plug wachtrij".
   - Kies bij de API-rechten (scopes) **read_orders**, **read_customers** en **read_products** (die laatste is nodig om producten met de tag *sealed* over te slaan), en vraag toegang tot **beschermde klantgegevens: naam**. Sla op en publiceer (release) de versie.
   - Installeer de app op de winkel.
   - Kopieer bij de instellingen van de app de **Client ID** en het **Client Secret**.
5. **Programma starten:** dubbelklik op `start.bat` (Windows) of `start.command` (Mac).
6. **Instellingen invullen** op http://localhost:3000/setup: winkelnaam (het stuk vóór `.myshopify.com`), Client ID, Client Secret en de TikTok-gebruikersnaam van de stream. Klik op *Opslaan*. Bovenaan moet daarna **Shopify verbonden** staan.
7. **Testen:** open het dashboard (http://localhost:3000) en klik op de instellingenpagina op *Testbestelling sturen* en *Testlabel printen*.

## Like-teller in het kluis-scherm

Boven *Nu aan de beurt* staat een like-teller voor de streamer: het aantal likes van de live, het doel, een balk en hoeveel er nog nodig zijn. Bij het doel staat er "🎉 Doel gehaald! Tijd voor de giveaway". Het doel komt uit dezelfde instelling als de strook (⚙︎ Instellingen → 📺 Strook in OBS). Is het like-doel 0, dan is de teller weg.

## Strook zonder kluis

Standaard staan de **bedragen niet** in de strook: links zie je het aantal packs per kluis (bij twee kluizen om en om, elke 6 seconden), daarnaast wie er aan de beurt is, de 3 klanten die daarna komen (met "+ nog 2" als er meer wachten), de like-teller en de tekst eronder. Wil je de oude strook mét bedragen terug, zet dan bij ⚙︎ Instellingen → 📺 Strook in OBS het vinkje **Bedragen in de strook tonen (oude strook)** aan. Het kluis-scherm in het dashboard zelf blijft gewoon werken.

## Sealed niet in de TikTok-wachtrij

Bestellingen met **sealed** komen niet in de wachtrij en krijgen geen sticker. Het programma kijkt naar de **verzendmethode** (bijv. *Sealed en verzenden*), de tag op de **bestelling** en de tag op het **product**:
- Alleen sealed producten in de bestelling: de hele bestelling wordt overgeslagen.
- Sealed én iets anders (bijv. een kluis-pack): de bestelling komt wel in de wachtrij, maar zonder de sealed producten.

Voor de tag op het product moet de Shopify-app het recht **read_products** hebben. Heeft hij dat niet, dan kijkt het programma alleen naar de tag op de bestelling (dat staat dan in het zwarte venster). Wat er is overgeslagen zie je ook in het zwarte venster ("Overgeslagen: #1234 …").

## Snelkoppeling op het bureaublad

Dubbelklik één keer op **Snelkoppeling maken.bat**. Er verschijnt dan op het bureaublad een icoon **The TCG Plug** met het logo. Daarmee start je voortaan het programma; het zwarte venster opent dan geminimaliseerd onderin de taakbalk (laat het open staan) en het dashboard opent vanzelf.

Verplaats de map met het programma niet meer nadat je de snelkoppeling hebt gemaakt. Doe je dat toch, dubbelklik dan opnieuw op *Snelkoppeling maken.bat*.

## Tijdens de stream

- Dubbelklik op `start.bat` en **laat het zwarte venster open**. Het dashboard opent vanzelf in een eigen venster.
- Gebruik dat venster (of http://localhost:3000) op de stream, bijvoorbeeld in OBS via vensteropname.
- Rechtsboven staat of Shopify verbonden is. Die melding verdwijnt in presentatiemodus.
- Alleen **betaalde** bestellingen komen in de rij. Elke bestelling komt er maar één keer in, ook als je het programma herstart.
- Bestellingen die binnenkomen terwijl het dashboard dicht is, verschijnen zodra je het opent.

## Live chat

Naast de kluis en de wachtrij staat een derde kolom met de live-chat van TikTok. Die blijft ook in presentatiemodus in beeld, zodat de streamer alles vanuit één scherm ziet.

- Bovenaan staat **👋 Net binnen**: de laatste tien kijkers die de live binnenkwamen, handig om ze te verwelkomen.
- Daaronder komen reacties, gifts (🎁), nieuwe volgers (⭐) en shares binnen.
- Klik op een naam om die meteen in het klantnaam-veld van de wachtrij te zetten.
- Met **💬 Chat** rechtsboven klap je de kolom in of uit.
- De chat werkt zodra de TikTok-gebruikersnaam is ingevuld op de instellingenpagina en de stream live is. Is de stream nog niet live, dan probeert het programma het elke minuut opnieuw.
- Op de instellingenpagina staat een knop *Testchat sturen* om het te proberen zonder live te zijn.

## Labels printen

Bij het afronden van een klant (*Volgende klant* of *Klant klaar*) print het programma automatisch een label met de naam van de klant, wat hij gekocht heeft, de datum en een volgnummer. Het label is gemaakt voor **Dymo 11352 (54 × 25 mm)**.

- De labels gaan **rechtstreeks via DYMO Connect** naar de Dymo. Er verschijnt geen printvenster en de printer hoeft niet in de printerlijst van Windows te staan. DYMO Connect moet wel geïnstalleerd zijn; openen is niet nodig.
- Zet in het dashboard bij **⚙︎ Instellingen** het vinkje **Label printen bij afronden** aan.
- Op de instellingenpagina (http://localhost:3000/setup) zie je onder **Labelprinter (Dymo)** welke Dymo het programma gevonden heeft, en kun je een **testlabel** printen.
- Staat de tekst niet precies in het midden van het label? Vul op de instellingenpagina bij **Label verschuiven** een paar millimeter in (min = naar links/omhoog, plus = naar rechts/omlaag) en klik op **Opslaan en testlabel printen**. Herhaal tot het goed staat.
- Lukt printen via DYMO Connect niet, dan valt het dashboard terug op het gewone printvenster van de browser.

## Namen van kopers

Alle bestellingen komen uit Shopify, ook die van TikTok. In de wachtrij staat per bestelling:

- **Voornaam, eerste letter van de achternaam en bestelnummer**, bijvoorbeeld *Tim V. · #1042*. Zo zijn twee klanten met dezelfde voornaam uit elkaar te houden. (Tussenvoegsels worden kleine letters: "van der Berg" wordt "vdB.", "de Vries" wordt "dV.") Liever alleen de voornaam? Kies op de instellingenpagina bij *Naam in de wachtrij* voor *Alleen voornaam*. Geeft Shopify geen voornaam mee, dan staat er *Bestelling #1042*.
- **Wat er besteld is**, eronder.
- Een icoontje voor waar de bestelling vandaan komt: 🛒 = via TikTok, 🛍️ = via de webshop.

Standaard komen alleen **TikTok-bestellingen** in de rij: bestellingen via het TikTok-kanaal, of webshop-bestellingen waarbij de klant voor TikTok heeft gekozen. Bestellingen voor **Whatnot** worden overgeslagen; in het zwarte venster zie je welke. Dit kun je op de instellingenpagina veranderen bij *Welke bestellingen in de wachtrij?*

Alleen **betaalde** bestellingen komen in de rij, en elke bestelling maar één keer. Op het label staan dezelfde naam en hetzelfde bestelnummer, plus onderaan de **postcode** van het verzendadres, handig bij het inpakken. De postcode komt alleen op de sticker, nooit in beeld op de stream.

## Korte productnamen

TikTok-productnamen zijn vaak lang. Op de instellingenpagina kun je per regel een vertaling opgeven, bijvoorbeeld:

```
Booster Bundle = Ascended Heroes bundle
Booster Pack = Ascended Heroes pack
```

## Presentatiemodus en kluis kraken

- In **presentatiemodus** staan alleen de kluis, de wachtrij en de chat in beeld, zonder logo en knoppen. Beweeg de muis naar **rechtsboven** om de knoppen weer te zien (bijv. om presentatiemodus uit te zetten).
- **God Pack gepulld?** Klik **vijf keer op het hendelwiel** van de kluis (binnen twee seconden). Het wiel draait, de deur zwaait open en de confetti valt. Klik ergens om te sluiten.

## Kluis-thema (Ascended Heroes · God Pack of 30th Celebration · RGB Mew)

Klik op **⚙︎ Instellingen** en kies bij **Kluis-thema** het thema. Het programma vraagt of je een **nieuwe kluis** wilt starten:
- **OK**: de kluis begint opnieuw met de standaardstand van dat thema (Ascended Heroes: 200 packs à € 16,99; 30th Celebration: 100 packs à € 18,25).
- **Annuleren**: alleen het uiterlijk wisselt, de huidige stand blijft staan.

Bij **Aantal packs** en **Waarde per pack** kun je de stand daarna altijd nog precies goed zetten. Titel, kaarten onderaan, de kraak-melding (GOD PACK!) en de story gaan automatisch mee.

## Twee kluizen: Ascended Heroes en 30th Celebration

- **Story:** in het 📸 Story-venster kies je bij *Welke kluis* voor Ascended Heroes of 30th Celebration; bedrag, packs en kaarten passen zich aan. Bij *Wanneer* staat ook **🔴 Nu live!**: dan wordt de kop "We zijn nu LIVE! Kom snel kijken!" met een knipperend rood bolletje.

Naast de Ascended Heroes-kluis staat nu een tweede kluis: **30th Celebration** (met de RGB Mews). Elke kluis heeft een eigen stand.
- Packs en prijs per pack van de 30th-kluis stel je in bij **⚙︎ Instellingen → Tweede kluis: 30th Celebration**. Daar zet je hem ook aan of uit.
- **+ / −** onder de kluis tellen per kluis. In presentatiemodus: toetsen **+ / −** voor Ascended Heroes en **] / [** voor 30th Celebration.
- **Kraken:** 5x snel op het wiel van de kluis die gekraakt wordt. Bij de 30th-kluis verschijnt **RGB MEW!**.
- De **OBS-strook** toont beide kluizen naast elkaar, met wie er aan de beurt is.

## Andere labelprinter (bijv. LW650 van 123inkt)

Het programma kan ook printen naar een labelprinter die géén Dymo is, rechtstreeks via Windows (net als de Whatnot-Stickerprinter):
1. Installeer de printer gewoon in Windows (met de driver van de fabrikant) en kijk of hij bij **Printers en scanners** staat.
2. Ga naar `http://localhost:3000/setup`, kies bij **Soort printer** voor **Andere labelprinter via Windows**.
3. Kies de printer (bijv. de LW650) en de **labelmaat** (bijv. **89 × 28 mm**) en klik op **Printer opslaan**.
4. Klik op **Opslaan en testlabel printen**. Staat de tekst niet mooi in het midden, verschuif hem dan met de velden *Label verschuiven* (in mm) en print opnieuw.

## Extra sticker

Nog een sticker nodig (bijv. voor een tweede zakje, of de eerste is mislukt)? Klik op **🏷️ Extra sticker** onder *Volgende klant*, of druk op de toets **P** (werkt ook in presentatiemodus). Dan wordt de **laatst geprinte sticker** nog een keer geprint: zelfde naam, product, postcode en volgnummer.

## Als een sticker niet print

Reageert de printer even niet (bijvoorbeeld omdat de printservice van DYMO Connect vastloopt), dan raakt er geen sticker kwijt:
- Onderin het dashboard verschijnt een rode melding, bijv. **"2 stickers wachten op de printer"**.
- Het programma probeert het **elke 15 seconden vanzelf opnieuw** en print de gemiste stickers alsnog, in de goede volgorde. Daarna verschijnt **"✓ Alle stickers zijn alsnog geprint"**.
- Gaat het niet vanzelf goed? Open DYMO Connect één keer en sluit het weer (of herstart de pc) en klik op **Opnieuw proberen**.
- Met **Wissen** gooi je de wachtende stickers weg (bijv. als je ze al met de hand hebt geschreven).

Stickers gaan bovendien altijd één voor één naar de printer, ook als je snel achter elkaar op Volgende klant drukt. Dat voorkomt dat de printservice vastloopt.

## OBS-strook

Een smalle, scherpe strook voor in de stream, met de kluis (bedrag en packs), wie er nu aan de beurt is en de God Pack-kaarten. De achtergrond is doorzichtig, dus de camera blijft eromheen zichtbaar.

1. Open OBS en klik bij **Bronnen** op **+** en kies **Browser**.
2. Vul bij **URL** in: `http://localhost:3000/strook`
3. Zet **Breedte** op **1080** en **Hoogte** op **190**. Klik op **OK**.
4. Sleep de strook naar de gewenste plek, bijvoorbeeld op de naad tussen de twee camera's.

Alles loopt live mee met het dashboard: + en − bij de packs, Volgende klant en het kraken met vijf klikken op het wiel (dan verschijnt **GOD PACK!** met confetti in de strook). Het programma moet daarvoor gewoon aan staan. Bedienen doe je in het dashboard; de strook is alleen om naar te kijken. Onder de strook staat een balkje met eigen tekst (bijv. "🎁 150K LIKES = GIVEAWAY 30TH PACK ❤️"); die tekst pas je aan bij ⚙︎ Instellingen → *Tekst onder de strook*. Leeg laten = geen balkje. Met **❄️ Kerstsfeer** (ook in dat blok) valt er sneeuw in de strook en ligt er een sneeuwlaagje op de rand; dit staat tot 7 januari vanzelf aan en daarna vanzelf uit, maar je kunt het altijd zelf aan- of uitzetten. Bij *Like-doel* zet je bijv. 150000: dan staat er een live like-teller met voortgangsbalk in het balkje (❤️ 82.400 / 150.000). Bij het halen van het doel komt er confetti en staat er "150K LIKES BEHAALD!". 0 = geen teller. Na een update van het programma laadt de strook zichzelf binnen ongeveer 15 seconden opnieuw; in OBS hoef je dan niets te doen.

## Story voor de volgende stream

Klik aan het eind van de stream rechtsboven op **📸 Story**. Kies de dag (bijv. *Morgen*) en de tijd. De tussenstand van de kluis en het aantal packs worden automatisch overgenomen. Klik op **🎬 Video downloaden**: het programma speelt de bewegende story af (ongeveer 11 seconden, laat het venster open) en zet daarna een video van 1080 × 1920 in de map Downloads, klaar om op TikTok te posten. Met **▶ Voorbeeld afspelen** kijk je eerst hoe hij wordt, en met **⬇ Alleen afbeelding** download je een stilstaande versie.

## Kluisstand altijd bewaard

De stand van de kluis (packs, waarde), de wachtrij en de vaste klanten worden bij elke wijziging opgeslagen in `data/dashboard.json` op de pc.

- Sluit je het dashboard, herstart je de pc of werk je het programma bij: alles staat er weer precies zo.
- Heb je het dashboard in meerdere vensters open (bijvoorbeeld één voor OBS en één om te bedienen), dan lopen die automatisch gelijk.
- Elke wijziging van het aantal packs of de waarde per pack komt in `data/kluis-logboek.jsonl`, met tijd en totaalbedrag. Zo kun je altijd terugzien hoe de kluis gegroeid is.

## Updates

Het programma kan zichzelf bijwerken.

- Bij het opstarten kijkt het of er een nieuwe versie is. Zo ja, dan staat dat in het zwarte venster.
- Klik in het dashboard op **⚙︎ Instellingen**. Staat er een nieuwe versie (er brandt dan een gouden stipje bij Instellingen), klik dan onder **Updates** op **Bijwerken**. Na een paar seconden laadt het dashboard vanzelf opnieuw. (Het kan ook nog via http://localhost:3000/setup.) Het programma downloadt de nieuwe versie, controleert of alles goed binnen is, maakt een reservekopie van de oude versie (map `reservekopie`) en start daarna vanzelf opnieuw.
- De map `data`, met de instellingen en sleutels, wordt nooit aangeraakt.
- Bijwerken liever niet midden in een stream doen; het herstarten duurt een paar seconden.

## Let op

- In de map `data` staan je sleutels. **Deel die map met niemand.**
- Het dashboard op localhost heeft een eigen geheugen, los van de online versie. Vaste klanten en producten bouw je hier dus opnieuw op.
- Gaat er iets mis, dan staat de foutmelding in het zwarte venster. Stuur die tekst door, dan is het snel opgelost.
