### 1. `::before` — iets vóór een element

Voegt iets toe vóór de inhoud van een element.

```css
p::before {
  content: "👉 ";
}
```
```html
<p>Hallo</p>
```
**Resultaat:** 👉 Hallo

### 2. `::after` — iets na een element

Voegt iets toe ná de inhoud van een element.

```css
p::after {
  content: " ✔";
}
```
```html
<p>Hallo</p>
```
**Resultaat:** Hallo ✔

### 3. `::first-letter` — eerste letter stylen

Styled alleen de eerste letter.

```css
p::first-letter {
  font-style: italic;
}
```
```html
<p>hello world</p>
```
**Resultaat:** **_h_**ello world (zonder de ***)

### 4. `::first-line` — eerste regel stylen

Styled alleen de eerste regel.

```css
p::first-line {
  font-weight: bold;
}
```

### 5. `::selection` — geselecteerde tekst

Wat je met je muis selecteert wordt anders gestyled

```css
p::selection {
  background: yellow;
  color: black;
}
```

### 6. `::placeholder` — (input velden)

Stylet de tekst in inputvelden

```css
input::placeholder {
  color: gray;
}
```


### 7. `::marker` — (lijst bolletjes / nummers)

Stylet de bullets (•) en nummers (1., 2., 3.)

```css
li::marker {
  color: red;
  font-size: 1.2em;
}
```
```html
<ul>
  <li>Item 1</li>
</ul>
```

### 7. `::file-selector-button` — (file input knop)

Stylet de knop van: [ Choose file ]

```css
input::file-selector-button {
  background: blue;
  color: white;
}
```

### 8. `::backdrop` — (modals / popups)

Stylet de popup.

```css
dialog::backdrop {
  background: rgba(0,0,0,0.5);
}
```

### 9. `::cue` — (video subtitles)

Stylet de ondertitels in de video (``<video>`` + captions).

```css
::cue {
  color: yellow;
}
```




