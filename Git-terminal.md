**branch** <br>

1. `git checkout develop` <br>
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