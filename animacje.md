- ukrywanie bez animacji: content.show(200), content.hide("slow")

- slideDown()

        if(hidden.is(":hidden"){
        hidden.slideDown(500);
        }else{
        hidden.slideUp(500);
        }

to samo jako
      
        hidden.slideToggle();

- fadeIn(), fadeOut()/ fadeToggle() - zmiana przezroczystosci

- fadeTo


- animate()


img.animate({
"width" : "100%", // "toggle", "+=100"
"opacity":1
}, 500);


### funkcje zwrotne,callbacki

- pozwalaja na poczekania az animacja się wykona
fadeOut(1000, function(){});


### kolejkowanie animacji

- stop() - nie czekamy az animacja sie skonczy tylko od razu zmieniamy

        var p = $().hide();

        $("#start").on("click", function(){

        if(p.is(":hidden"){
        p.stop().slideDown(1000);
        }
        else{
        p.stop().slideUp(1000);
        }
        }

- stop(true) - wyczysc kolejke animacji

- finish() - wyczysc kolejke animacji ale przeskocz do koncowej wartosci

- clearQueue()- poczeka na dokonczenie animacji i czysci kolejke


### easing animacji

- 2 rodzaje: swing(domylsny), linear

        #("img").animate({
        width: "100%",
        opacity: 1
        }, 200, "linear", functio(){}
        });

- mozna korzystac dla : show, hide, toggle,fadeIn/fadeOut, slideDown/slidep, slideToggle

- www: jquery.easing.js - pobieramy plugin i można stosować inne rodzaje easingow


### animacje z css3

- www: pobieramy jquery.transit.js - dużo bardziej płynne animacji niż przy animate()

wartosci left nie sa dodawane po kawalku tylko tranzycja jest plynnie dodawana przez css3

       $("img").transition({
       x: "400px",
       opacity: 1
       }, 100);
