<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="build" content="2026-12-11.5" />
  <title>IRON PROTOCOL: DOOMSDAY — Interactive Comic Movie</title>
  <style>
    :root {
      --comic-yellow: #ffd60a;
      --comic-red: #d90429;
      --doom-green: #2dc653;
      --doom-emerald: #155d27;
      --arc-cyan: #00f5d4;
      --ink-black: #08090c;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      background-color: #050608;
      color: #f8f9fa;
      font-family: 'Impact', 'Arial Black', 'Trebuchet MS', sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
    }

    #theater-wrapper {
      position: relative;
      width: 100vw;
      max-width: 1200px;
      aspect-ratio: 16 / 9;
      max-height: 92vh;
      background: var(--ink-black);
      border: 5px solid #000;
      box-shadow: 0 0 0 3px var(--comic-yellow), 0 20px 50px rgba(0, 0, 0, 0.92);
      overflow: hidden;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* Top HUD */
    #hud-top {
      position: absolute;
      top: 10px;
      left: 14px;
      right: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      pointer-events: none;
      z-index: 10;
      font-family: 'Courier New', monospace;
      font-size: 13px;
      font-weight: bold;
    }

    .hud-left {
      display: flex;
      gap: 8px;
      align-items: center;
      pointer-events: auto;
    }

    .hud-pill {
      background: rgba(10, 12, 16, 0.88);
      border: 2px solid #000;
      box-shadow: 2px 2px 0 var(--comic-yellow);
      padding: 4px 10px;
      color: #fff;
    }

    .suit-pill {
      background: rgba(217, 4, 41, 0.92);
      border: 2px solid #000;
      box-shadow: 2px 2px 0 var(--arc-cyan);
      padding: 4px 10px;
      color: #fff;
      font-family: 'Arial Black', sans-serif;
      font-size: 11px;
    }

    .hud-controls {
      display: flex;
      gap: 8px;
      pointer-events: auto;
    }

    .hud-btn {
      background: var(--comic-yellow);
      color: #000;
      border: 2px solid #000;
      padding: 4px 10px;
      font-family: 'Arial Black', sans-serif;
      font-size: 11px;
      cursor: pointer;
      box-shadow: 2px 2px 0 #000;
      text-transform: uppercase;
    }

    .hud-btn.pause-active {
      background: var(--arc-cyan);
    }

    .hud-btn:active {
      transform: translate(1px, 1px);
      box-shadow: 1px 1px 0 #000;
    }

    /* Progress Bar */
    #progress-track {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 6px;
      background: rgba(255, 255, 255, 0.15);
      z-index: 15;
    }

    #progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--comic-red), var(--comic-yellow), var(--doom-green));
      transition: width 0.2s linear;
    }

    /* Comic Caption & Dialogue Box */
    #dialogue-layer {
      position: absolute;
      bottom: 22px;
      left: 50%;
      transform: translateX(-50%);
      width: 88%;
      max-width: 920px;
      z-index: 12;
      pointer-events: none;
      display: none;
    }

    .comic-caption {
      background: #fff9db;
      color: #000;
      border: 3px solid #000;
      box-shadow: 5px 5px 0 #000;
      padding: 12px 18px;
      font-family: 'Trebuchet MS', 'Segoe UI', sans-serif;
      font-size: clamp(14px, 1.8vw, 19px);
      font-weight: 800;
      line-height: 1.35;
      letter-spacing: 0.3px;
    }

    .comic-caption.hero {
      background: #e3fafc;
      border-left: 10px solid var(--comic-red);
    }

    .comic-caption.doom {
      background: #0b2814;
      color: #b7efc5;
      border: 3px solid var(--doom-green);
      box-shadow: 5px 5px 0 #051409;
      font-family: 'Trebuchet MS', sans-serif;
      letter-spacing: 0.6px;
    }

    .speaker-tag {
      display: inline-block;
      background: var(--comic-yellow);
      color: #000;
      border: 2px solid #000;
      padding: 1px 8px;
      font-family: 'Arial Black', sans-serif;
      font-size: 12px;
      text-transform: uppercase;
      margin-bottom: 4px;
      margin-right: 8px;
    }

    .comic-caption.hero .speaker-tag {
      background: var(--comic-red);
      color: #fff;
    }

    .comic-caption.doom .speaker-tag {
      background: var(--doom-green);
      color: #000;
    }

    /* Overlay Screens */
    .overlay-panel {
      position: absolute;
      inset: 0;
      background: rgba(8, 10, 14, 0.88);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      z-index: 20;
      text-align: center;
    }

    .hidden {
      display: none !important;
    }

    .comic-title-badge {
      background: var(--doom-emerald);
      color: #fff;
      border: 3px solid #000;
      box-shadow: 4px 4px 0 var(--comic-yellow);
      padding: 4px 14px;
      font-size: 14px;
      letter-spacing: 2px;
      margin-bottom: 12px;
      transform: rotate(-1.5deg);
    }

    h1.main-title {
      font-size: clamp(34px, 5.5vw, 68px);
      color: var(--comic-yellow);
      text-shadow: 4px 4px 0 #000, -2px -2px 0 var(--comic-red);
      letter-spacing: 2px;
      line-height: 1.05;
      margin-bottom: 10px;
    }

    .subtitle {
      font-family: 'Trebuchet MS', sans-serif;
      font-size: clamp(14px, 1.7vw, 18px);
      color: #ced4da;
      max-width: 700px;
      margin-bottom: 24px;
      line-height: 1.45;
    }

    .action-btn {
      background: var(--comic-yellow);
      color: #000;
      border: 4px solid #000;
      box-shadow: 6px 6px 0 var(--comic-red);
      padding: 14px 34px;
      font-family: 'Impact', 'Arial Black', sans-serif;
      font-size: clamp(18px, 2.4vw, 26px);
      letter-spacing: 1.5px;
      cursor: pointer;
      text-transform: uppercase;
      transition: transform 0.1s;
    }

    .action-btn:hover {
      background: #ffe033;
      transform: translate(-2px, -2px);
      box-shadow: 8px 8px 0 var(--comic-red);
    }

    /* Decision Cards */
    .decision-header {
      background: var(--comic-yellow);
      color: #000;
      border: 3px solid #000;
      padding: 6px 18px;
      font-size: 16px;
      letter-spacing: 1.5px;
      margin-bottom: 12px;
      box-shadow: 4px 4px 0 #000;
    }

    .decision-prompt {
      font-size: clamp(22px, 3vw, 34px);
      color: #fff;
      text-shadow: 3px 3px 0 #000;
      margin-bottom: 22px;
      max-width: 840px;
    }

    .choice-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 20px;
      width: 100%;
      max-width: 840px;
    }

    .choice-card {
      background: #181c26;
      border: 4px solid #000;
      box-shadow: 6px 6px 0 var(--comic-yellow);
      padding: 18px;
      cursor: pointer;
      text-align: left;
      transition: transform 0.12s, background 0.12s;
    }

    .choice-card:hover {
      background: #222836;
      transform: translate(-3px, -3px);
      box-shadow: 9px 9px 0 var(--doom-green);
    }

    .choice-tag {
      display: inline-block;
      background: var(--comic-red);
      color: #fff;
      font-size: 12px;
      padding: 2px 8px;
      border: 2px solid #000;
      margin-bottom: 8px;
    }

    .choice-title {
      font-size: 22px;
      color: var(--comic-yellow);
      margin-bottom: 6px;
    }

    .choice-desc {
      font-family: 'Trebuchet MS', sans-serif;
      font-size: 14px;
      color: #dee2e6;
      line-height: 1.35;
    }

    /* Credits Roll */
    .credits-box {
      background: #11141c;
      border: 4px solid #000;
      box-shadow: 8px 8px 0 var(--comic-yellow);
      padding: 26px 34px;
      max-width: 660px;
      width: 92%;
    }

    .credits-box h2 {
      color: var(--comic-yellow);
      font-size: 32px;
      margin-bottom: 8px;
      text-shadow: 2px 2px 0 #000;
    }

    .ending-badge {
      display: inline-block;
      background: var(--doom-emerald);
      color: #fff;
      padding: 4px 12px;
      border: 2px solid #000;
      font-size: 14px;
      margin-bottom: 14px;
    }

    .credits-list {
      font-family: 'Trebuchet MS', sans-serif;
      font-size: 15px;
      line-height: 1.7;
      color: #e9ecef;
      margin-bottom: 20px;
      border-top: 2px dashed #495057;
      border-bottom: 2px dashed #495057;
      padding: 12px 0;
    }

    #build-footer {
      margin-top: 6px;
      font-family: 'Courier New', monospace;
      font-size: 11px;
      color: #6c757d;
    }
  </style>
</head>
<body>

  <div id="theater-wrapper">
    <canvas id="movieCanvas" width="1280" height="720"></canvas>

    <!-- Top HUD -->
    <div id="hud-top">
      <div class="hud-left">
        <div class="hud-pill" id="scene-indicator">ISSUE #2026 • READY</div>
        <div class="suit-pill" id="suit-indicator">ARMOR: MARK VII</div>
      </div>
      <div class="hud-controls">
        <span class="hud-pill" id="timer-display">00:00 / 03:35</span>
        <button class="hud-btn" id="btn-pause" title="Pause or Resume Movie (Space / P)">PAUSE</button>
        <button class="hud-btn" id="btn-mute" title="Toggle Sound & Voice">SFX: ON</button>
        <button class="hud-btn" id="btn-restart-hud" title="Restart Movie">RESTART</button>
      </div>
    </div>

    <!-- Comic Dialogue / Narration Box -->
    <div id="dialogue-layer">
      <div class="comic-caption" id="caption-box">
        <span class="speaker-tag" id="speaker-name">NARRATOR</span>
        <span id="caption-text">...</span>
      </div>
    </div>

    <!-- Start / Opening Overlay -->
    <div class="overlay-panel" id="start-overlay">
      <div class="comic-title-badge">MULTIVERSE SAGA • COLLECTOR'S ISSUE #2026</div>
      <h1 class="main-title">IRON PROTOCOL:<br>DOOMSDAY</h1>
      <p class="subtitle">
        A green multiverse incursion tears open above Metro Citadel as Doctor Doom descends to rewrite reality. Deploy the House Party Armory—Mark VII, Silver Centurion, Hulkbuster, and Nanotech Mark LXXXV—in a choreographed clash of science versus sorcery.
      </p>
      <button class="action-btn" id="btn-start">▶ START MOVIE</button>
    </div>

    <!-- Pause Overlay -->
    <div class="overlay-panel hidden" id="pause-overlay">
      <div class="comic-title-badge">TIMELINE SUSPENDED</div>
      <h1 class="main-title">MOVIE PAUSED</h1>
      <p class="subtitle">Press RESUME or hit Space / P to jump back into the battle.</p>
      <button class="action-btn" id="btn-resume-overlay">▶ RESUME MOVIE</button>
    </div>

    <!-- Decision Overlay -->
    <div class="overlay-panel hidden" id="decision-overlay">
      <div class="decision-header">⚡ CRITICAL CHOICE — STORY CLOCK PAUSED</div>
      <div class="decision-prompt" id="decision-question">What is your tactical move?</div>
      <div class="choice-grid" id="choice-container"></div>
    </div>

    <!-- Ending Credits Overlay -->
    <div class="overlay-panel hidden" id="credits-overlay">
      <div class="credits-box">
        <div class="ending-badge" id="ending-label">ENDING ACHIEVED</div>
        <h2 id="ending-title">THE MULTIVERSE HOLDS</h2>
        <div class="credits-list">
          <div><strong>STARRING:</strong> Aegis-7 (House Party Armory) &amp; Doctor Doom (Victor von Doom)</div>
          <div><strong>ARMORS FEATURED:</strong> Mark VII • Silver Centurion • Hulkbuster • Mark LXXXV</div>
          <div><strong>STORY, CHOREOGRAPHY &amp; ART:</strong> Student Filmmaker Interactive Production</div>
          <div><strong>ORIGINAL SCORE &amp; SFX:</strong> Web Audio Synthesizer</div>
          <div><strong>RUNTIME:</strong> ~3 Minutes 35 Seconds (Interactive Branching Cut)</div>
        </div>
        <button class="action-btn" id="btn-restart-end">↻ WATCH AGAIN / EXPLORE OTHER ENDING</button>
      </div>
    </div>

    <!-- Timeline Progress -->
    <div id="progress-track">
      <div id="progress-fill"></div>
    </div>
  </div>

  <div id="build-footer">BUILD: 2026-12-11.5 • OPTIMIZED FOR CHROMEBOOK</div>

  <script>
    /* =========================================================================
       1. BUILD VERSION CHECK & CACHE-BUSTING (ANTI-LOOP GUARDED)
       ========================================================================= */
    const LOCAL_BUILD = document.querySelector('meta[name="build"]')?.content || "2026-12-11.5";

    async function checkForNewBuild(isPlaybackActive = false) {
      if (isPlaybackActive) return false;
      try {
        if (window.location.protocol === "file:" || window.location.href.startsWith("blob:") || window.location.href.startsWith("data:")) {
          return false;
        }
        const url = new URL(window.location.href);
        url.searchParams.set("_cb", Date.now().toString());
        const response = await fetch(url.toString(), {
          cache: "no-store",
          headers: { "Cache-Control": "no-cache, no-store, must-revalidate" }
        });
        if (!response.ok) return false;
        const htmlText = await response.text();
        const match = htmlText.match(/<meta\s+name=["']build["']\s+content=["']([^"']+)["']/i);
        const remoteBuild = match ? match[1].trim() : null;

        if (remoteBuild && remoteBuild !== LOCAL_BUILD) {
          const reloadKey = "reloaded_for_build_" + remoteBuild;
          if (!sessionStorage.getItem(reloadKey)) {
            sessionStorage.setItem(reloadKey, "1");
            const reloadUrl = new URL(window.location.href);
            reloadUrl.searchParams.set("v", remoteBuild);
            window.location.replace(reloadUrl.toString());
            return true;
          }
        }
      } catch (err) {
        // Offline or sandboxed iframe — continue smoothly
      }
      return false;
    }

    window.addEventListener("load", () => checkForNewBuild(false));

    /* =========================================================================
       2. WEB AUDIO SYNTHESIZER (CINEMATIC DOOM SCORE + SFX + NARRATION)
       ========================================================================= */
    class SoundEngine {
      constructor() {
        this.ctx = null;
        this.muted = false;
        this.musicTimer = null;
        this.beatStep = 0;
        this.intensity = 1;
      }

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === "suspended") {
          this.ctx.resume();
        }
      }

      toggleMute() {
        this.muted = !this.muted;
        if (this.muted && "speechSynthesis" in window) {
          window.speechSynthesis.cancel();
        }
        return this.muted;
      }

      startMusic() {
        this.init();
        if (this.musicTimer) clearInterval(this.musicTimer);
        this.beatStep = 0;
        this.musicTimer = setInterval(() => this.playMusicTick(), 240);
      }

      stopMusic() {
        if (this.musicTimer) {
          clearInterval(this.musicTimer);
          this.musicTimer = null;
        }
        if ("speechSynthesis" in window) {
          window.speechSynthesis.cancel();
        }
      }

      playMusicTick() {
        if (this.muted || !this.ctx || this.ctx.state !== "running") return;
        const now = this.ctx.currentTime;
        const step = this.beatStep % 16;

        // Ominous orchestral-style D-minor / Phrygian Doom bass motif
        const bassNotes = [73.42, 73.42, 77.78, 73.42, 65.41, 65.41, 87.31, 82.41];
        if (step % 2 === 0) {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = this.intensity >= 2 ? "sawtooth" : "triangle";
          osc.frequency.setValueAtTime(bassNotes[(step / 2) % bassNotes.length], now);
          gain.gain.setValueAtTime(0.06, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.21);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.22);
        }

        // Brass choir motif
        const leadMap = { 0: 293.66, 3: 311.13, 6: 293.66, 8: 220.00, 12: 261.63, 14: 293.66 };
        if (leadMap[step] && (this.intensity >= 2 || step % 4 === 0)) {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "square";
          osc.frequency.setValueAtTime(leadMap[step], now);
          gain.gain.setValueAtTime(0.03, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.36);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.37);
        }

        // Timpani war drum pulse
        if (step % 4 === 0 || (this.intensity === 3 && step % 2 === 0)) {
          const kick = this.ctx.createOscillator();
          const kGain = this.ctx.createGain();
          kick.type = "sine";
          kick.frequency.setValueAtTime(110, now);
          kick.frequency.exponentialRampToValueAtTime(30, now + 0.14);
          kGain.gain.setValueAtTime(0.11, now);
          kGain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
          kick.connect(kGain);
          kGain.connect(this.ctx.destination);
          kick.start(now);
          kick.stop(now + 0.16);
        }

        this.beatStep++;
      }

      playSFX(type) {
        if (this.muted || !this.ctx || this.ctx.state !== "running") return;
        const now = this.ctx.currentTime;

        if (type === "repulsor") {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "sawtooth";
          osc.frequency.setValueAtTime(1020, now);
          osc.frequency.exponentialRampToValueAtTime(150, now + 0.32);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.33);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.34);
        } else if (type === "arcane") {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(180, now);
          osc.frequency.linearRampToValueAtTime(540, now + 0.22);
          osc.frequency.exponentialRampToValueAtTime(90, now + 0.5);
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.51);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.52);
        } else if (type === "suitup") {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(260, now);
          osc.frequency.exponentialRampToValueAtTime(960, now + 0.42);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.43);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.44);
        } else if (type === "thunder") {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "sawtooth";
          osc.frequency.setValueAtTime(88, now);
          osc.frequency.exponentialRampToValueAtTime(24, now + 0.6);
          gain.gain.setValueAtTime(0.22, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.61);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.62);
        }
      }

      speak(text, role) {
        if (this.muted || !("speechSynthesis" in window)) return;
        try {
          window.speechSynthesis.cancel();
          const utter = new SpeechSynthesisUtterance(text);
          utter.rate = role === "doom" ? 0.88 : 1.02;
          utter.pitch = role === "doom" ? 0.68 : role === "hero" ? 0.96 : 0.9;
          utter.volume = 0.85;
          window.speechSynthesis.speak(utter);
        } catch (e) {}
      }
    }

    const sfx = new SoundEngine();

    /* =========================================================================
       3. CHOREOGRAPHED TIMELINE (~215 SECONDS = 3 MIN 35 SEC EXCLUDING CHOICES)
       ========================================================================= */
    const TOTAL_DURATION = 215;

    const SCENES = [
      { id: 0, start: 0,   end: 15,  title: "PROLOGUE • THE INCURSION", intensity: 1 },
      { id: 1, start: 15,  end: 50,  title: "SCENE 1 • DESCENT OF DOCTOR DOOM", intensity: 1 },
      { id: 2, start: 50,  end: 90,  title: "SCENE 2 • SCIENCE VS. SORCERY", intensity: 2 },
      { id: 3, start: 90,  end: 135, title: "SCENE 3 • HOUSE PARTY PROTOCOL", intensity: 2 },
      { id: 4, start: 135, end: 175, title: "SCENE 4 • BEHIND THE IRON MASK", intensity: 3 },
      { id: 5, start: 175, end: 215, title: "SCENE 5 • DOOMSDAY RECKONING", intensity: 3 }
    ];

    function getDialogueBeat(t, choice1, choice2) {
      const lines = [
        // Prologue (0 - 15s)
        { start: 1,  end: 14, speaker: "NARRATOR", style: "narrator", text: "December, 2026. Above the fractured skyline of Metro Citadel, an emerald multiverse rift tears open the night sky." },

        // Scene 1: Descent of Doom (15 - 50s)
        { start: 16, end: 28, speaker: "DOCTOR DOOM", style: "doom", text: "Your fractured timelines are an insult to order. Today, Victor von Doom claims this world—and reshapes it." },
        { start: 29, end: 39, speaker: "NARRATOR", style: "narrator", text: "Sonic booms shatter the clouds as Aegis-7 streaks into the plaza, slamming down in a titanium three-point landing!" },
        { start: 40, end: 49, speaker: "AEGIS-7", style: "hero", text: "Nice cape, Victor—really screams 'medieval wizard.' Unfortunately for you, this planet already has a defender." },

        // Scene 2: Science vs. Sorcery (50 - 90s)
        { start: 51, end: 64, speaker: "AEGIS-7", style: "hero", text: "Mark VII repulsors locked! Let's see how that green magic holds up against concentrated plasma!" },
        { start: 65, end: 77, speaker: "DOCTOR DOOM", style: "doom", text: "Foolish tinkerer! Your toys are forged of metal—mine are forged of ancient cosmos and sovereign will!" },
        { start: 78, end: 89, speaker: "NARRATOR", style: "narrator", text: "Doom unleashes an emerald shockwave toward the city bridge! Time to call in a specialized armor!" },

        // Scene 3: House Party Protocol (90 - 135s) - Branches by Choice 1
        { start: 91, end: 106, speaker: "AEGIS-7", style: "hero",
          text: choice1 === "centurion"
            ? "House Party Protocol—deploying Silver Centurion! Raising a full-spectrum prism shield around the bridge!"
            : "House Party Protocol—calling in the Hulkbuster! Let's see your mystic shields stop forty tons of steel!" },
        { start: 107, end: 121, speaker: "NARRATOR", style: "narrator",
          text: choice1 === "centurion"
            ? "The Silver Centurion's crimson-and-silver energy dome refracts Doom's eldritch lightning away from the evacuees!"
            : "The massive Hulkbuster armor drops from orbit, locking onto Aegis-7 and charging straight through Doom's constructs!" },
        { start: 122, end: 134, speaker: "DOCTOR DOOM", style: "doom", text: "Impressive machine... yet every armor hides a man who fears what he cannot control!" },

        // Scene 4: Behind the Iron Mask (135 - 175s)
        { start: 136, end: 150, speaker: "AEGIS-7", style: "hero", text: "Energy readings are off the scale—the incursion spire is pulling two earths into a collision course!" },
        { start: 151, end: 163, speaker: "DOCTOR DOOM", style: "doom", text: "Look closely behind the iron, hero. In another universe, your face and mine were born of the very same spark!" },
        { start: 164, end: 174, speaker: "NARRATOR", style: "narrator", text: "Nanotech Mark LXXXV armor forms around Aegis-7 for the final gambit! One move will decide reality!" },

        // Scene 5: Doomsday Reckoning (175 - 215s) - Branches by Choice 2
        { start: 176, end: 193, speaker: "AEGIS-7", style: "hero",
          text: choice2 === "unibeam"
            ? "Mark LXXXV Nanotech at 100 percent! Converging all arc-node cannons into a single Unibeam strike!"
            : "Rerouting nanotech thrusters to the dimensional anchor! Closing the incursion spire—right now!" },
        { start: 194, end: 214, speaker: "NARRATOR", style: "narrator",
          text: choice2 === "unibeam"
            ? "A golden beam pierces Doom's mystic barrier, shattering his temporal staff and saving Earth—though the nanotech suit burns out!"
            : "The dimensional spire seals shut in a flash of cyan light, banishing Doctor Doom back across the multiverse!" }
      ];

      return lines.find(l => t >= l.start && t <= l.end) || null;
    }

    const DECISIONS = [
      {
        id: 1,
        triggerTime: 89.5,
        question: "DOOM FIRES AN ARCANE SHOCKWAVE! WHICH SUIT DO YOU DEPLOY?",
        options: [
          {
            value: "centurion",
            tag: "SUIT SWITCH • SILVER CENTURION",
            title: "SILVER CENTURION PRISM SHIELD",
            desc: "Equip the crimson-and-silver energy suit to refract Doom's magic and protect the city bridge."
          },
          {
            value: "hulkbuster",
            tag: "SUIT SWITCH • HULKBUSTER ARMOR",
            title: "HULKBUSTER HEAVY ASSAULT",
            desc: "Drop the colossal heavy-duty armor from orbit and overpower Doom's barrier head-on."
          }
        ]
      },
      {
        id: 2,
        triggerTime: 174.5,
        question: "MARK LXXXV NANOTECH ONLINE! HOW DO YOU END DOOMSDAY?",
        options: [
          {
            value: "unibeam",
            tag: "ENDING A • HEROIC OVERLOAD",
            title: "NANOTECH UNIBEAM CONVERGENCE",
            desc: "Channel every nanobot weapon pod into a point-blank beam to shatter Doom's arcane core."
          },
          {
            value: "banish",
            tag: "ENDING B • MULTIVERSE SEAL",
            title: "SEAL THE INCURSION SPIRE",
            desc: "Overload the rift anchor to close the portal and banish Doctor Doom from this timeline."
          }
        ]
      }
    ];

    /* =========================================================================
       4. EASING HELPERS & CHOREOGRAPHED CHARACTER RIGS
       ========================================================================= */
    const canvas = document.getElementById("movieCanvas");
    const ctx = canvas.getContext("2d");

    function clamp01(v) { return Math.max(0, Math.min(1, v)); }
    function lerp(a, b, t) { return a + (b - a) * clamp01(t); }
    function easeInOut(t) {
      t = clamp01(t);
      return t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;
    }

    // Visual FX Pools (Sparks, Debris, Shockwave Rings, Projectiles)
    const fxRings = [];
    const fxSparks = [];
    const debrisChunks = Array.from({ length: 18 }, (_, i) => ({
      x: (i * 73) % 1280,
      y: 120 + (i * 41) % 440,
      size: 10 + (i % 4) * 7,
      rot: i * 0.7,
      speed: 0.6 + (i % 3) * 0.4
    }));

    function spawnImpactFX(x, y, color = "#ffd60a", count = 14) {
      fxRings.push({ x, y, r: 12, maxR: 135, color, alpha: 1 });
      for (let i = 0; i < count; i++) {
        const ang = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
        const spd = 4 + Math.random() * 11;
        fxSparks.push({
          x, y,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd,
          life: 1.0,
          color
        });
      }
    }

    function updateAndDrawFX(dt) {
      // Shockwave rings
      for (let i = fxRings.length - 1; i >= 0; i--) {
        const ring = fxRings[i];
        ring.r += dt * 360;
        ring.alpha -= dt * 2.4;
        if (ring.alpha <= 0) {
          fxRings.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.strokeStyle = ring.color;
        ctx.globalAlpha = clamp01(ring.alpha);
        ctx.lineWidth = 6 * ring.alpha;
        ctx.beginPath();
        ctx.arc(ring.x, ring.y, ring.r, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      // Sparks & energy shards
      for (let i = fxSparks.length - 1; i >= 0; i--) {
        const sp = fxSparks[i];
        sp.x += sp.vx;
        sp.y += sp.vy;
        sp.life -= dt * 2.6;
        if (sp.life <= 0) {
          fxSparks.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.globalAlpha = clamp01(sp.life);
        ctx.fillStyle = sp.color;
        ctx.beginPath();
        ctx.arc(sp.x, sp.y, 4 * sp.life, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }
    }

    function drawSpeedLines(dirX = 1, color = "rgba(255,255,255,0.22)", time = 0) {
      ctx.save();
      ctx.strokeStyle = color;
      ctx.lineWidth = 3;
      for (let i = 0; i < 16; i++) {
        const y = ((i * 47 + Math.floor(time * 900)) % 720);
        const xStart = ((i * 193 + time * 1800 * dirX) % 1480 + 1480) % 1480 - 100;
        ctx.beginPath();
        ctx.moveTo(xStart, y);
        ctx.lineTo(xStart + 140 * dirX, y);
        ctx.stroke();
      }
      ctx.restore();
    }

    // Halftone comic texture
    const halftoneCanvas = document.createElement("canvas");
    halftoneCanvas.width = 14;
    halftoneCanvas.height = 14;
    const hCtx = halftoneCanvas.getContext("2d");
    hCtx.fillStyle = "rgba(0, 0, 0, 0.14)";
    hCtx.beginPath();
    hCtx.arc(4, 4, 1.8, 0, Math.PI * 2);
    hCtx.arc(11, 11, 1.8, 0, Math.PI * 2);
    hCtx.fill();
    const halftonePattern = ctx.createPattern(halftoneCanvas, "repeat");

    function drawComicActionWord(text, x, y, angle, color, scale = 1) {
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(angle);
      ctx.scale(scale, scale);

      ctx.fillStyle = "#000";
      ctx.beginPath();
      const spikes = 12;
      for (let i = 0; i < spikes * 2; i++) {
        const r = i % 2 === 0 ? 92 : 60;
        const a = (i * Math.PI) / spikes;
        ctx.lineTo(Math.cos(a) * r * 1.45, Math.sin(a) * r * 0.72);
      }
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = color;
      ctx.font = "900 42px Impact, Arial Black, sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.lineWidth = 6;
      ctx.strokeStyle = "#000";
      ctx.strokeText(text, 0, 0);
      ctx.fillText(text, 0, 0);
      ctx.restore();
    }

    /* -------------------------------------------------------------------------
       FULL-ARTICULATION MARTIAL ARTS & AERIAL HERO RIG
       ------------------------------------------------------------------------- */
    function drawIronHero(opts) {
      const {
        x, y, scale = 1, suit = "mk7",
        dir = 1,           // 1 = facing right, -1 = facing left
        lean = 0,
        pose = "fly",      // "fly", "sprint", "crouch", "punch", "uppercut", "kick", "blast", "block", "recoil"
        animPhase = 0,     // continuous cycle phase for running/fighting
        thruster = 1,
        shield = false,
        energyBlade = false,
        nanotechWings = false,
        ghostTrail = false,
        armorAssemble = 1, // 0..1 snapping armor plates
        time = 0
      } = opts;

      // Render motion-blur after-images when dashing or attacking fast
      if (ghostTrail) {
        for (let g = 2; g >= 1; g--) {
          ctx.save();
          ctx.globalAlpha = 0.18 / g;
          drawIronHero({
            ...opts,
            x: x - dir * g * 28,
            y: y + g * 5,
            ghostTrail: false
          });
          ctx.restore();
        }
      }

      const palettes = {
        mk7:        { primary: "#c1121f", secondary: "#ffb703", trim: "#780000", core: "#00f5d4", bulk: 1.0 },
        centurion:  { primary: "#d90429", secondary: "#e5e5e5", trim: "#8d99ae", core: "#48cae4", bulk: 1.04 },
        hulkbuster: { primary: "#9b2226", secondary: "#ee9b00", trim: "#3d0000", core: "#ffd60a", bulk: 1.38 },
        mk85:       { primary: "#ae2012", secondary: "#e9c46a", trim: "#540b0e", core: "#90e0ef", bulk: 1.02 }
      };
      const pal = palettes[suit] || palettes.mk7;

      // Joint angles computed per action pose
      let hipL = -0.1, kneeL = 0.15, hipR = 0.12, kneeR = 0.1;
      let shL = 0.25, elbL = -0.4, shR = -0.25, elbR = -0.35;
      let torsoY = 0;

      if (pose === "sprint") {
        const s = Math.sin(animPhase);
        hipL = s * 0.85;
        kneeL = Math.max(0, -s) * 1.1;
        hipR = -s * 0.85;
        kneeR = Math.max(0, s) * 1.1;
        shL = -s * 0.8;
        elbL = -0.9;
        shR = s * 0.8;
        elbR = -0.9;
        torsoY = Math.abs(Math.cos(animPhase)) * -6;
      } else if (pose === "fly") {
        const flutter = Math.sin(animPhase) * 0.08;
        hipL = 0.15 + flutter;
        kneeL = 0.18;
        hipR = 0.32 - flutter;
        kneeR = 0.35;
        shL = 0.35;
        elbL = -0.25;
        shR = -0.55;
        elbR = -0.3;
      } else if (pose === "crouch") {
        torsoY = 22;
        hipL = -0.85; kneeL = 1.35;
        hipR = 0.65;  kneeR = 1.15;
        shL = -0.55;  elbL = -0.2;
        shR = 0.75;   elbR = -0.6;
      } else if (pose === "punch") {
        hipL = -0.45; kneeL = 0.35;
        hipR = 0.45;  kneeR = 0.25;
        shR = -1.55;  elbR = -0.05; // Full right cross extension!
        shL = 0.55;   elbL = -1.2;  // Guard hand tucked
      } else if (pose === "uppercut") {
        torsoY = -12;
        hipL = -0.3;  kneeL = 0.2;
        hipR = 0.4;   kneeR = 0.85;
        shR = -2.35;  elbR = -0.45; // Skyward uppercut fist!
        shL = 0.4;    elbL = -1.1;
      } else if (pose === "kick") {
        hipL = 0.25;  kneeL = 0.3;
        hipR = -1.55; kneeR = -0.1; // High flying roundhouse kick!
        shL = 0.6;    elbL = -0.7;
        shR = -0.6;   elbR = -0.7;
      } else if (pose === "blast") {
        hipL = -0.25; kneeL = 0.2;
        hipR = 0.25;  kneeR = 0.2;
        shR = -1.52;  elbR = 0.0;
        shL = -1.38;  elbL = -0.1;
      } else if (pose === "block") {
        hipL = -0.35; kneeL = 0.4;
        hipR = 0.35;  kneeR = 0.4;
        shR = -1.2;   elbR = -1.45;
        shL = -1.0;   elbL = -1.35;
      } else if (pose === "recoil") {
        torsoY = 8;
        hipL = -0.5;  kneeL = 0.6;
        hipR = -0.2;  kneeR = 0.5;
        shL = 0.7;    elbL = -0.4;
        shR = 0.5;    elbR = -0.5;
      }

      ctx.save();
      ctx.translate(x, y + torsoY);
      ctx.scale(dir, 1);
      ctx.rotate(lean);
      ctx.scale(scale * pal.bulk, scale * (suit === "hulkbuster" ? 1.24 : 1.0));

      ctx.lineWidth = 3.5;
      ctx.strokeStyle = "#08090c";

      // Mid-air suit assembly flying plates effect
      if (armorAssemble < 0.99) {
        const offset = (1 - armorAssemble) * 95;
        ctx.fillStyle = pal.secondary;
        ctx.fillRect(-55 - offset, -50 - offset * 0.5, 22, 14);
        ctx.fillRect(45 + offset, -20 + offset * 0.4, 24, 14);
        ctx.fillRect(-20, -110 - offset, 26, 16);
      }

      // Mark LXXXV Nanotech Back Repulsor Pods
      if (nanotechWings || suit === "mk85") {
        ctx.fillStyle = pal.primary;
        for (const side of [-1, 1]) {
          ctx.beginPath();
          ctx.moveTo(side * 22, -44);
          ctx.lineTo(side * 82, -78 + Math.sin(time * 8) * 4);
          ctx.lineTo(side * 68, -22);
          ctx.lineTo(side * 24, -16);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();

          ctx.fillStyle = pal.core;
          ctx.beginPath();
          ctx.arc(side * 66, -56, 5.5, 0, Math.PI * 2);
          ctx.arc(side * 56, -34, 4.5, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = pal.primary;
        }
      }

      // Articulated Back Leg (Thigh + Shin + Boot Thruster)
      ctx.save();
      ctx.translate(-12, 16);
      ctx.rotate(hipL);
      ctx.fillStyle = pal.primary;
      ctx.beginPath(); ctx.roundRect(-10, 0, 20, 34, 8); ctx.fill(); ctx.stroke();
      ctx.translate(0, 30);
      ctx.rotate(kneeL);
      ctx.fillStyle = pal.secondary;
      ctx.beginPath(); ctx.roundRect(-8, 0, 17, 34, 6); ctx.fill(); ctx.stroke();
      if (thruster > 0.05) {
        const flame = (24 + Math.sin(time * 32) * 7) * thruster;
        ctx.fillStyle = pal.core;
        ctx.beginPath(); ctx.moveTo(-6, 34); ctx.lineTo(0, 34 + flame); ctx.lineTo(6, 34); ctx.fill();
      }
      ctx.restore();

      // Articulated Front Leg (Thigh + Shin + Boot Thruster + Kick Shockwave)
      ctx.save();
      ctx.translate(12, 16);
      ctx.rotate(hipR);
      ctx.fillStyle = pal.primary;
      ctx.beginPath(); ctx.roundRect(-10, 0, 20, 34, 8); ctx.fill(); ctx.stroke();
      ctx.translate(0, 30);
      ctx.rotate(kneeR);
      ctx.fillStyle = pal.secondary;
      ctx.beginPath(); ctx.roundRect(-8, 0, 17, 34, 6); ctx.fill(); ctx.stroke();
      if (pose === "kick") {
        ctx.fillStyle = pal.core;
        ctx.beginPath(); ctx.arc(0, 34, 16, 0, Math.PI * 2); ctx.fill();
      } else if (thruster > 0.05) {
        const flame = (24 + Math.cos(time * 32) * 7) * thruster;
        ctx.fillStyle = pal.core;
        ctx.beginPath(); ctx.moveTo(-6, 34); ctx.lineTo(0, 34 + flame); ctx.lineTo(6, 34); ctx.fill();
      }
      ctx.restore();

      // Back Arm (Shoulder + Forearm)
      ctx.save();
      ctx.translate(-32, -34);
      ctx.rotate(shL);
      ctx.fillStyle = pal.secondary;
      ctx.beginPath(); ctx.roundRect(-8, 0, 15, 24, 6); ctx.fill(); ctx.stroke();
      ctx.translate(0, 22);
      ctx.rotate(elbL);
      ctx.fillStyle = pal.primary;
      ctx.beginPath(); ctx.roundRect(-8, 0, 15, 26, 6); ctx.fill(); ctx.stroke();
      ctx.restore();

      // Sculpted V-Taper Torso
      ctx.fillStyle = pal.primary;
      ctx.beginPath();
      ctx.moveTo(-34, -46);
      ctx.quadraticCurveTo(0, -54, 34, -46);
      ctx.lineTo(22, 18);
      ctx.quadraticCurveTo(0, 24, -22, 18);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Secondary Armor Ribs / Waist Plating
      ctx.fillStyle = pal.secondary;
      ctx.beginPath();
      ctx.moveTo(-24, -8);
      ctx.lineTo(24, -8);
      ctx.lineTo(19, 15);
      ctx.lineTo(-19, 15);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Chest Arc Reactor
      ctx.save();
      ctx.shadowColor = pal.core;
      ctx.shadowBlur = 16;
      ctx.fillStyle = "#ffffff";
      ctx.beginPath();
      if (suit === "centurion" || suit === "mk7") {
        ctx.moveTo(-11, -33);
        ctx.lineTo(11, -33);
        ctx.lineTo(0, -14);
      } else {
        ctx.arc(0, -24, 10, 0, Math.PI * 2);
      }
      ctx.closePath();
      ctx.fill();
      ctx.restore();

      // Front Arm (Shoulder + Forearm + Gauntlet Glow / Energy Blade)
      ctx.save();
      ctx.translate(34, -34);
      ctx.rotate(shR);
      ctx.fillStyle = pal.secondary;
      ctx.beginPath(); ctx.roundRect(-7, 0, 16, 24, 6); ctx.fill(); ctx.stroke();
      ctx.translate(0, 22);
      ctx.rotate(elbR);
      ctx.fillStyle = pal.primary;
      ctx.beginPath(); ctx.roundRect(-7, 0, 16, 26, 6); ctx.fill(); ctx.stroke();

      if (pose === "blast" || pose === "punch" || pose === "uppercut") {
        ctx.fillStyle = pal.core;
        ctx.beginPath();
        ctx.arc(1, 28, 13, 0, Math.PI * 2);
        ctx.fill();
      }
      if (energyBlade) {
        ctx.save();
        ctx.shadowColor = "#48cae4";
        ctx.shadowBlur = 18;
        ctx.fillStyle = "#caf0f8";
        ctx.beginPath();
        ctx.moveTo(-4, 24);
        ctx.lineTo(8, 24);
        ctx.lineTo(2, 92);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }
      ctx.restore();

      // Sleek Sculpted Helmet
      ctx.fillStyle = pal.primary;
      ctx.beginPath();
      ctx.moveTo(-17, -76);
      ctx.quadraticCurveTo(0, -90, 17, -76);
      ctx.lineTo(15, -48);
      ctx.quadraticCurveTo(0, -42, -15, -48);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Iconic Faceplate
      ctx.fillStyle = pal.secondary;
      ctx.beginPath();
      ctx.moveTo(-12, -73);
      ctx.lineTo(-4, -68);
      ctx.lineTo(4, -68);
      ctx.lineTo(12, -73);
      ctx.lineTo(10, -49);
      ctx.lineTo(-10, -49);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Glowing Eyes
      ctx.fillStyle = pal.core;
      ctx.fillRect(-10, -65, 7, 3.5);
      ctx.fillRect(3, -65, 7, 3.5);

      // Silver Centurion Prism Energy Shield
      if (shield) {
        ctx.save();
        ctx.strokeStyle = "#48cae4";
        ctx.lineWidth = 6;
        ctx.fillStyle = "rgba(72, 202, 228, 0.2)";
        ctx.beginPath();
        ctx.arc(36, -12, 128, -Math.PI * 0.46, Math.PI * 0.46);
        ctx.stroke();
        ctx.fill();
        ctx.restore();
      }

      ctx.restore();
    }

    /* -------------------------------------------------------------------------
       FULL-ARTICULATION 2026 DOCTOR DOOM RIG (COMBAT, TELEPORT, SORCERY)
       ------------------------------------------------------------------------- */
    function drawDoctorDoom(opts) {
      const {
        x, y, scale = 1,
        dir = -1,          // -1 = facing left toward hero, 1 = facing right
        lean = 0,
        pose = "hover",    // "hover", "cast", "strike", "block", "recoil", "slam"
        capeBillow = 0,
        mandalaShield = false,
        unmaskedGlance = false,
        teleportFlash = 0, // 0..1 emerald teleport burst
        time = 0
      } = opts;

      if (teleportFlash > 0.05) {
        ctx.save();
        ctx.shadowColor = "#2dc653";
        ctx.shadowBlur = 35;
        ctx.fillStyle = `rgba(45, 198, 83, ${teleportFlash * 0.65})`;
        ctx.beginPath();
        ctx.arc(x, y, 95 * teleportFlash, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      let hipL = -0.1, kneeL = 0.1, hipR = 0.15, kneeR = 0.15;
      let shF = -0.2, elbF = -0.2, shB = 0.25, elbB = -0.2;

      if (pose === "cast") {
        shF = -1.45; elbF = -0.1;
        shB = -0.85; elbB = -0.4;
      } else if (pose === "strike") {
        hipF = -0.5;
        hipL = -0.45; kneeL = 0.3;
        hipR = 0.45;  kneeR = 0.25;
        shF = -1.6;   elbF = -0.05;
        shB = 0.5;    elbB = -0.9;
      } else if (pose === "slam") {
        shF = -2.2;   elbF = -0.2;
        shB = -2.1;   elbB = -0.2;
      } else if (pose === "block") {
        shF = -1.15;  elbF = -1.35;
        shB = -0.95;  elbB = -1.2;
      } else if (pose === "recoil") {
        hipL = -0.4;  kneeL = 0.5;
        hipR = -0.15; kneeR = 0.4;
        shF = 0.6;    elbF = -0.3;
        shB = 0.8;    elbB = -0.4;
      }

      ctx.save();
      ctx.translate(x, y);
      ctx.scale(-dir, 1); // Base art faces left (-1), so -dir flips cleanly
      ctx.rotate(lean);
      ctx.scale(scale, scale);

      ctx.lineWidth = 3.8;
      ctx.strokeStyle = "#060807";

      // Flowing Emerald Green Cloak
      const wave = Math.sin(time * 4.5) * 12 + capeBillow;
      ctx.fillStyle = "#155d27";
      ctx.beginPath();
      ctx.moveTo(-42, -58);
      ctx.quadraticCurveTo(-72 - wave * 0.5, 15, -58 - wave * 0.6, 92);
      ctx.lineTo(74 + wave * 1.2, 92);
      ctx.quadraticCurveTo(84 + wave, 15, 42, -58);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Articulated Armored Greaves
      ctx.save();
      ctx.translate(14, 24);
      ctx.rotate(hipL);
      ctx.fillStyle = "#6c757d";
      ctx.beginPath(); ctx.roundRect(-9, 0, 18, 32, 5); ctx.fill(); ctx.stroke();
      ctx.translate(0, 28);
      ctx.rotate(kneeL);
      ctx.beginPath(); ctx.roundRect(-8, 0, 17, 34, 5); ctx.fill(); ctx.stroke();
      ctx.restore();

      ctx.save();
      ctx.translate(-14, 24);
      ctx.rotate(hipR);
      ctx.fillStyle = "#6c757d";
      ctx.beginPath(); ctx.roundRect(-9, 0, 18, 32, 5); ctx.fill(); ctx.stroke();
      ctx.translate(0, 28);
      ctx.rotate(kneeR);
      ctx.beginPath(); ctx.roundRect(-8, 0, 17, 34, 5); ctx.fill(); ctx.stroke();
      ctx.restore();

      // Back Armored Arm
      ctx.save();
      ctx.translate(38, -36);
      ctx.rotate(-shB);
      ctx.fillStyle = "#8d99ae";
      ctx.beginPath(); ctx.roundRect(-2, 0, 16, 24, 6); ctx.fill(); ctx.stroke();
      ctx.translate(0, 22);
      ctx.rotate(-elbB);
      ctx.beginPath(); ctx.roundRect(-2, 0, 16, 26, 6); ctx.fill(); ctx.stroke();
      ctx.restore();

      // Emerald Tunic
      ctx.fillStyle = "#1b7a34";
      ctx.beginPath();
      ctx.moveTo(-34, -46);
      ctx.lineTo(34, -46);
      ctx.lineTo(28, 36);
      ctx.lineTo(-28, 36);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Steel Chest Cuirass
      ctx.fillStyle = "#adb5bd";
      ctx.beginPath();
      ctx.moveTo(-26, -42);
      ctx.lineTo(26, -42);
      ctx.lineTo(18, -2);
      ctx.lineTo(-18, -2);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Gold Cloak Medallions & Belt Buckle
      ctx.fillStyle = "#ffd60a";
      ctx.beginPath();
      ctx.arc(-28, -38, 7, 0, Math.PI * 2);
      ctx.arc(28, -38, 7, 0, Math.PI * 2);
      ctx.fill(); ctx.stroke();
      ctx.fillRect(-12, 10, 24, 12);
      ctx.strokeRect(-12, 10, 24, 12);

      // Front Gauntlet Arm (Striking or Casting Eldritch Energy)
      ctx.save();
      ctx.translate(-38, -36);
      ctx.rotate(-shF);
      ctx.fillStyle = "#8d99ae";
      ctx.beginPath(); ctx.roundRect(-14, 0, 16, 24, 6); ctx.fill(); ctx.stroke();
      ctx.translate(0, 22);
      ctx.rotate(-elbF);
      ctx.beginPath(); ctx.roundRect(-14, 0, 16, 26, 6); ctx.fill(); ctx.stroke();

      if (pose === "cast" || pose === "strike" || pose === "slam") {
        ctx.save();
        ctx.shadowColor = "#2dc653";
        ctx.shadowBlur = 24;
        ctx.fillStyle = "#b7efc5";
        ctx.beginPath();
        ctx.arc(-6, 28, 15, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }
      ctx.restore();

      // Deep Emerald Hood
      ctx.fillStyle = "#155d27";
      ctx.beginPath();
      ctx.moveTo(-26, -50);
      ctx.quadraticCurveTo(-28, -94, 0, -96);
      ctx.quadraticCurveTo(28, -94, 26, -50);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // Iconic Metallic Iron Mask
      ctx.fillStyle = unmaskedGlance ? "#d4a373" : "#ced4da";
      ctx.beginPath();
      ctx.moveTo(-16, -78);
      ctx.lineTo(16, -78);
      ctx.lineTo(14, -50);
      ctx.lineTo(0, -45);
      ctx.lineTo(-14, -50);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      if (!unmaskedGlance) {
        ctx.strokeStyle = "#495057";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(-12, -62); ctx.lineTo(12, -62);
        ctx.moveTo(-8, -53); ctx.lineTo(8, -53);
        ctx.stroke();
      }

      // Piercing Emerald Eyes
      ctx.fillStyle = "#2dc653";
      ctx.fillRect(-11, -70, 8, 3.5);
      ctx.fillRect(3, -70, 8, 3.5);

      // Rotating Arcane Mandala Shield
      if (mandalaShield) {
        ctx.save();
        ctx.translate(-58, -16);
        ctx.rotate(time * 2.8);
        ctx.strokeStyle = "#2dc653";
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.arc(0, 0, 68, 0, Math.PI * 2);
        ctx.stroke();

        ctx.strokeRect(-46, -46, 92, 92);
        ctx.rotate(Math.PI / 4);
        ctx.strokeRect(-46, -46, 92, 92);
        ctx.restore();
      }

      ctx.restore();
    }

    /* -------------------------------------------------------------------------
       MULTIVERSE INCURSION BACKDROP (2026 DOOMSDAY VISUALS)
       ------------------------------------------------------------------------- */
    function drawMultiverseBackdrop(time, incursionIntensity = 1, scrollSpeed = 0) {
      const sky = ctx.createLinearGradient(0, 0, 0, 600);
      sky.addColorStop(0, "#070b14");
      sky.addColorStop(0.55, "#102a1c");
      sky.addColorStop(1, "#1d3557");
      ctx.fillStyle = sky;
      ctx.fillRect(0, 0, 1280, 720);

      // Emerald Multiverse Incursion Rift
      ctx.save();
      ctx.shadowColor = "#2dc653";
      ctx.shadowBlur = 28 * incursionIntensity;
      ctx.strokeStyle = "#80ed99";
      ctx.lineWidth = 5 + incursionIntensity * 3;
      ctx.beginPath();
      ctx.moveTo(640, 0);
      ctx.lineTo(615 + Math.sin(time * 6) * 8, 110);
      ctx.lineTo(665 - Math.cos(time * 6) * 8, 220);
      ctx.lineTo(630, 340);
      ctx.stroke();

      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.moveTo(615, 110); ctx.lineTo(520, 175);
      ctx.moveTo(665, 220); ctx.lineTo(770, 275);
      ctx.stroke();
      ctx.restore();

      // Halftone comic shading
      ctx.fillStyle = halftonePattern;
      ctx.fillRect(0, 0, 1280, 720);

      // Parallax Metro Citadel Skyline
      const baseTowers = [
        { x: 50, w: 130, h: 370 },
        { x: 240, w: 155, h: 450 },
        { x: 520, w: 120, h: 310 },
        { x: 880, w: 150, h: 430 },
        { x: 1095, w: 140, h: 390 }
      ];
      const offset = (time * scrollSpeed) % 1400;
      for (const b of baseTowers) {
        const bx = ((b.x - offset) % 1400 + 1400) % 1400 - 120;
        ctx.fillStyle = "#0d1117";
        ctx.fillRect(bx, 600 - b.h, b.w, b.h);
        ctx.strokeStyle = "#000";
        ctx.lineWidth = 4;
        ctx.strokeRect(bx, 600 - b.h, b.w, b.h);

        ctx.fillStyle = "#ffd60a";
        for (let wy = 620 - b.h; wy < 560; wy += 38) {
          for (let wx = bx + 18; wx < bx + b.w - 22; wx += 34) {
            if ((Math.floor(wx) + wy) % 3 !== 0) ctx.fillRect(wx, wy, 12, 16);
          }
        }
      }

      // Floating Gravity-Warped Debris in Scenes 4 & 5
      if (incursionIntensity > 1.4) {
        for (const d of debrisChunks) {
          const dy = d.y - Math.sin(time * d.speed + d.rot) * 28;
          ctx.save();
          ctx.translate(d.x, dy);
          ctx.rotate(d.rot + time * 0.5);
          ctx.fillStyle = "#212529";
          ctx.strokeStyle = "#2dc653";
          ctx.lineWidth = 2;
          ctx.fillRect(-d.size / 2, -d.size / 2, d.size, d.size * 0.7);
          ctx.strokeRect(-d.size / 2, -d.size / 2, d.size, d.size * 0.7);
          ctx.restore();
        }
      }

      // Citadel Plaza Ground
      ctx.fillStyle = "#161b22";
      ctx.fillRect(0, 600, 1280, 120);
      ctx.fillStyle = "#2dc653";
      ctx.fillRect(0, 600, 1280, 5);
    }

    /* =========================================================================
       5. PLAYBACK ENGINE & HIGH-ACTION CHOREOGRAPHY DIRECTOR
       ========================================================================= */
    const state = {
      playing: false,
      pausedByUser: false,
      pausedForDecision: false,
      ended: false,
      elapsed: 0,
      lastFrameTime: 0,
      choice1: "centurion",
      choice2: "unibeam",
      triggeredDecisions: new Set(),
      lastSpokenLine: "",
      lastSceneId: -1,
      lastImpactBeat: ""
    };

    const hudScene = document.getElementById("scene-indicator");
    const hudSuit = document.getElementById("suit-indicator");
    const hudTimer = document.getElementById("timer-display");
    const progressFill = document.getElementById("progress-fill");
    const dialogueLayer = document.getElementById("dialogue-layer");
    const captionBox = document.getElementById("caption-box");
    const speakerName = document.getElementById("speaker-name");
    const captionText = document.getElementById("caption-text");
    const btnPause = document.getElementById("btn-pause");

    function formatTime(sec) {
      const m = Math.floor(sec / 60).toString().padStart(2, "0");
      const s = Math.floor(sec % 60).toString().padStart(2, "0");
      return `${m}:${s}`;
    }

    function getActiveSuit(t) {
      if (t < 90) return { code: "mk7", label: "ARMOR: MARK VII" };
      if (t < 164) {
        return state.choice1 === "hulkbuster"
          ? { code: "hulkbuster", label: "ARMOR: HULKBUSTER" }
          : { code: "centurion", label: "ARMOR: SILVER CENTURION" };
      }
      return { code: "mk85", label: "ARMOR: NANOTECH MK LXXXV" };
    }

    function triggerBeatImpact(beatId, x, y, color, sound) {
      if (state.lastImpactBeat !== beatId) {
        state.lastImpactBeat = beatId;
        spawnImpactFX(x, y, color, 16);
        if (sound) sfx.playSFX(sound);
      }
    }

    function renderFrame(t, dt = 0.016) {
      ctx.save();
      ctx.clearRect(0, 0, 1280, 720);

      const scene = SCENES.find(s => t >= s.start && t < s.end) || SCENES[SCENES.length - 1];
      const local = t - scene.start;
      const suitInfo = getActiveSuit(t);
      hudSuit.textContent = suitInfo.label;
      sfx.intensity = scene.intensity;

      // Dynamic Action Camera Framing & Impact Shake
      let camZoom = 1.0;
      let camX = 0;
      let camY = 0;
      let shake = 0;

      if (scene.id === 0) {
        camZoom = 1.02 + easeInOut(local / 15) * 0.14;
      } else if (scene.id === 1) {
        camZoom = 1.08;
        if ((local >= 14.8 && local <= 15.6) || (local >= 22.8 && local <= 23.6) || (local >= 30.8 && local <= 31.6)) {
          shake = 18;
        }
      } else if (scene.id === 2) {
        camZoom = 1.05;
        if ((local >= 18 && local <= 18.8) || (local >= 33 && local <= 34)) shake = 16;
      } else if (scene.id === 3) {
        camZoom = 1.08;
        if ((local >= 24 && local <= 25) || (local >= 34 && local <= 35)) shake = 20;
      } else if (scene.id === 4) {
        camZoom = 1.12;
        if ((local >= 9 && local <= 9.6) || (local >= 19 && local <= 19.6)) shake = 15;
      } else if (scene.id === 5) {
        camZoom = 1.1;
        if (local >= 12 && local <= 26) shake = 16;
      }

      if (shake > 0) {
        camX += (Math.random() - 0.5) * shake;
        camY += (Math.random() - 0.5) * shake;
      }

      ctx.translate(640 + camX, 360 + camY);
      ctx.scale(camZoom, camZoom);
      ctx.translate(-640, -360);

      // Draw Multiverse Backdrop (Fast skyline scroll during Scene 2 aerial dogfight!)
      const riftPower = scene.id >= 4 ? 1.8 : scene.id >= 2 ? 1.3 : 1.0;
      const scrollSpd = scene.id === 2 ? 260 : scene.id === 0 ? 90 : 0;
      drawMultiverseBackdrop(t, riftPower, scrollSpd);

      // =====================================================================
      // NONSTOP MARTIAL ARTS & AERIAL COMBAT CHOREOGRAPHY
      // =====================================================================
      if (scene.id === 0) {
        // PROLOGUE: High-speed aerial fly-by & energy surge
        drawSpeedLines(1, "rgba(0, 245, 212, 0.2)", t);
        const heroX = lerp(180, 440, easeInOut(local / 15));
        const heroY = 360 + Math.sin(t * 4) * 28;
        drawIronHero({
          x: heroX, y: heroY, scale: 1.25, suit: "mk7",
          lean: 0.38, pose: "fly", animPhase: t * 8, thruster: 1.3, ghostTrail: true, time: t
        });
        drawDoctorDoom({
          x: 910, y: 465 + Math.cos(t * 3) * 18, scale: 1.25,
          pose: "cast", capeBillow: 16, mandalaShield: true, time: t
        });
        drawComicActionWord("DOOMSDAY", 640, 145, -0.04, "#ffd60a", 1.15);

      } else if (scene.id === 1) {
        // SCENE 1 (35s): Descent -> 3-Point Landing -> Sprint -> Flying Uppercut -> Rapid Brawl!
        if (local < 15) {
          // Beat 1: Doom descends slamming arcane lightning; Hero dives supersonic
          const doomY = lerp(180, 495, easeInOut(local / 11));
          drawDoctorDoom({
            x: 860, y: doomY, scale: 1.24, pose: local > 9 ? "slam" : "cast",
            capeBillow: 14, time: t
          });
          if (local > 11) {
            const dropT = clamp01((local - 11) / 3.8);
            const hx = lerp(60, 320, easeInOut(dropT));
            const hy = lerp(40, 515, easeInOut(dropT));
            drawSpeedLines(1, "rgba(255, 214, 10, 0.25)", t);
            drawIronHero({
              x: hx, y: hy, scale: 1.24, suit: "mk7",
              lean: dropT < 0.95 ? 0.55 : 0,
              pose: dropT < 0.95 ? "fly" : "crouch",
              thruster: dropT < 0.95 ? 1.4 : 0,
              ghostTrail: dropT < 0.95,
              time: t
            });
            if (dropT >= 0.95) {
              triggerBeatImpact("s1_land", 320, 560, "#ffd60a", "thunder");
              drawComicActionWord("KRA-THOOM!", 340, 420, -0.08, "#ffd60a", 0.95);
            }
          }
        } else if (local < 23) {
          // Beat 2: Hero sprints across plaza and launches a flying repulsor uppercut!
          const p = clamp01((local - 15) / 8);
          const hx = lerp(320, 770, easeInOut(p));
          const hy = p < 0.65 ? 510 : lerp(510, 415, (p - 0.65) / 0.35);
          const isUppercut = p >= 0.65;
          drawIronHero({
            x: hx, y: hy, scale: 1.24, suit: "mk7",
            lean: isUppercut ? -0.15 : 0.24,
            pose: isUppercut ? "uppercut" : "sprint",
            animPhase: t * 18,
            thruster: isUppercut ? 1.3 : 0.4,
            ghostTrail: isUppercut,
            time: t
          });
          drawDoctorDoom({
            x: 860, y: 495, scale: 1.24,
            pose: isUppercut ? "recoil" : "block",
            lean: isUppercut ? 0.22 : 0,
            capeBillow: 10,
            time: t
          });
          if (isUppercut) {
            triggerBeatImpact("s1_uppercut", 820, 410, "#00f5d4", "repulsor");
            drawComicActionWord("SHORYU-BLAST!!", 780, 290, -0.06, "#00f5d4", 1.0);
          }
        } else {
          // Beat 3 (23-35s): Fierce close-quarters melee exchange!
          const exchange = Math.sin(local * 5.5);
          const heroAttacking = exchange > 0;
          drawIronHero({
            x: 720 + exchange * 35, y: 495, scale: 1.24, suit: "mk7",
            lean: heroAttacking ? 0.16 : -0.14,
            pose: heroAttacking ? (Math.sin(local * 2.7) > 0 ? "punch" : "kick") : "block",
            thruster: 0.3,
            ghostTrail: heroAttacking,
            time: t
          });
          drawDoctorDoom({
            x: 855 + exchange * 28, y: 495, scale: 1.24,
            lean: heroAttacking ? 0.15 : -0.16,
            pose: heroAttacking ? "block" : "strike",
            capeBillow: 12,
            time: t
          });
          if (Math.abs(exchange) > 0.92) {
            triggerBeatImpact("s1_clash_" + Math.floor(local * 2), 795, 465, "#ffd60a", "thunder");
            drawComicActionWord("BAM! CRACK!", 790, 340, 0.05, "#ffd60a", 0.95);
          }
        }

      } else if (scene.id === 2) {
        // SCENE 2 (40s): High-Speed Aerial Dogfight & Homing Arcane Orbs!
        drawSpeedLines(1, "rgba(45, 198, 83, 0.18)", t);

        if (local < 22) {
          // Hero weaves up & down dodging Doom's emerald energy orbs while firing rapid bolts!
          const weaveY = 340 + Math.sin(local * 2.6) * 145;
          const dashX = 360 + Math.cos(local * 1.8) * 90;
          const firing = Math.sin(local * 7) > 0;

          drawIronHero({
            x: dashX, y: weaveY, scale: 1.22, suit: "mk7",
            lean: 0.35 + Math.cos(local * 2.6) * 0.25,
            pose: firing ? "blast" : "fly",
            animPhase: t * 10,
            thruster: 1.35,
            ghostTrail: true,
            time: t
          });

          const doomY = 360 + Math.cos(local * 2.1) * 110;
          drawDoctorDoom({
            x: 910, y: doomY, scale: 1.24,
            pose: "cast", capeBillow: 18, mandalaShield: firing, time: t
          });

          // Homing green eldritch orbs flying left
          for (let o = 0; o < 3; o++) {
            const orbProgress = ((local * 0.8 + o * 0.33) % 1);
            const ox = lerp(850, 120, orbProgress);
            const oy = doomY + Math.sin(orbProgress * 6 + o * 2) * 95;
            ctx.save();
            ctx.shadowColor = "#2dc653";
            ctx.shadowBlur = 18;
            ctx.fillStyle = "#b7efc5";
            ctx.beginPath(); ctx.arc(ox, oy, 14, 0, Math.PI * 2); ctx.fill();
            ctx.restore();
          }

          // Rapid-fire cyan repulsor bolts flying right
          if (firing) {
            const boltX = lerp(dashX + 85, 835, (local * 3) % 1);
            ctx.fillStyle = "#00f5d4";
            ctx.fillRect(boltX, weaveY - 12, 65, 10);
          }
        } else {
          // Beat 2 (22-40s): Hero teleports/flanks behind Doom for a spinning kick, then gets blasted back!
          const flankPhase = (local - 22) / 18;
          if (flankPhase < 0.55) {
            const hx = lerp(320, 990, easeInOut(flankPhase / 0.55));
            drawIronHero({
              x: hx, y: 410, scale: 1.24, suit: "mk7",
              dir: hx > 860 ? -1 : 1,
              lean: -0.25,
              pose: "kick",
              thruster: 1.4,
              ghostTrail: true,
              time: t
            });
            drawDoctorDoom({
              x: 840, y: 430, scale: 1.24,
              pose: flankPhase > 0.42 ? "recoil" : "cast",
              capeBillow: 16,
              time: t
            });
            if (flankPhase > 0.42) {
              triggerBeatImpact("s2_kick", 880, 415, "#00f5d4", "repulsor");
              drawComicActionWord("WHAM!!", 910, 300, 0.08, "#00f5d4", 1.1);
            }
          } else {
            // Doom unleashes omni-directional emerald shockwave knocking Hero back!
            const knock = clamp01((flankPhase - 0.55) / 0.45);
            const hx = lerp(960, 290, easeInOut(knock));
            drawDoctorDoom({
              x: 840, y: 430, scale: 1.26, pose: "slam", capeBillow: 22, time: t
            });
            drawIronHero({
              x: hx, y: 430 + Math.sin(knock * Math.PI) * -60, scale: 1.22, suit: "mk7",
              dir: 1, lean: -0.45, pose: "recoil", thruster: 0.5, ghostTrail: true, time: t
            });
            triggerBeatImpact("s2_nova", 840, 430, "#2dc653", "arcane");
            drawComicActionWord("DOOM-NOVA!!", 640, 250, -0.05, "#2dc653", 1.2);
          }
        }

      } else if (scene.id === 3) {
        // SCENE 3 (45s): Mid-Air Suit Assembly + Specialized Suit Counter-Attack!
        const isHulkbuster = state.choice1 === "hulkbuster";
        const assembleProg = clamp01(local / 9);

        if (!isHulkbuster) {
          // SILVER CENTURION: Mid-air armor snap -> Deflecting Magic -> Energy Blade Dash Slash!
          const dashProg = local > 20 ? easeInOut((local - 20) / 14) : 0;
          const hx = lerp(330, 770, dashProg);
          const hy = 445 - Math.sin(dashProg * Math.PI) * 70;

          drawIronHero({
            x: hx, y: hy, scale: 1.24, suit: "centurion",
            lean: dashProg > 0.1 && dashProg < 0.9 ? 0.42 : 0,
            pose: dashProg > 0.75 ? "punch" : "fly",
            thruster: 1.25,
            shield: local >= 8 && local <= 20,
            energyBlade: local > 18,
            armorAssemble: assembleProg,
            ghostTrail: dashProg > 0.1 && dashProg < 0.95,
            time: t
          });

          drawDoctorDoom({
            x: 880, y: 485, scale: 1.24,
            pose: dashProg > 0.8 ? "recoil" : "cast",
            mandalaShield: dashProg > 0.65,
            capeBillow: 14,
            time: t
          });

          if (local >= 8 && local <= 20) {
            ctx.strokeStyle = "#2dc653";
            ctx.lineWidth = 12;
            ctx.beginPath();
            ctx.moveTo(830, 445); ctx.lineTo(485, 435); ctx.lineTo(620, 180);
            ctx.stroke();
            drawComicActionWord("DEFLECT!", 510, 300, -0.08, "#48cae4", 1.0);
          } else if (dashProg > 0.8) {
            triggerBeatImpact("s3_blade", 830, 455, "#48cae4", "repulsor");
            drawComicActionWord("SLASH-CLANG!!", 790, 320, 0.07, "#48cae4", 1.15);
          }
        } else {
          // HULKBUSTER: Orbital Drop Assembly -> Heavy 3-Hit Combo (Left Hook, Right Cross, Ground Slam)!
          const chargeProg = local > 10 ? easeInOut((local - 10) / 10) : 0;
          const hx = lerp(290, 710, chargeProg);
          const comboCycle = local > 20 ? (local - 20) % 6 : 0;
          let hbPose = "sprint";
          if (local > 20) {
            if (comboCycle < 2) hbPose = "punch";
            else if (comboCycle < 4) hbPose = "uppercut";
            else hbPose = "crouch";
          }

          drawIronHero({
            x: hx, y: 485, scale: 1.22, suit: "hulkbuster",
            lean: hbPose === "sprint" ? 0.25 : 0.1,
            pose: hbPose,
            animPhase: t * 14,
            thruster: 0.7,
            armorAssemble: assembleProg,
            ghostTrail: chargeProg > 0.1 && chargeProg < 0.9,
            time: t
          });

          drawDoctorDoom({
            x: 880, y: 485, scale: 1.24,
            pose: local > 21 ? "block" : "cast",
            mandalaShield: local > 20,
            capeBillow: 16,
            time: t
          });

          if (local > 21 && Math.sin(local * 3.1) > 0.85) {
            triggerBeatImpact("s3_hb_" + Math.floor(local), 815, 460, "#ffd60a", "thunder");
            drawComicActionWord("KRA-SMASH!!", 780, 320, 0.06, "#ffd60a", 1.2);
          }
        }

      } else if (scene.id === 4) {
        // SCENE 4 (40s): Gravity-Warping Teleport Ambush & Mark LXXXV Nanotech Suit-Up!
        const nanoFormed = local >= 26;
        // Doom teleports between right (880) and left-flank (210) in green flashes!
        const telePhase = Math.floor(local / 8) % 2;
        const doomX = local < 24 ? (telePhase === 0 ? 870 : 210) : 860;
        const doomDir = doomX < 500 ? 1 : -1;
        const justTeleported = (local % 8) < 0.6 && local < 24;

        drawIronHero({
          x: 520 + Math.sin(local * 2.5) * 60,
          y: 440 + Math.cos(local * 3) * 20,
          scale: 1.24,
          suit: nanoFormed ? "mk85" : suitInfo.code,
          dir: doomDir === 1 ? -1 : 1,
          lean: 0.08,
          pose: nanoFormed ? "blast" : (justTeleported ? "block" : "kick"),
          thruster: 1.0,
          nanotechWings: nanoFormed,
          ghostTrail: true,
          time: t
        });

        drawDoctorDoom({
          x: doomX,
          y: 465,
          scale: 1.28,
          dir: doomDir,
          pose: local < 24 ? "strike" : "cast",
          capeBillow: 18,
          teleportFlash: justTeleported ? 1.0 : 0,
          unmaskedGlance: local >= 24 && local <= 33,
          time: t
        });

        if (justTeleported) {
          triggerBeatImpact("s4_tele_" + Math.floor(local / 8), doomX, 465, "#2dc653", "arcane");
          drawComicActionWord("BAMF-STRIKE!", doomX, 310, -0.07, "#2dc653", 0.95);
        }
        if (nanoFormed) {
          drawComicActionWord("MARK LXXXV!", 520, 260, -0.05, "#90e0ef", 1.0);
        }

      } else if (scene.id === 5) {
        // SCENE 5 (40s): High-Octane Finale (Beam Struggle vs. Aerial Grapple Rift Seal!)
        const isUnibeam = state.choice2 === "unibeam";

        if (isUnibeam) {
          // ENDING A: Dash through lightning -> Point-Blank Nanotech Unibeam Beam Struggle!
          const dashIn = clamp01(local / 8);
          const hx = lerp(240, 410, easeInOut(dashIn));
          const beamActive = local >= 8 && local <= 30;
          const beamPush = beamActive ? easeInOut((local - 8) / 22) : 0;
          const clashX = lerp(630, 860, beamPush);

          drawIronHero({
            x: hx, y: 445, scale: 1.26, suit: "mk85",
            lean: beamActive ? -0.08 : 0.35,
            pose: beamActive ? "blast" : "fly",
            thruster: 1.35,
            nanotechWings: true,
            ghostTrail: !beamActive,
            time: t
          });

          drawDoctorDoom({
            x: lerp(880, 960, beamPush),
            y: 485,
            scale: 1.24,
            pose: beamPush > 0.75 ? "recoil" : "cast",
            mandalaShield: beamActive && beamPush < 0.85,
            capeBillow: 20,
            time: t
          });

          if (beamActive) {
            // Golden Unibeam vs Emerald Doom Beam Tug-of-War!
            ctx.save();
            ctx.shadowColor = "#ffd60a";
            ctx.shadowBlur = 32;
            ctx.strokeStyle = "#ffffff";
            ctx.lineWidth = 32;
            ctx.beginPath(); ctx.moveTo(hx + 20, 415); ctx.lineTo(clashX, 445); ctx.stroke();

            ctx.shadowColor = "#2dc653";
            ctx.strokeStyle = "#2dc653";
            ctx.lineWidth = 26;
            ctx.beginPath(); ctx.moveTo(850, 450); ctx.lineTo(clashX, 445); ctx.stroke();

            // Clash energy sphere
            ctx.fillStyle = "#ffd60a";
            ctx.beginPath(); ctx.arc(clashX, 445, 34 + Math.sin(t * 40) * 8, 0, Math.PI * 2); ctx.fill();
            ctx.restore();

            drawComicActionWord("UNIBEAM OVERLOAD!!", 640, 220, -0.04, "#ffd60a", 1.25);
            if (beamPush > 0.85) {
              triggerBeatImpact("s5_shatter", 880, 465, "#ffd60a", "thunder");
            }
          }
        } else {
          // ENDING B: Aerial Grapple & Supersonic Thruster Surge into the Multiverse Spire!
          const surge = easeInOut(clamp01((local - 6) / 24));
          const liftY = lerp(470, 175, surge);
          const spinX = 640 + Math.sin(surge * Math.PI * 3) * 80 * (1 - surge);

          drawSpeedLines(-1, "rgba(0, 245, 212, 0.25)", t);

          drawIronHero({
            x: spinX - 45, y: liftY + 35, scale: 1.24, suit: "mk85",
            lean: -0.25, pose: "uppercut", thruster: 1.5, nanotechWings: true, ghostTrail: true, time: t
          });

          const doomScale = surge > 0.78 ? Math.max(0, 1.24 * (1 - (surge - 0.78) / 0.22)) : 1.24;
          if (doomScale > 0.02) {
            drawDoctorDoom({
              x: spinX + 45, y: liftY - 25, scale: doomScale,
              pose: "recoil", capeBillow: 24, teleportFlash: surge > 0.75 ? 0.9 : 0, time: t
            });
          }

          if (local >= 8 && local <= 32) {
            ctx.save();
            ctx.shadowColor = "#00f5d4";
            ctx.shadowBlur = 30;
            ctx.strokeStyle = "#90e0ef";
            ctx.lineWidth = 22;
            ctx.beginPath(); ctx.moveTo(spinX - 25, liftY); ctx.lineTo(640, 140); ctx.stroke();
            ctx.restore();
            drawComicActionWord("RIFT SEALED!!", 640, 120, 0.04, "#00f5d4", 1.25);
            if (surge > 0.82) {
              triggerBeatImpact("s5_banish", 640, 175, "#00f5d4", "arcane");
            }
          }
        }
      }

      // Draw active shockwaves & sparks
      updateAndDrawFX(dt);

      // Smooth Scene Cross-Fade Transition (0.7s)
      if (local < 0.7) {
        const alpha = 1 - local / 0.7;
        ctx.fillStyle = `rgba(0, 0, 0, ${alpha})`;
        ctx.fillRect(0, 0, 1280, 720);
      }

      ctx.restore();

      // Comic Book Frame Border
      ctx.strokeStyle = "#000";
      ctx.lineWidth = 14;
      ctx.strokeRect(0, 0, 1280, 720);
    }

    function togglePause() {
      if (!state.playing || state.pausedForDecision || state.ended) return;
      state.pausedByUser = !state.pausedByUser;
      const pauseOverlay = document.getElementById("pause-overlay");

      if (state.pausedByUser) {
        btnPause.textContent = "RESUME";
        btnPause.classList.add("pause-active");
        pauseOverlay.classList.remove("hidden");
        sfx.stopMusic();
      } else {
        btnPause.textContent = "PAUSE";
        btnPause.classList.remove("pause-active");
        pauseOverlay.classList.add("hidden");
        sfx.startMusic();
        state.lastSpokenLine = "";
        state.lastFrameTime = performance.now();
        requestAnimationFrame(gameLoop);
      }
    }

    function showDecision(decision) {
      state.pausedForDecision = true;
      state.triggeredDecisions.add(decision.id);
      dialogueLayer.style.display = "none";

      const overlay = document.getElementById("decision-overlay");
      const questionEl = document.getElementById("decision-question");
      const container = document.getElementById("choice-container");

      questionEl.textContent = decision.question;
      container.innerHTML = "";

      decision.options.forEach(opt => {
        const card = document.createElement("div");
        card.className = "choice-card";
        card.innerHTML = `
          <div class="choice-tag">${opt.tag}</div>
          <div class="choice-title">${opt.title}</div>
          <div class="choice-desc">${opt.desc}</div>
        `;
        card.onclick = () => {
          if (decision.id === 1) state.choice1 = opt.value;
          if (decision.id === 2) state.choice2 = opt.value;
          sfx.playSFX("suitup");
          overlay.classList.add("hidden");
          state.pausedForDecision = false;
          state.lastFrameTime = performance.now();
          requestAnimationFrame(gameLoop);
        };
        container.appendChild(card);
      });

      overlay.classList.remove("hidden");
    }

    function finishMovie() {
      state.playing = false;
      state.ended = true;
      sfx.stopMusic();
      dialogueLayer.style.display = "none";

      const endLabel = document.getElementById("ending-label");
      const endTitle = document.getElementById("ending-title");

      if (state.choice2 === "unibeam") {
        endLabel.textContent = "ENDING 1 OF 2 • NANOTECH OVERLOAD";
        endTitle.textContent = "DOOM SHATTERED, ARMOR DEPLETED";
      } else {
        endLabel.textContent = "ENDING 2 OF 2 • MULTIVERSE SEALED";
        endTitle.textContent = "DOCTOR DOOM BANISHED";
      }

      document.getElementById("credits-overlay").classList.remove("hidden");
    }

    function gameLoop(now) {
      if (!state.playing || state.pausedByUser || state.pausedForDecision) return;

      const dt = Math.min(0.1, (now - state.lastFrameTime) / 1000);
      state.lastFrameTime = now;
      state.elapsed += dt;

      const clamped = Math.min(TOTAL_DURATION, state.elapsed);
      const activeScene = SCENES.find(s => clamped >= s.start && clamped < s.end) || SCENES[SCENES.length - 1];
      hudScene.textContent = activeScene.title;
      hudTimer.textContent = `${formatTime(clamped)} / ${formatTime(TOTAL_DURATION)}`;
      progressFill.style.width = `${(clamped / TOTAL_DURATION) * 100}%`;

      if (activeScene.id !== state.lastSceneId) {
        state.lastSceneId = activeScene.id;
        if (activeScene.id === 1) sfx.playSFX("thunder");
        if (activeScene.id === 2) sfx.playSFX("repulsor");
        if (activeScene.id === 3) sfx.playSFX("suitup");
        if (activeScene.id === 4) sfx.playSFX("arcane");
        if (activeScene.id === 5) sfx.playSFX("suitup");
      }

      for (const dec of DECISIONS) {
        if (!state.triggeredDecisions.has(dec.id) && state.elapsed >= dec.triggerTime) {
          renderFrame(state.elapsed, dt);
          showDecision(dec);
          return;
        }
      }

      const beat = getDialogueBeat(state.elapsed, state.choice1, state.choice2);
      if (beat) {
        dialogueLayer.style.display = "block";
        speakerName.textContent = beat.speaker;
        captionText.textContent = beat.text;
        captionBox.className = "comic-caption " + beat.style;

        if (beat.text !== state.lastSpokenLine) {
          state.lastSpokenLine = beat.text;
          sfx.speak(beat.text, beat.style);
        }
      } else {
        dialogueLayer.style.display = "none";
      }

      renderFrame(state.elapsed, dt);

      if (state.elapsed >= TOTAL_DURATION) {
        finishMovie();
        return;
      }

      requestAnimationFrame(gameLoop);
    }

    async function startOrRestartMovie() {
      const reloading = await checkForNewBuild(false);
      if (reloading) return;

      document.getElementById("start-overlay").classList.add("hidden");
      document.getElementById("pause-overlay").classList.add("hidden");
      document.getElementById("decision-overlay").classList.add("hidden");
      document.getElementById("credits-overlay").classList.add("hidden");

      btnPause.textContent = "PAUSE";
      btnPause.classList.remove("pause-active");

      fxRings.length = 0;
      fxSparks.length = 0;

      state.playing = true;
      state.pausedByUser = false;
      state.pausedForDecision = false;
      state.ended = false;
      state.elapsed = 0;
      state.choice1 = "centurion";
      state.choice2 = "unibeam";
      state.triggeredDecisions.clear();
      state.lastSpokenLine = "";
      state.lastSceneId = -1;
      state.lastImpactBeat = "";

      sfx.startMusic();
      state.lastFrameTime = performance.now();
      requestAnimationFrame(gameLoop);
    }

    // Event Listeners
    document.getElementById("btn-start").addEventListener("click", startOrRestartMovie);
    document.getElementById("btn-restart-hud").addEventListener("click", startOrRestartMovie);
    document.getElementById("btn-restart-end").addEventListener("click", startOrRestartMovie);
    btnPause.addEventListener("click", togglePause);
    document.getElementById("btn-resume-overlay").addEventListener("click", togglePause);

    window.addEventListener("keydown", (e) => {
      if (e.code === "Space" || e.key === "p" || e.key === "P") {
        if (state.playing && !state.pausedForDecision && !state.ended) {
          e.preventDefault();
          togglePause();
        }
      }
    });

    document.getElementById("btn-mute").addEventListener("click", (e) => {
      const isMuted = sfx.toggleMute();
      e.target.textContent = isMuted ? "SFX: OFF" : "SFX: ON";
    });

    // Draw initial cover frame on load
    renderFrame(2);
  </script>
</body>
</html>
