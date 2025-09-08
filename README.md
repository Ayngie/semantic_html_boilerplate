# Inlämningsuppgift 1, HTML

Detta är en inlämningsuppgift i kursen 'HTML, CSS, JS' på Medieinstitutets utbildning Systemutvcklare .Net (2025-2027).

## Beskrivning av uppgift:

- Vi ska, med enbart semantisk HTML (ej CSS/JS) skapa grunden för en site som i så hög grad som möjligt ska efterlikna två exempelbilder.

- Resultatet kommer alltså EJ se ut exakt som de exempelbilder vi arbetar efter (iom då krävs CSS). Snarare ska koden se ut som något i stil av:
  ```
  <header>
  <div><img alt="logo"></div>
  <h1>Tidningsnamn</h1>
  </header>
  ```
- Exempelbilderna som vi ska efterlikna visar en mobilvy samt en desktopvy:

![Mobilvy](./src/assets/mobile_example.jpg "Exempelbild av mobilvy")
_Exempelbild av mobilvy._

![Desktopvy](./src/assets/desktop_example.jpg "Exempelbild av desktopvy")
_Exempelbild av desktopvy._

---

## Uppgiftens innehåll och story points:

- [x] Starta inlämningsuppgiften via GitHub Classroom - 0,5 SP
- [x] Bryt ned uppgiften i mindre uppgifter (agila metoder) - 0,5 SP
- [x] Skriva HTML för:
  - [x] header - 0,5 SP
  - [x] main - 0,5 SP
  - [x] footer / socials - 0,5 SP
- [x] Tillgänglighetsgranska koden - 1 SP
- [x] Validera HTML-koden - 1 SP
- [x] Inlämning - 0,5 SP

## Tillgänglighetsgranskning av koden + AI-hjälp:

Jag har tillgänglighetsgranskat koden dels med hjälp av webbläsarens utvecklarverktyg, samt dels via att be AI om hjälp med att tillgänglighetsgranska koden.

### Jämförelse mellan webbläsarnas utvecklarverktyg vs AI:

- **Saknas något i endera av dessa?**
  Svar: Lighthouse gav en fullt godkänd analys direkt, medan Firefox därefter hittade nedslag ("Focusable elements should have interactive semantics"). När jag sedan använde verktyget WAVE i Firefox hittade den dock inga fel.

  AI-verktygen däremot gillar att föreslå många olika attribut för ökad tillgänglighet på elementen, attribut som ibland är överflödiga.

- **Ger olika AI-verktyg olika resultat?**
  Svar: Ja. Vissa AI föreslår många olika attribut för att öka tillgänglighet, medan andra anser samma attribut överflödiga.

## Granskning av tidsestimat:

### Tabell: resultat av utfall av tidsestimering / story points:

| Uppgift                                 | Estimat | Utfall |
| --------------------------------------- | ------- | ------ |
| Starta inlämningsuppgiften              | 0,5 SP  | 0,1 SP |
| Strukturera upp och bryta ned uppgiften | 0,5 SP  | 0,7 SP |
| Skriva HTML för header                  | 0,5 SP  | 0,5 SP |
| Skriva HTML för main                    | 0,5 SP  | 0,5 SP |
| Skriva HTML för footer                  | 0,5 SP  | 0,5 SP |
| Tillgänglighetsgranska koden            | 0,5 SP  | 0,2 SP |
| Validera HTML-koden                     | 0,5 SP  | 0,2 SP |
| Inlämning                               | 0,5 SP  | 0.1 SP |

### Sammanfattning av resultat:

Jag har lärt mig att ta höjd för att bryta ned uppgiften vad gäller mina tidsuppskattningar. Till nästa gång ska jag komma ihåg att denna del tar mer tid än man tror. I övrigt tycker jag att jag har estimerat ganska bra (dock var vissa mindre moment väldigt snabba).

## Validering av koden:

- Koden har validerats, och jag har fixat eventuella fel. Obs! Att jag har låtit de självstängande taggarna ha kvar sin "trailing slash", och detta "flaggas" därföf i valideringen. Likaså behåller jag aria-label på social media div:en, för a11y fördelar.
- Dokumentation (PDF/bildfil) av valideringens resultat har inkluderats i detta repo:

[Se resultat av validering (Öppna PDF)](/src/assets/html_validation_results.pdf).

## Inlämning:

Sker genom att comitta koden och pusha den till GitHub, samt därefter lämna in repo-länken i inlämningsboxen på itsLearning.

Deadline för inlämning: 2025-09-08

---

[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/mHa02F-Z)
