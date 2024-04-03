voor de test heb ik het via de browser op verschillende grote getest of het werkt dat zijn tablet, mobiel en desktop. Vervolgens heb ik een checkpoint gehad met koop waarbij we een test hebben gedaan op oudere devices en bleken er problemen te zijn met Safari. 

## Switch

bij mijn gemaakte switch werkte `transform: translateX()` niet waardoor de interactie niet werkt maar de switch wordt wel getoond.

## FAQ

Wordt de FAQ getoond maar in chrome heb ik `list-style-type: none;` gebruikt om de default icoon van de details uitbeeld te halen. en dan vervolgens een svg erin geplaatst. alleen op de oude device komt de default icoon naast de svg te staan `list-style-type: none;` werkt niet op het oude device.

## Ratings

Op de oude device werkt het stijlen van `<svg>` niet zoals het hoort `fill` werkt niet en de grootte wordt niet aangepast `display: none` van de radio buttons werkte ook niet ze blijven naast de `<svg>` staan.

Dit is wel iets om beter over na te denken naar betere oplossingen zoals een `@support` om deze problemen te voorkomen. Alleen zoals met Koop besproken je wilt ook niet te veel `@supports` gebruiken, het is een moeilijk geval maar het is wel iets om naar te kijken om het toegankelijk te kunnen maken voor elke gebruiker.

