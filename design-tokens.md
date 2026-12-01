### Design Tokens
1. Ga naar de design tokens package 
2. Maak een nieuw bestand aan of niet. Ligt eraan wat je moet gaan doen. Als je een nieuw bestand aanmaakt goed kijken waar die moet. 
3. Zet de design tokens erin. 
4. Vul de tokens in.
5. Verhoog de version in de package.json handmatig. 
6. Doe in de terminal `npm install --package-lock-only` om de version in package-lock.json aan te passen.
7. Maak een pull request 


### Open Inwoner   
1. Maakt een .tsx, stories.tsx, spec.tsx, contants.ts en een inde.ts. Er kan ook een .....-factory.ts en een scss bestand erbij komen. 
2. Maakt het component.
3. Doe de styling in de app.scss in de openinwoner-theme class. 
4. Zet de styling in de design tokens repo.
5. Wacht tot dat de pull request van de design tokens gemergd is
6. Als de pull request van de design tokens gemergd is moet je `npm install @‌open-inwoner/design-tokens@version nummer --min-release-age=0` doen als de version omhoog wilt doen en dat binnen 2 dagen. Er zit een tijdsslot op. Anders `npm install`.
7. Maak een git tag aan van het version nummer en zet die erop.
