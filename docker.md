### Opstarten 

`./bin/stack.sh up` <br>
eventueel met `--logs` erachter <br>
Als je deze gebruikt en je wilt een verandering zien dan moet je `./bin/stack.sh up` doen om de aanpassing te zien.

Of <br>
`bin/stack.sh up --localhost` <br>
Als je deze gebruikt doe het dan samen met npm run watch 

### Afsluiten 
eerst `CTRL+C` <br>
daarna `./bin/stack.sh down`

### Harde reset 
`./bin/stack.sh down -v`  


### Inloggen local host
`testuser` / `testuser` voor een BSN gebruiker (bsn 111222333) <br> 
`admin`/`admin` om bij de admin te kunnen <br>
`eherkenning-rechtpersoon` / `eherkenning-rechtpersoon` (kvk 68750110) <br>
`eherkenning-verstiging` / `eherkenning-verstiging` (kvk 68750110)



### Om van `./bin/stack.sh up--localhost` naar `./bin/stack.sh up` te gaan en andersom 
1. `bin/stack.sh down`
2. `python src/manage.py collectstatic`
3. `./bin/stack.sh reset-config --localhost` of `./bin/stack.sh reset-config`
4. `./bin/stack.sh up --localhost` of `./bin/stack.sh up`
