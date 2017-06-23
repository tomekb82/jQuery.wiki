- jeżeli już jakieś obiekty istnieją na stronie i my je pobierzemy i wstawimy to automatycznie zmienimy/przeniesiemy je w inne miejsce

        $(.rte).prepend(button);

- klonowanie elementow - obiekt sklonowany nie ma domyślnie sklonowanych zdarzeń

        $(.rte).prepend(button.clone);

aby sklonowac zdarzenia ustawiamy dla clone pierwszy atrybut:

        $(.rte).prepend(button.clone(true));

        $(.rte).prepend(button.clone(true, false)); - nie klonujemy zdarzen dzieci


- zastepowanie elementów na stronie: replaceAll()

        $("<div>Tresc</div>").replaceAll(".mojaKlasa p");

        $(".mojaKlasa p").replaceWith("<div>Tresc</div>");

- zamiana paragrafów na divy: replaceWith()

        $(".mojaKlasa p").replaceWith(function(){
         return "<div>" + $(this).text() + "</div>";  
        });

- zamknięcie paragrafów w divie; wrap()

        $(".mojaKlasa p").wrap("<div></div>");

- umieszczenie w elementach dodatkowych tagów:wrapInner

        $(".mojaKlasa ul li").wrapInner("<strong></strong>");

