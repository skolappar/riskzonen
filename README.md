# Riskzonen – varför drabbas vissa platser?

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
