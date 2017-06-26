### jquery

- przykład: powiększanie obrazka

- data(); przypisanie do elementu dowolne dane jakie chcemy, możemy zapisywac i odczytywac - jak w zmiennych lokalnych tylko, żę w obiekcie data dowolnego elementu

$(this).data()

$(this).removeData()


### html5

        <img ... data-speed="234" data-size="100%" >

        var speed = parseInt(img.attr["data-speed"]);
        var size = img.attr["data-size"];

lub

        var speed = img.data("speed");
        var size = img.data("size ");

        img.stop().animate({
        width: size,
        opacity: opacity
        },1000);



