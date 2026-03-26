### Stappenplan als er een merge conflict is

1. Backup maken !!!!! je zit dan automatische in de backup branch
2. git checkup dev kan ook main zijn ligt eraan waar je de pull request heen mergt
3. git pull
4. Ga terug naar de gewone branch
5. git rebase dev kan ook main zijn ligt eraan waar je de pull request heen mergt
6. git status 
7. Bestand aanpassen je kan alleen de code laten staan en de rest verwijderen. Je kan dan kiezen wat je wilt laten staan. Je kan ook op de standaard dingen klikken. 
```txt
<<<<<<< HEAD
jouw code
=======
andere code
>>>>>>> branch-naam
```
8. git add naam van het bestand -> git add src/samen_leren/scss/components/utils/_typography.scss
9. Alles conflicten opgelost dan git rebase --continue 
10. Vim je zit al in insert modus (i) je hoeft niks aan te passen. Klik op ecs en dan :wq 
11. git push --force-with-lease
12. git brach om te kijken op welke brach je zit
13. git checkout dev kan ook main zijn ligt eraan waar je de pull request heen mergt