# Potensverkstaden — koncept

**Mål (en sak):** att skriva ett tal i grundpotensform – siffra mellan 1 och 10 gånger tio upphöjt
till en exponent – och att byta prefix (giga, mega, kilo, milli, mikro, nano) mot grundenheten.

**Målgrupp:** matematik åk 7–9. Katalogen hade två appar med MA.7-9-punkter före den här
(Grafen: räta linjen, Räkneverkstan), ingen om potenser eller prefix.

**Kärnmekanik (touch först):** en uppgift i taget. Talet står stort mitt på skärmen, under det
formeln `[?] × 10^?`. Barnet trycker på en av tre sifferbrickor (6,8 / 68 / 0,68), stegar
exponenten med ▲ och ▼, och trycker Kolla. Två tryck och ett antal steg – ingen dragning, ingen
text att läsa för att förstå regeln.

**Session:** åtta tal per nivå, tre nivåer, cirka tre minuter per nivå. 24 tal på en runda.

**Belöning barnet kan berätta om:** stjärnor per nivå (en per tal som klarats på första Kolla) och
en uträkning som skrivs ut när svaret är rätt: `3,2 × 10⁸ = 320 000 000`.

**Vad barnet lär:** att exponenten är antalet steg kommatecknet flyttas, att siffran framför tian
alltid ligger mellan 1 och 10, att små tal ger negativ exponent, och att ett prefix är en
förkortning för en tiopotens (GHz = 10⁹ Hz, µm = 10⁻⁶ m).

**Lgr22:** MA.7-9.1.3 – ”Tal i potensform. Grundpotensform för att uttrycka små och stora tal samt
användning av prefix.” (Skolverket, Syllabus API, hämtad 2026-11-23.)

**Varför iPad:** hela spelet ryms utan scroll i liggande och stående, alla tryckytor ≥ 44 px
(exponentknapparna 46–52 px, sifferkorten 92–108 px), rösten säger nivå och ledtråd, ingen text
måste läsas för att komma igång, och fel svar kostar ingen stjärna.

## Testplan (mätbara krav)

1. `node verify.cjs` – 24 uppgifter räknas om oberoende (a × 10^e mot talet på skärmen, prefix mot
   grundenhet), siffran framför tian i intervallet 1 ≤ a < 10, felkorten (a×10, a/10) får aldrig ge
   rätt värde, nivå 1 positiv exponent, nivå 2 negativ, nivå 3 prefix. Varje mening appen säger ska
   ha en mp3. Krav: 0 fel.
2. Riktig webbläsare, äkta touch (`Input.dispatchTouchEvent`): välj siffra, stega exponent, Kolla –
   rätt väg ger stjärna, fel väg ger ledtråd utan stjärnförlust, andra felet lyser rätt bricka.
   Hela spelet ska gå att spela till ”Alla tre nivåerna är klara”.
3. Fyra storlekar (1024×768, 768×1024, 390×844, 1440×900): `scrollHeight − innerHeight = 0` och
   `scrollWidth − innerWidth = 0` efter att startskärmen stängts.
4. mp3: `performance.getEntriesByType('resource')` filtrerat på `.mp3` ska ge faktiska anrop.
5. Kortbild: 1200×900, spelmoment, inget pålagt.

## Validering

`delegate_task` fanns inte i den här körningens verktyg, så konceptet prövades i stället mot
katalogens tomma cell (två MA.7-9-appar, ingen om potenser/prefix), mot den exakta Lgr22-texten och
mot mekanikens tekniska risk (ren aritmetik, ingen fysik eller layoutberoende logik – hela
uppgiftsbanken kan räknas om i `verify.cjs`). Det som kunde gå fel var rösttäckningen och
felkorten; båda har egna kontroller.