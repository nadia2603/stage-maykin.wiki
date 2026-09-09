Install npm <br>
`npm install htmx.org@2.0.10`


### AJAX

**hx-get** : issues a GET request to the given URL
```HTML
<button hx-get="/users">
    Laad gebruikers
</button>
```
Haal /users op.

**hx-post** : issues a POST request to the given URL
```HTML
<button hx-post="/like">
    Like
</button>
```
Stuur gegevens naar /like.

**hx-put** : issues a POST request to the given URL
```HTML
<button hx-put="/messages">
    Put To Messages
</button>
```
Wanneer een gebruiker op deze knop klikt, verstuur dan een PUT-verzoek naar de URL /messages en laad het antwoord in de knop.

**hx-patch** : issues a POST request to the given URL <br>
**hx-delete** : issues a POST request to the given URL <br>


### Verzoeken activeren 

Standaard worden AJAX-verzoeken geactiveerd door de "natuurlijke" gebeurtenis van een element:

- `input`, `textarea` en `select` worden geactiveerd bij de `change` gebeurtenis
- `form` wordt geactiveerd door de `submit` gebeurtenis
- Al het andere wordt door de `click` gebeurtenis in gang gezet.

Als je ander gedrag wil kan je `hx-trigger` gebruiken om aan te geven welke gebeurtenis het verzoek zal activeren.

```HTML
<div hx-post="/mouse_entered" hx-trigger="mouseenter">
    [Here Mouse, Mouse!]
</div>
```

Hier wordt een bericht verzonden als je erover heen gaat met je muis. 


Een trigger kan ook een aantal extra modifiers hebben die het gedrag ervan veranderen. Als je bijvoorbeeld wilt dat een verzoek slechts één keer plaatsvindt, kun je de oncevolgende modifier voor de trigger gebruiken:

```HTML
<div hx-post="/mouse_entered" hx-trigger="mouseenter once">
    [Here Mouse, Mouse!]
</div>
```

Andere modifiers zijn: 

- `changed`: Verstuur alleen een verzoek als de waarde van het element is gewijzigd.
- `delay:<time interval>` : Wacht de opgegeven tijd (bijv. 1s) voordat je het verzoek verstuurt. Als de gebeurtenis zich opnieuw voordoet, wordt de aftelling gereset.
- `throttle:<time interval> `:  Wacht de opgegeven tijd (bijv. 1s) voordat het verzoek wordt verzonden. In tegenstelling `delay` tot wanneer een nieuwe gebeurtenis plaatsvindt voordat de tijdslimiet is bereikt, wordt die gebeurtenis genegeerd, waardoor het verzoek aan het einde van de tijdsperiode wordt geactiveerd.
- `from:<CSS Selector>` : Luister naar de gebeurtenis op een ander element. Dit kan bijvoorbeeld gebruikt worden voor sneltoetsen. Houd er rekening mee dat deze CSS-selector niet opnieuw wordt geëvalueerd als de pagina verandert.

**Voorbeeld**
```HTML
<input type="text" name="q"
    hx-get="/trigger_delay"
    hx-trigger="keyup changed delay:500ms"
    hx-target="#search-results"
    placeholder="Search...">
<div id="search-results"></div>
```
Deze invoer zal 500 milliseconden na een toetsaanslag een verzoek versturen als de invoer is gewijzigd en de resultaten invoegen in het veld `div` met de opgegeven `id` search-results.

In het attribuut `hx-trigger` kunnen meerdere triggers worden opgegeven , gescheiden door komma's.

Je kan ook triggerfilters toepassen door vierkante haken achter de gebeurtenisnaam te plaatsen, waartussen een JavaScript-expressie wordt geplaatst die wordt geëvalueerd. Als de expressie waar is true, wordt de gebeurtenis geactiveerd; anders niet.

```HTML
<div hx-get="/clicked" hx-trigger="click[ctrlKey]">
    Control Click Me
</div>
```
Wordt alleen geactiveerd bij een Control-klik op het element.

speciale gebeurtenissen: 
- `load`: wordt eenmaal geactiveerd wanneer het element voor het eerst wordt geladen
- `revealed`: wordt eenmaal geactiveerd wanneer een element voor het eerst in het zichtbare gedeelte van het scherm verschijnt.
- `intersect`: wordt eenmaal geactiveerd wanneer een element voor het eerst het zichtbare gedeelte van het scherm raakt. Dit ondersteunt twee extra opties:
     - `root:<selector>`:  een CSS-selector van het hoofdelement voor intersectie
     - `threshold:<float>`: een drijvende-komma getal tussen 0,0 en 1,0, dat aangeeft bij welke mate van overlapping de gebeurtenis moet worden geactiveerd.

Als je wilt dat een element de opgegeven URL controleert in plaats van te wachten op een gebeurtenis, kun je de `every` volgende syntax gebruiken met het `hx-trigger` attribuut:

```HTML
<div hx-get="/news" hx-trigger="every 2s"></div>
```
Elke 2 seconden wordt een GET-verzoek naar /news verzonden en het antwoord in de div geladen.

`load` trigger met een vertraging specificeert en zichzelf vervangt door het antwoord:

```HTML
<div hx-get="/messages"
    hx-trigger="load delay:1s"
    hx-swap="outerHTML">
</div>
```

Als het /messageseindpunt steeds een op deze manier opgemaakte div retourneert, zal het elke seconde de URL blijven "opvragen".

Load polling kan nuttig zijn in situaties waarin een polling een eindpunt heeft, bijvoorbeeld wanneer je een voortgangsbalk aan de gebruiker toont.

