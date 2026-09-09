## Webcomponenten 

Je kunt zelf HTML-elementen maken die je steeds opnieuw kunt gebruiken.

Web Components bestaan voornamelijk uit Custom Elements, Shadow DOM en Templates/Slots.

### Custom element
Een handleiding die laat zien hoe je de functies van aangepaste elementen kunt gebruiken om eenvoudige webcomponenten te maken, en die ook ingaat op lifecycle callbacks en enkele andere meer geavanceerde functies.
Die maak je door simpelweg een HTML tag te schrijven met een streepje er in.

Goed <br>
`<hello-world>`

Fout <br>
`<helloworld>`

**CustomElementRegistry:**
Bevat functionaliteit met betrekking tot aangepaste elementen

**CustomElementRegistry.define():** methode om nieuwe aangepaste elementen te registreren zodat ze vervolgens in uw document kunnen worden gebruikt.

**CustomElementRegistry():** constructor kan worden gebruikt om scoped registries te creëren.

**CustomElementRegistry.initialize():** methode koppelt een scoped registry aan een DOM-substructuur.

**Window.customElements:** Retourneert een verwijzing naar het globale CustomElementRegistryobject.

**Document.customElementRegistry:** De documenten die CustomElementRegistry bij het document horen.

**Element.customElementRegistry:** Het CustomElementRegistry element dat ermee geassocieerd is.


### Life cycle callbacks

**connectedCallback():** Wordt aangeroepen wanneer het aangepaste element voor het eerst aan de DOM van het document wordt gekoppeld.

**disconnectedCallback():** Wordt aangeroepen wanneer het aangepaste element wordt losgekoppeld van de DOM van het document.

**adoptedCallback():** Wordt aangeroepen wanneer het aangepaste element naar een nieuw document wordt verplaatst.

**attributeChangedCallback():** Wordt aangeroepen wanneer een van de attributen van het aangepaste element wordt toegevoegd, verwijderd of gewijzigd.

### Attributes gebruiken

Een van de coole dingen van Web Components is dat je informatie kunt meegeven.

```HTML
<user-card
    name="Jan"
    job="Developer">
</user-card>
```

```JS
class UserCard extends HTMLElement {

    connectedCallback() {

        const name = this.getAttribute("name");
        const job = this.getAttribute("job");

        this.innerHTML = `
            <h2>${name}</h2>
            <p>${job}</p>
        `;
    }

}

customElements.define("user-card", UserCard);
```

Je kan dan verschillende dingen maken hier is het bijvoorbeeld cards 

```HTML
<user-card name="Jan" job="Developer"></user-card>

<user-card name="Lisa" job="Designer"></user-card>

<user-card name="Tom" job="Manager"></user-card>
```


### Shadow DOM
Een handleiding die de basisprincipes van Shadow DOM behandelt en laat zien hoe je een Shadow DOM aan een element koppelt, elementen aan de Shadow DOM-structuur toevoegt, deze stylet en meer.

### Templates/Slots
Een handleiding die laat zien hoe je een herbruikbare HTML-structuur definieert met behulp van `<div> ``<template>` en `<slot>``<div>`-elementen, en hoe je die structuur vervolgens in je webcomponenten kunt gebruiken.



