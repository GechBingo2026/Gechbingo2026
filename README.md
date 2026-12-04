
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GechBingo</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #101827;
  color: white;
  text-align: center;
  padding: 15px;
}
h1 { color: #ffd700; }
.card {
  max-width: 420px;
  margin: auto;
  background: #1e293b;
  padding: 15px;
  border-radius: 15px;
}
table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 5px;
}
th {
  background: #f59e0b;
  color: #111827;
  padding: 12px 0;
  font-size: 22px;
}
td {
  background: #334155;
  padding: 13px 0;
  border-radius: 8px;
  font-size: 20px;
  font-weight: bold;
}
td.marked { background: #16a34a; }
button {
  background: #f59e0b;
  color: #111827;
  border: none;
  padding: 12px 18px;
  margin: 7px;
  border-radius: 8px;
  font-weight: bold;
  font-size: 16px;
}
#called { font-size: 25px; color: #facc15; }
</style>
</head>
<body>
<h1>🎱 GECHBINGO</h1>
<div class="card">
  <h2>BINGO CARD</h2>
  <table>
    <thead><tr>
      <th>B</th><th>I</th><th>N</th><th>G</th><th>O</th>
    </tr></thead>
    <tbody id="board"></tbody>
  </table>
  <h3>Called Number</h3>
  <div id="called">Ready!</div>
  <button onclick="callNumber()">CALL NUMBER</button>
  <button onclick="newCard()">NEW CARD</button>
  <h3 id="status">Good Luck!</h3>
</div>
<script>
let numbers = [];
let called = [];
let card = [];

function newCard() {
  numbers = [];
  called = [];
  card = [];
  const ranges = [[1,15],[16,30],[31,45],[46,60],[61,75]];
  for (let c = 0; c < 5; c++) {
    let pool = [];
    for (let n = ranges[c][0]; n <= ranges[c][1]; n++) pool.push(n);
    pool.sort(() => Math.random() - 0.5);
    card.push(pool.slice(0,5));
  }
  card[2][2] = "FREE";
  for (let c = 0; c < 5; c++) {
    for (let r = 0; r < 5; r++) {
      if (card[c][r] !== "FREE") numbers.push(card[c][r]);
    }
  }
  render();
  document.getElementById("called").textContent = "Ready!";
  document.getElementById("status").textContent = "Good Luck!";
}

function render() {
  let html = "";
  for (let r = 0; r < 5; r++) {
    html += "<tr>";
    for (let c = 0; c < 5; c++) {
      let value = card[c][r];
      let active = value === "FREE" || called.includes(value);
      html += `<td class="${active ? "marked" : ""}" onclick="markCell(${r},${c})">${value}</td>`;
    }
    html += "</tr>";
  }
  document.getElementById("board").innerHTML = html;
}

function callNumber() {
  if (numbers.length === 0) {
    document.getElementById("status").textContent = "All numbers called!";
    return;
  }
  let index = Math.floor(Math.random() * numbers.length);
  let number = numbers.splice(index, 1)[0];
  called.push(number);
  let letter = number <= 15 ? "B" : number <= 30 ? "I" : number <= 45 ? "N" : number <= 60 ? "G" : "O";
  document.getElementById("called").textContent = letter + " - " + number;
  render();
  checkWin();
}

function markCell(r,c) {
  let value = card[c][r];
  if (value === "FREE") return;
  if (called.includes(value)) return;
  document.getElementById("status").textContent = "Wait for the called number!";
}

function checkWin() {
  let won = false;
  for (let r = 0; r < 5; r++) {
    if ([0,1,2,3,4].every(c => card[c][r] === "FREE" || called.includes(card[c][r]))) won = true;
  }
  for (let c = 0; c < 5; c++) {
    if ([0,1,2,3,4].every(r => card[c][r] === "FREE" || called.includes(card[c][r]))) won = true;
  }
  if ([0,1,2,3,4].every(i => card[i][i] === "FREE" || called.includes(card[i][i]))) won = true;
  if ([0,1,2,3,4].every(i => card[4-i][i] === "FREE" || called.includes(card[4-i][i]))) won = true;
  if (won) document.getElementById("status").textContent = "🎉 BINGO! YOU WIN! 🎉";
}

newCard();
</script>
</body>
</html>
