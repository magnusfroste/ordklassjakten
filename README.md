# Ordklassjakten – substantiv, verb, adjektiv, pronomen (åk 4–6)

En mening visas med ett markerat ord – är det ett substantiv, verb, adjektiv eller pronomen? Tre nivåer med förklaring efter varje svar.

![Ordklassjakten – substantiv, verb, adjektiv, pronomen (åk 4–6)](public/kort.png)

**Spela:** https://ordklassjakten.skolappar.org · **På Skolappar:** [skolappar.org/app/ordklassjakten-2](https://www.skolappar.org/app/ordklassjakten-2) · öppen källkod (MIT)

Ingår också som [Ordklassjakten](https://www.skolappar.org/app/ordklassjakten) (https://ordklassjakten.skolappar.org).

## Om appen

Kotten visar en riktig mening med ett ord markerat. Eleven väljer ordklass bland korten och får direkt en förklaring som pekar ut ordets uppgift i meningen – även vid rätt svar. Nivå 1 börjar med två ordklasser, nivå 2 har tre och nivå 3 alla fyra (substantiv, verb, adjektiv, pronomen). Fel kostar ingenting: första felet ger en uppmaning att titta en gång till, andra felet pulserar det rätta kortet. 114 meningar, allt är ritat i appen, funkar utan ljud, inga konton eller reklamlänkar.

## Läroplanen

Ordklassjakten följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 4–6 – Läsa och skriva:** Språkliga strukturer och normer. Meningsbyggnad, med huvudsatser, bisatser och skiljetecken samt textbindning med hjälp av sambandsord. Stavning, ords böjningsformer och ordklasser. (SV.4-6.1.7)

## Om Skolappar

Ordklassjakten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Ordklassjakten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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
