
<!DOCTYPE html>
<html lang="am">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GechBingo</title>
<style>
body {
  font-family: Arial, sans-serif;
  background: #101b35;
  color: white;
  text-align: center;
  padding: 20px;
}
.box {
  max-width: 420px;
  margin: auto;
  background: #20345c;
  padding: 20px;
  border-radius: 15px;
}
input, button {
  padding: 13px;
  margin: 8px;
  border-radius: 8px;
  border: none;
  font-size: 17px;
}
button {
  background: #f5b82e;
  font-weight: bold;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}
th, td {
  border: 2px solid white;
  padding: 13px 5px;
  font-size: 20px;
}
th { background: #087e8b; }
</style>
</head>
<body>
<div class="box">
<h1>🎉 GechBingo 🎉</h1>

<div id="register">
<h2>ተጫዋች መመዝገቢያ</h2>
<input id="playerName" placeholder="ስምህን አስገባ">
<br>
<button onclick="register()">ተመዝገብ</button>
</div>

<div id="game" style="display:none">
<h2 id="welcome"></h2>
<h3>የእርስዎ Bingo ካርድ</h3>
<table>
<thead><tr>
<th>B</th><th>I</th><th>N</th><th>G</th><th>O</th>
</tr></thead>
<tbody id="card"></tbody>
</table>
<h2 id="called">የተጠራ ቁጥር: -</h2>
<button onclick="callNumber()">ቁጥር ጥራ</button>
<button onclick="newCard()">አዲስ ካርድ</button>
</div>
</div>

<script>
let calledNumbers = [];

function register() {
  let name = document.getElementById("playerName").value.trim();
  if (!name) {
    alert("እባክህ ስምህን አስገባ");
    return;
  }
  document.getElementById("register").style.display = "none";
  document.getElementById("game").style.display = "block";
  document.getElementById("welcome").innerText = "እንኳን ደህና መጣህ " + name;
  newCard();
}

function newCard() {
  let columns = [
    [1,15], [16,30], [31,45], [46,60], [61,75]
  ];
  let rows = [];
  for (let r=0; r<5; r++) {
    let row = "<tr>";
    for (let c=0; c<5; c++) {
      if (r===2 && c===2) {
        row += "<td>FREE</td>";
      } else {
        let min = columns[c][0];
        let max = columns[c][1];
        let n = Math.floor(Math.random()*(max-min+1))+min;
        row += "<td>"+n+"</td>";
      }
    }
    row += "</tr>";
    rows.push(row);
  }
  document.getElementById("card").innerHTML = rows.join("");
  calledNumbers = [];
  document.getElementById("called").innerText = "የተጠራ ቁጥር: -";
}

function callNumber() {
  if (calledNumbers.length >= 75) {
    alert("ሁሉም ቁጥሮች ተጠርተዋል");
    return;
  }
  let n;
  do {
    n = Math.floor(Math.random()*75)+1;
  } while (calledNumbers.includes(n));
  calledNumbers.push(n);
  let letter = n<=15?"B":n<=30?"I":n<=45?"N":n<=60?"G":"O";
  document.getElementById("called").innerText =
    "የተጠራ ቁጥር: "+letter+"-"+n;
}
</script>
</body>
</html>
