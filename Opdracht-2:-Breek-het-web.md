Voor deze opdracht ga ik bekijken hoe je het web kan breken. Hiervoor bekijk ik voor 2 features wat voor impact het heeft als ik dit uitzet op de website. De 2 features die ik ga bekijken zijn: Cookies niet toestaan en localStorage doet het niet. 

## Cookies niet toestaan

### Wat gebeurt er als je cookies niet toestaat:
_"What happens if you don’t accept cookies? – The potential problem with refusing to accept cookies is that some website owners may not allow you to use their websites if you don’t accept their cookies. Another downside is that without acceptance, you may not receive the full user experience on certain websites. More on that, below."_ (Johansen, 2021)

Wanneer je ervoor kiest om cookies niet te accepteren, kan het zijn dat je toegang tot een website geweigerd wordt. Dit is allemaal sinds de introductie van GDPR (General Data Protection Regulation). Dat komt omdat sommige websites gewoon simpelweg niet meer werken zonder de toegang tot cookies. Voor de optimale ervaring op een website, wordt het dus aangeraden om cookies te accepteren, behalve als je bang bent voor eventuele schending van de privacy. (Gola, 2019)

### Hoe kan je cookies uitzetten:

_Chrome:_
1. On your computer, open Chrome.
2. At the top right, click More Moreand then Settings.
3. Under "Privacy and security," click Site settings.
4. Click Cookies.
5. From here, you can:
- Turn on cookies: Next to "Blocked," turn on the switch.
- Turn off cookies: Turn off Allow sites to save and read cookie data.

/* https://support.google.com/accounts/answer/61416?hl=en&co=GENIE.Platform%3DDesktop */

### Breek Airbnb:

Ik besluit de stappen die ik hierboven heb beschreven, te doorlopen om zo mijn cookies uit te zetten. Vervolgens ga ik op airbnb.nl aan de gang met het testen van de functionaliteiten. Het geeft me met een popup onderin het scherm, als nog de optie om mijn cookies aan te zetten voor de website (zie afbeelding hieronder). Helaas kan ik er niet voor kiezen om deze popup te sluiten en zal ik dus de hele website met deze popup zitten.

![Home pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-home.png)

Vervolgens ga ik verder met een aantal functionaliteiten op de website. Ik begin met het inloggen. Ik kan kiezen voor de opties om een derde partij te gebruiken voor het inloggen of door middel van mijn telefoonnummer. Wanneer ik voor een derde partij kies, wordt ik door gelinkt naar deze website. Helaas is het niet mogelijk om hierbij in te loggen, aangezien ik hiervoor cookies moet hebben ingesteld. Ook hierbij is weer een popup die je niet weg kan klikken en het inloggen kan pas beginnen als cookies zijn geaccepteerd. Ik probeer de optie van het invullen van een telefoonnummer en kom hierbij terecht op een loading state, waar nooit een einde aan komt. Hierbij ontvang ik geen feedback dat de aanmelding niet doorgevoerd wordt vanwege cookies.

![Inlog pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-inlog.png)

Tot slot de basis functionaliteiten van Airbnb, namelijk het zoeken van accommodaties. Deze feature op de website is nog steeds mogelijk zonder cookies. Je kan nog steeds zoeken op plaatsen waar je heen wilt, met hoeveel gasten en op welke data. Dit levert verder allemaal geen problemen op. De problemen beginnen bij het eventueel willen opslaan van een accommodatie. Of zelfs nog een stapje verder, namelijk het willen reserveren van een accommodatie. Wanneer je een accommodatie wilt opslaan, wordt je doorverwezen naar het inlogscherm. Hierbij zijn uiteraard opnieuw de bovengenoemde problemen van toepassing.

![Zoeken pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-zoeken.png)

Voor het reserveren van een accommodatie wordt je gelinkt naar de reservering pagina. Echter wordt deze niet geladen en kan je eindeloos een wit scherm bekijken. Wederom wordt hierbij geen feedback gegeven dat dit probleem komt door de cookies. De enige mogelijkheid om verder te zoeken op de website is door op het 'vorige' pijltje van de browser te klikken.

![Reserveren pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-reserveren.png)

## LocalStorage doet het niet

### Wat is localStorage:



### Hoe zet je localStorage uit:



## Bronnen

(Gola, 2019) https://www.curvearro.com/blog/2019/12/03/what-happens-if-we-dont-allow-cookies/

(Johansen, 2021) https://us.norton.com/internetsecurity-privacy-should-i-accept-cookies.html#:~:text=What%20happens%20if%20you%20don,user%20experience%20on%20certain%20websites.

https://www.airbnb.nl/