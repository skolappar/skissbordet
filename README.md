# Skissbordet – läs en teknisk skiss, åk 4–6

Skissbordet – läs en teknisk skiss, åk 4–6 is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://skissbordet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/skissbordet

> Läs en teknisk skiss: tre vyer av samma låda, dolda kanter som streckade linjer, måttlinjer i millimeter och centimeter – och skillnaden mellan skiss, fysisk modell och digital modell. Förinspelad röst, tre nivåer med fem uppgifter var. Teknik åk 4–6.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Läs en teknisk skiss: tre vyer av samma låda, dolda kanter som streckade linjer, måttlinjer i millimeter och centimeter – och skillnaden mellan skiss, fysisk modell och digital modell. Förinspelad röst, tre nivåer med fem uppgifter var. Teknik åk 4–6.

![Skissbordet – läs en teknisk skiss, åk 4–6](public/kort.png)

**Spela:** https://skissbordet.skolappar.org · **På Skolappar:** [skolappar.org/app/skissbordet](https://www.skolappar.org/app/skissbordet) · öppen källkod (MIT)

## Om appen

Skissbordet tränar dokumentation av tekniska lösningar: skisser med vyer och måttangivelser, ord samt fysiska och digitala modeller – Lgr22 TK.4-6.3.4.

Varje uppgift visar ett ritat papper med rutnät och en fråga om det som står på papperet. Barnet väljer mellan tre svar och får en kort förklaring direkt, sedan nästa uppgift.

Nivå 1, Vyerna: en låda sedd framifrån, ovanifrån och från sidan. Barnet lär sig att ovanifrån ser bredd och djup men inte höjd, att höjden syns framifrån och från sidan och måste stämma mellan vyerna, och att en streckad linje är en kant som finns men är dold.
Nivå 2, Måtten: 1200 mm är 1,2 m, 60 cm är 600 mm, måttlinjen har pilar i båda ändar och en förminskad skiss anger skalan.
Nivå 3, Modellerna: skissen på papper, den fysiska modellen som går att ta på och pröva hållfastheten i, den digitala modellen som går att vrida i alla riktningar, och orden som behövs för att någon annan ska kunna bygga samma sak.

15 uppgifter i tre nivåer, stjärna bara när hela nivån görs utan fel, ledtråd som sägs och skrivs efter ett fel och ett tydligt slut med antal stjärnor. Ingen bestraffning, ingen tidsgräns, ingen inloggning och inga länkar ut.

Källa till innehållet: Skolverkets läroplan Lgr22, det centrala innehållet i teknik för åk 4–6.

## Läroplanen

Skissbordet följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 4–6 – Arbetsmetoder för utveckling av tekniska lösningar:** Dokumentation av tekniska lösningar: skisser med vyer och måttangivelser, ord samt fysiska och digitala modeller. (TK.4-6.3.4)

## Om Skolappar

Skissbordet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Skissbordet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Filer

- `public/index.html` – start, HUD, canvas, svarskort
- `public/data.js` – nivåer, frågor, förklaringar och alla fraser appen säger
- `public/app.js` – Kotten, scenritning (vyer, mått, modeller), svarslogik, `window.__rost`
- `public/ljud/` – mp3 + `lines.js` (text → fil) + `rosten.js`
- `mp3.py` – genererar röst från exakt de strängar data.js innehåller
- `gor_ikon.py` – ikonerna (ritad ruta + måttlinje)
- `verify.cjs` – fakta, svarslogik, rösttäckning, Lgr22-citat

## Kommandon

```
node verify.cjs                                   # 0 fel = allt stämmer
SHIPHOLM_API_KEY=... python3 mp3.py               # nya repliker → mp3
python3 -m http.server 8080 --directory public    # lokal förhandsvisning
```

Deploy: push till `main` på `github.com/magnusfroste/skissbordet`; Shipholm bygger.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
