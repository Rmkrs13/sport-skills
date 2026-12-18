# Afspraken voor de HTML-presentatie

## Vertrek altijd van het sjabloon

- Kopieer assets/sjabloon.html naar de projectmap met een bestandsopdracht. Typ het niet over: dat kost tokens en zo sluipen er fouten in.
- Pas daarna alleen aan: de kleuren en de lettertypes in :root (--titel voor de titels, --font voor de rest), extra CSS voor deze presentatie, en de slides tussen `<main>` en `</main>` met hun notities.
- Laat het blok BEDIENING staan zoals het is: de CSS die begint met "BEDIENING MET DE MUIS" en het eerste stuk van het script. Het script blijft het enige script, onderaan het bestand, met de bediening bovenaan.
- Pas je later iets aan, verander dan alleen de regels die nodig zijn. Schrijf het bestand nooit opnieuw voor een kleine wijziging.

## Beeld

- Kies per slide een opbouw uit het sjabloon:
  - `slide foto`: foto over de hele slide, titel onderaan. Met `slide foto boven` staat de titel bovenaan.
  - `slide half`: foto op de rechterhelft, titel links op een kleurvlak. Met `slide half links` staat de foto links.
  - `slide vrij`: uitgesneden beeld op wit, titel ernaast (T2).
  - `slide groot`: één reuzegroot woord of getal op een kleurvlak. Hoogstens één keer per presentatie.
- Het verloop op een fotoslide dient alleen om de titel leesbaar te houden. Voeg geen andere lagen, lijnen of vormen toe.
- Foto's minstens 1920 px breed voor een volledige slide, 1200 px voor een halve. Ze vullen hun vlak met object-fit: cover. Stuur met object-position welk deel je ziet, en trek een foto nooit uit verhouding.
- Geef elke foto een alt-tekst die zegt wat erop staat.
- Zet de foto's tijdens het bouwen in een map beelden/ naast het bestand. Verklein ze tot 1920 px breed, als jpg.
- Als alles klopt, zet je ze met een kort script als base64 in het HTML-bestand. Dan werkt de presentatie zonder internet en blijft het één bestand. Typ die code nooit zelf uit en toon ze niet in de chat. Lukt dat niet, dan blijft de map beelden/ naast het bestand staan: zeg de student dat die mee moet.
- Link niet naar foto's op een andere website. Zonder internet is je slide dan leeg.

## Wat het bestand moet kunnen

- Eén zelfstandig HTML-bestand. Alleen lettertypes mogen van buiten komen (Google Fonts), of je bedt ze in als het huislettertype niet online staat.
- Een vaste scène van 1920 x 1080 die meeschaalt met het venster (16:9, zwarte randen). Zo ziet elke slide er op elk scherm hetzelfde uit.
- Toetsen: pijl rechts of omlaag, spatie of PageDown = verder; pijl links of omhoog, Backspace of PageUp = terug. Een presenter-remote stuurt PageUp en PageDown, dus die werkt meteen (checklist T8). Home en End = eerste en laatste slide, N = sprekersnotities, B = zwart scherm, ? = venster met alle toetsen, Esc = zwart scherm of hulpvenster sluiten.
- Op een touchscreen veeg je naar links of rechts.
- Muis: beweeg je de muis, dan verschijnen pijltjes links en rechts en knoppen rechtsboven. Stil je de muis, dan verdwijnt alles, ook de cursor.
  - Bewerken (potlood of E): klik op een tekst op de slide en typ. Opslaan (knop of Ctrl/Cmd+S) schrijft het HTML-bestand terug met de nieuwe tekst. In Chrome en Edge kies je het bestand zelf; in andere browsers komt het in Downloads.
  - Overzicht (raster of O): alle slides als miniatuur, klik om ernaartoe te springen.
  - Volledig scherm (F).
- Stappen per slide: elementen met data-step="1", "2" ... verschijnen bij een klik, op het moment dat de student erover vertelt (B3, T5). Pas als alle stappen getoond zijn, gaat de volgende klik naar de volgende slide.
- Tekst die een script zelf invult (een timer, een teller) krijgt het attribuut data-noedit, zodat niemand ze per ongeluk bewerkt.
- Sprekersnotities per slide in een aside met class notes. Ze zijn nooit zichtbaar op de slide zelf.
- Geen paginanummer, presentatietitel of sectienaam op de slides. Een logo alleen als de huisstijl het vraagt: onbewerkt, telkens op dezelfde plek.
- Afdrukken naar pdf (Ctrl/Cmd+P, Opslaan als pdf) geeft één slide per pagina, met alle stappen zichtbaar en zonder knoppen.
- Het bestand moet ook werken in een afgeschermde weergave (een iframe, zoals in een chatvenster of op Canvas). Gebruik dus geen history.replaceState, localStorage of cookies, of zet ze in een try/catch zodat de rest van het script blijft werken.
- Tekst op de scène minstens 24 px, titels minstens 150 px en vet. Voldoende contrast (L4).
- Bij prefers-reduced-motion valt alle beweging weg.
- Filmpjes of geluid (fase 2, T6): korter dan 31 seconden, starten vanuit de slide met een klik.

## Na het bouwen

Zeg de student in één zin: beweeg de muis voor de pijltjes en knoppen, met het potlood pas je tekst aan en met Opslaan bewaar je het bestand.

Het idee van de vaste, meeschalende scène komt uit frontend-slides van Zara Zhang (MIT-licentie, github.com/zarazhangrui/frontend-slides).
