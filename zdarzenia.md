
- zdarzenie load() - odpala się po załadowaniu wszystkich elementów, 

$(window).load(function(){

});

- manipulacja DOM - przez document.ready

- jeżeli chcemy sprawdzc/manipulowac rozmiarami div'ów - przez document.load kiedy załadujemy wszystko



### przypisywanie zdarzen

- przykład

1 sposob

            $("li").click(function(){
            });

2 sposob

            $("#button").bind("click", function(){
            });

3 sposob - zalecana, pozwala na większą kontrole, pozwala przypisywac wiele zdarzen

            $("#button").on("dblclick contextmenu", function(){
            });

            $("#button").on({
            "dblclick": function(){
                 alert("Dwuklik");
            },
            "contextmenu": function(){
                 alert("Prawy przycisk");
            }
            });

            powyzsze można krócej - "chaining"

            $("#button").on("click", fn).on("dblclick", fn2);

- tylko jedno wywołanie zdarznia

            $("#button").one("click", fn)'


### usuwanie przypisanych zdarzeń

            $("#button").bind("click", function(){
            $(this).unbind("click");
            });

            $("#button").on("click", function(){
            $(this).off("click");
            });

### delegacja zdarzen

- ul musi istnieć na stronie, dodajemy dynamicznie tylko li

            ul.delegate("li", "click", function(){
             
            });

            ul.undelegate("click");

równoważne poniższemu

            ul.on("click", "li", function(){
             
            });

            ul.off("click", "**") - usunie tylko delegowane zdarzenia, zwyklych nie usunie

          
### ręczne wywołanie zdarzeń

- trigger()

            $("#button").on("click", function(){
            link.trigger("click");
            });

- 