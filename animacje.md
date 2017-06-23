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
