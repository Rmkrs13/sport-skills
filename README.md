# Skills sportopleidingen

Een plugin-marktplaats voor ChatGPT en Codex, met één skill: **overtuigende-presentatie**.

Die skill doet vooral twee dingen:

1. **Anti-AI-slop:** hij helpt je een presentatie maken die er niet uitziet als elke andere AI-presentatie.
2. **Slides die je zelf beheert:** je past tekst aan, slaat op en springt tussen slides, zonder AI opnieuw te laten bouwen.

## Anti-AI-slop

AI-slop is wat AI kiest als jij niet kiest. Daarom:

- stelt de skill eerst vragen, en kies jij de boodschap, de stijl en het slideplan;
- zet hij beeld op de eerste plaats: bijna elke slide is een sterke foto met een grote, vette, korte titel. Hij vraagt eerst naar je eigen foto's;
- laat hij versiering weg: geen streepjes, lijntjes, bolletjes of iconen die niets vertellen;
- vermijdt hij 18 signalen van AI-slop, elk met een oplossing. Bijvoorbeeld paarse gloed, kaartjes in kaartjes, drie identieke tegels, holle tekst, emoji als opsommingsteken, cijfers zonder bron en "Vragen?" als laatste slide;
- jureert hij het resultaat op die signalen en op de checklist overtuigende presentatie, met 48 criteria.

Alle signalen staan in [slop-signalen.md](plugins/overtuigende-presentatie/skills/overtuigende-presentatie/references/slop-signalen.md).

## Je slides beheren

Je krijgt één HTML-bestand dat je opent in Chrome of Edge. Beweeg je muis en de knoppen verschijnen.

| Wat | Knop of toets |
|---|---|
| Verder en terug | pijltjes links en rechts, of de pijltjestoetsen |
| Tekst bewerken | potlood of E |
| Opslaan | de knop Opslaan, of Ctrl/Cmd + S |
| Overzicht van alle slides | raster of O |
| Volledig scherm | F |
| Sprekersnotities | N |
| Alle toetsen | ? |

## Wat er niet in zit

Geen vaste huisstijl en geen foto's. Het sjabloon legt alleen vast hoe foto en titel samen op een slide staan. Kleuren, lettertype en beeld kies jij, of je geeft je eigen huisstijl mee.

## Installeren

### In ChatGPT (Edu, Business, Enterprise)

Een beheerder van de werkruimte importeert de marktplaats één keer:

1. Admin Console, kies de werkruimte, open **Plugins**.
2. **Add**, dan **Import marketplace**.
3. Bij **Source**: `https://github.com/Rmkrs13/sport-skills`. Laat **Path** en **Branch** leeg.
4. **Import marketplace**, geef GitHub toegang, en zet de plugin op **Available** of **Installed**.

Daarna installeert elke gebruiker hem zelf:

1. Open **Plugins** in de zijbalk van ChatGPT.
2. Kies het tabblad van je werkruimte.
3. Klik op het plusteken bij **Overtuigende presentatie**.
4. Start een nieuwe chat.

### In Codex

```bash
codex plugin marketplace add Rmkrs13/sport-skills
```

```bash
codex plugin add overtuigende-presentatie@sport-skills
```

Start daarna een nieuwe sessie.

## Gebruiken

Typ `@overtuigende-presentatie` en daarna je vraag, bijvoorbeeld:

> Mijn unpopular opinion: [jouw mening]. Overtuig mijn docent in 2 minuten. Begin met je vragen.

Zet nooit persoonsgegevens of vertrouwelijke informatie van een klant in je vraag of je bronnen.

De skill is een goede start, geen garantie op punten. Het blijft AI, met deels een eigen wil: ook de score die hij geeft is een inschatting. Beslis zelf, objectief en met de rubriek ernaast, of je presentatie opbouwt naar je boodschap.

## De skill beheren

Updates ophalen:

```bash
codex plugin marketplace upgrade sport-skills
```

De skill verwijderen:

```bash
codex plugin remove overtuigende-presentatie@sport-skills
```

De marktplaats verwijderen:

```bash
codex plugin marketplace remove sport-skills
```

Importeerde een beheerder de marktplaats in ChatGPT, dan komen updates daar automatisch binnen, één keer per dag.

## Bestanden

```
.agents/plugins/marketplace.json        de catalogus
plugins/overtuigende-presentatie/
  .codex-plugin/plugin.json             de plugin
  skills/overtuigende-presentatie/
    SKILL.md                            de werkwijze
    references/checklist.md             de checklist, 48 criteria
    references/slop-signalen.md         wat je vermijdt
    references/html-presentatie.md      de technische afspraken
    assets/sjabloon.html                het vertrekpunt: fotoslides en bediening
```

## Bronnen

Het idee van de vaste, meeschalende scène in het sjabloon komt uit [frontend-slides](https://github.com/zarazhangrui/frontend-slides) van Zara Zhang (MIT-licentie).
