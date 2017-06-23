### odczyt stylów

$(this).css("background-color");

window.getComputedStyle(this).backgroundColor;


### przypisywanie stylów

$(this).css("background-color", "red")

- funkcja css przyjmuje 2 parametry: indexk i wartosc

$(this).css("font-size", function(i, value){

});

- powiększenie czcionki w ciekawy sposob

$(this).css("font-size", "+=2");

- mozna podac wiele wlasciwosci


$(this).css({"font-size": 20, "background-color:"green"});


### praca z klasami CSS

- addClass()
- removeClass()
- hasClass() - sprawdzamy czy dana klasa istnieje
- toggleClass()

button.hover({
function(){
$(this).prevAll.andSelf().addClass();
},
function(){
$(this).prevAll.andSelf().removeClass();
}
);

- $(this).sibling().removeClass()

- radios.eq(index).prop("checked", true)

