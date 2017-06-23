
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

- dodawanie elementu na stronie

        $('body').append(link);