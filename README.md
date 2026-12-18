# Skills sportopleidingen

Een plugin-marktplaats voor ChatGPT en Codex. Hij bevat één plugin: **overtuigende-presentatie**.

Die skill helpt je een overtuigende presentatie maken als één HTML-bestand:

- hij stelt eerst zijn vragen;
- jij kiest de boodschap, de stijl en het slideplan;
- hij bouwt de slides, met pijltjes, bewerken en opslaan, een overzicht en volledig scherm;
- hij jureert het resultaat met de checklist van 48 criteria.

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

Start daarna een nieuwe sessie. Updates haal je op met:

```bash
codex plugin marketplace upgrade sport-skills
```

## Gebruiken

Typ `@overtuigende-presentatie` en daarna je vraag, bijvoorbeeld:

> Mijn unpopular opinion: [jouw mening]. Overtuig mijn docent in 2 minuten. Begin met je vragen.

Zet nooit persoonsgegevens of vertrouwelijke informatie van een klant in je vraag of je bronnen.

De skill is een goede start, geen garantie op punten. Het blijft AI, met deels een eigen wil: ook de score die hij geeft is een inschatting. Beslis zelf, objectief en met de rubriek ernaast, of je presentatie opbouwt naar je boodschap.

## Wat zit erin

```
.agents/plugins/marketplace.json        de catalogus
plugins/overtuigende-presentatie/
  .codex-plugin/plugin.json             de plugin
  skills/overtuigende-presentatie/
    SKILL.md                            de werkwijze
    references/checklist.md             de checklist, 48 criteria
    references/slop-signalen.md         wat je vermijdt
    references/html-presentatie.md      de technische afspraken
    assets/sjabloon.html                het vertrekpunt met de bediening
```

## Bronnen

Het idee van de vaste, meeschalende scène in het sjabloon komt uit [frontend-slides](https://github.com/zarazhangrui/frontend-slides) van Zara Zhang (MIT-licentie).
