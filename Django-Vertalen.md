### {% translate %}
Dit wordt gebruikt om tekst te vertalen. 

`{% translate "Hello world" %}`

- Engels: Hello world 
- Nederlands: Hallo wereld

Je kan ook `{% trans "Hello world" %}` doen dat is hetzelfde. 


### {% blocktranslate %}
Dit wordt ook gebruikt om tekst te vertalen, maar dan met variabelen.

`{% blocktranslate %}Hello {{ name }}{% endblocktranslate %}`

Als je dit zo zet dan kan Django de variabelen ook vertalen.

