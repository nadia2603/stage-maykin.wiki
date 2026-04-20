# SmashingConf Amsterdam 14–15 april 2026 
## Day 1 
### Manual matuzović 
**19.5 things you dienst know abput accessibility in html and css**


Als een sticky/fixed element op je website hebt en je zoomt in dat blijven die vastzitten en gaan dan over je hele scherm staan.<br> Je kan het oplossen met:
- Innerwidth 
- Innerheight 
- Outerwidth 
- Outerheight 

**Aria** 
- Aria-haspopup is voor menu niet voor nav 


**Menu** 
- Should manage focus 
- Similar to a Menu on a desktop application 


**Je kan beter dit gebruiken**
- Aria-expanded
- Popover


**Popover met div**
- role group 
- form logica collection


**Popover met dialog** 
- id is genoeg geen role 
- Popover is goed voor tablet en screenreaders
- Expanded True zit er standaard in 


**Svg**
- Als je svg er meteen in zet dat heeft die een role image 
- Aria-hidden True zetten
- wel laten zien aria label met role of titel niet met role
- Titel en aria-labelledby kan wel 
- Role presentation is content spreekt niet de semantiek uit  
- Img kan je role presentation en aria label zetten maar is beter om een alt te gebruiken 
- Als de heading in de button zet dan word het gewoon tekst maar als je de button in de heading zet dat is de heading een heading  


**Geolocation**
- Styling ervan 
- Lijkt op een button 
- Word-spacing kan niet verder dan 16px
- Opacity werkt niet 
- Background kleur veranderen werkt niet meer kan niet klikken 
- font-size 48px is max anders werkt het niet meer 

**Scaling**
- font-size 30 
- mobile werk anders systeem is groot maar de website niet 
- name = text-scale nu nog voor Chrome canari


**tabs** 
- Je moet de pijltjes gebruiken om te navigeren js
- focusgroup tablet nomary is zonder js 
- role tablist word automatische gezet
<img width="500" height="700" alt="shared image (7)" src="https://github.com/user-attachments/assets/9715b76f-7e9d-43d5-aa77-b13ac1e77ce9" />



**Sfnsp**
- document.activeElement
- Is handig om te debuggen 
- Anctorlink focus verdwijnt niet 
- Werkt niet overal
<img width="500" height="700" alt="shared image (9)" src="https://github.com/user-attachments/assets/7aab6f29-6426-49d4-8726-cd0c0935167f" />


 
Heading is belangrijk voor screenreader <br>
Goed kijken naar design <br>
Apca is niet officieel kijk ook naar andere is voor testen <br> 
Screenreader before content = content for heaven is beter om erbij /Menu te zetten 

<img width="500" height="700" alt="shared image (10)" src="https://github.com/user-attachments/assets/b678fe38-b7df-4b52-8e4e-57984045877d" />


### Nick Dilallo
**Ux writing for ai interfaces**

Ai is Powerful = usable 

**Ai en mensen**
- Ai kan helpen met voorbeelden Writer kan besluiten en kiezen hoeveel er staat 

**Ai interfaces vs Writer context**
- Writer weet meer wat ze nodig hebben op het moment Ai is het lastig om te weten wat je nu nodig heb 
 
**Ai personalized vs Writer personal**
- Persoonlijk is betrouwbaarder 
- Recommended is niet altijd helpful
- Ai is niet beter dat ze je al kennen het is fijn om ook iets nieuws te zien 

**Ai digitale world vs Writer real world**
- Writer kijkt naar wat die ervaart en wat je er over voelt. Ai doet dat niet 

**Ai acting human vs Writer being human**
- Is niet de tekst maar hoe het geschreven is 
- Persoon is persoonlijker helpt meer 
- Ai is makkelijk 

Ai powerful vs Writer thoughtful <br>

**Ai**
- Simple
- Clearing
- Concise 

**Human**
- Honest
- True
- Kind

 
 




## Day 2