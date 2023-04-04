Week 3 was een heftige week. Ik merkte dat er nog redelijk veel gedaan zou moeten worden en de deadline was al donderdag. Ik had dus nog 3 dagen voor de volgende punten:

- Form validatie / Foutmeldingen toevoegen.
- Nummerbalk omwisselen voor radiobuttons.
- Data opslaan/uithalen doormiddel van de local storage.
- Testen in verschillende browsers.
- Stappenlijst maken voor het formulier.

### Stappenlijst

Ik begon met wat mij het makkelijkste leek en dat was het stappenplan. Ik heb doormiddel van JavaScript ervoor gezorgt dat er een `<ol>` aangemaakt zou worden, en een active class opgezet zou worden op basis van welke fieldset er zichtbaar is.

```js
// Create the ol element to show the form progress
 const ol = document.createElement('ol');
 form.insertBefore(ol, form.firstChild);

// Create a li element for each fieldset and add it to the ol element
fieldsets.forEach((fieldset, index) => {
 const li = document.createElement('li');
 ol.appendChild(li);
});
```

Met de code hierboven maak ik dus eerst een `<ol>` en deze voeg ik toe als eerste child van het formulier. Dan loop ik door mijn fieldsets heen en creëer ik voor elke fieldset een `<li>` element en voeg ik ze toe als children van de `<ol>`

```js
const firstLi = document.querySelector('ol li:first-child');
firstLi.classList.add('active');
```

Hieronder selecteer ik de eerste child, en geef ik die de class active zodat hij onload de styling krijgt.

```js
let currentFieldset = 0;

// Update the form progress by adding an "active" class to the current step
function updateFormProgress() {
 const listItems = document.querySelectorAll('ol li');
  listItems.forEach((li, index) => {
 if (index === currentFieldset) {
  li.classList.add('active');
 } else {
  li.classList.remove('active');
 }
});
}
```

En hierna nog een functie om ervoor te zorgen dat er bij het veranderen van fieldset de active class op de huidige fieldset word gezet.

### Nummerbalk -> Radiobuttons

In het gesprek met Peter op vrijdag aan het einde van week 2 gaf hij de tip om mijn nummerveld te veranderen naar radiobuttons. Na even gepraat te hebben over waarom dit een betere keuze zou zijn stemde ik ermee in en moest ik nog even aan de bak om het aan te passen.

```js
<p>Hoe duidelijk is het uitgelegd?</p>
<div class="wrapper">

<label> 
1
<input type="radio" id="explanation_<%= index %>_1" name="explanation_<%=  index %>" value="1" required>
</label>

<label>
2
<input type="radio" id="explanation_<%= index %>_2" name="explanation_<%= index %>" value="2" required>
</label>

<label>
3
<input type="radio" id="explanation_<%= index %>_3" name="explanation_<%= index %>" value="3" required>
</label>

<label>
4
<input type="radio" id="explanation_<%= index %>_4" name="explanation_<%= index %>" value="4" required>
</label>

<label>
5
<input type="radio" id="explanation_<%= index %>_5" name="explanation_<%= index %>" value="5" required>
</label> 

<label>
6
<input type="radio" id="explanation_<%= index %>_6" name="explanation_<%= index %>" value="6" required>
</label>

<label>
7
<input type="radio" id="explanation_<%= index %>_7" name="explanation_<%= index %>" value="7" required>
</label>

<label>
8
<input type="radio" id="explanation_<%= index %>_8" name="explanation_<%= index %>" value="8" required>
</label>

<label>
9
<input type="radio" id="explanation_<%= index %>_9" name="explanation_<%= index %>" value="9" required>
</label>

<label>
10
<input type="radio" id="explanation_<%= index %>_10" name="explanation_<%= index %>" value="10" required>
</label>
</div>
```

Uiteindelijk ben ik gekomen op dit veld voor alle drie de onderwerpen. Het grootste verschil hierbij was dat het niet meer werkte in de backend hierdoor. Er waren 9 meer velden bijgekomen waardoor bij alleen maar de eerste waarde van de eerste fieldset doorgaf. Ik moest dus even denken hoe ik dit anders ging doen, aldus het `<%= index %>` variabel.

```js
const courseDetails = rest.teachers.map((teacherName, index) => ({
courseName: rest.vak[index],
teacherName,
courseWeeks: rest.weeks[index],
teachingMaterial: rest[`teaching_material_${index}`]?.toString() || '',
explanation: rest[`explanation_${index}`]?.toString() || '',
understanding: rest[`understanding_${index}`]?.toString() || ''
}));
```

Hierbij heb ik de data in de controller ook iets aangepast zodat hij uit de rest alle waardes haalt, en als de `teachingMaterial` , `explanation` , `understanding` bestaan, hij ze omtovert naar een string en ze toevoegt aan het courseDetails object waar ik overheen loop. Hierdoor fixed hij zichzelf weer en zullen de waardes weer zichtbaar worden in de submit pagina.

### Local Storage opslaan en uithalen

#### Inputs
Een vereiste was ook dat hij data op moest gaan slaan in de local storage en daarna op reload deze data er ook weer uit moest halen.

```js
// Add event listeners to input fields to update local storage
nameInput.addEventListener("input", () => {
 localStorage.setItem("name", nameInput.value);
});

studentNumberInput.addEventListener("input", () => {
 localStorage.setItem("studentNumber", studentNumberInput.value);
});

emailInput.addEventListener("input", () => {
 localStorage.setItem("email", emailInput.value);
});
```

```js
// Check if values are stored in local storage
const storedName = localStorage.getItem("name");
const storedStudentNumber = localStorage.getItem("studentNumber");
const storedEmail = localStorage.getItem("email");

if (storedName && storedStudentNumber && storedEmail) {
// Set input field values to stored values
nameInput.value = storedName;
studentNumberInput.value = storedStudentNumber;
emailInput.value = storedEmail;
}
```

Ik begon simpel met opslaan van de `naam` , `studentNumber` en `email` in de local storage. En daarna heb ik er ook weer voor gezorgd dat de inputvelden weer worden gevuld met de waardes uit de local storage.

#### Radio buttons

Voor de radiobuttons wilde ik ook ongeveer hetzelfde hebben, dat ze in realtime dus geupdate zouden worden en niet bij een submit. Daarom heb ik het volgende geschreven.

```js
document.querySelectorAll('input[type="radio"]').forEach(function(radio) {
const value = localStorage.getItem(radio.name);
 if (value) {
 radio.checked = (radio.value === value);
}

radio.addEventListener('change', function() {
 localStorage.setItem(this.name, this.value);
});

});
```

Hierbij kijk ik met deze functie of er een waarde is opgeslagen in de local storage die overeen komt met de `name` van de button. Zo ja, dan checked hij de button af in de html. Hierbij check ik ook of de gebruiker aanpassingen maakt met behulp van de `addEventListener`. Bij een aanpassing word de waarde in de local storage veranderd.