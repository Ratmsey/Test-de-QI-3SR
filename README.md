# Test-de-QI-3SR
Test de QI
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Mini-quiz entre amis</title>
<style>
  body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;margin:0;padding:20px;background:#f6f8fa}
  .container{max-width:720px;margin:0 auto;background:#fff;padding:20px;border-radius:10px;box-shadow:0 6px 18px rgba(0,0,0,.06)}
  h1{margin-top:0}
  .hide{display:none}
  button{padding:10px 14px;border-radius:8px;border:0;background:#0366d6;color:#fff;cursor:pointer}
  .q{margin-bottom:18px}
  .option{display:block;padding:8px;border:1px solid #e3e6ea;border-radius:8px;margin:6px 0;cursor:pointer}
  input[type=text]{padding:8px;border-radius:8px;border:1px solid #d1d5db;width:100%}
  .leaderboard{margin-top:20px}
  table{width:100%;border-collapse:collapse}
  th,td{padding:8px;text-align:left;border-bottom:1px solid #eee}
  .small{font-size:13px;color:#666}
</style>
</head>
<body>
<div class="container">
  <h1>Mini-quiz entre amis</h1>
  <div id="intro">
    <p>Entre ton nom pour commencer :</p>
    <input id="playerName" type="text" placeholder="Ton nom (ou pseudo)" />
    <p class="small">Partage simplement l'URL de cette page à tes amis.</p>
    <button id="startBtn">Commencer</button>
  </div>

  <div id="quiz" class="hide">
    <div id="questionContainer"></div>
    <div style="display:flex;gap:10px;margin-top:12px">
      <button id="prevBtn">Précédent</button>
      <button id="nextBtn">Suivant</button>
      <button id="submitBtn" class="hide">Terminer & envoyer</button>
    </div>
    <p id="progress" class="small"></p>
  </div>

  <div id="result" class="hide">
    <h2>Résultat</h2>
    <p id="scoreText"></p>
    <p id="saveStatus" class="small"></p>
    <button id="retryBtn">Rejouer</button>
  </div>

  <div id="leaderboardBox" class="leaderboard">
    <h3>Classement</h3>
    <div id="leaderboardMsg" class="small"></div>
    <table id="leaderboardTable"><thead><tr><th>Rang</th><th>Nom</th><th>Score</th><th>Date</th></tr></thead><tbody></tbody></table>
  </div>

  <hr />
  <p class="small">Option avancée : tu peux connecter ce front à un Google Sheet via Apps Script (voir instructions fournies).</p>
</div>

<script>
/* ========== CONFIGURATION ========== */
/* Si tu veux utiliser Google Sheets comme backend, colle ici l'URL de ton Apps Script déployé (web app).
   Si vide (""), le classement sera stocké localement dans LocalStorage. */
const SCRIPT_URL = ""; // ex: "https://script.google.com/macros/s/AKfy.../exec"

/* Questions : modifie/ajoute autant que tu veux.
   Chaque question = {q: "texte", options: ["A","B","C"], answer: indexCorrect (0-based)} */
const questions = [
  { q: "Quel est le langage principal pour coder une page web ?", options: ["Python","HTML","SQL"], answer: 1 },
  { q: "Quelle méthode JS change le contenu d'un élément ?", options: ["innerText","fetch","console.log"], answer: 0 },
  { q: "Combien de joueurs minimum ?", options: ["1","2","3"], answer: 1 }
];
/* =================================== */

let playerName = "";
let answers = Array(questions.length).fill(null);
let cur = 0;

const $ = id => document.getElementById(id);
const startBtn = $("startBtn"), prevBtn = $("prevBtn"), nextBtn = $("nextBtn"), submitBtn = $("submitBtn"),
      retryBtn = $("retryBtn");

startBtn.onclick = () => {
  const name = $("playerName").value.trim();
  if(!name){ alert("Entre ton nom ou pseudo"); return; }
  playerName = name;
  $("intro").classList.add("hide");
  $("quiz").classList.remove("hide");
  renderQuestion();
  loadLeaderboard();
};
prevBtn.onclick = () => { if(cur>0){ cur--; renderQuestion(); } };
nextBtn.onclick = () => { if(cur < questions.length-1){ cur++; renderQuestion(); } };
submitBtn.onclick = submitQuiz;
retryBtn.onclick = () => { location.reload(); };

function renderQuestion(){
  const q = questions[cur];
  const container = $("questionContainer");
  container.innerHTML = "";
  const el = document.createElement("div");
  el.className = "q";
  el.innerHTML = `<h3>Q${cur+1}. ${q.q}</h3>`;
  q.options.forEach((opt,i)=>{
    const o = document.createElement("div");
    o.className = "option";
    if(answers[cur] === i) o.style.background = "#e6f0ff";
    o.textContent = opt;
    o.onclick = () => { answers[cur] = i; renderQuestion(); checkSubmitVisibility(); };
    el.appendChild(o);
  });
  container.appendChild(el);
  $("progress").textContent = \`Question \${cur+1} / \${questions.length}\`;
  prevBtn.disabled = cur === 0;
  nextBtn.disabled = cur === questions.length-1;
  submitBtn.classList.toggle("hide", answers.includes(null));
  if(cur === questions.length-1) { nextBtn.disabled = true; } else { nextBtn.disabled = false; }
}

function checkSubmitVisibility(){
  submitBtn.classList.toggle("hide", answers.includes(null));
}

function submitQuiz(){
  // calc score
  let score = 0;
  for(let i=0;i<questions.length;i++){
    if(answers[i] === questions[i].answer) score++;
  }
  const resultText = \`\${playerName}, tu as obtenu \${score} / \${questions.length}\`;
  $("quiz").classList.add("hide");
  $("result").classList.remove("hide");
  $("scoreText").textContent = resultText;
  // save result (remote or local)
  const entry = {name: playerName, score: score, date: new Date().toISOString()};
  if(SCRIPT_URL){
    // POST to Apps Script
    fetch(SCRIPT_URL, {
      method: "POST",
      headers: {'Content-Type':'application/json'},
      body: JSON.stringify({action:"save", entry})
    }).then(r => r.json()).then(data => {
      $("saveStatus").textContent = "Résultat envoyé. Classement mis à jour.";
      loadLeaderboard();
    }).catch(err => {
      console.error(err);
      $("saveStatus").textContent = "Erreur lors de l'envoi. Sauvegarde en local.";
      saveLocal(entry);
      loadLeaderboard();
    });
  } else {
    saveLocal(entry);
    $("saveStatus").textContent = "Résultat enregistré localement.";
    loadLeaderboard();
  }
}

function saveLocal(entry){
  const key = "mini_quiz_scores";
  const arr = JSON.parse(localStorage.getItem(key) || "[]");
  arr.push(entry);
  localStorage.setItem(key, JSON.stringify(arr));
}

function loadLeaderboard(){
  if(SCRIPT_URL){
    // fetch remote top
    fetch(SCRIPT_URL + "?action=list").then(r=>r.json()).then(data=>{
      if(data && data.leaderboard) renderLeaderboard(data.leaderboard);
      else $("leaderboardMsg").textContent = "Aucun classement récupéré.";
    }).catch(err=>{
      console.error(err);
      $("leaderboardMsg").textContent = "Impossible de récupérer le classement distant.";
      renderLocalLeaderboard();
    });
  } else {
    renderLocalLeaderboard();
  }
}

function renderLocalLeaderboard(){
  const arr = JSON.parse(localStorage.getItem("mini_quiz_scores") || "[]");
  // trier par score desc, date asc
  arr.sort((a,b)=> b.score - a.score || new Date(a.date) - new Date(b.date));
  renderLeaderboard(arr);
}

function renderLeaderboard(array){
  const tbody = document.querySelector("#leaderboardTable tbody");
  tbody.innerHTML = "";
  if(!array || array.length===0){
    $("leaderboardMsg").textContent = "Aucun score pour l'instant.";
    return;
  }
  $("leaderboardMsg").textContent = "";
  array.slice(0,20).forEach((e,i)=>{
    const tr = document.createElement("tr");
    tr.innerHTML = \`<td>\${i+1}</td><td>\${escapeHtml(e.name)}</td><td>\${e.score}</td><td>\${(new Date(e.date)).toLocaleString()}</td>\`;
    tbody.appendChild(tr);
  });
}

function escapeHtml(s){ return String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

/* If user opens page and has answers in progress, preserve them (optional) */
window.addEventListener("beforeunload", ()=>{
  sessionStorage.setItem("mq_answers", JSON.stringify(answers));
  sessionStorage.setItem("mq_cur", cur);
});
window.addEventListener("load", ()=>{
  const sa = sessionStorage.getItem("mq_answers");
  const sc = sessionStorage.getItem("mq_cur");
  if(sa) answers = JSON.parse(sa);
  if(sc) cur = Number(sc);
});
</script>
</body>
</html>
