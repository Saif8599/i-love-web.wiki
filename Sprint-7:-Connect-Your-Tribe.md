# Week 1  
## 4-2-2025  
**Sprint planning Connect Your Tribe**
Vandaag heb ik de sprintplanning opgesteld en georganiseerd met behulp van GitHub Projects.

### Tools en Technologieën

-**NPM (Node Package Manager)**

![image](https://github.com/user-attachments/assets/d612d5e6-ea90-4403-90bb-1ca684e43805)

npm is een pakketbeheerder voor JavaScript die wordt gebruikt om externe modules en libraries te installeren en beheren. Deze tool maakt het gemakkelijker om de benodigde dependencies voor het project toe te voegen en bij te werken. Het stelt me in staat om snel te werken met populaire JavaScript-bibliotheken en tools.


-**LiquidJS**

![image](https://github.com/user-attachments/assets/3d1a4d1b-ef10-43ec-ac44-7395c52a03fe)

LiquidJS is een eenvoudige, expressieve en veilige template-engine gebaseerd op Shopify Liquid. Deze tool maakt het mogelijk om dynamische templates te bouwen. LiquidJS is vooral handig in combinatie met Jekyll-sites en GitHub Pages, en het biedt de flexibiliteit om content dynamisch in de templates in te voegen.


-**Node.js Backend Framework**

![image](https://github.com/user-attachments/assets/19b369de-efac-412b-954f-ab1141fb4466)

Node.js wordt gebruikt om RESTful API's te bouwen. Het is een krachtig backend-framework dat me in staat stelt om efficiënte en schaalbare server-side functionaliteiten te ontwikkelen. Door het gebruik van Node.js kan ik de backend van het project opzetten en zorgen voor de juiste communicatie tussen de frontend en de server.


### Workshop visitekaartje met NodeJS

## 5-2-2025:
**Workshop REST API en JSON**  
### Waar ging het over?

Vandaag ging de workshop over hoe je data in je webapp kunt ophalen en tonen. We hebben het gehad over:

1. **Routing:** Routes instellen om pagina’s aan elkaar te koppelen.

2. **Views:** Pagina's dynamisch maken zodat je data direct kan laten zien.

3. **Express:** Een handige tool om sneller backend-functionaliteiten te maken.

4. **Liquid:** Een template-engine die je helpt om makkelijk dynamische HTML-pagina’s te bouwen.

5. **JSON:** Een formaat om data netjes uit te wisselen.

6. **API:**  REST AI gebruiken die data levert.

Hiermee kun je data netjes laten zien op je site:
**Extra route toevoegen met data parsen**

```javascript
// Vul hier jouw eigen ID in (zie de instructies in de leertaak)
const personID = 165;

// Doe een fetch naar een URL op de WHOIS API, ga pas verder als de fetch gelukt is
const personResponse = await fetch(
  "https://fdnd.directus.app/items/person/" + personID
);

// Lees van de response van die fetch het JSON object in, waar we iets mee kunnen doen
const personResponseJSON = await personResponse.json();

// Alle data vanuit custom parsen
personResponseJSON.data.custom = JSON.parse(personResponseJSON.data.custom);

// Om Views weer te geven, heb je Routes nodig
// Maak een GET route voor de oefenen (als /oefenen)
app.get("/oefenen", async function (request, response) {
  // Render oefenen.liquid uit de Views map en geef de opgehaalde data mee, in een variabele genaamd person
  response.render("oefenen.liquid", {
    person: personResponseJSON.data
  });
});
```


Met deze code kan je alle data weergeven : 

```html
<details>
  <summary>Data</summary>
  <pre>{{ person | json : 4 }}</pre>
</details>

```
![image](https://github.com/user-attachments/assets/c3f4803c-ff64-4a09-9072-f483652627b1)

### How to Use Conventional Commits in Your Workflow

**Conventional Commits** is een standaard voor gestructureerde commit messages die het ontwikkelproces verduidelijken en samenwerking bevorderen. Het formaat is:  
`<type>[optional scope]: <description>`

#### Veelgebruikte types
- **feat:** Nieuwe functionaliteit (bijv. `feat(auth): voeg login-functionaliteit toe`)  
- **fix:** Bugfixes (bijv. `fix: los crash op bij aanmelden`)  
- **docs:** Documentatie-updates (bijv. `docs: voeg API-voorbeelden toe`)  
- **chore:** Onderhoudstaken zonder directe impact (bijv. `chore: update dependencies`)  

#### Waarom gebruiken?
- **Duidelijkheid:** Commit messages geven direct de intentie van een wijziging weer.  
- **Debuggen:** Helpt snel de oorzaak van bugs te traceren.  

Met deze methode blijft de commitgeschiedenis gestructureerd en begrijpelijk.

### Bron

-[JSON Parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)

-[Conventional Commits](https://dev.to/itxshakil/commit-like-a-pro-a-beginners-guide-to-conventional-commits-34c3#bonus-tips-mastering-commit-message-references)

## 7-2-2025:
**Code/Design-review**  

3 reviews gegeven :

https://github.com/Safae-e/connect-your-tribe-profile-card/issues/1#issuecomment-2642593929
https://github.com/DeBosOs/connect-your-tribe-profile-card/issues/1#issuecomment-2642519008
https://github.com/OFRqq/connect-your-tribe-profile-card/issues/1#issuecomment-2642547644


## 10-2-2025:
**Workshop Squadpage**  
### Waar ging het over?
- 

## 12-2-2025:
**Workshop Filteren en Sorteren**  
### Waar ging het over?
- 

## 13-2-2025:
**Url structureren**  
### Ontdekkingen

| Feature            | `{% include %}`  | `{% render %}`  |
|--------------------|------------------|-----------------|
| **Hoe wordt de partial geladen?** | Direct in de huidige scope | In een **eigen, geïsoleerde** scope |
| **Heeft toegang tot de ouder-variabelen?** | ✅ Ja, krijgt alle variabelen uit de parent | ❌ Nee, krijgt alleen de meegegeven variabelen |
| **Kan variabelen wijzigen?** | ✅ Ja, gebruikt dezelfde scope | ❌ Nee, variabelen blijven binnen de partial |
| **Prop hoeft niet meegegeven te worden** | ✅ Ja, gebruikt de variabelen van de ouder | ❌ Nee, moet expliciet worden meegegeven |

