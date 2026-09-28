### merge conflict
<img width="920" height="790" alt=" rebase" src="https://github.com/user-attachments/assets/b55d7e1b-b308-4020-b1b2-dd9287f62cd4" />


### Als je je branch moet updaten
1. `git checkout branch `
2. `tig` 
3. `git fetch (als het niet gelijk is)`
4. `tig`
5. Kijk ook even of alles bij develop goed is
6. `git rebase -i origin/develop`
7. `git show HEAD`
8. `git show origin/branch`
9. `git push --force-with-lease origin HEAD`


### Commit squash 
1. `git rebase -i origin/develop`
2. Vim 
3. i
4. pick naar fixup (f)
5. esc
6. :wq
7. `git push --force-with-lease origin HEAD`