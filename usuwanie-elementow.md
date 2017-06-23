- metoda remove() - usuwa elementy z drzewa DOM, ale zwraca uchwyt do usuwanych obiektów,
które jezeli chcemy mozemy przywrocic (np. na zdarzeniu klikniecia guzika), usuwa zdarzenia

        var ul  = $(".mojaKlasa ul).remove(); // użyj detach() jezeli chcesz zachowac ciaglosc zdarzen

        $("#button").on("click", function(){
        ul.appendTo(.mojaKlasa);
        });

- detach() - usuwa element ze strony ale nie usuwa jego zdarzen

- empty() - czyszczenie wartosci elementow, np. usuwanie elementow listy

        $("ul").empty()




