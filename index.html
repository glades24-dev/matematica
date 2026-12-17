<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>RPG de Estudos - Matemática</title>
  <link rel="stylesheet" href="style.css">
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#2d1b4e">
</head>
<body>
  <header>
    <div class="status-bar">
      <span>🔥 Ofensiva: <strong id="streak">1</strong> dias</span>
      <span>⭐ XP: <strong id="xp">0</strong></span>
      <span>❤️ Vidas: <strong id="lives">3</strong></span>
    </div>
    <nav class="tabs">
      <button class="tab-btn active" onclick="showTab('mapa')">🗺️ Arquipélagos</button>
      <button class="tab-btn" onclick="showTab('concurso')">⏱️ Modo Concurso</button>
      <button class="tab-btn" onclick="showTab('erros')">📕 Caderno de Erros (<span id="error-count">0</span>)</button>
      <button class="tab-btn" onclick="showTab('mapas-mentais')">🧠 Mapas Mentais</button>
    </nav>
  </header>

  <main>
    <!-- ABA 1: MAPA DE ILHAS E CHEFÕES -->
    <section id="mapa" class="tab-content active">
      <h2>Arquipélago 1: Álgebra e Funções</h2>
      <div id="islands-container" class="island-grid"></div>
    </section>

    <!-- ABA 2: MODO CONCURSO -->
    <section id="concurso" class="tab-content">
      <h2>Modo Concurso (Simulado Cronometrado)</h2>
      <p>Resolva questões sorteadas contra o tempo!</p>
      <button class="action-btn" onclick="startConcurso()">Iniciar Desafio Rápido</button>
    </section>

    <!-- ABA 3: CADERNO DE ERROS -->
    <section id="erros" class="tab-content">
      <h2>Caderno de Erros</h2>
      <p>Refaça as questões que você errou para recuperar pontos.</p>
      <div id="errors-list"></div>
    </section>

    <!-- ABA 4: MAPAS MENTAIS -->
    <section id="mapas-mentais" class="tab-content">
      <h2>Mapas Mentais</h2>
      <div class="card">
        <h3>📌 Função do 2º Grau</h3>
        <p><strong>Fórmula:</strong> f(x) = ax² + bx + c</p>
        <p><strong>Delta (Δ):</strong> b² - 4ac</p>
        <p><strong>Vértice:</strong> Xv = -b / 2a | Yv = -Δ / 4a</p>
      </div>
      <div class="card">
        <h3>📌 Trigonometria Básica</h3>
        <p><strong>Seno:</strong> Cateto Oposto / Hipotenusa</p>
        <p><strong>Cosseno:</strong> Cateto Adjacente / Hipotenusa</p>
        <p><strong>Tangente:</strong> Cateto Oposto / Cateto Adjacente</p>
      </div>
    </section>
  </main>

  <!-- MODAL DE QUESTÕES / BATALHA -->
  <div id="quiz-modal" class="modal hidden">
    <div class="modal-content">
      <div class="quiz-header">
        <span id="quiz-title">Ilha 1</span>
        <span id="timer" class="hidden">⏱️ 60s</span>
        <button class="close-btn" onclick="closeModal()">✖</button>
      </div>
      <p id="question-text" class="question"></p>
      <div id="options-container" class="options"></div>
      <div id="explanation" class="explanation hidden"></div>
      <button id="next-btn" class="action-btn hidden" onclick="nextQuestion()">Próxima</button>
    </div>
  </div>

  <script src="app.js"></script>
  <script>
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('sw.js');
    }
  </script>
</body>
</html>
:root {
  --bg: #fdfbf2;
  --primary: #2d1b4e;
  --accent: #f4b400;
  --card: #ffffff;
  --text: #222222;
  --danger: #d93025;
  --success: #188038;
}

* { box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
body { margin: 0; background: var(--bg); color: var(--text); }

header { background: var(--primary); color: white; padding: 15px; position: sticky; top: 0; z-index: 10; }
.status-bar { display: flex; justify-content: space-around; font-size: 1.1rem; margin-bottom: 12px; }

.tabs { display: flex; gap: 5px; overflow-x: auto; }
.tab-btn {
  flex: 1; padding: 10px; border: none; border-radius: 8px;
  background: rgba(255,255,255,0.15); color: white; cursor: pointer; font-weight: bold;
}
.tab-btn.active { background: var(--accent); color: var(--primary); }

main { padding: 20px; max-width: 600px; margin: auto; }
.tab-content { display: none; }
.tab-content.active { display: block; }

.island-grid { display: flex; flex-direction: column; gap: 15px; margin-top: 15px; }
.island-btn {
  padding: 18px; border-radius: 12px; border: 2px solid var(--primary);
  background: var(--card); font-size: 1.1rem; font-weight: bold;
  display: flex; justify-content: space-between; align-items: center; cursor: pointer;
  box-shadow: 0 4px 0 var(--primary);
}
.island-btn:active { transform: translateY(3px); box-shadow: 0 1px 0 var(--primary); }
.island-btn.boss { background: #ffe8e6; border-color: var(--danger); box-shadow: 0 4px 0 var(--danger); }
.island-btn.locked { opacity: 0.5; cursor: not-allowed; }

.card { background: var(--card); padding: 15px; border-radius: 10px; border: 1px solid #ddd; margin-bottom: 15px; }
.action-btn {
  width: 100%; padding: 14px; background: var(--primary); color: white;
  border: none; border-radius: 10px; font-size: 1rem; font-weight: bold; cursor: pointer; margin-top: 10px;
}

/* Modal */
.modal { position: fixed; inset: 0; background: rgba(0,0,0,0.7); display: flex; align-items: center; justify-content: center; padding: 15px; z-index: 20; }
.modal.hidden, .hidden { display: none !important; }
.modal-content { background: var(--bg); width: 100%; max-width: 500px; padding: 20px; border-radius: 15px; }
.quiz-header { display: flex; justify-content: space-between; align-items: center; font-weight: bold; margin-bottom: 15px; }
.close-btn { background: none; border: none; font-size: 1.2rem; cursor: pointer; }
.question { font-size: 1.1rem; font-weight: 600; margin-bottom: 15px; }

.options { display: flex; flex-direction: column; gap: 10px; }
.opt-btn { padding: 12px; text-align: left; border: 2px solid #ccc; border-radius: 8px; background: white; cursor: pointer; font-size: 1rem; }
.opt-btn.correct { background: #d4edda; border-color: var(--success); }
.opt-btn.wrong { background: #f8d7da; border-color: var(--danger); }

.explanation { margin-top: 15px; padding: 12px; background: #fff3cd; border-left: 4px solid var(--accent); border-radius: 5px; font-size: 0.95rem; }
// Banco de Dados de Ilhas e Questões (Expanda conforme necessário)
const islands = [
  {
    id: 1, title: "Ilha 1: Equações do 1º Grau", isBoss: false,
    questions: [
      {
        id: "q1",
        text: "Qual o valor de x na equação: 3x - 9 = 12?",
        options: ["5", "7", "21", "3"],
        answer: 1,
        explanation: "3x = 12 + 9 -> 3x = 21 -> x = 21 / 3 -> x = 7."
      }
    ]
  },
  {
    id: 2, title: "Ilha 2: Porcentagem", isBoss: false,
    questions: [
      {
        id: "q2",
        text: "Quanto é 25% de 200?",
        options: ["25", "40", "50", "75"],
        answer: 2,
        explanation: "25% equivale a 1/4. Dividindo 200 por 4, temos 50."
      }
    ]
  },
  {
    id: 3, title: "👹 CHEFÃO: Guardião da Álgebra", isBoss: true,
    questions: [
      {
        id: "q3",
        text: "Se 2x + 10 = 30, quanto vale 50% de x?",
        options: ["5", "10", "20", "15"],
        answer: 0,
        explanation: "2x = 20 -> x = 10. Logo, 50% de 10 é igual a 5."
      }
    ]
  }
];

// Estado salvo no navegador (Offline)
let state = JSON.parse(localStorage.getItem('rpgEstudos')) || {
  xp: 0,
  unlockedIsland: 1,
  wrongQuestions: []
};

let currentQueue = [];
let currentIndex = 0;
let timerInterval = null;
let isConcurso = false;

function saveState() {
  localStorage.setItem('rpgEstudos', JSON.stringify(state));
  updateUI();
}

function updateUI() {
  document.getElementById('xp').textContent = state.xp;
  document.getElementById('error-count').textContent = state.wrongQuestions.length;
  renderIslands();
  renderErrors();
}

function renderIslands() {
  const container = document.getElementById('islands-container');
  container.innerHTML = '';
  islands.forEach(isl => {
    const locked = isl.id > state.unlockedIsland;
    const btn = document.createElement('button');
    btn.className = `island-btn ${isl.isBoss ? 'boss' : ''} ${locked ? 'locked' : ''}`;
    btn.innerHTML = `<span>${isl.title}</span> <span>${locked ? '🔒' : '⚔️ Jogar'}</span>`;
    if (!locked) btn.onclick = () => startIsland(isl);
    container.appendChild(btn);
  });
}

function renderErrors() {
  const list = document.getElementById('errors-list');
  if (state.wrongQuestions.length === 0) {
    list.innerHTML = '<p>Nenhum erro registrado! Parabéns! 🎉</p>';
    return;
  }
  list.innerHTML = `<button class="action-btn" onclick="startErrorReview()">Refazer ${state.wrongQuestions.length} Questões Erradas</button>`;
}

function startIsland(island) {
  isConcurso = false;
  currentQueue = [...island.questions];
  currentIndex = 0;
  openQuiz(island.title, island.id);
}

function startConcurso() {
  isConcurso = true;
  const allQuestions = islands.flatMap(i => i.questions);
  currentQueue = allQuestions.sort(() => Math.random() - 0.5);
  currentIndex = 0;
  openQuiz("Modo Concurso");
}

function startErrorReview() {
  isConcurso = false;
  currentQueue = [...state.wrongQuestions];
  currentIndex = 0;
  openQuiz("Caderno de Erros");
}

function openQuiz(title, islandId = null) {
  document.getElementById('quiz-title').textContent = title;
  document.getElementById('quiz-modal').classList.remove('hidden');
  loadQuestion(islandId);
}

function loadQuestion(islandId) {
  clearInterval(timerInterval);
  const q = currentQueue[currentIndex];
  document.getElementById('question-text').textContent = q.text;
  document.getElementById('explanation').classList.add('hidden');
  document.getElementById('next-btn').classList.add('hidden');

  const timerEl = document.getElementById('timer');
  if (isConcurso) {
    timerEl.classList.remove('hidden');
    let time = 60;
    timerEl.textContent = `⏱️ ${time}s`;
    timerInterval = setInterval(() => {
      time--;
      timerEl.textContent = `⏱️ ${time}s`;
      if (time <= 0) clearInterval(timerInterval);
    }, 1000);
  } else {
    timerEl.classList.add('hidden');
  }

  const optsContainer = document.getElementById('options-container');
  optsContainer.innerHTML = '';
  q.options.forEach((opt, idx) => {
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    btn.textContent = opt;
    btn.onclick = () => checkAnswer(idx, q, islandId);
    optsContainer.appendChild(btn);
  });
}

function checkAnswer(selected, q, islandId) {
  clearInterval(timerInterval);
  const buttons = document.querySelectorAll('.opt-btn');
  buttons.forEach(b => b.disabled = true);

  if (selected === q.answer) {
    buttons[selected].classList.add('correct');
    state.xp += 50;
    // Remove do caderno de erros se acertou
    state.wrongQuestions = state.wrongQuestions.filter(item => item.id !== q.id);
    if (islandId && islandId === state.unlockedIsland) {
      state.unlockedIsland++;
    }
  } else {
    buttons[selected].classList.add('wrong');
    buttons[q.answer].classList.add('correct');
    // Adiciona ao caderno de erros se ainda não estiver lá
    if (!state.wrongQuestions.some(item => item.id === q.id)) {
      state.wrongQuestions.push(q);
    }
  }

  const exp = document.getElementById('explanation');
  exp.textContent = `💡 Comentário: ${q.explanation}`;
  exp.classList.remove('hidden');
  document.getElementById('next-btn').classList.remove('hidden');
  saveState();
}

function nextQuestion() {
  currentIndex++;
  if (currentIndex < currentQueue.length) {
    loadQuestion();
  } else {
    closeModal();
  }
}

function closeModal() {
  clearInterval(timerInterval);
  document.getElementById('quiz-modal').classList.add('hidden');
}

function showTab(tabId) {
  document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(tabId).classList.add('active');
  event.target.classList.add('active');
}

updateUI();
{
  "name": "RPG de Estudos",
  "short_name": "RPGEstudos",
  "start_url": "./index.html",
  "display": "standalone",
  "background_color": "#fdfbf2",
  "theme_color": "#2d1b4e",
  "icons": [
    {
      "src": "https://flaticon.com",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
const CACHE_NAME = 'rpg-estudos-v1';
const ASSETS = ['./', './index.html', './style.css', './app.js', './manifest.json'];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE_NAME).then(cache => cache.addAll(ASSETS)));
});

self.addEventListener('fetch', e => {
  e.respondWith(caches.match(e.request).then(res => res || fetch(e.request)));
});
[!DOCTYPE html.txt](https://github.com/user-attachments/files/36519836/DOCTYPE.html.txt)
