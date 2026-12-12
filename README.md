# Riskzonen – varför drabbas vissa platser?

Riskzonen – varför drabbas vissa platser? is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://riskzonen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/riskzonen

> Fem platser som naturen återkommer till: jordbävning i Japan, vulkan på Island, översvämning i Bangladesh, cyklon på Filippinerna och torka i Sahel. Vad händer, varför just där, och vad minskar risken?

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

Fem platser som naturen återkommer till: jordbävning i Japan, vulkan på Island, översvämning i Bangladesh, cyklon på Filippinerna och torka i Sahel. Vad händer, varför just där, och vad minskar risken?

![Riskzonen – varför drabbas vissa platser?](public/kort.png)

**Spela:** https://riskzonen.skolappar.org · **På Skolappar:** [skolappar.org/app/riskzonen](https://www.skolappar.org/app/riskzonen) · öppen källkod (MIT)

## Om appen

Riskzonen tränar geografi åk 7–9: att koppla en naturhändelse till den plats där den återkommer, förklara orsaken och föreslå åtgärder som minskar risken.

Nivå 1 – Vad brukar hända här? Japan vid en plattgräns, Island vid en spricka mellan två plattor, Bangladesh i Gangesdeltat, Filippinerna i ett varmt hav och Sahel söder om Sahara.
Nivå 2 – Varför återkommer det? Plattor som möts eller glider isär, lågt delta med monsunregn, hav som är minst 26–27 grader varmt, och ett klimat där regnet uteblir.
Nivå 3 – Vad minskar risken? Jordbävningssäkra hus och tidig varning, vulkanövervakning och evakuering, vallar och skyddsrum på högre mark, evakuering före landfall, samt regnvatten och torktåliga grödor.

Femton uppgifter i tre nivåer. Rätt svar på första försöket ger en stjärna, fel svar kostar inget – eleven får en ledtråd och provar igen. Varje svar följs av en förklaring som knyter händelsen till platsens geografi. All text läses upp med förinspelad röst och kan stängas av.

Lgr22, Geografi åk 7–9, GE.7-9.1.2: rumslig utbredning av sårbara platser på jorden, till exempel områden som riskerar att återkommande drabbas av översvämningar, torka eller jordbävningar, samt hur risker kan förebyggas.

Källor: Skolverkets kursplan i geografi (Lgr22), USGS om plattgränser och jordbävningar, SMHI och IPCC om tropiska cykloner och torka. Gratis, utan konto, utan reklam och utan länkar ut.

## Läroplanen

Riskzonen följer Lgr22 och tränar det här centrala innehållet:

- **Geografi, åk 7–9 – Geografiska förhållanden, mönster och processer:** Rumslig utbredning av sårbara platser på jorden, till exempel områden som riskerar att återkommande drabbas av översvämningar, torka eller jordbävningar. Hur samhällsplanering och människans verksamheter påverkar sårbarhet och hur risker kan förebyggas. (GE.7-9.1.2)

## Om Skolappar

Riskzonen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Riskzonen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
