
- ukrywanie elementów

        texts.hide()

- pokazywanie elementów

        var text = $(this).next(".accordion__text;")

        var isVisible = text.is(":visible");

        if(!isVisible){
        text.stop().slideDown(300);
        }else{
        text.stop().slideUp(300);
        }

