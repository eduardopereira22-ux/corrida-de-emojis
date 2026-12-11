# corrida-de-emojis

let xJogador = [0, 0, 0, 0];
let yJogador = [75, 150, 225, 300];

let jogador = ["😎", "❤️", "👽", "🚗"];
let teclas = ["a", "s", "d", "f"];

let quantidade = jogador.length;

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background("rgb(238, 178, 178)");

  desenhaJogadores();
  desenhaLinhaDeChegada();
  verificaVencedor();
}

function desenhaJogadores() {
  for (let i = 0; i < quantidade; i++) {
    textSize(40);
    text(jogador[i], xJogador[i], yJogador[i]);
  }
}

function desenhaLinhaDeChegada() {
  fill("black");
  rect(350, 0, 10, 400);
  fill("white");

  for (let y = 0; y < 400; y += 20) {
    rect(350, y, 10, 10);
  }
}

function verificaVencedor() {
  for (let i = 0; i < quantidade; i++) {
    if (xJogador[i] > 350) {
      textSize(30);
      text(jogador[i] + " venceu!", 50, 200);
      noLoop();
    }
  }
}

function keyReleased() {
  for (let i = 0; i < quantidade; i++) {
    if (key == teclas[i]) {
      xJogador[i] += random(20);
    }
  }
}
