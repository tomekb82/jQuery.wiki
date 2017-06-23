
        var ul=null;

        var config = {
          "svg": "#svg",
          "png": "#png",
          "jpg": "#jpg"
        };

        logo.on("contextmenu", function(e){
        e.preventDefault();

        ul = ul || createContextMenu(config);
     
        ul.css({display: "", top:e.pageY, left:e.pageX});
        }

        function createContextMenu(config){
          var ul = $("<ul></ul>", {
          "id": "contextmenu",
          "class": "contextmenu",
          "css" : {
             display:none
           },
           on: {
              click: function(e){
                e.stopPropagation();
              }
           }
           });

           $.each(config, function(key, val){
             var li = $("<li></li>,  {
                "class": "contextmemu_item"
             });

             var a = $("<a></a>", {
              "class": "conextmenu_link",
              "text": key,
              "href": val
             });

           li.append(a).appendTo(ul);

           });

           $("body").append(ul);
           return ul;
        }


 - ukrywanie menu, konieczne tez wylaczenie propagacji zdarzen

$(document).on("click", function(e){
   ul.css("display", "none");
}