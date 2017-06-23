- metoda find() - wyszukuje elementy

var mojaKlasa= $(".mojaKlasa");

var links = mojaKlasa.find("a)

- metoda filter() - filtruje po ustalonym zbiorze

var extLinks = links.filter("[href^='http']");

- metode fiilter() mozna uzyc z wykorzystanie funkcji jako parametru

mojaKlasa.find("p").filter(function(i, elem){

return $(elem).text().length > 100;

});

- links.first() - zwroc pierwszy element

- links.eq(2) - zwroc drugi element

- slice() - wycina elementy z listy

- ul.children("li")


- first(), next(), prev(), nextAll(), nextUntil()

- parent(), parents(), parentsUntil(), closest()
