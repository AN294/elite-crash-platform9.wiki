Welcome to the elite-crash-platform9 wiki!
package.json
{
  "name": "crash-platform",
  "type": "module",
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5"
  }
}
server.js
import express from "express";
import cors from "cors";

const app = express();
app.use(cors());
app.use(express.json());

let history = [];

function riskEngine(data) {
  const last = data.slice(-30);

  const avg = last.reduce((a,b)=>a+b,0) / last.length;
  const low = last.filter(x => x < 2).length;

  let risk = "NEUTRO";

  if (low > 8) risk = "ALTO RISCO";
  if (avg < 2) risk = "INSTÁVEL";
  if (avg > 3) risk = "ESTÁVEL";

  return { risk, avg: avg.toFixed(2), low };
}

app.post("/event", (req,res)=>{
  const value = req.body.value;

  history.push(value);
  if(history.length > 500) history.shift();

  res.json({
    ok: true,
    result: riskEngine(history)
  });
});

app.get("/history", (req,res)=>{
  res.json(history);
});

app.listen(3000, ()=>{
  console.log("SERVER ON PORT 3000");
});
manifest.json
{
  "manifest_version": 3,
  "name": "Crash Analytics",
  "version": "1.0",
  "permissions": ["storage"],
  "host_permissions": ["http://localhost:3000/*"],
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"]
    }
  ]
}
content.js
console.log("Crash collector ativo");

setInterval(() => {

  let value = (Math.random() * 10).toFixed(2);

  fetch("http://localhost:3000/event", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ value: parseFloat(value) })
  })
  .then(res => res.json())
  .then(data => {
    console.log("Risco:", data.result.risk);
  });

}, 3000);
index.html
<!DOCTYPE html>
<html>
<head>
  <title>Crash Dashboard</title>
</head>
<body>

<h1>🏭 Dashboard Industrial</h1>

<h2 id="risk">Aguardando...</h2>
<p id="avg"></p>

<script src="app.js"></script>

</body>
</html>
app.js
async function update() {

  const res = await fetch("http://localhost:3000/history");
  const data = await res.json();

  if(data.length < 10) return;

  const avg = data.reduce((a,b)=>a+b,0)/data.length;

  document.getElementById("avg").innerText =
    "Média: " + avg.toFixed(2);

  if(avg < 2) {
    document.getElementById("risk").innerText = "RISCO ALTO";
  } else if(avg > 3) {
    document.getElementById("risk").innerText = "ESTÁVEL";
  } else {
    document.getElementById("risk").innerText = "NEUTRO";
  }
}

setInterval(update, 2000);