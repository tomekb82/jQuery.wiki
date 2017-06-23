
### tworzenie 

- tworzenie z nawiasami html - wtedy jquery wie ze nie wyszukujemy tylko tworzymy obiekt

        var button = $("<button></button>");

        var button = $("<button class='button' disabled> Kliknij mnie </button>");

        var link = $("<a></a>",
        {
        href: "http:/ddfd",
        text: "Kliknij",
        on:{
          click:function(){
            alert("sdfs");
          }
        }
        );

### dodawanie na stronie

- dodawanie elementu na stronie

        $('body').append(link);

- dodawanie guzika

        var button = $("<button></button>",{
        "text":"wyslij",
        "class": "button"
        });

        $(".rte").append(button);

lub odwrotnie
      
        button.appendTo(".rte");

- dodawanie na poczatku

        $(".rte").prepend(button);
        button.prependTo(".rte");
      
- inne wstawianie przycisku za/przed przyciskiem

       button.insertAfter("#button");
       button.insertBefore("#button");

- dodawanie linii za/przed paragrafem:

       $(".rte p").after("<hr>");
       $(".rte p").before("<hr>");


