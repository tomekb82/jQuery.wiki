- przyklad

```
function getNumber(timeout){
var dfd = $.Deferred();

setTimeout(function(){
var number = prompt("Podaj liczbe");

if(number){
  dfd.resolve(number);
}else{
  dfd.reject();
}

}, timeout);

return dfd;
}

$(document).ready(function(){
getNumber(3000). done(function(number){
   console.log("Podales numer:" + number);
}).fail(function(){
   console.log("Nie podales numeru");
});

});

```

lub z then(sukces,blad,progress):

```
var dfd= getNumber(3000);
dfd.then(fn1,fn2,fn3);

```

- obiekt deferred ma 2 metody: done(), fail()

- always() - metoda ktora zawsze sie wykona

- resolve() - jeżeli wszystko poszło ok

```
dfd.resolve
```

- reject() - kiedy coś poszło nie tak

```
dfd.reject
```

- notify() - pozwala śledzic progress ( funkcji progress())


- UWAGA: jezeli raz odrzucilismy obiekt deferred (dfd.reject()), to pozniej juz resolve() na nim nie zadziala

- mozemy zamiast obiektu deferred zwracac promise: dfd.promise() - mamy wtedy pewnosc ze poznij nkt nie wykon resolve() lub reject() bo zwroci tedy blad

