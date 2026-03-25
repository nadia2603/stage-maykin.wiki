<img src="https://github.com/user-attachments/assets/4f03c699-c4fa-462a-a9d6-b4ffcc89b9b2" alt="" height="600" width="500">
<img src="https://github.com/user-attachments/assets/8d9ec940-cb27-40b2-ba58-705dfba858fd" alt="" height="600" width="500">

Een voorbeeld in [Codepen](https://codepen.io/nadia2603/pen/YPGENWx) hoe je BEM kan gebruiken. 

Voorbeeld met BEM: <br>
- Block = intro 
- Element = title 
- Modifier = spotlight

SCSS <br>

```scss
.intro {
  background: yellow;
  padding: 1em;

  &__title {
    font-weight: 500;
    color: purple;

    &--spotlight {
      color: red;
      font-weight: 700;
    }
  }
}
```

CSS <br>

```scss
.intro {
  background: yellow;
  padding: 1em;
}

.intro__title {
  font-weight: 500;
  color: purple;
}

.intro__title--spotlight {
  color: pink;
  font-weight: 700;
}
``` 
