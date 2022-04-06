## Week 1:

Na lang bezig te zijn geweest met het beter leren kennen van het begrip progressive enhancement, was het tijd om aan de slag te gaan met de eindopdracht. Hiervoor werd verteld dat wij moesten beginnen met het maken van een wireflow/breakdown schets. Hierdoor begonnen wij eerst met nadenken over de core functionaliteiten in plaats van meteen te werk te gaan.

![Wireflow/breakdown schets](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/wireflow.jpg)

Aangezien dit vak draait om de core functionaliteiten van de app, besloot ik om hier ook mee te beginnen. Ik kies er bewust voor om nog geen CSS of JS te gebruiken om ervoor te zorgen dat de website alle functionaliteiten heeft met alleen HTML. Hieronder is het resultaat hiervan terug te vinden.

| Begin scherm | Vak 1 scherm |
| :----------: | :----------: |
| ![Begin scherm](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/home-screen.png) | ![Vak 1 pagina](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/subject1.png) |

Dag twee ben ik mij meer gaan focussen op de extra functionaliteiten van mijn website. Hiervoor vond ik het opslaan van de ingevulde waardes het belangrijkst. Ik bedacht de optie om data op te slaan in een variabele, welke ik vervolgens over verschillende routing kon gebruiken. Dit kreeg ik uiteindelijk aan de praat en lukte het mij dus om de data te bewaren als de gebruiker een pagina terug gaat. Ook wanneer de gebruiker de pagina afsluit en later weer opent, blijven de ingevulde resultaten aanwezig.

![Ingevulde data opslaan](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/save-data.png)

Vervolgens ben ik verder gegaan met het stylen van mijn website. Ik begon met kleuren uit te zoeken die ik wilde gebruiken en kwam al gauw bij een combinatie die mij aansprak. Daarna was het een kwestie van de afstanden tussen elementen bepalen. Alles viel hierbij al gauw op zijn plek. Om het responsive te maken, heb ik gebruik gemaakt van `clamp` (wat niet overal ondersteund wordt). Hier wil ik volgende week even vragen wat de docenten hiervan vinden.

![Begin pagina styling](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/home-screen-styling.png)
![Vak 1 pagina styling](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/subject1-styling.png)

Wanneer de gebruiker alle vragen in de enquête heeft ingevuld, komt diegene terecht op de succes pagina. Deze pagina heb ik vrij simpel gehouden met een klein bedank bericht. Het leek mij leuk om de gebruiker ook de optie te geven om de antwoorden aan te passen. Om dit gebruiksvriendelijk te maken, wilde ik ervoor zorgen dat de gebruiker meteen naar de gewenste pagina kan gaan. Hier kwam het eerste beetje Javascript aan te pas. Met de geselecteerde waarde van het dropdown menu wordt de `href` van de anchor tag aangepast. Om de core functionaliteiten te bewaren, heeft de anchor tag een `href='/'` wat de gebruiker bij de afwezigheid van Javascript terug linkt naar de home pagina.

![Succes pagina](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/success-page-styling.png)

## Week 2:

Deze week staat voor mij in het thema van testen en ervoor zorgen dat mijn website op zoveel mogelijk plekken en manier werkt. In mijn persoonlijke browser (Chrome) hoef ik niet veel te testen zonder JS en CSS, aangezien ik juist stap voor stap mijn website heb gebouwd. Ik besluit het kort te testen en merk dat alles vlekkeloos verloopt. Vervolgens ga ik kijken wat er gebeurd als ik Cookies blokkeer. Door Cookies te blokkeren in Chrome, zet je automatisch ook je localStorage uit, dus dit kan ik hier dan tegelijk mee testen. Ook hierbij ervaar ik helemaal geen problemen en werkt mijn website naar behoren.