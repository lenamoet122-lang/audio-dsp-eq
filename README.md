# audio-dsp-eq
Aplikasi Web DSP dan Parametric EQ 6-Band
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Audio Matrix Pro - DSP & Parametric EQ</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* Custom scrollbar and sleek dark theme stylings */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0f172a;
        }
        ::-webkit-scrollbar-thumb {
            background: #334155;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #475569;
        }

        /* Neon Glow Effects */
        .glow-cyan {
            box-shadow: 0 0 15px rgba(6, 182, 212, 0.25);
        }

        /* Custom Slider Styling */
        input[type=range] {
            -webkit-appearance: none;
            background: transparent;
        }
        input[type=range]:focus {
            outline: none;
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 6px;
            cursor: pointer;
            background: #1e293b;
            border-radius: 3px;
            border: 1px solid #334155;
        }
        input[type=range]::-webkit-slider-thumb {
            height: 16px;
            width: 16px;
            border-radius: 50%;
            background: #06b6d4;
            cursor: pointer;
            -webkit-appearance: none;
            margin-top: -5px;
            box-shadow: 0 0 8px rgba(6, 182, 212, 0.8);
            transition: transform 0.1s ease, background 0.1s ease;
        }
        input[type=range]::-webkit-slider-thumb:hover {
            transform: scale(1.2);
            background: #22d3ee;
        }
        
        /* Canvas Cursor */
        #eqCanvas {
            cursor: crosshair;
        }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 font-sans min-h-screen flex flex-col select-none overflow-x-hidden">

    <!-- TOP HEADER -->
    <header class="bg-slate-900 border-b border-slate-800 px-6 py-3 flex flex-wrap items-center justify-between gap-4 shadow-lg z-20">
        <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-lg bg-cyan-500/10 border border-cyan-500/30 flex items-center justify-center text-cyan-400 glow-cyan">
                <i data-lucide="sliders" class="w-5 h-5"></i>
            </div>
            <div>
                <h1 class="font-bold text-lg tracking-wider text-slate-100 flex items-center gap-2">
                    AUDIO MATRIX <span class="text-xs bg-cyan-500/20 text-cyan-400 border border-cyan-500/40 px-2 py-0.5 rounded font-mono">DSP PRO v2.5</span>
                </h1>
                <p class="text-xs text-slate-400">WebAudio Real-time Parametric Equalizer & Signal Processor</p>
            </div>
        </div>

        <!-- Master Power & Global Quick Controls -->
        <div class="flex items-center gap-3 flex-wrap">
            <!-- Audio Context Start/Pause Toggle -->
            <button id="btnPower" class="px-4 py-2 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/50 text-emerald-400 font-semibold text-xs tracking-wider flex items-center gap-2 transition-all glow-cyan">
                <i data-lucide="power" class="w-4 h-4"></i>
                <span id="powerText">START AUDIO ENGINE</span>
            </button>

            <!-- Presets Dropdown -->
            <div class="relative flex items-center gap-2 bg-slate-800/80 border border-slate-700 rounded-lg px-3 py-1.5">
                <i data-lucide="bookmark" class="w-4 h-4 text-cyan-400"></i>
                <select id="presetSelect" class="bg-transparent text-xs font-semibold text-slate-200 outline-none cursor-pointer pr-2">
                    <option value="flat" class="bg-slate-900">Preset: Flat (Default)</option>
                    <option value="bass" class="bg-slate-900">Preset: Bass Boost</option>
                    <option value="vocal" class="bg-slate-900">Preset: Vocal Clarity</option>
                    <option value="vshape" class="bg-slate-900">Preset: V-Shape / Club</option>
                    <option value="acoustic" class="bg-slate-900">Preset: Acoustic Warmth</option>
                </select>
            </div>

            <!-- Save / Export Preset -->
            <button id="btnSavePreset" title="Export EQ Preset JSON" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 transition-all">
                <i data-lucide="download" class="w-4 h-4"></i>
            </button>
            <label id="btnLoadPreset" title="Import EQ Preset JSON" class="p-2 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 cursor-pointer transition-all">
                <i data-lucide="upload" class="w-4 h-4"></i>
                <input type="file" id="presetInput" accept=".json" class="hidden">
            </label>
        </div>
    </header>

    <!-- MAIN WORKSPACE -->
    <div class="flex-1 grid grid-cols-1 lg:grid-cols-12 gap-4 p-4 max-w-[1920px] mx-auto w-full">

        <!-- LEFT/CENTER PANEL: VISUALIZERS & MATRIX CONTROLS (8 COLS) -->
        <main class="lg:col-span-8 flex flex-col gap-4">

            <!-- GRAPHICAL EQ CANVAS & REAL-TIME SPECTRUM ANALYZER -->
            <div class="relative bg-slate-900/90 rounded-xl border border-slate-800 p-4 shadow-xl flex flex-col gap-2 overflow-hidden">
                <!-- Visualizer Header / Controls -->
                <div class="flex flex-wrap items-center justify-between text-xs text-slate-400 border-b border-slate-800/80 pb-2 gap-2">
                    <div class="flex items-center gap-4">
                        <span class="font-semibold text-cyan-400 flex items-center gap-1.5">
                            <i data-lucide="activity" class="w-4 h-4"></i> RTA Spectrum & Frequency Response
                        </span>
                        <div class="flex items-center gap-3">
                            <label class="flex items-center gap-1 cursor-pointer hover:text-slate-200">
                                <input type="checkbox" id="chkRTA" checked class="accent-cyan-500 rounded"> RTA Overlay
                            </label>
                            <label class="flex items-center gap-1 cursor-pointer hover:text-slate-200">
                                <input type="checkbox" id="chkPhase" class="accent-cyan-500 rounded"> Invert Phase
                            </label>
                        </div>
                    </div>
                    <div class="flex items-center gap-3 font-mono text-[11px]">
                        <span class="text-slate-500">20Hz - 20kHz</span>
                        <span class="text-cyan-400/80" id="canvasHoverReadout">Freq: --- Hz | Gain: --- dB</span>
                    </div>
                </div>

                <!-- Canvas Display -->
                <div class="relative w-full h-72 sm:h-80 md:h-96 rounded-lg overflow-hidden bg-slate-950 border border-slate-800/60">
                    <canvas id="eqCanvas" class="w-full h-full block"></canvas>

                    <!-- Interactive Band Tooltip overlay -->
                    <div id="nodeTooltip" class="absolute hidden pointer-events-none bg-slate-900/95 border border-cyan-500/50 text-cyan-300 text-[11px] font-mono px-2 py-1 rounded shadow-lg backdrop-blur">
                        Band 1: 1000Hz | 0.0dB | Q: 1.0
                    </div>
                </div>
            </div>

            <!-- TABS FOR LOWER CONTROLS -->
            <div class="bg-slate-900/90 rounded-xl border border-slate-800 shadow-xl overflow-hidden flex flex-col">
                <!-- Navigation Tabs -->
                <div class="flex border-b border-slate-800 bg-slate-900 overflow-x-auto">
                    <button data-tab="tab-eq" class="tab-btn px-4 py-3 font-semibold text-xs border-b-2 border-cyan-400 text-cyan-400 flex items-center gap-2 whitespace-nowrap transition-all">
                        <i data-lucide="sliders" class="w-4 h-4"></i> EQ BANDS MATRIX
                    </button>
                    <button data-tab="tab-dsp" class="tab-btn px-4 py-3 font-semibold text-xs border-b-2 border-transparent text-slate-400 hover:text-slate-200 flex items-center gap-2 whitespace-nowrap transition-all">
                        <i data-lucide="cpu" class="w-4 h-4"></i> DYNAMICS & PROCESSING
                    </button>
                    <button data-tab="tab-source" class="tab-btn px-4 py-3 font-semibold text-xs border-b-2 border-transparent text-slate-400 hover:text-slate-200 flex items-center gap-2 whitespace-nowrap transition-all">
                        <i data-lucide="globe" class="w-4 h-4"></i> SOUNDCLOUD & BROWSER STREAM
                    </button>
                </div>

                <!-- TAB CONTENTS -->
                <div class="p-4">
                    
                    <!-- TAB 1: 6-BAND EQ PARAMETRIC MATRIX -->
                    <div id="tab-eq" class="tab-content block">
                        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-3">
                            <!-- Band Cards -->
                            <!-- Band 1 -->
                            <div class="band-card bg-slate-950/70 border border-slate-800 rounded-lg p-3 flex flex-col gap-2 hover:border-slate-700 transition-all" data-band="0">
                                <div class="flex items-center justify-between pb-1 border-b border-slate-800">
                                    <span class="font-bold text-xs text-cyan-400 flex items-center gap-1">
                                        <span class="w-2 h-2 rounded-full bg-cyan-400"></span> B1
                                    </span>
                                    <button class="band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30">ON</button>
                                </div>
                                <div class="flex flex-col gap-1.5 text-[11px]">
                                    <div>
                                        <label class="text-slate-400 flex justify-between">Type <span class="band-type-lbl text-slate-200 font-mono">Highpass</span></label>
                                        <select class="band-type bg-slate-900 border border-slate-700 text-slate-200 rounded w-full py-0.5 px-1 mt-0.5 text-xs outline-none">
                                            <option value="lowpass">Lowpass</option>
                                            <option value="highpass" selected>Highpass</option>
                                            <option value="peaking">Peaking</option>
                                            <option value="lowshelf">Low Shelf</option>
                                            <option value="highshelf">High Shelf</option>
                                            <option value="notch">Notch</option>
                                        </select>
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Freq (Hz)</label>
                                            <input type="number" class="band-freq-num w-16 bg-slate-900 border border-slate-700 text-cyan-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-cyan-500" min="20" max="20000" step="1" value="40">
                                        </div>
                                        <input type="range" class="band-freq w-full" min="20" max="20000" step="1" value="40">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Gain (dB)</label>
                                            <input type="number" class="band-gain-num w-16 bg-slate-900 border border-slate-700 text-cyan-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-cyan-500" min="-24" max="24" step="0.1" value="0.0">
                                        </div>
                                        <input type="range" class="band-gain w-full" min="-24" max="24" step="0.5" value="0">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Q Factor</label>
                                            <input type="number" class="band-q-num w-16 bg-slate-900 border border-slate-700 text-cyan-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-cyan-500" min="0.1" max="18" step="0.1" value="0.7">
                                        </div>
                                        <input type="range" class="band-q w-full" min="0.1" max="18" step="0.1" value="0.7">
                                    </div>
                                </div>
                            </div>

                            <!-- Band 2 -->
                            <div class="band-card bg-slate-950/70 border border-slate-800 rounded-lg p-3 flex flex-col gap-2 hover:border-slate-700 transition-all" data-band="1">
                                <div class="flex items-center justify-between pb-1 border-b border-slate-800">
                                    <span class="font-bold text-xs text-amber-400 flex items-center gap-1">
                                        <span class="w-2 h-2 rounded-full bg-amber-400"></span> B2
                                    </span>
                                    <button class="band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30">ON</button>
                                </div>
                                <div class="flex flex-col gap-1.5 text-[11px]">
                                    <div>
                                        <label class="text-slate-400 flex justify-between">Type <span class="band-type-lbl text-slate-200 font-mono">Low Shelf</span></label>
                                        <select class="band-type bg-slate-900 border border-slate-700 text-slate-200 rounded w-full py-0.5 px-1 mt-0.5 text-xs outline-none">
                                            <option value="lowpass">Lowpass</option>
                                            <option value="highpass">Highpass</option>
                                            <option value="peaking">Peaking</option>
                                            <option value="lowshelf" selected>Low Shelf</option>
                                            <option value="highshelf">High Shelf</option>
                                            <option value="notch">Notch</option>
                                        </select>
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Freq (Hz)</label>
                                            <input type="number" class="band-freq-num w-16 bg-slate-900 border border-slate-700 text-amber-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-amber-500" min="20" max="20000" step="1" value="120">
                                        </div>
                                        <input type="range" class="band-freq w-full" min="20" max="20000" step="1" value="120">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Gain (dB)</label>
                                            <input type="number" class="band-gain-num w-16 bg-slate-900 border border-slate-700 text-amber-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-amber-500" min="-24" max="24" step="0.1" value="0.0">
                                        </div>
                                        <input type="range" class="band-gain w-full" min="-24" max="24" step="0.5" value="0">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Q Factor</label>
                                            <input type="number" class="band-q-num w-16 bg-slate-900 border border-slate-700 text-amber-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-amber-500" min="0.1" max="18" step="0.1" value="1.0">
                                        </div>
                                        <input type="range" class="band-q w-full" min="0.1" max="18" step="0.1" value="1.0">
                                    </div>
                                </div>
                            </div>

                            <!-- Band 3 -->
                            <div class="band-card bg-slate-950/70 border border-slate-800 rounded-lg p-3 flex flex-col gap-2 hover:border-slate-700 transition-all" data-band="2">
                                <div class="flex items-center justify-between pb-1 border-b border-slate-800">
                                    <span class="font-bold text-xs text-emerald-400 flex items-center gap-1">
                                        <span class="w-2 h-2 rounded-full bg-emerald-400"></span> B3
                                    </span>
                                    <button class="band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30">ON</button>
                                </div>
                                <div class="flex flex-col gap-1.5 text-[11px]">
                                    <div>
                                        <label class="text-slate-400 flex justify-between">Type <span class="band-type-lbl text-slate-200 font-mono">Peaking</span></label>
                                        <select class="band-type bg-slate-900 border border-slate-700 text-slate-200 rounded w-full py-0.5 px-1 mt-0.5 text-xs outline-none">
                                            <option value="lowpass">Lowpass</option>
                                            <option value="highpass">Highpass</option>
                                            <option value="peaking" selected>Peaking</option>
                                            <option value="lowshelf">Low Shelf</option>
                                            <option value="highshelf">High Shelf</option>
                                            <option value="notch">Notch</option>
                                        </select>
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Freq (Hz)</label>
                                            <input type="number" class="band-freq-num w-16 bg-slate-900 border border-slate-700 text-emerald-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-emerald-500" min="20" max="20000" step="1" value="500">
                                        </div>
                                        <input type="range" class="band-freq w-full" min="20" max="20000" step="1" value="500">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Gain (dB)</label>
                                            <input type="number" class="band-gain-num w-16 bg-slate-900 border border-slate-700 text-emerald-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-emerald-500" min="-24" max="24" step="0.1" value="0.0">
                                        </div>
                                        <input type="range" class="band-gain w-full" min="-24" max="24" step="0.5" value="0">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Q Factor</label>
                                            <input type="number" class="band-q-num w-16 bg-slate-900 border border-slate-700 text-emerald-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-emerald-500" min="0.1" max="18" step="0.1" value="1.4">
                                        </div>
                                        <input type="range" class="band-q w-full" min="0.1" max="18" step="0.1" value="1.4">
                                    </div>
                                </div>
                            </div>

                            <!-- Band 4 -->
                            <div class="band-card bg-slate-950/70 border border-slate-800 rounded-lg p-3 flex flex-col gap-2 hover:border-slate-700 transition-all" data-band="3">
                                <div class="flex items-center justify-between pb-1 border-b border-slate-800">
                                    <span class="font-bold text-xs text-purple-400 flex items-center gap-1">
                                        <span class="w-2 h-2 rounded-full bg-purple-400"></span> B4
                                    </span>
                                    <button class="band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30">ON</button>
                                </div>
                                <div class="flex flex-col gap-1.5 text-[11px]">
                                    <div>
                                        <label class="text-slate-400 flex justify-between">Type <span class="band-type-lbl text-slate-200 font-mono">Peaking</span></label>
                                        <select class="band-type bg-slate-900 border border-slate-700 text-slate-200 rounded w-full py-0.5 px-1 mt-0.5 text-xs outline-none">
                                            <option value="lowpass">Lowpass</option>
                                            <option value="highpass">Highpass</option>
                                            <option value="peaking" selected>Peaking</option>
                                            <option value="lowshelf">Low Shelf</option>
                                            <option value="highshelf">High Shelf</option>
                                            <option value="notch">Notch</option>
                                        </select>
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Freq (Hz)</label>
                                            <input type="number" class="band-freq-num w-16 bg-slate-900 border border-slate-700 text-purple-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-purple-500" min="20" max="20000" step="1" value="2500">
                                        </div>
                                        <input type="range" class="band-freq w-full" min="20" max="20000" step="1" value="2500">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Gain (dB)</label>
                                            <input type="number" class="band-gain-num w-16 bg-slate-900 border border-slate-700 text-purple-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-purple-500" min="-24" max="24" step="0.1" value="0.0">
                                        </div>
                                        <input type="range" class="band-gain w-full" min="-24" max="24" step="0.5" value="0">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Q Factor</label>
                                            <input type="number" class="band-q-num w-16 bg-slate-900 border border-slate-700 text-purple-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-purple-500" min="0.1" max="18" step="0.1" value="1.4">
                                        </div>
                                        <input type="range" class="band-q w-full" min="0.1" max="18" step="0.1" value="1.4">
                                    </div>
                                </div>
                            </div>

                            <!-- Band 5 -->
                            <div class="band-card bg-slate-950/70 border border-slate-800 rounded-lg p-3 flex flex-col gap-2 hover:border-slate-700 transition-all" data-band="4">
                                <div class="flex items-center justify-between pb-1 border-b border-slate-800">
                                    <span class="font-bold text-xs text-rose-400 flex items-center gap-1">
                                        <span class="w-2 h-2 rounded-full bg-rose-400"></span> B5
                                    </span>
                                    <button class="band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30">ON</button>
                                </div>
                                <div class="flex flex-col gap-1.5 text-[11px]">
                                    <div>
                                        <label class="text-slate-400 flex justify-between">Type <span class="band-type-lbl text-slate-200 font-mono">High Shelf</span></label>
                                        <select class="band-type bg-slate-900 border border-slate-700 text-slate-200 rounded w-full py-0.5 px-1 mt-0.5 text-xs outline-none">
                                            <option value="lowpass">Lowpass</option>
                                            <option value="highpass">Highpass</option>
                                            <option value="peaking">Peaking</option>
                                            <option value="lowshelf">Low Shelf</option>
                                            <option value="highshelf" selected>High Shelf</option>
                                            <option value="notch">Notch</option>
                                        </select>
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Freq (Hz)</label>
                                            <input type="number" class="band-freq-num w-16 bg-slate-900 border border-slate-700 text-rose-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-rose-500" min="20" max="20000" step="1" value="8000">
                                        </div>
                                        <input type="range" class="band-freq w-full" min="20" max="20000" step="1" value="8000">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Gain (dB)</label>
                                            <input type="number" class="band-gain-num w-16 bg-slate-900 border border-slate-700 text-rose-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-rose-500" min="-24" max="24" step="0.1" value="0.0">
                                        </div>
                                        <input type="range" class="band-gain w-full" min="-24" max="24" step="0.5" value="0">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Q Factor</label>
                                            <input type="number" class="band-q-num w-16 bg-slate-900 border border-slate-700 text-rose-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-rose-500" min="0.1" max="18" step="0.1" value="1.0">
                                        </div>
                                        <input type="range" class="band-q w-full" min="0.1" max="18" step="0.1" value="1.0">
                                    </div>
                                </div>
                            </div>

                            <!-- Band 6 -->
                            <div class="band-card bg-slate-950/70 border border-slate-800 rounded-lg p-3 flex flex-col gap-2 hover:border-slate-700 transition-all" data-band="5">
                                <div class="flex items-center justify-between pb-1 border-b border-slate-800">
                                    <span class="font-bold text-xs text-pink-400 flex items-center gap-1">
                                        <span class="w-2 h-2 rounded-full bg-pink-400"></span> B6
                                    </span>
                                    <button class="band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30">ON</button>
                                </div>
                                <div class="flex flex-col gap-1.5 text-[11px]">
                                    <div>
                                        <label class="text-slate-400 flex justify-between">Type <span class="band-type-lbl text-slate-200 font-mono">Lowpass</span></label>
                                        <select class="band-type bg-slate-900 border border-slate-700 text-slate-200 rounded w-full py-0.5 px-1 mt-0.5 text-xs outline-none">
                                            <option value="lowpass" selected>Lowpass</option>
                                            <option value="highpass">Highpass</option>
                                            <option value="peaking">Peaking</option>
                                            <option value="lowshelf">Low Shelf</option>
                                            <option value="highshelf">High Shelf</option>
                                            <option value="notch">Notch</option>
                                        </select>
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Freq (Hz)</label>
                                            <input type="number" class="band-freq-num w-16 bg-slate-900 border border-slate-700 text-pink-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-pink-500" min="20" max="20000" step="1" value="18000">
                                        </div>
                                        <input type="range" class="band-freq w-full" min="20" max="20000" step="1" value="18000">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Gain (dB)</label>
                                            <input type="number" class="band-gain-num w-16 bg-slate-900 border border-slate-700 text-pink-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-pink-500" min="-24" max="24" step="0.1" value="0.0">
                                        </div>
                                        <input type="range" class="band-gain w-full" min="-24" max="24" step="0.5" value="0">
                                    </div>
                                    <div>
                                        <div class="flex justify-between items-center mb-1">
                                            <label class="text-slate-400">Q Factor</label>
                                            <input type="number" class="band-q-num w-16 bg-slate-900 border border-slate-700 text-pink-400 text-right px-1 rounded text-xs font-mono outline-none focus:border-pink-500" min="0.1" max="18" step="0.1" value="0.7">
                                        </div>
                                        <input type="range" class="band-q w-full" min="0.1" max="18" step="0.1" value="0.7">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- TAB 2: DYNAMIC RANGE COMPRESSOR & DSP EXTENSION -->
                    <div id="tab-dsp" class="tab-content hidden">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <!-- Dynamic Compressor Panel -->
                            <div class="bg-slate-950/70 border border-slate-800 rounded-lg p-4 flex flex-col gap-3">
                                <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                                    <h3 class="font-bold text-xs text-cyan-400 flex items-center gap-2">
                                        <i data-lucide="cpu" class="w-4 h-4"></i> DYNAMIC COMPRESSOR
                                    </h3>
                                    <span class="text-[10px] bg-cyan-500/20 text-cyan-300 px-2 py-0.5 rounded border border-cyan-500/30">Active Stage</span>
                                </div>
                                
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                                    <div>
                                        <div class="flex justify-between text-slate-400 mb-1">
                                            <span>Threshold</span> <span id="lblCompThreshold" class="text-cyan-400 font-mono">-24 dB</span>
                                        </div>
                                        <input type="range" id="compThreshold" min="-60" max="0" step="1" value="-24" class="w-full">
                                    </div>
                                    <div>
                                        <div class="flex justify-between text-slate-400 mb-1">
                                            <span>Ratio</span> <span id="lblCompRatio" class="text-cyan-400 font-mono">4:1</span>
                                        </div>
                                        <input type="range" id="compRatio" min="1" max="20" step="0.5" value="4" class="w-full">
                                    </div>
                                    <div>
                                        <div class="flex justify-between text-slate-400 mb-1">
                                            <span>Attack</span> <span id="lblCompAttack" class="text-cyan-400 font-mono">10 ms</span>
                                        </div>
                                        <input type="range" id="compAttack" min="0.001" max="0.5" step="0.005" value="0.01" class="w-full">
                                    </div>
                                    <div>
                                        <div class="flex justify-between text-slate-400 mb-1">
                                            <span>Release</span> <span id="lblCompRelease" class="text-cyan-400 font-mono">250 ms</span>
                                        </div>
                                        <input type="range" id="compRelease" min="0.01" max="1" step="0.01" value="0.25" class="w-full">
                                    </div>
                                </div>

                                <div class="pt-2">
                                    <div class="flex justify-between text-slate-400 text-xs mb-1">
                                        <span>Knee Smoothness</span> <span id="lblCompKnee" class="text-cyan-400 font-mono">30 dB</span>
                                    </div>
                                    <input type="range" id="compKnee" min="0" max="40" step="1" value="30" class="w-full">
                                </div>
                            </div>

                            <!-- Delay Alignment & System Protection Panel -->
                            <div class="bg-slate-950/70 border border-slate-800 rounded-lg p-4 flex flex-col gap-3 justify-between">
                                <div>
                                    <div class="flex items-center justify-between border-b border-slate-800 pb-2 mb-3">
                                        <h3 class="font-bold text-xs text-amber-400 flex items-center gap-2">
                                            <i data-lucide="clock" class="w-4 h-4"></i> DELAY ALIGNMENT & TIME CORRECTION
                                        </h3>
                                        <span id="lblDelayCm" class="text-[10px] text-amber-400 font-mono">Distance: 0.0 cm</span>
                                    </div>

                                    <div class="flex flex-col gap-2">
                                        <div class="flex justify-between items-center text-xs">
                                            <label class="text-slate-400">Delay Time (ms)</label>
                                            <input type="number" id="sysDelayNum" class="w-20 bg-slate-900 border border-slate-700 text-amber-400 text-right px-2 py-0.5 rounded text-xs font-mono outline-none focus:border-amber-500" min="0" max="100" step="0.1" value="0">
                                        </div>
                                        <input type="range" id="sysDelay" min="0" max="100" step="0.1" value="0" class="w-full">
                                    </div>
                                </div>

                                <div class="bg-slate-900 p-3 rounded-lg border border-slate-800 flex items-center gap-3">
                                    <i data-lucide="shield-check" class="w-6 h-6 text-emerald-400 flex-shrink-0"></i>
                                    <div class="text-xs">
                                        <div class="font-bold text-slate-200">Brickwall Peak Limiter</div>
                                        <div class="text-[11px] text-slate-400">Hard limit set to -0.1 dB dynamic threshold to prevent audio driver distortion.</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- TAB 3: INTERNAL SOUNDCLOUD & BROWSER AUDIO SOURCES MATRIX -->
                    <div id="tab-source" class="tab-content hidden">
                        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">

                            <!-- EMBEDDED SOUNDCLOUD BROWSER & PLAYER (8 COLS) -->
                            <div class="lg:col-span-8 bg-slate-950/70 border border-slate-800 rounded-lg p-4 flex flex-col gap-3">
                                <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                                    <h3 class="font-bold text-xs text-amber-400 flex items-center gap-2">
                                        <i data-lucide="cloud" class="w-4 h-4"></i> INTERNAL SOUNDCLOUD WEB BROWSER
                                    </h3>
                                    <span class="text-[10px] bg-amber-500/20 text-amber-300 px-2 py-0.5 rounded border border-amber-500/30">Embedded SoundCloud Player</span>
                                </div>
                                
                                <!-- Address Bar & Controls -->
                                <div class="flex items-center gap-2 bg-slate-900 border border-slate-700 rounded-lg p-1.5">
                                    <button id="btnScHome" title="Reload SoundCloud Home" class="p-1.5 hover:bg-slate-800 text-slate-300 rounded"><i data-lucide="home" class="w-4 h-4"></i></button>
                                    <input type="text" id="scUrlInput" value="https://soundcloud.com/discover" placeholder="Masukkan URL SoundCloud..." class="bg-slate-950 border border-slate-800 rounded px-3 py-1 text-xs text-slate-200 flex-1 outline-none focus:border-amber-500 font-mono">
                                    <button id="btnLoadSc" class="px-3 py-1 bg-amber-500 hover:bg-amber-400 text-slate-950 rounded text-xs font-bold flex items-center gap-1 transition-all">
                                        <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i> Buka
                                    </button>
                                </div>

                                <!-- Quick SoundCloud Shortcuts -->
                                <div class="flex flex-wrap gap-2">
                                    <button class="quick-sc text-[10px] bg-slate-900 hover:bg-slate-800 text-slate-300 border border-slate-700 px-2.5 py-1 rounded flex items-center gap-1" data-url="https://soundcloud.com/discover">
                                        <i data-lucide="compass" class="w-3 h-3 text-amber-400"></i> SoundCloud Discover
                                    </button>
                                    <button class="quick-sc text-[10px] bg-slate-900 hover:bg-slate-800 text-slate-300 border border-slate-700 px-2.5 py-1 rounded flex items-center gap-1" data-url="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/293&color=%23ff5500&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true">
                                        <i data-lucide="music" class="w-3 h-3 text-cyan-400"></i> Sample Widget
                                    </button>
                                </div>

                                <!-- Internal Embedded Browser Canvas / Frame -->
                                <div class="relative w-full h-80 rounded-lg overflow-hidden border border-slate-800 bg-slate-900 shadow-inner">
                                    <iframe id="scIframe" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/293&color=%23ff5500&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true" class="w-full h-full border-0" allow="autoplay"></iframe>
                                </div>

                                <!-- Cross-Origin Info Callout -->
                                <div class="bg-slate-900/90 border border-slate-800 p-2.5 rounded-lg text-[11px] text-slate-400 flex items-start gap-2">
                                    <i data-lucide="info" class="w-4 h-4 text-cyan-400 flex-shrink-0 mt-0.5"></i>
                                    <div>
                                        <span class="font-semibold text-slate-200">Panduan Audio Processing SoundCloud:</span>
                                        Untuk memproses audio SoundCloud penuh melalui EQ & DSP (karena proteksi domain CORS browser), gunakan pemutar berkas stream langsung di sebelah kanan atau gunakan driver <b>Virtual Audio Cable / Stereo Mix</b> pada input suara komputer Anda.
                                    </div>
                                </div>
                            </div>

                            <!-- DIRECT WEB AUDIO STREAM & NOISE GENERATOR (4 COLS) -->
                            <div class="lg:col-span-4 flex flex-col gap-4">
                                <!-- Direct Web Stream Input -->
                                <div class="bg-slate-950/70 border border-slate-800 rounded-lg p-4 flex flex-col gap-3">
                                    <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                                        <h3 class="font-bold text-xs text-cyan-400 flex items-center gap-2">
                                            <i data-lucide="radio" class="w-4 h-4"></i> DIRECT WEB AUDIO STREAM
                                        </h3>
                                    </div>
                                    <p class="text-[11px] text-slate-400">Putar stream HTTP/HTTPS audio direct CORS yang langsung terhubung dengan alur DSP & RTA EQ:</p>
                                    
                                    <div class="flex flex-col gap-2">
                                        <input type="text" id="streamUrlInput" placeholder="https://ice5.somafm.com/groovesalad-128-mp3" value="https://ice5.somafm.com/groovesalad-128-mp3" class="bg-slate-900 border border-slate-700 rounded px-3 py-1.5 text-xs text-slate-200 font-mono outline-none focus:border-cyan-500">
                                        <button id="btnPlayStream" class="py-1.5 bg-cyan-600 hover:bg-cyan-500 text-white rounded text-xs font-bold flex items-center justify-center gap-1 transition-all">
                                            <i data-lucide="play" class="w-3.5 h-3.5"></i> Putar Stream Audio
                                        </button>
                                    </div>
                                </div>

                                <!-- Calibration Noise Generator -->
                                <div class="bg-slate-950/70 border border-slate-800 rounded-lg p-4 flex flex-col gap-3">
                                    <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                                        <h3 class="font-bold text-xs text-rose-400 flex items-center gap-2">
                                            <i data-lucide="activity" class="w-4 h-4"></i> RTA SIGNAL GENERATOR
                                        </h3>
                                    </div>
                                    <div class="grid grid-cols-3 gap-2">
                                        <button id="btnPinkNoise" class="py-2 bg-slate-900 hover:bg-rose-500/20 hover:border-rose-500/50 border border-slate-700 rounded text-[11px] font-semibold text-slate-300 flex flex-col items-center gap-1 transition-all">
                                            <i data-lucide="waves" class="w-4 h-4 text-rose-400"></i> Pink Noise
                                        </button>
                                        <button id="btnWhiteNoise" class="py-2 bg-slate-900 hover:bg-rose-500/20 hover:border-rose-500/50 border border-slate-700 rounded text-[11px] font-semibold text-slate-300 flex flex-col items-center gap-1 transition-all">
                                            <i data-lucide="zap" class="w-4 h-4 text-slate-200"></i> White Noise
                                        </button>
                                        <button id="btnSineSweep" class="py-2 bg-slate-900 hover:bg-rose-500/20 hover:border-rose-500/50 border border-slate-700 rounded text-[11px] font-semibold text-slate-300 flex flex-col items-center gap-1 transition-all">
                                            <i data-lucide="radio" class="w-4 h-4 text-cyan-400"></i> Sine 1kHz
                                        </button>
                                    </div>
                                </div>
                            </div>

                        </div>
                    </div>

                </div>
            </div>

        </main>

        <!-- RIGHT PANEL: SOURCE PLAYER & DB METERS (4 COLS) -->
        <aside class="lg:col-span-4 flex flex-col gap-4">

            <!-- MEDIA SOURCE PLAYER PANEL -->
            <div class="bg-slate-900/90 rounded-xl border border-slate-800 p-4 shadow-xl flex flex-col gap-3">
                <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                    <span class="font-bold text-xs text-cyan-400 flex items-center gap-1.5">
                        <i data-lucide="music" class="w-4 h-4"></i> LOCAL MEDIA PLAYER
                    </span>
                    <span id="playerStatus" class="text-[10px] text-slate-400 font-mono">Stopped</span>
                </div>

                <!-- Dropzone / File Loader -->
                <label id="fileDropzone" class="border-2 border-dashed border-slate-700 hover:border-cyan-500/60 rounded-xl p-4 flex flex-col items-center justify-center gap-2 cursor-pointer bg-slate-950/40 hover:bg-slate-900 transition-all">
                    <i data-lucide="upload-cloud" class="w-6 h-6 text-slate-400"></i>
                    <span class="text-xs text-slate-300 font-medium text-center">Drag & Drop Audio Files or Click to Browse</span>
                    <span class="text-[10px] text-slate-500">Supports MP3, WAV, FLAC, OGG, AAC</span>
                    <input type="file" id="audioFileInput" accept="audio/*" class="hidden">
                </label>

                <!-- Track Info display -->
                <div class="bg-slate-950 rounded-lg p-3 border border-slate-800 flex flex-col gap-1">
                    <div id="trackTitle" class="text-xs font-bold text-slate-200 truncate">No File Selected</div>
                    <div id="trackMeta" class="text-[10px] text-slate-500 flex justify-between font-mono">
                        <span>Format: Standard Audio</span>
                        <span id="trackTime">00:00 / 00:00</span>
                    </div>
                    <!-- Audio Progress Bar -->
                    <input type="range" id="audioProgress" min="0" max="100" value="0" class="w-full mt-2" disabled>
                </div>

                <!-- Transport Buttons -->
                <div class="flex items-center justify-center gap-3">
                    <button id="btnPrev" class="p-2 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-lg transition-all"><i data-lucide="skip-back" class="w-4 h-4"></i></button>
                    <button id="btnPlayPause" class="p-3 bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold rounded-full transition-all glow-cyan"><i data-lucide="play" class="w-5 h-5 fill-current"></i></button>
                    <button id="btnStop" class="p-2 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-lg transition-all"><i data-lucide="square" class="w-4 h-4"></i></button>
                </div>
            </div>

            <!-- HARDWARE HARDWARE STYLE MASTER VOLUME & STEREO VU METER -->
            <div class="bg-slate-900/90 rounded-xl border border-slate-800 p-4 shadow-xl flex flex-col gap-4 flex-1">
                <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                    <span class="font-bold text-xs text-cyan-400 flex items-center gap-1.5">
                        <i data-lucide="volume-2" class="w-4 h-4"></i> MASTER GAIN & STEREO PEAK METER
                    </span>
                    <span id="lblMasterGain" class="text-xs font-mono font-bold text-cyan-400">0.0 dB</span>
                </div>

                <div class="flex gap-6 items-center flex-1 justify-center py-2">
                    
                    <!-- STEREO VU METERS (LEFT & RIGHT) -->
                    <div class="flex gap-3 h-48 bg-slate-950 p-2.5 rounded-lg border border-slate-800 relative">
                        <!-- Meter L -->
                        <div class="flex flex-col items-center gap-1">
                            <div class="w-4 h-36 bg-slate-900 rounded overflow-hidden flex flex-col justify-end p-0.5 border border-slate-800 relative">
                                <div id="meterL" class="w-full bg-gradient-to-t from-emerald-500 via-yellow-400 to-rose-500 rounded-sm transition-all duration-75" style="height: 0%;"></div>
                            </div>
                            <span class="text-[10px] font-mono font-bold text-slate-400">L</span>
                        </div>

                        <!-- Meter R -->
                        <div class="flex flex-col items-center gap-1">
                            <div class="w-4 h-36 bg-slate-900 rounded overflow-hidden flex flex-col justify-end p-0.5 border border-slate-800 relative">
                                <div id="meterR" class="w-full bg-gradient-to-t from-emerald-500 via-yellow-400 to-rose-500 rounded-sm transition-all duration-75" style="height: 0%;"></div>
                            </div>
                            <span class="text-[10px] font-mono font-bold text-slate-400">R</span>
                        </div>

                        <!-- dB Markings scale -->
                        <div class="flex flex-col justify-between text-[9px] font-mono text-slate-500 h-36 py-0.5 select-none">
                            <span>0</span>
                            <span>-6</span>
                            <span>-12</span>
                            <span>-24</span>
                            <span>-48</span>
                        </div>
                    </div>

                    <!-- MASTER VOLUME VERTICAL SLIDER -->
                    <div class="flex flex-col items-center gap-2 h-48">
                        <div class="h-36 flex items-center">
                            <input type="range" id="masterGain" min="-60" max="12" step="0.5" value="0" class="h-36 -rotate-90 origin-center cursor-pointer" style="width: 144px;">
                        </div>
                        <span class="text-[10px] font-mono text-slate-400 font-semibold">FADER</span>
                    </div>

                </div>
            </div>

        </aside>

    </div>

    <!-- AUDIO BACKEND & APPLICATION ENGINE SCRIPT -->
    <script>
        /**
         * AUDIO MATRIX DSP PRO ENGINE
         * Complete WebAudio API architecture with 6-band Parametric EQ, 
         * Compressor, Limiter, Delay, Real-time Analyser (RTA) Canvas & Local Media/Stream Player.
         */

        // Application State Configuration
        const STATE = {
            audioCtx: null,
            audioElement: new Audio(),
            sourceNode: null,
            noiseSource: null,
            isPowerOn: false,
            activeTab: 'tab-eq',
            bands: [
                { id: 0, type: 'highpass', freq: 40, gain: 0, q: 0.7, enabled: true, color: '#22d3ee' },
                { id: 1, type: 'lowshelf', freq: 120, gain: 0, q: 1.0, enabled: true, color: '#fbbf24' },
                { id: 2, type: 'peaking', freq: 500, gain: 0, q: 1.4, enabled: true, color: '#34d399' },
                { id: 3, type: 'peaking', freq: 2500, gain: 0, q: 1.4, enabled: true, color: '#c084fc' },
                { id: 4, type: 'highshelf', freq: 8000, gain: 0, q: 1.0, enabled: true, color: '#fb7185' },
                { id: 5, type: 'lowpass', freq: 18000, gain: 0, q: 0.7, enabled: true, color: '#f472b6' }
            ],
            masterGainVal: 0,
            isInvertedPhase: false,
            isRtaEnabled: true,
            activeNodeDrag: null
        };

        // WebAudio DSP Nodes references
        let dspNodes = {
            input: null,
            phaseNode: null,
            eqFilters: [],
            compressor: null,
            delayNode: null,
            limiter: null,
            masterGain: null,
            analyserL: null,
            analyserR: null,
            splitter: null
        };

        // Canvas & Visualizer DOM references
        let canvas, ctx;

        // --- PRESETS DEFINITIONS ---
        const EQ_PRESETS = {
            flat: [
                { type: 'highpass', freq: 40, gain: 0, q: 0.7 },
                { type: 'lowshelf', freq: 120, gain: 0, q: 1.0 },
                { type: 'peaking', freq: 500, gain: 0, q: 1.4 },
                { type: 'peaking', freq: 2500, gain: 0, q: 1.4 },
                { type: 'highshelf', freq: 8000, gain: 0, q: 1.0 },
                { type: 'lowpass', freq: 18000, gain: 0, q: 0.7 }
            ],
            bass: [
                { type: 'highpass', freq: 30, gain: 0, q: 0.7 },
                { type: 'lowshelf', freq: 100, gain: 7.5, q: 1.2 },
                { type: 'peaking', freq: 250, gain: 3.0, q: 1.5 },
                { type: 'peaking', freq: 2500, gain: -1.5, q: 1.4 },
                { type: 'highshelf', freq: 8000, gain: 0, q: 1.0 },
                { type: 'lowpass', freq: 19000, gain: 0, q: 0.7 }
            ],
            vocal: [
                { type: 'highpass', freq: 80, gain: 0, q: 0.7 },
                { type: 'lowshelf', freq: 150, gain: -3.0, q: 1.0 },
                { type: 'peaking', freq: 1200, gain: 3.5, q: 2.0 },
                { type: 'peaking', freq: 3500, gain: 4.5, q: 1.8 },
                { type: 'highshelf', freq: 10000, gain: 2.0, q: 1.0 },
                { type: 'lowpass', freq: 17000, gain: 0, q: 0.7 }
            ],
            vshape: [
                { type: 'highpass', freq: 35, gain: 0, q: 0.7 },
                { type: 'lowshelf', freq: 90, gain: 6.0, q: 1.0 },
                { type: 'peaking', freq: 1000, gain: -4.5, q: 1.2 },
                { type: 'peaking', freq: 3000, gain: -2.0, q: 1.4 },
                { type: 'highshelf', freq: 9000, gain: 6.5, q: 1.0 },
                { type: 'lowpass', freq: 20000, gain: 0, q: 0.7 }
            ],
            acoustic: [
                { type: 'highpass', freq: 50, gain: 0, q: 0.7 },
                { type: 'lowshelf', freq: 140, gain: 2.5, q: 1.0 },
                { type: 'peaking', freq: 600, gain: -2.0, q: 1.5 },
                { type: 'peaking', freq: 2200, gain: 2.0, q: 1.4 },
                { type: 'highshelf', freq: 7500, gain: 3.5, q: 1.0 },
                { type: 'lowpass', freq: 18000, gain: 0, q: 0.7 }
            ]
        };

        // --- INITIALIZATION ON WINDOW LOAD ---
        window.onload = function() {
            lucide.createIcons();
            initCanvas();
            setupEventListeners();
            setupTabNavigation();
            
            // Render initial canvas loop
            requestAnimationFrame(drawGraph);
        };

        // Initialize Audio Context & Audio Graph Pipeline
        function initAudioContext() {
            if (STATE.audioCtx) return;

            const AudioContext = window.AudioContext || window.webkitAudioContext;
            STATE.audioCtx = new AudioContext();

            // 1. Create Media Element Source
            STATE.audioElement.crossOrigin = "anonymous";
            dspNodes.input = STATE.audioCtx.createMediaElementSource(STATE.audioElement);

            // 2. Phase Inverter Node
            dspNodes.phaseNode = STATE.audioCtx.createGain();
            dspNodes.phaseNode.gain.value = 1.0;

            // 3. Create 6 BiquadFilters for EQ
            dspNodes.eqFilters = STATE.bands.map(b => {
                const filter = STATE.audioCtx.createBiquadFilter();
                filter.type = b.type;
                filter.frequency.value = b.freq;
                filter.gain.value = b.gain;
                filter.Q.value = b.q;
                return filter;
            });

            // 4. Compressor Node
            dspNodes.compressor = STATE.audioCtx.createDynamicsCompressor();
            dspNodes.compressor.threshold.value = -24;
            dspNodes.compressor.ratio.value = 4;
            dspNodes.compressor.attack.value = 0.01;
            dspNodes.compressor.release.value = 0.25;
            dspNodes.compressor.knee.value = 30;

            // 5. Delay Alignment Node
            dspNodes.delayNode = STATE.audioCtx.createDelay(1.0); // max 1 second
            dspNodes.delayNode.delayTime.value = 0;

            // 6. Safety Peak Limiter
            dspNodes.limiter = STATE.audioCtx.createDynamicsCompressor();
            dspNodes.limiter.threshold.value = -0.1;
            dspNodes.limiter.ratio.value = 20;
            dspNodes.limiter.attack.value = 0.001;
            dspNodes.limiter.release.value = 0.05;

            // 7. Master Gain Node
            dspNodes.masterGain = STATE.audioCtx.createGain();
            dspNodes.masterGain.gain.value = 1.0;

            // 8. RTA Analysers & Stereo Splitter
            dspNodes.splitter = STATE.audioCtx.createChannelSplitter(2);
            dspNodes.analyserL = STATE.audioCtx.createAnalyser();
            dspNodes.analyserR = STATE.audioCtx.createAnalyser();
            dspNodes.analyserL.fftSize = 2048;
            dspNodes.analyserR.fftSize = 2048;
            dspNodes.analyserL.smoothingTimeConstant = 0.8;
            dspNodes.analyserR.smoothingTimeConstant = 0.8;

            // --- CONNECT GRAPH PIPELINE ---
            let currentNode = dspNodes.input;

            currentNode.connect(dspNodes.phaseNode);
            currentNode = dspNodes.phaseNode;

            dspNodes.eqFilters.forEach(filter => {
                currentNode.connect(filter);
                currentNode = filter;
            });

            currentNode.connect(dspNodes.compressor);
            dspNodes.compressor.connect(dspNodes.delayNode);
            dspNodes.delayNode.connect(dspNodes.limiter);
            dspNodes.limiter.connect(dspNodes.masterGain);

            // Connect to Master Destination Output
            dspNodes.masterGain.connect(STATE.audioCtx.destination);

            // Connect to Meter Analysers
            dspNodes.masterGain.connect(dspNodes.splitter);
            dspNodes.splitter.connect(dspNodes.analyserL, 0);
            dspNodes.splitter.connect(dspNodes.analyserR, 1);

            STATE.isPowerOn = true;
            updatePowerUI();
            startMeterLoop();
        }

        // Toggle Audio Power Engine State
        function togglePower() {
            if (!STATE.audioCtx) {
                initAudioContext();
                return;
            }

            if (STATE.audioCtx.state === 'suspended') {
                STATE.audioCtx.resume();
                STATE.isPowerOn = true;
            } else if (STATE.audioCtx.state === 'running') {
                STATE.audioCtx.suspend();
                STATE.isPowerOn = false;
            }
            updatePowerUI();
        }

        function updatePowerUI() {
            const btn = document.getElementById('btnPower');
            const text = document.getElementById('powerText');
            if (STATE.isPowerOn && STATE.audioCtx && STATE.audioCtx.state === 'running') {
                btn.className = "px-4 py-2 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/50 text-emerald-400 font-semibold text-xs tracking-wider flex items-center gap-2 transition-all glow-cyan";
                text.textContent = "ENGINE ONLINE";
            } else {
                btn.className = "px-4 py-2 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/50 text-rose-400 font-semibold text-xs tracking-wider flex items-center gap-2 transition-all";
                text.textContent = "ENGINE OFFLINE";
            }
        }

        // Initialize Canvas Element & Handle DPI Resizing
        function initCanvas() {
            canvas = document.getElementById('eqCanvas');
            ctx = canvas.getContext('2d');
            resizeCanvas();
            window.addEventListener('resize', resizeCanvas);
        }

        function resizeCanvas() {
            const rect = canvas.parentElement.getBoundingClientRect();
            canvas.width = rect.width * window.devicePixelRatio;
            canvas.height = rect.height * window.devicePixelRatio;
            ctx.scale(window.devicePixelRatio, window.devicePixelRatio);
        }

        // Helper conversion functions: Logarithmic Frequency <-> Pixel X Coordinate
        function freqToX(freq, width) {
            const minF = Math.log10(20);
            const maxF = Math.log10(20000);
            return ((Math.log10(freq) - minF) / (maxF - minF)) * width;
        }

        function xToFreq(x, width) {
            const minF = Math.log10(20);
            const maxF = Math.log10(20000);
            return Math.pow(10, minF + (x / width) * (maxF - minF));
        }

        // Helper conversion: dB Gain <-> Pixel Y Coordinate
        function dbToY(db, height) {
            const minDb = -24;
            const maxDb = 24;
            return height - ((db - minDb) / (maxDb - minDb)) * height;
        }

        function yToDb(y, height) {
            const minDb = -24;
            const maxDb = 24;
            return minDb + ((height - y) / height) * (maxDb - minDb);
        }

        // Main Rendering Loop for EQ Frequency Response & Spectrum RTA
        function drawGraph() {
            const rect = canvas.parentElement.getBoundingClientRect();
            const width = rect.width;
            const height = rect.height;

            ctx.clearRect(0, 0, width, height);

            // 1. Draw Grid Lines & Freq/dB Labels
            ctx.lineWidth = 1;
            ctx.strokeStyle = '#1e293b';
            ctx.fillStyle = '#64748b';
            ctx.font = '10px monospace';

            // Horizontal dB Lines
            const dbGrid = [-18, -12, -6, 0, 6, 12, 18];
            dbGrid.forEach(db => {
                const y = dbToY(db, height);
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(width, y);
                ctx.strokeStyle = db === 0 ? '#334155' : '#1e293b';
                ctx.stroke();
                ctx.fillText(`${db > 0 ? '+' : ''}${db}dB`, 8, y - 3);
            });

            // Vertical Logarithmic Freq Lines
            const freqGrid = [20, 50, 100, 200, 500, 1000, 2000, 5000, 10000, 20000];
            freqGrid.forEach(f => {
                const x = freqToX(f, width);
                ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, height);
                ctx.strokeStyle = '#1e293b';
                ctx.stroke();

                let lbl = f >= 1000 ? `${f / 1000}k` : f;
                ctx.fillText(`${lbl}Hz`, x + 2, height - 8);
            });

            // 2. Draw Real-Time Spectrum Analyzer (RTA) Overlay if enabled
            if (STATE.isRtaEnabled && STATE.audioCtx && dspNodes.analyserL && STATE.isPowerOn) {
                const bufferLength = dspNodes.analyserL.frequencyBinCount;
                const dataArray = new Uint8Array(bufferLength);
                dspNodes.analyserL.getByteFrequencyData(dataArray);

                ctx.fillStyle = 'rgba(6, 182, 212, 0.15)';
                ctx.beginPath();
                ctx.moveTo(0, height);

                for (let i = 0; i < width; i += 2) {
                    const freq = xToFreq(i, width);
                    const nyquist = STATE.audioCtx.sampleRate / 2;
                    const index = Math.floor((freq / nyquist) * bufferLength);
                    const value = dataArray[index] || 0;
                    
                    const barHeight = (value / 255) * height * 0.85;
                    const y = height - barHeight;

                    ctx.lineTo(i, y);
                }

                ctx.lineTo(width, height);
                ctx.closePath();
                ctx.fill();
            }

            // 3. Compute Composite EQ Frequency Response
            const numPoints = width;
            const frequencyHz = new Float32Array(numPoints);

            for (let i = 0; i < numPoints; i++) {
                frequencyHz[i] = xToFreq(i, width);
            }

            const totalMagDb = new Float32Array(numPoints).fill(0);

            if (STATE.audioCtx && dspNodes.eqFilters.length === 6) {
                STATE.bands.forEach((b, idx) => {
                    if (!b.enabled) return;
                    const tempMag = new Float32Array(numPoints);
                    const tempPhase = new Float32Array(numPoints);
                    dspNodes.eqFilters[idx].getFrequencyResponse(frequencyHz, tempMag, tempPhase);

                    for (let i = 0; i < numPoints; i++) {
                        totalMagDb[i] += 20 * Math.log10(tempMag[i]);
                    }
                });
            }

            // Draw Combined EQ Curve Line
            ctx.beginPath();
            ctx.lineWidth = 3;
            ctx.strokeStyle = '#06b6d4';

            for (let i = 0; i < numPoints; i++) {
                const y = dbToY(totalMagDb[i], height);
                if (i === 0) ctx.moveTo(i, y);
                else ctx.lineTo(i, y);
            }
            ctx.stroke();

            // Gradient Fill under EQ Curve
            const grad = ctx.createLinearGradient(0, 0, 0, height);
            grad.addColorStop(0, 'rgba(6, 182, 212, 0.25)');
            grad.addColorStop(1, 'rgba(6, 182, 212, 0.0)');
            ctx.lineTo(width, height);
            ctx.lineTo(0, height);
            ctx.fillStyle = grad;
            ctx.fill();

            // 4. Draw Interactive Draggable Band Nodes
            STATE.bands.forEach((band, idx) => {
                const nx = freqToX(band.freq, width);
                const ny = dbToY(band.gain, height);

                ctx.beginPath();
                ctx.arc(nx, ny, 10, 0, Math.PI * 2);
                ctx.fillStyle = band.enabled ? band.color : '#475569';
                ctx.shadowColor = band.color;
                ctx.shadowBlur = band.enabled ? 12 : 0;
                ctx.fill();
                ctx.shadowBlur = 0;

                ctx.beginPath();
                ctx.arc(nx, ny, 4, 0, Math.PI * 2);
                ctx.fillStyle = '#0f172a';
                ctx.fill();

                ctx.fillStyle = '#ffffff';
                ctx.font = 'bold 9px sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText(`B${idx + 1}`, nx, ny - 14);
            });

            requestAnimationFrame(drawGraph);
        }

        // Dynamic Event Handler setup (Canvas Dragging & EQ Knobs)
        function setupEventListeners() {
            // Master Controls
            document.getElementById('btnPower').addEventListener('click', togglePower);
            document.getElementById('presetSelect').addEventListener('change', (e) => loadPreset(e.target.value));
            document.getElementById('btnSavePreset').addEventListener('click', exportPresetJSON);
            document.getElementById('presetInput').addEventListener('change', importPresetJSON);

            // EQ Phase & RTA Toggles
            document.getElementById('chkRTA').addEventListener('change', (e) => STATE.isRtaEnabled = e.target.checked);
            document.getElementById('chkPhase').addEventListener('change', (e) => {
                STATE.isInvertedPhase = e.target.checked;
                if (dspNodes.phaseNode) {
                    dspNodes.phaseNode.gain.value = STATE.isInvertedPhase ? -1.0 : 1.0;
                }
            });

            // Master Volume Fader
            const masterGainSlider = document.getElementById('masterGain');
            masterGainSlider.addEventListener('input', (e) => {
                STATE.masterGainVal = parseFloat(e.target.value);
                document.getElementById('lblMasterGain').textContent = `${STATE.masterGainVal > 0 ? '+' : ''}${STATE.masterGainVal.toFixed(1)} dB`;
                if (dspNodes.masterGain) {
                    dspNodes.masterGain.gain.value = Math.pow(10, STATE.masterGainVal / 20);
                }
            });

            // Bind EQ Band Controls (Cards)
            document.querySelectorAll('.band-card').forEach((card) => {
                const idx = parseInt(card.getAttribute('data-band'));
                const band = STATE.bands[idx];

                const typeSelect = card.querySelector('.band-type');
                const freqSlider = card.querySelector('.band-freq');
                const freqNum = card.querySelector('.band-freq-num');
                const gainSlider = card.querySelector('.band-gain');
                const gainNum = card.querySelector('.band-gain-num');
                const qSlider = card.querySelector('.band-q');
                const qNum = card.querySelector('.band-q-num');
                const toggleBtn = card.querySelector('.band-toggle');

                typeSelect.addEventListener('change', (e) => {
                    band.type = e.target.value;
                    card.querySelector('.band-type-lbl').textContent = e.target.options[e.target.selectedIndex].text;
                    updateAudioFilter(idx);
                });

                // Frequency Slider & Number sync
                freqSlider.addEventListener('input', (e) => {
                    band.freq = parseFloat(e.target.value);
                    freqNum.value = Math.round(band.freq);
                    updateAudioFilter(idx);
                });

                freqNum.addEventListener('input', (e) => {
                    let val = parseFloat(e.target.value);
                    if (!isNaN(val)) {
                        band.freq = Math.max(20, Math.min(20000, val));
                        freqSlider.value = band.freq;
                        updateAudioFilter(idx);
                    }
                });

                // Gain Slider & Number sync
                gainSlider.addEventListener('input', (e) => {
                    band.gain = parseFloat(e.target.value);
                    gainNum.value = band.gain.toFixed(1);
                    updateAudioFilter(idx);
                });

                gainNum.addEventListener('input', (e) => {
                    let val = parseFloat(e.target.value);
                    if (!isNaN(val)) {
                        band.gain = Math.max(-24, Math.min(24, val));
                        gainSlider.value = band.gain;
                        updateAudioFilter(idx);
                    }
                });

                // Q Factor Slider & Number sync
                qSlider.addEventListener('input', (e) => {
                    band.q = parseFloat(e.target.value);
                    qNum.value = band.q.toFixed(1);
                    updateAudioFilter(idx);
                });

                qNum.addEventListener('input', (e) => {
                    let val = parseFloat(e.target.value);
                    if (!isNaN(val)) {
                        band.q = Math.max(0.1, Math.min(18, val));
                        qSlider.value = band.q;
                        updateAudioFilter(idx);
                    }
                });

                toggleBtn.addEventListener('click', () => {
                    band.enabled = !band.enabled;
                    toggleBtn.textContent = band.enabled ? 'ON' : 'BYPASS';
                    toggleBtn.className = band.enabled 
                        ? 'band-toggle text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold border border-cyan-500/30'
                        : 'band-toggle text-[10px] px-1.5 py-0.5 rounded bg-slate-800 text-slate-500 font-semibold border border-slate-700';
                    updateAudioFilter(idx);
                });
            });

            // DSP Compressor Listeners
            setupCompressorControls();

            // System Delay Alignment Listener with Manual Entry Sync
            const sysDelaySlider = document.getElementById('sysDelay');
            const sysDelayNum = document.getElementById('sysDelayNum');
            const lblDelayCm = document.getElementById('lblDelayCm');

            function updateDelay(ms) {
                ms = Math.max(0, Math.min(100, ms));
                const cm = (ms * 0.343 * 100).toFixed(1);
                sysDelaySlider.value = ms;
                sysDelayNum.value = ms.toFixed(1);
                lblDelayCm.textContent = `Distance: ${cm} cm`;
                if (dspNodes.delayNode) dspNodes.delayNode.delayTime.value = ms / 1000;
            }

            sysDelaySlider.addEventListener('input', (e) => {
                updateDelay(parseFloat(e.target.value));
            });

            sysDelayNum.addEventListener('input', (e) => {
                let val = parseFloat(e.target.value);
                if (!isNaN(val)) {
                    updateDelay(val);
                }
            });

            // Interactive Canvas Node Dragging
            setupCanvasInteraction();

            // Local Media Player & Stream Source Controls
            setupAudioPlayer();
            setupNoiseGenerator();
            setupStreamPlayer();
            setupSoundCloudBrowser();
        }

        // Synchronize state changes to WebAudio BiquadFilters
        function updateAudioFilter(idx) {
            if (!dspNodes.eqFilters[idx]) return;
            const filter = dspNodes.eqFilters[idx];
            const b = STATE.bands[idx];

            filter.type = b.type;
            filter.frequency.value = b.freq;
            filter.gain.value = b.enabled ? b.gain : 0;
            filter.Q.value = b.q;
        }

        // Sync UI inputs when presets are selected or dragged
        function syncUIFromState() {
            STATE.bands.forEach((b, idx) => {
                const card = document.querySelector(`.band-card[data-band="${idx}"]`);
                if (!card) return;

                card.querySelector('.band-type').value = b.type;
                card.querySelector('.band-type-lbl').textContent = b.type.toUpperCase();
                card.querySelector('.band-freq').value = b.freq;
                card.querySelector('.band-freq-num').value = Math.round(b.freq);
                card.querySelector('.band-gain').value = b.gain;
                card.querySelector('.band-gain-num').value = b.gain.toFixed(1);
                card.querySelector('.band-q').value = b.q;
                card.querySelector('.band-q-num').value = b.q.toFixed(1);

                updateAudioFilter(idx);
            });
        }

        // Compressor Controls Hookup
        function setupCompressorControls() {
            const compThresh = document.getElementById('compThreshold');
            const compRatio = document.getElementById('compRatio');
            const compAttack = document.getElementById('compAttack');
            const compRelease = document.getElementById('compRelease');
            const compKnee = document.getElementById('compKnee');

            compThresh.addEventListener('input', (e) => {
                const v = parseFloat(e.target.value);
                document.getElementById('lblCompThreshold').textContent = `${v} dB`;
                if (dspNodes.compressor) dspNodes.compressor.threshold.value = v;
            });

            compRatio.addEventListener('input', (e) => {
                const v = parseFloat(e.target.value);
                document.getElementById('lblCompRatio').textContent = `${v}:1`;
                if (dspNodes.compressor) dspNodes.compressor.ratio.value = v;
            });

            compAttack.addEventListener('input', (e) => {
                const v = parseFloat(e.target.value);
                document.getElementById('lblCompAttack').textContent = `${Math.round(v * 1000)} ms`;
                if (dspNodes.compressor) dspNodes.compressor.attack.value = v;
            });

            compRelease.addEventListener('input', (e) => {
                const v = parseFloat(e.target.value);
                document.getElementById('lblCompRelease').textContent = `${Math.round(v * 1000)} ms`;
                if (dspNodes.compressor) dspNodes.compressor.release.value = v;
            });

            compKnee.addEventListener('input', (e) => {
                const v = parseFloat(e.target.value);
                document.getElementById('lblCompKnee').textContent = `${v} dB`;
                if (dspNodes.compressor) dspNodes.compressor.knee.value = v;
            });
        }

        // Interactive Canvas Node Dragging Mechanics
        function setupCanvasInteraction() {
            const tooltip = document.getElementById('nodeTooltip');
            const readout = document.getElementById('canvasHoverReadout');

            function getMousePos(evt) {
                const rect = canvas.getBoundingClientRect();
                return {
                    x: evt.clientX - rect.left,
                    y: evt.clientY - rect.top
                };
            }

            canvas.addEventListener('mousedown', (e) => {
                const pos = getMousePos(e);
                const width = canvas.parentElement.getBoundingClientRect().width;
                const height = canvas.parentElement.getBoundingClientRect().height;

                STATE.bands.forEach((band, idx) => {
                    const nx = freqToX(band.freq, width);
                    const ny = dbToY(band.gain, height);
                    const dist = Math.hypot(pos.x - nx, pos.y - ny);

                    if (dist < 18) {
                        STATE.activeNodeDrag = idx;
                    }
                });
            });

            canvas.addEventListener('mousemove', (e) => {
                const pos = getMousePos(e);
                const width = canvas.parentElement.getBoundingClientRect().width;
                const height = canvas.parentElement.getBoundingClientRect().height;

                const hoverFreq = Math.round(xToFreq(pos.x, width));
                const hoverDb = yToDb(pos.y, height).toFixed(1);
                readout.textContent = `Freq: ${hoverFreq} Hz | Gain: ${hoverDb > 0 ? '+' : ''}${hoverDb} dB`;

                if (STATE.activeNodeDrag !== null) {
                    const idx = STATE.activeNodeDrag;
                    const band = STATE.bands[idx];

                    let newFreq = Math.max(20, Math.min(20000, xToFreq(pos.x, width)));
                    let newGain = Math.max(-24, Math.min(24, yToDb(pos.y, height)));

                    band.freq = newFreq;
                    band.gain = newGain;

                    tooltip.style.left = `${pos.x + 10}px`;
                    tooltip.style.top = `${pos.y - 30}px`;
                    tooltip.classList.remove('hidden');
                    tooltip.textContent = `B${idx + 1} (${band.type}): ${Math.round(band.freq)}Hz | ${band.gain.toFixed(1)}dB`;

                    syncUIFromState();
                }
            });

            window.addEventListener('mouseup', () => {
                STATE.activeNodeDrag = null;
                tooltip.classList.add('hidden');
            });
        }

        // Local Media Player & Web Audio Streamer Controls
        function setupAudioPlayer() {
            const fileInput = document.getElementById('audioFileInput');
            const playBtn = document.getElementById('btnPlayPause');
            const stopBtn = document.getElementById('btnStop');
            const progress = document.getElementById('audioProgress');
            const trackTitle = document.getElementById('trackTitle');
            const trackTime = document.getElementById('trackTime');
            const statusLbl = document.getElementById('playerStatus');

            fileInput.addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file) {
                    initAudioContext();
                    const url = URL.createObjectURL(file);
                    STATE.audioElement.src = url;
                    trackTitle.textContent = file.name;
                    statusLbl.textContent = "Loaded";
                    progress.disabled = false;
                    STATE.audioElement.play();
                    statusLbl.textContent = "Playing";
                    updatePlayBtnIcon(true);
                }
            });

            playBtn.addEventListener('click', () => {
                initAudioContext();
                if (STATE.audioElement.src) {
                    if (STATE.audioElement.paused) {
                        STATE.audioElement.play();
                        statusLbl.textContent = "Playing";
                        updatePlayBtnIcon(true);
                    } else {
                        STATE.audioElement.pause();
                        statusLbl.textContent = "Paused";
                        updatePlayBtnIcon(false);
                    }
                }
            });

            stopBtn.addEventListener('click', () => {
                if (STATE.audioElement.src) {
                    STATE.audioElement.pause();
                    STATE.audioElement.currentTime = 0;
                    statusLbl.textContent = "Stopped";
                    updatePlayBtnIcon(false);
                }
            });

            STATE.audioElement.addEventListener('timeupdate', () => {
                if (STATE.audioElement.duration) {
                    const pct = (STATE.audioElement.currentTime / STATE.audioElement.duration) * 100;
                    progress.value = pct;

                    const curM = Math.floor(STATE.audioElement.currentTime / 60);
                    const curS = Math.floor(STATE.audioElement.currentTime % 60).toString().padStart(2, '0');
                    const durM = Math.floor(STATE.audioElement.duration / 60);
                    const durS = Math.floor(STATE.audioElement.duration % 60).toString().padStart(2, '0');

                    trackTime.textContent = `${curM}:${curS} / ${durM}:${durS}`;
                }
            });

            progress.addEventListener('input', (e) => {
                if (STATE.audioElement.duration) {
                    STATE.audioElement.currentTime = (e.target.value / 100) * STATE.audioElement.duration;
                }
            });
        }

        // Direct Stream Player Setup
        function setupStreamPlayer() {
            const btnPlayStream = document.getElementById('btnPlayStream');
            const streamUrlInput = document.getElementById('streamUrlInput');
            const trackTitle = document.getElementById('trackTitle');
            const statusLbl = document.getElementById('playerStatus');

            btnPlayStream.addEventListener('click', () => {
                const url = streamUrlInput.value.trim();
                if (url) {
                    initAudioContext();
                    STATE.audioElement.src = url;
                    trackTitle.textContent = "Stream: " + url;
                    statusLbl.textContent = "Streaming";
                    STATE.audioElement.play();
                    updatePlayBtnIcon(true);
                }
            });
        }

        // SoundCloud Embedded Browser Controls
        function setupSoundCloudBrowser() {
            const scIframe = document.getElementById('scIframe');
            const scUrlInput = document.getElementById('scUrlInput');
            const btnLoadSc = document.getElementById('btnLoadSc');
            const btnScHome = document.getElementById('btnScHome');

            btnLoadSc.addEventListener('click', () => {
                let url = scUrlInput.value.trim();
                if (url) {
                    if (!url.startsWith('http://') && !url.startsWith('https://')) {
                        url = 'https://' + url;
                    }
                    scIframe.src = url;
                }
            });

            btnScHome.addEventListener('click', () => {
                const defaultSc = "https://soundcloud.com/discover";
                scUrlInput.value = defaultSc;
                scIframe.src = defaultSc;
            });

            document.querySelectorAll('.quick-sc').forEach(btn => {
                btn.addEventListener('click', () => {
                    const url = btn.getAttribute('data-url');
                    scUrlInput.value = url;
                    scIframe.src = url;
                });
            });
        }

        function updatePlayBtnIcon(isPlaying) {
            const playBtn = document.getElementById('btnPlayPause');
            playBtn.innerHTML = isPlaying 
                ? '<i data-lucide="pause" class="w-5 h-5 fill-current"></i>' 
                : '<i data-lucide="play" class="w-5 h-5 fill-current"></i>';
            lucide.createIcons();
        }

        // Acoustic Calibration Noise Generator
        function setupNoiseGenerator() {
            const btnPink = document.getElementById('btnPinkNoise');
            const btnWhite = document.getElementById('btnWhiteNoise');
            const btnSine = document.getElementById('btnSineSweep');

            function stopNoise() {
                if (STATE.noiseSource) {
                    try { STATE.noiseSource.stop(); } catch(e){}
                    try { STATE.noiseSource.disconnect(); } catch(e){}
                    STATE.noiseSource = null;
                }
            }

            btnWhite.addEventListener('click', () => {
                initAudioContext();
                stopNoise();

                const bufferSize = STATE.audioCtx.sampleRate * 2;
                const buffer = STATE.audioCtx.createBuffer(1, bufferSize, STATE.audioCtx.sampleRate);
                const output = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    output[i] = Math.random() * 2 - 1;
                }

                STATE.noiseSource = STATE.audioCtx.createBufferSource();
                STATE.noiseSource.buffer = buffer;
                STATE.noiseSource.loop = true;
                STATE.noiseSource.connect(dspNodes.phaseNode);
                STATE.noiseSource.start();
            });

            btnPink.addEventListener('click', () => {
                initAudioContext();
                stopNoise();

                const bufferSize = STATE.audioCtx.sampleRate * 2;
                const buffer = STATE.audioCtx.createBuffer(1, bufferSize, STATE.audioCtx.sampleRate);
                const output = buffer.getChannelData(0);
                let b0 = 0, b1 = 0, b2 = 0, b3 = 0, b4 = 0, b5 = 0, b6 = 0;

                for (let i = 0; i < bufferSize; i++) {
                    const white = Math.random() * 2 - 1;
                    b0 = 0.99886 * b0 + white * 0.0555179;
                    b1 = 0.99332 * b1 + white * 0.0750759;
                    b2 = 0.96900 * b2 + white * 0.1538520;
                    b3 = 0.86650 * b3 + white * 0.3104856;
                    b4 = 0.55000 * b4 + white * 0.5329522;
                    b5 = -0.7616 * b5 - white * 0.0168980;
                    output[i] = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362;
                    output[i] *= 0.11;
                    b6 = white * 0.115926;
                }

                STATE.noiseSource = STATE.audioCtx.createBufferSource();
                STATE.noiseSource.buffer = buffer;
                STATE.noiseSource.loop = true;
                STATE.noiseSource.connect(dspNodes.phaseNode);
                STATE.noiseSource.start();
            });

            btnSine.addEventListener('click', () => {
                initAudioContext();
                stopNoise();

                const osc = STATE.audioCtx.createOscillator();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(1000, STATE.audioCtx.currentTime);
                osc.connect(dspNodes.phaseNode);
                osc.start();
                STATE.noiseSource = osc;
            });
        }

        // Peak / RMS Stereo VU Meter Loop
        function startMeterLoop() {
            const meterL = document.getElementById('meterL');
            const meterR = document.getElementById('meterR');

            function updateMeters() {
                if (dspNodes.analyserL && dspNodes.analyserR && STATE.isPowerOn) {
                    const arrayL = new Uint8Array(dspNodes.analyserL.frequencyBinCount);
                    const arrayR = new Uint8Array(dspNodes.analyserR.frequencyBinCount);
                    dspNodes.analyserL.getByteTimeDomainData(arrayL);
                    dspNodes.analyserR.getByteTimeDomainData(arrayR);

                    let sumL = 0, sumR = 0;
                    for (let i = 0; i < arrayL.length; i++) {
                        const valL = (arrayL[i] - 128) / 128;
                        const valR = (arrayR[i] - 128) / 128;
                        sumL += valL * valL;
                        sumR += valR * valR;
                    }

                    const rmsL = Math.sqrt(sumL / arrayL.length);
                    const rmsR = Math.sqrt(sumR / arrayR.length);

                    meterL.style.height = `${Math.min(100, rmsL * 300)}%`;
                    meterR.style.height = `${Math.min(100, rmsR * 300)}%`;
                } else {
                    meterL.style.height = '0%';
                    meterR.style.height = '0%';
                }

                requestAnimationFrame(updateMeters);
            }

            updateMeters();
        }

        // Navigation Tab Switching logic
        function setupTabNavigation() {
            const btns = document.querySelectorAll('.tab-btn');
            btns.forEach(btn => {
                btn.addEventListener('click', () => {
                    const tabId = btn.getAttribute('data-tab');

                    btns.forEach(b => {
                        b.className = "tab-btn px-4 py-3 font-semibold text-xs border-b-2 border-transparent text-slate-400 hover:text-slate-200 flex items-center gap-2 whitespace-nowrap transition-all";
                    });

                    btn.className = "tab-btn px-4 py-3 font-semibold text-xs border-b-2 border-cyan-400 text-cyan-400 flex items-center gap-2 whitespace-nowrap transition-all";

                    document.querySelectorAll('.tab-content').forEach(content => {
                        content.classList.add('hidden');
                        content.classList.remove('block');
                    });

                    document.getElementById(tabId).classList.remove('hidden');
                    document.getElementById(tabId).classList.add('block');
                });
            });
        }

        // Load Preset Profile
        function loadPreset(name) {
            if (EQ_PRESETS[name]) {
                const presetBands = EQ_PRESETS[name];
                presetBands.forEach((preset, idx) => {
                    STATE.bands[idx].type = preset.type;
                    STATE.bands[idx].freq = preset.freq;
                    STATE.bands[idx].gain = preset.gain;
                    STATE.bands[idx].q = preset.q;
                });
                syncUIFromState();
            }
        }

        // Export Preset JSON File
        function exportPresetJSON() {
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(STATE.bands, null, 2));
            const downloadAnchor = document.createElement('a');
            downloadAnchor.setAttribute("href", dataStr);
            downloadAnchor.setAttribute("download", "dsp_eq_preset.json");
            document.body.appendChild(downloadAnchor);
            downloadAnchor.click();
            downloadAnchor.remove();
        }

        // Import Preset JSON File
        function importPresetJSON(e) {
            const file = e.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(evt) {
                try {
                    const importedBands = JSON.parse(evt.target.result);
                    if (Array.isArray(importedBands) && importedBands.length === 6) {
                        importedBands.forEach((b, idx) => {
                            STATE.bands[idx].type = b.type;
                            STATE.bands[idx].freq = b.freq;
                            STATE.bands[idx].gain = b.gain;
                            STATE.bands[idx].q = b.q;
                        });
                        syncUIFromState();
                    }
                } catch(err) {
                    console.error("Invalid JSON preset file", err);
                }
            };
            reader.readAsText(file);
        }
    </script>
</body>
</html>