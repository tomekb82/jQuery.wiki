- zmiana treści guzika

        var button - $("#button"), text = button.text();
        button.on("click", function(){
          if(button.text() === text){
              button.text("Zamknij");
          } else {
              button.text(text);
          }
        });

- dodawanie uppercase dla wszystkich wartosci w naglowku

        $(".rte p").text(function(i, oldText){
            return oldText.toUpperCase();
        });


- text() - pobiera połączony tekst wszystkich elementów, nie zawiera elementów html, używamy jezeli chcemy wstawic tylko sam tekst

- html() - pobiera wartosc tylko pierwszego elementu, uzywaj jezeli chcemy wstawic kod html



- uwaga: ZWRACAJ UWAGE GEDZIE DODAJESZ HTML() jezeli chcesz dodawac sam teskt - podatnosc na ataki HTML injection (mozna podlozyc skrypt hakerski)


- 'pokaz zawartosc'

        <div id="opendiv" href="#openToDov">
        <div id="openToDov" style="display:none;">

        $("#opendiv").on("click", function(e){
        e.preventDefault();

        var divId = $(this).attr("href");
        $(divId).css("display", "");
        });

- dodawanie atrybutu title pod obrazek:

        $(".mojaKlasa a:has('img')").attr("title", "Powiększ obrazek");

       $("img").on("click", function(){
       $(this).attr({
       width: "200",
       height: "300"
       });
       });

- sprawdzenie czy dany element ma atrybut:

       if($(this).is("[width]")){}

