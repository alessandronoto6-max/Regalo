<!DOCTYPE html>  
<html lang="it">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Viaggio verso il Polo Nord — 8 Mesi Insieme</title>  
  <!-- Tailwind CSS -->  
  <script src="https://cdn.tailwindcss.com"></script>  
  <!-- Google Fonts cartoon e fiabeschi -->  
  <link rel="preconnect" href="https://fonts.googleapis.com" />  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
  <link  
    href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;700;800&family=Fredoka:wght@400;500;600;700&family=Pacifico&display=swap"  
    rel="stylesheet"  
  />  
  <script>  
    tailwind.config = {  
      theme: {  
        extend: {  
          colors: {  
            night: '#1b3a6b',  
            nightmid: '#2d5aa0',  
            aurora: '#4ef2c2',  
            aurorapink: '#ff85b3',  
            candy: '#ff4d6d',  
            candydark: '#cc2948',  
            gold: '#ffd166',  
            golddark: '#d9a429',  
            snow: '#f8fbff',  
            wood: '#a46434',  
            wooddark: '#6e3f1c',  
            pine: '#18a86b',  
          },  
          fontFamily: {  
            display: ['"Baloo 2"', 'cursive', 'sans-serif'],  
            script: ['Pacifico', 'cursive', 'sans-serif'],  
            sans: ['Fredoka', 'system-ui', 'sans-serif'],  
          },  
        },  
      },  
    };  
  </script>  
  <style>  
    /* Sfondo cielo notturno luminoso con sfumatura fiabesca */  
    body {  
      background: linear-gradient(180deg, #1b3a6b 0%, #2d5aa0 45%, #3c7dc4 80%, #8cd3ff 100%);  
      color: #1b3a6b;  
      font-family: 'Fredoka', system-ui, sans-serif;  
      min-height: 100vh;  
      overflow-x: hidden;  
      -webkit-tap-highlight-color: transparent;  
    }  
  
    /* Canvas fiocchi di neve */  
    #snow-canvas {  
      position: fixed;  
      inset: 0;  
      width: 100%;  
      height: 100%;  
      pointer-events: none;  
      z-index: 1;  
    }  
  
    /* Aurora boreale animata sullo sfondo */  
    .aurora-ribbon {  
      position: fixed;  
      top: -10%;  
      left: -15%;  
      width: 130%;  
      height: 45vh;  
      pointer-events: none;  
      z-index: 0;  
      opacity: 0.45;  
      filter: blur(42px);  
      background:  
        radial-gradient(ellipse 60% 45% at 25% 50%, #4ef2c2 0%, transparent 70%),  
        radial-gradient(ellipse 55% 40% at 75% 40%, #ff85b3 0%, transparent 70%);  
      animation: auroraFloat 11s ease-in-out infinite alternate;  
    }  
    @keyframes auroraFloat {  
      0% { transform: translateX(-3%) translateY(0) rotate(-2deg) scale(1); }  
      100% { transform: translateX(4%) translateY(18px) rotate(2deg) scale(1.06); }  
    }  
  
    #app-wrapper {  
      position: relative;  
      z-index: 2;  
    }  
  
    /* Pulsanti gommosi cartoon 3D */  
    .btn-candy {  
      background: linear-gradient(180deg, #ff6b86 0%, #ff4d6d 100%);  
      color: #ffffff;  
      border: 3px solid #f8fbff;  
      box-shadow: 0 6px 0 #c0213f, 0 12px 24px rgba(0, 0, 0, 0.28);  
      transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.14s ease;  
    }  
    .btn-candy:hover { transform: translateY(-2px) scale(1.02); }  
    .btn-candy:active {  
      transform: translateY(4px) scale(0.98);  
      box-shadow: 0 2px 0 #c0213f, 0 4px 10px rgba(0, 0, 0, 0.22);  
    }  
  
    .btn-gold {  
      background: linear-gradient(180deg, #ffe08a 0%, #ffd166 100%);  
      color: #4a2e00;  
      border: 3px solid #f8fbff;  
      box-shadow: 0 6px 0 #c9971c, 0 12px 22px rgba(0, 0, 0, 0.22);  
      transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.14s ease;  
    }  
    .btn-gold:hover { transform: translateY(-2px) scale(1.02); }  
    .btn-gold:active {  
      transform: translateY(4px) scale(0.98);  
      box-shadow: 0 2px 0 #c9971c;  
    }  
  
    .btn-aurora {  
      background: linear-gradient(180deg, #6cf7cf 0%, #24c496 100%);  
      color: #0b3a30;  
      border: 3px solid #f8fbff;  
      box-shadow: 0 6px 0 #148565, 0 10px 20px rgba(0, 0, 0, 0.22);  
      transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.14s ease;  
    }  
    .btn-aurora:hover { transform: translateY(-2px) scale(1.02); }  
    .btn-aurora:active {  
      transform: translateY(4px) scale(0.98);  
      box-shadow: 0 2px 0 #148565;  
    }  
  
    /* Card stile sticker cartoon */  
    .sticker-card {  
      background: #f8fbff;  
      border: 4px solid #ffffff;  
      border-radius: 2rem;  
      box-shadow: 0 12px 0 rgba(27, 58, 107, 0.2), 0 22px 40px rgba(10, 24, 52, 0.3);  
    }  
  
    /* Cartello di legno innevato */  
    .wood-board {  
      background: linear-gradient(180deg, #b8733b 0%, #945626 100%);  
      border: 4px solid #f8fbff;  
      border-radius: 1.75rem;  
      box-shadow: 0 8px 0 #613514, 0 18px 30px rgba(0, 0, 0, 0.3);  
      color: #fff9ef;  
    }  
  
    /* Transizioni tra schermate */  
    .stage-panel {  
      display: none;  
      opacity: 0;  
      transform: translateY(14px) scale(0.98);  
      transition: opacity 0.4s ease, transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);  
    }  
    .stage-panel.active { display: block; }  
    .stage-panel.visible { opacity: 1; transform: translateY(0) scale(1); }  
  
    /* Lucine natalizie */  
    .light-bulb {  
      animation: twinkle 1.8s infinite alternate ease-in-out;  
    }  
    .light-bulb:nth-child(even) { animation-delay: 0.9s; }  
    @keyframes twinkle {  
      0% { opacity: 0.65; transform: scale(0.9); }  
      100% { opacity: 1; transform: scale(1.12); filter: brightness(1.25); }  
    }  
  
    /* Fumo dal comignolo nella copertina */  
    .smoke-puff {  
      animation: smokeRise 3.2s infinite ease-out;  
      transform-origin: center;  
    }  
    .smoke-puff:nth-child(2) { animation-delay: 1s; }  
    .smoke-puff:nth-child(3) { animation-delay: 2s; }  
    @keyframes smokeRise {  
      0% { transform: translate(0, 0) scale(0.6); opacity: 0.85; }  
      100% { transform: translate(12px, -32px) scale(1.55); opacity: 0; }  
    }  
  
    /* Mappa interattiva del Polo Nord */  
    .map-viewport {  
      position: relative;  
      width: 100%;  
      max-width: 460px;  
      margin: 0 auto;  
      border-radius: 2rem;  
      border: 4px solid #f8fbff;  
      box-shadow: 0 14px 0 rgba(16, 40, 82, 0.35), 0 24px 44px rgba(0, 0, 0, 0.35);  
      overflow: hidden;  
      background: linear-gradient(180deg, #1b3a6b 0%, #2d5aa0 28%, #5ca8e6 64%, #dff4ff 100%);  
      aspect-ratio: 360 / 820;  
    }  
  
    /* Tappe cliccabili sulla mappa */  
    .map-stop-btn {  
      position: absolute;  
      transform: translate(-50%, -50%);  
      z-index: 15;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      background: none;  
      border: none;  
      cursor: pointer;  
      padding: 0;  
      transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1);  
    }  
    .map-stop-btn:hover { transform: translate(-50%, -54%) scale(1.08); }  
    .map-stop-btn:active { transform: translate(-50%, -46%) scale(0.95); }  
  
    .stop-bubble {  
      width: 52px;  
      height: 52px;  
      border-radius: 999px;  
      background: #f8fbff;  
      border: 3.5px solid #ffd166;  
      box-shadow: 0 5px 0 rgba(27, 58, 107, 0.28), 0 10px 18px rgba(0, 0, 0, 0.25);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-size: 1.5rem;  
      position: relative;  
      transition: background 0.25s ease, border-color 0.25s ease;  
    }  
    .map-stop-btn.is-visited .stop-bubble {  
      background: linear-gradient(180deg, #ffe08a 0%, #ffd166 100%);  
      border-color: #f8fbff;  
    }  
    .map-stop-btn.is-current .stop-bubble {  
      background: linear-gradient(180deg, #ff6b86 0%, #ff4d6d 100%);  
      border-color: #f8fbff;  
      animation: stopPulse 1.6s infinite ease-in-out;  
    }  
    @keyframes stopPulse {  
      0%, 100% { box-shadow: 0 5px 0 #c0213f, 0 0 0 0 rgba(255, 77, 109, 0.55); }  
      50% { box-shadow: 0 5px 0 #c0213f, 0 0 0 10px rgba(255, 77, 109, 0); }  
    }  
  
    .stop-num {  
      position: absolute;  
      top: -6px;  
      right: -6px;  
      width: 21px;  
      height: 21px;  
      border-radius: 999px;  
      background: #ff4d6d;  
      color: #fff;  
      border: 2px solid #fff;  
      font-family: 'Baloo 2', cursive;  
      font-size: 0.72rem;  
      font-weight: 800;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
    }  
    .map-stop-btn.is-visited .stop-num { background: #18a86b; }  
  
    .stop-tag {  
      margin-top: 4px;  
      padding: 2px 8px;  
      border-radius: 999px;  
      background: rgba(27, 58, 107, 0.88);  
      color: #f8fbff;  
      border: 1.5px solid rgba(255, 255, 255, 0.75);  
      font-size: 10px;  
      font-weight: 700;  
      white-space: nowrap;  
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.25);  
    }  
  
    /* Segnalino animato Slitta / Cuoricino natalizio che si sposta sulla mappa */  
    #sleigh-marker {  
      position: absolute;  
      z-index: 25;  
      transform: translate(-50%, -115%);  
      transition: left 0.85s cubic-bezier(0.34, 1.32, 0.64, 1), top 0.85s cubic-bezier(0.34, 1.32, 0.64, 1);  
      pointer-events: none;  
      filter: drop-shadow(0 6px 8px rgba(0, 0, 0, 0.35));  
    }  
    .sleigh-bob {  
      animation: sleighBob 1.8s ease-in-out infinite;  
    }  
    @keyframes sleighBob {  
      0%, 100% { transform: translateY(0px) rotate(-3deg); }  
      50% { transform: translateY(-6px) rotate(3deg); }  
    }  
  
    /* Polaroid flip 3D con nastro adesivo (washi tape) */  
    .polaroid-scene { perspective: 1000px; }  
    .polaroid-card {  
      position: relative;  
      width: 100%;  
      aspect-ratio: 4 / 5;  
      transform-style: preserve-3d;  
      transition: transform 0.7s cubic-bezier(0.34, 1.56, 0.64, 1);  
      cursor: pointer;  
    }  
    .polaroid-card.is-flipped { transform: rotateY(180deg); }  
    .polaroid-face {  
      position: absolute;  
      inset: 0;  
      backface-visibility: hidden;  
      -webkit-backface-visibility: hidden;  
      border-radius: 1rem;  
    }  
    .polaroid-back { transform: rotateY(180deg); }  
  
    .washi-tape {  
      position: absolute;  
      top: -10px;  
      left: 50%;  
      transform: translateX(-50%) rotate(-3deg);  
      width: 72px;  
      height: 20px;  
      border-radius: 3px;  
      opacity: 0.92;  
      z-index: 20;  
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.16);  
    }  
  
    /* Pioggia di stelline e cuoricini */  
    @keyframes confettiDrop {  
      0% { transform: translateY(-20px) rotate(0deg) scale(0.6); opacity: 0; }  
      18% { opacity: 1; }  
      100% { transform: translateY(150px) rotate(360deg) scale(1.3); opacity: 0; }  
    }  
    .confetti-star {  
      position: absolute;  
      pointer-events: none;  
      animation: confettiDrop 1.7s ease-out forwards;  
      font-size: 1.5rem;  
      z-index: 40;  
    }  
  
    /* Pergamena calda per la lettera finale */  
    .letter-parchment {  
      background: linear-gradient(180deg, #fff9ec 0%, #fff1d6 100%);  
      border: 4px solid #ffd166;  
      border-radius: 2rem;  
      box-shadow: 0 12px 0 rgba(217, 164, 41, 0.35), 0 22px 42px rgba(0, 0, 0, 0.28);  
    }  
  </style>  
</head>  
<body class="antialiased selection:bg-gold selection:text-night">  
  <!-- Aurora boreale cartoon -->  
  <div class="aurora-ribbon" aria-hidden="true"></div>  
  
  <!-- Canvas fiocchi di neve -->  
  <canvas id="snow-canvas" aria-hidden="true"></canvas>  
  
  <!-- Audio opzionale -->  
  <audio id="bg-music" loop preload="none"></audio>  
  
  <div id="app-wrapper" class="min-h-screen flex flex-col">  
    <!-- Lucine natalizie in alto -->  
    <div class="w-full overflow-hidden pointer-events-none select-none flex justify-center gap-5 sm:gap-8 pt-2 pb-1" aria-hidden="true">  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-candy shadow-[0_0_12px_#ff4d6d]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-gold shadow-[0_0_12px_#ffd166]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-aurora shadow-[0_0_12px_#4ef2c2]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-aurorapink shadow-[0_0_12px_#ff85b3]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-candy shadow-[0_0_12px_#ff4d6d]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-gold shadow-[0_0_12px_#ffd166]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-aurora shadow-[0_0_12px_#4ef2c2]"></span>  
      <span class="light-bulb w-3.5 h-3.5 rounded-full bg-aurorapink shadow-[0_0_12px_#ff85b3]"></span>  
    </div>  
  
    <!-- Header fisso e leggero -->  
    <header class="w-full max-w-3xl mx-auto px-4 pt-1 pb-2 flex items-center justify-between gap-2">  
      <button  
        id="edit-toggle-btn"  
        type="button"  
        class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full text-xs font-bold text-night bg-snow border-2 border-white shadow-md hover:scale-105 active:scale-95 transition"  
      >  
        <span>⚙️</span>  
        <span>Modifica</span>  
      </button>  
  
      <!-- Barra progresso tappe scoperte (visibile dalla mappa in poi) -->  
      <div id="map-progress-pill" class="hidden items-center gap-2 px-3.5 py-1.5 rounded-full bg-night/80 border-2 border-aurora/60 text-snow text-xs font-bold shadow-md backdrop-blur-sm">  
        <span>✨</span>  
        <span id="map-progress-text">Tappe scoperte: 0 / 8</span>  
      </div>  
  
      <button  
        id="music-toggle-btn"  
        type="button"  
        class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full text-xs font-bold text-night bg-snow border-2 border-white shadow-md hover:scale-105 active:scale-95 transition"  
      >  
        <span id="music-icon">🎵</span>  
        <span id="music-label">Musica</span>  
      </button>  
    </header>  
  
    <main class="flex-1 w-full max-w-3xl mx-auto px-4 pb-12 pt-1 flex flex-col justify-center">  
      <!-- 1. COPERTINA -->  
      <section id="stage-0" class="stage-panel active visible text-center py-3 sm:py-6">  
        <div class="sticker-card px-5 py-7 sm:px-9 sm:py-10 relative overflow-hidden">  
          <!-- Illustrazione SVG cartoon: Casetta del Polo Nord, aurora, luna sorridente e fumo -->  
          <div class="w-full max-w-[320px] mx-auto mb-4">  
            <svg viewBox="0 0 320 185" class="w-full h-auto drop-shadow-md" aria-hidden="true">  
              <defs>  
                <linearGradient id="coverSky" x1="0" y1="0" x2="0" y2="1">  
                  <stop offset="0%" stop-color="#1b3a6b" />  
                  <stop offset="100%" stop-color="#2d6bb4" />  
                </linearGradient>  
              </defs>  
              <rect x="6" y="6" width="308" height="173" rx="30" fill="url(#coverSky)" />  
              <!-- Aurora boreale -->  
              <path d="M18 68 Q95 22 175 56 T302 42" fill="none" stroke="#4ef2c2" stroke-width="14" stroke-linecap="round" opacity="0.45" />  
              <path d="M24 82 Q115 36 195 66 T300 58" fill="none" stroke="#ff85b3" stroke-width="8" stroke-linecap="round" opacity="0.4" />  
              <!-- Luna sorridente -->  
              <circle cx="62" cy="48" r="20" fill="#ffd166" />  
              <circle cx="56" cy="44" r="2.2" fill="#8f5d00" />  
              <circle cx="68" cy="44" r="2.2" fill="#8f5d00" />  
              <path d="M56 52 Q62 57 68 52" fill="none" stroke="#8f5d00" stroke-width="2" stroke-linecap="round" />  
              <!-- Stelline -->  
              <text x="256" y="38" font-size="14" fill="#ffd166">✦</text>  
              <text x="220" y="28" font-size="10" fill="#ffffff">★</text>  
              <text x="128" y="32" font-size="12" fill="#4ef2c2">✦</text>  
              <!-- Collina di neve -->  
              <path d="M6 135 Q92 98 170 124 T314 118 L314 150 Q314 179 284 179 L36 179 Q6 179 6 150 Z" fill="#f8fbff" />  
              <!-- Pino sx -->  
              <polygon points="56,94 34,132 78,132" fill="#128c58" />  
              <polygon points="56,74 38,108 74,108" fill="#18a86b" />  
              <rect x="51" y="132" width="10" height="14" rx="3" fill="#6e3f1c" />  
              <!-- Pino dx -->  
              <polygon points="264,96 242,134 286,134" fill="#128c58" />  
              <polygon points="264,76 246,110 282,110" fill="#18a86b" />  
              <rect x="259" y="134" width="10" height="14" rx="3" fill="#6e3f1c" />  
              <!-- Comignolo e fumo -->  
              <rect x="184" y="68" width="14" height="24" rx="3" fill="#a46434" />  
              <g fill="#ffffff">  
                <circle class="smoke-puff" cx="191" cy="64" r="7" />  
                <circle class="smoke-puff" cx="194" cy="58" r="8" />  
                <circle class="smoke-puff" cx="188" cy="60" r="6" />  
              </g>  
              <!-- Casetta di legno del Polo Nord -->  
              <rect x="122" y="102" width="76" height="48" rx="8" fill="#ff4d6d" />  
              <polygon points="112,104 160,64 208,104" fill="#a46434" />  
              <path d="M112 104 L160 64 L208 104 Q190 112 176 100 Q160 114 144 100 Q130 112 112 104 Z" fill="#f8fbff" />  
              <rect x="149" y="120" width="22" height="30" rx="11" fill="#6e3f1c" />  
              <circle cx="165" cy="136" r="2.2" fill="#ffd166" />  
              <rect x="129" y="114" width="13" height="13" rx="3" fill="#ffd166" />  
              <rect x="178" y="114" width="13" height="13" rx="3" fill="#ffd166" />  
            </svg>  
          </div>  
  
          <span id="cover-badge" class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full bg-gold text-night font-extrabold text-xs sm:text-sm uppercase tracking-wider mb-3 shadow-sm"></span>  
          <h1 id="cover-title" class="font-display text-3xl sm:text-5xl font-extrabold text-night leading-tight mb-3"></h1>  
          <p id="cover-subtitle" class="text-sm sm:text-base text-slate-600 max-w-md mx-auto leading-relaxed mb-7 font-medium"></p>  
  
          <button  
            id="btn-start"  
            type="button"  
            class="btn-candy px-8 py-4 rounded-full font-display font-extrabold text-lg sm:text-xl inline-flex items-center gap-2.5"  
          >  
            <span id="cover-cta">Salta sulla slitta!</span>  
            <span aria-hidden="true">🛷</span>  
          </button>  
        </div>  
      </section>  
  
      <!-- 2. PRIMA DI INIZIARE (Cartello di legno innevato) -->  
      <section id="stage-1" class="stage-panel py-4 sm:py-6">  
        <div class="wood-board px-6 py-8 sm:px-10 sm:py-10 relative text-center">  
          <!-- Neve appoggiata sopra il cartello -->  
          <div class="w-40 h-5 bg-snow rounded-full mx-auto -mt-11 mb-5 border-2 border-white shadow-sm" aria-hidden="true"></div>  
  
          <span class="inline-flex items-center gap-2 px-4 py-1 rounded-full bg-gold text-night font-bold text-xs uppercase tracking-wider mb-3">  
            <span>🧭</span>  
            <span>Prima di iniziare</span>  
          </span>  
  
          <h2 id="step1-title" class="font-display text-3xl sm:text-4xl font-extrabold text-white mb-5 drop-shadow"></h2>  
          <div id="step1-body" class="space-y-4 text-sm sm:text-base text-amber-50 leading-relaxed max-w-xl mx-auto font-medium"></div>  
  
          <div class="mt-8 flex flex-col sm:flex-row items-center justify-center gap-3.5">  
            <button  
              type="button"  
              data-goto="0"  
              class="px-5 py-3 rounded-full text-sm font-bold text-wooddark bg-amber-100 border-2 border-white shadow hover:scale-105 transition"  
            >  
              ← Copertina  
            </button>  
            <button  
              type="button"  
              data-goto="2"  
              class="btn-aurora w-full sm:w-auto px-8 py-3.5 rounded-full font-display font-extrabold text-base sm:text-lg inline-flex items-center justify-center gap-2"  
            >  
              <span>Vai alla mappa!</span>  
              <span aria-hidden="true">🗺️</span>  
            </button>  
          </div>  
        </div>  
      </section>  
  
      <!-- 3. LA MAPPA INTERATTIVA DEL POLO NORD -->  
      <section id="stage-2" class="stage-panel py-2 sm:py-4">  
        <div class="text-center mb-4">  
          <h2 id="step2-title" class="font-display text-3xl sm:text-4xl font-extrabold text-white drop-shadow mb-1"></h2>  
          <p id="step2-subtitle" class="text-xs sm:text-sm text-snow/90 max-w-md mx-auto font-medium"></p>  
        </div>  
  
        <!-- Mappa illustrata SVG + sentiero + 8 fermate + slitta mobile -->  
        <div class="map-viewport" id="map-viewport">  
          <!-- Scenario illustrato SVG del Polo Nord -->  
          <svg viewBox="0 0 360 820" class="absolute inset-0 w-full h-full" preserveAspectRatio="xMidYMid slice" aria-hidden="true">  
            <!-- Aurora in alto sulla mappa -->  
            <path d="M-10 92 Q90 25 190 78 T370 54" fill="none" stroke="#4ef2c2" stroke-width="24" stroke-linecap="round" opacity="0.32" />  
            <path d="M-10 118 Q120 48 220 96 T370 76" fill="none" stroke="#ff85b3" stroke-width="14" stroke-linecap="round" opacity="0.28" />  
            <!-- Stelline sparse -->  
            <g fill="#ffd166" opacity="0.9">  
              <circle cx="48" cy="48" r="3" />  
              <circle cx="305" cy="56" r="3.5" />  
              <circle cx="145" cy="36" r="2.5" />  
              <circle cx="240" cy="44" r="2.5" />  
              <circle cx="88" cy="112" r="2" />  
            </g>  
            <!-- Montagne innevate -->  
            <polygon points="-10,235 88,120 190,235" fill="#d7ecff" />  
            <polygon points="88,120 62,152 114,152" fill="#f8fbff" />  
            <polygon points="175,245 278,108 380,245" fill="#c7e4ff" />  
            <polygon points="278,108 248,148 308,148" fill="#f8fbff" />  
  
            <!-- Colline morbide -->  
            <path d="M-10 215 Q120 175 215 210 T370 198 L370 830 L-10 830 Z" fill="#eaf5ff" />  
            <path d="M-10 385 Q130 342 250 382 T370 365 L370 830 L-10 830 Z" fill="#f8fbff" />  
            <path d="M-10 560 Q145 520 265 558 T370 545 L370 830 L-10 830 Z" fill="#e0f2ff" />  
  
            <!-- Villaggio del Polo Nord in cima (Meta Finale) -->  
            <g transform="translate(132, 66)">  
              <rect x="18" y="34" width="60" height="40" rx="6" fill="#ff4d6d" />  
              <polygon points="8,36 48,6 88,36" fill="#a46434" />  
              <path d="M8 36 L48 6 L88 36 Q72 42 58 32 Q48 44 38 32 Q24 42 8 36 Z" fill="#f8fbff" />  
              <rect x="40" y="50" width="16" height="24" rx="8" fill="#6e3f1c" />  
              <rect x="24" y="44" width="10" height="10" rx="2" fill="#ffd166" />  
              <rect x="62" y="44" width="10" height="10" rx="2" fill="#ffd166" />  
              <text x="48" y="6" text-anchor="middle" font-size="18" fill="#ffd166">★</text>  
            </g>  
  
            <!-- Laghetto ghiacciato (zona tappa 2) -->  
            <ellipse cx="95" cy="638" rx="58" ry="26" fill="#7fd3ff" stroke="#f8fbff" stroke-width="5" />  
            <path d="M68 632 L92 630 M110 644 L126 642" stroke="#f8fbff" stroke-width="3" stroke-linecap="round" opacity="0.7" />  
  
            <!-- Igloo dei ricordi (zona tappa 4) -->  
            <g transform="translate(248, 468)">  
              <path d="M0 32 A28 28 0 0 1 56 32 Z" fill="#f8fbff" stroke="#b9dfff" stroke-width="3" />  
              <path d="M18 32 A10 12 0 0 1 38 32 Z" fill="#7bb8e8" />  
            </g>  
  
            <!-- Ponticello di zucchero (zona tappa 5) -->  
            <rect x="148" y="404" width="64" height="14" rx="7" fill="#ff85b3" stroke="#f8fbff" stroke-width="3" />  
  
            <!-- Pini cartoon sparsi -->  
            <g>  
              <polygon points="48,735 28,770 68,770" fill="#18a86b" />  
              <polygon points="48,718 33,746 63,746" fill="#23c983" />  
              <rect x="44" y="770" width="8" height="10" rx="2" fill="#6e3f1c" />  
            </g>  
            <g>  
              <polygon points="310,690 290,726 330,726" fill="#128c58" />  
              <polygon points="310,672 294,700 326,700" fill="#18a86b" />  
              <rect x="306" y="726" width="8" height="10" rx="2" fill="#6e3f1c" />  
            </g>  
            <g>  
              <polygon points="56,515 36,550 76,550" fill="#18a86b" />  
              <polygon points="56,498 41,526 71,526" fill="#23c983" />  
              <rect x="52" y="550" width="8" height="10" rx="2" fill="#6e3f1c" />  
            </g>  
            <g>  
              <polygon points="314,320 296,352 332,352" fill="#128c58" />  
              <polygon points="314,304 300,330 328,330" fill="#18a86b" />  
              <rect x="310" y="352" width="8" height="10" rx="2" fill="#6e3f1c" />  
            </g>  
            <g>  
              <polygon points="44,305 26,338 62,338" fill="#18a86b" />  
              <polygon points="44,289 30,315 58,315" fill="#23c983" />  
              <rect x="40" y="338" width="8" height="10" rx="2" fill="#6e3f1c" />  
            </g>  
  
            <!-- Sentiero tratteggiato dal basso verso la cima -->  
            <path  
              d="M 105 740 C 145 700, 265 700, 250 645 C 235 595, 95 605, 110 545 C 125 485, 270 495, 252 435 C 235 385, 100 390, 114 330 C 128 275, 260 285, 245 225 C 232 175, 150 185, 180 128"  
              fill="none"  
              stroke="#ffd166"  
              stroke-width="10"  
              stroke-linecap="round"  
              stroke-dasharray="4 18"  
            />  
            <path  
              d="M 105 740 C 145 700, 265 700, 250 645 C 235 595, 95 605, 110 545 C 125 485, 270 495, 252 435 C 235 385, 100 390, 114 330 C 128 275, 260 285, 245 225 C 232 175, 150 185, 180 128"  
              fill="none"  
              stroke="#ff4d6d"  
              stroke-width="3.5"  
              stroke-linecap="round"  
              stroke-dasharray="4 18"  
            />  
          </svg>  
  
          <!-- Meta finale cliccabile in cima alla mappa -->  
          <button  
            type="button"  
            data-goto="4"  
            class="absolute left-1/2 -translate-x-1/2 top-[11%] z-20 px-4 py-1.5 rounded-full bg-gold text-night border-2 border-white font-display font-extrabold text-xs shadow-lg hover:scale-105 transition whitespace-nowrap"  
          >  
            🏠 Lettera al Polo Nord  
          </button>  
  
          <!-- Le 8 fermate interattive generate da JS -->  
          <div id="map-stops-layer" class="absolute inset-0"></div>  
  
          <!-- Segnalino animato Slitta/Cuoricino che si sposta tra le tappe -->  
          <div id="sleigh-marker" style="left: 29%; top: 90%;">  
            <div class="sleigh-bob flex flex-col items-center">  
              <div class="w-11 h-11 rounded-full bg-candy border-3 border-white flex items-center justify-center text-2xl shadow-lg">  
                🛷  
              </div>  
              <div class="w-0 h-0 border-l-[6px] border-l-transparent border-r-[6px] border-r-transparent border-t-[8px] border-t-candy -mt-1"></div>  
            </div>  
          </div>  
        </div>  
  
        <!-- Bottoni di navigazione sotto la mappa -->  
        <div class="mt-6 flex flex-wrap items-center justify-center gap-3">  
          <button  
            type="button"  
            data-goto="1"  
            class="px-5 py-2.5 rounded-full text-sm font-bold text-night bg-snow border-2 border-white shadow hover:scale-105 transition"  
          >  
            ← Cartello iniziale  
          </button>  
          <button  
            type="button"  
            data-goto="3"  
            class="btn-candy px-6 py-3 rounded-full font-display font-bold text-base inline-flex items-center gap-2"  
          >  
            <span>Galleria Polaroid</span>  
            <span>📸</span>  
          </button>  
          <button  
            type="button"  
            data-goto="4"  
            class="btn-gold px-6 py-3 rounded-full font-display font-bold text-base inline-flex items-center gap-2"  
          >  
            <span>Lettera finale</span>  
            <span>💌</span>  
          </button>  
        </div>  
      </section>  
  
      <!-- 4. GALLERIA POLAROID (washi tape + flip 3D) -->  
      <section id="stage-3" class="stage-panel py-4 sm:py-6">  
        <div class="text-center mb-7">  
          <span class="inline-flex items-center gap-2 px-4 py-1 rounded-full bg-gold text-night font-bold text-xs uppercase tracking-wider mb-2 shadow">  
            <span>📸</span>  
            <span>Mentre metti insieme i pezzi</span>  
          </span>  
          <h2 id="step3-title" class="font-display text-3xl sm:text-4xl font-extrabold text-white drop-shadow mb-2"></h2>  
          <p id="step3-subtitle" class="text-sm sm:text-base text-snow/90 max-w-md mx-auto font-medium"></p>  
        </div>  
  
        <div id="polaroid-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-7 max-w-xl mx-auto mb-9"></div>  
  
        <div class="flex flex-wrap items-center justify-center gap-3">  
          <button  
            type="button"  
            data-goto="2"  
            class="px-5 py-3 rounded-full text-sm font-bold text-night bg-snow border-2 border-white shadow hover:scale-105 transition"  
          >  
            ← Torna alla mappa  
          </button>  
          <button  
            type="button"  
            data-goto="4"  
            class="btn-gold px-7 py-3.5 rounded-full font-display font-extrabold text-base sm:text-lg inline-flex items-center gap-2"  
          >  
            <span>Apri la Lettera finale</span>  
            <span>💌</span>  
          </button>  
        </div>  
      </section>  
  
      <!-- 5. META FINALE: LA LETTERA AL POLO NORD -->  
      <section id="stage-4" class="stage-panel py-4 sm:py-6">  
        <div class="letter-parchment px-6 py-9 sm:px-11 sm:py-12 max-w-2xl mx-auto relative overflow-hidden">  
          <div class="flex justify-center mb-4">  
            <span class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-candy text-white font-bold text-xs uppercase tracking-wider shadow">  
              <span>🏠</span>  
              <span>Meta Finale • Polo Nord</span>  
            </span>  
          </div>  
  
          <h2 id="letter-title" class="font-script text-3xl sm:text-4xl text-candy text-center mb-6"></h2>  
          <div id="letter-body" class="space-y-4 text-base sm:text-lg leading-relaxed text-amber-950 font-medium"></div>  
          <p id="letter-signature" class="font-script text-2xl sm:text-3xl text-night text-right mt-8"></p>  
  
          <div class="mt-9 pt-7 border-t-4 border-dashed border-gold/70 text-center relative" id="thought-container">  
            <button  
              id="btn-final-thought"  
              type="button"  
              class="btn-gold px-7 py-3.5 rounded-full font-display font-extrabold text-base sm:text-lg inline-flex items-center gap-2"  
            >  
              <span>Un ultimo pensiero</span>  
              <span>✨</span>  
            </button>  
            <div id="final-thought-box" class="hidden mt-6">  
              <p class="text-3xl mb-2">💛 ⭐ 💛</p>  
              <p id="final-thought-text" class="font-display font-extrabold text-xl sm:text-2xl text-night max-w-md mx-auto leading-snug"></p>  
            </div>  
          </div>  
        </div>  
  
        <div class="mt-8 flex flex-wrap items-center justify-center gap-3">  
          <button  
            type="button"  
            data-goto="2"  
            class="px-5 py-2.5 rounded-full text-sm font-bold text-night bg-snow border-2 border-white shadow hover:scale-105 transition"  
          >  
            ← Torna alla mappa  
          </button>  
          <button  
            type="button"  
            data-goto="0"  
            class="btn-aurora px-6 py-2.5 rounded-full font-display font-bold text-sm sm:text-base"  
          >  
            Ricomincia il viaggio ↺  
          </button>  
        </div>  
      </section>  
    </main>  
  
    <footer class="text-center pb-5 px-4 text-xs text-snow/80 font-semibold">  
      Buon Natale e buoni 8 mesi insieme • Viaggio verso il Polo Nord 🎄  
    </footer>  
  </div>  
  
  <!-- MODALE TAPPA DEL VIAGGIO -->  
  <div  
    id="month-modal"  
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-night/75 backdrop-blur-sm"  
    role="dialog"  
    aria-modal="true"  
  >  
    <div class="sticker-card max-w-md w-full overflow-hidden relative" id="month-modal-card">  
      <div class="relative">  
        <div id="modal-photo-container" class="w-full aspect-[4/3] bg-sky-100 overflow-hidden"></div>  
        <button  
          id="close-month-modal"  
          type="button"  
          class="absolute top-3 right-3 w-10 h-10 rounded-full bg-candy text-white border-2 border-white font-extrabold text-xl shadow-lg flex items-center justify-center hover:scale-105 transition"  
          aria-label="Chiudi tappa"  
        >  
          ×  
        </button>  
      </div>  
      <div class="p-6 text-center">  
        <span id="modal-month-badge" class="inline-block px-3.5 py-1 rounded-full bg-gold text-night font-bold text-xs uppercase tracking-wider mb-2"></span>  
        <h3 id="modal-month-title" class="font-display text-2xl sm:text-3xl font-extrabold text-night mb-3"></h3>  
        <p id="modal-month-text" class="text-sm sm:text-base text-slate-700 leading-relaxed font-medium"></p>  
      </div>  
    </div>  
  </div>  
  
  <!-- MODALE MODIFICA RAPIDA (con salvataggio in localStorage) -->  
  <div  
    id="edit-modal"  
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-night/80 backdrop-blur-sm"  
    role="dialog"  
    aria-modal="true"  
  >  
    <div class="sticker-card max-w-lg w-full max-h-[86vh] flex flex-col overflow-hidden">  
      <div class="px-5 py-4 bg-sky-50 border-b-2 border-sky-100 flex items-center justify-between">  
        <div>  
          <h3 class="font-display text-xl font-extrabold text-night">⚙️ Modifica rapida</h3>  
          <p class="text-[11px] text-slate-500 font-medium">Le prove vengono salvate in questo browser (localStorage).</p>  
        </div>  
        <button id="close-edit-modal" type="button" class="w-9 h-9 rounded-full bg-candy text-white font-bold">×</button>  
      </div>  
      <div class="p-5 overflow-y-auto space-y-4 text-sm font-medium">  
        <div>  
          <label class="block text-xs font-bold text-night mb-1">Titolo copertina</label>  
          <input id="edit-cover-title" type="text" class="w-full rounded-xl bg-sky-50 border-2 border-sky-200 px-3 py-2 focus:outline-none focus:border-candy" />  
        </div>  
        <div>  
          <label class="block text-xs font-bold text-night mb-1">Sottotitolo copertina</label>  
          <textarea id="edit-cover-subtitle" rows="2" class="w-full rounded-xl bg-sky-50 border-2 border-sky-200 px-3 py-2 focus:outline-none focus:border-candy"></textarea>  
        </div>  
        <div>  
          <label class="block text-xs font-bold text-night mb-1">Testo "Prima di iniziare" (1 paragrafo per riga)</label>  
          <textarea id="edit-step1-body" rows="3" class="w-full rounded-xl bg-sky-50 border-2 border-sky-200 px-3 py-2 focus:outline-none focus:border-candy"></textarea>  
        </div>  
        <div>  
          <label class="block text-xs font-bold text-night mb-1">Firma della lettera</label>  
          <input id="edit-letter-signature" type="text" class="w-full rounded-xl bg-sky-50 border-2 border-sky-200 px-3 py-2 focus:outline-none focus:border-candy" />  
        </div>  
        <div>  
          <label class="block text-xs font-bold text-night mb-1">Ultimo pensiero finale</label>  
          <textarea id="edit-final-thought" rows="2" class="w-full rounded-xl bg-sky-50 border-2 border-sky-200 px-3 py-2 focus:outline-none focus:border-candy"></textarea>  
        </div>  
      </div>  
      <div class="px-5 py-3.5 bg-sky-50 border-t-2 border-sky-100 flex justify-between items-center gap-2">  
        <button id="reset-edit-btn" type="button" class="text-xs font-bold text-candy hover:underline">Ripristina originali</button>  
        <div class="flex gap-2">  
          <button id="cancel-edit-btn" type="button" class="px-4 py-2 rounded-full text-xs font-bold text-slate-600 bg-white border-2 border-slate-200">Annulla</button>  
          <button id="save-edit-btn" type="button" class="btn-aurora px-5 py-2 rounded-full text-xs font-bold">Salva</button>  
        </div>  
      </div>  
    </div>  
  </div>  
  
  <!-- Toast discreto -->  
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden px-5 py-2.5 rounded-full bg-candy text-white border-2 border-white font-bold text-xs shadow-lg"></div>  
  
  <script>  
    /*************************************************************************  
     *  CONFIGURAZIONE PRINCIPALE — TUTTI I 12 LINK DIRETTI IMGBB INSERITI  
     *************************************************************************/  
    const DEFAULT_CONFIG = {  
      musicUrl: "",  
  
      cover: {  
        badge: "Buon Natale • 8 Mesi Insieme",  
        title: "Viaggio verso il Polo Nord",  
        subtitle: "Sali sulla slitta! Ho creato una mappa illustrata tra i nostri 8 mesi insieme per farti compagnia mentre ricomponi il puzzle.",  
        cta: "Salta sulla slitta!",  
      },  
  
      step1: {  
        title: "Prima di iniziare",  
        paragraphs: [  
          "Ciao amore! Davanti a te hai la scatola con il puzzle scombinato e questo piccolo mondo natalizio pensato solo per te.",  
          "Segui il sentiero sulla mappa verso il Polo Nord: tocca le 8 tappe una alla volta per far muovere la slitta e scoprire una foto e un pensiero dolce di ogni mese!",  
          "Quando vuoi, fai una pausa tra le Polaroid o vola in cima alla Lettera finale."  
        ],  
      },  
  
      step2: {  
        title: "La Mappa del Viaggio",  
        subtitle: "Tocca le fermate lungo il sentiero per far muovere la slitta fino al Polo Nord!",  
        // Coordinate in % posizionate sul sentiero SVG  
        months: [  
          {  
            number: 1,  
            icon: "🌲",  
            stopName: "Partenza dal bosco",  
            date: "Mese 1",  
            title: "L'inizio della magia",  
            text: "amore qui tutto ha avuto inizio.",  
            photo: "[https://i.ibb.co/bgZcsp5Z/b26dc185-f787-45cd-958d-567ce89231b8.jpg](https://i.ibb.co/bgZcsp5Z/b26dc185-f787-45cd-958d-567ce89231b8.jpg)",  
            x: 29, y: 90,  
          },  
          {  
            number: 2,  
            icon: "⛸️",  
            stopName: "Laghetto ghiacciato",  
            date: "Mese 2",  
            title: "Le prime risate",  
            text: "Un'uscita semplice, un messaggio buffo o il momento in cui abbiamo iniziato a non stancarci mai di parlare.",  
            photo: "https://i.ibb.co/93YSNVdm/IMG-5870.jpg",  
            x: 69, y: 79,  
          },  
          {  
            number: 3,  
            icon: "✨",  
            stopName: "Bosco delle lucine",  
            date: "Mese 3",  
            title: "Sempre più complici",  
            text: "Come un sentiero di lucine, ogni giorno insieme diventava un po' più luminoso e bello.",  
            photo: "https://i.ibb.co/bMZ0H4cC/25-EF7-B4-A-66-A4-4-BA3-B699-976-A9-F90-B159.jpg",  
            x: 31, y: 67,  
          },  
          {  
            number: 4,  
            icon: "🏠",  
            stopName: "Igloo dei ricordi",  
            date: "Mese 4",  
            title: "Il nostro rifugio",  
            text: "Un piccolo ricordo di metà percorso che ti porti ancora nel cuore.",  
            photo: "https://i.ibb.co/VYHPtjfN/IMG-6350.jpg",  
            x: 70, y: 54,  
          },  
          {  
            number: 5,  
            icon: "🍭",  
            stopName: "Ponticello di zucchero",  
            date: "Mese 5",  
            title: "Piccole dolcezze",  
            text: "Le cose semplici fatte insieme a te hanno un sapore completamente diverso.",  
            photo: "https://i.ibb.co/k6JLp6SG/IMG-6365.jpg",  
            x: 32, y: 42,  
          },  
          {  
            number: 6,  
            icon: "🌌",  
            stopName: "Osservatorio aurora",  
            date: "Mese 6",  
            title: "Mezzo anno di noi",  
            text: "Sei mesi volati via!",  
            photo: "https://i.ibb.co/99nTWQW6/IMG-6513.jpg",  
            x: 68, y: 31,  
          },  
          {  
            number: 7,  
            icon: "🏔️",  
            stopName: "Montagna di neve",  
            date: "Mese 7",  
            title: "Sempre più in alto",  
            text: "Un pensiero su quanto siamo cresciuti insieme anche nelle piccole cose di ogni giorno.",  
            photo: "[https://i.ibb.co/qFxtqXvX/IMG-6563.jpg](https://i.ibb.co/GfjLZg2D/IMG-7664.jpg)",  
            x: 42, y: 22,  
          },  
          {  
            number: 8,  
            icon: "🎄",  
            stopName: "Piazza del Polo Nord",  
            date: "Mese 8",  
            title: "Il nostro Natale",  
            text: "Eccoci in cima! Otto mesi insieme e il mio posto preferito resta sempre accanto a te.",  
            photo: "[https://i.ibb.co/B29BkKSJ/IMG-6598.jpg](https://i.ibb.co/pjVCZ0BK/65d4e15a-fece-49d3-a606-286db6ba5b22.jpg)",  
            x: 60, y: 17,  
          },  
        ],  
      },  
  
      step3: {  
        title: "Mentre metti insieme i pezzi",  
        subtitle: "Tocca ogni Polaroid per girarla e leggere la dedica nascosta dietro!",  
        polaroids: [  
          {  
            caption: "Il tuo sorriso",  
            photo: "[https://i.ibb.co/B29BkKSJ/IMG-6598.jpg](https://i.ibb.co/B29BkKSJ/IMG-6598.jpg)",  
            backNote: "Adoro quando sorridi all'improvviso: mi cambi la giornata in un secondo.",  
            tape: "#4ef2c2",  
          },  
          {  
            caption: "Noi due",  
            photo: "https://i.ibb.co/prZsZg3t/CC12359-C-3-AFE-4-E43-BC1-A-15-A8990-BCC01.jpg",  
            backNote: "Anche un pomeriggio qualunque con te diventa un ricordo che mi tengo stretto.",  
            tape: "#ff85b3",  
          },  
          {  
            caption: "Un dettaglio",  
            photo: "[https://i.ibb.co/ZRMYz0Lr/283068-E8-473-E-4015-8898-425-EE4-F9-E09-F.jpg](https://i.ibb.co/qFxtqXvX/IMG-6563.jpg)",  
            backNote: "Amore, ogni cosa che tu fai mi fa innamorare sempre di più di te.",  
            tape: "#fdd166",  
          },  
          {  
            caption: "Il nostro puzzle",  
            photo: "[https://i.ibb.co/bMZ0H4cC/25-EF7-B4-A-66-A4-4-BA3-B699-976-A9-F90-B159.jpg](https://i.ibb.co/bMZ0H4cC/25-EF7-B4-A-66-A4-4-BA3-B699-976-A9-F90-B159.jpg)",  
            backNote: "Pezzo dopo pezzo, quello che stiamo costruendo insieme è la parte che preferisco.",  
            tape: "#ff4d6d",  
          },  
        ],  
      },  
  
      letter: {  
        title: "La Lettera al Polo Nord",  
        paragraphs: [  
          "Amore mio,",  
          "siamo arrivati alla fine del nostro viaggio sulla mappa! Otto mesi insieme sembrano volati, ma allo stesso tempo mi sembra di conoscerti da sempre.",  
          "Grazie per la tua dolcezza, per le risate e per il modo in cui rendi speciale ogni momento che viviamo.",  
          "Buon Natale! Non vedo l'ora di aggiungere tanti altri pezzi al nostro puzzle."  
        ],  
        signature: "Sempre tuo, [Il tuo nome]",  
        finalThought: "Ovunque ci porti il prossimo anno, io voglio fare il viaggio insieme a te!",  
      },  
    };  
  
    /*************************************************************************  
     *  STATO E LOGICA INTERATTIVA  
     *************************************************************************/  
    const STORAGE_KEY = "polo_nord_config_v1";  
    let CONFIG = JSON.parse(JSON.stringify(DEFAULT_CONFIG));  
    let currentStage = 0;  
    const visitedStops = new Set();  
  
    function loadSavedOverrides() {  
      try {  
        const raw = localStorage.getItem(STORAGE_KEY);  
        if (!raw) return;  
        const saved = JSON.parse(raw);  
        if (saved.coverTitle) CONFIG.cover.title = saved.coverTitle;  
        if (saved.coverSubtitle) CONFIG.cover.subtitle = saved.coverSubtitle;  
        if (Array.isArray(saved.step1Paragraphs) && saved.step1Paragraphs.length) {  
          CONFIG.step1.paragraphs = saved.step1Paragraphs;  
        }  
        if (saved.letterSignature) CONFIG.letter.signature = saved.letterSignature;  
        if (saved.finalThought) CONFIG.letter.finalThought = saved.finalThought;  
      } catch (e) {  
        // Ignora eventuali errori di localStorage  
      }  
    }  
  
    function showToast(msg) {  
      const toast = document.getElementById("toast");  
      toast.textContent = msg;  
      toast.classList.remove("hidden");  
      clearTimeout(toast._t);  
      toast._t = setTimeout(() => toast.classList.add("hidden"), 2600);  
    }  
  
    function createPhotoElement(src, alt) {  
      const box = document.createElement("div");  
      box.className = "w-full h-full relative bg-gradient-to-br from-sky-200 via-teal-100 to-amber-100 flex items-center justify-center overflow-hidden";  
      const placeholder = document.createElement("div");  
      placeholder.className = "absolute inset-0 flex flex-col items-center justify-center p-4 text-center";  
      placeholder.innerHTML = `  
        <span class="text-4xl mb-1">🎁</span>  
        <span class="font-display font-bold text-sm text-night">Inserisci la tua foto</span>  
        <span class="text-[11px] font-semibold text-night/70 mt-0.5 break-all">${src}</span>  
      `;  
      box.appendChild(placeholder);  
  
      if (src) {  
        const img = document.createElement("img");  
        img.src = src;  
        img.alt = alt;  
        img.className = "w-full h-full object-cover relative z-10";  
        img.onerror = () => { img.style.display = "none"; };  
        box.appendChild(img);  
      }  
      return box;  
    }  
  
    function updateProgressPill() {  
      const pill = document.getElementById("map-progress-pill");  
      const text = document.getElementById("map-progress-text");  
      text.textContent = `Tappe scoperte: ${visitedStops.size} / 8`;  
      if (currentStage === 0) {  
        pill.classList.add("hidden");  
        pill.classList.remove("flex");  
      } else {  
        pill.classList.remove("hidden");  
        pill.classList.add("flex");  
      }  
    }  
  
    function renderMapStops() {  
      const layer = document.getElementById("map-stops-layer");  
      layer.innerHTML = "";  
      CONFIG.step2.months.forEach((m) => {  
        const btn = document.createElement("button");  
        btn.type = "button";  
        btn.className = "map-stop-btn";  
        if (visitedStops.has(m.number)) btn.classList.add("is-visited");  
        btn.style.left = `${m.x}%`;  
        btn.style.top = `${m.y}%`;  
        btn.setAttribute("aria-label", `Tappa ${m.number}: ${m.stopName}`);  
        btn.innerHTML = `  
          <span class="stop-bubble">  
            <span>${m.icon}</span>  
            <span class="stop-num">${m.number}</span>  
          </span>  
          <span class="stop-tag">${m.stopName}</span>  
        `;  
        btn.addEventListener("click", () => selectMapStop(m, btn));  
        layer.appendChild(btn);  
      });  
    }  
  
    function selectMapStop(monthData, btnEl) {  
      // Sposta la slitta verso la tappa toccata  
      const sleigh = document.getElementById("sleigh-marker");  
      sleigh.style.left = `${monthData.x}%`;  
      sleigh.style.top = `${monthData.y}%`;  
  
      // Aggiorna stati visivi  
      document.querySelectorAll(".map-stop-btn").forEach((b) => b.classList.remove("is-current"));  
      btnEl.classList.add("is-current");  
      btnEl.classList.add("is-visited");  
      visitedStops.add(monthData.number);  
      updateProgressPill();  
  
      // Apri il modale della tappa dopo un breve scivolamento della slitta  
      setTimeout(() => openMonthModal(monthData), 380);  
    }  
  
    function renderAllContent() {  
      document.getElementById("cover-badge").textContent = CONFIG.cover.badge;  
      document.getElementById("cover-title").textContent = CONFIG.cover.title;  
      document.getElementById("cover-subtitle").textContent = CONFIG.cover.subtitle;  
      document.getElementById("cover-cta").textContent = CONFIG.cover.cta;  
  
      document.getElementById("step1-title").textContent = CONFIG.step1.title;  
      const step1Body = document.getElementById("step1-body");  
      step1Body.innerHTML = "";  
      CONFIG.step1.paragraphs.forEach((pText) => {  
        const p = document.createElement("p");  
        p.textContent = pText;  
        step1Body.appendChild(p);  
      });  
  
      document.getElementById("step2-title").textContent = CONFIG.step2.title;  
      document.getElementById("step2-subtitle").textContent = CONFIG.step2.subtitle;  
      renderMapStops();  
  
      // Polaroid con washi tape colorato  
      document.getElementById("step3-title").textContent = CONFIG.step3.title;  
      document.getElementById("step3-subtitle").textContent = CONFIG.step3.subtitle;  
      const grid = document.getElementById("polaroid-grid");  
      grid.innerHTML = "";  
      CONFIG.step3.polaroids.forEach((item, idx) => {  
        const scene = document.createElement("div");  
        scene.className = "polaroid-scene relative";  
  
        const tilt = idx % 2 === 0 ? "-rotate-2" : "rotate-2";  
        const card = document.createElement("div");  
        card.className = `polaroid-card ${tilt}`;  
        card.setAttribute("role", "button");  
        card.setAttribute("tabindex", "0");  
  
        const front = document.createElement("div");  
        front.className = "polaroid-face bg-white p-3 pb-12 border-4 border-white shadow-xl flex flex-col relative";  
        const tape = document.createElement("div");  
        tape.className = "washi-tape";  
        tape.style.background = item.tape || "#ffd166";  
        front.appendChild(tape);  
  
        const slot = document.createElement("div");  
        slot.className = "flex-1 rounded-xl overflow-hidden";  
        slot.appendChild(createPhotoElement(item.photo, item.caption));  
        const cap = document.createElement("p");  
        cap.className = "font-script text-xl text-candy text-center mt-2.5";  
        cap.textContent = item.caption;  
        front.appendChild(slot);  
        front.appendChild(cap);  
  
        const back = document.createElement("div");  
        back.className = "polaroid-face polaroid-back bg-gold border-4 border-white p-6 flex flex-col items-center justify-center text-center shadow-xl";  
        back.innerHTML = `  
          <span class="text-3xl mb-2">💛</span>  
          <p class="font-display font-bold text-lg sm:text-xl leading-snug text-night">${item.backNote}</p>  
          <span class="text-[11px] font-bold uppercase tracking-wider text-night/60 mt-4">Tocca per girare</span>  
        `;  
  
        card.appendChild(front);  
        card.appendChild(back);  
        const flip = () => card.classList.toggle("is-flipped");  
        card.addEventListener("click", flip);  
        card.addEventListener("keydown", (e) => {  
          if (e.key === "Enter" || e.key === " ") {  
            e.preventDefault();  
            flip();  
          }  
        });  
        scene.appendChild(card);  
        grid.appendChild(scene);  
      });  
  
      // Lettera  
      document.getElementById("letter-title").textContent = CONFIG.letter.title;  
      const lb = document.getElementById("letter-body");  
      lb.innerHTML = "";  
      CONFIG.letter.paragraphs.forEach((pText) => {  
        const p = document.createElement("p");  
        p.textContent = pText;  
        lb.appendChild(p);  
      });  
      document.getElementById("letter-signature").textContent = CONFIG.letter.signature;  
      document.getElementById("final-thought-text").textContent = CONFIG.letter.finalThought;  
  
      // Audio  
      const audio = document.getElementById("bg-music");  
      if (CONFIG.musicUrl) audio.src = CONFIG.musicUrl;  
    }  
  
    function goToStage(nextStage) {  
      if (nextStage === currentStage) return;  
      const curr = document.getElementById(`stage-${currentStage}`);  
      const next = document.getElementById(`stage-${nextStage}`);  
      if (!next) return;  
  
      curr.classList.remove("visible");  
      setTimeout(() => {  
        curr.classList.remove("active");  
        next.classList.add("active");  
        window.scrollTo({ top: 0, behavior: "smooth" });  
        requestAnimationFrame(() => requestAnimationFrame(() => next.classList.add("visible")));  
      }, 220);  
  
      currentStage = nextStage;  
      updateProgressPill();  
    }  
  
    function burstStars(containerEl, count = 12) {  
      const icons = ["⭐", "💛", "✨", "❄️", "💖"];  
      for (let i = 0; i < count; i++) {  
        const s = document.createElement("span");  
        s.className = "confetti-star";  
        s.textContent = icons[i % icons.length];  
        s.style.left = `${8 + Math.random() * 84}%`;  
        s.style.top = `${Math.random() * 18}%`;  
        s.style.animationDelay = `${Math.random() * 0.35}s`;  
        containerEl.appendChild(s);  
        setTimeout(() => s.remove(), 1900);  
      }  
    }  
  
    function openMonthModal(m) {  
      const modal = document.getElementById("month-modal");  
      const photoBox = document.getElementById("modal-photo-container");  
      photoBox.innerHTML = "";  
      photoBox.appendChild(createPhotoElement(m.photo, m.title));  
  
      document.getElementById("modal-month-badge").textContent = `${m.icon} ${m.stopName} • ${m.date}`;  
      document.getElementById("modal-month-title").textContent = m.title;  
      document.getElementById("modal-month-text").textContent = m.text;  
  
      modal.classList.remove("hidden");  
      modal.classList.add("flex");  
      burstStars(document.getElementById("month-modal-card"), 8);  
    }  
  
    function closeMonthModal() {  
      const modal = document.getElementById("month-modal");  
      modal.classList.add("hidden");  
      modal.classList.remove("flex");  
    }  
  
    function initSnow() {  
      const canvas = document.getElementById("snow-canvas");  
      const ctx = canvas.getContext("2d");  
      let w = 0, h = 0, flakes = [];  
  
      function resize() {  
        w = canvas.width = window.innerWidth;  
        h = canvas.height = window.innerHeight;  
        const count = Math.min(48, Math.floor((w * h) / 18000));  
        flakes = Array.from({ length: count }, () => ({  
          x: Math.random() * w,  
          y: Math.random() * h,  
          r: Math.random() * 3 + 1.5,  
          sy: Math.random() * 0.7 + 0.3,  
          sx: Math.random() * 0.4 - 0.2,  
          o: Math.random() * 0.65 + 0.3,  
        }));  
      }  
  
      function loop() {  
        ctx.clearRect(0, 0, w, h);  
        for (const f of flakes) {  
          ctx.beginPath();  
          ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);  
          ctx.fillStyle = `rgba(255,255,255,${f.o})`;  
          ctx.fill();  
          f.y += f.sy;  
          f.x += f.sx + Math.sin(f.y * 0.012) * 0.18;  
          if (f.y > h + 8) { f.y = -8; f.x = Math.random() * w; }  
          if (f.x > w + 8) f.x = -8;  
          if (f.x < -8) f.x = w + 8;  
        }  
        requestAnimationFrame(loop);  
      }  
  
      window.addEventListener("resize", resize);  
      resize();  
      loop();  
    }  
  
    window.addEventListener("DOMContentLoaded", () => {  
      loadSavedOverrides();  
      renderAllContent();  
      initSnow();  
  
      document.getElementById("btn-start").addEventListener("click", () => goToStage(1));  
      document.querySelectorAll("[data-goto]").forEach((btn) => {  
        btn.addEventListener("click", () => goToStage(parseInt(btn.getAttribute("data-goto"), 10)));  
      });  
  
      document.getElementById("close-month-modal").addEventListener("click", closeMonthModal);  
      document.getElementById("month-modal").addEventListener("click", (e) => {  
        if (e.target.id === "month-modal") closeMonthModal();  
      });  
  
      document.getElementById("btn-final-thought").addEventListener("click", () => {  
        document.getElementById("final-thought-box").classList.remove("hidden");  
        burstStars(document.getElementById("thought-container"), 16);  
      });  
  
      // Musica  
      const audio = document.getElementById("bg-music");  
      const musicLabel = document.getElementById("music-label");  
      let playing = false;  
      document.getElementById("music-toggle-btn").addEventListener("click", () => {  
        if (!CONFIG.musicUrl) {  
          showToast("Inserisci un file MP3 in musicUrl per la musica! 🎵");  
          return;  
        }  
        if (playing) {  
          audio.pause();  
          playing = false;  
          musicLabel.textContent = "Musica";  
        } else {  
          audio.play().then(() => {  
            playing = true;  
            musicLabel.textContent = "Pausa";  
          }).catch(() => showToast("Tocca ancora per avviare l'audio"));  
        }  
      });  
  
      // Modifica rapida con localStorage  
      const editModal = document.getElementById("edit-modal");  
      document.getElementById("edit-toggle-btn").addEventListener("click", () => {  
        document.getElementById("edit-cover-title").value = CONFIG.cover.title;  
        document.getElementById("edit-cover-subtitle").value = CONFIG.cover.subtitle;  
        document.getElementById("edit-step1-body").value = CONFIG.step1.paragraphs.join("\n");  
        document.getElementById("edit-letter-signature").value = CONFIG.letter.signature;  
        document.getElementById("edit-final-thought").value = CONFIG.letter.finalThought;  
        editModal.classList.remove("hidden");  
        editModal.classList.add("flex");  
      });  
  
      const closeEdit = () => {  
        editModal.classList.add("hidden");  
        editModal.classList.remove("flex");  
      };  
      document.getElementById("close-edit-modal").addEventListener("click", closeEdit);  
      document.getElementById("cancel-edit-btn").addEventListener("click", closeEdit);  
  
      document.getElementById("save-edit-btn").addEventListener("click", () => {  
        const coverTitle = document.getElementById("edit-cover-title").value.trim();  
        const coverSubtitle = document.getElementById("edit-cover-subtitle").value.trim();  
        const step1Paragraphs = document.getElementById("edit-step1-body").value.split("\n").map((l) => l.trim()).filter(Boolean);  
        const letterSignature = document.getElementById("edit-letter-signature").value.trim();  
        const finalThought = document.getElementById("edit-final-thought").value.trim();  
  
        if (coverTitle) CONFIG.cover.title = coverTitle;  
        if (coverSubtitle) CONFIG.cover.subtitle = coverSubtitle;  
        if (step1Paragraphs.length) CONFIG.step1.paragraphs = step1Paragraphs;  
        if (letterSignature) CONFIG.letter.signature = letterSignature;  
        if (finalThought) CONFIG.letter.finalThought = finalThought;  
  
        try {  
          localStorage.setItem(STORAGE_KEY, JSON.stringify({  
            coverTitle: CONFIG.cover.title,  
            coverSubtitle: CONFIG.cover.subtitle,  
            step1Paragraphs: CONFIG.step1.paragraphs,  
            letterSignature: CONFIG.letter.signature,  
            finalThought: CONFIG.letter.finalThought,  
          }));  
        } catch (e) {}  
  
        renderAllContent();  
        closeEdit();  
        showToast("Modifiche salvate in questo browser! ✨");  
      });  
  
      document.getElementById("reset-edit-btn").addEventListener("click", () => {  
        try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}  
        CONFIG = JSON.parse(JSON.stringify(DEFAULT_CONFIG));  
        renderAllContent();  
        closeEdit();  
        showToast("Testi originali ripristinati!");  
      });  
    });  
  </script>  
</body>  
</html>  
