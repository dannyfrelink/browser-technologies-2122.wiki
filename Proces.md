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

### Testen Chrome:

Deze week staat voor mij in het thema van testen en ervoor zorgen dat mijn website op zoveel mogelijk plekken en manier werkt. In mijn persoonlijke browser (Chrome) hoef ik niet veel te testen zonder JS en CSS, aangezien ik juist stap voor stap mijn website heb gebouwd. Ik besluit het kort te testen en merk dat alles vlekkeloos verloopt. Vervolgens ga ik kijken wat er gebeurd als ik Cookies blokkeer. Door Cookies te blokkeren in Chrome, zet je automatisch ook je localStorage uit, dus dit kan ik hier dan tegelijk mee testen. Ook hierbij ervaar ik helemaal geen problemen en werkt mijn website naar behoren.

Verder ben ik gaan kijken wat er gebeurd bij het uitzetten van Custom Fonts. Hier verandert echter helemaal niks, aangezien ik ook geen gebruik heb gemaakt van Custom Fonts. Ook test ik in Chrome nog even hoe de website functioneert als ik het internet op een langzaam 3G netwerk zet. Zoals te verwachten is, gaat dit een stuk langzamer dan ik gewend was. Ik merk dat ik weinig feedback geef wanneer de gebruiker naar de volgende pagina wilt. Dit is iets wat ik wellicht nog zou kunnen toevoegen.

### Testen Firefox:

Vervolgens ga ik verder met het testen in een niet Chromium browser. Hiervoor kies ik ervoor om gebruik te maken van Firefox. Om mijn website zo zorgvuldig mogelijk te testen en te kunnen vergelijken met Chrome, besluit ik om precies dezelfde stappen te doorlopen. Ik begin dus wederom met het testen van het weghalen van JS en CSS. Hierbij bevind ik hetzelfde als op de Chrome browser, namelijk dat mijn website nog steeds fatsoenlijk functioneert. Ook bij het uitzetten van Cookies en localStorage merk ik geen veranderingen in de werking van mijn website.

Zoals ik eerder al had aangegeven, maak ik geen gebruik van Custom Fonts. Ik besluit het toch even te testen en zoals verwacht, blijft mijn website hetzelfde. Wat betreft het vertragen van de netwerksnelheid, test ik de website op een GPRS verbinding. Ik merk dat de snelheid van de website wel iets beter is als die op Chrome. Ik heb hier minder last van dat ik geen feedback krijg.

### Testen iPhone 8 (Safari):

Bij het inladen van mijn website (met IPv4) merk ik al direct dat er iets anders is in mijn styling. Ik heb op mijn laptop ervoor gezorgd dat iets centraal wordt uitgelijnd, maar dit wordt niet gedaan op mijn mobiel. Voor het testen begin ik wederom bij het uitzetten van JS en CSS. Ik ondervind hetzelfde als bij de vorige browsers, namelijk dat alles nog steeds werkt zoals het hoort te doen. Ook bij het blokkeren van Cookies merk ik geen veranderingen van bij de vorige tests. Het uitvoeren van de overige tests kreeg ik helaas niet voor elkaar. Ik kon geen mogelijkheid vinden om dit te doen.

### Testen Ipod:

Voor de eindbeoordeling heb ik één van de IOS devices toegewezen gekregen. Ik besluit dus mijn website te testen op een iPod. Ik kom erachter dat `display: flex` niet ondersteund wordt. Wanneer dit niet ondersteund wordt, moet ik er dus voor zorgen dat `br` zichtbaar is. Hierdoor blijft mijn code wel gewoon fatsoenlijk leesbaar. Ook kwam ik erachter dat de navigatie soms een beetje misging, aangezien de buttons dicht bij de 'delen' link van de iPod zit. Hierdoor komt het vaak voor dat je per ongeluk op die link drukt in plaats van de navigatie buttons. Hier moet dus ook nog een `br` aan worden toegevoegd. Ook crasht de server ook vaak als er op die link is geklikt. Hiervoor moet ik in mijn `index.js` nog even iets aanpassen in de routing.

### Website verbeteren:

Voor het verbeteren van mijn website ben ik gaan zoeken op [caniuse.com](https://caniuse.com/) naar dingen die niet ondersteund worden op alle browsers. Ik kwam een aantal CSS properties tegen die niet volledig ondersteund werden. Hiervoor besloot ik om gebruik te gaan maken van `@supports`. Aangezien ik mijn CSS al volledig had geschreven, was het op sommige plekken makkelijker om `@supports not` te gebruiken. Ik heb een supports toegevoegd voor `(display: flex)`, `(transform: scale(1.15)) and (transition: transform 0.5s)` en `(clamp())`.

Verder kwam ik erachter dat ook een aantal dingen in HTML niet helemaal ondersteund wordt. Zo wordt de `input[type="data"]` niet overal ondersteund. Ik ging op zoek naar een oplossing voor in de browsers die dit niet ondersteunen en kwam erachter dat dit probleem zichzelf oplost. Het input veld wordt namelijk automatisch omgezet in een `input[type="text"]` als de andere niet ondersteund wordt. Ook kwam ik erachter dat `required` niet in alle browsers ondersteund wordt. Hiervoor heb ik in Javascript een functie geschreven die een `alert` message geeft als er een veld niet is ingevuld.

```js
const inputs = document.querySelectorAll('input');
const textareas = document.querySelectorAll('textarea');
const form = document.querySelector('form');

const checkFieldLength = () => {
	inputs.forEach(input => {
		if (input.value.length == 0) {
			form.addEventListener('submit', () => {
				alert('Nog niet alle velden zijn ingevuld')
			})
		}
	});
        textareas.forEach(textarea => {
		if (textarea.value.length == 0) {
			form.addEventListener('submit', () => {
				alert('Nog niet alle velden zijn ingevuld')
			})
		}
	});
}
checkFieldLength()
```

Ook ben ik nog wat verder gegaan met het optimaliseren van mijn website. Zo heb ik een select, die alleen een werking heeft als Javascript aan staat, een class met `display: none` gegeven. Vervolgens heb ik Javascript deze class met `classList` van het element verwijderd, zodat ie mét Javascript wél zichtbaar is. Daarnaast ben ik ook bezig geweest met het toevoegen van een loader aan mijn buttons. Zoals eerder te lezen was, was ik er bij het testen achter gekomen dat mijn website geen feedback geeft bij het laden. Vooral bij trager internet kan dit voor verwarring zorgen. Vandaar dat ik een loader heb toegevoegd aan mijn buttons die getoond wordt als erop geklikt is. Zonder Javascript zal deze feedback dus niet te zien zijn.

```js
const button = document.querySelector('button');
const loader = document.querySelector('#loader');
const anchor = document.querySelector('a');
const loaderBack = document.querySelector('#loader_back');

const showLoaders = () => {
    if(button && loader) {
        button.addEventListener('click', () => {
            loader.classList.remove('hidden');
        });
    }

    if(anchor && loaderBack) {
        anchor.addEventListener('click', () => {
            loaderBack.classList.remove('hidden');
        });
    }
}
showLoaders();
```

Ik ben verder gegaan met het toevoegen van feature detection. Voor CSS is dit het gebruiken van `@supports`, wat ik eerder al heb gedaan. Voor JS is dit het checken of iets wordt ondersteund met een `if()` statement. Ik besluit eerst te checken op caniuse.com welke dingen allemaal niet op alle browsers ondersteund wordt. Ik kom erachter dat `classList` en `forEach` niet op alle browsers te gebruiken is. Hieronder is te zien hoe ik feature detection hierop heb toegepast. Ik heb ervoor gekozen om forEach voor het gemak om te zetten naar een `for` loop.

```js
for (var i = 0; i < inputs.length; i++) {
    if (inputs[i].value.length == 0) {
        event.preventDefault()
        alert('Nog niet alle velden zijn ingevuld');
    }
}

if (document.body.classList) {
    loaderBack.classList.remove('hidden');
}
else {
    loaderBack.style.display = 'block';
}

if(document.body.classList) {
    changeAnswersLabel.classList.remove('hidden');
    changeAnswersSelect.classList.remove('hidden');
}
else {
    changeAnswersLabel.style.display = 'block';
    changeAnswersSelect.style.display = 'block';
}
```