

### wysyłanie zapytań

(bez przeładowywania strony)

#### prosty sposób

            $.ajax({
              url: "localhost:3000/ere",
              method: "GET",
              success: function(data,status,jqXHR){
              },
              error:function(jqXHR, status, errorTrown){
              },
              complete:function(jqXHR,status){
              }
              }
            });

- typ danych 
              dataType: "text"

- dane do wysłania (np.przez POST)

              data: {
              }

              context:button

#### metoda skrótowa

- get
              $.get("", function(data){
              
              })

- getJSON
              $.getJSON("", function(data){
              
              })

- getScript- asynchroniczne pobierani skrytpów i wstawianie ich na stronie

              $.getScript("script.js", function(data){
              
              })

- submit formularza

              form.on("submit", function(e){
              e.preventDefault();
              var data = form.serialize();
              $.post(form.attr("action"), data, function(data){
              ...
              });
              });
              

#### JSONP

- wysyłanie jsonp przechodzi problem cross-domain(Access-Control-Allow-Origin)

            $.ajax({
            ...
            dataType: "jsonp",
            ...
            });

### globalna konfiguracja

- wtedy w konkretnych wywołaniach nie trzeba ustawiac pewnych parametrow

            $.ajaxSetup({
             url: "",
             cache: false,
            });

- uwaga inne polecenia dziedziczą ustawienia globalne (get, getJSON itp.)

- zdarzenia: 

ajaxComplete
ajaxError
ajaxSend
ajaxStart
ajaxStop
ajaxSuccess

- odpali sie gdy uruchomimy zadanie ajax - mozemy np. dodac preloader

            $(document).ajaxStart(function(event, jqXHR, options){
               var preloader = $("$preloader");

                if(!preloader.length){
                   preloader = $("<div></div", {
                        "id": "preloader",
                        "class": "preloader"
                   }).appendTo("body");
                }

                $("#preloader"),fadeIn(500);
            });

            $(document).ajaxComplete(function(event, jqXHR, options){
               $("#preloader"),fadeOut(500);
             });

