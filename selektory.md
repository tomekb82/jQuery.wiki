
- wyszukiwanie atrybutów: '*=" - element ciągu, "~=" - słowo oddzielone spacja,  "^=" - początek ciagu, "$=" - kończy się(rozszerzenia), "!=" - różny od

        $("[title]")
        $("a[href='#']")
        $("button:disabled")

- znajdz wszystkie buttony ("<button>", "<input type='button'>")

        $(":button")


- inne 

        a:containt('txt')
        ul li:eq(1)
        ul li:even
        p:first
        li:has(a)
        :header:parent(.klasa)

- www: api.jquery/category/selectors
