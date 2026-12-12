# Färgblandaren

Färgblandaren is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://fargblandaren.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/fargblandaren

> Blanda röd, gul, blå, vit och svart tills skålen får samma färg som bilden. 15 uppgifter i tre nivåer: två färger, ljusare och mörkare med vit och svart, sedan tre färger. Förinspelad röst, fungerar utan ljud.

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

Blanda röd, gul, blå, vit och svart tills skålen får samma färg som bilden. 15 uppgifter i tre nivåer: två färger, ljusare och mörkare med vit och svart, sedan tre färger. Förinspelad röst, fungerar utan ljud.

![Färgblandaren](public/kort.png)

**Spela:** https://fargblandaren.skolappar.org · **På Skolappar:** [skolappar.org/app/fargblandaren](https://www.skolappar.org/app/fargblandaren) · öppen källkod (MIT)

## Om appen

Kotten har en bild som saknar färg. Barnet trycker på färgerna i raden under skålen, en och en, och ser blandningen växa fram. När skålen har bildens färg tänds stjärnan och nästa bild kommer.

Nivå 1 blandar två primärfärger till sekundärfärger: röd + gul = orange, gul + blå = grön, röd + blå = lila. Nivå 2 tränar ton genom att göra färgen ljusare med vit och mörkare med svart, till exempel rosa, ljusblå och grå. Nivå 3 blandar tre färger, till exempel röd + gul + svart = brun.

Fel svar straffas inte: skålen töms av sig själv och barnet kan försöka igen, och efter två försök pulserar de färger som behövs. Alla meningar är förinspelade mp3-filer på svenska och all text står också skriven, så appen fungerar med ljudet avstängt. Allt ritas i koden: inga foton, inga figurer från andra appar, inga konton, ingen reklam och inga länkar ut.

Lgr22, bild åk 1–3: ”Olika element som bygger upp form, yta samt för- och bakgrund i en bild, till exempel linjer och färg.” (BL.1-3.2.1)

## Läroplanen

Färgblandaren följer Lgr22 och tränar det här centrala innehållet:

- **Bild, åk 1–3 – Tekniker, verktyg och material:** Olika element som bygger upp form, yta samt för- och bakgrund i en bild, till exempel linjer och färg. (BL.1-3.2.1)

## Om Skolappar

Färgblandaren är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Färgblandaren körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
