**branch** <br>

1. `git checkout main` <br>
2. `git checkout -b ticketnummer-beschrijving` <br>
3. tussendoor `uv pip install -r requirements/dev.txt` om bij te blijven
4. `source env/bin/activate` om in de env te komen

**commit** <br>

3. `git status ` <br>
4. `git add .` <br>
5. `git status` <br>
6. `pre-commit run -a`
7. `git commit -m "beschrijving"`
8. `git status ` <br>
9. `git push` <br>
10. als dit nodig is `git push --set-upstream origin je branch` (staat er ook bij in de terminal)<br>
11. wachtwoord  <br>
12. link voor pull request anders naar github pull request <br>
13. issue linken aan pull request <br>
14. pull request op draft zetten <br>
15. nog niemand als reviewer zetten pas als de checks goed zijn <br>
16. pull request uit draft halen



***


Om bij te blijven met de commits en je zit op een branch waar de commits niet goed staan met wat er op github staat en local op je laptop dan moet je eerst `git pull` en als dat niet werkt `git reset --hard origin/brach naam`


***


Als je per ongeluk iets heb gecommit wat niet moest en je heb nog verder niks in dat bestand veranderd.
1. Zorg dat je lokaal in op de branch zit waar je de commit heb gemaakt
2. `git checkout origin/main -- src/open_inwoner/path van het bestand`
3. `git add .`
4. `git commit --amend --no-edit`
5. `git push --force-with-lease origin HEAD`



***

Om migrations op te halen:`python manage.py migrate` of `python src/manage.py migrate`


***


Om te zien of de test/code goed is kan je `npm run test:vitest` doen. Zo zie je of de tests slagen of falen. Als er een test faalt laat die zien welke het is. 


***

Om op de open inwoner test server anders in te loggen dan maykin. 
- https://developers.kvk.nl/documentation/testing#testdata

Om in te loggen met rechtspersoon/vestiging 


***

Als een package te nieuw is door `min-release-age=2`

**Voorbeeld 1 van de 2 doen allebei hetzelfde**
- `npm install @‌open-inwoner/design-tokens@0.0.34 --min-release-age=0`
- `npm_config_min_release_age=0 npm install @‌open-inwoner/design-tokens@0.0.34` 


***

Als ik achter loop met een branch op mijn laptop als het de main is <br>
`git reset --hard origin/main`


***

Na een git pull of branchwissel waarin frontend-bestanden zijn veranderd
- `npm ci` 
- `npm run build`


***

towncrier - https://github.com/maykinmedia/open-inwoner/blob/main/CONTRIBUTING.md#updating-the-changelog <br>
Dit moet als je een PR wil maken. Dit is voor documentatie. 


***

Als ik een commit heb gemaakt en dan git push doe en ik krijg deze error:
```bash
To github.com:account/repo.git
 ! [rejected]            Branch -> branch (non-fast-forward)
error: failed to push some refs to 'github.com:maykinmedia/open-inwoner.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

Dan moet je goed kijken of niemand iets heeft veranderd als niemand iets heeft veranderd dan kan je `git push --force origin HEAD` doen



***


Versie verhogen design tokens package
1. verander handmatig in de package.json de version
2. doe in de terminal `npm install --package-lock-only` dan veranderd de version in de package-lock.json

