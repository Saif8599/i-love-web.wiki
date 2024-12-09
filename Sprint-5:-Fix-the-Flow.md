# Week 1  
## 2-12-2024:  
**Workshop User Interface Design**  

### Wat heb ik vandaag gedaan?  
- Roadmap en user stories opgesteld.  
- Schetsen gemaakt van een wireflow.  
- Het verschil tussen **active** en **focus** verduidelijkt in mijn ontwerpen.  
- **Feedback** en **feedforward** leren herkennen en toepassen in een gebruikersinterface.  

---

### Roadmap  

![image](https://github.com/user-attachments/assets/b52b2a41-9f6b-4a61-85d8-c13003d2b412) 

![image](https://github.com/user-attachments/assets/9a65cc35-10f8-4391-904e-e2b324ab10c3)

---

### Wireflow  
![image](https://github.com/user-attachments/assets/478ec58f-f2b3-40ce-b827-45a96786af7c)

[Bekijk de volledige issue hier](https://github.com/users/Saif8599/projects/2/views/1?pane=issue&itemId=89341653&issue=Saif8599%7Cfix-the-flow-interactive-website%7C22)  

---

### Feedback en Feedforward  

**Feedback**: Dit is informatie die een gebruiker ontvangt nadat een actie is uitgevoerd. Bijvoorbeeld wanneer een knop wordt ingedrukt en een bevestigingsbericht verschijnt. In mijn ontwerp heb ik dit toegepast door duidelijke visuele signalen toe te voegen, zoals een kleurverandering van de knop en een tekstmelding (zie 1.1 Subject selected) 

**Feedforward**: Dit is informatie die een gebruiker krijgt over wat er gaat gebeuren als ze een actie ondernemen. Bijvoorbeeld een tooltip die verschijnt wanneer een muis over een knop beweegt, die uitlegt wat de knop doet. Ik heb dit toegepast door interactieve tooltips toe te voegen in mijn wireflow (zie 1.2 Remove subject)

---

**Bronnen**
- [Medium: Tinder Wireflow](https://medium.com/@WeAreFantasy/tinder-6dfca630ad53)  
- [Medium: Wireflows - When, Why & How to Use Them](https://medium.com/@webkeyz/wireflows-when-why-how-to-use-them-b4c04d169f81)  

## 4-12-2024:  
**Workshop Programming User Interaction**  

### Wat heb ik vandaag gedaan?  
Vandaag heb ik tijdens de workshop geleerd hoe je gebruikersinteracties kunt programmeren met JavaScript. Hierbij heb ik functies zoals `querySelectorAll`, `addEventListener`, en het gebruik van data-attributen toegepast. Daarnaast heb ik ontdekt hoe je fouten opspoort en oplost, zoals een script dat te vroeg wordt geladen.  

---

### De 3 Stappen van JavaScript
**Stap 1: Selecteren**

De eerste stap in JavaScript is het selecteren van de elementen op de webpagina waarmee je wilt werken. Dit doe je met methoden zoals `document.querySelector` of `document.getElementById`.

**Voorbeeld:**
  ```javascript
  // Selecteert een knop met het ID 'mijnKnop'
  const knop = document.querySelector('#mijnKnop');
  ```

**Stap 2: Interactie toevoegen**

De tweede stap is het toevoegen van interactie aan de geselecteerde elementen. Dit doe je met behulp van event listeners, zoals `addEventListener`, waarmee je kunt reageren op acties van de gebruiker, zoals klikken of typen.

**Voorbeeld:**
   ```javascript
   // Selecteert een knop en voegt een klikinteractie toe
   const knop = document.querySelector('#mijnKnop');
   knop.addEventListener('click', () => {
     alert('Je hebt op de knop geklikt!');
   });
   ```
**Stap 3: Logica en functionaliteit uitvoeren**

De derde stap is het definiëren en uitvoeren van de logica of functionaliteit die volgt na de interactie. Dit is waar de magie van JavaScript tot leven komt. Hier bepaal je wat er gebeurt wanneer de gebruiker interacteert met de elementen, zoals data verwerken, een animatie starten, of inhoud veranderen.

**Voorbeeld:**
   ```javascript
   // Selecteer een knop en een tekstveld
   const knop = document.querySelector('#mijnKnop');
   const tekstVeld = document.querySelector('#mijnTekst');

   // Voeg een klikinteractie toe om de inhoud van het tekstveld te veranderen
   knop.addEventListener('click', () => {
     tekstVeld.textContent = 'Je hebt op de knop geklikt!';
   });
   ```

---

### Ontdekkingen  

**1. Selecteren en Interactie toevoegen**  

**`addEventListener`**: Hiermee voeg je een actie toe, zoals een klikgebeurtenis.

  **Voorbeeld:**
  ```javascript
  const myButton = document.querySelector('#myButton');
  myButton.addEventListener('click', () => {
  alert('Knop geklikt!');
  });
  ```

**`querySelectorAll`**: Hiermee kun je meerdere elementen selecteren en bewerken.

  **Voorbeeld:**  
  ```javascript
  const buttons = document.querySelectorAll('.my-button');
  buttons.forEach(button => {
    button.addEventListener('click', () => {
      console.log('Je hebt op een knop geklikt!');
    });
  });
  ```
**`getAttribute()`**: Met deze functie kun je de waarde van een attribuut ophalen van een HTML-element.

  **Voorbeeld:**
  ```javascript
  const value = button.getAttribute('data-category');
  console.log(value); // Haalt de waarde van het data-category attribuut op
  ```
In dit voorbeeld wordt de waarde van het data-category attribuut opgehaald en opgeslagen in de variabele value.

**`document.captureEvents()`**: Deze functie wordt gebruikt om te luisteren naar specifieke gebeurtenissen op oudere browsers (vooral in de context van Netscape).

**Voorbeeld (verouderd):**

  ```javascript
  document.captureEvents(Event.CLICK);
  ```

  Deze code zou vroeger het CLICK-event op het document vastleggen, maar tegenwoordig is het niet meer nodig, omdat moderne browsers de 
  `addEventListener()` functie ondersteunen.

**`document.cookies`**: Met deze eigenschap kun je toegang krijgen tot cookies die zijn ingesteld voor de huidige pagina. Cookies bevatten gegevens die door de server of de client-side zijn opgeslagen en kunnen worden gebruikt voor bijvoorbeeld sessiebeheer.

**Voorbeeld:**

  ```javascript
  document.cookie = "username=JohnDoe"; // Stel een cookie in
  ```

  Dit stelt een cookie in met de naam username en de waarde JohnDoe.

---

**2. Micro-interacties**
* Dit zijn kleine animaties of visuele effecten die een website aantrekkelijker maken.
Voorbeeld: Een knop die van kleur verandert en tekst aanpast bij een klik.

---

**3. Foutanalyse**

Tijdens de workshop kreeg ik de foutmelding:
`Cannot read property 'addEventListener' of null.`

**Wat ging er fout?**
* Het script werd geladen vóórdat de HTML was gerenderd. Hierdoor kon JavaScript het element niet vinden.

**Oplossing:**
* Door het script onderaan de body te plaatsen of te wachten tot de DOM volledig is geladen:


## 6-12-2024:  
**Code/Design-review**

### Wat heb ik vandaag gedaan?

code review:
* https://github.com/OFRqq/fix-the-flow-interactive-website/issues/20
* https://github.com/julia-stevens/fix-the-flow-interactive-website/issues/27


### Verschil Let en Const

let allows the variable to be reassigned multiple times, while const creates a variable that cannot be reassigned after it has been assigned a value.

**Let :**
  ```javascript
  let greeting = "say Hi";
  if (true) {
    let greeting = "say Hello instead";
    console.log(greeting); // "say Hello instead"
  }
  console.log(greeting); // "say Hi"
  ```

**Const :**
 ```javascript
  const greeting = "say Hi";
  const greeting = "say Hello instead";// error: Identifier 'greeting' has already been declared
 ```

**Bronnen**
- https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/

# Week 2  
## 9-12-2024:  
**Workshop UI Events** 

### Wat heb ik vandaag gedaan?

Ik ben begonnen met deeltaak [ui-events](https://github.com/Saif8599/ui-events).

Beantwoord de volgende vragen in je Learning Journal
Hoeveel van de 10 experimenten heb je al gemaakt?
Bij welk gedragscriterium past deze deeltaak en wat moet je nog doen om het te kunnen toevoegen aan Portflow?
Welke UI Events kun je nog meer toepassen in de leertaak, voor de opdrachtgever?