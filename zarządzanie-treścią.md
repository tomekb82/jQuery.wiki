- zmiana treści guzika

        var button - $("#button"), text = button.text();
        button.on("click", function(){
          if(button.text() === text){
              button.text("Zamknij");
          } else {
              button.text(text);
          }
        });