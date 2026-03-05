## Algemeen
Alle beschrijvingen, al het commentaar, alle namen van variabelen en alle overige zaken die in het Nederlands kunnen worden geschreven, zijn in het Nederlands. We vermijden gebruik van dubbele of onnodige code. 

## Commentaar
Bij het geven van commentaar houden wij met het volgende rekening:
* Bij JS-functies gebruiken we één comment die boven de functie staat om de gehele functie uit te leggen, en staan er dus geen comments tussendoor
* Code met uitgecommentte delen wordt niet naar de dev-branch gepusht, maar eerst verwijderd
* Om verschillende stukken code binnen één document te scheiden, wordt een van de volgende standaarden gebruikt;

**HTML**
> ```
> <!----------------------------->
> <!- Titel van sectie ->
> <!----------------------------->
> ```

**CSS**
> ```
> /*****************************/
> <* Titel van sectie *>
> /*****************************/
> ```

**JavaScript**
> ```
> //////////////////////////////
> // Titel van sectie //
> //////////////////////////////
> ```

## CSS
Bij het schrijven van CSS wordt met het volgende rekening gehouden:
* Er worden geen klassen aangemaakt, wanneer het ook mogelijk is om een element zonder klassen aan te spreken
* Voor naamgeving van klassen wordt camelCase gebruikt (`ditIsEenClass`)

## JavaScript
Voor het schrijven van JavaScript houden we de volgende richtlijnen aan:
* We gebruiken geen puntkomma (`;`)
* Er wordt geen code van externe bronnen direct in de code gezet
* Wanneer een bron is gebruikt, wordt in een comment bronvermelding toegevoegd
* Voor naamgeving van variabelen of constanten wordt camelCase gebruikt (`ditIsEenVariabele`)
* Functies worden altijd uitgeschreven; arrow-functies (`(test, test) => {functie}`) worden dus niet gebruikt
* Code wordt geschreven in chronologische volgorde van gebeurtenissen, niet door onderdelen als functies, variabelen en constanten te verzamelen
* We gebruiken geen Template Literals (`console.log(``Hello, ${firstName}!``)`), maar altijd +-Operators (`console.log(greeting + ', ' + name + '!')`)
* Wanneer meer dan één eigenschap wordt meegegeven aan een functie, worden deze volledig uitgeschreven. Bijvoorbeeld;
> **Niet**
> ```
> function createMenu(title, body, buttonText, cancellable) {
>   // ...
> }
>
> createMenu("Foo", "Bar", "Baz", true);
> ```
> **Wel**
> ```
> function createMenu({ title, body, buttonText, cancellable }) {
>   // ...
> }
>
> createMenu({
>   title: "Foo",
>   body: "Bar",
>   buttonText: "Baz",
>   cancellable: true
> });
> ```

## API's
We hebben de volgende API's gevonden:
> 1. Restcountries - https://restcountries.com/ 
* Heeft informatie over 250+ landen wat betreft de naam van het land, de vlag, munteenheid, hoofdstad, etc
> 2. Wikivoyage API - https://enterprise.wikimedia.com/project-data/wikivoyage-api/
* API bevat links naar een soort Wikipedia voor reizigers. Uitgebreide beschrijving in verschillende talen per land. NOTE: Kunnen we de links gebruiken om de informatie eruit te halen -> scrapen?
> 3. Sygic Travel API - https://www.sygic.com/blog/2017/global-poi-database-planning-tools-with-sygic-travel-sdk-api
* Een soort Google Maps die restaurants en musea aantoont. NOTE: Weet niet of deze te krijgen is.
> 4. Opentripmap - https://dev.opentripmap.org/product
* Coördinaten, foto's en beschrijvingen van musea, historische plekken en natuurparken. Vooral bedoeld voor harde data, bezit niet echt goede beschrijvingen

BONUS: Google Maps API is waarschijnlijk niet mogelijk om te gebruiken (volgens Gemini). Hierbij hebben we wel alternatieven gevonden:
> 5. Leaflet.js - https://leafletjs.com/