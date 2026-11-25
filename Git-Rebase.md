### merge conflict
<img width="920" height="790" alt=" rebase" src="https://github.com/user-attachments/assets/b55d7e1b-b308-4020-b1b2-dd9287f62cd4" />


### Als je je branch moet updaten
1. `git checkout branch `
2. `tig` 
3. `git fetch (als het niet gelijk is)`
4. `tig`
5. Kijk ook even of alles bij main goed is
6. `git rebase -i origin/main`
7. `git show HEAD`
8. `git show origin/branch`
9. `git push --force-with-lease origin HEAD`


### Commit squash 
1. `git rebase -i origin/main`
2. Vim 
3. i
4. pick naar fixup (f)
5. esc
6. :wq
7. `git push --force-with-lease origin HEAD`


### Needs Backport
1. `git checkout stable/2.4.x` en `git checkout stable/2.5.x`
2. `git checkout -b backport-pull request nummer-titel/beschrijving`
3. `git cherry-pick commits SHA (eigen nummer van commit)` als die het niet doet nadat je rebase heb gedaan moet je in main in de commits de goede SHA zoeken 
4. `git push origin HEAD`
5. `git commit --amend` kan alleen als je maar 1 comment heb anders `git rebase -i origin/stable/2.4.x`, `git rebase -i origin/stable/2.5.x` en dan `pick` veranderen naar `r`
6. bij de commit twee regels eronder `Backport-Of: #pull request zonder de backport`
7. je kan de commit zien door `tig` of `git show HEAD` 
8. `git push --force-with-lease origin HEAD`


### Commit weghalen bij PR
1. `git rebase -i origin/main`
2. Vim
3. bij de commit/commits die je wilt weghalen moet je `pick` veranderen naar `drop`
4. `git push --force-with-lease origin HEAD`


### Volgorde commits wijzigen 
1. shift v (selecteert de regel)
2. x (knipt de regel)
3. hoofdletter P (plank de regel)