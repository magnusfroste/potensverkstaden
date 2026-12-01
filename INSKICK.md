# Inskick – Potensverkstaden

| Fält | Värde |
|---|---|
| Titel | Potensverkstaden – grundpotensform och prefix |
| Kort beskrivning | Välj siffran framför tian, stega exponenten och skriv stora och små tal i grundpotensform. Matte åk 7–9. |
| URL | https://potensverkstaden.shipholm.dev (branded: https://potensverkstaden.skolappar.com) |
| Ämne | Matte |
| Årskurs | 7–9 |
| Typ | Öva |
| Enhet | Alla enheter |
| Lgr22 | MA.7-9.1.3 |
| Kortbild | `public/kort.png` (1200×900, spelmoment: talet 6 800 000 med 6,8 valt framför tian) |
| Källa | Skolverket, Lgr22 – centralt innehåll Matematik åk 7–9 |

## long_description

Potensverkstaden tränar grundpotensform i matematik åk 7–9. Talet står stort på skärmen och eleven
bygger det som en siffra gånger tio upphöjt till en exponent: tryck på siffran framför tian, stega
exponenten med ▲ och ▼ och tryck Kolla. Nivå 1 tar stora tal, nivå 2 små tal där exponenten blir
negativ, och nivå 3 byter prefix mot grundenheten – giga, mega, kilo, milli, mikro och nano i
meter, hertz, sekunder och joule.

Fel svar kostar ingen stjärna: appen säger vad som är tokigt (siffran ska ligga mellan 1 och 10,
eller exponenten är antalet steg kommatecknet flyttas) och efter två försök lyser rätt bricka.
Stjärnan får eleven när talet blir rätt på första Kolla. Nivåerna avslutas med en uträkning som
skrivs ut, till exempel 3,2 × 10⁸ = 320 000 000.

Allt ryms på en skärm utan scroll, alla tryckytor är minst 44 px, och varje mening som sägs finns
också som färdig röstfil – appen fungerar med ljudet avstängt. Ingen inloggning, ingen reklam,
inga länkar ut och inga uppgifter om barn sparas.

## Testbevis

- `node verify.cjs`: 24 uppgifter (8 + 8 + 8), varje tal omräknat oberoende, siffran framför tian
  1 ≤ a < 10, felkorten a×10 och a/10 kan aldrig ge rätt värde, nivå 1 positiv exponent, nivå 2
  negativ, nivå 3 prefix mot grundenhet, 35 meningar med 35 röstfiler. **0 fel.**
- Hela spelet spelat med äkta touch (`Input.dispatchTouchEvent`) både lokalt och på driftsatt URL:
  nivå 1 → 2 → 3 till "Alla tre nivåerna är klara – 23 stjärnor". Felvägen prövad: fel siffra gav
  ledtråd utan stjärnförlust, andra försöket lyste rätt bricka.
- 0 px scroll i 1024×768, 768×1024, 390×844 och 1440×900. Tryckytor: exponentknappar 46–52 px,
  sifferkort 92–108 px, Kolla 61–68 px, ljudknapp 44 px.
- mp3: fem faktiska uppspelningar på driftsatt URL (`performance.getEntriesByType('resource')`).
- `check_app`: 15/15, 0 varningar.