<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NFL ATS Draft • Against The Spread</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        slate: {
                            850: '#151e2e',
                            925: '#0b1120',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #0b1120;
            color: #f8fafc;
            -webkit-font-smoothing: antialiased;
        }
        /* Subtle glowing pulse for the On the Clock banner */
        @keyframes pulse-border {
            0%, 100% { box-shadow: 0 0 15px -3px var(--glow-color, rgba(16, 185, 129, 0.35)); }
            50% { box-shadow: 0 0 28px 0px var(--glow-color, rgba(16, 185, 129, 0.6)); }
        }
        .clock-glow {
            animation: pulse-border 2.5s infinite ease-in-out;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0f172a;
        }
        ::-webkit-scrollbar-thumb {
            background: #334155;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #475569;
        }
        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-emerald-500/30 selection:text-emerald-200">

    <!-- Toast Notification Container (No alert()) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Custom Confirmation Modal (No confirm()) -->
    <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-sm p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-md w-full p-6 shadow-2xl transform transition-all">
            <div class="flex items-center gap-3 mb-3">
                <div class="p-2.5 rounded-xl bg-rose-500/10 text-rose-400 border border-rose-500/20">
                    <i data-lucide="alert-triangle" class="w-5 h-5"></i>
                </div>
                <h3 id="confirm-title" class="text-lg font-bold text-white">Confirm Action</h3>
            </div>
            <p id="confirm-message" class="text-slate-400 text-sm mb-6 leading-relaxed">Are you sure you want to proceed?</p>
            <div class="flex items-center justify-end gap-3">
                <button id="confirm-cancel-btn" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
                    Cancel
                </button>
                <button id="confirm-ok-btn" class="px-4 py-2 rounded-xl text-sm font-semibold bg-rose-600 hover:bg-rose-500 text-white shadow-lg shadow-rose-900/30 transition">
                    Confirm
                </button>
            </div>
        </div>
    </div>

    <!-- Quick Paste / Bulk Import Modal -->
    <div id="bulk-import-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-sm p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-lg w-full p-6 shadow-2xl transform transition-all">
            <div class="flex items-center justify-between mb-3">
                <div class="flex items-center gap-3">
                    <div class="p-2.5 rounded-xl bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">
                        <i data-lucide="clipboard-paste" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="text-lg font-bold text-white leading-tight">Quick Paste / Bulk Import</h3>
                        <p class="text-xs text-slate-400">One matchup per line (replaces or appends to slate)</p>
                    </div>
                </div>
                <button onclick="closeBulkImportModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="mb-3">
                <textarea id="bulk-import-text" rows="7" placeholder="Packers +3.5 @ Bears -3.5&#10;Bills -3 @ Broncos +3&#10;Rams +3.5 @ Seahawks -3.5"
                    class="w-full bg-slate-950 border border-slate-700 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20 rounded-xl p-3.5 text-sm text-white placeholder-slate-500 outline-none transition font-mono"></textarea>
                <p class="text-[11px] text-slate-500 mt-1.5">Supports formats like <code class="text-slate-300">Bills -3 @ Broncos +3</code> or <code class="text-slate-300">Packers (+3.5) @ Bears (-3.5)</code>.</p>
            </div>
            <div class="flex items-center justify-between gap-3 pt-2">
                <label class="flex items-center gap-2 text-xs text-slate-300 cursor-pointer select-none">
                    <input type="checkbox" id="bulk-import-replace" checked class="rounded border-slate-700 bg-slate-950 text-emerald-500 focus:ring-emerald-500/30">
                    Replace current slate
                </label>
                <div class="flex items-center gap-2">
                    <button onclick="closeBulkImportModal()" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition">
                        Cancel
                    </button>
                    <button onclick="processBulkImport()" class="px-4 py-2 rounded-xl text-sm font-semibold bg-emerald-600 hover:bg-emerald-500 text-white shadow-lg shadow-emerald-900/30 transition flex items-center gap-1.5">
                        <i data-lucide="upload" class="w-4 h-4"></i>
                        Import Games
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Top Navigation Header -->
    <header class="sticky top-0 z-40 bg-slate-925/85 backdrop-blur-md border-b border-slate-800/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <!-- Brand -->
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center shadow-lg shadow-emerald-900/40 shrink-0">
                    <i data-lucide="trophy" class="w-5 h-5 text-white"></i>
                </div>
                <div>
                    <h1 class="text-base sm:text-lg font-black tracking-tight text-white leading-none flex items-center gap-2">
                        ATS <span class="text-emerald-400">DRAFT</span>
                        <span class="hidden sm:inline-block text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-slate-800 text-slate-400 border border-slate-700">NFL</span>
                    </h1>
                    <p class="text-[11px] text-slate-400 hidden sm:block mt-0.5">+1 Win • 0 Push • -1 Loss</p>
                </div>
            </div>

            <!-- Phase Navigation Pills -->
            <nav class="flex items-center bg-slate-900/90 p-1 rounded-xl border border-slate-800">
                <button onclick="switchPhase('setup')" id="nav-setup" class="phase-btn px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
                    <i data-lucide="settings-2" class="w-3.5 h-3.5"></i>
                    <span>Lobby</span>
                </button>
                <button onclick="switchPhase('draft')" id="nav-draft" class="phase-btn px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
                    <i data-lucide="layout-grid" class="w-3.5 h-3.5"></i>
                    <span>Draft</span>
                    <span id="nav-draft-badge" class="hidden text-[10px] px-1.5 py-0.2 rounded-full bg-slate-800 text-slate-300 tabular-nums">0</span>
                </button>
                <button onclick="switchPhase('scoring')" id="nav-scoring" class="phase-btn px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
                    <i data-lucide="bar-chart-3" class="w-3.5 h-3.5"></i>
                    <span>Scoring</span>
                </button>
            </nav>

            <!-- Quick Reset Action -->
            <div class="hidden md:flex items-center gap-2">
                <button onclick="confirmNewWeek()" class="px-3 py-1.5 rounded-lg text-xs font-semibold text-slate-400 hover:text-rose-400 hover:bg-rose-500/10 border border-transparent hover:border-rose-500/20 transition flex items-center gap-1.5">
                    <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                    New Week
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- ============================================== -->
        <!-- PHASE 1: LOBBY / SETUP                         -->
        <!-- ============================================== -->
        <section id="phase-setup" class="space-y-6">
            <!-- Hero Intro -->
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 pb-2 border-b border-slate-800/80">
                <div>
                    <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-white">Game Lobby & Setup</h2>
                    <p class="text-slate-400 text-sm mt-1">Configure your draft order, manage players, and verify this week's NFL spreads.</p>
                </div>
                <button onclick="startDraft()" class="w-full sm:w-auto px-6 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-950 font-extrabold text-sm shadow-lg shadow-emerald-900/30 transition transform active:scale-[0.98] flex items-center justify-center gap-2">
                    <i data-lucide="play" class="w-4 h-4 fill-slate-950"></i>
                    <span>Start Draft Board</span>
                </button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Left Column: Players & Rules -->
                <div class="lg:col-span-5 space-y-6">
                    <!-- Players Card -->
                    <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-base font-bold text-white flex items-center gap-2">
                                <i data-lucide="users" class="w-4 h-4 text-emerald-400"></i>
                                Players
                            </h3>
                            <span id="player-count-badge" class="text-xs font-bold px-2 py-0.5 rounded-full bg-slate-800 text-slate-300 border border-slate-700">4</span>
                        </div>

                        <!-- Add Player Input -->
                        <form id="add-player-form" onsubmit="addPlayer(event)" class="flex gap-2 mb-4">
                            <input type="text" id="new-player-name" placeholder="Add friend's name..." maxlength="20"
                                class="flex-1 bg-slate-950 border border-slate-700 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 outline-none transition">
                            <button type="submit" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-sm border border-slate-700 transition flex items-center gap-1.5">
                                <i data-lucide="plus" class="w-4 h-4"></i>
                                Add
                            </button>
                        </form>

                        <!-- Player List -->
                        <div id="setup-players-list" class="space-y-2">
                            <!-- Rendered by JS -->
                        </div>
                        <p class="text-[11px] text-slate-500 mt-3 flex items-center gap-1.5">
                            <i data-lucide="info" class="w-3.5 h-3.5 shrink-0"></i>
                            Draft order follows the list order above.
                        </p>
                    </div>

                    <!-- Draft Rules Card -->
                    <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl space-y-5">
                        <h3 class="text-base font-bold text-white flex items-center gap-2">
                            <i data-lucide="sliders-horizontal" class="w-4 h-4 text-emerald-400"></i>
                            Draft Settings
                        </h3>

                        <!-- Draft Format Toggle -->
                        <div>
                            <label class="text-xs font-semibold uppercase tracking-wider text-slate-400 block mb-2">Draft Format</label>
                            <div class="grid grid-cols-2 gap-2">
                                <button type="button" onclick="setDraftFormat('snake')" id="fmt-snake"
                                    class="p-3 rounded-xl border text-left transition">
                                    <div class="font-bold text-sm flex items-center gap-1.5">
                                        <i data-lucide="git-compare" class="w-4 h-4"></i> Snake
                                    </div>
                                    <div class="text-[11px] opacity-75 mt-0.5">1-2-3-4, 4-3-2-1</div>
                                </button>
                                <button type="button" onclick="setDraftFormat('linear')" id="fmt-linear"
                                    class="p-3 rounded-xl border text-left transition">
                                    <div class="font-bold text-sm flex items-center gap-1.5">
                                        <i data-lucide="arrow-right" class="w-4 h-4"></i> Linear
                                    </div>
                                    <div class="text-[11px] opacity-75 mt-0.5">1-2-3-4, 1-2-3-4</div>
                                </button>
                            </div>
                        </div>

                        <!-- Lock Spreads Toggle -->
                        <div class="flex items-center justify-between pt-2 border-t border-slate-800">
                            <div>
                                <div class="text-sm font-bold text-white">Lock Spreads</div>
                                <div class="text-xs text-slate-400">Prevent accidental line edits during the draft</div>
                            </div>
                            <button type="button" onclick="toggleLockSpreads()" id="lock-spreads-toggle"
                                class="relative inline-flex h-6 w-11 shrink-0 cursor-pointer rounded-full border-2 border-transparent bg-slate-700 transition-colors duration-200 ease-in-out focus:outline-none">
                                <span id="lock-spreads-knob"
                                    class="pointer-events-none inline-block h-5 w-5 transform rounded-full bg-white shadow ring-0 transition duration-200 ease-in-out translate-x-0"></span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Right Column: Weekly NFL Slate -->
                <div class="lg:col-span-7">
                    <!-- Games List Card -->
                    <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 shadow-xl">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                            <div>
                                <h3 class="text-base font-bold text-white flex items-center gap-2">
                                    <i data-lucide="calendar" class="w-4 h-4 text-emerald-400"></i>
                                    Weekly NFL Slate
                                    <span id="game-count-badge" class="text-xs font-bold px-2 py-0.5 rounded-full bg-slate-800 text-slate-300 border border-slate-700">0</span>
                                </h3>
                                <p class="text-xs text-slate-400 mt-0.5">Spread shown relative to the Away Team (e.g., -3 means Away is favored).</p>
                            </div>
                            <div class="flex flex-wrap items-center gap-2 shrink-0">
                                <button onclick="openBulkImportModal()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-semibold text-xs border border-slate-700 transition flex items-center gap-1.5">
                                    <i data-lucide="clipboard-paste" class="w-3.5 h-3.5 text-emerald-400"></i>
                                    Quick Paste
                                </button>
                                <button onclick="loadDefaultSlate()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-400 font-semibold text-xs border border-slate-700 transition flex items-center gap-1.5">
                                    <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                                    Week 16 Slate (15)
                                </button>
                            </div>
                        </div>

                        <!-- Collapsible Auto-Load Live Spreads (The Odds API) -->
                        <details class="group mb-4 rounded-xl bg-slate-950/70 border border-slate-800 open:border-emerald-500/30 transition">
                            <summary class="flex items-center justify-between gap-2 px-3.5 py-2.5 cursor-pointer list-none select-none">
                                <div class="flex items-center gap-2 text-xs font-bold text-slate-200">
                                    <i data-lucide="radio" class="w-3.5 h-3.5 text-emerald-400"></i>
                                    Auto-Load Live Spreads (The Odds API)
                                </div>
                                <i data-lucide="chevron-down" class="w-4 h-4 text-slate-500 group-open:rotate-180 transition-transform"></i>
                            </summary>
                            <div class="px-3.5 pb-3.5 pt-1 border-t border-slate-800/80 space-y-2.5">
                                <p class="text-[11px] text-slate-400 leading-relaxed">
                                    Enter your free API key from <a href="https://the-odds-api.com/" target="_blank" rel="noopener" class="text-emerald-400 hover:underline font-semibold">the-odds-api.com</a> to pull live NFL matchups and consensus spreads straight into your draft slate.
                                </p>
                                <div class="flex flex-col sm:flex-row gap-2">
                                    <input type="password" id="odds-api-key" placeholder="Paste your Odds API key..." onchange="saveApiKey(this.value)"
                                        class="flex-1 bg-slate-900 border border-slate-700 focus:border-emerald-500 rounded-lg px-3 py-2 text-xs text-white placeholder-slate-500 outline-none">
                                    <button type="button" id="fetch-odds-btn" onclick="fetchLiveOdds()"
                                        class="px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 disabled:opacity-50 disabled:cursor-not-allowed text-white font-bold text-xs transition flex items-center justify-center gap-1.5 shrink-0">
                                        <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>
                                        Fetch Live Odds
                                    </button>
                                </div>
                                <div id="odds-api-status" class="hidden text-[11px] font-semibold px-3 py-2 rounded-lg border"></div>
                            </div>
                        </details>

                        <!-- Add Custom Game Form -->
                        <form id="add-game-form" onsubmit="addCustomGame(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2 mb-5 p-3 rounded-xl bg-slate-950/70 border border-slate-800">
                            <input type="text" id="custom-away" placeholder="Away Team (e.g. Bills)" required
                                class="sm:col-span-4 bg-slate-900 border border-slate-700 focus:border-emerald-500 rounded-lg px-3 py-2 text-sm text-white placeholder-slate-500 outline-none">
                            <input type="number" step="0.5" id="custom-spread" placeholder="Spread (-2.5)" required
                                class="sm:col-span-3 bg-slate-900 border border-slate-700 focus:border-emerald-500 rounded-lg px-3 py-2 text-sm text-white placeholder-slate-500 outline-none tabular-nums">
                            <input type="text" id="custom-home" placeholder="Home Team (e.g. Jets)" required
                                class="sm:col-span-3 bg-slate-900 border border-slate-700 focus:border-emerald-500 rounded-lg px-3 py-2 text-sm text-white placeholder-slate-500 outline-none">
                            <button type="submit" id="add-game-btn" class="sm:col-span-2 px-3 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-sm transition flex items-center justify-center gap-1">
                                <i data-lucide="plus" class="w-4 h-4"></i> Add
                            </button>
                        </form>

                        <!-- Games List -->
                        <div id="setup-games-list" class="space-y-2 max-h-[460px] overflow-y-auto pr-1">
                            <!-- Rendered by JS -->
                        </div>
                    </div>
                </div>
            </div>
        </section>


        <!-- ============================================== -->
        <!-- PHASE 2: DRAFT BOARD                           -->
        <!-- ============================================== -->
        <section id="phase-draft" class="hidden space-y-6">
            <!-- On The Clock Banner -->
            <div id="on-the-clock-banner" class="relative overflow-hidden rounded-2xl border p-5 sm:p-6 bg-slate-900 transition-all duration-300">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 relative z-10">
                    <div class="flex items-center gap-4">
                        <div id="clock-avatar" class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl flex items-center justify-center text-xl font-black text-white shadow-lg shrink-0">
                            J
                        </div>
                        <div>
                            <div class="flex items-center gap-2">
                                <span id="clock-status-pill" class="inline-flex items-center gap-1.5 text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full">
                                    <span class="w-2 h-2 rounded-full animate-ping bg-current"></span>
                                    On The Clock
                                </span>
                                <span id="clock-round-info" class="text-xs font-semibold text-slate-400 tabular-nums">Round 1 • Pick 1</span>
                            </div>
                            <h2 id="clock-player-name" class="text-2xl sm:text-3xl font-black text-white tracking-tight mt-0.5">Joey</h2>
                        </div>
                    </div>

                    <div class="flex flex-wrap items-center gap-2.5">
                        <button onclick="undoLastPick()" id="undo-pick-btn" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 disabled:opacity-40 disabled:cursor-not-allowed text-slate-200 font-semibold text-xs sm:text-sm border border-slate-700 transition flex items-center gap-1.5">
                            <i data-lucide="undo-2" class="w-4 h-4"></i>
                            Undo Last Pick
                        </button>
                        <button onclick="switchPhase('scoring')" class="px-4 py-2.5 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 font-semibold text-xs sm:text-sm border border-emerald-500/30 transition flex items-center gap-1.5">
                            <span>Go to Scoring</span>
                            <i data-lucide="arrow-right" class="w-4 h-4"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Upcoming Order Strip -->
            <div class="bg-slate-900/70 border border-slate-800/80 rounded-xl px-4 py-3 flex items-center gap-3 overflow-x-auto">
                <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500 shrink-0">Up Next:</span>
                <div id="draft-order-strip" class="flex items-center gap-2">
                    <!-- Rendered by JS -->
                </div>
            </div>

            <!-- Main Draft Layout: Available Games + Draft History -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                <!-- Available Games Grid -->
                <div class="lg:col-span-8 space-y-4">
                    <div class="flex items-center justify-between">
                        <h3 class="text-base font-bold text-white flex items-center gap-2">
                            Available Matchups
                            <span id="available-count" class="text-xs font-bold px-2 py-0.5 rounded-full bg-slate-800 text-emerald-400 border border-slate-700 tabular-nums">0</span>
                        </h3>
                        <span class="text-xs text-slate-400">Click a team + spread to draft</span>
                    </div>

                    <div id="draft-games-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <!-- Rendered by JS -->
                    </div>

                    <!-- Draft Complete State -->
                    <div id="draft-complete-card" class="hidden bg-gradient-to-br from-emerald-950/60 to-slate-900 border border-emerald-500/30 rounded-2xl p-8 text-center">
                        <div class="w-14 h-14 rounded-2xl bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 flex items-center justify-center mx-auto mb-4">
                            <i data-lucide="check-circle-2" class="w-8 h-8"></i>
                        </div>
                        <h3 class="text-2xl font-black text-white">All Games Drafted!</h3>
                        <p class="text-slate-400 text-sm max-w-md mx-auto mt-1 mb-6">The entire slate has been selected. Head over to the Scoring board to grade matchups and track the live leaderboard.</p>
                        <button onclick="switchPhase('scoring')" class="px-6 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-sm shadow-lg shadow-emerald-900/30 transition inline-flex items-center gap-2">
                            <i data-lucide="bar-chart-3" class="w-4 h-4"></i>
                            Open Live Scoring & Leaderboard
                        </button>
                    </div>
                </div>

                <!-- Draft History Sidebar -->
                <div class="lg:col-span-4 bg-slate-900/90 border border-slate-800 rounded-2xl p-4 sm:p-5 shadow-xl">
                    <div class="flex items-center justify-between mb-4 pb-3 border-b border-slate-800">
                        <h3 class="text-base font-bold text-white flex items-center gap-2">
                            <i data-lucide="history" class="w-4 h-4 text-emerald-400"></i>
                            Draft History
                        </h3>
                        <span id="picked-count" class="text-xs font-bold px-2 py-0.5 rounded-full bg-slate-800 text-slate-300 tabular-nums">0</span>
                    </div>
                    <div id="draft-history-list" class="space-y-2.5 max-h-[600px] overflow-y-auto pr-1">
                        <!-- Rendered by JS -->
                    </div>
                </div>
            </div>
        </section>


        <!-- ============================================== -->
        <!-- PHASE 3: LIVE SCORING & LEADERBOARD            -->
        <!-- ============================================== -->
        <section id="phase-scoring" class="hidden space-y-6">
            <!-- Header & Actions -->
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 pb-2 border-b border-slate-800/80">
                <div>
                    <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-white">Live Scoring & Leaderboard</h2>
                    <p class="text-slate-400 text-sm mt-1">Grade each matchup outcome to update standings in real time.</p>
                </div>
                <div class="flex flex-wrap items-center gap-2.5">
                    <button onclick="copyDraftSummary()" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-xs sm:text-sm border border-slate-700 transition flex items-center gap-2">
                        <i data-lucide="copy" class="w-4 h-4 text-emerald-400"></i>
                        Copy Summary
                    </button>
                    <button onclick="confirmNewWeek()" class="px-4 py-2.5 rounded-xl bg-rose-500/10 hover:bg-rose-500/20 text-rose-400 font-semibold text-xs sm:text-sm border border-rose-500/25 transition flex items-center gap-2">
                        <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
                        Reset / New Week
                    </button>
                </div>
            </div>

            <!-- Live Leaderboard Cards -->
            <div id="leaderboard-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <!-- Rendered by JS -->
            </div>

            <!-- Filter Tabs for Grading -->
            <div class="flex flex-wrap items-center justify-between gap-3 pt-2">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <i data-lucide="check-square" class="w-4 h-4 text-emerald-400"></i>
                    Drafted Matchups
                </h3>
                <div class="flex items-center gap-1.5 bg-slate-900 p-1 rounded-xl border border-slate-800 overflow-x-auto">
                    <button onclick="setScoringFilter('all')" id="filter-all" class="filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition">All</button>
                    <button onclick="setScoringFilter('pending')" id="filter-pending" class="filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition">Pending</button>
                    <button onclick="setScoringFilter('win')" id="filter-win" class="filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition">Wins</button>
                    <button onclick="setScoringFilter('loss')" id="filter-loss" class="filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition">Losses</button>
                    <button onclick="setScoringFilter('push')" id="filter-push" class="filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition">Pushes</button>
                </div>
            </div>

            <!-- Drafted Matchups Grading List -->
            <div id="scoring-list" class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
                <!-- Rendered by JS -->
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-800/60 py-6 mt-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
            <div>NFL ATS Draft Board • Built for Game Day</div>
            <div>State automatically saves to your browser's local storage</div>
        </div>
    </footer>

    <!-- Application Logic -->
    <script>
        // --- Constants & Color Palette for Players ---
        const PLAYER_COLORS = [
            { name: 'Emerald', bg: 'bg-emerald-500', text: 'text-emerald-400', border: 'border-emerald-500', softBg: 'bg-emerald-500/15', hex: '#10b981', glow: 'rgba(16, 185, 129, 0.45)' },
            { name: 'Sky',     bg: 'bg-sky-500',     text: 'text-sky-400',     border: 'border-sky-500',     softBg: 'bg-sky-500/15',     hex: '#0ea5e9', glow: 'rgba(14, 165, 233, 0.45)' },
            { name: 'Violet',  bg: 'bg-violet-500',  text: 'text-violet-400',  border: 'border-violet-500',  softBg: 'bg-violet-500/15',  hex: '#8b5cf6', glow: 'rgba(139, 92, 246, 0.45)' },
            { name: 'Amber',   bg: 'bg-amber-500',   text: 'text-amber-400',   border: 'border-amber-500',   softBg: 'bg-amber-500/15',   hex: '#f59e0b', glow: 'rgba(245, 158, 11, 0.45)' },
            { name: 'Rose',    bg: 'bg-rose-500',    text: 'text-rose-400',    border: 'border-rose-500',    softBg: 'bg-rose-500/15',    hex: '#f43f5e', glow: 'rgba(244, 63, 94, 0.45)' },
            { name: 'Cyan',    bg: 'bg-cyan-500',    text: 'text-cyan-400',    border: 'border-cyan-500',    softBg: 'bg-cyan-500/15',    hex: '#06b6d4', glow: 'rgba(6, 182, 212, 0.45)' },
            { name: 'Orange',  bg: 'bg-orange-500',  text: 'text-orange-400',  border: 'border-orange-500',  softBg: 'bg-orange-500/15',  hex: '#f97316', glow: 'rgba(249, 115, 22, 0.45)' },
            { name: 'Fuchsia', bg: 'bg-fuchsia-500', text: 'text-fuchsia-400', border: 'border-fuchsia-500', softBg: 'bg-fuchsia-500/15', hex: '#d946ef', glow: 'rgba(217, 70, 239, 0.45)' }
        ];

        const REALISTIC_SLATE = [
            { away: 'Green Bay Packers',     spread:  3.5, home: 'Chicago Bears',        time: 'Fri 1:00 PM ET' },
            { away: 'Buffalo Bills',         spread: -3.0, home: 'Denver Broncos',       time: 'Fri 4:30 PM ET' },
            { away: 'Los Angeles Rams',      spread:  3.5, home: 'Seattle Seahawks',     time: 'Fri 8:15 PM ET' },
            { away: 'Cincinnati Bengals',    spread: -7.5, home: 'Indianapolis Colts',   time: 'Sat 4:30 PM ET' },
            { away: 'Washington Commanders', spread:  7.0, home: 'Minnesota Vikings',    time: 'Sat 8:00 PM ET' },
            { away: 'Cleveland Browns',      spread:  3.0, home: 'Baltimore Ravens',     time: 'Sun 1:00 PM ET' },
            { away: 'Tampa Bay Buccaneers',  spread: -3.0, home: 'Atlanta Falcons',      time: 'Sun 1:00 PM ET' },
            { away: 'Arizona Cardinals',     spread:  6.5, home: 'New Orleans Saints',   time: 'Sun 1:00 PM ET' },
            { away: 'Carolina Panthers',     spread: -3.0, home: 'Pittsburgh Steelers',  time: 'Sun 1:00 PM ET' },
            { away: 'New England Patriots',  spread:  2.5, home: 'New York Jets',        time: 'Sun 1:00 PM ET' },
            { away: 'Los Angeles Chargers',  spread: -3.5, home: 'Miami Dolphins',       time: 'Sun 1:00 PM ET' },
            { away: 'Tennessee Titans',      spread:  3.0, home: 'Las Vegas Raiders',    time: 'Sun 4:05 PM ET' },
            { away: 'San Francisco 49ers',   spread: -3.0, home: 'Kansas City Chiefs',   time: 'Sun 4:25 PM ET' },
            { away: 'Jacksonville Jaguars',  spread: -3.5, home: 'Dallas Cowboys',       time: 'Sun 8:20 PM ET' },
            { away: 'New York Giants',       spread:  5.5, home: 'Detroit Lions',        time: 'Mon 8:15 PM ET' }
        ];

        const STORAGE_KEY = 'nfl_ats_draft_state_v2';
        const ODDS_API_KEY_STORAGE = 'nfl_ats_odds_api_key';

        // --- App State ---
        let state = {
            phase: 'setup', // 'setup' | 'draft' | 'scoring'
            draftFormat: 'snake', // 'snake' | 'linear'
            lockSpreads: false,
            scoringFilter: 'all',
            players: [
                { id: 'p1', name: 'Joey',   colorIdx: 0 },
                { id: 'p2', name: 'Alex',   colorIdx: 1 },
                { id: 'p3', name: 'Sam',    colorIdx: 2 },
                { id: 'p4', name: 'Jordan', colorIdx: 3 }
            ],
            games: [], // { id, away, home, spread (number relative to away) }
            picks: []  // { id, gameId, playerId, pickedSide: 'away'|'home', pickedTeam, pickedSpread, opponentTeam, pickNumber, status: 'pending'|'win'|'push'|'loss' }
        };

        // --- Utility Functions ---
        function uid() {
            return Math.random().toString(36).substring(2, 9) + Date.now().toString(36).slice(-4);
        }

        function getPlayerColor(player) {
            const idx = (player && typeof player.colorIdx === 'number') ? player.colorIdx : 0;
            return PLAYER_COLORS[idx % PLAYER_COLORS.length];
        }

        function formatSpread(num) {
            const val = parseFloat(num);
            if (isNaN(val)) return 'PK';
            if (val === 0) return 'PK';
            return val > 0 ? `+${val}` : `${val}`;
        }

        function getTeamAbbr(teamName) {
            const map = {
                'Arizona Cardinals': 'ARI', 'Atlanta Falcons': 'ATL', 'Baltimore Ravens': 'BAL',
                'Buffalo Bills': 'BUF', 'Carolina Panthers': 'CAR', 'Chicago Bears': 'CHI',
                'Cincinnati Bengals': 'CIN', 'Cleveland Browns': 'CLE', 'Dallas Cowboys': 'DAL',
                'Denver Broncos': 'DEN', 'Detroit Lions': 'DET', 'Green Bay Packers': 'GB',
                'Houston Texans': 'HOU', 'Indianapolis Colts': 'IND', 'Jacksonville Jaguars': 'JAX',
                'Kansas City Chiefs': 'KC', 'Las Vegas Raiders': 'LV', 'Los Angeles Chargers': 'LAC',
                'Los Angeles Rams': 'LAR', 'Miami Dolphins': 'MIA', 'Minnesota Vikings': 'MIN',
                'New England Patriots': 'NE', 'New Orleans Saints': 'NO', 'New York Giants': 'NYG',
                'New York Jets': 'NYJ', 'Philadelphia Eagles': 'PHI', 'Pittsburgh Steelers': 'PIT',
                'San Francisco 49ers': 'SF', 'Seattle Seahawks': 'SEA', 'Tampa Bay Buccaneers': 'TB',
                'Tennessee Titans': 'TEN', 'Washington Commanders': 'WAS'
            };
            if (map[teamName]) return map[teamName];
            return teamName ? teamName.slice(0, 3).toUpperCase() : 'NFL';
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                console.warn('Could not save state to localStorage:', e);
            }
        }

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    state = { ...state, ...parsed };
                } else {
                    // Populate default slate on very first load
                    state.games = REALISTIC_SLATE.map(g => ({ id: uid(), ...g }));
                }
            } catch (e) {
                console.warn('Could not load state:', e);
                state.games = REALISTIC_SLATE.map(g => ({ id: uid(), ...g }));
            }
        }

        // Compute which player index is on the clock for a given pickIndex (0-based)
        function getTurnInfo(pickIndex) {
            const n = state.players.length;
            if (n === 0) return { player: null, round: 1, pickInRound: 1, pickNumber: pickIndex + 1 };
            const round = Math.floor(pickIndex / n);
            const posInRound = pickIndex % n;
            let playerIdx = posInRound;
            if (state.draftFormat === 'snake' && round % 2 === 1) {
                playerIdx = n - 1 - posInRound;
            }
            return {
                player: state.players[playerIdx],
                playerIdx,
                round: round + 1,
                pickInRound: posInRound + 1,
                pickNumber: pickIndex + 1
            };
        }

        // --- UI Feedback (Toast & Confirm Modal) ---
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = type === 'error'
                ? 'bg-rose-950/90 border-rose-500/40 text-rose-200'
                : type === 'info'
                    ? 'bg-slate-800/95 border-slate-600 text-slate-100'
                    : 'bg-emerald-950/90 border-emerald-500/40 text-emerald-200';
            toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl border shadow-2xl text-sm font-semibold backdrop-blur-md transition-all duration-300 translate-y-4 opacity-0 ${colors}`;
            const icon = type === 'error' ? 'alert-circle' : type === 'info' ? 'info' : 'check-circle-2';
            toast.innerHTML = `<i data-lucide="${icon}" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;
            container.appendChild(toast);
            lucide.createIcons();

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-4', 'opacity-0');
            });
            setTimeout(() => {
                toast.classList.add('translate-y-4', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 2600);
        }

        let confirmCallback = null;
        function openConfirm(title, message, onConfirm) {
            document.getElementById('confirm-title').textContent = title;
            document.getElementById('confirm-message').textContent = message;
            const modal = document.getElementById('confirm-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            confirmCallback = onConfirm;
        }
        function closeConfirm() {
            const modal = document.getElementById('confirm-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            confirmCallback = null;
        }
        document.getElementById('confirm-cancel-btn').addEventListener('click', closeConfirm);
        document.getElementById('confirm-ok-btn').addEventListener('click', () => {
            if (confirmCallback) confirmCallback();
            closeConfirm();
        });

        // --- Navigation ---
        function switchPhase(phase) {
            state.phase = phase;
            saveState();
            renderAll();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // --- Lobby Actions ---
        function addPlayer(e) {
            e.preventDefault();
            const input = document.getElementById('new-player-name');
            const name = input.value.trim();
            if (!name) return;
            if (state.players.length >= 8) {
                showToast('Maximum of 8 players allowed', 'error');
                return;
            }
            const colorIdx = state.players.length % PLAYER_COLORS.length;
            state.players.push({ id: uid(), name, colorIdx });
            input.value = '';
            saveState();
            renderAll();
            showToast(`${name} joined the lobby`);
        }

        function removePlayer(id) {
            if (state.players.length <= 2) {
                showToast('You need at least 2 players to draft', 'error');
                return;
            }
            state.players = state.players.filter(p => p.id !== id);
            // Also remove any picks belonging to that player if they existed
            state.picks = state.picks.filter(pk => pk.playerId !== id);
            saveState();
            renderAll();
        }

        function setDraftFormat(format) {
            state.draftFormat = format;
            saveState();
            renderAll();
        }

        function toggleLockSpreads() {
            state.lockSpreads = !state.lockSpreads;
            saveState();
            renderAll();
            showToast(state.lockSpreads ? 'Spreads locked' : 'Spreads unlocked', 'info');
        }

        function loadDefaultSlate() {
            const doLoad = () => {
                state.games = REALISTIC_SLATE.map(g => ({ id: uid(), ...g }));
                state.picks = [];
                saveState();
                renderAll();
                showToast(`Loaded Week 16 slate (${state.games.length} games)`);
            };
            if (state.picks.length > 0) {
                openConfirm(
                    'Replace Slate?',
                    'Loading the Week 16 slate will clear the current draft picks. Continue?',
                    doLoad
                );
            } else {
                doLoad();
            }
        }

        // --- The Odds API Integration ---
        function saveApiKey(val) {
            try {
                localStorage.setItem(ODDS_API_KEY_STORAGE, val.trim());
            } catch (e) {}
        }

        function setOddsStatus(message, type = 'info') {
            const el = document.getElementById('odds-api-status');
            if (!el) return;
            el.classList.remove('hidden', 'bg-emerald-500/10', 'border-emerald-500/30', 'text-emerald-300', 'bg-rose-500/10', 'border-rose-500/30', 'text-rose-300', 'bg-slate-900', 'border-slate-700', 'text-slate-300');
            if (type === 'success') el.classList.add('bg-emerald-500/10', 'border-emerald-500/30', 'text-emerald-300');
            else if (type === 'error') el.classList.add('bg-rose-500/10', 'border-rose-500/30', 'text-rose-300');
            else el.classList.add('bg-slate-900', 'border-slate-700', 'text-slate-300');
            el.textContent = message;
        }

        async function fetchLiveOdds() {
            const keyInput = document.getElementById('odds-api-key');
            const key = keyInput ? keyInput.value.trim() : '';
            if (!key) {
                setOddsStatus('Please enter your free API key from the-odds-api.com first.', 'error');
                return;
            }
            saveApiKey(key);

            const btn = document.getElementById('fetch-odds-btn');
            const origHtml = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<i data-lucide="loader-2" class="w-3.5 h-3.5 animate-spin"></i> Fetching...`;
            lucide.createIcons();
            setOddsStatus('Contacting The Odds API for live NFL spreads...', 'info');

            try {
                const url = `https://api.the-odds-api.com/v4/sports/americanfootball_nfl/odds/?apiKey=${encodeURIComponent(key)}&regions=us&markets=spreads&oddsFormat=american`;
                const res = await fetch(url);
                if (!res.ok) {
                    const errText = await res.text().catch(() => '');
                    throw new Error(`API error (${res.status}): ${res.statusText || 'Check your API key'}`);
                }
                const data = await res.json();
                if (!Array.isArray(data) || data.length === 0) {
                    setOddsStatus('No upcoming NFL spreads found right now.', 'info');
                    return;
                }

                const parsedGames = [];
                data.forEach(ev => {
                    const away = ev.away_team;
                    const home = ev.home_team;
                    if (!away || !home) return;

                    // Average / consensus spread across bookmakers for away team
                    let spreadSum = 0;
                    let spreadCount = 0;
                    (ev.bookmakers || []).forEach(bm => {
                        const market = (bm.markets || []).find(m => m.key === 'spreads');
                        if (!market) return;
                        const awayOutcome = (market.outcomes || []).find(o => o.name === away);
                        if (awayOutcome && typeof awayOutcome.point === 'number') {
                            spreadSum += awayOutcome.point;
                            spreadCount++;
                        }
                    });
                    const avgSpread = spreadCount > 0 ? Math.round((spreadSum / spreadCount) * 2) / 2 : 0;
                    let timeStr = '';
                    if (ev.commence_time) {
                        const d = new Date(ev.commence_time);
                        timeStr = d.toLocaleString('en-US', { weekday: 'short', hour: 'numeric', minute: '2-digit' });
                    }
                    parsedGames.push({ id: uid(), away, home, spread: avgSpread, time: timeStr });
                });

                const applyLive = () => {
                    state.games = parsedGames;
                    state.picks = [];
                    saveState();
                    renderAll();
                    setOddsStatus(`Loaded ${parsedGames.length} live NFL matchups!`, 'success');
                    showToast(`Fetched ${parsedGames.length} live NFL games`);
                };

                if (state.picks.length > 0) {
                    openConfirm(
                        'Replace Current Slate?',
                        `Fetched ${parsedGames.length} live games. Replacing your slate will clear existing draft picks. Continue?`,
                        applyLive
                    );
                } else {
                    applyLive();
                }
            } catch (err) {
                setOddsStatus(err.message || 'Failed to fetch live odds. Check your key or network.', 'error');
                showToast('Could not fetch live odds', 'error');
            } finally {
                btn.disabled = false;
                btn.innerHTML = origHtml;
                lucide.createIcons();
            }
        }

        // --- Quick Paste / Bulk Import ---
        function openBulkImportModal() {
            const modal = document.getElementById('bulk-import-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeBulkImportModal() {
            const modal = document.getElementById('bulk-import-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function processBulkImport() {
            const raw = document.getElementById('bulk-import-text').value;
            const replace = document.getElementById('bulk-import-replace').checked;
            const lines = raw.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
            if (lines.length === 0) {
                showToast('Paste at least one matchup line to import', 'error');
                return;
            }

            const imported = [];
            lines.forEach(line => {
                // Split on @ or vs
                const parts = line.split(/\s+(?:@|at|vs\.?)\s+/i);
                if (parts.length < 2) return;
                const awayPart = parts[0].trim();
                const homePart = parts[1].trim();

                // Extract optional spread from awayPart (e.g. "Packers +3.5" or "Bills (-3)")
                const spreadMatch = awayPart.match(/\(?([+-]?\d+(?:\.\d+)?)\)?\s*$/);
                const homeSpreadMatch = homePart.match(/\(?([+-]?\d+(?:\.\d+)?)\)?\s*$/);

                let awayTeam = awayPart.replace(/\(?([+-]?\d+(?:\.\d+)?)\)?\s*$/, '').trim();
                let homeTeam = homePart.replace(/\(?([+-]?\d+(?:\.\d+)?)\)?\s*$/, '').trim();
                let spread = 0;

                if (spreadMatch) {
                    spread = parseFloat(spreadMatch[1]);
                } else if (homeSpreadMatch) {
                    spread = -parseFloat(homeSpreadMatch[1]);
                }

                if (awayTeam && homeTeam && !isNaN(spread)) {
                    imported.push({ id: uid(), away: awayTeam, home: homeTeam, spread });
                }
            });

            if (imported.length === 0) {
                showToast('Could not parse any valid games. Use format: Team -3 @ Team +3', 'error');
                return;
            }

            if (replace) {
                state.games = imported;
                state.picks = [];
            } else {
                state.games = [...imported, ...state.games];
            }
            document.getElementById('bulk-import-text').value = '';
            closeBulkImportModal();
            saveState();
            renderAll();
            showToast(`Imported ${imported.length} matchups!`);
        }

        function addCustomGame(e) {
            e.preventDefault();
            if (state.lockSpreads) {
                showToast('Unlock spreads first to add games', 'error');
                return;
            }
            const away = document.getElementById('custom-away').value.trim();
            const home = document.getElementById('custom-home').value.trim();
            const spread = parseFloat(document.getElementById('custom-spread').value);
            if (!away || !home || isNaN(spread)) return;
            state.games.unshift({ id: uid(), away, home, spread });
            document.getElementById('custom-away').value = '';
            document.getElementById('custom-home').value = '';
            document.getElementById('custom-spread').value = '';
            saveState();
            renderAll();
            showToast(`Added ${away} (${formatSpread(spread)}) vs ${home}`);
        }

        function updateGameSpread(gameId, newVal) {
            if (state.lockSpreads) return;
            const parsed = parseFloat(newVal);
            if (isNaN(parsed)) return;
            const game = state.games.find(g => g.id === gameId);
            if (game) {
                // Convert favored-team input back to away-relative spread if home is currently favored
                const homeIsFavored = game.spread > 0;
                const awayRelative = homeIsFavored ? Math.abs(parsed) : -Math.abs(parsed);
                game.spread = parsed === 0 ? 0 : awayRelative;
                // Keep existing pick label synced if somehow edited
                const pick = state.picks.find(p => p.gameId === gameId);
                if (pick) {
                    pick.pickedSpread = pick.pickedSide === 'away' ? game.spread : -game.spread;
                }
                saveState();
                renderSetup();
            }
        }

        function removeGame(gameId) {
            if (state.lockSpreads) {
                showToast('Unlock spreads to remove games', 'error');
                return;
            }
            state.games = state.games.filter(g => g.id !== gameId);
            state.picks = state.picks.filter(p => p.gameId !== gameId);
            saveState();
            renderAll();
        }

        function startDraft() {
            if (state.players.length < 2) {
                showToast('Add at least 2 players to start', 'error');
                return;
            }
            if (state.games.length === 0) {
                showToast('Add games or load the realistic slate first', 'error');
                return;
            }
            switchPhase('draft');
        }

        // --- Draft Actions ---
        function draftPick(gameId, side) {
            const game = state.games.find(g => g.id === gameId);
            if (!game) return;
            // Prevent double-drafting
            if (state.picks.some(p => p.gameId === gameId)) return;

            const turn = getTurnInfo(state.picks.length);
            if (!turn.player) return;

            const pickedTeam = side === 'away' ? game.away : game.home;
            const opponentTeam = side === 'away' ? game.home : game.away;
            const pickedSpread = side === 'away' ? game.spread : -game.spread;

            state.picks.push({
                id: uid(),
                gameId: game.id,
                playerId: turn.player.id,
                pickedSide: side,
                pickedTeam,
                pickedSpread,
                opponentTeam,
                pickNumber: state.picks.length + 1,
                status: 'pending'
            });

            saveState();
            renderAll();
            showToast(`${turn.player.name} drafted ${pickedTeam} ${formatSpread(pickedSpread)}`);
        }

        function undoLastPick() {
            if (state.picks.length === 0) return;
            const removed = state.picks.pop();
            saveState();
            renderAll();
            showToast(`Undid pick: ${removed.pickedTeam} ${formatSpread(removed.pickedSpread)}`, 'info');
        }

        // --- Scoring Actions ---
        function setPickStatus(pickId, status) {
            const pick = state.picks.find(p => p.id === pickId);
            if (!pick) return;
            pick.status = status;
            saveState();
            renderAll();
        }

        function setScoringFilter(filter) {
            state.scoringFilter = filter;
            renderScoring();
        }

        function confirmNewWeek() {
            openConfirm(
                'Reset / New Week?',
                'This will clear all drafted picks and reset the scores so you can start a fresh week. Your player list will be kept.',
                () => {
                    state.picks = [];
                    state.lockSpreads = false;
                    state.phase = 'setup';
                    saveState();
                    renderAll();
                    showToast('Ready for a new week!');
                }
            );
        }

        function copyDraftSummary() {
            const leaderboard = computeLeaderboard();
            let text = `🏈 NFL ATS DRAFT SUMMARY 🏈\n`;
            text += `Scoring: +1 Win | 0 Push | -1 Loss\n\n`;
            text += `🏆 STANDINGS:\n`;
            leaderboard.forEach((entry, idx) => {
                const pts = entry.points > 0 ? `+${entry.points}` : `${entry.points}`;
                text += `${idx + 1}. ${entry.player.name}: ${pts} pts (${entry.wins}-${entry.losses}-${entry.pushes})\n`;
            });
            text += `\n📋 PICKS:\n`;
            leaderboard.forEach(entry => {
                text += `\n${entry.player.name}:\n`;
                if (entry.picks.length === 0) {
                    text += `  • No picks yet\n`;
                } else {
                    entry.picks.forEach(pk => {
                        const icon = pk.status === 'win' ? '✅' : pk.status === 'loss' ? '❌' : pk.status === 'push' ? '➖' : '⏳';
                        text += `  ${icon} ${pk.pickedTeam} ${formatSpread(pk.pickedSpread)} (vs ${pk.opponentTeam})\n`;
                    });
                }
            });

            // Copy via fallback textarea method (safe inside iframes)
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
                showToast('Summary copied to clipboard!');
            } catch (err) {
                showToast('Could not copy summary', 'error');
            }
            document.body.removeChild(ta);
        }

        function computeLeaderboard() {
            return state.players.map(player => {
                const pPicks = state.picks.filter(pk => pk.playerId === player.id);
                let wins = 0, losses = 0, pushes = 0, pending = 0;
                pPicks.forEach(pk => {
                    if (pk.status === 'win') wins++;
                    else if (pk.status === 'loss') losses++;
                    else if (pk.status === 'push') pushes++;
                    else pending++;
                });
                const points = wins - losses;
                return { player, picks: pPicks, wins, losses, pushes, pending, points };
            }).sort((a, b) => {
                if (b.points !== a.points) return b.points - a.points;
                return b.wins - a.wins;
            });
        }

        // --- Rendering ---
        function renderAll() {
            // Phase visibility
            document.getElementById('phase-setup').classList.toggle('hidden', state.phase !== 'setup');
            document.getElementById('phase-draft').classList.toggle('hidden', state.phase !== 'draft');
            document.getElementById('phase-scoring').classList.toggle('hidden', state.phase !== 'scoring');

            // Nav active state
            ['setup', 'draft', 'scoring'].forEach(p => {
                const btn = document.getElementById(`nav-${p}`);
                if (state.phase === p) {
                    btn.className = 'phase-btn px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 bg-slate-800 text-white shadow-sm border border-slate-700';
                } else {
                    btn.className = 'phase-btn px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 text-slate-400 hover:text-slate-200 border border-transparent';
                }
            });

            // Nav draft remaining badge
            const remaining = Math.max(0, state.games.length - state.picks.length);
            const badge = document.getElementById('nav-draft-badge');
            if (remaining > 0 && state.games.length > 0) {
                badge.textContent = remaining;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }

            if (state.phase === 'setup') renderSetup();
            if (state.phase === 'draft') renderDraft();
            if (state.phase === 'scoring') renderScoring();

            lucide.createIcons();
        }

        function renderSetup() {
            // Players
            document.getElementById('player-count-badge').textContent = state.players.length;
            const pList = document.getElementById('setup-players-list');
            pList.innerHTML = state.players.map((p, idx) => {
                const c = getPlayerColor(p);
                return `
                    <div class="flex items-center justify-between gap-3 p-2.5 rounded-xl bg-slate-950/70 border border-slate-800/90 group">
                        <div class="flex items-center gap-3 min-w-0">
                            <span class="text-xs font-bold text-slate-500 w-5 text-center tabular-nums">#${idx + 1}</span>
                            <div class="w-8 h-8 rounded-lg ${c.bg} text-white font-extrabold text-sm flex items-center justify-center shrink-0">
                                ${p.name.charAt(0).toUpperCase()}
                            </div>
                            <span class="font-bold text-sm text-white truncate">${p.name}</span>
                        </div>
                        <button onclick="removePlayer('${p.id}')" title="Remove player"
                            class="p-1.5 rounded-lg text-slate-500 hover:text-rose-400 hover:bg-rose-500/10 transition opacity-80 sm:opacity-0 sm:group-hover:opacity-100">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                    </div>
                `;
            }).join('');

            // Draft Format buttons
            const snakeBtn = document.getElementById('fmt-snake');
            const linearBtn = document.getElementById('fmt-linear');
            const activeFmt = 'p-3 rounded-xl border text-left transition bg-emerald-500/10 border-emerald-500/50 text-emerald-300';
            const inactiveFmt = 'p-3 rounded-xl border text-left transition bg-slate-950/60 border-slate-800 text-slate-400 hover:border-slate-700 hover:text-slate-200';
            snakeBtn.className = state.draftFormat === 'snake' ? activeFmt : inactiveFmt;
            linearBtn.className = state.draftFormat === 'linear' ? activeFmt : inactiveFmt;

            // Lock Spreads toggle
            const toggle = document.getElementById('lock-spreads-toggle');
            const knob = document.getElementById('lock-spreads-knob');
            if (toggle && knob) {
                if (state.lockSpreads) {
                    toggle.classList.add('bg-emerald-500');
                    toggle.classList.remove('bg-slate-700');
                    knob.classList.add('translate-x-5');
                    knob.classList.remove('translate-x-0');
                } else {
                    toggle.classList.add('bg-slate-700');
                    toggle.classList.remove('bg-emerald-500');
                    knob.classList.add('translate-x-0');
                    knob.classList.remove('translate-x-5');
                }
            }

            // Custom game form disable state when locked
            ['custom-away', 'custom-spread', 'custom-home', 'add-game-btn'].forEach(id => {
                const el = document.getElementById(id);
                if (el) {
                    el.disabled = state.lockSpreads;
                    el.classList.toggle('opacity-50', state.lockSpreads);
                }
            });

            // Games list
            document.getElementById('game-count-badge').textContent = state.games.length;
            const gList = document.getElementById('setup-games-list');
            if (state.games.length === 0) {
                gList.innerHTML = `
                    <div class="text-center py-10 text-slate-500 text-sm border border-dashed border-slate-800 rounded-xl">
                        No games loaded yet. Click <strong>"Load Realistic Slate"</strong> or add a custom matchup above.
                    </div>`;
            } else {
                gList.innerHTML = state.games.map(g => {
                    const homeIsFavored = g.spread > 0;
                    const favTeam = homeIsFavored ? g.home : g.away;
                    const dogTeam = homeIsFavored ? g.away : g.home;
                    const favSpread = g.spread === 0 ? 0 : -Math.abs(g.spread);
                    const dogSpread = g.spread === 0 ? 0 : Math.abs(g.spread);
                    return `
                        <div class="flex flex-wrap sm:flex-nowrap items-center justify-between gap-2 p-3 rounded-xl bg-slate-950/60 border border-slate-800/80 hover:border-slate-700 transition">
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center gap-2">
                                    <span class="font-bold text-sm text-white truncate">${g.away}</span>
                                    <span class="text-xs font-semibold text-slate-500">@</span>
                                    <span class="font-bold text-sm text-slate-200 truncate">${g.home}</span>
                                </div>
                                ${g.time ? `<div class="text-[10px] font-semibold text-slate-500 mt-0.5">${g.time}</div>` : ''}
                            </div>
                            <div class="flex items-center gap-2 shrink-0">
                                <div class="flex items-center gap-1.5 bg-slate-900 border border-slate-700 rounded-lg px-2 py-1">
                                    <span class="text-[10px] font-bold text-slate-400 uppercase">${getTeamAbbr(favTeam)}</span>
                                    <input type="number" step="0.5" value="${favSpread}" ${state.lockSpreads ? 'disabled' : ''}
                                        onchange="updateGameSpread('${g.id}', this.value)"
                                        class="w-14 bg-transparent text-right text-xs font-bold text-emerald-400 outline-none tabular-nums disabled:opacity-60">
                                </div>
                                <span class="text-[11px] font-semibold text-slate-500 w-20 text-right tabular-nums hidden sm:inline">(${getTeamAbbr(dogTeam)} ${formatSpread(dogSpread)})</span>
                                <button onclick="removeGame('${g.id}')" ${state.lockSpreads ? 'disabled' : ''}
                                    class="p-1.5 rounded-lg text-slate-500 hover:text-rose-400 hover:bg-rose-500/10 transition disabled:opacity-30">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');
            }
        }

        function renderDraft() {
            const draftedIds = new Set(state.picks.map(p => p.gameId));
            const availableGames = state.games.filter(g => !draftedIds.has(g.id));
            const turn = getTurnInfo(state.picks.length);
            const isComplete = availableGames.length === 0 && state.games.length > 0;

            // Banner styling
            const banner = document.getElementById('on-the-clock-banner');
            const avatar = document.getElementById('clock-avatar');
            const pill = document.getElementById('clock-status-pill');
            const roundInfo = document.getElementById('clock-round-info');
            const playerName = document.getElementById('clock-player-name');

            if (isComplete) {
                banner.style.setProperty('--glow-color', 'rgba(16, 185, 129, 0.3)');
                banner.className = 'relative overflow-hidden rounded-2xl border border-emerald-500/40 p-5 sm:p-6 bg-slate-900 transition-all duration-300';
                avatar.className = 'w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-emerald-500 flex items-center justify-center text-white shadow-lg shrink-0';
                avatar.innerHTML = `<i data-lucide="flag" class="w-6 h-6"></i>`;
                pill.className = 'inline-flex items-center gap-1.5 text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30';
                pill.innerHTML = 'Draft Complete';
                roundInfo.textContent = `${state.picks.length} of ${state.games.length} Games Picked`;
                playerName.textContent = 'Ready for Scoring';
            } else if (turn.player) {
                const c = getPlayerColor(turn.player);
                banner.style.setProperty('--glow-color', c.glow);
                banner.className = `relative overflow-hidden rounded-2xl border ${c.border} p-5 sm:p-6 bg-slate-900 clock-glow transition-all duration-300`;
                avatar.className = `w-12 h-12 sm:w-14 sm:h-14 rounded-2xl ${c.bg} flex items-center justify-center text-xl font-black text-white shadow-lg shrink-0`;
                avatar.textContent = turn.player.name.charAt(0).toUpperCase();
                pill.className = `inline-flex items-center gap-1.5 text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full ${c.softBg} ${c.text}`;
                pill.innerHTML = `<span class="w-2 h-2 rounded-full animate-ping bg-current"></span> On The Clock`;
                roundInfo.textContent = `Round ${turn.round} • Pick #${turn.pickNumber} (${state.draftFormat === 'snake' ? 'Snake' : 'Linear'})`;
                playerName.textContent = turn.player.name;
            }

            // Undo button state
            document.getElementById('undo-pick-btn').disabled = state.picks.length === 0;

            // Upcoming order strip (next 6 picks)
            const strip = document.getElementById('draft-order-strip');
            const upcomingCount = Math.min(6, availableGames.length);
            if (upcomingCount === 0) {
                strip.innerHTML = `<span class="text-xs text-slate-500">All picks finalized</span>`;
            } else {
                let html = '';
                for (let i = 0; i < upcomingCount; i++) {
                    const info = getTurnInfo(state.picks.length + i);
                    const c = getPlayerColor(info.player);
                    html += `
                        <div class="flex items-center gap-1.5 px-2.5 py-1 rounded-lg border shrink-0 ${i === 0 ? `${c.softBg} ${c.border} ${c.text}` : 'bg-slate-950/60 border-slate-800 text-slate-400'}">
                            <span class="w-2 h-2 rounded-full ${c.bg}"></span>
                            <span class="text-xs font-bold">${info.player.name}</span>
                            <span class="text-[10px] opacity-70 tabular-nums">#${info.pickNumber}</span>
                        </div>
                    `;
                }
                strip.innerHTML = html;
            }

            // Available games grid
            document.getElementById('available-count').textContent = availableGames.length;
            const grid = document.getElementById('draft-games-grid');
            const completeCard = document.getElementById('draft-complete-card');

            if (isComplete) {
                grid.innerHTML = '';
                completeCard.classList.remove('hidden');
            } else {
                completeCard.classList.add('hidden');
                const activeColor = turn.player ? getPlayerColor(turn.player) : PLAYER_COLORS[0];
                grid.innerHTML = availableGames.map(g => {
                    const awaySpread = formatSpread(g.spread);
                    const homeSpread = formatSpread(-g.spread);
                    return `
                        <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-3.5 shadow-lg flex flex-col gap-2.5 hover:border-slate-700 transition">
                            <div class="flex items-center justify-between text-[10px] font-bold uppercase tracking-wider text-slate-500 px-1">
                                <span>Away</span>
                                <span class="text-slate-400 normal-case font-semibold">${g.time || 'vs'}</span>
                                <span>Home</span>
                            </div>
                            <div class="grid grid-cols-2 gap-2.5">
                                <button onclick="draftPick('${g.id}', 'away')"
                                    class="group relative flex flex-col items-center justify-center p-3.5 rounded-xl bg-slate-950 hover:bg-slate-800 border border-slate-800 hover:border-emerald-500/60 transition transform active:scale-[0.97]">
                                    <span class="font-extrabold text-sm sm:text-base text-white group-hover:text-emerald-300 transition truncate max-w-full">${g.away}</span>
                                    <span class="mt-1 text-xs font-black px-2 py-0.5 rounded-md bg-slate-900 group-hover:bg-emerald-500/15 text-emerald-400 tabular-nums border border-slate-800 group-hover:border-emerald-500/30">${awaySpread}</span>
                                </button>
                                <button onclick="draftPick('${g.id}', 'home')"
                                    class="group relative flex flex-col items-center justify-center p-3.5 rounded-xl bg-slate-950 hover:bg-slate-800 border border-slate-800 hover:border-emerald-500/60 transition transform active:scale-[0.97]">
                                    <span class="font-extrabold text-sm sm:text-base text-white group-hover:text-emerald-300 transition truncate max-w-full">${g.home}</span>
                                    <span class="mt-1 text-xs font-black px-2 py-0.5 rounded-md bg-slate-900 group-hover:bg-emerald-500/15 text-emerald-400 tabular-nums border border-slate-800 group-hover:border-emerald-500/30">${homeSpread}</span>
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');
            }

            // Draft History Sidebar (most recent on top)
            document.getElementById('picked-count').textContent = state.picks.length;
            const historyEl = document.getElementById('draft-history-list');
            if (state.picks.length === 0) {
                historyEl.innerHTML = `<div class="text-center py-10 text-slate-500 text-xs border border-dashed border-slate-800 rounded-xl">No picks yet. Select a team to get started!</div>`;
            } else {
                historyEl.innerHTML = [...state.picks].reverse().map(pk => {
                    const player = state.players.find(p => p.id === pk.playerId);
                    const c = getPlayerColor(player);
                    return `
                        <div class="flex items-center gap-3 p-2.5 rounded-xl bg-slate-950/70 border border-slate-800/80">
                            <span class="text-[11px] font-black text-slate-500 w-6 text-center tabular-nums">#${pk.pickNumber}</span>
                            <div class="w-1.5 h-8 rounded-full ${c.bg} shrink-0"></div>
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center justify-between gap-2">
                                    <span class="text-xs font-bold ${c.text} truncate">${player ? player.name : 'Player'}</span>
                                    <span class="text-xs font-black text-emerald-400 tabular-nums">${formatSpread(pk.pickedSpread)}</span>
                                </div>
                                <div class="text-sm font-bold text-white truncate">
                                    ${pk.pickedTeam} <span class="text-[11px] font-medium text-slate-500">vs ${pk.opponentTeam}</span>
                                </div>
                            </div>
                        </div>
                    `;
                }).join('');
            }
        }

        function renderScoring() {
            // Leaderboard
            const lb = computeLeaderboard();
            const lbGrid = document.getElementById('leaderboard-grid');
            lbGrid.innerHTML = lb.map((entry, idx) => {
                const c = getPlayerColor(entry.player);
                const ptsDisplay = entry.points > 0 ? `+${entry.points}` : `${entry.points}`;
                const ptsColor = entry.points > 0 ? 'text-emerald-400' : entry.points < 0 ? 'text-rose-400' : 'text-slate-300';
                const rankBadge = idx === 0 ? 'bg-amber-500/20 text-amber-300 border-amber-500/40' : 'bg-slate-800 text-slate-400 border-slate-700';
                return `
                    <div class="bg-slate-900/90 border ${idx === 0 ? 'border-amber-500/40 shadow-amber-950/20' : 'border-slate-800'} rounded-2xl p-4 shadow-xl relative overflow-hidden">
                        <div class="flex items-center justify-between mb-3">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <div class="w-9 h-9 rounded-xl ${c.bg} text-white font-black flex items-center justify-center shrink-0">
                                    ${entry.player.name.charAt(0).toUpperCase()}
                                </div>
                                <div class="min-w-0">
                                    <div class="font-bold text-white truncate">${entry.player.name}</div>
                                    <div class="text-[11px] font-semibold text-slate-400 tabular-nums">${entry.picks.length} Picks</div>
                                </div>
                            </div>
                            <span class="text-xs font-black px-2 py-0.5 rounded-lg border ${rankBadge} tabular-nums">#${idx + 1}</span>
                        </div>
                        <div class="flex items-end justify-between pt-2 border-t border-slate-800/80">
                            <div>
                                <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500">Record (W-L-P)</div>
                                <div class="text-sm font-bold text-slate-200 tabular-nums mt-0.5">
                                    <span class="text-emerald-400">${entry.wins}</span>-<span class="text-rose-400">${entry.losses}</span>-<span class="text-amber-400">${entry.pushes}</span>
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="text-[10px] font-bold uppercase tracking-wider text-slate-500">Points</div>
                                <div class="text-2xl font-black tabular-nums leading-none mt-0.5 ${ptsColor}">${ptsDisplay}</div>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');

            // Filter pill styling
            ['all', 'pending', 'win', 'loss', 'push'].forEach(f => {
                const btn = document.getElementById(`filter-${f}`);
                if (state.scoringFilter === f) {
                    btn.className = 'filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition bg-slate-800 text-white border border-slate-700';
                } else {
                    btn.className = 'filter-pill px-3 py-1 rounded-lg text-xs font-semibold transition text-slate-400 hover:text-slate-200 border border-transparent';
                }
            });

            // Scoring Matchups List
            const filtered = state.picks.filter(pk => state.scoringFilter === 'all' || pk.status === state.scoringFilter);
            const listEl = document.getElementById('scoring-list');
            if (state.picks.length === 0) {
                listEl.innerHTML = `
                    <div class="md:col-span-2 text-center py-12 text-slate-500 text-sm bg-slate-900/50 border border-dashed border-slate-800 rounded-2xl">
                        No games have been drafted yet. Go to the <strong>Draft</strong> tab to make picks!
                    </div>`;
            } else if (filtered.length === 0) {
                listEl.innerHTML = `
                    <div class="md:col-span-2 text-center py-10 text-slate-500 text-sm bg-slate-900/50 border border-dashed border-slate-800 rounded-2xl">
                        No matchups match the "<strong>${state.scoringFilter}</strong>" filter.
                    </div>`;
            } else {
                listEl.innerHTML = filtered.map(pk => {
                    const player = state.players.find(p => p.id === pk.playerId);
                    const c = getPlayerColor(player);
                    const cardBorder =
                        pk.status === 'win'  ? 'border-emerald-500/40 bg-emerald-950/15' :
                        pk.status === 'loss' ? 'border-rose-500/40 bg-rose-950/15' :
                        pk.status === 'push' ? 'border-amber-500/40 bg-amber-950/15' :
                        'border-slate-800 bg-slate-900/90';

                    const btnClass = (target, activeColors) =>
                        pk.status === target
                            ? `px-2.5 py-1.5 rounded-lg text-xs font-bold border transition ${activeColors}`
                            : 'px-2.5 py-1.5 rounded-lg text-xs font-semibold border border-slate-800 bg-slate-950/60 text-slate-400 hover:text-white hover:border-slate-700 transition';

                    return `
                        <div class="rounded-2xl border p-4 shadow-md transition ${cardBorder}">
                            <div class="flex items-start justify-between gap-3 mb-3.5">
                                <div class="min-w-0">
                                    <div class="flex items-center gap-2 mb-1">
                                        <span class="text-[11px] font-bold px-2 py-0.5 rounded-md ${c.softBg} ${c.text}">${player ? player.name : 'Player'}</span>
                                        <span class="text-[11px] font-semibold text-slate-500 tabular-nums">Pick #${pk.pickNumber}</span>
                                    </div>
                                    <div class="text-base font-extrabold text-white truncate">
                                        ${pk.pickedTeam} <span class="text-emerald-400 tabular-nums">${formatSpread(pk.pickedSpread)}</span>
                                        <span class="text-xs font-medium text-slate-500 ml-1">vs ${pk.opponentTeam}</span>
                                    </div>
                                </div>
                            </div>

                            <div class="grid grid-cols-4 gap-1.5">
                                <button onclick="setPickStatus('${pk.id}', 'win')"
                                    class="${btnClass('win', 'bg-emerald-500/20 border-emerald-500/50 text-emerald-300 shadow-sm')}">
                                    Win (+1)
                                </button>
                                <button onclick="setPickStatus('${pk.id}', 'push')"
                                    class="${btnClass('push', 'bg-amber-500/20 border-amber-500/50 text-amber-300 shadow-sm')}">
                                    Push (0)
                                </button>
                                <button onclick="setPickStatus('${pk.id}', 'loss')"
                                    class="${btnClass('loss', 'bg-rose-500/20 border-rose-500/50 text-rose-300 shadow-sm')}">
                                    Loss (-1)
                                </button>
                                <button onclick="setPickStatus('${pk.id}', 'pending')"
                                    class="${btnClass('pending', 'bg-slate-700 border-slate-500 text-white shadow-sm')}">
                                    Pending
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');
            }
        }

        // --- Initialize App ---
        window.addEventListener('DOMContentLoaded', () => {
            loadState();
            try {
                const savedKey = localStorage.getItem(ODDS_API_KEY_STORAGE);
                const keyInput = document.getElementById('odds-api-key');
                if (savedKey && keyInput) keyInput.value = savedKey;
            } catch (e) {}
            renderAll();
        });
    </script>
</body>
</html>
