
- metoda load(url, callback) - pobiera dane/html z jakiegos innego pliku

delegacja zdarzen na divie, bo linki paginacji nam się zmieniają (są dynamicznie dodawane/usuwane z drzewa DOM i zdarzenia nie dzialaja bez delegacji)

        projects.on("click", "a.pagination__link", function(e)

        e.preventDefault();

        var page = $(this).attr("href");

        projects.load(page + ".projects, .pagination", function(){

        });

        });


- animacja przjscia do gory listy

        projects.load(page + ".projects, .pagination", function(){
           $("html, body").animate({
              scrollTop: projects.offset().top -30
           }, 300);
        });
