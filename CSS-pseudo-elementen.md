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










