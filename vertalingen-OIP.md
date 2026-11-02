1. navigeer in terminal tot in de src directory $ `cd src/`
2. run dan: $ `python manage.py makemessages -l nl`
> Dan krijg je een bijgewerkte django.po bestand in conf/locale/... met nieuwe regelnummers en nieuwe vertalingen waarvan een deel door Django 'geraden' wordt,
> die moeten allemaal gecontroleerd en verbeterd of toegevoegd worden.
> Dus als er een delta/diff is met lege quotes dan moet daar een nieuwe vertaling bij, maar meestal probeert Django te raden wat er in moet (=meestal fout!!).
3. Alles wat geraden is krijgt een 'fuzzy' tag - die 'fuzzy' tags moeten allemaal verwijderd worden uit het bestand; meestal staat er dan onderaan het vernieuwde .po bestand  nog een hele rij met uitgecommented fuzzy tags die ook helemaal verwijderd moeten worden BEHALVE de allereerste fuzzy op regel 5.
4. als alles helemaal gecontroleerd en verbeterd is, dan kun je runnen: $ python manage.py compilemessages
dit compileert al je nieuwe vertalingen naar een .mo bestand dat je dus ook eleke keer zelf opnieuw moet genereren.
5. daarna moet je Ruff (prettier) nog draaien, of je pre-commit hook.
6. dan beide bestanden (.po, .mo) in een translation commit pushen
7. Soms moet je dan nog tests herschrijven omdat die engels/nederlands verwachten. In iedergeval alles dat 'front facing' is, moet in het Nederlands. Code-jargon vertalen we niet. En Tests die op zichzelf staan die niet aan de gebruiker getoond worden, vertalen we ook niet naar NL.
Github ci zal de tests laten falen als het ergens Engels ziet staan in plaats van Nederlands, dus soms moet je front-end code en soms back-end models veranderen en vertalen = dus soms moet je zelfs een migration maken  om de juiste vertalingen te maken.
Voorbeeld: https://github.com/maykinmedia/open-inwoner/pull/1693/changes
8. rebasen: Je moet ook altijd na lange tijd weer even rebasen naar de Develop branch want het kan zijn dat ondertussen andere collega's code hebben veranderd die de regelnummers ook hebben veranderd. Vertalingen werken dan niet meer. In het .po bestand kun je doorklikken naar de source code om beter te zien waar de tekst over gaat zodat je een betere vertaling kunt maken.


***


om vertalingen goed te doen zul je dus altijd goed werkende migrations moeten runnen (python src/manage.py migrate vanuit de root) anders kloppen de verwijzingen naar linenumers niet meer. En dus ook steeds kijken of je alle packages uit requirements/dev.txt correct hebt geïnstalleerd (op de Mac moet je pinned versions of de github versions tussen quotes zetten om ze juist te kunnen installeren,
zoals bijvoorbeeld de gepinned versie van de Admin fixture: pip install --force-reinstall --no-deps "django-admin-index @ git+https://github.com/maykinmedia/django-admin-index@6e30ce22b02fd2691d44559d8a740ed8faf6297b"