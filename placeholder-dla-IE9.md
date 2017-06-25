- implementacja w przegladarkach gdzie normalnie nie działa placeholder

- zmieniamy atrybut placeholder na data-placeholder w html


- klasa css dla placeholdera

        color: #cccccc;

- kod js: zdarzenie focus()

        var form = $(".contact-form"),
           fields = form(find("[data-placeholder]");

       fields.each(function(){
       var fields = $(this),
       placeholder = field.attr("data-placeholder");
       
       field.val(placeholder).addClass("placeholder");

       field.on("focus", function(){
        var val = field.val();
        if(val === placeholder){
       field.val("").removeClass("placeholder");
       }

       field.on("blur", function(){
        var val = field.val();
        if($.trim(val) === ""){
       field.val(plceholder).addClass("placeholder");
       }
       }
       });


- dodawanie zdarzenia czyszczenia

        form.on("submit", function(){
        fields.each(function(){
                var field  = $this,
                placeholder = field.attr("data-placeholder"),
                val = field.val();

                if(val === placeholder){
                        field.val("");
                }
        }
        });


- sprawdzenie wsparcia przegladarki

        if("placeholder" in doument.createElement("input"){
                return;
        }



