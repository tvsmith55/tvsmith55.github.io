# tvsmith55.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> Dice — Tabletop Dice Roller</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Arial'],
                        display: ['Cinzel', 'Arial'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: '#0b0e14',
                        slatefelt: '#121822',
                        card: '#18202c',
                        borderdim: '#263244',
                        gold: '#f5b942',
                        crit: '#34d399',
                        fumble: '#f87171',
                        arcane: '#6366f1',
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom tabletop felt radial glow and subtle scrollbar */
        body {
            background-color: #0b0e14;
            background-image: 
                radial-gradient(circle at 50% 15%, rgba(99, 102, 241, 0.12) 0%, transparent 45%),
                radial-gradient(circle at 80% 85%, rgba(245, 185, 66, 0.06) 0%, transparent 40%);
            color: #e2e8f0;
            min-height: 100vh;
        }

        /* Dice rolling tumble animation */
        @keyframes diceTumble {
            0% { transform: scale(0.92) rotate(-14deg) translateY(-6px); filter: brightness(4.6); }
            25% { transform: scale(1.06) rotate(12deg) translateY(4px); }
            50% { transform: scale(0.96) rotate(-8deg) translateY(-3px); }
            75% { transform: scale(1.04) rotate(6deg) translateY(2px); }
            100% { transform: scale(1) rotate(0deg) translateY(0); filter: brightness(1); }
        }

        .animate-tumble {
            animation: diceTumble 0.48s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes resultPop {
            0% { transform: scale(0.88); opacity: 0.5; }
            60% { transform: scale(1.04); opacity: 1; }
            100% { transform: scale(1); opacity: 1; }
        }

        .animate-pop {
            animation: resultPop 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        /* Critical & Fumble Glows */
        .glow-crit {
            box-shadow: 0 0 22px rgba(52, 211, 153, 0.38), inset 0 0 12px rgba(52, 211, 153, 0.2);
        }
        .glow-fumble {
            box-shadow: 0 0 22px rgba(248, 113, 113, 0.38), inset 0 0 12px rgba(248, 113, 113, 0.2);
        }

        /* Die face SVG shadow */
        .die-shadow {
            filter: drop-shadow(0 8px 14px rgba(0, 0, 0, 0.45));
        }

        /* Custom scrollbar for history panel */
        .custom-scroll::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: rgba(18, 24, 34, 0.5);
            border-radius: 9999px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: #2f3e54;
            border-radius: 9999px;
        }
        .custom-scroll::-webkit-scrollbar-thumb:hover {
            background: #475a76;
        }

        /* Active die selector pill */
        .die-btn-active {
            background: linear-gradient(135deg, #4f46e5 0%, #6366f1 100%);
            border-color: #818cf8;
            color: #ffffff;
            box-shadow: 0 0 18px rgba(99, 102, 241, 0.4);
        }
    </style>
</head>
<body class="antialiased selection:bg-indigo-500/30 selection:text-indigo-200">
    <!-- Top Header -->
    <header class="border-b border-borderdim/70 bg-slatefelt/70 backdrop-blur-md sticky top-0 z-30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <!-- Brand Polyhedral Icon -->
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center shadow-lg shadow-indigo-500/25">
                    <svg class="w-5 h-5 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <polygon points="12 2 21 7 21 17 12 22 3 17 3 7 12 2" stroke-linejoin="round"/>
                        <polyline points="3 7 12 12 21 7"/>
                        <line x1="12" y1="12" x2="12" y2="22"/>
                    </svg>
                </div>
                <div>
                    <h1 class="font-display text-lg sm:text-xl font-bold tracking-wider text-slate-100 leading-none">AETHER DICE</h1>
                    <p class="text-[11px] text-slate-400 tracking-wide uppercase mt-0.5 hidden sm:block">Polyhedral Tabletop Roller</p>
                </div>
            </div>

            <div class="flex items-center gap-3">
                <!-- Keyboard shortcut hint -->
                <div class="hidden md:flex items-center gap-1.5 text-xs text-slate-400 bg-card/80 border border-borderdim px-2.5 py-1.5 rounded-lg">
                    <span>Press</span>
                    <kbd class="font-mono text-[11px] bg-slate-800 border border-slate-600 text-slate-200 px-1.5 py-0.5 rounded shadow-sm">Space</kbd>
                    <span>to roll</span>
                </div>

                <!-- Sound Toggle Button -->
                <button id="soundToggle" type="button" aria-label="Toggle sound effects"
                    class="flex items-center gap-2 px-3 py-2 rounded-xl border border-borderdim bg-card hover:bg-slate-800/80 text-slate-200 transition-all text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500/50">
                    <svg id="soundIconOn" class="w-4 h-4 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                        <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                        <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
                    </svg>
                    <svg id="soundIconOff" class="w-4 h-4 text-slate-500 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                        <line x1="23" y1="9" x2="17" y2="15"></line>
                        <line x1="17" y1="9" x2="23" y2="15"></line>
                    </svg>
                    <span id="soundLabel" class="hidden sm:inline text-xs">SFX On</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content Grid -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

            <!-- Left Column: Controls & Dice Tray (8 cols on lg) -->
            <section class="lg:col-span-8 flex flex-col gap-6">

                <!-- Configuration Panel -->
                <div class="bg-card/85 backdrop-blur-sm border border-borderdim rounded-2xl p-5 sm:p-6 shadow-xl">
                    <!-- Dice Type Selector -->
                    <div class="mb-6">
                        <div class="flex items-center justify-between mb-3">
                            <label class="text-xs font-semibold uppercase tracking-wider text-slate-400">Select Die Type</label>
                            <span id="formulaBadge" class="font-mono text-xs font-bold text-indigo-300 bg-indigo-500/15 border border-indigo-500/30 px-2.5 py-1 rounded-lg">1d20</span>
                        </div>
                        <div id="diceSelector" class="grid grid-cols-4 sm:grid-cols-7 gap-2.5">
                            <!-- Populated via JS -->
                        </div>
                    </div>

                    <!-- Quantity, Modifier & Roll CTA -->
                    <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 items-end">
                        <!-- Number of Dice -->
                        <div class="sm:col-span-4">
                            <label for="diceCountInput" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Quantity</label>
                            <div class="flex items-center bg-slatefelt border border-borderdim rounded-xl p-1">
                                <button id="countMinus" type="button" class="w-10 h-10 rounded-lg bg-card hover:bg-slate-700 text-slate-200 font-bold text-lg transition-colors flex items-center justify-center active:scale-95">−</button>
                                <input id="diceCountInput" type="number" min="1" max="50" value="1"
                                    class="w-full bg-transparent text-center font-mono font-bold text-lg text-slate-100 focus:outline-none [appearance:textfield] [&::-webkit-outer-spin-button]:appearance-none [&::-webkit-inner-spin-button]:appearance-none">
                                <button id="countPlus" type="button" class="w-10 h-10 rounded-lg bg-card hover:bg-slate-700 text-slate-200 font-bold text-lg transition-colors flex items-center justify-center active:scale-95">+</button>
                            </div>
                        </div>

                        <!-- Modifier -->
                        <div class="sm:col-span-4">
                            <label for="modifierInput" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Modifier (+/−)</label>
                            <div class="flex items-center bg-slatefelt border border-borderdim rounded-xl p-1">
                                <button id="modMinus" type="button" class="w-10 h-10 rounded-lg bg-card hover:bg-slate-700 text-slate-200 font-bold text-lg transition-colors flex items-center justify-center active:scale-95">−</button>
                                <input id="modifierInput" type="number" min="-99" max="99" value="0"
                                    class="w-full bg-transparent text-center font-mono font-bold text-lg text-slate-100 focus:outline-none [appearance:textfield] [&::-webkit-outer-spin-button]:appearance-none [&::-webkit-inner-spin-button]:appearance-none">
                                <button id="modPlus" type="button" class="w-10 h-10 rounded-lg bg-card hover:bg-slate-700 text-slate-200 font-bold text-lg transition-colors flex items-center justify-center active:scale-95">+</button>
                            </div>
                        </div>

                        <!-- Roll Button -->
                        <div class="sm:col-span-4">
                            <button id="rollBtn" type="button"
                                class="w-full h-12 rounded-xl bg-gradient-to-r from-indigo-600 via-indigo-500 to-purple-600 hover:from-indigo-500 hover:to-purple-500 text-white font-semibold tracking-wide shadow-lg shadow-indigo-600/30 transition-all active:scale-[0.97] flex items-center justify-center gap-2 text-base cursor-pointer border border-indigo-400/30">
                                <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <rect x="3" y="3" width="18" height="18" rx="4" stroke-linejoin="round"/>
                                    <circle cx="8.5" cy="8.5" r="1.2" fill="currentColor"/>
                                    <circle cx="15.5" cy="8.5" r="1.2" fill="currentColor"/>
                                    <circle cx="12" cy="12" r="1.2" fill="currentColor"/>
                                    <circle cx="8.5" cy="15.5" r="1.2" fill="currentColor"/>
                                    <circle cx="15.5" cy="15.5" r="1.2" fill="currentColor"/>
                                </svg>
                                <span>Roll Dice</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Results & Virtual Felt Tray -->
                <div class="bg-slatefelt/90 border border-borderdim rounded-2xl p-6 sm:p-8 shadow-2xl relative overflow-hidden min-h-[340px] flex flex-col justify-between">
                    <!-- Subtle tabletop corner accents -->
                    <div class="absolute inset-0 pointer-events-none border border-white/[0.03] rounded-2xl m-2"></div>

                    <!-- Summary Header -->
                    <div class="flex flex-wrap items-center justify-between gap-4 border-b border-borderdim/60 pb-5 relative z-10">
                        <div>
                            <span class="text-xs font-semibold uppercase tracking-wider text-slate-400 block mb-1">Total Result</span>
                            <div class="flex items-baseline gap-3">
                                <span id="totalDisplay" class="font-mono text-5xl sm:text-6xl font-bold text-slate-100 tracking-tight transition-colors">—</span>
                                <span id="critBadge" class="hidden text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full"></span>
                            </div>
                        </div>

                        <div id="breakdownContainer" class="text-right hidden">
                            <span class="text-xs font-semibold uppercase tracking-wider text-slate-400 block mb-1">Breakdown</span>
                            <div id="breakdownText" class="font-mono text-sm sm:text-base text-slate-300 bg-card/80 border border-borderdim px-3 py-1.5 rounded-lg inline-block">
                                <!-- Filled via JS -->
                            </div>
                        </div>
                    </div>

                    <!-- Dice Grid Tray -->
                    <div id="diceTray" class="py-8 flex flex-wrap items-center justify-center gap-4 sm:gap-5 min-h-[160px] relative z-10">
                        <!-- Initial placeholder prompt -->
                        <div class="text-center text-slate-500">
                            <svg class="w-12 h-12 mx-auto mb-3 opacity-35" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                                <polygon points="12 2 21 7 21 17 12 22 3 17 3 7 12 2" stroke-linejoin="round"/>
                                <polyline points="3 7 12 12 21 7"/>
                                <line x1="12" y1="12" x2="12" y2="22"/>
                            </svg>
                            <p class="text-sm">Click <strong class="text-slate-300">Roll Dice</strong> or press <strong class="text-slate-300">Space</strong> to cast your dice.</p>
                        </div>
                    </div>

                    <!-- Legend / Stats bar -->
                    <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-borderdim/60 text-xs text-slate-400 relative z-10">
                        <div class="flex items-center gap-4">
                            <span class="flex items-center gap-1.5">
                                <span class="w-2.5 h-2.5 rounded-full bg-crit shadow-[0_0_8px_rgba(52,211,153,0.7)]"></span>
                                Critical High (Max)
                            </span>
                            <span class="flex items-center gap-1.5">
                                <span class="w-2.5 h-2.5 rounded-full bg-fumble shadow-[0_0_8px_rgba(248,113,113,0.7)]"></span>
                                Critical Low (1)
                            </span>
                        </div>
                        <span id="rollCountLabel" class="font-mono text-slate-500">0 rolls this session</span>
                    </div>
                </div>
            </section>

            <!-- Right Column: Roll History (4 cols on lg) -->
            <aside class="lg:col-span-4 bg-card/85 backdrop-blur-sm border border-borderdim rounded-2xl shadow-xl flex flex-col max-h-[600px] lg:max-h-[calc(100vh-8.5rem)] lg:sticky lg:top-24">
                <div class="p-5 border-b border-borderdim flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <svg class="w-4 h-4 text-indigo-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <circle cx="12" cy="12" r="10"></circle>
                            <polyline points="12 6 12 12 16 14"></polyline>
                        </svg>
                        <h2 class="font-semibold text-slate-100 text-sm tracking-wide">Roll History</h2>
                    </div>
                    <button id="clearHistoryBtn" type="button"
                        class="text-xs font-medium text-slate-400 hover:text-fumble transition-colors px-2.5 py-1 rounded-lg hover:bg-fumble/10 disabled:opacity-40 disabled:pointer-events-none">
                        Clear
                    </button>
                </div>

                <!-- Scrollable History List -->
                <div id="historyList" class="p-4 space-y-3 overflow-y-auto custom-scroll flex-1">
                    <div id="emptyHistory" class="py-12 text-center text-slate-500 text-sm">
                        No rolls recorded yet.
                    </div>
                </div>
            </aside>

        </div>
    </main>

    <script>
        (function () {
            'use strict';

            // Supported polyhedral dice
            const DICE_TYPES = [4, 6, 8, 10, 12, 20, 100];

            // Application State
            let state = {
                selectedSides: 20,
                count: 1,
                modifier: 0,
                soundEnabled: true,
                isRolling: false,
                history: [],
                audioCtx: null
            };

            // DOM References
            const diceSelectorEl = document.getElementById('diceSelector');
            const formulaBadgeEl = document.getElementById('formulaBadge');
            const diceCountInput = document.getElementById('diceCountInput');
            const modifierInput = document.getElementById('modifierInput');
            const countMinusBtn = document.getElementById('countMinus');
            const countPlusBtn = document.getElementById('countPlus');
            const modMinusBtn = document.getElementById('modMinus');
            const modPlusBtn = document.getElementById('modPlus');
            const rollBtn = document.getElementById('rollBtn');
            const totalDisplay = document.getElementById('totalDisplay');
            const critBadge = document.getElementById('critBadge');
            const breakdownContainer = document.getElementById('breakdownContainer');
            const breakdownText = document.getElementById('breakdownText');
            const diceTray = document.getElementById('diceTray');
            const historyList = document.getElementById('historyList');
            const emptyHistory = document.getElementById('emptyHistory');
            const clearHistoryBtn = document.getElementById('clearHistoryBtn');
            const rollCountLabel = document.getElementById('rollCountLabel');
            const soundToggle = document.getElementById('soundToggle');
            const soundIconOn = document.getElementById('soundIconOn');
            const soundIconOff = document.getElementById('soundIconOff');
            const soundLabel = document.getElementById('soundLabel');

            /**
             * Synthesize a subtle tabletop dice-clatter sound using Web Audio API.
             * No external audio files required.
             */
            function playDiceClatter() {
                if (!state.soundEnabled) return;
                try {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    if (!AudioContext) return;
                    if (!state.audioCtx) {
                        state.audioCtx = new AudioContext();
                    }
                    if (state.audioCtx.state === 'suspended') {
                        state.audioCtx.resume();
                    }

                    const ctx = state.audioCtx;
                    const now = ctx.currentTime;
                    const clicks = Math.min(2 + state.count, 7);

                    for (let i = 0; i < clicks; i++) {
                        const offset = i * 0.045 + Math.random() * 0.025;
                        const t = now + offset;

                        // Short percussive wood/plastic click
                        const osc = ctx.createOscillator();
                        const gain = ctx.createGain();
                        osc.type = 'triangle';
                        const baseFreq = 260 + Math.random() * 340;
                        osc.frequency.setValueAtTime(baseFreq, t);
                        osc.frequency.exponentialRampToValueAtTime(80, t + 0.035);

                        gain.gain.setValueAtTime(0.08 * (1 - i * 0.1), t);
                        gain.gain.exponentialRampToValueAtTime(0.001, t + 0.04);

                        osc.connect(gain);
                        gain.connect(ctx.destination);
                        osc.start(t);
                        osc.stop(t + 0.045);
                    }
                } catch (err) {
                    // Ignore audio errors gracefully
                }
            }

            /**
             * Format the active dice formula string (e.g., "2d6 + 3")
             */
            function getFormulaString(count = state.count, sides = state.selectedSides, mod = state.modifier) {
                let formula = `${count}d${sides}`;
                if (mod > 0) formula += ` + ${mod}`;
                else if (mod < 0) formula += ` − ${Math.abs(mod)}`;
                return formula;
            }

            function updateFormulaBadge() {
                formulaBadgeEl.textContent = getFormulaString();
            }

            /**
             * Render the dice type selector buttons
             */
            function renderDiceSelector() {
                diceSelectorEl.innerHTML = '';
                DICE_TYPES.forEach(sides => {
                    const btn = document.createElement('button');
                    btn.type = 'button';
                    const isActive = sides === state.selectedSides;
                    btn.className = `py-2.5 px-2 rounded-xl border font-mono font-bold text-sm transition-all cursor-pointer active:scale-95 ${
                        isActive
                            ? 'die-btn-active'
                            : 'bg-slatefelt border-borderdim text-slate-300 hover:border-slate-500 hover:text-white'
                    }`;
                    btn.textContent = `d${sides}`;
                    btn.addEventListener('click', () => {
                        state.selectedSides = sides;
                        renderDiceSelector();
                        updateFormulaBadge();
                    });
                    diceSelectorEl.appendChild(btn);
                });
            }

            /**
             * Generate SVG pip layout for a classic d6
             */
            function renderD6Pips(value, color) {
                const pipCoords = {
                    1: [[50, 50]],
                    2: [[28, 28], [72, 72]],
                    3: [[28, 28], [50, 50], [72, 72]],
                    4: [[28, 28], [72, 28], [28, 72], [72, 72]],
                    5: [[28, 28], [72, 28], [50, 50], [28, 72], [72, 72]],
                    6: [[28, 26], [72, 26], [28, 50], [72, 50], [28, 74], [72, 74]]
                };
                const coords = pipCoords[value] || [];
                return coords.map(([cx, cy]) =>
                    `<circle cx="${cx}" cy="${cy}" r="8.5" fill="${color}" />`
                ).join('');
            }

            /**
             * Build the visual SVG die card for any rolled result
             */
            function createDieElement(value, sides) {
                const isCrit = value === sides;
                const isFumble = value === 1;

                // Determine stroke/text accent colors
                let strokeColor = '#475569';
                let fillTop = '#1e293b';
                let fillBottom = '#0f172a';
                let textColor = '#f1f5f9';
                let glowClass = '';

                if (isCrit) {
                    strokeColor = '#34d399';
                    fillTop = '#064e3b';
                    fillBottom = '#022c22';
                    textColor = '#6ee7b7';
                    glowClass = 'glow-crit';
                } else if (isFumble) {
                    strokeColor = '#f87171';
                    fillTop = '#7f1d1d';
                    fillBottom = '#450a0a';
                    textColor = '#fca5a5';
                    glowClass = 'glow-fumble';
                }

                const wrapper = document.createElement('div');
                wrapper.className = `relative flex flex-col items-center justify-center rounded-2xl p-1 transition-all die-shadow ${glowClass}`;

                const gradId = `grad-${Math.random().toString(36).slice(2, 9)}`;
                let svgInner = '';

                if (sides === 6) {
                    // Classic rounded square with pips
                    svgInner = `
                        <rect x="6" y="6" width="88" height="88" rx="18" fill="url(#${gradId})" stroke="${strokeColor}" stroke-width="3.5"/>
                        ${renderD6Pips(value, textColor)}
                    `;
                } else if (sides === 4) {
                    // Triangle (d4)
                    svgInner = `
                        <polygon points="50,8 92,84 8,84" fill="url(#${gradId})" stroke="${strokeColor}" stroke-width="3.5" stroke-linejoin="round"/>
                        <text x="50" y="66" text-anchor="middle" font-family="JetBrains Mono, monospace" font-weight="700" font-size="30" fill="${textColor}">${value}</text>
                    `;
                } else if (sides === 8) {
                    // Diamond/Octahedron (d8)
                    svgInner = `
                        <polygon points="50,6 92,50 50,94 8,50" fill="url(#${gradId})" stroke="${strokeColor}" stroke-width="3.5" stroke-linejoin="round"/>
                        <text x="50" y="59" text-anchor="middle" font-family="JetBrains Mono, monospace" font-weight="700" font-size="28" fill="${textColor}">${value}</text>
                    `;
                } else if (sides === 10 || sides === 100) {
                    // Kite/Pentagonal trapezohedron silhouette (d10 / d100)
                    svgInner = `
                        <polygon points="50,6 90,38 78,86 50,94 22,86 10,38" fill="url(#${gradId})" stroke="${strokeColor}" stroke-width="3.5" stroke-linejoin="round"/>
                        <text x="50" y="58" text-anchor="middle" font-family="JetBrains Mono, monospace" font-weight="700" font-size="${value === 100 ? '22' : '26'}" fill="${textColor}">${value}</text>
                    `;
                } else if (sides === 12) {
                    // Pentagon / Dodecahedron (d12)
                    svgInner = `
                        <polygon points="50,6 92,36 76,88 24,88 8,36" fill="url(#${gradId})" stroke="${strokeColor}" stroke-width="3.5" stroke-linejoin="round"/>
                        <text x="50" y="59" text-anchor="middle" font-family="JetBrains Mono, monospace" font-weight="700" font-size="26" fill="${textColor}">${value}</text>
                    `;
                } else {
                    // Hexagon / Icosahedron (d20)
                    svgInner = `
                        <polygon points="50,5 90,28 90,72 50,95 10,72 10,28" fill="url(#${gradId})" stroke="${strokeColor}" stroke-width="3.5" stroke-linejoin="round"/>
                        <polygon points="50,14 81,32 81,68 50,86 19,68 19,32" fill="none" stroke="${strokeColor}" stroke-width="1" opacity="0.35"/>
                        <text x="50" y="59" text-anchor="middle" font-family="JetBrains Mono, monospace" font-weight="700" font-size="28" fill="${textColor}">${value}</text>
                    `;
                }

                wrapper.innerHTML = `
                    <svg class="w-20 h-20 sm:w-24 sm:h-24" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <linearGradient id="${gradId}" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="${fillTop}"/>
                                <stop offset="100%" stop-color="${fillBottom}"/>
                            </linearGradient>
                        </defs>
                        ${svgInner}
                    </svg>
                    <span class="text-[10px] font-mono uppercase tracking-wider mt-1 ${
                        isCrit ? 'text-crit font-bold' : isFumble ? 'text-fumble font-bold' : 'text-slate-500'
                    }">d${sides}${isCrit ? ' • MAX' : isFumble ? ' • MIN' : ''}</span>
                `;

                return wrapper;
            }

            /**
             * Execute a roll with brief rolling animation and update results + history
             */
            function performRoll() {
                if (state.isRolling) return;
                state.isRolling = true;

                // Sanitize inputs
                state.count = Math.max(1, Math.min(50, parseInt(diceCountInput.value, 10) || 1));
                state.modifier = Math.max(-99, Math.min(99, parseInt(modifierInput.value, 10) || 0));
                diceCountInput.value = state.count;
                modifierInput.value = state.modifier;

                const sides = state.selectedSides;
                const count = state.count;
                const modifier = state.modifier;

                playDiceClatter();

                // Generate final random results
                const results = [];
                for (let i = 0; i < count; i++) {
                    results.push(Math.floor(Math.random() * sides) + 1);
                }

                const rawSum = results.reduce((acc, v) => acc + v, 0);
                const finalTotal = rawSum + modifier;

                // Render tumbling dice immediately
                diceTray.innerHTML = '';
                const dieEls = results.map((val) => {
                    const el = createDieElement(val, sides);
                    el.classList.add('animate-tumble');
                    diceTray.appendChild(el);
                    return el;
                });

                // Update total display with pop animation
                totalDisplay.classList.remove('animate-pop');
                void totalDisplay.offsetWidth; // Trigger reflow
                totalDisplay.textContent = finalTotal;
                totalDisplay.classList.add('animate-pop');

                // Determine single-die or all-crit highlights for total color
                const hasCrit = results.some(v => v === sides);
                const hasFumble = results.some(v => v === 1);
                critBadge.classList.add('hidden');
                totalDisplay.classList.remove('text-crit', 'text-fumble', 'text-slate-100');

                if (count === 1 && results[0] === sides) {
                    totalDisplay.classList.add('text-crit');
                    critBadge.textContent = 'Critical!';
                    critBadge.className = 'text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full bg-crit/15 text-crit border border-crit/40';
                } else if (count === 1 && results[0] === 1) {
                    totalDisplay.classList.add('text-fumble');
                    critBadge.textContent = 'Fumble';
                    critBadge.className = 'text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full bg-fumble/15 text-fumble border border-fumble/40';
                } else {
                    totalDisplay.classList.add('text-slate-100');
                    if (hasCrit && !hasFumble) {
                        critBadge.textContent = 'Max Rolled';
                        critBadge.className = 'text-xs font-bold uppercase tracking-wider px-2.5 py-1 rounded-full bg-crit/15 text-crit border border-crit/40';
                    }
                }

                // Breakdown display
                breakdownContainer.classList.remove('hidden');
                const diceListStr = `[ ${results.join(', ')} ]`;
                if (modifier > 0) {
                    breakdownText.textContent = `${diceListStr} + ${modifier} = ${finalTotal}`;
                } else if (modifier < 0) {
                    breakdownText.textContent = `${diceListStr} − ${Math.abs(modifier)} = ${finalTotal}`;
                } else {
                    breakdownText.textContent = count > 1 ? `${results.join(' + ')} = ${finalTotal}` : `Natural ${rawSum}`;
                }

                // Record in session history
                const now = new Date();
                const timestamp = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
                state.history.unshift({
                    id: Date.now() + Math.random(),
                    formula: getFormulaString(count, sides, modifier),
                    sides,
                    results,
                    modifier,
                    total: finalTotal,
                    timestamp
                });

                renderHistory();

                // Unlock roll button after animation completes
                setTimeout(() => {
                    state.isRolling = false;
                }, 260);
            }

            /**
             * Render the scrollable roll history list
             */
            function renderHistory() {
                rollCountLabel.textContent = `${state.history.length} roll${state.history.length === 1 ? '' : 's'} this session`;
                clearHistoryBtn.disabled = state.history.length === 0;

                if (state.history.length === 0) {
                    historyList.innerHTML = '';
                    historyList.appendChild(emptyHistory);
                    return;
                }

                historyList.innerHTML = '';
                state.history.slice(0, 50).forEach((entry, idx) => {
                    const item = document.createElement('div');
                    item.className = `p-3.5 rounded-xl border transition-all ${
                        idx === 0
                            ? 'bg-indigo-500/10 border-indigo-500/35'
                            : 'bg-slatefelt/70 border-borderdim hover:border-slate-600'
                    }`;

                    const badgesHtml = entry.results.map(v => {
                        let cls = 'text-slate-300 bg-slate-800/80 border-slate-700';
                        if (v === entry.sides) cls = 'text-crit bg-crit/10 border-crit/30 font-bold';
                        else if (v === 1) cls = 'text-fumble bg-fumble/10 border-fumble/30 font-bold';
                        return `<span class="inline-block font-mono text-[11px] px-1.5 py-0.5 rounded border ${cls}">${v}</span>`;
                    }).join('');

                    const modText = entry.modifier > 0
                        ? `<span class="text-xs font-mono text-emerald-400">+${entry.modifier}</span>`
                        : entry.modifier < 0
                            ? `<span class="text-xs font-mono text-rose-400">−${Math.abs(entry.modifier)}</span>`
                            : '';

                    item.innerHTML = `
                        <div class="flex items-start justify-between gap-2 mb-2">
                            <div>
                                <span class="font-mono text-xs font-bold text-indigo-300">${entry.formula}</span>
                                <span class="text-[11px] text-slate-500 ml-2">${entry.timestamp}</span>
                            </div>
                            <span class="font-mono text-lg font-bold text-slate-100 leading-none">${entry.total}</span>
                        </div>
                        <div class="flex flex-wrap items-center gap-1">
                            ${badgesHtml}
                            ${modText}
                        </div>
                    `;
                    historyList.appendChild(item);
                });
            }

            // Event Listeners
            countMinusBtn.addEventListener('click', () => {
                state.count = Math.max(1, state.count - 1);
                diceCountInput.value = state.count;
                updateFormulaBadge();
            });

            countPlusBtn.addEventListener('click', () => {
                state.count = Math.min(50, state.count + 1);
                diceCountInput.value = state.count;
                updateFormulaBadge();
            });

            diceCountInput.addEventListener('input', () => {
                const val = parseInt(diceCountInput.value, 10);
                if (!isNaN(val)) {
                    state.count = Math.max(1, Math.min(50, val));
                    updateFormulaBadge();
                }
            });

            modMinusBtn.addEventListener('click', () => {
                state.modifier = Math.max(-99, state.modifier - 1);
                modifierInput.value = state.modifier;
                updateFormulaBadge();
            });

            modPlusBtn.addEventListener('click', () => {
                state.modifier = Math.min(99, state.modifier + 1);
                modifierInput.value = state.modifier;
                updateFormulaBadge();
            });

            modifierInput.addEventListener('input', () => {
                const val = parseInt(modifierInput.value, 10);
                if (!isNaN(val)) {
                    state.modifier = Math.max(-99, Math.min(99, val));
                    updateFormulaBadge();
                }
            });

            rollBtn.addEventListener('click', performRoll);

            // Spacebar shortcut to roll (when not focused inside an input field)
            document.addEventListener('keydown', (e) => {
                if (e.code === 'Space' && !['INPUT', 'TEXTAREA'].includes(document.activeElement.tagName)) {
                    e.preventDefault();
                    performRoll();
                }
            });

            clearHistoryBtn.addEventListener('click', () => {
                state.history = [];
                renderHistory();
            });

            soundToggle.addEventListener('click', () => {
                state.soundEnabled = !state.soundEnabled;
                soundIconOn.classList.toggle('hidden', !state.soundEnabled);
                soundIconOff.classList.toggle('hidden', state.soundEnabled);
                soundLabel.textContent = state.soundEnabled ? 'SFX On' : 'Muted';
            });

            // Initialize UI
            renderDiceSelector();
            updateFormulaBadge();
            renderHistory();
        })();
    </script>
</body>
</html>
