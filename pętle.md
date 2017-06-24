
### each()

links.each(function(i, elem){

var that = $(elem);

that.find().attr();

});

$.each(objects, function(i, obj){

});

### map

links.map(function(i, elem){

var href = $(elem).attr("href");

if(href !=="#"){

return href;

}

});

- filtrowanie wartosci z zbiorach kolekcji

$.map(kolekcja, function(val, i){...});


### grep

- wyszukiwanie wartosci z tabeli

$.grep(kolekcja, function(val i){...});


- zwracamy wartosc boolean : true/false (zamiast wartosci jak w map())


