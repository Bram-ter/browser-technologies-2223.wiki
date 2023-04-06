# Browser Technologies @cmda-minor-web 2022 - 2023

Het doel van het vak browser technologies is om een zo goed toegankelijke en robuuste website te maken die word ondersteund door verschillende browsers onafhankelijk van scherm of versie. Een ander belangrijk aspect van het vak is om een progressive enhancement te bedenken en uit te werken in je website. 

Hieroner vind je de user case die ik heb gekozen voor de eindopdracht:

> Ik wil een enquête kunnen invullen over de minor Web Development, met verschillende antwoordmogelijkheden. Ik wil duidelijk zien waar ik ben en hoeveel ik nog te doen heb. Ik wil eerder ingevulde vragen kunnen herzien. Als ik de enquête niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven.

## Functionaliteiten

Het formulier dat ik heb gemaakt moest voldoen aan een aantal criteria en zo goed mogelijk werken op de browsers die ik wilde testen.

- Zorg ervoor dat de gebruiker niet teveel formuliervelden in 1 keer ziet.
- Validatie: Zorg ervoor dat het formulier compleet wordt ingevuld. Geef duidelijke foutmeldingen. Bedenk zelf wanneer en hoe de validatie zal plaatsvinden.
- Als ik de enquete niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven.
- Duidelijke interface waarmee gebruiker terug kan naar vorige vragen.
- Duidelijke interface die aangeeft waar je bent in het formulier
- Je mag geen zichtbare radio buttons gebruiken
- Het formulier moet een light mode en dark mode hebben.

### Niet teveel formuliervelden

### Validatie van velden

### Local storage

### Interface

### Radio buttons

De beste manier om de score aan te geven leek mij eerst het handigst met een `<input type="number">`. Ik ga hier dieper over in in week 2. Om tot een conclusie te komen heb ik deze toch veranderd naar radio buttons. 

```css
input[type="radio"] {
    position: absolute;
    appearance: none;
    opacity: 0;
}
```

### Lightmode en darkmode

Een van de requirements was dat je website moet werken in dark en light mode. Normaal zou je meteen denken aan de css properties daarvoor. Hierbij moet je alleen wel nadenken of oudere browsers dit ook ondersteunen. Daarom heb ik erover nagedacht of er een oude manier was om dit op te lossen en die is er. 

```html
<meta name="color-scheme" content="dark light">
```

Door dit in mijn html te plaatsen zorg ik ervoor dat de browser naar de default color scheme van de gebruiker kijkt en de website op basis daarvan aanpast.

## Browsertests

#### Chrome

![Chrome test 1](wiki/./images/chrome1.png)
![Chrome test 2](wiki/./images/chrome2.png)
![Chrome test 3](wiki/./images/chrome3.png)
![Chrome test 4](wiki/./images/chrome4.png)
![Chrome test 5](wiki/./images/chrome5.png)

#### Safari

![Safari test 1](wiki/./images/safari1.png)
![Safari test 2](wiki/./images/safari2.png)
![Safari test 3](wiki/./images/safari3.png)
![Safari test 4](wiki/./images/safari4.png)
![Safari test 5](wiki/./images/safari5.png)

#### Firefox

![Firefox test 1](wiki/./images/firefox1.png)
![Firefox test 2](wiki/./images/firefox2.png)
![Firefox test 3](wiki/./images/firefox3.png)
![Firefox test 4](wiki/./images/firefox4.png)
![Firefox test 5](wiki/./images/firefox5.png)

#### iOS

![ios test 1](wiki/./images/ios1.jpeg)
![ios test 2](wiki/./images/ios2.jpeg)
![ios test 3](wiki/./images/ios3.jpeg)
![ios test 4](wiki/./images/ios4.jpeg)
![ios test 5](wiki/./images/ios5.jpeg)

#### Android

![android test 1](wiki/./images/android1.jpeg)
![android test 2](wiki/./images/android2.jpeg)
![android test 3](wiki/./images/android3.jpeg)
![android test 4](wiki/./images/android4.jpeg)
![android test 5](wiki/./images/android5.jpeg)

#### Lynx

![lynx test 1](wiki/./images/lynx1.png)
![lynx test 2](wiki/./images/lynx2.png)
![lynx test 3](wiki/./images/lynx3.png)
![lynx test 4](wiki/./images/lynx4.png)

#### Flow

![flow test 1](wiki/./images/flow1.png)
![flow test 2](wiki/./images/flow2.png)
![flow test 3](wiki/./images/flow3.png)

