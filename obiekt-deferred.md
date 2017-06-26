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
   consol.log("Podales numer:" + number);
}).fail(function(){
   console.log("Nie podales numeru");
});

});

```
- obiekt deferred ma 2 metody: done(), fail()

- resolve() - jeżeli wszystko poszło ok

```
dfd.resolve
```

- reject() - kiedy coś poszło nie tak

```
dfd.reject
```

- notify() - pozwala śledzic progress ( funkcji progress())


