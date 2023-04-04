Deze week ben ik begonnen met het uitwerken van mijn formulier. Vorige week had ik al een klein voorbeeldje gemaakt waarmee ik server side met een submit de data zou laten zien op een volgende pagina. Dit was alleen met de naam, email en het studentennummer. 

Ik heb hierom met EJS het volgende formulier opgezet: 

```js
<%- include ("../partials/head.ejs") %>

<form method="POST">
<fieldset>
 <legend>Studentgegevens</legend>

 <label for="naam">
 Naam:
 <input type="text" id="naam" name="naam" required>
 </label>

 <label for="studentnummer">
 Nummer:
 <input type="text" id="studentnummer" name="studentnummer" required>
 </label>  

 <label for="email">
 Email:
 <input type="email" id="email" name="email" required>
 </label>
</fieldset>

<% courses.forEach(function(course) { %>
<fieldset>
<legend>
 <%= course.courseName %>
</legend>
  
<label for="docent">
Docent(en):
<input type="text" id="docent" name="docent" value="<%= course.teacherName %>" required>
</label>

<label for="weken">
Weken:
<input type="text" id="weken" name="weken" value="<%= course.courseWeeks %>" required><br>
</label>

<label for="lesstof">
Hoe moeilijk is het?
<input type="number" id="lesstof" name="lesstof" value="10" min="1" max="10" required>
</label>

<label for="uitleg">
Hoe duidelijk is het uitgelegd?
<input type="number" id="uitleg" name="uitleg" value="10" min="1" max="10" required>
</label>

<label for="inzicht">
Hoe goed snap je het?
<input type="number" id="inzicht" name="inzicht" value="10" min="1" max="10" required>
</label>
</fieldset>

<% }); %>

<button id="back" type="button">Back</button>
<input type="submit" value="Submit">
<button id="next" type="button">Next</button>

</form>
<%- include ("../partials/footer.ejs") %>
```

Een heel formulier typen in html was te veel werk en daarbij ook nog eens tijdrovend. Daarom heb ik een fieldset gemaakt waar ik met EJS over heen loop. Hij maakt dus een fieldset voor elk vak dat we in de minor hebben gehad.

#### Paginering tussen fieldsets

Ik wilde als de JavaScript aanstaat ervoor zorgen dat er 1 fieldset per keer te zien is. Hiervoor wilde ik de volgende dingen doen:

1. Buttons maken voor de paginering.
2. Fieldsets 1 voor 1 laten zien.
3. Nummers toevoegen zodat je kan zien op welke fieldset je zit.

Ik heb om te beginnen buttons gemaakt in JavaScript, dit met het idee zodat als de JavaScript uitstaat de buttons weer verdwijnen, dan is er ook geen paginering meer want het is een lang formulier geworden.

```js
const btns = `
<button id="back" type="button">Back</button>
<button id="next" type="button">Next</button>
`;

form.insertAdjacentHTML('beforeend', btns);
const backButton = document.getElementById("back");
const nextButton = document.getElementById("next");
```

Hierna heb ik met JavaScript een simpele loop gemaakt om alle fieldsets te hiden, en alleen de eerste weer te geven. Daarna heb ik ook nog toegevoegd dat met een klik op de next and back button hij ervoor zorgt dat er tussen de fieldsets word geswitched. En met hulp van de Chatbot zorg ik er ook nog voor dat er nu met een klik op de button word gekeken of de fieldset valid is, en geeft hij errors terug bij een foute invulling.

```js
for (let i = 1; i < fieldsets.length; i++) {
 fieldsets[i].style.display = "none";
}
```

```js
nextButton.addEventListener("click", function() {
// check if current fieldset inputs are valid before moving to the next fieldset
 const inputs = fieldsets[currentFieldset].querySelectorAll("input");
 let isValid = true;
 inputs.forEach(input => {
 if (!input.checkValidity()) {
  isValid = false;
  input.reportValidity();
 }
});

if (isValid && currentFieldset < fieldsets.length - 1) {
fieldsets[currentFieldset].style.display = "none";
currentFieldset++;
fieldsets[currentFieldset].style.display = "block";
}

// show submit button if on last fieldset
if (currentFieldset === fieldsets.length - 1) {
 submitButton.style.display = "block";
 nextButton.style.display = "none";
}
});
```

En hier hetzelfde idee ook gedaan met de terugknop. Alleen checked deze of er een submit button aanwezig is.

```js
// Handle "back" button click
backButton.addEventListener("click", function() {
if (currentFieldset > 0) {
 fieldsets[currentFieldset].style.display = "none";
 currentFieldset--;
 fieldsets[currentFieldset].style.display = "block";
}

// hide submit button if not on last fieldset
if (currentFieldset !== fieldsets.length - 1) {
 submitButton.style.display = "none";
 nextButton.style.display = "block";
}

});
```

#### Server side dingen

Ik vond het leuk om voor deze opdracht ook wat server side dingen te doen. Daarom heb ik ervoor gezorgt dat de output van mijn formulier op een nieuwe route word gepost en daarna gerendered word.

```js
<!DOCTYPE html>
<html>
<%- include ("../partials/head.ejs") %>
<body>

<h1>Form submitted successfully!</h1>

<ul>
<li>Naam: <%= name %></li>
<li>Student nummer: <%= studentnumber %></li>
<li>Email: <%= email %></li>
</ul>

<% courseDetails.forEach(function(item) { %>
<h2><%= item.courseName %></h2>
<ul>
<li>Docenten: <%= item.teacherName %></li>
<li>Weken: <%= item.courseWeeks %></li>
<li>Moeilijkheid: <%= item.teachingMaterial %></li>
<li>Duidelijkheid: <%= item.explanation %></li>
<li>Begrip: <%= item.understanding %></li>
</ul>
<% }); %>

</body>
</html>
```

Dit is het formulier waar hij dus de name, studentnumber en email boven neerzet. Daarbij heb ik een loopje waarmee hij door de data heen loopt en teruggeeft wat er bij elk vak in is gevuld. Om er wat meer op in te gaan heb ik in mijn controller `coursedetails` als de volgende datastructuur.

```js
const formOutput = (req, res) => {
const { name, studentnumber, email, ...rest } = req.body;

const courseDetails = rest.teachers.map((teacherName, index) => ({
courseName: rest.vak[index],
teacherName,
courseWeeks: rest.weeks[index],
teachingMaterial: rest.teaching_material[index],
explanation: rest.explanation[index],
understanding: rest.understanding[index]
}));

res.render('pages/form-output', { name, studentnumber, email, courseDetails });

};
```

Eerst pak ik alle ingevoerde data die met de `req.body` mee gestuurd word. Daarna maak ik een nieuwe array aan die ik doormiddel van een map functie omzet tot een object. Daarna worden de values die erin staan ingevuld met de properties uit de `...rest`  

Uiteindelijk render ik de form-output pagina met daarin de variabelen waaronder de net gemaakte `courseDetails` en geef ik die door aan mijn template.