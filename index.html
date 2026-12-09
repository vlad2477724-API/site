<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Адвент-календарь для Юли</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        body {
            font-family: 'Montserrat', sans-serif;
            background: radial-gradient(circle at 50% 0%, #1e1b4b 0%, #090d16 55%, #020617 100%);
            color: #f8fafc;
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }
        .mono-code { font-family: 'JetBrains Mono', monospace; }
        #snow-canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; }

        /* Гирлянда */
        @keyframes garland-blink {
            0%, 100% { opacity: 1; transform: scale(1.1); filter: brightness(1.3); }
            50% { opacity: 0.45; transform: scale(0.9); filter: brightness(0.8); }
        }
        .bulb { width: 12px; height: 12px; border-radius: 50%; animation: garland-blink 1.6s infinite ease-in-out; }
        .bulb:nth-child(4n+1) { background: #ef4444; box-shadow: 0 0 12px #ef4444; animation-delay: 0s; }
        .bulb:nth-child(4n+2) { background: #facc15; box-shadow: 0 0 12px #facc15; animation-delay: 0.4s; }
        .bulb:nth-child(4n+3) { background: #10b981; box-shadow: 0 0 12px #10b981; animation-delay: 0.8s; }
        .bulb:nth-child(4n+4) { background: #38bdf8; box-shadow: 0 0 12px #38bdf8; animation-delay: 1.2s; }

        /* Анимации */
        @keyframes swing { 0%, 100% { transform: rotate(-4deg); } 50% { transform: rotate(4deg); } }
        .ornament-swing { display: inline-block; transform-origin: top center; animation: swing 3s infinite ease-in-out; }
        @keyframes popIn { 0% { transform: scale(0.82); opacity: 0; } 70% { transform: scale(1.04); opacity: 1; } 100% { transform: scale(1); opacity: 1; } }
        .pop-in { animation: popIn 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }

        /* Стили */
        .glass-panel { background: rgba(15, 23, 42, 0.72); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px); border: 1px solid rgba(250, 204, 21, 0.22); }
        .btn-festive { background: linear-gradient(135deg, #dc2626 0%, #991b1b 100%); box-shadow: 0 4px 18px rgba(220, 38, 38, 0.45), inset 0 1px 1px rgba(255,255,255,0.4); transition: all 0.2s ease; }
        .btn-festive:hover { transform: translateY(-2px); box-shadow: 0 6px 22px rgba(220, 38, 38, 0.65), inset 0 1px 1px rgba(255,255,255,0.5); }
        .btn-festive:active { transform: translateY(1px); }
    </style>
</head>
<body class="flex flex-col items-center min-h-screen relative pb-10">

    <canvas id="snow-canvas"></canvas>

    <!-- Гирлянда -->
    <div class="relative z-10 w-full max-w-5xl flex justify-around items-center py-2 mb-2 px-4 overflow-hidden">
        <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
        <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
        <div class="bulb hidden sm:block"></div><div class="bulb hidden sm:block"></div>
        <div class="bulb hidden sm:block"></div><div class="bulb hidden sm:block"></div>
        <div class="bulb hidden md:block"></div><div class="bulb hidden md:block"></div>
        <div class="bulb hidden md:block"></div><div class="bulb hidden md:block"></div>
    </div>

    <!-- Шапка -->
    <header class="relative z-10 w-full max-w-5xl glass-panel rounded-3xl p-4 sm:p-6 mb-5 flex flex-col sm:flex-row items-center justify-between gap-4 shadow-2xl">
        <div class="flex items-center gap-3.5 text-center sm:text-left">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-red-600 via-red-500 to-amber-500 flex items-center justify-center text-3xl shadow-lg border border-amber-300/40 shrink-0">
                <span class="ornament-swing">🎄</span>
            </div>
            <div>
                <h1 class="text-2xl sm:text-3xl font-black tracking-tight bg-gradient-to-r from-white via-amber-200 to-amber-400 bg-clip-text text-transparent">
                    Адвент-календарь для Юли
                </h1>
            </div>
        </div>

        <div class="flex flex-wrap items-center justify-center gap-2.5">
            <button onclick="askResetGame()" class="bg-slate-900/90 hover:bg-red-950/80 text-slate-300 hover:text-red-300 border border-slate-700 hover:border-red-500/40 px-3.5 py-3 rounded-2xl text-xs font-bold transition cursor-pointer">
                🔄 Сброс
            </button>
        </div>
    </header>

    <!-- Сетка -->
    <main class="relative z-10 w-full max-w-5xl flex-1 flex flex-col gap-5">
        <section class="glass-panel rounded-3xl p-5 sm:p-8 shadow-2xl relative overflow-hidden">
            <div class="absolute top-3 right-4 text-2xl opacity-30 pointer-events-none">❄️</div>
            <div class="absolute bottom-3 left-4 text-2xl opacity-30 pointer-events-none">❄️</div>

            <div class="mb-6">
                <h2 class="text-lg sm:text-xl font-black text-white flex items-center gap-2">
                    <span>🎁</span> Календарь Эвента (16 — 25 Декабря)
                </h2>
                <p class="text-xs sm:text-sm text-slate-300 mt-1">Нажимайте на праздничные ячейки, чтобы открыть секретный <b>КОД</b>!</p>
            </div>

            <div id="calendar-grid" class="grid grid-cols-2 sm:grid-cols-5 gap-3.5 sm:gap-5"></div>
        </section>
    </main>

    <!-- МОДАЛЬНОЕ ОКНО КОДА -->
    <div id="code-popup-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/85 backdrop-blur-md">
        <div class="glass-panel border-2 border-amber-400 rounded-3xl w-full max-w-md p-6 sm:p-7 text-center shadow-2xl pop-in relative overflow-hidden">
            <div class="absolute -top-12 -right-12 w-36 h-36 bg-amber-500/20 rounded-full blur-2xl"></div>
            <div class="absolute -bottom-12 -left-12 w-36 h-36 bg-red-600/25 rounded-full blur-2xl"></div>

            <div class="text-5xl mb-3">🎄</div>
            <!-- Убрали дублирование номера, оставили только дату -->
            <div id="popup-date-badge" class="inline-block px-3.5 py-1 rounded-full bg-red-500/25 border border-amber-400/50 text-amber-300 text-xs font-extrabold uppercase tracking-wider mb-4">
                16 Декабря
            </div>

            <!-- Блок с кодом (без копирования) -->
            <div class="bg-slate-950/90 border-2 border-dashed border-amber-400 rounded-2xl py-5 px-6 mb-5">
                <div class="text-[11px] uppercase tracking-widest text-slate-400 mb-1">Ваш КОД</div>
                <div id="popup-code-value" class="mono-code text-5xl font-black tracking-widest text-amber-400">264</div>
            </div>

            <button onclick="closeCodePopup()" class="btn-festive w-full text-white font-extrabold py-3.5 rounded-xl text-sm cursor-pointer">
                Забрать код ✨
            </button>
        </div>
    </div>

    <!-- МОДАЛЬНОЕ ОКНО СБРОСА -->
    <div id="reset-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="glass-panel border border-slate-600 rounded-2xl w-full max-w-sm p-6 text-center shadow-2xl pop-in">
            <div class="text-4xl mb-2">🔄</div>
            <h3 class="text-lg font-bold text-white mb-2">Сбросить календарь?</h3>
            <p class="text-xs text-slate-300 mb-5">Все ячейки закроются, и сгенерируются новые коды.</p>
            <div class="flex gap-3">
                <button onclick="closeResetModal()" class="flex-1 bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold py-2.5 rounded-xl text-xs cursor-pointer">Отмена</button>
                <button onclick="confirmResetGame()" class="flex-1 btn-festive text-white font-bold py-2.5 rounded-xl text-xs cursor-pointer">Сбросить</button>
            </div>
        </div>
    </div>

    <!-- Уведомление (Toast) -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-slate-950/95 border border-amber-400/70 text-white px-5 py-3 rounded-2xl shadow-2xl text-xs sm:text-sm font-bold flex items-center gap-2 opacity-0 pointer-events-none transition-all duration-300">
        <span id="toast-icon">✅</span>
        <span id="toast-msg">Готово!</span>
    </div>

    <script>
        // 10 уникальных елочек для ячеек
        const TREE_ICONS = ["🎄", "🌲", "🌲", "🎄", "🌲", "🎄", "🌲", "🎄", "🌲", "🎄"]; // Здесь можно заменить на разные SVG, если нужно

        let gameState = {
            days: [],
            soundEnabled: true
        };

        /**
         * Генерация кодов
         */
        function generateUniqueCodes() {
            const firstCode = "263";
            const presetExamples = ["365", "956"];
            const used = new Set([firstCode, ...presetExamples]);
            const codes = [firstCode, ...presetExamples];

            while (codes.length < 10) {
                const num = Math.floor(100 + Math.random() * 900).toString();
                if (!used.has(num)) {
                    used.add(num);
                    codes.push(num);
                }
            }
            return codes;
        }

        function initGame() {
            const saved = localStorage.getItem("ny2027_calendar_v3_save");
            if (saved) {
                try {
                    const parsed = JSON.parse(saved);
                    if (parsed && Array.isArray(parsed.days) && parsed.days.length === 10) {
                        gameState = parsed;
                        renderAll();
                        return;
                    }
                } catch (e) {
                    console.warn("Ошибка загрузки.");
                }
            }
            createNewGameData();
            renderAll();
        }

        function createNewGameData() {
            const codes = generateUniqueCodes();
            gameState.days = Array.from({ length: 10 }, (_, idx) => ({
                number: idx + 1,
                day: 16 + idx,
                code: codes[idx],
                opened: false
            }));
            saveGame();
        }

        function saveGame() {
            localStorage.setItem("ny2027_calendar_v3_save", JSON.stringify(gameState));
        }

        /**
         * Звуковые эффекты (Новогодние перезвоны) через Tone.js
         */
        async function playSound(index) {
            if (!gameState.soundEnabled || typeof Tone === "undefined") return;
            try {
                await Tone.start();
                const synth = new Tone.PolySynth(Tone.Synth, {
                    oscillator: { type: "triangle" },
                    envelope: { attack: 0.02, decay: 0.35, sustain: 0.1, release: 0.9 }
                }).toDestination();
                synth.volume.value = -8;

                // Разные мелодии для разных ячеек
                const melodies = [
                    ["E5", "E5", "E5", "G5", "C5", "D5", "E5"],
                    ["C5", "A5", "A5", "G5", "A5", "F5", "C5"],
                    ["G5", "E5", "E5", "F5", "D5", "D5", "C5", "E5", "G5"],
                    ["D5", "G5", "G5", "A5", "G5", "F#5", "E5", "E5"],
                    ["C5", "E5", "G5", "C6", "G5", "E5", "C5"],
                    ["E5", "F#5", "G5", "B5", "A5", "G5", "F#5", "E5"],
                    ["G4", "C5", "E5", "G5", "E5", "C5", "G5"],
                    ["A4", "C5", "E5", "A5", "G5", "E5", "C5"],
                    ["F4", "A4", "C5", "F5", "E5", "C5", "A4"],
                    ["C5", "E5", "G5", "B5", "C6", "G5", "E5", "C6"]
                ];

                const notes = melodies[index % melodies.length];
                const now = Tone.now();
                notes.forEach((note, idx) => {
                    synth.triggerAttackRelease(note, "8n", now + idx * 0.14);
                });
            } catch (e) {
                console.warn("Ошибка звука:", e);
            }
        }

        function renderAll() {
            renderCalendarGrid();
        }

        /**
         * Отрисовка ячеек
         */
        function renderCalendarGrid() {
            const grid = document.getElementById("calendar-grid");
            grid.innerHTML = "";

            gameState.days.forEach((item, index) => {
                const card = document.createElement("div");

                if (item.opened) {
                    card.className = "relative rounded-2xl p-4 bg-gradient-to-br from-emerald-950/90 via-slate-900/95 to-amber-950/70 border-2 border-amber-400/70 shadow-lg flex flex-col items-center justify-between text-center cursor-pointer hover:scale-[1.03] transition-transform min-h-[148px]";
                    card.onclick = () => {
                        playSound(index);
                        showCodePopup(item, false);
                    };
                    card.innerHTML = `
                        <div class="w-full flex items-center justify-between text-[11px] font-bold text-amber-300/90">
                            <span>№${item.number}</span>
                            <span>${item.day} дек</span>
                        </div>
                        <div class="my-1.5">
                            <div class="text-[10px] uppercase tracking-widest text-emerald-300/80 mb-0.5">КОД</div>
                            <div class="mono-code text-3xl sm:text-4xl font-black text-amber-400 tracking-wider drop-shadow">${item.code}</div>
                        </div>
                        <div class="text-[11px] font-semibold text-slate-300 flex items-center gap-1">
                            <span>🔊</span> Повторить
                        </div>
                    `;
                } else {
                    // Берем иконку елочки по индексу
                    const icon = TREE_ICONS[index % TREE_ICONS.length];
                    card.className = "group relative rounded-2xl p-4 bg-gradient-to-br from-red-900/85 via-red-950/90 to-slate-950 border border-amber-400/35 hover:border-amber-300 shadow-xl flex flex-col items-center justify-between text-center cursor-pointer hover:-translate-y-1 transition-all duration-200 min-h-[148px]";
                    card.onclick = () => openDayCell(index);
                    card.innerHTML = `
                        <div class="w-full flex items-center justify-between text-xs font-extrabold text-amber-200/90">
                            <span class="bg-amber-400/20 border border-amber-400/40 px-2 py-0.5 rounded-lg">№${item.number}</span>
                            <span class="text-slate-300">${item.day} дек</span>
                        </div>
                        <div class="text-4xl sm:text-5xl my-1.5 group-hover:scale-110 transition-transform">${icon}</div>
                        <div class="text-xs font-bold text-amber-300 group-hover:text-white transition-colors">
                            Открыть ✨
                        </div>
                    `;
                }

                grid.appendChild(card);
            });
        }

        function openDayCell(index) {
            const item = gameState.days[index];
            if (!item || item.opened) return;

            item.opened = true;
            saveGame();
            renderCalendarGrid();

            launchFireworks(window.innerWidth / 2, window.innerHeight / 2);
            playSound(index);
            showCodePopup(item, true);
        }

        /**
         * Попап с датой и кодом
         */
        function showCodePopup(item, isNew) {
            document.getElementById("popup-date-badge").textContent = `${item.day} Декабря`;
            document.getElementById("popup-code-value").textContent = item.code;

            const modal = document.getElementById("code-popup-modal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeCodePopup() {
            const modal = document.getElementById("code-popup-modal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        function askResetGame() {
            const modal = document.getElementById("reset-modal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeResetModal() {
            const modal = document.getElementById("reset-modal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        function confirmResetGame() {
            closeResetModal();
            createNewGameData();
            renderAll();
            showToast("🔄 Календарь обновлён!");
        }

        let toastTimer = null;
        function showToast(msg) {
            const toast = document.getElementById("toast");
            document.getElementById("toast-msg").textContent = msg;
            toast.classList.remove("opacity-0");
            toast.classList.add("opacity-100");
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove("opacity-100");
                toast.classList.add("opacity-0");
            }, 2400);
        }

        /**
         * Фон: Снег и Салют
         */
        const canvas = document.getElementById("snow-canvas");
        const ctx = canvas.getContext("2d");
        let snowflakes = [];
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        function initSnow() {
            resizeCanvas();
            snowflakes = Array.from({ length: 85 }, () => ({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                r: Math.random() * 2.8 + 1,
                speedY: Math.random() * 1.1 + 0.4,
                speedX: Math.random() * 0.6 - 0.3,
                opacity: Math.random() * 0.6 + 0.3
            }));
        }

        function launchFireworks(x, y) {
            const colors = ["#facc15", "#ef4444", "#10b981", "#38bdf8", "#f472b6", "#ffffff"];
            for (let i = 0; i < 48; i++) {
                const angle = (Math.PI * 2 * i) / 48 + Math.random() * 0.2;
                const velocity = Math.random() * 5.5 + 2;
                particles.push({
                    x, y,
                    vx: Math.cos(angle) * velocity,
                    vy: Math.sin(angle) * velocity,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    alpha: 1,
                    size: Math.random() * 3.5 + 2
                });
            }
        }

        function animateEffects() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            snowflakes.forEach(flake => {
                flake.y += flake.speedY;
                flake.x += flake.speedX;
                if (flake.y > canvas.height) { flake.y = -5; flake.x = Math.random() * canvas.width; }
                if (flake.x > canvas.width) flake.x = 0;
                if (flake.x < 0) flake.x = canvas.width;

                ctx.beginPath();
                ctx.arc(flake.x, flake.y, flake.r, 0, Math.PI * 2);
                ctx.fillStyle = `rgba(255, 255, 255, ${flake.opacity})`;
                ctx.fill();
            });

            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.x += p.vx;
                p.y += p.vy;
                p.vy += 0.12;
                p.alpha -= 0.018;
                if (p.alpha <= 0) { particles.splice(i, 1); continue; }

                ctx.save();
                ctx.globalAlpha = p.alpha;
                ctx.fillStyle = p.color;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
            requestAnimationFrame(animateEffects);
        }

        window.addEventListener("resize", resizeCanvas);
        window.onload = function () {
            initSnow();
            animateEffects();
            initGame();
        };
    </script>
</body>
</html>
