_**Link per vraag naar voorbeelden waarin je laat zien wat je (goed) kan of nog niet begrijpt.**_
---

**1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten 🍗**

Server-side JavaScript gebruik je voor dataverwerking op de server, terwijl client-side JavaScript zorgt voor interactiviteit en dynamiek in de browser van de gebruiker.

- Voorbeeld server-side: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/server.js#L70-L82
- Voorbeeld client-side: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/views/index.liquid#L97-L153 

**2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen 🤓**

Ik debug doormiddel van **console.log()** in mijn server. Deze verwijder ik altijd zodra ik de informatie die ik nodig heb heb gekregen. Zo blijft mijn terminal schoon. Dit doe ik ook in mijn client-side. Debuggen in liquid doe ik niet heel vaak, omdat bij mij vaak de foutjes in mijn JavaScript zitten. 

**3. Ik kan GET en POST routes aanmaken en request parameters gebruiken 🍗** 

- Voorbeeld GET: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/server.js#L17-L28
- Voorbeeld POST: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/server.js#L70-L82

**4. Ik kan server-side JSON data fetchen uit een REST API 🍗** 

- Voorbeeld data fetch: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/server.js#L18-L20

**5. Ik kan data uit een REST API filteren of sorteren 🤓**

- Voorbeeld filter: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/server.js#L18

**6. Ik snap wat het async keyword doet in JavaScript code 🤓**

Async gebruik je in JavaScript om aan te geven dat een functie even moet wachten, zoals het ophalen van data van een server, zonder dat de rest van de code vastloopt.

**7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON 🍗** 

Try/catch gebruik je in JavaScript om fouten op te vangen, zodat je programma niet crasht als er iets misgaat.

**8. Ik kan met een client-side fetch een werkend formulier verrijken 🤓**

- Voorbeeld client-side: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/views/index.liquid#L97-L153 

**9. Ik kan multi-page en single-page view transitions inzetten en aanpassen 🤓**

- Voorbeeld view-transition: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/public/stylesheet.css#L127-L129

**10. Ik kan verschillende manieren van responsive images uitleggen en toepassen 🤓**

Bij responsive images passen afbeeldingen zich aan het scherm en apparaat aan. Dit kan op twee manieren: met het picture element en met srcset. Met het picture element geef je verschillende bestandsformaten (zoals webp of avif) zodat de browser het beste kiest. Met srcset geef je verschillende afbeeldingsgroottes mee, zodat de browser de juiste maat kiest voor het scherm. Zo laad je altijd de beste afbeelding voor elk apparaat.

11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen 🍗 

Voorbeeld verwerking performance test: https://github.com/kimnikitaschijf/proof-of-concept/issues/4#issuecomment-2969560077

**12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement 😅**

**13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers 🤓**

- Voorbeeld @support: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/public/styles.css#L317-L334

**14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten 😅**

**15. Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop 😅**

**16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen 🍗** 

- Voorbeeld feature branches: https://github.com/julia-stevens/pleasurable-ui/pull/90

**17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code 😅**

**18. Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf 😅**

**19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen 🤓**

Layout shifts gebeuren als onderdelen op een website ineens verspringen terwijl de pagina nog aan het laden is. Dit komt doordat bijvoorbeeld afbeeldingen of advertenties later laden en daardoor tekst of knoppen verschuiven. Je kunt dit testen met onder andere Lighthouse. Om het te voorkomen, zorg je dat je altijd van tevoren ruimte reserveert voor afbeeldingen en andere dingen, zodat ze niet onverwacht schuiven.

**20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren 🤓**

Core Web Vitals meten hoe snel, responsief en stabiel je website is, en met bijvoorbeeld Lighthouse kun je deze scores bekijken en gebruiken om je site te verbeteren.

**21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen 😅**

**22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren 🤓**

- Voorbeeld loading- en succes state: https://github.com/kimnikitaschijf/proof-of-concept/blob/d06fbfdd7496f7f4e8798738878144c75dad856c/views/index.liquid#L120-L144

**23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen 🤓**

**24. Ik kan scroll-driven animations inzetten om de UI beter te maken 😅**

**25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS 😅**

---

totaal 48

---

* 🫣 0 punt Ik ben hier nog niet aan toe gekomen
* 😅 1 punt Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is
* 🤓 2 punt Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen
* 🍗 3 punt I got this