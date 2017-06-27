

this.button.on("click", $.proxy(this.saytHello, this));

tożsame z 

this.button.on("click", this.saytHello.bind(this));