// TODO: fajny przyklad ze zmiana kolorow oraz plugin to COOKIES

- rozszerzamy prototyp jquery

- z pluginów zawsze zwracamy this

```
$.fn.nazwa_pluginu = function(){


 return this;
};
```

- extend() - jeżeli chcemy to obiektu dodać właściwości innego obiektu

```
var options = $.extend(defaults, userOptions);
```

- wlasciwosci domyslne mozna zdefiniowac nastepujacao i latwo zmieniac w kodzie js

```
$.fn.nazwa_pluginu.defaults = {
shortColor: red;

};
```
- czesto wartosci domyslne definiujemy jak atrybuty w html: data-short-color="red"

