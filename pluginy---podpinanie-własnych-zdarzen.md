- w pluginie - wywolujemy zdarzenie

```
link.trigger("nazwa_zdarzenia", img);
```

- przy wywołaniu pluginu - podpinamy sie pod zdarzenie i wywolujemy dana akcje

```
obiekt.nazwaPluginu().on("nazwa_zdarzena", function(e, img){
console.log($(img).attr);
}
```

- mozna defniowac w pluginie rozne zdarzenia dodajac triggery bo mozna wtedy wykonac pewne akcje

- przemysl i powstawiaj triggery w pluginach

