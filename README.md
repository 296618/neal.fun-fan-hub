<!DOCTYPE html>
<html>
<head>
<title>Crazy Game Lab</title>

<style>
body{
font-family:Arial;
background:#0f172a;
color:white;
text-align:center;
}

h1{
font-size:45px;
}

.menu{
margin:20px;
}

button{
padding:12px 25px;
margin:10px;
font-size:16px;
border:none;
border-radius:8px;
background:#22c55e;
color:white;
cursor:pointer;
}

.game{
display:none;
margin-top:30px;
}

.item{
background:#1e293b;
padding:10px;
margin:8px;
border-radius:8px;
}
</style>
</head>

<body>

<h1>🧪 Crazy Game Lab</h1>

<div class="menu">
<button onclick="show('money')">Spend a Trillionaire's Money</button>
<button onclick="show('elements')">Element Lab</button>
</div>

<!-- MONEY GAME -->

<div id="money" class="game">
<h2>💰 Spend a Trillionaire's Money</h2>

<p>Money Left: $<span id="moneyLeft">1000000000000</span></p>

<div class="item">
Private Island ($50,000,000)
<button onclick="buy(50000000)">Buy</button>
</div>

<div class="item">
Rocket Launch ($100,000,000)
<button onclick="buy(100000000)">Buy</button>
</div>

<div class="item">
Robot Army ($10,000,000)
<button onclick="buy(10000000)">Buy</button>
</div>

</div>

<!-- ELEMENT GAME -->

<div id="elements" class="game">
<h2>🌎 Element Lab</h2>

<p>Combine elements to discover new ones!</p>

<select id="e1">
<option>Water</option>
<option>Fire</option>
<option>Earth</option>
<option>Air</option>
</select>

<select id="e2">
<option>Water</option>
<option>Fire</option>
<option>Earth</option>
<option>Air</option>
</select>

<button onclick="combine()">Combine</button>

<p id="result"></p>

</div>

<script>

function show(id){
document.querySelectorAll(".game").forEach(g=>g.style.display="none");
document.getElementById(id).style.display="block";
}

let money = 1000000000000;

function buy(cost){
if(money>=cost){
money -= cost;
document.getElementById("moneyLeft").innerText = money;
}
}

function combine(){

let a = document.getElementById("e1").value
let b = document.getElementById("e2").value

let r="Nothing happened"

if((a=="Water"&&b=="Fire")||(a=="Fire"&&b=="Water"))
r="Steam ☁️"

if((a=="Earth"&&b=="Water")||(a=="Water"&&b=="Earth"))
r="Plant 🌱"

if((a=="Air"&&b=="Fire")||(a=="Fire"&&b=="Air"))
r="Energy ⚡"

document.getElementById("result").innerText=r
}

</script>

</body>
</html>
