<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no">
  <title>Woven by Cupids</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #06050e;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      color: #fff;
      touch-action: manipulation;
      user-select: none;
    }

    canvas#scene {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: manipulation;
    }

    /* Glass Controls */
    .controls {
      position: fixed;
      top: calc(14px + env(safe-area-inset-top, 0px));
      right: calc(14px + env(safe-area-inset-right, 0px));
      display: flex;
      gap: 10px;
      z-index: 20;
      transition: opacity 0.6s ease;
      opacity: 1;
    }

    .controls.idle {
      opacity: 0.22;
    }

    .controls:hover, .controls:focus-within {
      opacity: 1;
    }

    .glass-btn {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      border: 1px solid rgba(255, 220, 240, 0.28);
      background: rgba(24, 14, 42, 0.45);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      color: #ffe8f4;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: transform 0.18s ease, background 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.15);
      position: relative;
      outline: none;
    }

    .glass-btn:hover {
      transform: translateY(-1px) scale(1.06);
      background: rgba(65, 32, 92, 0.65);
      border-color: rgba(255, 190, 225, 0.65);
      box-shadow: 0 6px 22px rgba(235, 110, 185, 0.35);
    }

    .glass-btn:active {
      transform: scale(0.95);
    }

    .glass-btn svg {
      width: 19px;
      height: 19px;
      stroke: currentColor;
      fill: none;
      stroke-width: 1.85;
      stroke-linecap: round;
      stroke-linejoin: round;
    }

    .glass-btn.muted svg {
      opacity: 0.65;
    }

    @media (max-width: 600px) {
      .controls {
        top: auto;
        bottom: calc(16px + env(safe-area-inset-bottom, 0px));
        right: 50%;
        transform: translateX(50%);
        gap: 12px;
      }
      .glass-btn {
        width: 44px;
        height: 44px;
      }
    }

    /* Music Hint Pill */
    .music-hint {
      position: fixed;
      bottom: calc(22px + env(safe-area-inset-bottom, 0px));
      left: 50%;
      transform: translateX(-50%);
      padding: 8px 18px;
      border-radius: 999px;
      background: rgba(26, 14, 46, 0.58);
      border: 1px solid rgba(255, 210, 235, 0.35);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      color: #ffdcf0;
      font-size: 13px;
      letter-spacing: 0.03em;
      pointer-events: none;
      z-index: 15;
      animation: pulseHint 2.2s ease-in-out infinite;
      transition: opacity 0.5s ease;
      white-space: nowrap;
      box-shadow: 0 4px 20px rgba(180, 90, 160, 0.25);
    }

    @media (max-width: 600px) {
      .music-hint {
        bottom: calc(74px + env(safe-area-inset-bottom, 0px));
        font-size: 12px;
      }
    }

    .music-hint.hidden {
      opacity: 0;
    }

    @keyframes pulseHint {
      0%, 100% { opacity: 0.65; transform: translateX(-50%) scale(0.98); }
      50% { opacity: 1; transform: translateX(-50%) scale(1.03); }
    }

    /* Drag-and-drop overlay */
    .drop-overlay {
      position: fixed;
      inset: 0;
      background: rgba(16, 8, 34, 0.72);
      backdrop-filter: blur(6px);
      border: 3px dashed rgba(255, 180, 220, 0.75);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 50;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    .drop-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    .drop-overlay span {
      font-size: clamp(18px, 4vw, 28px);
      color: #ffe3f2;
      text-shadow: 0 0 24px rgba(255, 130, 200, 0.8);
      letter-spacing: 0.04em;
    }

    /* Custom Name Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(6, 4, 14, 0.68);
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 40;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
      padding: 20px;
    }

    .modal-backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }

    .modal-card {
      width: 100%;
      max-width: 340px;
      background: rgba(24, 14, 42, 0.92);
      border: 1px solid rgba(255, 200, 230, 0.35);
      border-radius: 20px;
      padding: 24px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6), 0 0 40px rgba(220, 120, 200, 0.18);
      text-align: center;
    }

    .modal-card h2 {
      font-size: 18px;
      font-weight: 500;
      color: #ffe4f4;
      margin-bottom: 14px;
      letter-spacing: 0.02em;
    }

    .modal-card input {
      width: 100%;
      padding: 11px 14px;
      border-radius: 12px;
      border: 1px solid rgba(255, 200, 230, 0.35);
      background: rgba(10, 6, 22, 0.65);
      color: #fff;
      font-size: 16px;
      text-align: center;
      outline: none;
      margin-bottom: 18px;
    }

    .modal-card input:focus {
      border-color: #ff9ed2;
      box-shadow: 0 0 0 3px rgba(255, 130, 195, 0.2);
    }

    .modal-actions {
      display: flex;
      gap: 10px;
      justify-content: center;
    }

    .modal-btn {
      padding: 9px 20px;
      border-radius: 999px;
      border: 1px solid rgba(255, 200, 230, 0.3);
      background: rgba(255, 255, 255, 0.08);
      color: #ffe4f4;
      font-size: 14px;
      cursor: pointer;
      transition: background 0.2s ease, transform 0.15s ease;
    }

    .modal-btn:hover {
      background: rgba(255, 255, 255, 0.16);
    }

    .modal-btn.primary {
      background: linear-gradient(135deg, #d86aa8, #9d68e0);
      border-color: transparent;
      color: #fff;
      box-shadow: 0 4px 16px rgba(210, 100, 175, 0.4);
    }

    .modal-btn.primary:hover {
      transform: translateY(-1px);
    }

    /* Hidden file input */
    #fileInput {
      display: none;
    }

    /* Tiny toast */
    .toast {
      position: fixed;
      top: calc(18px + env(safe-area-inset-top, 0px));
      left: 50%;
      transform: translateX(-50%) translateY(-12px);
      padding: 8px 18px;
      border-radius: 999px;
      background: rgba(30, 16, 52, 0.85);
      border: 1px solid rgba(255, 200, 230, 0.35);
      color: #ffe4f4;
      font-size: 13px;
      pointer-events: none;
      opacity: 0;
      z-index: 60;
      transition: opacity 0.3s ease, transform 0.3s ease;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>
  <canvas id="scene"></canvas>

  <!-- Round Glass Controls -->
  <div class="controls" id="controls">
    <button class="glass-btn" id="btnUpload" title="Upload photo (U)" aria-label="Upload photo">
      <svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
    </button>
    <button class="glass-btn" id="btnName" title="Change name (N)" aria-label="Change name">
      <svg viewBox="0 0 24 24"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg>
    </button>
    <button class="glass-btn" id="btnReplay" title="Replay (R)" aria-label="Replay">
      <svg viewBox="0 0 24 24"><polyline points="23 4 23 10 17 10"/><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/></svg>
    </button>
    <button class="glass-btn" id="btnSave" title="Save PNG (S)" aria-label="Save PNG">
      <svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
    </button>
    <button class="glass-btn" id="btnSound" title="Sound on/off (M)" aria-label="Toggle sound">
      <svg id="soundIconOn" viewBox="0 0 24 24"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/></svg>
      <svg id="soundIconOff" viewBox="0 0 24 24" style="display:none"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/></svg>
    </button>
  </div>

  <div class="music-hint" id="musicHint">♪ Click anywhere for music</div>
  <div class="drop-overlay" id="dropOverlay"><span>Drop a photo to weave it ✨</span></div>
  <div class="toast" id="toast"></div>

  <!-- Name Dialog -->
  <div class="modal-backdrop" id="nameModal">
    <div class="modal-card">
      <h2>Name to write in the sky</h2>
      <input type="text" id="nameInput" maxlength="26" placeholder="Aarzoo" autocomplete="off">
      <div class="modal-actions">
        <button class="modal-btn" id="nameCancel">Cancel</button>
        <button class="modal-btn primary" id="nameSave">Weave Name</button>
      </div>
    </div>
  </div>

  <input type="file" id="fileInput" accept="image/*">

  <script>
  (() => {
    "use strict";

    // =========================================================================
    // CONFIG & STATE
    // =========================================================================
    const isTouchDevice = ('ontouchstart' in window) || navigator.maxTouchPoints > 0;
    const isPhone = () => window.innerWidth < 700;

    const STORAGE_SOUND_KEY = 'cupid_weave_sound_enabled';
    const STORAGE_NAME_KEY = 'cupid_weave_name';

    const state = {
      name: localStorage.getItem(STORAGE_NAME_KEY) || 'Aarzoo',
      soundEnabled: localStorage.getItem(STORAGE_SOUND_KEY) !== 'false',
      audioUnlocked: false,
      phase: 'loading', // 'weaving' | 'bloom' | 'writing' | 'display' | 'fadeout'
      phaseTime: 0,
      weaveDuration: 15.0,
      weaveProgress: 0,
      lastGlowUpdate: 0,
      idleTimer: 0,
      sourceImage: null,
      usingFallback: false,
      // Viewport
      w: window.innerWidth,
      h: window.innerHeight,
      dpr: Math.min(window.devicePixelRatio || 1, 2),
      lastResizeW: window.innerWidth,
      // Portrait layout rect
      portX: 0, portY: 0, portW: 0, portH: 0,
      // Name layout
      nameX: 0, nameY: 0, nameW: 0, nameH: 0,
      // Particles
      hearts: [],
      sparkles: [],
      glitter: [],
      // Fadeout drift
      driftOffset: 0,
      driftAlpha: 1,
      // Current chord index for music harp plucks
      currentChordIdx: 0,
      lastHarpTime: 0
    };

    const canvas = document.getElementById('scene');
    const ctx = canvas.getContext('2d');

    const controlsEl = document.getElementById('controls');
    const musicHintEl = document.getElementById('musicHint');
    const dropOverlayEl = document.getElementById('dropOverlay');
    const toastEl = document.getElementById('toast');
    const nameModalEl = document.getElementById('nameModal');
    const nameInputEl = document.getElementById('nameInput');
    const fileInputEl = document.getElementById('fileInput');
    const soundIconOn = document.getElementById('soundIconOn');
    const soundIconOff = document.getElementById('soundIconOff');
    const btnSound = document.getElementById('btnSound');

    if (isTouchDevice) {
      musicHintEl.textContent = '♪ Tap anywhere for music';
    }

    function showToast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add('show');
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => toastEl.classList.remove('show'), 2200);
    }

    function updateSoundUI() {
      soundIconOn.style.display = state.soundEnabled ? 'block' : 'none';
      soundIconOff.style.display = state.soundEnabled ? 'none' : 'block';
      btnSound.classList.toggle('muted', !state.soundEnabled);
    }
    updateSoundUI();

    function resetIdleTimer() {
      state.idleTimer = 0;
      controlsEl.classList.remove('idle');
    }

    // =========================================================================
    // AUDIO ENGINE — Live Web Audio Lullaby (68 BPM, D Major, 8-bar progression)
    // =========================================================================
    const Music = (() => {
      let ac = null;
      let masterGain = null;
      let reverbNode = null;
      let reverbGain = null;
      let dryGain = null;
      let schedTimer = null;
      let nextStepTime = 0;
      let stepIndex = 0;

      const BPM = 68;
      const BEAT = 60 / BPM; // ~0.882s
      const EIGHTH = BEAT / 2;

      // D major 8-bar progression: D - A/C# - Bm7 - F#m7 - G - D/F# - Em7 - A7sus4
      const midiToFreq = m => 440 * Math.pow(2, (m - 69) / 12);
      const CHORDS = [
        { bass: 38, pad: [50, 54, 57, 62], arp: [62, 66, 69, 74, 69, 66, 78, 69] }, // Dmaj
        { bass: 37, pad: [49, 52, 57, 61], arp: [61, 64, 69, 73, 69, 64, 76, 69] }, // A/C#
        { bass: 35, pad: [47, 50, 54, 59], arp: [59, 62, 66, 71, 66, 62, 74, 66] }, // Bm7
        { bass: 42, pad: [49, 52, 54, 61], arp: [61, 64, 66, 73, 66, 64, 76, 66] }, // F#m7
        { bass: 43, pad: [47, 50, 55, 62], arp: [62, 67, 71, 74, 71, 67, 79, 71] }, // G
        { bass: 42, pad: [50, 54, 57, 62], arp: [62, 66, 69, 74, 69, 66, 78, 69] }, // D/F#
        { bass: 40, pad: [47, 50, 55, 59], arp: [59, 62, 67, 71, 67, 62, 74, 67] }, // Em7
        { bass: 45, pad: [45, 50, 52, 57], arp: [62, 64, 69, 74, 69, 64, 73, 69] }  // A7sus4
      ];

      // Gentle bell melody (step index -> midi note)
      const MELODY = {
        0: 74, 4: 76, 6: 78,
        8: 73, 12: 74, 14: 76,
        16: 71, 20: 74, 22: 71,
        24: 69, 28: 73,
        32: 71, 35: 74, 38: 79,
        40: 78, 44: 74, 46: 73,
        48: 71, 52: 74, 55: 76,
        56: 73, 60: 74
      };

      function createImpulseResponse(ctxAudio, duration = 4.2, decay = 2.6) {
        const len = Math.floor(ctxAudio.sampleRate * duration);
        const buf = ctxAudio.createBuffer(2, len, ctxAudio.sampleRate);
        for (let ch = 0; ch < 2; ch++) {
          const data = buf.getChannelData(ch);
          for (let i = 0; i < len; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, decay);
          }
        }
        return buf;
      }

      function init() {
        if (ac) return;
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        ac = new AudioCtx();

        masterGain = ac.createGain();
        masterGain.gain.value = state.soundEnabled ? 0.42 : 0.0001;
        masterGain.connect(ac.destination);

        dryGain = ac.createGain();
        dryGain.gain.value = 0.6;
        dryGain.connect(masterGain);

        reverbNode = ac.createConvolver();
        reverbNode.buffer = createImpulseResponse(ac, 4.0, 2.4);
        reverbGain = ac.createGain();
        reverbGain.gain.value = 0.55;
        reverbNode.connect(reverbGain);
        reverbGain.connect(masterGain);

        nextStepTime = ac.currentTime + 0.1;
        schedTimer = setInterval(scheduler, 100);
      }

      function playPadChord(notes, time, dur) {
        notes.forEach((m, idx) => {
          const freq = midiToFreq(m);
          const osc1 = ac.createOscillator();
          const osc2 = ac.createOscillator();
          const filter = ac.createBiquadFilter();
          const g = ac.createGain();

          osc1.type = 'triangle';
          osc2.type = 'sine';
          osc1.frequency.setValueAtTime(freq, time);
          osc2.frequency.setValueAtTime(freq * 1.0035, time); // gentle chorus detune

          filter.type = 'lowpass';
          filter.frequency.setValueAtTime(900 + idx * 120, time);

          g.gain.setValueAtTime(0.0001, time);
          g.gain.linearRampToValueAtTime(0.045, time + dur * 0.25);
          g.gain.exponentialRampToValueAtTime(0.0001, time + dur * 1.15);

          osc1.connect(filter);
          osc2.connect(filter);
          filter.connect(g);
          g.connect(reverbNode);
          g.connect(dryGain);

          osc1.start(time);
          osc2.start(time);
          osc1.stop(time + dur * 1.2);
          osc2.stop(time + dur * 1.2);
        });
      }

      function playBass(midi, time, dur) {
        const osc = ac.createOscillator();
        const g = ac.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(midiToFreq(midi), time);

        g.gain.setValueAtTime(0.0001, time);
        g.gain.linearRampToValueAtTime(0.14, time + 0.18);
        g.gain.exponentialRampToValueAtTime(0.0001, time + dur * 1.05);

        osc.connect(g);
        g.connect(dryGain);
        osc.start(time);
        osc.stop(time + dur * 1.1);
      }

      function playMusicBox(midi, time, vol = 0.045) {
        const osc = ac.createOscillator();
        const g = ac.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(midiToFreq(midi), time);

        g.gain.setValueAtTime(0.0001, time);
        g.gain.linearRampToValueAtTime(vol, time + 0.015);
        g.gain.exponentialRampToValueAtTime(0.0001, time + 1.8);

        osc.connect(g);
        g.connect(reverbNode);
        g.connect(dryGain);
        osc.start(time);
        osc.stop(time + 1.9);
      }

      function playBell(midi, time) {
        const f = midiToFreq(midi);
        const osc1 = ac.createOscillator();
        const osc2 = ac.createOscillator();
        const g = ac.createGain();
        osc1.type = 'sine';
        osc2.type = 'triangle';
        osc1.frequency.setValueAtTime(f, time);
        osc2.frequency.setValueAtTime(f * 2.0, time);

        const g2 = ac.createGain();
        g2.gain.value = 0.18;

        g.gain.setValueAtTime(0.0001, time);
        g.gain.linearRampToValueAtTime(0.075, time + 0.02);
        g.gain.exponentialRampToValueAtTime(0.0001, time + 3.1);

        osc1.connect(g);
        osc2.connect(g2);
        g2.connect(g);
        g.connect(reverbNode);
        g.connect(dryGain);

        osc1.start(time);
        osc2.start(time);
        osc1.stop(time + 3.2);
        osc2.stop(time + 3.2);
      }

      function scheduler() {
        if (!ac || ac.state !== 'running') return;
        const horizon = ac.currentTime + 0.25;
        while (nextStepTime < horizon) {
          const barStep = stepIndex % 64;
          const chordIdx = Math.floor(barStep / 8);
          const inBar = barStep % 8;
          const chord = CHORDS[chordIdx];

          state.currentChordIdx = chordIdx;

          if (inBar === 0) {
            playPadChord(chord.pad, nextStepTime, EIGHTH * 8);
            playBass(chord.bass, nextStepTime, EIGHTH * 8);
          }

          playMusicBox(chord.arp[inBar], nextStepTime, 0.036);

          if (MELODY[barStep]) {
            playBell(MELODY[barStep], nextStepTime);
          }

          nextStepTime += EIGHTH;
          stepIndex++;
        }
      }

      function unlock() {
        if (!ac) init();
        if (ac && ac.state === 'suspended') {
          ac.resume();
        }
        state.audioUnlocked = true;
        musicHintEl.classList.add('hidden');
      }

      function setEnabled(enabled) {
        state.soundEnabled = enabled;
        localStorage.setItem(STORAGE_SOUND_KEY, String(enabled));
        updateSoundUI();
        if (ac && masterGain) {
          const now = ac.currentTime;
          masterGain.gain.cancelScheduledValues(now);
          masterGain.gain.setTargetAtTime(enabled ? 0.42 : 0.0001, now, 0.08);
        }
      }

      function pluckHarp(volume = 0.025, risingIdx = -1) {
        if (!ac || !state.soundEnabled || ac.state !== 'running') return;
        const now = ac.currentTime;
        const chord = CHORDS[state.currentChordIdx || 0];
        let midi;
        if (risingIdx >= 0) {
          const scale = [62, 66, 69, 71, 74, 76, 78, 81, 86];
          midi = scale[risingIdx % scale.length];
        } else {
          midi = chord.arp[Math.floor(Math.random() * chord.arp.length)];
          if (Math.random() < 0.35) midi += 12;
        }
        playMusicBox(midi, now, volume);
      }

      return { unlock, setEnabled, pluckHarp };
    })();

    // =========================================================================
    // SKY, STARS, CLOUDS & SPRITES
    // =========================================================================
    let skyCanvas = document.createElement('canvas');
    let stars = [];
    let twinkleStars = [];
    let driftingClouds = [];
    let bankClouds = [];
    let puffSprites = [];

    function buildPuffSprites() {
      puffSprites = [];
      const palettes = [
        ['rgba(90, 74, 128, 0.38)', 'rgba(54, 42, 86, 0.0)'],
        ['rgba(116, 92, 152, 0.32)', 'rgba(62, 46, 98, 0.0)'],
        ['rgba(78, 66, 114, 0.42)', 'rgba(42, 34, 72, 0.0)'],
        ['rgba(138, 102, 158, 0.24)', 'rgba(68, 48, 92, 0.0)']
      ];
      for (let i = 0; i < 6; i++) {
        const size = 220;
        const c = document.createElement('canvas');
        c.width = size;
        c.height = size;
        const g = c.getContext('2d');
        const pal = palettes[i % palettes.length];
        const puffs = 5 + (i % 3);
        for (let p = 0; p < puffs; p++) {
          const ang = (p / puffs) * Math.PI * 2 + i * 0.7;
          const dist = 16 + Math.random() * 26;
          const px = size / 2 + Math.cos(ang) * dist;
          const py = size / 2 + Math.sin(ang) * dist * 0.65;
          const rad = 42 + Math.random() * 26;
          const grad = g.createRadialGradient(px, py, 2, px, py, rad);
          grad.addColorStop(0, pal[0]);
          grad.addColorStop(0.55, pal[0].replace(/0\.\d+\)/, '0.16)'));
          grad.addColorStop(1, pal[1]);
          g.fillStyle = grad;
          g.beginPath();
          g.arc(px, py, rad, 0, Math.PI * 2);
          g.fill();
        }
        puffSprites.push(c);
      }
    }

    function buildSky() {
      skyCanvas.width = Math.max(1, state.w);
      skyCanvas.height = Math.max(1, state.h);
      const g = skyCanvas.getContext('2d');

      // Deep night gradient
      const bg = g.createLinearGradient(0, 0, 0, state.h);
      bg.addColorStop(0, '#05040d');
      bg.addColorStop(0.38, '#0c0820');
      bg.addColorStop(0.75, '#190f32');
      bg.addColorStop(1, '#2a1644');
      g.fillStyle = bg;
      g.fillRect(0, 0, state.w, state.h);

      // Faint blue and magenta haze
      const h1 = g.createRadialGradient(state.w * 0.22, state.h * 0.28, 10, state.w * 0.22, state.h * 0.28, state.w * 0.55);
      h1.addColorStop(0, 'rgba(60, 105, 195, 0.14)');
      h1.addColorStop(1, 'rgba(60, 105, 195, 0)');
      g.fillStyle = h1;
      g.fillRect(0, 0, state.w, state.h);

      const h2 = g.createRadialGradient(state.w * 0.8, state.h * 0.36, 10, state.w * 0.8, state.h * 0.36, state.w * 0.5);
      h2.addColorStop(0, 'rgba(195, 70, 155, 0.13)');
      h2.addColorStop(1, 'rgba(195, 70, 155, 0)');
      g.fillStyle = h2;
      g.fillRect(0, 0, state.w, state.h);

      // Faint violet glow behind portrait
      const pg = g.createRadialGradient(
        state.w * 0.5, state.h * 0.42, 10,
        state.w * 0.5, state.h * 0.42, Math.max(state.w, state.h) * 0.36
      );
      pg.addColorStop(0, 'rgba(155, 95, 225, 0.20)');
      pg.addColorStop(0.5, 'rgba(120, 68, 185, 0.08)');
      pg.addColorStop(1, 'rgba(0, 0, 0, 0)');
      g.fillStyle = pg;
      g.fillRect(0, 0, state.w, state.h);

      // Stars
      stars = [];
      const starCount = Math.min(340, Math.floor((state.w * state.h) / 3600));
      for (let i = 0; i < starCount; i++) {
        const y = Math.pow(Math.random(), 1.35) * state.h * 0.88;
        stars.push({
          x: Math.random() * state.w,
          y,
          r: Math.random() < 0.82 ? 0.6 + Math.random() * 0.9 : 1.3 + Math.random() * 1.1,
          a: 0.25 + Math.random() * 0.65,
          phase: Math.random() * Math.PI * 2,
          speed: 0.8 + Math.random() * 2.2
        });
      }

      twinkleStars = [];
      const twCount = isPhone() ? 14 : 24;
      for (let i = 0; i < twCount; i++) {
        twinkleStars.push({
          x: Math.random() * state.w,
          y: Math.random() * state.h * 0.72,
          size: 4 + Math.random() * 6,
          phase: Math.random() * Math.PI * 2,
          speed: 1.0 + Math.random() * 1.8
        });
      }

      // Drifting moonlit clouds
      driftingClouds = [];
      for (let i = 0; i < 6; i++) {
        driftingClouds.push({
          x: Math.random() * (state.w + 400) - 200,
          y: state.h * (0.12 + Math.random() * 0.5),
          scaleX: 1.2 + Math.random() * 1.6,
          scaleY: 0.5 + Math.random() * 0.45,
          speed: 4 + Math.random() * 9,
          sprite: puffSprites[i % puffSprites.length],
          alpha: 0.22 + Math.random() * 0.2
        });
      }

      // Bottom cloud bank
      bankClouds = [];
      const count = Math.ceil(state.w / 90) + 4;
      for (let i = 0; i < count; i++) {
        bankClouds.push({
          x: (i - 1) * (state.w / (count - 3)) + (Math.random() - 0.5) * 60,
          y: state.h - 24 + (Math.random() - 0.5) * 44,
          scale: 0.85 + Math.random() * 0.8,
          sprite: puffSprites[i % puffSprites.length],
          phase: Math.random() * Math.PI * 2,
          bob: 2 + Math.random() * 4
        });
      }

      // Rising glitter
      state.glitter = [];
      for (let i = 0; i < 38; i++) {
        state.glitter.push(spawnGlitter(true));
      }
    }

    function spawnGlitter(randomY = false) {
      return {
        x: Math.random() * state.w,
        y: randomY ? Math.random() * state.h : state.h + 10,
        vx: (Math.random() - 0.5) * 14,
        vy: -(12 + Math.random() * 24),
        r: 1.0 + Math.random() * 1.9,
        gold: Math.random() < 0.55,
        phase: Math.random() * Math.PI * 2,
        alpha: 0.25 + Math.random() * 0.55
      };
    }

    // =========================================================================
    // CUPID SPRITES (24 wing-flap frames pre-rendered)
    // =========================================================================
    let cupidFrames = [];
    const CUPID_SPRITE_SIZE = 96;

    function buildCupidSprites() {
      cupidFrames = [];
      const frames = 24;
      for (let f = 0; f < frames; f++) {
        const c = document.createElement('canvas');
        c.width = CUPID_SPRITE_SIZE;
        c.height = CUPID_SPRITE_SIZE;
        const g = c.getContext('2d');
        const cx = CUPID_SPRITE_SIZE / 2;
        const cy = CUPID_SPRITE_SIZE / 2;
        const flap = Math.sin((f / frames) * Math.PI * 2);

        // Soft pink glow
        const glow = g.createRadialGradient(cx, cy, 4, cx, cy, 40);
        glow.addColorStop(0, 'rgba(255, 165, 210, 0.36)');
        glow.addColorStop(0.55, 'rgba(255, 130, 190, 0.12)');
        glow.addColorStop(1, 'rgba(255, 130, 190, 0)');
        g.fillStyle = glow;
        g.beginPath();
        g.arc(cx, cy, 40, 0, Math.PI * 2);
        g.fill();

        g.save();
        g.translate(cx, cy);

        // Wings (small feathered)
        const wingAngle = -0.35 + flap * 0.55;
        for (const side of [-1, 1]) {
          g.save();
          g.translate(side * 6, -1);
          g.scale(side, 1);
          g.rotate(wingAngle);
          g.fillStyle = 'rgba(255, 244, 252, 0.92)';
          g.strokeStyle = 'rgba(235, 185, 220, 0.7)';
          g.lineWidth = 1;
          g.beginPath();
          g.moveTo(0, 0);
          g.quadraticCurveTo(-18, -14, -22, -2);
          g.quadraticCurveTo(-18, 4, -12, 3);
          g.quadraticCurveTo(-16, 10, -8, 8);
          g.quadraticCurveTo(-4, 7, 0, 2);
          g.closePath();
          g.fill();
          g.stroke();
          g.restore();
        }

        // Little body (PINK skin)
        g.fillStyle = '#ff9fc2';
        g.beginPath();
        g.ellipse(0, 9, 7.5, 9, 0, 0, Math.PI * 2);
        g.fill();

        // Lilac sash
        g.strokeStyle = '#c59bff';
        g.lineWidth = 4;
        g.lineCap = 'round';
        g.beginPath();
        g.moveTo(-6, 4);
        g.lineTo(6, 14);
        g.stroke();

        // Golden needle + pink heart tip (facing right by default)
        g.save();
        g.translate(6, 8);
        g.rotate(0.2);
        g.strokeStyle = '#ffd978';
        g.lineWidth = 2;
        g.beginPath();
        g.moveTo(-2, 0);
        g.lineTo(18, 0);
        g.stroke();
        // Tiny pink heart at needle tip
        g.fillStyle = '#ff6aa8';
        g.beginPath();
        g.moveTo(19, 2);
        g.bezierCurveTo(16, -2, 16, -5, 19, -2.5);
        g.bezierCurveTo(22, -5, 22, -2, 19, 2);
        g.fill();
        g.restore();

        // Big round baby head (PINK skin)
        g.fillStyle = '#ffaac8';
        g.beginPath();
        g.arc(0, -6, 11, 0, Math.PI * 2);
        g.fill();

        // Golden curls
        g.fillStyle = '#ffd166';
        const curls = [
          [-7, -14, 5.2], [-2, -16.5, 5.5], [4, -15.5, 5.2],
          [8.5, -11.5, 4.4], [-10, -9.5, 4.2]
        ];
        for (const [hx, hy, hr] of curls) {
          g.beginPath();
          g.arc(hx, hy, hr, 0, Math.PI * 2);
          g.fill();
        }

        // Rosy cheeks
        g.fillStyle = 'rgba(255, 92, 142, 0.45)';
        g.beginPath();
        g.ellipse(-5.5, -3.5, 2.6, 1.7, 0, 0, Math.PI * 2);
        g.ellipse(5.5, -3.5, 2.6, 1.7, 0, 0, Math.PI * 2);
        g.fill();

        // Sparkly eyes
        for (const ex of [-3.8, 3.8]) {
          g.fillStyle = '#2d1636';
          g.beginPath();
          g.arc(ex, -6, 2.0, 0, Math.PI * 2);
          g.fill();
          g.fillStyle = '#ffffff';
          g.beginPath();
          g.arc(ex - 0.7, -6.7, 0.85, 0, Math.PI * 2);
          g.fill();
        }

        // Tiny smile
        g.strokeStyle = '#9c355c';
        g.lineWidth = 1.2;
        g.beginPath();
        g.arc(0, -4, 2.6, 0.18 * Math.PI, 0.82 * Math.PI);
        g.stroke();

        g.restore();
        cupidFrames.push(c);
      }
    }

    // =========================================================================
    // FALLBACK PROCEDURAL PORTRAIT (runs if me.jpg is missing or blocked)
    // =========================================================================
    function createFallbackPortrait() {
      const w = 460, h = 540;
      const c = document.createElement('canvas');
      c.width = w;
      c.height = h;
      const g = c.getContext('2d');

      // Plain light studio background
      const bg = g.createLinearGradient(0, 0, 0, h);
      bg.addColorStop(0, '#f4f0f2');
      bg.addColorStop(1, '#ebe4e9');
      g.fillStyle = bg;
      g.fillRect(0, 0, w, h);

      // Shoulders / dark wine sweater
      const shGrad = g.createLinearGradient(110, 350, 350, 540);
      shGrad.addColorStop(0, '#4a2038');
      shGrad.addColorStop(0.5, '#2d1425');
      shGrad.addColorStop(1, '#1d0d1a');
      g.fillStyle = shGrad;
      g.beginPath();
      g.moveTo(65, 540);
      g.quadraticCurveTo(95, 385, 195, 360);
      g.lineTo(265, 360);
      g.quadraticCurveTo(365, 385, 395, 540);
      g.closePath();
      g.fill();

      // Back hair
      const hairGrad = g.createLinearGradient(130, 80, 330, 420);
      hairGrad.addColorStop(0, '#2c161d');
      hairGrad.addColorStop(0.45, '#471e26');
      hairGrad.addColorStop(1, '#1a0c12');
      g.fillStyle = hairGrad;
      g.beginPath();
      g.ellipse(230, 235, 128, 168, 0, 0, Math.PI * 2);
      g.fill();

      // Flowing hair waves
      g.beginPath();
      g.moveTo(105, 220);
      g.quadraticCurveTo(85, 340, 122, 430);
      g.lineTo(338, 430);
      g.quadraticCurveTo(375, 340, 355, 220);
      g.closePath();
      g.fill();

      // Neck
      const neckGrad = g.createLinearGradient(195, 300, 265, 380);
      neckGrad.addColorStop(0, '#d8a08a');
      neckGrad.addColorStop(0.5, '#ecc0aa');
      neckGrad.addColorStop(1, '#c98e78');
      g.fillStyle = neckGrad;
      g.fillRect(198, 308, 64, 78);

      // Soft neck shadow
      g.fillStyle = 'rgba(135, 72, 62, 0.25)';
      g.beginPath();
      g.ellipse(230, 326, 36, 18, 0, 0, Math.PI * 2);
      g.fill();

      // Face shape
      const faceGrad = g.createRadialGradient(215, 210, 12, 230, 235, 118);
      faceGrad.addColorStop(0, '#f8d5c2');
      faceGrad.addColorStop(0.6, '#ebb89f');
      faceGrad.addColorStop(1, '#cf947a');
      g.fillStyle = faceGrad;
      g.beginPath();
      g.ellipse(230, 232, 82, 106, 0, 0, Math.PI * 2);
      g.fill();

      // Rosy cheeks
      for (const cx of [184, 276]) {
        const ck = g.createRadialGradient(cx, 262, 4, cx, 262, 28);
        ck.addColorStop(0, 'rgba(220, 110, 115, 0.34)');
        ck.addColorStop(1, 'rgba(220, 110, 115, 0)');
        g.fillStyle = ck;
        g.beginPath();
        g.arc(cx, 262, 28, 0, Math.PI * 2);
        g.fill();
      }

      // Eyebrows
      g.strokeStyle = '#33191b';
      g.lineWidth = 5;
      g.lineCap = 'round';
      g.beginPath();
      g.moveTo(175, 206);
      g.quadraticCurveTo(195, 195, 215, 205);
      g.moveTo(245, 205);
      g.quadraticCurveTo(265, 195, 285, 206);
      g.stroke();

      // Eyes
      for (const ex of [195, 265]) {
        g.fillStyle = '#fdf8f8';
        g.beginPath();
        g.ellipse(ex, 224, 15, 8.5, 0, 0, Math.PI * 2);
        g.fill();
        g.fillStyle = '#3e211b';
        g.beginPath();
        g.arc(ex, 224, 7.2, 0, Math.PI * 2);
        g.fill();
        g.fillStyle = '#140b0a';
        g.beginPath();
        g.arc(ex, 224, 3.8, 0, Math.PI * 2);
        g.fill();
        g.fillStyle = '#ffffff';
        g.beginPath();
        g.arc(ex - 2.5, 221.5, 2.2, 0, Math.PI * 2);
        g.fill();
        g.strokeStyle = '#251014';
        g.lineWidth = 2.6;
        g.beginPath();
        g.moveTo(ex - 16, 224);
        g.quadraticCurveTo(ex, 212, ex + 16, 224);
        g.stroke();
      }

      // Nose shading
      g.strokeStyle = 'rgba(165, 102, 85, 0.45)';
      g.lineWidth = 3;
      g.beginPath();
      g.moveTo(230, 226);
      g.quadraticCurveTo(236, 255, 225, 266);
      g.stroke();

      // Lips
      g.fillStyle = '#b95163';
      g.beginPath();
      g.moveTo(205, 290);
      g.quadraticCurveTo(230, 281, 255, 290);
      g.quadraticCurveTo(230, 310, 205, 290);
      g.fill();
      g.strokeStyle = '#8b2f41';
      g.lineWidth = 2;
      g.beginPath();
      g.moveTo(207, 291);
      g.quadraticCurveTo(230, 296, 253, 291);
      g.stroke();

      // Top hair parting & side locks
      g.fillStyle = hairGrad;
      g.beginPath();
      g.moveTo(230, 122);
      g.quadraticCurveTo(165, 118, 138, 225);
      g.quadraticCurveTo(155, 165, 230, 146);
      g.quadraticCurveTo(305, 165, 322, 225);
      g.quadraticCurveTo(295, 118, 230, 122);
      g.fill();

      // Copper silk sheen streaks in hair
      g.strokeStyle = 'rgba(168, 86, 68, 0.35)';
      g.lineWidth = 6;
      g.beginPath();
      g.moveTo(162, 160);
      g.quadraticCurveTo(132, 240, 142, 340);
      g.moveTo(298, 160);
      g.quadraticCurveTo(328, 240, 318, 340);
      g.stroke();

      return c;
    }

    // =========================================================================
    // CUT-OUT & SOFT MATTE (Flood fill + BFS foreground spread + unmixing)
    // =========================================================================
    function analyzeAndBuildMatte(img) {
      const targetMax = 460;
      const iw = img.width || img.naturalWidth;
      const ih = img.height || img.naturalHeight;
      const scale = Math.min(targetMax / iw, targetMax / ih, 1);
      const w = Math.max(40, Math.round(iw * scale));
      const h = Math.max(40, Math.round(ih * scale));

      const off = document.createElement('canvas');
      off.width = w;
      off.height = h;
      const g = off.getContext('2d', { willReadFrequently: true });
      g.drawImage(img, 0, 0, w, h);
      const imgData = g.getImageData(0, 0, w, h);
      const d = imgData.data;

      // Estimate background colour B from top and side edges
      let br = 0, bg = 0, bb = 0, cnt = 0;
      const samplePixel = (x, y) => {
        const i = (y * w + x) * 4;
        br += d[i]; bg += d[i + 1]; bb += d[i + 2]; cnt++;
      };
      for (let x = 0; x < w; x += 2) samplePixel(x, 0);
      for (let y = 0; y < h; y += 2) {
        samplePixel(0, y);
        samplePixel(w - 1, y);
      }
      br /= cnt; bg /= cnt; bb /= cnt;

      const colorDist = (r, g2, b) => Math.hypot(r - br, g2 - bg, b - bb);

      // Flood-fill background from edges
      const isBg = new Uint8Array(w * h);
      const queue = new Int32Array(w * h);
      let head = 0, tail = 0;
      const bgThresh = 74;

      const trySeed = (x, y) => {
        const p = y * w + x;
        if (isBg[p]) return;
        const i = p * 4;
        if (colorDist(d[i], d[i + 1], d[i + 2]) < bgThresh) {
          isBg[p] = 1;
          queue[tail++] = p;
        }
      };
      for (let x = 0; x < w; x++) { trySeed(x, 0); }
      for (let y = 0; y < h; y++) { trySeed(0, y); trySeed(w - 1, y); }

      while (head < tail) {
        const p = queue[head++];
        const x = p % w, y = (p - x) / w;
        if (x > 0) trySeed(x - 1, y);
        if (x < w - 1) trySeed(x + 1, y);
        if (y > 0) trySeed(x, y - 1);
        if (y < h - 1) trySeed(x, y + 1);
      }

      // Compute distance to bg edge to form a soft matte band
      const dist = new Float32Array(w * h);
      const solid = new Uint8Array(w * h);
      const fr = new Float32Array(w * h);
      const fg = new Float32Array(w * h);
      const fb = new Float32Array(w * h);
      const bfsQueue = new Int32Array(w * h);
      let qh = 0, qt = 0;

      for (let p = 0; p < w * h; p++) {
        const i = p * 4;
        const r = d[i], g2 = d[i + 1], b = d[i + 2];
        const cd = colorDist(r, g2, b);
        if (!isBg[p] && cd > 230) {
          solid[p] = 1;
          fr[p] = r; fg[p] = g2; fb[p] = b;
          dist[p] = 0;
          bfsQueue[qt++] = p;
        } else if (!isBg[p]) {
          // Check if far from bg edge (protect eyes/teeth/skin inside)
          const x = p % w, y = (p - x) / w;
          let nearBg = false;
          for (let dy = -3; dy <= 3 && !nearBg; dy++) {
            for (let dx = -3; dx <= 3; dx++) {
              const nx = x + dx, ny = y + dy;
              if (nx >= 0 && nx < w && ny >= 0 && ny < h && isBg[ny * w + nx]) {
                nearBg = true;
                break;
              }
            }
          }
          if (!nearBg) {
            solid[p] = 1;
            fr[p] = r; fg[p] = g2; fb[p] = b;
            dist[p] = 0;
            bfsQueue[qt++] = p;
          } else {
            dist[p] = 999;
          }
        } else {
          dist[p] = 999;
        }
      }

      // BFS spread nearest solid person colour F outwards
      while (qh < qt) {
        const p = bfsQueue[qh++];
        const nd = dist[p] + 1;
        if (nd > 7) continue;
        const x = p % w, y = (p - x) / w;
        const neighbors = [];
        if (x > 0) neighbors.push(p - 1);
        if (x < w - 1) neighbors.push(p + 1);
        if (y > 0) neighbors.push(p - w);
        if (y < h - 1) neighbors.push(p + w);
        for (const np of neighbors) {
          if (dist[np] > nd) {
            dist[np] = nd;
            fr[np] = fr[p];
            fg[np] = fg[p];
            fb[np] = fb[p];
            bfsQueue[qt++] = np;
          }
        }
      }

      const rgb = new Float32Array(w * h * 3);
      const alpha = new Float32Array(w * h);

      for (let p = 0; p < w * h; p++) {
        const i = p * 4;
        const cr = d[i], cg = d[i + 1], cb = d[i + 2];
        const x = p % w, y = (p - x) / w;
        let a = 1;
        let ur = cr, ug = cg, ub = cb;

        if (solid[p]) {
          a = 1;
        } else if (isBg[p] && dist[p] > 6) {
          a = 0;
        } else if (dist[p] <= 6) {
          const dr = fr[p] - br, dg = fg[p] - bg, db = fb[p] - bb;
          const denom = dr * dr + dg * dg + db * db;
          if (denom > 10) {
            a = ((cr - br) * dr + (cg - bg) * dg + (cb - bb) * db) / denom;
            a = Math.max(0, Math.min(1, a));
            if (a > 0.08 && a < 0.99) {
              ur = Math.max(0, Math.min(255, br + (cr - br) / a));
              ug = Math.max(0, Math.min(255, bg + (cg - bg) / a));
              ub = Math.max(0, Math.min(255, bb + (cb - bb) / a));
            }
          } else {
            a = isBg[p] ? 0 : 1;
          }
        } else {
          a = isBg[p] ? 0 : 1;
        }

        // Fade bottom 11% into sky
        const yf = y / h;
        if (yf > 0.89) a *= Math.max(0, (1 - yf) / 0.11);
        // Fade cut-off sides only in last 15%
        const xf = x / w;
        if (xf < 0.15) a *= xf / 0.15;
        else if (xf > 0.85) a *= (1 - xf) / 0.15;

        alpha[p] = a;
        rgb[p * 3] = ur;
        rgb[p * 3 + 1] = ug;
        rgb[p * 3 + 2] = ub;
      }

      return { w, h, rgb, alpha };
    }

    // =========================================================================
    // STRUCTURE TENSOR & THREAD STREAMLINE GENERATION
    // =========================================================================
    function computeStructureTensor(matte) {
      const { w, h, rgb } = matte;
      const lum = new Float32Array(w * h);
      for (let p = 0; p < w * h; p++) {
        lum[p] = 0.299 * rgb[p * 3] + 0.587 * rgb[p * 3 + 1] + 0.114 * rgb[p * 3 + 2];
      }

      const jxx = new Float32Array(w * h);
      const jxy = new Float32Array(w * h);
      const jyy = new Float32Array(w * h);
      const edgeMag = new Float32Array(w * h);

      for (let y = 1; y < h - 1; y++) {
        for (let x = 1; x < w - 1; x++) {
          const p = y * w + x;
          const gx = (lum[p + 1] - lum[p - 1]) * 0.5;
          const gy = (lum[p + w] - lum[p - w]) * 0.5;
          jxx[p] = gx * gx;
          jxy[p] = gx * gy;
          jyy[p] = gy * gy;
          edgeMag[p] = Math.hypot(gx, gy);
        }
      }

      // Smooth tensor with 3x3 box pass twice (fast separable Gaussian approx)
      const blur = (arr) => {
        const tmp = new Float32Array(w * h);
        for (let y = 0; y < h; y++) {
          for (let x = 1; x < w - 1; x++) {
            const p = y * w + x;
            tmp[p] = (arr[p - 1] + arr[p] * 2 + arr[p + 1]) * 0.25;
          }
        }
        for (let y = 1; y < h - 1; y++) {
          for (let x = 0; x < w; x++) {
            const p = y * w + x;
            arr[p] = (tmp[p - w] + tmp[p] * 2 + tmp[p + w]) * 0.25;
          }
        }
      };

      blur(jxx); blur(jxy); blur(jyy);
      blur(jxx); blur(jxy); blur(jyy);

      const flowX = new Float32Array(w * h);
      const flowY = new Float32Array(w * h);

      for (let p = 0; p < w * h; p++) {
        const a = jxx[p], b = jxy[p], c = jyy[p];
        const disc = Math.sqrt((a - c) * (a - c) + 4 * b * b);
        const lambda2 = 0.5 * ((a + c) - disc);
        let vx = b, vy = lambda2 - a;
        const len = Math.hypot(vx, vy);
        if (len > 1e-4) {
          flowX[p] = vx / len;
          flowY[p] = vy / len;
        } else {
          flowX[p] = 1;
          flowY[p] = 0;
        }
      }

      return { flowX, flowY, edgeMag };
    }

    function stylizeThreadColor(r, g, b, isHighlight) {
      // Slightly richer saturation
      const avg = (r + g + b) / 3;
      const sat = 1.18;
      let nr = avg + (r - avg) * sat;
      let ng = avg + (g - avg) * sat;
      let nb = avg + (b - avg) * sat;

      // Darkest hair and clothes lean gently toward plum, wine, rose, copper, chestnut
      const lum = (0.299 * nr + 0.587 * ng + 0.114 * nb) / 255;
      if (lum < 0.34) {
        const w = (0.34 - lum) / 0.34;
        const tints = [
          [78, 34, 58],  // plum
          [86, 30, 46],  // wine
          [110, 52, 68], // rose
          [98, 52, 36],  // copper
          [82, 46, 34]   // chestnut
        ];
        const t = tints[Math.floor(Math.random() * tints.length)];
        nr = nr * (1 - w * 0.42) + t[0] * (w * 0.42);
        ng = ng * (1 - w * 0.42) + t[1] * (w * 0.42);
        nb = nb * (1 - w * 0.42) + t[2] * (w * 0.42);
      }

      // Silk highlight (1 in 8 lifted)
      if (isHighlight) {
        nr = nr * 0.72 + 255 * 0.28;
        ng = ng * 0.74 + 225 * 0.26;
        nb = nb * 0.76 + 235 * 0.24;
      }

      return `rgb(${Math.max(0, Math.min(255, Math.round(nr)))},${Math.max(0, Math.min(255, Math.round(ng)))},${Math.max(0, Math.min(255, Math.round(nb)))})`;
    }

    function hilbertIndex(x, y, order = 8) {
      let d = 0;
      const n = 1 << order;
      let rx, ry;
      for (let s = n >> 1; s > 0; s >>= 1) {
        rx = (x & s) > 0 ? 1 : 0;
        ry = (y & s) > 0 ? 1 : 0;
        d += s * s * ((3 * rx) ^ ry);
        if (ry === 0) {
          if (rx === 1) {
            x = n - 1 - x;
            y = n - 1 - y;
          }
          const t = x; x = y; y = t;
        }
      }
      return d;
    }

    function generateThreads(matte, tensor) {
      const { w: mw, h: mh, rgb, alpha } = matte;
      const { flowX, flowY, edgeMag } = tensor;

      // Compute portrait rect inside viewport
      const safeTop = isPhone() ? state.h * 0.06 : state.h * 0.06;
      const safeBottom = isPhone() ? state.h * 0.26 : state.h * 0.24;
      const availH = Math.max(160, state.h - safeTop - safeBottom);
      const availW = state.w * (isPhone() ? 0.90 : 0.72);
      const scale = Math.min(availW / mw, availH / mh);
      state.portW = mw * scale;
      state.portH = mh * scale;
      state.portX = (state.w - state.portW) * 0.5;
      state.portY = safeTop + (availH - state.portH) * 0.5;

      // Threshold for strongest 24% of edges
      const nonZeroEdges = [];
      for (let p = 0; p < mw * mh; p++) {
        if (alpha[p] > 0.25) nonZeroEdges.push(edgeMag[p]);
      }
      nonZeroEdges.sort((a, b) => a - b);
      const edgeThresh = nonZeroEdges.length
        ? nonZeroEdges[Math.floor(nonZeroEdges.length * 0.76)]
        : 12;

      const threads = [];

      const tracePass = (spacing, lineWidth, maxSteps, baseAlpha, edgeOnly) => {
        const stepPx = Math.max(2.2, 3.0);
        for (let sy = state.portY; sy < state.portY + state.portH; sy += spacing) {
          for (let sx = state.portX; sx < state.portX + state.portW; sx += spacing) {
            const jx = sx + (Math.random() - 0.5) * spacing * 0.8;
            const jy = sy + (Math.random() - 0.5) * spacing * 0.8;
            const mx = Math.floor(((jx - state.portX) / state.portW) * mw);
            const my = Math.floor(((jy - state.portY) / state.portH) * mh);
            if (mx < 1 || mx >= mw - 1 || my < 1 || my >= mh - 1) continue;
            const p0 = my * mw + mx;
            const a0 = alpha[p0];
            if (a0 < 0.08) continue;
            if (edgeOnly && edgeMag[p0] < edgeThresh) continue;

            const r0 = rgb[p0 * 3], g0 = rgb[p0 * 3 + 1], b0 = rgb[p0 * 3 + 2];
            const pts = [];
            let ar = 0, ag = 0, ab = 0, aa = 0;

            const walk = (dir) => {
              let cx = jx, cy = jy;
              let pvx = 0, pvy = 0;
              const seg = [];
              for (let s = 0; s < maxSteps; s++) {
                const ix = Math.floor(((cx - state.portX) / state.portW) * mw);
                const iy = Math.floor(((cy - state.portY) / state.portH) * mh);
                if (ix < 1 || ix >= mw - 1 || iy < 1 || iy >= mh - 1) break;
                const p = iy * mw + ix;
                const pa = alpha[p];
                if (pa < 0.06) break;
                const cr = rgb[p * 3], cg = rgb[p * 3 + 1], cb = rgb[p * 3 + 2];
                if (s > 0 && Math.hypot(cr - r0, cg - g0, cb - b0) > 62) break;

                seg.push(cx, cy);
                ar += cr; ag += cg; ab += cb; aa += pa;

                let fx = flowX[p] * dir;
                let fy = flowY[p] * dir;
                if (s > 0 && fx * pvx + fy * pvy < 0) {
                  fx = -fx; fy = -fy;
                }
                pvx = fx; pvy = fy;
                cx += fx * stepPx;
                cy += fy * stepPx;
              }
              return seg;
            };

            const fwd = walk(1);
            const bwd = walk(-1);
            // Reverse backward segment so streamline is continuous
            for (let k = bwd.length - 2; k >= 2; k -= 2) {
              pts.push(bwd[k], bwd[k + 1]);
            }
            for (let k = 0; k < fwd.length; k++) {
              pts.push(fwd[k]);
            }
            if (pts.length < 6) continue;

            const n = pts.length / 2;
            const isHighlight = Math.random() < 0.125;
            const col = stylizeThreadColor(ar / n, ag / n, ab / n, isHighlight);
            const tAlpha = Math.min(1, (aa / n) * baseAlpha);

            const hx = Math.max(0, Math.min(255, Math.floor(((jx - state.portX) / state.portW) * 255)));
            const hy = Math.max(0, Math.min(255, Math.floor(((jy - state.portY) / state.portH) * 255)));

            threads.push({
              pts,
              width: lineWidth,
              color: col,
              alpha: tAlpha,
              hIdx: hilbertIndex(hx, hy, 8),
              pass: edgeOnly ? 2 : (lineWidth > 3 ? 0 : 1)
            });
          }
        }
      };

      // Three passes matching exact specification
      tracePass(5.5, 6.5, 6, 0.9, false);   // Pass 1: thick soft underlay
      tracePass(3.6, 1.5, 9, 0.92, false);  // Pass 2: main weave
      tracePass(3.1, 0.9, 5, 0.85, true);   // Pass 3: strongest 24% edges

      // Order along Hilbert curve for spatial coherence
      threads.sort((a, b) => (a.pass - b.pass) || (a.hIdx - b.hIdx));
      return threads;
    }

    // =========================================================================
    // PORTRAIT BAKE LAYER & BREEZE GLOW
    // =========================================================================
    const bakeCanvas = document.createElement('canvas');
    const bakeCtx = bakeCanvas.getContext('2d');
    const glowCanvas = document.createElement('canvas');
    const glowCtx = glowCanvas.getContext('2d');

    function resetBakeLayer() {
      bakeCanvas.width = Math.max(1, state.w);
      bakeCanvas.height = Math.max(1, state.h);
      bakeCtx.clearRect(0, 0, bakeCanvas.width, bakeCanvas.height);

      glowCanvas.width = Math.max(1, Math.floor(state.w / 6));
      glowCanvas.height = Math.max(1, Math.floor(state.h / 6));
      glowCtx.clearRect(0, 0, glowCanvas.width, glowCanvas.height);
    }

    function drawThread(c, t, progress = 1) {
      const pts = t.pts;
      const totalSegs = pts.length / 2 - 1;
      if (totalSegs <= 0) return;
      const maxSeg = Math.max(1, Math.ceil(totalSegs * progress));

      c.save();
      c.strokeStyle = t.color;
      c.lineWidth = t.width;
      c.lineCap = 'round';
      c.lineJoin = 'round';
      c.globalAlpha = t.alpha;
      c.beginPath();
      c.moveTo(pts[0], pts[1]);
      for (let i = 1; i <= maxSeg; i++) {
        c.lineTo(pts[i * 2], pts[i * 2 + 1]);
      }
      c.stroke();
      c.restore();
    }

    function refreshGlowLayer() {
      glowCtx.clearRect(0, 0, glowCanvas.width, glowCanvas.height);
      glowCtx.drawImage(bakeCanvas, 0, 0, glowCanvas.width, glowCanvas.height);
    }

    // =========================================================================
    // CUPID AGENTS (Critically damped spring, smooth turning & gentle lean)
    // =========================================================================
    let cupids = [];
    let allThreads = [];

    function initCupids(threads) {
      const count = isPhone() ? 16 : 28;
      cupids = [];
      const perCupid = Math.ceil(threads.length / count);

      for (let i = 0; i < count; i++) {
        const start = i * perCupid;
        const end = Math.min(threads.length, start + perCupid);
        const slice = threads.slice(start, end);
        if (!slice.length) continue;

        // Fly in from screen edges
        const side = i % 4;
        let sx = -70, sy = -70;
        if (side === 0) { sx = Math.random() * state.w; sy = -80 - Math.random() * 60; }
        else if (side === 1) { sx = state.w + 80 + Math.random() * 60; sy = Math.random() * state.h * 0.8; }
        else if (side === 2) { sx = -80 - Math.random() * 60; sy = Math.random() * state.h * 0.8; }
        else { sx = Math.random() * state.w; sy = state.h + 60; }

        cupids.push({
          x: sx, y: sy,
          vx: 0, vy: 0,
          tx: state.portX + state.portW * 0.5,
          ty: state.portY + state.portH * 0.5,
          facing: 1, // smoothly lerped -1..1
          targetFacing: 1,
          lean: 0,
          flapPhase: Math.random() * 24,
          threads: slice,
          doneCount: 0,
          exited: false,
          isWriter: i === Math.floor(count / 2),
          exitX: sx,
          exitY: sy,
          needleX: sx,
          needleY: sy
        });
      }
    }

    function stepSpring(obj, tx, ty, dt, omega = 7.2) {
      // Critically damped spring integrated in small sub-steps
      const steps = 3;
      const h = dt / steps;
      for (let s = 0; s < steps; s++) {
        const dx = obj.x - tx;
        const dy = obj.y - ty;
        const ax = -omega * omega * dx - 2 * omega * obj.vx;
        const ay = -omega * omega * dy - 2 * omega * obj.vy;
        obj.vx += ax * h;
        obj.vy += ay * h;
        obj.x += obj.vx * h;
        obj.y += obj.vy * h;
      }
    }

    // =========================================================================
    // NAME WRITING (Zhang-Suen thinning + stroke ordering + reveal mask)
    // =========================================================================
    let nameCanvas = document.createElement('canvas');
    let nameMaskCanvas = document.createElement('canvas');
    let nameMaskCtx = nameMaskCanvas.getContext('2d');
    let nameStrokes = [];
    let nameStrokeIdx = 0;
    let nameStrokePos = 0;
    let penX = 0, penY = 0;

    function zhangSuenThin(bin, w, h) {
      const out = new Uint8Array(bin);
      let changed = true;
      let iter = 0;
      while (changed && iter < 40) {
        changed = false;
        iter++;
        for (let pass = 0; pass < 2; pass++) {
          const toDel = [];
          for (let y = 1; y < h - 1; y++) {
            for (let x = 1; x < w - 1; x++) {
              const p = y * w + x;
              if (!out[p]) continue;
              const p2 = out[p - w], p3 = out[p - w + 1], p4 = out[p + 1], p5 = out[p + w + 1];
              const p6 = out[p + w], p7 = out[p + w - 1], p8 = out[p - 1], p9 = out[p - w - 1];
              const n = p2 + p3 + p4 + p5 + p6 + p7 + p8 + p9;
              if (n < 2 || n > 6) continue;
              const t = (p2 === 0 && p3 === 1) + (p3 === 0 && p4 === 1) +
                        (p4 === 0 && p5 === 1) + (p5 === 0 && p6 === 1) +
                        (p6 === 0 && p7 === 1) + (p7 === 0 && p8 === 1) +
                        (p8 === 0 && p9 === 1) + (p9 === 0 && p2 === 1);
              if (t !== 1) continue;
              if (pass === 0) {
                if (p2 * p4 * p6 === 0 && p4 * p6 * p8 === 0) toDel.push(p);
              } else {
                if (p2 * p4 * p8 === 0 && p2 * p6 * p8 === 0) toDel.push(p);
              }
            }
          }
          if (toDel.length) {
            changed = true;
            for (const p of toDel) out[p] = 0;
          }
        }
      }
      return out;
    }

    function prepareNameWriting() {
      const text = state.name || 'Aarzoo';
      const fontSizeBase = Math.round(state.h * 0.12);
      const fontFam = '"Snell Roundhand", "Apple Chancery", "Brush Script MT", "Segoe Script", "Dancing Script", cursive';

      const tmp = document.createElement('canvas');
      const tg = tmp.getContext('2d');
      let fs = fontSizeBase;
      tg.font = `italic ${fs}px ${fontFam}`;
      let tw = tg.measureText(text).width;
      const maxW = state.w * 0.86;
      if (tw > maxW) {
        fs = Math.max(28, Math.floor(fs * (maxW / tw)));
        tg.font = `italic ${fs}px ${fontFam}`;
        tw = tg.measureText(text).width;
      }

      const pad = 44;
      const nw = Math.ceil(tw + pad * 2);
      const nh = Math.ceil(fs * 1.65 + pad * 2);
      nameCanvas.width = nw;
      nameCanvas.height = nh;
      nameMaskCanvas.width = nw;
      nameMaskCanvas.height = nh;
      nameMaskCtx.clearRect(0, 0, nw, nh);

      state.nameW = nw;
      state.nameH = nh;
      state.nameX = (state.w - nw) * 0.5;
      state.nameY = state.portY + state.portH - fs * 0.18;
      // Keep above bottom cloud bank
      if (state.nameY + nh > state.h - 24) {
        state.nameY = state.h - 24 - nh;
      }

      const g = nameCanvas.getContext('2d');
      g.clearRect(0, 0, nw, nh);
      g.font = `italic ${fs}px ${fontFam}`;
      g.textAlign = 'center';
      g.textBaseline = 'middle';

      // Pink-gold-lilac gradient
      const grad = g.createLinearGradient(pad, 0, nw - pad, 0);
      grad.addColorStop(0, '#ff8cc6');
      grad.addColorStop(0.5, '#ffd984');
      grad.addColorStop(1, '#c99bff');

      // Soft outer glow
      g.save();
      g.shadowColor = 'rgba(255, 150, 210, 0.85)';
      g.shadowBlur = 18;
      g.fillStyle = grad;
      g.fillText(text, nw / 2, nh / 2);
      g.restore();

      // Fine coloured thread outline
      g.lineWidth = 1.6;
      g.strokeStyle = 'rgba(255, 240, 250, 0.88)';
      g.strokeText(text, nw / 2, nh / 2);

      // Extract downscaled binary mask for Zhang-Suen thinning
      const sScale = 0.45;
      const sw = Math.max(24, Math.round(nw * sScale));
      const sh = Math.max(24, Math.round(nh * sScale));
      const sc = document.createElement('canvas');
      sc.width = sw;
      sc.height = sh;
      const sg = sc.getContext('2d');
      sg.drawImage(nameCanvas, 0, 0, sw, sh);
      const sd = sg.getImageData(0, 0, sw, sh).data;
      const bin = new Uint8Array(sw * sh);
      for (let i = 0; i < sw * sh; i++) {
        bin[i] = sd[i * 4 + 3] > 90 ? 1 : 0;
      }

      const skel = zhangSuenThin(bin, sw, sh);
      const visited = new Uint8Array(sw * sh);
      const strokes = [];

      const neighbors8 = (x, y) => {
        const res = [];
        for (let dy = -1; dy <= 1; dy++) {
          for (let dx = -1; dx <= 1; dx++) {
            if (dx === 0 && dy === 0) continue;
            const nx = x + dx, ny = y + dy;
            if (nx >= 0 && nx < sw && ny >= 0 && ny < sh) {
              const p = ny * sw + nx;
              if (skel[p] && !visited[p]) res.push([nx, ny, p]);
            }
          }
        }
        return res;
      };

      for (let x = 0; x < sw; x++) {
        for (let y = 0; y < sh; y++) {
          const p0 = y * sw + x;
          if (!skel[p0] || visited[p0]) continue;
          const pts = [];
          let cx = x, cy = y, cp = p0;
          while (true) {
            visited[cp] = 1;
            pts.push({
              x: state.nameX + (cx / sScale),
              y: state.nameY + (cy / sScale)
            });
            const nbs = neighbors8(cx, cy);
            if (!nbs.length) break;
            // Pick neighbour preferring rightward flow
            nbs.sort((a, b) => (a[0] - cx) === (b[0] - cx) ? 0 : (a[0] - cx > b[0] - cx ? -1 : 1));
            cx = nbs[0][0]; cy = nbs[0][1]; cp = nbs[0][2];
          }
          if (pts.length >= 2) strokes.push(pts);
        }
      }

      // Order strokes left to right
      strokes.sort((a, b) => a[0].x - b[0].x);
      nameStrokes = strokes;
      nameStrokeIdx = 0;
      nameStrokePos = 0;
    }

    function revealNameAt(wx, wy, radius = 28) {
      const lx = wx - state.nameX;
      const ly = wy - state.nameY;
      const g = nameMaskCtx.createRadialGradient(lx, ly, radius * 0.2, lx, ly, radius);
      g.addColorStop(0, 'rgba(255,255,255,1)');
      g.addColorStop(1, 'rgba(255,255,255,0)');
      nameMaskCtx.fillStyle = g;
      nameMaskCtx.beginPath();
      nameMaskCtx.arc(lx, ly, radius, 0, Math.PI * 2);
      nameMaskCtx.fill();
    }

    // =========================================================================
    // SPARKLE & HEART BURST PARTICLES
    // =========================================================================
    function spawnSparkleShower(cx, cy, count = 48) {
      for (let i = 0; i < count; i++) {
        const ang = Math.random() * Math.PI * 2;
        const spd = 28 + Math.random() * 145;
        state.sparkles.push({
          x: cx + (Math.random() - 0.5) * state.portW * 0.5,
          y: cy + (Math.random() - 0.5) * state.portH * 0.5,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd - 35,
          life: 1,
          decay: 0.35 + Math.random() * 0.45,
          r: 2 + Math.random() * 4,
          gold: Math.random() < 0.55
        });
      }
    }

    function spawnHeartBurst(x, y, count = 14) {
      for (let i = 0; i < count; i++) {
        const ang = Math.random() * Math.PI * 2;
        const spd = 35 + Math.random() * 110;
        state.hearts.push({
          x, y,
          vx: Math.cos(ang) * spd,
          vy: Math.sin(ang) * spd - 45,
          size: 7 + Math.random() * 9,
          life: 1,
          decay: 0.6 + Math.random() * 0.5,
          color: i % 2 === 0 ? '#ff7ab8' : '#ffd166'
        });
      }
    }

    function drawHeart(c, x, y, size, color, alpha) {
      c.save();
      c.globalAlpha = alpha;
      c.translate(x, y);
      c.scale(size / 12, size / 12);
      c.fillStyle = color;
      c.beginPath();
      c.moveTo(0, 4);
      c.bezierCurveTo(-8, -4, -8, -10, 0, -4.5);
      c.bezierCurveTo(8, -10, 8, -4, 0, 4);
      c.fill();
      c.restore();
    }

    // =========================================================================
    // START / REPLAY SHOW
    // =========================================================================
    function startShow(img = state.sourceImage) {
      state.sourceImage = img;
      state.driftOffset = 0;
      state.driftAlpha = 1;
      state.weaveProgress = 0;
      state.phaseTime = 0;
      state.sparkles = [];
      resetBakeLayer();

      const matte = analyzeAndBuildMatte(img);
      const tensor = computeStructureTensor(matte);
      allThreads = generateThreads(matte, tensor);
      initCupids(allThreads);
      prepareNameWriting();

      state.phase = 'weaving';
    }

    function finishWeaveImmediately() {
      if (state.phase !== 'weaving') return;
      for (const cp of cupids) {
        while (cp.doneCount < cp.threads.length) {
          drawThread(bakeCtx, cp.threads[cp.doneCount], 1);
          cp.doneCount++;
        }
      }
      refreshGlowLayer();
      state.phase = 'bloom';
      state.phaseTime = 0;
      spawnSparkleShower(state.portX + state.portW * 0.5, state.portY + state.portH * 0.45, 55);
    }

    // =========================================================================
    // RENDER LOOP
    // =========================================================================
    let lastTime = performance.now();

    function drawNameLayer(targetCtx) {
      if (state.phase === 'weaving') return;
      const comp = document.createElement('canvas');
      comp.width = nameCanvas.width;
      comp.height = nameCanvas.height;
      const cg = comp.getContext('2d');
      cg.drawImage(nameCanvas, 0, 0);
      cg.globalCompositeOperation = 'destination-in';
      cg.drawImage(nameMaskCanvas, 0, 0);
      targetCtx.drawImage(comp, state.nameX, state.nameY);
    }

    function render(now) {
      requestAnimationFrame(render);
      const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) / 1000));
      lastTime = now;
      state.phaseTime += dt;
      state.idleTimer += dt;
      if (state.idleTimer > 3.2) controlsEl.classList.add('idle');

      // 1. Sky
      ctx.drawImage(skyCanvas, 0, 0);

      // 2. Stars
      const tSec = now * 0.001;
      for (const s of stars) {
        const a = s.a * (0.72 + 0.28 * Math.sin(tSec * s.speed + s.phase));
        ctx.fillStyle = `rgba(255, 245, 255, ${a.toFixed(3)})`;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
      }
      for (const ts of twinkleStars) {
        const tw = 0.25 + 0.75 * Math.pow(0.5 + 0.5 * Math.sin(tSec * ts.speed + ts.phase), 3);
        const sz = ts.size * (0.6 + 0.5 * tw);
        ctx.save();
        ctx.translate(ts.x, ts.y);
        ctx.fillStyle = `rgba(255, 240, 255, ${(tw * 0.9).toFixed(3)})`;
        ctx.beginPath();
        ctx.moveTo(0, -sz); ctx.lineTo(sz * 0.22, -sz * 0.22);
        ctx.lineTo(sz, 0); ctx.lineTo(sz * 0.22, sz * 0.22);
        ctx.lineTo(0, sz); ctx.lineTo(-sz * 0.22, sz * 0.22);
        ctx.lineTo(-sz, 0); ctx.lineTo(-sz * 0.22, -sz * 0.22);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }

      // 3. Drifting moonlit clouds
      for (const cl of driftingClouds) {
        cl.x += cl.speed * dt;
        if (cl.x > state.w + 260) cl.x = -260;
        ctx.save();
        ctx.globalAlpha = cl.alpha;
        const cw = cl.sprite.width * cl.scaleX;
        const ch = cl.sprite.height * cl.scaleY;
        ctx.drawImage(cl.sprite, cl.x - cw / 2, cl.y - ch / 2, cw, ch);
        ctx.restore();
      }

      // 4. Update & draw portrait in 3px strips with breeze sine offset
      ctx.save();
      ctx.globalAlpha = state.driftAlpha;
      const stripH = 3;
      const bx0 = Math.max(0, Math.floor(state.portX - 18));
      const bw = Math.min(state.w - bx0, Math.ceil(state.portW + 36));
      for (let sy = Math.max(0, Math.floor(state.portY - 12)); sy < Math.min(state.h, state.portY + state.portH + 12); sy += stripH) {
        const wave = Math.sin(sy * 0.025 + tSec * 1.4) * 1.8;
        ctx.drawImage(bakeCanvas, bx0, sy, bw, stripH, bx0 + wave, sy - state.driftOffset, bw, stripH);
      }

      // Soft glow layer added with 'lighter'
      if (state.phase === 'weaving' && now - state.lastGlowUpdate > 250) {
        refreshGlowLayer();
        state.lastGlowUpdate = now;
      }
      ctx.save();
      ctx.globalCompositeOperation = 'lighter';
      ctx.globalAlpha = state.driftAlpha * 0.34;
      ctx.drawImage(glowCanvas, 0, -state.driftOffset, state.w, state.h);
      ctx.restore();

      // Subtle bloom right when last thread finishes
      if (state.phase === 'bloom') {
        const b = Math.sin(Math.min(1, state.phaseTime / 1.4) * Math.PI);
        ctx.save();
        ctx.globalCompositeOperation = 'lighter';
        ctx.globalAlpha = b * 0.36;
        ctx.drawImage(glowCanvas, 0, 0, state.w, state.h);
        ctx.restore();
      }
      ctx.restore();

      // 5. Phase logic & Cupids
      if (state.phase === 'weaving') {
        const targetRatio = Math.min(1, state.phaseTime / state.weaveDuration);
        let allDone = true;
        for (const cp of cupids) {
          const want = Math.floor(targetRatio * cp.threads.length);
          while (cp.doneCount < want && cp.doneCount < cp.threads.length) {
            drawThread(bakeCtx, cp.threads[cp.doneCount], 1);
            cp.doneCount++;
            if (Math.random() < 0.015 && now - state.lastHarpTime > 110) {
              Music.pluckHarp(0.022);
              state.lastHarpTime = now;
            }
          }
          if (cp.doneCount < cp.threads.length) allDone = false;

          const activeThread = cp.threads[Math.min(cp.doneCount, cp.threads.length - 1)];
          if (activeThread) {
            const pts = activeThread.pts;
            const ntx = pts[0], nty = pts[1];
            // Softened needle target
            cp.needleX += (ntx - cp.needleX) * Math.min(1, dt * 8);
            cp.needleY += (nty - cp.needleY) * Math.min(1, dt * 8);
            stepSpring(cp, cp.needleX, cp.needleY, dt, 6.8);
          }

          // Smooth turning & gentle lean
          cp.targetFacing = cp.vx >= 0 ? 1 : -1;
          cp.facing += (cp.targetFacing - cp.facing) * Math.min(1, dt * 4.0);
          cp.lean = Math.max(-0.26, Math.min(0.26, cp.vx * 0.0012));
          cp.flapPhase = (cp.flapPhase + dt * 32) % 24;

          drawCupid(ctx, cp);
        }
        if (allDone && targetRatio >= 1) {
          refreshGlowLayer();
          state.phase = 'bloom';
          state.phaseTime = 0;
          spawnSparkleShower(state.portX + state.portW * 0.5, state.portY + state.portH * 0.45, 58);
        }
      } else if (state.phase === 'bloom' || state.phase === 'writing' || state.phase === 'display') {
        // Non-writer cupids fly off screen
        for (const cp of cupids) {
          if (cp.isWriter && (state.phase === 'bloom' || state.phase === 'writing')) continue;
          if (!cp.exited) {
            stepSpring(cp, cp.exitX, cp.exitY, dt, 3.8);
            cp.targetFacing = cp.vx >= 0 ? 1 : -1;
            cp.facing += (cp.targetFacing - cp.facing) * Math.min(1, dt * 4);
            cp.lean = Math.max(-0.26, Math.min(0.26, cp.vx * 0.001));
            cp.flapPhase = (cp.flapPhase + dt * 30) % 24;
            drawCupid(ctx, cp);
            if (Math.hypot(cp.x - cp.exitX, cp.y - cp.exitY) < 25) cp.exited = true;
          }
        }

        if (state.phase === 'bloom' && state.phaseTime > 1.2) {
          state.phase = 'writing';
          state.phaseTime = 0;
        }

        const writer = cupids.find(c => c.isWriter);
        if (state.phase === 'writing') {
          if (nameStrokeIdx < nameStrokes.length) {
            const stroke = nameStrokes[nameStrokeIdx];
            const speed = 135; // points per sec
            nameStrokePos += speed * dt;
            while (nameStrokePos >= stroke.length && nameStrokeIdx < nameStrokes.length) {
              for (const pt of stroke) revealNameAt(pt.x, pt.y, 26);
              nameStrokePos -= stroke.length;
              nameStrokeIdx++;
              Music.pluckHarp(0.032, nameStrokeIdx);
              if (nameStrokeIdx >= nameStrokes.length) break;
            }
            if (nameStrokeIdx < nameStrokes.length) {
              const cur = nameStrokes[nameStrokeIdx];
              const idx = Math.min(cur.length - 1, Math.floor(nameStrokePos));
              penX = cur[idx].x;
              penY = cur[idx].y;
              revealNameAt(penX, penY, 26);
              if (writer) {
                stepSpring(writer, penX, penY - 58, dt, 7.2);
                writer.targetFacing = writer.vx >= 0 ? 1 : -1;
                writer.facing += (writer.targetFacing - writer.facing) * Math.min(1, dt * 4);
                writer.lean = Math.max(-0.2, Math.min(0.2, writer.vx * 0.001));
                writer.flapPhase = (writer.flapPhase + dt * 32) % 24;

                // Golden thread down to pen point
                ctx.save();
                ctx.strokeStyle = 'rgba(255, 224, 130, 0.85)';
                ctx.lineWidth = 1.6;
                ctx.beginPath();
                ctx.moveTo(writer.x, writer.y + 8);
                ctx.lineTo(penX, penY);
                ctx.stroke();
                // Spark at pen tip
                ctx.fillStyle = '#ffe9a8';
                ctx.beginPath();
                ctx.arc(penX, penY, 3.2, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();

                drawCupid(ctx, writer);
              }
            }
          } else {
            // Finished writing
            nameMaskCtx.fillStyle = '#fff';
            nameMaskCtx.fillRect(0, 0, nameMaskCanvas.width, nameMaskCanvas.height);
            state.phase = 'display';
            state.phaseTime = 0;
          }
        }

        // Draw revealed name
        ctx.save();
        ctx.globalAlpha = state.driftAlpha;
        ctx.translate(0, -state.driftOffset);
        drawNameLayer(ctx);
        ctx.restore();

        if (state.phase === 'display' && state.phaseTime > 16) {
          state.phase = 'fadeout';
          state.phaseTime = 0;
        }
      } else if (state.phase === 'fadeout') {
        state.driftOffset += dt * 18;
        state.driftAlpha = Math.max(0, 1 - state.phaseTime / 2.2);
        ctx.save();
        ctx.globalAlpha = state.driftAlpha;
        ctx.translate(0, -state.driftOffset);
        drawNameLayer(ctx);
        ctx.restore();
        if (state.phaseTime > 2.4) {
          startShow(state.sourceImage);
        }
      }

      // 6. Rising glitter
      for (let i = 0; i < state.glitter.length; i++) {
        const gl = state.glitter[i];
        gl.x += gl.vx * dt;
        gl.y += gl.vy * dt;
        if (gl.y < -12) state.glitter[i] = spawnGlitter(false);
        const tw = 0.5 + 0.5 * Math.sin(tSec * 3.5 + gl.phase);
        ctx.fillStyle = gl.gold
          ? `rgba(255, 222, 130, ${(gl.alpha * tw).toFixed(3)})`
          : `rgba(255, 145, 205, ${(gl.alpha * tw).toFixed(3)})`;
        ctx.beginPath();
        ctx.arc(gl.x, gl.y, gl.r, 0, Math.PI * 2);
        ctx.fill();
      }

      // 7. Sparkle shower
      for (let i = state.sparkles.length - 1; i >= 0; i--) {
        const sp = state.sparkles[i];
        sp.x += sp.vx * dt;
        sp.y += sp.vy * dt;
        sp.vy += 40 * dt;
        sp.life -= sp.decay * dt;
        if (sp.life <= 0) { state.sparkles.splice(i, 1); continue; }
        ctx.fillStyle = sp.gold
          ? `rgba(255, 228, 138, ${sp.life.toFixed(3)})`
          : `rgba(255, 148, 210, ${sp.life.toFixed(3)})`;
        ctx.beginPath();
        ctx.arc(sp.x, sp.y, sp.r * sp.life, 0, Math.PI * 2);
        ctx.fill();
      }

      // 8. Heart bursts on tap
      for (let i = state.hearts.length - 1; i >= 0; i--) {
        const ht = state.hearts[i];
        ht.x += ht.vx * dt;
        ht.y += ht.vy * dt;
        ht.vy += 30 * dt;
        ht.life -= ht.decay * dt;
        if (ht.life <= 0) { state.hearts.splice(i, 1); continue; }
        drawHeart(ctx, ht.x, ht.y, ht.size, ht.color, ht.life);
      }

      // 9. Soft bottom cloud bank
      for (const bc of bankClouds) {
        const cw = bc.sprite.width * bc.scale;
        const ch = bc.sprite.height * bc.scale;
        const by = bc.y + Math.sin(tSec * 0.6 + bc.phase) * bc.bob;
        ctx.drawImage(bc.sprite, bc.x - cw / 2, by - ch / 2, cw, ch);
      }
    }

    function drawCupid(c, cp) {
      const sprite = cupidFrames[Math.floor(cp.flapPhase) % cupidFrames.length];
      if (!sprite) return;
      c.save();
      c.translate(cp.x, cp.y);
      c.rotate(cp.lean);
      c.scale(cp.facing, 1);
      const sz = isPhone() ? 58 : 72;
      c.drawImage(sprite, -sz / 2, -sz / 2, sz, sz);
      c.restore();
    }

    // =========================================================================
    // SAVE PNG (portrait + name, cupids gone)
    // =========================================================================
    function savePNG() {
      const out = document.createElement('canvas');
      out.width = state.w;
      out.height = state.h;
      const g = out.getContext('2d');
      g.drawImage(skyCanvas, 0, 0);
      g.drawImage(bakeCanvas, 0, 0);
      g.save();
      g.globalCompositeOperation = 'lighter';
      g.globalAlpha = 0.35;
      g.drawImage(glowCanvas, 0, 0, state.w, state.h);
      g.restore();
      g.drawImage(nameCanvas, state.nameX, state.nameY);
      for (const bc of bankClouds) {
        const cw = bc.sprite.width * bc.scale;
        const ch = bc.sprite.height * bc.scale;
        g.drawImage(bc.sprite, bc.x - cw / 2, bc.y - ch / 2, cw, ch);
      }
      const link = document.createElement('a');
      link.download = `woven-${(state.name || 'portrait').toLowerCase().replace(/\s+/g, '-')}.png`;
      link.href = out.toDataURL('image/png');
      link.click();
      showToast('Saved PNG ✨');
    }

    // =========================================================================
    // RESIZE (avoid rebuild when only mobile browser toolbar changes height)
    // =========================================================================
    function handleResize() {
      const nw = window.innerWidth;
      const nh = window.innerHeight;
      const widthChanged = Math.abs(nw - state.lastResizeW) > 4;
      state.w = nw;
      state.h = nh;
      state.lastResizeW = nw;
      canvas.width = nw;
      canvas.height = nh;
      buildSky();
      if (widthChanged && state.sourceImage) {
        startShow(state.sourceImage);
      }
    }

    // =========================================================================
    // EVENTS & CONTROLS
    // =========================================================================
    function onFirstGestureUnlock() {
      if (!state.audioUnlocked) {
        Music.unlock();
        return true;
      }
      return false;
    }

    canvas.addEventListener('click', (e) => {
      resetIdleTimer();
      const justUnlocked = onFirstGestureUnlock();
      if (justUnlocked) return; // First click must not skip the show
      if (state.phase === 'weaving') {
        finishWeaveImmediately();
      } else {
        spawnHeartBurst(e.clientX, e.clientY, 14);
        Music.pluckHarp(0.04);
      }
    });

    window.addEventListener('mousemove', resetIdleTimer, { passive: true });
    window.addEventListener('touchstart', resetIdleTimer, { passive: true });

    document.getElementById('btnUpload').addEventListener('click', (e) => {
      e.stopPropagation();
      onFirstGestureUnlock();
      fileInputEl.click();
    });

    document.getElementById('btnName').addEventListener('click', (e) => {
      e.stopPropagation();
      onFirstGestureUnlock();
      nameInputEl.value = state.name;
      nameModalEl.classList.add('open');
      setTimeout(() => nameInputEl.focus(), 60);
    });

    document.getElementById('nameCancel').addEventListener('click', () => {
      nameModalEl.classList.remove('open');
    });

    document.getElementById('nameSave').addEventListener('click', () => {
      const val = nameInputEl.value.trim() || 'Aarzoo';
      state.name = val;
      localStorage.setItem(STORAGE_NAME_KEY, val);
      nameModalEl.classList.remove('open');
      prepareNameWriting();
      if (state.phase === 'display' || state.phase === 'fadeout') {
        state.phase = 'writing';
        state.phaseTime = 0;
        const w = cupids.find(c => c.isWriter);
        if (w) w.exited = false;
      }
      showToast(`Name set to "${val}"`);
    });

    nameInputEl.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') document.getElementById('nameSave').click();
      if (e.key === 'Escape') nameModalEl.classList.remove('open');
    });

    document.getElementById('btnReplay').addEventListener('click', (e) => {
      e.stopPropagation();
      onFirstGestureUnlock();
      if (state.sourceImage) startShow(state.sourceImage);
    });

    document.getElementById('btnSave').addEventListener('click', (e) => {
      e.stopPropagation();
      onFirstGestureUnlock();
      savePNG();
    });

    btnSound.addEventListener('click', (e) => {
      e.stopPropagation();
      if (!state.audioUnlocked) {
        Music.unlock();
        Music.setEnabled(true);
      } else {
        Music.setEnabled(!state.soundEnabled);
      }
    });

    // Keyboard shortcuts U N R S M
    window.addEventListener('keydown', (e) => {
      if (nameModalEl.classList.contains('open')) return;
      onFirstGestureUnlock();
      const k = e.key.toLowerCase();
      if (k === 'u') fileInputEl.click();
      else if (k === 'n') document.getElementById('btnName').click();
      else if (k === 'r' && state.sourceImage) startShow(state.sourceImage);
      else if (k === 's') savePNG();
      else if (k === 'm') Music.setEnabled(!state.soundEnabled);
    });

    function loadFile(file) {
      if (!file || !file.type.startsWith('image/')) return;
      const reader = new FileReader();
      reader.onload = () => {
        const img = new Image();
        img.onload = () => {
          state.usingFallback = false;
          startShow(img);
          showToast('Weaving your photo ✨');
        };
        img.src = reader.result;
      };
      reader.readAsDataURL(file);
    }

    fileInputEl.addEventListener('change', (e) => {
      if (e.target.files && e.target.files[0]) loadFile(e.target.files[0]);
      fileInputEl.value = '';
    });

    window.addEventListener('dragover', (e) => {
      e.preventDefault();
      dropOverlayEl.classList.add('active');
    });
    window.addEventListener('dragleave', (e) => {
      if (e.relatedTarget === null) dropOverlayEl.classList.remove('active');
    });
    window.addEventListener('drop', (e) => {
      e.preventDefault();
      dropOverlayEl.classList.remove('active');
      if (e.dataTransfer && e.dataTransfer.files[0]) loadFile(e.dataTransfer.files[0]);
    });

    window.addEventListener('resize', handleResize);

    // =========================================================================
    // BOOTSTRAP
    // =========================================================================
    function init() {
      canvas.width = state.w;
      canvas.height = state.h;
      buildPuffSprites();
      buildCupidSprites();
      buildSky();

      // Try loading me.jpg; gracefully fall back to built-in portrait if unavailable
      const img = new Image();
      img.onload = () => {
        try {
          // Probe pixel read to detect tainted canvas on file://
          const probe = document.createElement('canvas');
          probe.width = 2; probe.height = 2;
          const pg = probe.getContext('2d');
          pg.drawImage(img, 0, 0, 2, 2);
          pg.getImageData(0, 0, 1, 1);
          state.usingFallback = false;
          startShow(img);
        } catch (err) {
          state.usingFallback = true;
          startShow(createFallbackPortrait());
        }
      };
      img.onerror = () => {
        state.usingFallback = true;
        startShow(createFallbackPortrait());
      };
      img.src = 'me.jpg';

      requestAnimationFrame(render);
    }

    init();
  })();
  </script>
</body>
</html>
