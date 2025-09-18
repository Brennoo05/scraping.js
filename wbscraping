let nomesEl = document.querySelectorAll("h2");
let jogadores = [];

for (let i = 0; i < nomesEl.length; i++) {
  let nome = nomesEl[i].innerText.trim();
  if (nome) {
    jogadores.push(nome);
  }
}

jogadores.sort();

console.log("JOGADORES EM ORDEM ALFABÉTICA:");
console.table(jogadores);
