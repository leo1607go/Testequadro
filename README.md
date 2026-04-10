<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Agenda Profissional</title>

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body { margin:0; font-family:Arial; background:linear-gradient(135deg,#4f46e5,#06b6d4); color:white; }
#login { display:flex; height:100vh; justify-content:center; align-items:center; }
.login-box { background:rgba(0,0,0,0.4); padding:30px; border-radius:15px; text-align:center; }
.login-box input { margin:10px 0; padding:10px; width:200px; border-radius:8px; border:none; }
.login-box button { padding:10px; width:100%; border-radius:8px; border:none; background:#22c55e; color:white; }

#app { display:none; padding:15px; }
.topo { display:flex; flex-wrap:wrap; gap:10px; justify-content:center; margin-bottom:20px; }

button { padding:8px; border-radius:10px; border:none; cursor:pointer; }

.dia { background:rgba(255,255,255,0.1); padding:15px; margin:15px 0; border-radius:15px; }
.equipe { margin:10px 0; padding:10px; border-radius:10px; background:rgba(0,0,0,0.2); }

.servico { display:flex; gap:5px; margin:5px 0; flex-wrap:wrap; }

input, select { padding:6px; border-radius:8px; border:none; }

.pendente { background:#ef4444; }
.andamento { background:#fde68a; color:black; }
.concluido { background:#22c55e; }

/* 🔥 QUADRO PROFISSIONAL */
#quadro { display:none; margin-top:20px; }

.grid {
  display:grid;
  grid-template-columns:repeat(7,1fr);
  gap:8px;
}

.diaQuadro {
  background: rgba(255,255,255,0.15);
  min-height: 140px;
  padding: 8px;
  border-radius: 12px;
  font-size: 12px;
  cursor: pointer;
  transition: 0.2s;
}

.diaQuadro:hover {
  transform: scale(1.03);
  background: rgba(255,255,255,0.25);
}

.numero {
  font-weight:bold;
  margin-bottom:5px;
}

.itemQuadro {
  margin-top:3px;
  padding:4px;
  border-radius:6px;
  font-size:11px;
  color:white;
}

/* POPUP */
#popupDia {
  position: fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  background: rgba(0,0,0,0.7);
  display:none;
  justify-content:center;
  align-items:center;
}

.popup-content {
  background:white;
  color:black;
  padding:20px;
  border-radius:15px;
  width:90%;
  max-width:400px;
}
</style>
</head>

<body>

<div id="login">
  <div class="login-box">
    <h2>Login</h2>
    <input type="text" id="user" placeholder="Usuário">
    <input type="password" id="pass" placeholder="Senha">
    <button id="btnLogin">Entrar</button>
  </div>
</div>

<div id="app">

<h1>Agenda de Equipes</h1>

<div class="topo">
  <input type="month" id="mesSelecionado">
  <button id="btnSalvar">💾 Salvar</button>
  <button id="btnEquipes">📊 Equipes</button>
  <button id="btnMedicoes">📋 Medições</button>
  <button id="btnVendedores">🧑‍💼 Vendedores</button>
  <button id="btnQuadro">📅 Quadro do mês</button>
  <button id="btnLimpar">🗑️ Limpar</button>
</div>

<div id="agenda"></div>

<!-- 🔥 QUADRO -->
<div id="quadro">
  <h2>📅 Visão do Mês</h2>
  <div class="grid" id="calendario"></div>
</div>

</div>

<!-- POPUP -->
<div id="popupDia">
  <div class="popup-content">
    <h3 id="tituloDia"></h3>
    <div id="listaDia"></div>
    <button onclick="fecharPopup()">Fechar</button>
  </div>
</div>

<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

<script>
document.addEventListener("DOMContentLoaded", function(){

const firebaseConfig = {
  apiKey: "AIzaSyAGDQgG8ncmQGCA1XwlCoArX_XXlxkgpjk",
  authDomain: "agenda-tubogas.firebaseapp.com",
  databaseURL: "https://agenda-tubogas-default-rtdb.firebaseio.com",
  projectId: "agenda-tubogas",
  storageBucket: "agenda-tubogas.firebasestorage.app",
  messagingSenderId: "693390772902",
  appId: "1:693390772902:web:bbbd3b65067ae51a214267"
};

firebase.initializeApp(firebaseConfig);
const db = firebase.database();

// 🎨 CORES
const coresEquipes = {
  "Rodrigo": "#ef4444",
  "Jocimar": "#3b82f6",
  "Maicon": "#22c55e",
  "Roberto": "#f59e0b",
  "Robson": "#8b5cf6",
  "João": "#ec4899",
  "Ricardo": "#14b8a6",
  "Equipe 8": "#64748b"
};

// ELEMENTOS
const btnLogin = document.getElementById("btnLogin");
const login = document.getElementById("login");
const app = document.getElementById("app");
const user = document.getElementById("user");
const pass = document.getElementById("pass");

const mesSelecionado = document.getElementById("mesSelecionado");
const agenda = document.getElementById("agenda");

// BOTÕES
document.getElementById("btnSalvar").onclick = salvarTudo;
document.getElementById("btnEquipes").onclick = relatorioEquipes;
document.getElementById("btnMedicoes").onclick = relatorioMedicoes;
document.getElementById("btnVendedores").onclick = relatorioVendedores;
document.getElementById("btnLimpar").onclick = limparTudo;
document.getElementById("btnQuadro").onclick = abrirQuadro;

// LOGIN
btnLogin.onclick = () => {
  let u = user.value.trim().toLowerCase();
  let p = pass.value.trim();

  if(u==="1") u="administrador";

  if(u==="administrador" && p==="0502"){
    login.style.display="none";
    app.style.display="block";
  } else {
    alert("Login inválido");
  }
};

pass.addEventListener("keypress",e=>{
  if(e.key==="Enter") btnLogin.click();
});

// 🔥 FUNÇÃO QUADRO PROFISSIONAL
function abrirQuadro(){

  const quadro = document.getElementById("quadro");
  quadro.style.display = quadro.style.display === "none" ? "block" : "none";

  const calendario = document.getElementById("calendario");
  calendario.innerHTML = "";

  let [ano,mes]=mesSelecionado.value.split("-");
  let diasMes = new Date(ano, mes, 0).getDate();

  db.ref("agenda/" + mesSelecionado.value).once("value", snap=>{
    let dados = snap.val() || [];

    let agendaMes = {};

    dados.forEach(item=>{
      let dia = parseInt(item.data.split(" ")[0]);

      if(!agendaMes[dia]) agendaMes[dia] = [];
      agendaMes[dia].push(item);
    });

    for(let i=1;i<=diasMes;i++){

      let div=document.createElement("div");
      div.className="diaQuadro";

      div.innerHTML=`<div class="numero">${i}</div>`;

      if(agendaMes[i]){
        agendaMes[i].forEach(s=>{
          let item=document.createElement("div");
          item.className="itemQuadro";
          item.textContent = s.equipe + " - " + s.texto;
          item.style.background = coresEquipes[s.equipe] || "#333";
          div.appendChild(item);
        });
      }

      div.onclick = ()=>abrirPopupDia(i, agendaMes[i] || []);

      calendario.appendChild(div);
    }

  });
}

// POPUP
function abrirPopupDia(dia, servicos){

  document.getElementById("popupDia").style.display = "flex";
  document.getElementById("tituloDia").innerText = "Dia " + dia;

  let lista = document.getElementById("listaDia");
  lista.innerHTML = "";

  if(servicos.length === 0){
    lista.innerHTML = "<p>Sem serviços</p>";
    return;
  }

  servicos.forEach(s=>{
    let div = document.createElement("div");
    div.style.marginBottom = "10px";
    div.innerHTML = `
      <strong>${s.equipe}</strong><br>
      ${s.texto}<br>
      Status: ${s.status}
      <hr>
    `;
    lista.appendChild(div);
  });
}

window.fecharPopup = function(){
  document.getElementById("popupDia").style.display = "none";
};

});
</script>

</body>
</html>
