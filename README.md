# Sintaxe-Quest-A-F-brica-de-Palavras
Jogo de sintaxe 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sintaxe Quest: A Fábrica de Palavras</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;600;800&display=swap');

    body {
      font-family: 'Nunito', sans-serif;
      user-select: none;
      -webkit-user-select: none;
    }

    .font-game {
      font-family: 'Fredoka One', cursive;
    }

    .slot-box {
      box-shadow: inset 0 4px 6px rgba(0,0,0,0.3);
    }

    .btn-bounce {
      transition: transform 0.1s ease, box-shadow 0.1s ease;
    }
    .btn-bounce:active {
      transform: scale(0.95);
    }

    .morpheme-card {
      touch-action: manipulation;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }
    .morpheme-card:hover {
      transform: translateY(-3px);
    }

    /* Animações */
    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 15px rgba(234, 179, 8, 0.6); }
      50% { box-shadow: 0 0 25px rgba(234, 179, 8, 0.9); }
    }

    .forge-ready {
      animation: pulseGlow 1.5s infinite;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: rgba(0,0,0,0.1);
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(255,255,255,0.3);
      border-radius: 4px;
    }
  </style>
</head>
<body class="bg-slate-900 text-white min-h-screen flex flex-col justify-between overflow-x-hidden">

  <!-- Header / Barra de Status -->
  <header class="bg-slate-800 border-b-4 border-slate-700 p-3 sm:p-4 sticky top-0 z-50">
    <div class="max-w-4xl mx-auto flex justify-between items-center gap-2">
      <div class="flex items-center gap-2 cursor-pointer" onclick="game.showHome()">
        <div class="bg-amber-500 text-slate-900 p-2 rounded-xl text-xl font-bold font-game shadow-md">
          <i class="fa-solid font-bold fa-cubes"></i>
        </div>
        <div>
          <h1 class="text-lg sm:text-2xl font-game tracking-wide text-amber-400 leading-none">Sintaxe Quest</h1>
          <p class="text-xs text-slate-400 font-semibold hidden sm:block">A Fábrica de Palavras</p>
        </div>
      </div>

      <!-- Stats -->
      <div class="flex items-center gap-3 sm:gap-6 bg-slate-900/80 px-3 py-1.5 rounded-2xl border border-slate-700">
        <div class="flex items-center gap-1.5" title="Moedas de Gramática">
          <i class="fa-solid fa-coins text-amber-400 text-lg sm:text-xl"></i>
          <span id="coins-display" class="font-game text-amber-300 text-base sm:text-lg">0</span>
        </div>
        <div class="flex items-center gap-1.5" title="Pontuação">
          <i class="fa-solid fa-star text-yellow-400 text-lg sm:text-xl"></i>
          <span id="score-display" class="font-game text-yellow-300 text-base sm:text-lg">0</span>
        </div>
        <button id="sound-btn" onclick="sound.toggleSound()" class="text-slate-400 hover:text-white transition">
          <i id="sound-icon" class="fa-solid fa-volume-high text-lg"></i>
        </button>
      </div>
    </div>
  </header>

  <!-- Conteúdo Principal Dinâmico -->
  <main class="flex-grow flex items-center justify-center p-3 sm:p-6">
    <div id="app-container" class="w-full max-w-4xl">
      <!-- As telas serão injetadas via JavaScript aqui -->
    </div>
  </main>

  <!-- Rodapé -->
  <footer class="bg-slate-800/80 border-t border-slate-700 py-2 px-4 text-center text-xs text-slate-400">
    <p>Sintaxe Quest &copy; 2026 - Aprenda Prefixo, Radical e Sufixo jogando!</p>
  </footer>

  <!-- Modal do Quiz de Significado -->
  <div id="quiz-modal" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
    <div class="bg-slate-800 border-4 border-amber-500 rounded-3xl max-w-lg w-full p-6 shadow-2xl relative">
      <div class="text-center mb-4">
        <span class="bg-amber-500/20 text-amber-300 border border-amber-500/40 text-xs px-3 py-1 rounded-full font-bold uppercase tracking-wider">Bônus de Significado (x2)</span>
        <h2 id="quiz-word" class="text-3xl font-game text-amber-400 mt-2">Palavra</h2>
        <p class="text-slate-300 text-sm mt-1">Qual é o significado correto desta palavra forjada?</p>
      </div>

      <div id="quiz-options" class="space-y-3 my-6">
        <!-- Opções geradas via JS -->
      </div>

      <div id="quiz-feedback" class="text-center text-sm font-bold min-h-[24px]"></div>
    </div>
  </div>

  <script>
    /* ==========================================================================
       AUDIO SYSTEM (Sintetizador Web Audio API para não depender de arquivos)
       ========================================================================== */
    class SoundSystem {
      constructor() {
        this.ctx = null;
        this.enabled = true;
      }

      init() {
        if (!this.ctx) {
          this.ctx = new (window.AudioContext || window.webkitAudioContext)();
        }
      }

      toggleSound() {
        this.enabled = !this.enabled;
        const icon = document.getElementById('sound-icon');
        if (this.enabled) {
          icon.className = "fa-solid fa-volume-high text-lg";
        } else {
          icon.className = "fa-solid fa-volume-xmark text-lg text-red-400";
        }
      }

      playTone(freq, type = 'sine', duration = 0.15, gainVal = 0.1) {
        if (!this.enabled) return;
        this.init();
        try {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
          gain.gain.setValueAtTime(gainVal, this.ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.0001, this.ctx.currentTime + duration);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start();
          osc.stop(this.ctx.currentTime + duration);
        } catch(e){}
      }

      playClick() { this.playTone(600, 'sine', 0.08, 0.05); }
      playSelect() { this.playTone(800, 'triangle', 0.1, 0.1); }
      
      playForge() {
        if (!this.enabled) return;
        this.init();
        // Efeito de sucesso na forja
        this.playTone(523.25, 'sine', 0.15, 0.1); // C5
        setTimeout(() => this.playTone(659.25, 'sine', 0.15, 0.1), 100); // E5
        setTimeout(() => this.playTone(783.99, 'sine', 0.25, 0.15), 200); // G5
      }

      playError() {
        if (!this.enabled) return;
        this.init();
        this.playTone(220, 'sawtooth', 0.15, 0.1);
        setTimeout(() => this.playTone(180, 'sawtooth', 0.25, 0.1), 120);
      }

      playVictory() {
        if (!this.enabled) return;
        this.init();
        const notes = [523.25, 659.25, 783.99, 1046.50];
        notes.forEach((n, i) => {
          setTimeout(() => this.playTone(n, 'triangle', 0.2, 0.12), i * 120);
        });
      }
    }

    const sound = new SoundSystem();

    /* ==========================================================================
       BASE DE DADOS DE PALAVRAS E MORFEMAS
       ========================================================================== */
    const MORPHEMES = {
      prefixes: [
        { id: 'p_des', text: 'Des-', meaning: 'Negação/Ação contrária', type: 'prefix' },
        { id: 'p_in', text: 'In-', meaning: 'Negação/Privação', type: 'prefix' },
        { id: 'p_re', text: 'Re-', meaning: 'Repetição/Novamente', type: 'prefix' },
        { id: 'p_sub', text: 'Sub-', meaning: 'Abaixo de/Inferior', type: 'prefix' },
        { id: 'p_anti', text: 'Anti-', meaning: 'Contra/Oposição', type: 'prefix' },
        { id: 'p_pre', text: 'Pré-', meaning: 'Anterioridade/Antes', type: 'prefix' },
      ],
      roots: [
        { id: 'r_faz', text: '-faz-', base: 'faz', type: 'root' },
        { id: 'r_feliz', text: '-feliz-', base: 'feliz', type: 'root' },
        { id: 'r_mar', text: '-mar-', base: 'mar', type: 'root' },
        { id: 'r_bloque', text: '-bloque-', base: 'bloque', type: 'root' },
        { id: 'r_constru', text: '-constru-', base: 'constru', type: 'root' },
        { id: 'r_ve', text: '-vis-', base: 'vis', type: 'root' },
        { id: 'r_terr', text: '-terr-', base: 'terr', type: 'root' },
        { id: 'r_rapid', text: '-rápid-', base: 'rápid', type: 'root' },
      ],
      suffixes: [
        { id: 's_mente', text: '-mente', meaning: 'Modo/Maneira', type: 'suffix' },
        { id: 's_ar', text: '-ar', meaning: 'Ação verbal', type: 'suffix' },
        { id: 's_idade', text: '-idade', meaning: 'Estado/Qualidade', type: 'suffix' },
        { id: 's_ino', text: '-ino', meaning: 'Relação/Origem', type: 'suffix' },
        { id: 's_ção', text: '-ção', meaning: 'Ação ou efeito', type: 'suffix' },
        { id: 's_avel', text: '-ável', meaning: 'Capacidade/Possibilidade', type: 'suffix' },
        { id: 's_eiro', text: '-eiro', meaning: 'Profissão/Lugar', type: 'suffix' }
      ]
    };

    // Combinações Válidas Dicionário do Jogo
    const VALID_DICTIONARY = {
      "Des-bloque-ar": { word: "Desbloquear", meaning: "Tirar o bloqueio; abrir acesso a algo.", complexity: "medium", points: 150 },
      "Des-faz-er": { word: "Desfazer", meaning: "Desmanchar, desfazer o que foi feito.", complexity: "medium", points: 150 },
      "In-feliz-mente": { word: "Infelizmente", meaning: "De modo infeliz; lamentavelmente.", complexity: "complex", points: 250 },
      "In-feliz-idade": { word: "Infelicidade", meaning: "Qualidade ou estado de quem é infeliz.", complexity: "complex", points: 250 },
      "Sub-mar-ino": { word: "Submarino", meaning: "Que se encontra ou opera debaixo da água do mar.", complexity: "medium", points: 150 },
      "Re-constru-ção": { word: "Reconstrução", meaning: "Ato ou efeito de construir novamente.", complexity: "complex", points: 250 },
      "Re-faz-er": { word: "Refazer", meaning: "Fazer novamente; reparar.", complexity: "medium", points: 150 },
      "Pré-vis-ão": { word: "Previsão", meaning: "Ato de ver com antecedência; conjectura.", complexity: "medium", points: 150 },
      "Anti-corpo": { word: "Anticorpo", meaning: "Substância de defesa produzida pelo organismo.", complexity: "simple", points: 100 },
      "rápid-mente": { word: "Rapidamente", meaning: "De maneira rápida, veloz.", complexity: "simple", points: 100 },
      "In-feliz": { word: "Infeliz", meaning: "Que não tem felicidade; triste.", complexity: "simple", points: 100 },
      "Des-faz": { word: "Desfaz", meaning: "Ação de desmanchar no presente.", complexity: "simple", points: 100 },
      "feliz-mente": { word: "Felizmente", meaning: "De modo feliz; por sorte.", complexity: "simple", points: 100 },
      "feliz-idade": { word: "Felicidade", meaning: "Estado de quem é feliz e pleno.", complexity: "simple", points: 100 },
      "mar-eiro": { word: "Marinheiro", meaning: "Pessoa que trabalha em embarcações no mar.", complexity: "simple", points: 100 },
      "Sub-terr-âneo": { word: "Subterrâneo", meaning: "Que está situado debaixo da terra.", complexity: "medium", points: 150 },
      "Des-constru-ção": { word: "Desconstrução", meaning: "Ato de desmontar ou analisar criticamente.", complexity: "complex", points: 250 },
      "In-vis-ível": { word: "Invisível", meaning: "Que não se pode ver.", complexity: "complex", points: 250 },
      "Re-vis-ão": { word: "Revisão", meaning: "Ato de examinar novamente para corrigir.", complexity: "medium", points: 150 }
    };

    // Fases do Modo História
    const STORY_LEVELS = [
      {
        id: 1,
        title: 'As Ruínas do "Des-"',
        description: 'Os portões da fábrica estão trancados por mecanismos antigos. Use o prefixo de negação/inversão "Des-" com as bases certas para abrir caminho!',
        icon: 'fa-door-closed',
        targetWords: ['Desbloquear', 'Desfazer'],
        availableMorphemes: {
          prefixes: ['p_des', 'p_re'],
          roots: ['r_bloque', 'r_faz'],
          suffixes: ['s_ar', 's_mente']
        }
      },
      {
        id: 2,
        title: 'O Oceano dos Sufixos',
        description: 'Para cruzar as águas misteriosas da gramática, transforme palavras usando o sufixo de modo "-mente" e o sufixo de origem/lugar!',
        icon: 'fa-water',
        targetWords: ['Rapidamente', 'Submarino'],
        availableMorphemes: {
          prefixes: ['p_sub', 'p_in'],
          roots: ['r_rapid', 'r_mar'],
          suffixes: ['s_mente', 's_ino']
        }
      },
      {
        id: 3,
        title: 'A Cidade Desfeita',
        description: 'A cidade precisa de reconstrução e novas ideias! Combine Prefixo + Radical + Sufixo para criar estruturas complexas.',
        icon: 'fa-city',
        targetWords: ['Reconstrução', 'Infelicidade'],
        availableMorphemes: {
          prefixes: ['p_re', 'p_in'],
          roots: ['r_constru', 'r_feliz'],
          suffixes: ['s_ção', 's_idade']
        }
      }
    ];

    /* ==========================================================================
       ESTADO GLOBAL DO JOGO
       ========================================================================== */
    class GameEngine {
      constructor() {
        this.score = 0;
        this.coins = 0;
        this.currentMode = null; // 'story' ou 'arcade'
        this.currentLevelIndex = 0;
        this.storyProgress = JSON.parse(localStorage.getItem('sq_progress')) || { 1: false, 2: false, 3: false };

        // Slots da Forja
        this.selectedPrefix = null;
        this.selectedRoot = null;
        this.selectedSuffix = null;

        // Estado da Fase História
        this.levelCompletedWords = [];

        // Estado do Modo Arcade
        this.arcadeTimer = null;
        this.arcadeTimeLeft = 60;
        this.arcadeCombos = 0;

        this.initUI();
      }

      initUI() {
        this.updateStatsDisplay();
        this.showHome();
      }

      updateStatsDisplay() {
        document.getElementById('score-display').innerText = this.score;
        document.getElementById('coins-display').innerText = this.coins;
      }

      addCoins(amount) {
        this.coins += amount;
        this.updateStatsDisplay();
      }

      addScore(amount) {
        this.score += amount;
        this.updateStatsDisplay();
      }

      showHome() {
        if (this.arcadeTimer) clearInterval(this.arcadeTimer);
        const container = document.getElementById('app-container');
        container.innerHTML = `
          <div class="text-center space-y-6 py-6 animate-fade-in">
            <!-- Hero Banner -->
            <div class="bg-gradient-to-r from-amber-500/20 via-purple-500/20 to-blue-500/20 p-8 rounded-3xl border border-slate-700 backdrop-blur">
              <div class="inline-block bg-amber-500 text-slate-900 p-4 rounded-2xl text-4xl mb-3 shadow-lg">
                <i class="fa-solid fa-wand-magic-sparkles"></i>
              </div>
              <h2 class="text-3xl sm:text-5xl font-game text-white tracking-wide">Forjador de Termos</h2>
              <p class="text-slate-300 max-w-lg mx-auto mt-2 text-sm sm:text-base">
                Restaure a comunicação do mundo combinando <span class="text-blue-400 font-bold">Prefixos</span>, <span class="text-emerald-400 font-bold">Radicais</span> e <span class="text-amber-400 font-bold">Sufixos</span>!
              </p>
            </div>

            <!-- Seleção de Modo -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 max-w-2xl mx-auto">
              <!-- Modo História -->
              <button onclick="game.startStoryMenu()" class="btn-bounce bg-slate-800 hover:bg-slate-750 border-2 border-emerald-500 p-6 rounded-2xl text-left flex flex-col justify-between group shadow-xl">
                <div>
                  <div class="flex justify-between items-center mb-2">
                    <span class="bg-emerald-500/20 text-emerald-400 text-xs font-bold px-2.5 py-1 rounded-full uppercase">Modo Aventura</span>
                    <i class="fa-solid fa-map-location-dot text-2xl text-emerald-400 group-hover:scale-110 transition"></i>
                  </div>
                  <h3 class="text-xl font-game text-white">Modo História</h3>
                  <p class="text-xs text-slate-400 mt-1">Avance por fases temáticas resolvendo enigmas de palavras.</p>
                </div>
                <div class="mt-4 flex items-center text-emerald-400 font-bold text-sm">
                  <span>Jogar Fases</span>
                  <i class="fa-solid fa-arrow-right ml-2"></i>
                </div>
              </button>

              <!-- Modo Arcade / Ataque de Tempo -->
              <button onclick="game.startArcadeMode()" class="btn-bounce bg-slate-800 hover:bg-slate-750 border-2 border-amber-500 p-6 rounded-2xl text-left flex flex-col justify-between group shadow-xl">
                <div>
                  <div class="flex justify-between items-center mb-2">
                    <span class="bg-amber-500/20 text-amber-400 text-xs font-bold px-2.5 py-1 rounded-full uppercase">Desafio Rápido</span>
                    <i class="fa-solid fa-stopwatch text-2xl text-amber-400 group-hover:scale-110 transition"></i>
                  </div>
                  <h3 class="text-xl font-game text-white">Ataque de Tempo</h3>
                  <p class="text-xs text-slate-400 mt-1">Forje o máximo de palavras em 60 segundos!</p>
                </div>
                <div class="mt-4 flex items-center text-amber-400 font-bold text-sm">
                  <span>Iniciar Corrida</span>
                  <i class="fa-solid fa-bolt ml-2"></i>
                </div>
              </button>
            </div>

            <!-- Guia Rápido dos Morfemas -->
            <div class="bg-slate-800/60 p-4 rounded-2xl border border-slate-700 max-w-2xl mx-auto text-left">
              <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3 text-center">💡 Dicionário de Estrutura</h4>
              <div class="grid grid-cols-3 gap-2 text-center text-xs">
                <div class="bg-blue-950/60 border border-blue-500/30 p-2 rounded-xl">
                  <span class="block font-bold text-blue-400">PREFIXO</span>
                  <span class="text-slate-300">Vem ANTES do radical. Muda o sentido.</span>
                </div>
                <div class="bg-emerald-950/60 border border-emerald-500/30 p-2 rounded-xl">
                  <span class="block font-bold text-emerald-400">RADICAL</span>
                  <span class="text-slate-300">Base principal da palavra.</span>
                </div>
                <div class="bg-amber-950/60 border border-amber-500/30 p-2 rounded-xl">
                  <span class="block font-bold text-amber-400">SUFIXO</span>
                  <span class="text-slate-300">Vem DEPOIS do radical. Altera a classe.</span>
                </div>
              </div>
            </div>
          </div>
        `;
      }

      /* ==========================================================================
         MODO HISTÓRIA
         ========================================================================== */
      startStoryMenu() {
        sound.playClick();
        const container = document.getElementById('app-container');
        
        let levelsHtml = STORY_LEVELS.map(lvl => {
          const isDone = this.storyProgress[lvl.id];
          return `
            <div class="bg-slate-800 border-2 ${isDone ? 'border-emerald-500' : 'border-slate-700'} p-5 rounded-2xl flex flex-col justify-between">
              <div>
                <div class="flex justify-between items-start mb-3">
                  <div class="bg-slate-700 p-3 rounded-xl text-amber-400 text-2xl">
                    <i class="fa-solid ${lvl.icon}"></i>
                  </div>
                  ${isDone ? '<span class="bg-emerald-500 text-slate-900 font-bold text-xs px-2.5 py-1 rounded-full"><i class="fa-solid fa-check mr-1"></i>Concluído</span>' : ''}
                </div>
                <h3 class="font-game text-lg text-white">Fase ${lvl.id}: ${lvl.title}</h3>
                <p class="text-xs text-slate-400 mt-1">${lvl.description}</p>
              </div>

              <div class="mt-4 pt-3 border-t border-slate-700 flex justify-between items-center">
                <span class="text-xs text-slate-400 font-semibold">${lvl.targetWords.length} Palavras Alvo</span>
                <button onclick="game.loadStoryLevel(${lvl.id})" class="btn-bounce bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold px-4 py-2 rounded-xl text-sm">
                  ${isDone ? 'Jogar Novamente' : 'Iniciar'}
                </button>
              </div>
            </div>
          `;
        }).join('');

        container.innerHTML = `
          <div class="space-y-6">
            <div class="flex items-center justify-between">
              <button onclick="game.showHome()" class="text-slate-400 hover:text-white flex items-center gap-2 text-sm font-bold">
                <i class="fa-solid fa-arrow-left"></i> Voltar ao Menu
              </button>
              <h2 class="text-2xl font-game text-amber-400">Selecione a Fase</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              ${levelsHtml}
            </div>
          </div>
        `;
      }

      loadStoryLevel(levelId) {
        sound.playSelect();
        this.currentMode = 'story';
        this.currentLevelIndex = levelId - 1;
        this.levelCompletedWords = [];
        this.resetSlots();

        this.renderForgeUI();
      }

      /* ==========================================================================
         MODO ARCADE (TIME ATTACK)
         ========================================================================== */
      startArcadeMode() {
        sound.playSelect();
        this.currentMode = 'arcade';
        this.arcadeTimeLeft = 60;
        this.arcadeCombos = 0;
        this.resetSlots();

        this.renderForgeUI();

        // Iniciar Cronômetro
        if (this.arcadeTimer) clearInterval(this.arcadeTimer);
        this.arcadeTimer = setInterval(() => {
          this.arcadeTimeLeft--;
          const timerEl = document.getElementById('arcade-timer');
          if (timerEl) timerEl.innerText = this.arcadeTimeLeft + 's';

          if (this.arcadeTimeLeft <= 0) {
            clearInterval(this.arcadeTimer);
            this.endArcadeMode();
          }
        }, 1000);
      }

      endArcadeMode() {
        sound.playVictory();
        const container = document.getElementById('app-container');
        container.innerHTML = `
          <div class="bg-slate-800 border-4 border-amber-500 rounded-3xl p-8 text-center max-w-md mx-auto space-y-6 shadow-2xl">
            <div class="text-5xl text-amber-400">
              <i class="fa-solid fa-trophy animate-bounce"></i>
            </div>
            <h2 class="text-3xl font-game text-white">Tempo Esgotado!</h2>
            
            <div class="bg-slate-900/80 p-4 rounded-2xl border border-slate-700 space-y-2">
              <div class="flex justify-between text-sm">
                <span class="text-slate-400">Pontuação Total:</span>
                <span class="font-bold text-amber-400">${this.score} pts</span>
              </div>
              <div class="flex justify-between text-sm">
                <span class="text-slate-400">Moedas Ganhas:</span>
                <span class="font-bold text-amber-300">+${this.coins}</span>
              </div>
            </div>

            <div class="flex gap-3 justify-center">
              <button onclick="game.startArcadeMode()" class="btn-bounce bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-5 py-3 rounded-xl">
                Jogar Novamente
              </button>
              <button onclick="game.showHome()" class="btn-bounce bg-slate-700 hover:bg-slate-600 text-white font-bold px-5 py-3 rounded-xl">
                Menu Principal
              </button>
            </div>
          </div>
        `;
      }

      /* ==========================================================================
         INTERFACE DA FORJA (GAMEPLAY PRINCIPAL)
         ========================================================================== */
      resetSlots() {
        this.selectedPrefix = null;
        this.selectedRoot = null;
        this.selectedSuffix = null;
      }

      renderForgeUI() {
        const container = document.getElementById('app-container');

        // Dados de acordo com o modo
        let levelData = null;
        let availablePrefixes = MORPHEMES.prefixes;
        let availableRoots = MORPHEMES.roots;
        let availableSuffixes = MORPHEMES.suffixes;

        if (this.currentMode === 'story') {
          levelData = STORY_LEVELS[this.currentLevelIndex];
          availablePrefixes = MORPHEMES.prefixes.filter(p => levelData.availableMorphemes.prefixes.includes(p.id));
          availableRoots = MORPHEMES.roots.filter(r => levelData.availableMorphemes.roots.includes(r.id));
          availableSuffixes = MORPHEMES.suffixes.filter(s => levelData.availableMorphemes.suffixes.includes(s.id));
        }

        container.innerHTML = `
          <div class="space-y-4">
            <!-- Header do Jogo / Missão -->
            <div class="bg-slate-800 p-4 rounded-2xl border border-slate-700 flex flex-wrap justify-between items-center gap-3">
              <div class="flex items-center gap-3">
                <button onclick="game.showHome()" class="text-slate-400 hover:text-white p-2 rounded-lg bg-slate-700/50">
                  <i class="fa-solid fa-arrow-left"></i>
                </button>
                <div>
                  <h3 class="font-game text-lg text-amber-400">
                    ${this.currentMode === 'story' ? `Fase ${levelData.id}: ${levelData.title}` : 'Modo Ataque de Tempo'}
                  </h3>
                  <p class="text-xs text-slate-300">
                    ${this.currentMode === 'story' ? levelData.description : 'Combine morfemas rapidamente para obter a maior pontuação!'}
                  </p>
                </div>
              </div>

              ${this.currentMode === 'arcade' ? `
                <div class="bg-amber-500/20 border border-amber-500/50 px-4 py-2 rounded-xl text-center">
                  <span class="text-xs text-amber-300 font-bold block">TEMPO</span>
                  <span id="arcade-timer" class="text-2xl font-game text-amber-400">${this.arcadeTimeLeft}s</span>
                </div>
              ` : `
                <div class="flex items-center gap-2 bg-slate-900/60 px-3 py-1.5 rounded-xl border border-slate-700">
                  <span class="text-xs text-slate-400 font-bold">Objetivos:</span>
                  <div class="flex gap-1.5">
                    ${levelData.targetWords.map(w => {
                      const done = this.levelCompletedWords.includes(w);
                      return `<span class="text-xs px-2 py-0.5 rounded ${done ? 'bg-emerald-500/20 text-emerald-400 border border-emerald-500/40 line-through' : 'bg-slate-700 text-slate-300'} font-bold">${w}</span>`;
                    }).join('')}
                  </div>
                </div>
              `}
            </div>

            <!-- MESA DE MONTAGEM / PAINEL DA FORJA -->
            <div class="bg-slate-800/90 border-2 border-slate-700 rounded-3xl p-4 sm:p-6 shadow-2xl relative">
              <div class="text-center mb-3">
                <span class="text-xs font-bold text-slate-400 tracking-wider uppercase">Painel de Forja de Palavras</span>
              </div>

              <!-- SLOTS DE ENCAIXE -->
              <div class="grid grid-cols-3 gap-2 sm:gap-4 my-4 max-w-xl mx-auto">
                <!-- Slot Prefixo -->
                <div id="slot-prefix" onclick="game.clearSlot('prefix')" class="slot-box bg-slate-950 border-2 border-dashed border-blue-500/50 hover:border-blue-400 rounded-2xl h-24 sm:h-28 flex flex-col items-center justify-center p-2 cursor-pointer transition relative group">
                  <span class="text-[10px] sm:text-xs font-bold text-blue-400 uppercase tracking-wider mb-1">1. PREFIXO</span>
                  <div id="slot-prefix-content" class="text-center font-game text-blue-300 text-base sm:text-lg">
                    <span class="text-slate-600 text-xs font-sans font-normal">Clique p/ Selecionar</span>
                  </div>
                </div>

                <!-- Slot Radical -->
                <div id="slot-root" onclick="game.clearSlot('root')" class="slot-box bg-slate-950 border-2 border-dashed border-emerald-500/50 hover:border-emerald-400 rounded-2xl h-24 sm:h-28 flex flex-col items-center justify-center p-2 cursor-pointer transition relative group">
                  <span class="text-[10px] sm:text-xs font-bold text-emerald-400 uppercase tracking-wider mb-1">2. RADICAL</span>
                  <div id="slot-root-content" class="text-center font-game text-emerald-300 text-base sm:text-lg">
                    <span class="text-slate-600 text-xs font-sans font-normal">Obrigatório</span>
                  </div>
                </div>

                <!-- Slot Sufixo -->
                <div id="slot-suffix" onclick="game.clearSlot('suffix')" class="slot-box bg-slate-950 border-2 border-dashed border-amber-500/50 hover:border-amber-400 rounded-2xl h-24 sm:h-28 flex flex-col items-center justify-center p-2 cursor-pointer transition relative group">
                  <span class="text-[10px] sm:text-xs font-bold text-amber-400 uppercase tracking-wider mb-1">3. SUFIXO</span>
                  <div id="slot-suffix-content" class="text-center font-game text-amber-300 text-base sm:text-lg">
                    <span class="text-slate-600 text-xs font-sans font-normal">Clique p/ Selecionar</span>
                  </div>
                </div>
              </div>

              <!-- BOTÃO DE FORJAR -->
              <div class="text-center mt-4">
                <button id="forge-btn" onclick="game.tryForge()" class="btn-bounce bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-400 hover:to-amber-500 text-slate-950 font-game text-lg sm:text-xl px-8 py-3 rounded-2xl shadow-lg disabled:opacity-40 disabled:cursor-not-allowed">
                  <i class="fa-solid fa-hammer mr-2"></i> FORJAR PALAVRA!
                </button>
              </div>
            </div>

            <!-- BANCO DE MORFEMAS (ESTEIRA) -->
            <div class="bg-slate-800 p-4 rounded-2xl border border-slate-700 space-y-4">
              <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider text-center">Blocos de Morfemas Disponíveis</h4>
              
              <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Coluna Prefixos -->
                <div class="space-y-2 bg-slate-900/50 p-3 rounded-xl border border-blue-900/30">
                  <span class="text-xs font-bold text-blue-400 block mb-1">Prefixos (Início)</span>
                  <div class="flex flex-wrap gap-2">
                    ${availablePrefixes.map(p => `
                      <button onclick="game.selectMorpheme('prefix', '${p.id}')" class="morpheme-card bg-blue-600 hover:bg-blue-500 text-white font-game text-sm px-3 py-2 rounded-xl shadow border border-blue-400/40">
                        ${p.text}
                      </button>
                    `).join('')}
                  </div>
                </div>

                <!-- Coluna Radicais -->
                <div class="space-y-2 bg-slate-900/50 p-3 rounded-xl border border-emerald-900/30">
                  <span class="text-xs font-bold text-emerald-400 block mb-1">Radicais (Base)</span>
                  <div class="flex flex-wrap gap-2">
                    ${availableRoots.map(r => `
                      <button onclick="game.selectMorpheme('root', '${r.id}')" class="morpheme-card bg-emerald-600 hover:bg-emerald-500 text-white font-game text-sm px-3 py-2 rounded-xl shadow border border-emerald-400/40">
                        ${r.text}
                      </button>
                    `).join('')}
                  </div>
                </div>

                <!-- Coluna Sufixos -->
                <div class="space-y-2 bg-slate-900/50 p-3 rounded-xl border border-amber-900/30">
                  <span class="text-xs font-bold text-amber-400 block mb-1">Sufixos (Fim)</span>
                  <div class="flex flex-wrap gap-2">
                    ${availableSuffixes.map(s => `
                      <button onclick="game.selectMorpheme('suffix', '${s.id}')" class="morpheme-card bg-amber-600 hover:bg-amber-500 text-white font-game text-sm px-3 py-2 rounded-xl shadow border border-amber-400/40">
                        ${s.text}
                      </button>
                    `).join('')}
                  </div>
                </div>
              </div>
            </div>
          </div>
        `;

        this.updateForgeSlotsUI();
      }

      selectMorpheme(type, id) {
        sound.playClick();
        if (type === 'prefix') {
          this.selectedPrefix = MORPHEMES.prefixes.find(p => p.id === id);
        } else if (type === 'root') {
          this.selectedRoot = MORPHEMES.roots.find(r => r.id === id);
        } else if (type === 'suffix') {
          this.selectedSuffix = MORPHEMES.suffixes.find(s => s.id === id);
        }
        this.updateForgeSlotsUI();
      }

      clearSlot(type) {
        sound.playClick();
        if (type === 'prefix') this.selectedPrefix = null;
        if (type === 'root') this.selectedRoot = null;
        if (type === 'suffix') this.selectedSuffix = null;
        this.updateForgeSlotsUI();
      }

      updateForgeSlotsUI() {
        const prefixContent = document.getElementById('slot-prefix-content');
        const rootContent = document.getElementById('slot-root-content');
        const suffixContent = document.getElementById('slot-suffix-content');
        const forgeBtn = document.getElementById('forge-btn');

        if (prefixContent) {
          prefixContent.innerHTML = this.selectedPrefix 
            ? `<span class="bg-blue-600 text-white px-2.5 py-1 rounded-lg font-bold">${this.selectedPrefix.text}</span>` 
            : `<span class="text-slate-600 text-xs font-sans">Clique p/ Selecionar</span>`;
        }

        if (rootContent) {
          rootContent.innerHTML = this.selectedRoot 
            ? `<span class="bg-emerald-600 text-white px-2.5 py-1 rounded-lg font-bold">${this.selectedRoot.text}</span>` 
            : `<span class="text-slate-600 text-xs font-sans">Obrigatório</span>`;
        }

        if (suffixContent) {
          suffixContent.innerHTML = this.selectedSuffix 
            ? `<span class="bg-amber-600 text-white px-2.5 py-1 rounded-lg font-bold">${this.selectedSuffix.text}</span>` 
            : `<span class="text-slate-600 text-xs font-sans">Clique p/ Selecionar</span>`;
        }

        // Ativar/Desativar botão de forja (Exige ao menos o Radical e mais um elemento)
        if (forgeBtn) {
          const isValidToTry = this.selectedRoot && (this.selectedPrefix || this.selectedSuffix);
          forgeBtn.disabled = !isValidToTry;
          if (isValidToTry) {
            forgeBtn.classList.add('forge-ready');
          } else {
            forgeBtn.classList.remove('forge-ready');
          }
        }
      }

      /* ==========================================================================
         LÓGICA DE FORJA E VALIDAÇÃO DE PALAVRAS
         ========================================================================== */
      tryForge() {
        if (!this.selectedRoot) return;

        // Montar a chave de busca
        let keyParts = [];
        if (this.selectedPrefix) keyParts.push(this.selectedPrefix.text.replace('-', ''));
        keyParts.push(this.selectedRoot.base);
        if (this.selectedSuffix) keyParts.push(this.selectedSuffix.text.replace('-', ''));

        const keyAttempt = keyParts.join('-');

        // Tentar encontrar correspondência no dicionário
        let matchedEntry = null;

        // Procura por combinações exatas ou parciais do dicionário
        for (let dictKey in VALID_DICTIONARY) {
          const dictClean = dictKey.replace(/-/g, '').toLowerCase();
          const attemptClean = keyAttempt.replace(/-/g, '').toLowerCase();

          if (dictClean === attemptClean) {
            matchedEntry = VALID_DICTIONARY[dictKey];
            break;
          }
        }

        if (matchedEntry) {
          sound.playForge();
          this.handleSuccessfulForge(matchedEntry);
        } else {
          sound.playError();
          this.showToast('Combinação inválida na língua portuguesa!', 'error');
        }
      }

      handleSuccessfulForge(entry) {
        // Calcular Pontos
        let pointsEarned = entry.points;
        let coinsEarned = Math.floor(pointsEarned / 2);

        this.addScore(pointsEarned);
        this.addCoins(coinsEarned);

        if (this.currentMode === 'story') {
          const levelData = STORY_LEVELS[this.currentLevelIndex];
          if (levelData.targetWords.includes(entry.word) && !this.levelCompletedWords.includes(entry.word)) {
            this.levelCompletedWords.push(entry.word);
          }
        }

        this.resetSlots();
        this.renderForgeUI();

        // Abrir Quiz de Significado para bônus x2
        this.triggerQuizModal(entry);
      }

      /* ==========================================================================
         MINI-QUIZ DE SIGNIFICADO (BÔNUS X2)
         ========================================================================== */
      triggerQuizModal(entry) {
        const modal = document.getElementById('quiz-modal');
        const wordEl = document.getElementById('quiz-word');
        const optionsEl = document.getElementById('quiz-options');
        const feedbackEl = document.getElementById('quiz-feedback');

        wordEl.innerText = entry.word;
        feedbackEl.innerText = '';

        // Gerar 2 opções incorretas aleatórias
        const wrongMeanings = [
          'Relativo a um estado de estagnação sintática.',
          'Ação de transformar morfemas em adjetivos simples.',
          'Que se move no sentido oposto ao tempo pré-definido.',
          'Processo de separação de radicais de uma frase.',
          'Qualidade daquilo que não possui estrutura vocabular.'
        ];

        let choices = [
          { text: entry.meaning, correct: true },
          { text: wrongMeanings[Math.floor(Math.random() * wrongMeanings.length)], correct: false },
          { text: wrongMeanings[(Math.floor(Math.random() * wrongMeanings.length) + 1) % wrongMeanings.length], correct: false }
        ];

        // Embaralhar opções
        choices.sort(() => Math.random() - 0.5);

        optionsEl.innerHTML = choices.map((c, i) => `
          <button onclick="game.answerQuiz(${c.correct}, ${entry.points})" class="btn-bounce w-full bg-slate-700 hover:bg-slate-600 border border-slate-600 text-left p-3.5 rounded-xl font-semibold text-sm text-slate-200 hover:text-white transition flex items-center justify-between">
            <span>${c.text}</span>
            <i class="fa-solid fa-chevron-right text-slate-400 text-xs"></i>
          </button>
        `).join('');

        modal.classList.remove('hidden');
      }

      answerQuiz(isCorrect, basePoints) {
        const modal = document.getElementById('quiz-modal');
        const feedbackEl = document.getElementById('quiz-feedback');

        if (isCorrect) {
          sound.playVictory();
          feedbackEl.className = "text-center text-sm font-bold text-emerald-400";
          feedbackEl.innerText = "¡Excelente! Bônus de x2 Moedas aplicado!";
          this.addCoins(Math.floor(basePoints / 2)); // Bônus extra
        } else {
          sound.playError();
          feedbackEl.className = "text-center text-sm font-bold text-red-400";
          feedbackEl.innerText = "Ops! Resposta incorreta, mas você ainda mantém os pontos da forja.";
        }

        setTimeout(() => {
          modal.classList.add('hidden');
          this.checkLevelCompletion();
        }, 1200);
      }

      checkLevelCompletion() {
        if (this.currentMode === 'story') {
          const levelData = STORY_LEVELS[this.currentLevelIndex];
          if (this.levelCompletedWords.length >= levelData.targetWords.length) {
            this.storyProgress[levelData.id] = true;
            localStorage.setItem('sq_progress', JSON.stringify(this.storyProgress));
            this.showLevelSuccessModal(levelData);
          }
        }
      }

      showLevelSuccessModal(levelData) {
        sound.playVictory();
        const container = document.getElementById('app-container');
        container.innerHTML = `
          <div class="bg-slate-800 border-4 border-emerald-500 rounded-3xl p-8 text-center max-w-md mx-auto space-y-6 shadow-2xl animate-fade-in">
            <div class="text-5xl text-emerald-400">
              <i class="fa-solid fa-circle-check"></i>
            </div>
            <div>
              <h2 class="text-3xl font-game text-white">Fase Concluída!</h2>
              <p class="text-slate-300 text-sm mt-1">Você restaurou as palavras da Fase ${levelData.id}.</p>
            </div>

            <div class="flex gap-3 justify-center">
              <button onclick="game.startStoryMenu()" class="btn-bounce bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold px-6 py-3 rounded-xl">
                Continuar
              </button>
            </div>
          </div>
        `;
      }

      showToast(message, type = 'info') {
        const toast = document.createElement('div');
        toast.className = `fixed bottom-6 left-1/2 -translate-x-1/2 px-4 py-2.5 rounded-2xl font-bold text-sm shadow-2xl z-50 transition transform animate-bounce ${type === 'error' ? 'bg-red-500 text-white' : 'bg-amber-500 text-slate-950'}`;
        toast.innerHTML = `<i class="fa-solid ${type === 'error' ? 'fa-circle-exclamation' : 'fa-circle-info'} mr-2"></i>${message}`;
        document.body.appendChild(toast);

        setTimeout(() => {
          toast.remove();
        }, 2200);
      }
    }

    // Inicializar o Jogo ao carregar
    let game;
    window.addEventListener('DOMContentLoaded', () => {
      game = new GameEngine();
    });
  </script>
</body>
</html>

