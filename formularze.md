- wyszukiwanie elementów

            var form - $(".contact-form");

            var fields = form.find("input:not(:submit), select, textarea);

- sprawdzenie poprawnosci pola: val()

            fields.on("blur", function(){

            var field = $(this);

            if($.trim(field.val())===""){
            field.addClass("form-field--invalid");
            }else{
            field.removeClass("form-field--invalid");
            }
            });

lub krócej:

            field.toggleClass("form-field--invalid", $.trim(field.val())==="");

- przypisywanie wartości - przycinanie znaków


            fields.filter("textarea").on("change", function(){
            var textarea=$(this);
            if(textarea.val().length > 50){
            textarea.val(textarea.val().slice(0,50));
            }
            });


- przypisanie zdarzenia wyslania formularza


            form.on("submit", function(e){
            var hasErrors=false;
            fields.each(fucntion(i,elem){
            var field = $(elem), 
              empty=$.trim(field.val())==="";

            field.toggleClass("form-field--invalid", empty);

            if(empty){
            hasErrors = true;
            }
            });

            if(!hasErrors){
            form.submit();
            }else{
            e.preventDefaut();

            }

            });

### serializacja pól formularza

            var serialized = form.serialize();

            var serialized = form.serializeArray();// tabela z obiektami(name,value)


