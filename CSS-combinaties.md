### 1. child selector (direct kind) `>`

`>` : 
Selecteert alleen directe kinderen.

```css
div > p {
  color: pink;
}
```
```html
<div>
  <p>Dit is pink</p>   <!-- ja -->
  <section>
    <p>Dit is niet pink</p> <!-- nee -->
  </section>
</div>
```

### 2. adjacent sibling (directe buur) `+`

`+`:
Selecteert het eerste element dat direct ná een ander element komt (zelfde parent).

```css
h1 + p {
  color: green;
}
```
```html
<h1>Titel</h1>
<p>groen</p>  <!-- ja -->
<p>niet groen</p> <!-- nee -->
```

### 3. general sibling (alle volgende broers/zusjes) `~`

`~`:
Selecteert alle volgende siblings, niet alleen de eerste.

```css
h1 ~ p {
  color: purple;
}
```
```html
<h1>Titel</h1>
<p>paars</p>
<p>ook paars</p>
<div></div>
<p>nog steeds paars</p>
```


