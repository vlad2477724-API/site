<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Адвент-календарь для Юли</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@500;700;900&family=JetBrains+Mono:wght@700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Montserrat', sans-serif;
            background: radial-gradient(circle at 50% 0%, #1e1b4b 0%, #090d16 55%, #020617 100%);
            color: #f8fafc;
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }

        .mono-code {
            font-family: 'JetBrains Mono', monospace;
        }

        /* Снежинки и салюты на фоне */
        #snow-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        /* Мерцающая новогодняя гирлянда */
        @keyframes garland-blink {
            0%, 100% { opacity: 1; transform: scale(1.1); filter: brightness(1.3); }
            50% { opacity: 0.45; transform: scale(0.9); filter: brightness(0.8); }
        }

        .bulb {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            animation: garland-blink 1.6s infinite ease-in-out;
        }
        .bulb:nth-child(4n+1) { background: #ef4444; box-shadow: 0 0 12px #ef4444; animation-delay: 0s; }
        .bulb:nth-child(4n+2) { background: #facc15; box-shadow: 0 0 12px #facc15; animation-delay: 0.4s; }
        .bulb:nth-child(4n+3) { background: #10b981; box-shadow: 0 0 12px #10b981; animation-delay: 0.8s; }
        .bulb:nth-child(4n+4) { background: #38bdf8; box-shadow: 0 0 12px #38bdf8; animation-delay: 1.2s; }

        /* Лёгкое покачивание ёлочных игрушек */
        @keyframes swing {
            0%, 100% { transform: rotate(-4deg); }
            50% { transform: rotate(4deg); }
        }
        .ornament-swing {
            display: inline-block;
            transform-origin: top center;
            animation: swing 3s infinite ease-in-out;
        }

        /* Анимация открытия карточки */
        @keyframes popIn {
            0% { transform: scale(0.82); opacity: 0; }
            70% { transform: scale(1.04); opacity: 1; }
            100% { transform: scale(1); opacity: 1; }
        }

        .pop-in {
            animation: popIn 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        /* Стеклянные праздничные панели */
        .glass-panel {
            background: rgba(15, 23, 42, 0.72);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(250, 204, 21, 0.22);
        }

        /* Стилизация кнопок */
        .btn-festive {
            background: linear-gradient(135deg, #dc2626 0%, #991b1b 100%);
            box-shadow: 0 4px 18px rgba(220, 38, 38, 0.45), inset 0 1px 1px rgba(255,255,255,0.4);
            transition: all 0.2s ease;
        }
        .btn-festive:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 22px rgba(220, 38, 38, 0.65), inset 0 1px 1px rgba(255,255,255,0.5);
        }
        .btn-festive:active {
            transform: translateY(1px);
        }

        .btn-gold {
            background: linear-gradient(135deg, #facc15 0%, #d97706 100%);
            box-shadow: 0 4px 18px rgba(245, 158, 11, 0.4), inset 0 1px 1px rgba(255,255,255,0.5);
            transition: all 0.2s ease;
        }
        .btn-gold:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 22px rgba(245, 158, 11, 0.6);
        }
    </style>
</head>
<body class="relative flex flex-col items-center justify-between p-3 sm:p-6">

    <!-- Канвас для снегопада и салюта -->
    <canvas id="snow-canvas"></canvas>

    <!-- Верхняя праздничная гирлянда -->
    <div class="relative z-10 w-full max-w-5xl flex justify-around items-center py-2 mb-2 px-4 overflow-hidden">
        <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
        <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
        <div class="bulb hidden sm:block"></div><div class="bulb hidden sm:block"></div>
        <div class="bulb hidden sm:block"></div><div class="bulb hidden sm:block"></div>
        <div class="bulb hidden md:block"></div><div class="bulb hidden md:block"></div>
        <div class="bulb hidden md:block"></div><div class="bulb hidden md:block"></div>
    </div>

    <!-- Шапка игры -->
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

        <!-- Счётчик и управление -->
        <div class="flex flex-wrap items-center justify-center gap-2.5">
            <div class="bg-slate-900/90 border border-amber-400/30 rounded-2xl px-4 py-2 flex items-center gap-3">
                <div class="text-right">
                    <div class="text-[10px] uppercase tracking-wider text-slate-400">Открыто ячеек</div>
                    <div class="text-lg font-black text-amber-400"><span id="steps-count">0</span> / 10</div>
                </div>
                <div class="text-2xl">🎅</div>
            </div>

            <button onclick="toggleSound()" id="sound-btn" class="bg-slate-900/90 hover:bg-slate-800 text-slate-200 border border-slate-700 px-3.5 py-3 rounded-2xl text-xs font-bold flex items-center gap-1.5 transition cursor-pointer">
                <span id="sound-icon">🔊</span> <span id="sound-text">Звук</span>
            </button>

            <button onclick="askResetGame()" class="bg-slate-900/90 hover:bg-red-950/80 text-slate-300 hover:text-red-300 border border-slate-700 hover:border-red-500/40 px-3.5 py-3 rounded-2xl text-xs font-bold transition cursor-pointer">
                🔄 Сброс
            </button>
        </div>
    </header>

    <!-- Главная игровая зона: 10 ячеек календаря (16–25 декабря) -->
    <main class="relative z-10 w-full max-w-5xl flex-1 flex flex-col gap-5">
        <section class="glass-panel rounded-3xl p-5 sm:p-8 shadow-2xl relative overflow-hidden">
            <!-- Декоративные новогодние акценты по углам -->
            <div class="absolute top-3 right-4 text-2xl opacity-30 pointer-events-none">❄️</div>
            <div class="absolute bottom-3 left-4 text-2xl opacity-30 pointer-events-none">❄️</div>

            <div class="mb-6">
                <h2 class="text-lg sm:text-xl font-black text-white flex items-center gap-2">
                    <span>🎁</span> Календарь Эвента (16 — 25 Декабря)
                </h2>
                <p class="text-xs sm:text-sm text-slate-300 mt-1">
                    Нажимайте на праздничные ячейки от <b>№1</b> до <b>№10</b>, чтобы открыть секретный <b>КОД</b>!
                </p>
            </div>

            <!-- Сетка из 10 ячеек -->
            <div id="calendar-grid" class="grid grid-cols-2 sm:grid-cols-5 gap-3.5 sm:gap-5">
                <!-- 10 ячеек генерируются через JS -->
            </div>

            <!-- Новогодняя шкала прогресса -->
            <div class="mt-7 pt-5 border-t border-amber-400/20">
                <div class="flex justify-between text-xs font-bold text-slate-300 mb-2">
                    <span>❄️ 16 Декабря</span>
                    <span id="progress-percent" class="text-amber-400">0%</span>
                    <span>25 Декабря 🥂</span>
                </div>
                <div class="w-full h-3.5 bg-slate-950/90 rounded-full overflow-hidden p-0.5 border border-amber-400/30">
                    <div id="progress-bar" class="h-full bg-gradient-to-r from-red-500 via-amber-400 to-emerald-400 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>
        </section>
    </main>

    <!-- МОДАЛЬНОЕ ОКНО: ПОКАЗ КОДА ПРИ ОТКРЫТИИ ЯЧЕЙКИ (ТОЛЬКО НОМЕР И КОД) -->
    <div id="code-popup-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/85 backdrop-blur-md">
        <div class="glass-panel border-2 border-amber-400 rounded-3xl w-full max-w-md p-6 sm:p-7 text-center shadow-2xl pop-in relative overflow-hidden">
            <div class="absolute -top-12 -right-12 w-36 h-36 bg-amber-500/20 rounded-full blur-2xl"></div>
            <div class="absolute -bottom-12 -left-12 w-36 h-36 bg-red-600/25 rounded-full blur-2xl"></div>

            <div class="text-5xl mb-3">🎄</div>
            <div id="popup-date-badge" class="inline-block px-3.5 py-1 rounded-full bg-red-500/25 border border-amber-400/50 text-amber-300 text-xs font-extrabold uppercase tracking-wider mb-2">
                Ячейка №1 • 16 Декабря
            </div>
            <h3 id="popup-title" class="text-2xl font-black text-white mb-4">Ячейка №1 открыта!</h3>

            <!-- Крупный КОД -->
            <div onclick="copyCurrentPopupCode()" title="Нажмите, чтобы скопировать" class="cursor-pointer group bg-slate-950/90 border-2 border-dashed border-amber-400 hover:border-amber-300 rounded-2xl py-5 px-6 mb-5 transition">
                <div class="text-[11px] uppercase tracking-widest text-slate-400 mb-1">Ваш КОД</div>
                <div id="popup-code-value" class="mono-code text-5xl font-black tracking-widest text-amber-400 group-hover:scale-105 transition-transform">
                    264
                </div>
                <div class="text-[11px] text-amber-300/80 mt-2">📋 Нажмите, чтобы скопировать код</div>
            </div>

            <button onclick="closeCodePopup()" class="btn-festive w-full text-white font-extrabold py-3.5 rounded-xl text-sm cursor-pointer">
                Забрать код ✨
            </button>
        </div>
    </div>

    <!-- МОДАЛЬНОЕ ОКНО: ВСЕ 10 ЯЧЕЕК ОТКРЫТЫ -->
    <div id="victory-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/90 backdrop-blur-lg">
        <div class="glass-panel border-2 border-amber-400 rounded-3xl w-full max-w-lg p-6 sm:p-8 text-center shadow-2xl pop-in">
            <div class="text-6xl mb-3">🎆🎄🥂</div>
            <span class="px-3.5 py-1 rounded-full bg-amber-500/20 border border-amber-400 text-amber-300 text-xs font-extrabold uppercase tracking-wider">
                Все 10 ячеек открыты!
            </span>
            <h2 class="text-2xl sm:text-3xl font-black text-white mt-3 mb-2">
                С Наступающим 2027 Годом!
            </h2>
            <p class="text-xs sm:text-sm text-slate-300 mb-5">
                Вы открыли весь новогодний календарь с 16 по 25 декабря!
            </p>

            <div class="bg-slate-950/90 border border-amber-400/30 rounded-2xl p-4 mb-6 text-left">
                <div class="text-xs font-bold text-amber-400 uppercase tracking-wider mb-2.5">Коды ячеек №1 — №10:</div>
                <div id="victory-codes-list" class="mono-code text-xs sm:text-sm text-slate-200 flex flex-wrap gap-2">
                    <!-- Список всех кодов -->
                </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-3">
                <button onclick="copyAllCodes()" class="btn-gold flex-1 text-slate-950 font-extrabold py-3.5 px-4 rounded-xl text-sm cursor-pointer">
                    📋 Скопировать все коды
                </button>
                <button onclick="closeVictoryModal()" class="bg-slate-800 hover:bg-slate-700 text-white font-bold py-3.5 px-5 rounded-xl text-sm transition cursor-pointer">
                    Закрыть
                </button>
            </div>
        </div>
    </div>

    <!-- МОДАЛЬНОЕ ОКНО СБРОСА -->
    <div id="reset-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="glass-panel border border-slate-600 rounded-2xl w-full max-w-sm p-6 text-center shadow-2xl pop-in">
            <div class="text-4xl mb-2">🔄</div>
            <h3 class="text-lg font-bold text-white mb-2">Сбросить календарь?</h3>
            <p class="text-xs text-slate-300 mb-5">
                Все 10 ячеек (16–25 декабря) снова закроются, и сгенерируются новые коды.
            </p>
            <div class="flex gap-3">
                <button onclick="closeResetModal()" class="flex-1 bg-slate-800 hover:bg-slate-700 text-slate-200 font-bold py-2.5 rounded-xl text-xs cursor-pointer">
                    Отмена
                </button>
                <button onclick="confirmResetGame()" class="flex-1 btn-festive text-white font-bold py-2.5 rounded-xl text-xs cursor-pointer">
                    Сбросить
                </button>
            </div>
        </div>
    </div>

    <!-- Всплывающее уведомление (Toast) -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-slate-950/95 border border-amber-400/70 text-white px-5 py-3 rounded-2xl shadow-2xl text-xs sm:text-sm font-bold flex items-center gap-2 opacity-0 pointer-events-none transition-all duration-300">
        <span id="toast-icon">✅</span>
        <span id="toast-msg">Код скопирован!</span>
    </div>

    <script>
        // Новогодние иконки для закрытых ячеек
        const CELL_ICONS = ["🎁", "🎄", "❄️", "⛄", "🔔", "🕯️", "🦌", "🧦", "🌟", "🥂"];

        let gameState = {
            days: [], // { number: 1..10, day: 16..25, code: "264", opened: false }
            soundEnabled: true,
            victoryShown: false
        };

        let currentPopupCode = "";

        /**
         * Генерация 10 уникальных 3-значных кодов (первый код — 263)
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
                        updateSoundUI();
                        renderAll();
                        return;
                    }
                } catch (e) {
                    console.warn("Ошибка загрузки сохранения.");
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
            gameState.victoryShown = false;
            saveGame();
            preloadAllSantaVoices();
        }

        function saveGame() {
            localStorage.setItem("ny2027_calendar_v3_save", JSON.stringify(gameState));
        }

        /**
         * Голос Деда Мороза через Gemini TTS (gemini-2.5-flash-preview-tts)
         * с фоновой предзагрузкой для мгновенного воспроизведения без задержек
         */
        let currentSantaAudio = null;
        const santaAudioCache = new Map();
        const santaPendingRequests = new Map();

        const SANTA_PHRASES = [
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Охохохо! Я подарочки принёс! Подарочек номер ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Хо-хо-хо! Вторая снежинка принесла тебе код ${code}, Юля!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Охохо! С наступающим праздником, внученька Юля! Твой код ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Охохохо! Мороз трещит, а подарочек спешит! Код ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Хо-хо-хо! Половина пути пройдена! Записывай волшебный код ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Охохохо! Из самого Великого Устюга передаю тебе код ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Хо-хо-хо! Снегурочка подсказала мне твой счастливый код: ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Охохо! Новый год уже на пороге! Держи код ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Хо-хо-хо! Почти все окошки открыты! Твой код ${code}!`,
            (code) => `Скажи голосом доброго, весёлого, басовитого Деда Мороза: Охохохо! С Новым две тысячи двадцать седьмым годом, Юля! Финальный код ${code}!`
        ];

        function base64ToArrayBuffer(base64) {
            const binaryString = window.atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }

        function pcmToWav(pcmData, sampleRate) {
            const numChannels = 1;
            const bitsPerSample = 16;
            const byteRate = sampleRate * numChannels * (bitsPerSample / 8);
            const blockAlign = numChannels * (bitsPerSample / 8);
            const dataSize = pcmData.length * 2;
            const buffer = new ArrayBuffer(44 + dataSize);
            const view = new DataView(buffer);

            function writeString(view, offset, str) {
                for (let i = 0; i < str.length; i++) {
                    view.setUint8(offset + i, str.charCodeAt(i));
                }
            }

            writeString(view, 0, "RIFF");
            view.setUint32(4, 36 + dataSize, true);
            writeString(view, 8, "WAVE");
            writeString(view, 12, "fmt ");
            view.setUint32(16, 16, true);
            view.setUint16(20, 1, true);
            view.setUint16(22, numChannels, true);
            view.setUint32(24, sampleRate, true);
            view.setUint32(28, byteRate, true);
            view.setUint16(32, blockAlign, true);
            view.setUint16(34, bitsPerSample, true);
            writeString(view, 36, "data");
            view.setUint32(40, dataSize, true);

            let offset = 44;
            for (let i = 0; i < pcmData.length; i++, offset += 2) {
                view.setInt16(offset, pcmData[i], true);
            }

            return new Blob([buffer], { type: "audio/wav" });
        }

        async function fetchWithBackoff(url, options, retries = 4, delay = 1000) {
            for (let i = 0; i < retries; i++) {
                try {
                    const response = await fetch(url, options);
                    if (response.ok) return response;
                    if (response.status !== 429 && response.status < 500) {
                        throw new Error(`HTTP ${response.status}`);
                    }
                } catch (err) {
                    if (i === retries - 1) throw err;
                }
                await new Promise(res => setTimeout(res, delay * Math.pow(2, i)));
            }
            throw new Error("Не удалось выполнить запрос после повторов");
        }

        /**
         * Предзагрузка озвучки для одной ячейки в фоне (работает только в среде с API)
         */
        async function preloadSantaVoice(cellIndex, code) {
            if (window.location.protocol === "file:") {
                return null;
            }
            const cacheKey = `${cellIndex}_${code}`;
            if (santaAudioCache.has(cacheKey)) {
                return santaAudioCache.get(cacheKey);
            }
            if (santaPendingRequests.has(cacheKey)) {
                return santaPendingRequests.get(cacheKey);
            }

            const requestPromise = (async () => {
                try {
                    const apiKey = "";
                    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
                    const promptText = SANTA_PHRASES[cellIndex % SANTA_PHRASES.length](code);

                    const payload = {
                        contents: [{ parts: [{ text: promptText }] }],
                        generationConfig: {
                            responseModalities: ["AUDIO"],
                            speechConfig: {
                                voiceConfig: {
                                    prebuiltVoiceConfig: { voiceName: "Algenib" }
                                }
                            }
                        }
                    };

                    const response = await fetchWithBackoff(url, {
                        method: "POST",
                        headers: { "Content-Type": "application/json" },
                        body: JSON.stringify(payload)
                    });

                    const result = await response.json();
                    const part = result?.candidates?.[0]?.content?.parts?.[0];
                    const inlineData = part?.inlineData;

                    if (inlineData && inlineData.data) {
                        const mimeType = inlineData.mimeType || "audio/L16;rate=24000";
                        const rateMatch = mimeType.match(/rate=(\d+)/);
                        const sampleRate = rateMatch ? parseInt(rateMatch[1], 10) : 24000;

                        const pcmBuffer = base64ToArrayBuffer(inlineData.data);
                        const pcm16 = new Int16Array(pcmBuffer);
                        const wavBlob = pcmToWav(pcm16, sampleRate);
                        const audioUrl = URL.createObjectURL(wavBlob);

                        santaAudioCache.set(cacheKey, audioUrl);
                        return audioUrl;
                    }
                } catch (err) {
                    console.warn("TTS предзагрузка недоступна, будет использован резервный голос:", err);
                } finally {
                    santaPendingRequests.delete(cacheKey);
                }
                return null;
            })();

            santaPendingRequests.set(cacheKey, requestPromise);
            return requestPromise;
        }

        /**
         * Плавная фоновая предзагрузка голоса Деда Мороза для всех 10 ячеек
         */
        async function preloadAllSantaVoices() {
            if (window.location.protocol === "file:") return;
            for (let i = 0; i < gameState.days.length; i++) {
                const item = gameState.days[i];
                if (!item) continue;
                preloadSantaVoice(i, item.code);
                await new Promise(res => setTimeout(res, 220));
            }
        }

        /**
         * Автономный новогодний перезвон колокольчиков (работает даже без интернета при скачивании HTML)
         */
        async function playFestiveChime(cellIndex) {
            if (!gameState.soundEnabled || typeof Tone === "undefined") return;
            try {
                await Tone.start();
                const synth = new Tone.PolySynth(Tone.Synth, {
                    oscillator: { type: "triangle" },
                    envelope: { attack: 0.02, decay: 0.35, sustain: 0.1, release: 0.9 }
                }).toDestination();
                synth.volume.value = -8;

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

                const notes = melodies[cellIndex % melodies.length];
                const now = Tone.now();
                notes.forEach((note, idx) => {
                    synth.triggerAttackRelease(note, "8n", now + idx * 0.14);
                });
            } catch (e) {
                console.warn("Ошибка воспроизведения колокольчиков:", e);
            }
        }

        /**
         * Выбор лучшего русского мужского голоса в браузере для локального файла
         */
        let cachedRussianVoice = null;
        function getBestRussianVoice() {
            if (cachedRussianVoice) return cachedRussianVoice;
            if (!("speechSynthesis" in window)) return null;
            const voices = window.speechSynthesis.getVoices();
            const ruVoices = voices.filter(v => v.lang.toLowerCase().includes("ru"));
            if (ruVoices.length === 0) return null;

            const maleVoice = ruVoices.find(v =>
                /pavel|dmitry|maxim|yuri|aleksandr|male|муж/i.test(v.name)
            );
            cachedRussianVoice = maleVoice || ruVoices[0];
            return cachedRussianVoice;
        }

        if ("speechSynthesis" in window) {
            window.speechSynthesis.onvoiceschanged = () => {
                cachedRussianVoice = null;
                getBestRussianVoice();
            };
        }

        /**
         * Мгновенное воспроизведение голоса Деда Мороза
         */
        async function speakSantaVoice(cellIndex, code) {
            if (!gameState.soundEnabled) return;

            if (currentSantaAudio) {
                currentSantaAudio.pause();
                currentSantaAudio.currentTime = 0;
            }
            if ("speechSynthesis" in window) {
                window.speechSynthesis.cancel();
            }

            // При локальном открытии скачанного файла сразу запускаем перезвон и локальный голос Деда Мороза
            if (window.location.protocol === "file:") {
                playFestiveChime(cellIndex);
                setTimeout(() => fallbackWebSpeechSanta(cellIndex, code), 350);
                return;
            }

            const cacheKey = `${cellIndex}_${code}`;
            let audioUrl = santaAudioCache.get(cacheKey);

            if (!audioUrl) {
                audioUrl = await preloadSantaVoice(cellIndex, code);
            }

            if (audioUrl && gameState.soundEnabled) {
                const audio = new Audio(audioUrl);
                currentSantaAudio = audio;
                audio.play().catch(() => {
                    playFestiveChime(cellIndex);
                    fallbackWebSpeechSanta(cellIndex, code);
                });
            } else {
                playFestiveChime(cellIndex);
                fallbackWebSpeechSanta(cellIndex, code);
            }
        }

        function fallbackWebSpeechSanta(cellIndex, code) {
            if (!("speechSynthesis" in window) || !gameState.soundEnabled) return;
            window.speechSynthesis.cancel();

            const spacedCode = code.split("").join(" ");
            const fallbackTexts = [
                `Охохохо! Я подарочки принёс! Подарочек номер ${spacedCode}!`,
                `Хо-хо-хо! Вторая снежинка принесла тебе код ${spacedCode}, Юля!`,
                `Охохо! С наступающим праздником, внученька Юля! Твой код ${spacedCode}!`,
                `Охохохо! Мороз трещит, а подарочек спешит! Код ${spacedCode}!`,
                `Хо-хо-хо! Половина пути пройдена! Записывай волшебный код ${spacedCode}!`,
                `Охохохо! Из самого Великого Устюга передаю тебе код ${spacedCode}!`,
                `Хо-хо-хо! Снегурочка подсказала мне твой счастливый код: ${spacedCode}!`,
                `Охохо! Новый год уже на пороге! Держи код ${spacedCode}!`,
                `Хо-хо-хо! Почти все окошки открыты! Твой код ${spacedCode}!`,
                `Охохохо! С Новым две тысячи двадцать седьмым годом, Юля! Финальный код ${spacedCode}!`
            ];

            const utterance = new SpeechSynthesisUtterance(fallbackTexts[cellIndex % fallbackTexts.length]);
            const bestVoice = getBestRussianVoice();
            if (bestVoice) {
                utterance.voice = bestVoice;
            }
            utterance.lang = "ru-RU";
            utterance.pitch = 0.55;
            utterance.rate = 0.88;
            utterance.volume = 1.0;
            window.speechSynthesis.speak(utterance);
        }

        function toggleSound() {
            gameState.soundEnabled = !gameState.soundEnabled;
            if (!gameState.soundEnabled) {
                if (currentSantaAudio) {
                    currentSantaAudio.pause();
                    currentSantaAudio.currentTime = 0;
                }
                if ("speechSynthesis" in window) {
                    window.speechSynthesis.cancel();
                }
            }
            updateSoundUI();
            saveGame();
            showToast(gameState.soundEnabled ? "🔊 Голос Деда Мороза включён" : "🔇 Звук выключен");
        }

        function updateSoundUI() {
            const icon = document.getElementById("sound-icon");
            const text = document.getElementById("sound-text");
            if (gameState.soundEnabled) {
                icon.textContent = "🔊";
                text.textContent = "Звук";
            } else {
                icon.textContent = "🔇";
                text.textContent = "Без звука";
            }
        }

        function renderAll() {
            renderCalendarGrid();
            updateProgressStats();
            preloadAllSantaVoices();
        }

        /**
         * Отрисовка 10 ячеек календаря (16–25 декабря)
         */
        function renderCalendarGrid() {
            const grid = document.getElementById("calendar-grid");
            grid.innerHTML = "";

            gameState.days.forEach((item, index) => {
                const card = document.createElement("div");

                if (item.opened) {
                    card.className = "relative rounded-2xl p-4 bg-gradient-to-br from-emerald-950/90 via-slate-900/95 to-amber-950/70 border-2 border-amber-400/70 shadow-lg flex flex-col items-center justify-between text-center cursor-pointer hover:scale-[1.03] transition-transform min-h-[148px]";
                    card.onclick = () => {
                        speakSantaVoice(index, item.code);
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
                    const icon = CELL_ICONS[index % CELL_ICONS.length];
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
            updateProgressStats();

            launchFireworks(window.innerWidth / 2, window.innerHeight / 2);
            speakSantaVoice(index, item.code);
            showCodePopup(item, true);
        }

        function updateProgressStats() {
            const openedCount = gameState.days.filter(d => d.opened).length;
            const percent = Math.round((openedCount / 10) * 100);

            document.getElementById("steps-count").textContent = openedCount;
            document.getElementById("progress-percent").textContent = `${percent}%`;
            document.getElementById("progress-bar").style.width = `${percent}%`;
        }

        /**
         * Попап с номером ячейки и КОДОМ (без текста речи Деда Мороза)
         */
        function showCodePopup(item, isNew) {
            currentPopupCode = item.code;
            document.getElementById("popup-date-badge").textContent = `Ячейка №${item.number} • ${item.day} Декабря`;
            document.getElementById("popup-title").textContent = isNew
                ? `Ячейка №${item.number} открыта!`
                : `Ячейка №${item.number}`;
            document.getElementById("popup-code-value").textContent = item.code;

            const modal = document.getElementById("code-popup-modal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeCodePopup() {
            const modal = document.getElementById("code-popup-modal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");

            const allOpened = gameState.days.every(d => d.opened);
            if (allOpened && !gameState.victoryShown) {
                gameState.victoryShown = true;
                saveGame();
                showVictoryModal();
            }
        }

        function showVictoryModal() {
            const listEl = document.getElementById("victory-codes-list");
            listEl.innerHTML = gameState.days
                .map(d => `<span class="bg-slate-900 border border-amber-400/40 px-2.5 py-1 rounded-lg">№${d.number}: <b class="text-amber-400">${d.code}</b></span>`)
                .join("");

            launchFireworks(window.innerWidth * 0.3, window.innerHeight * 0.4);
            setTimeout(() => launchFireworks(window.innerWidth * 0.7, window.innerHeight * 0.4), 250);

            const modal = document.getElementById("victory-modal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeVictoryModal() {
            const modal = document.getElementById("victory-modal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        function copyTextFallback(text) {
            const textarea = document.createElement("textarea");
            textarea.value = text;
            textarea.style.position = "fixed";
            textarea.style.opacity = "0";
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand("copy");
            } catch (e) {
                console.warn("Не удалось скопировать текст");
            }
            document.body.removeChild(textarea);
        }

        function copyCurrentPopupCode() {
            if (!currentPopupCode) return;
            copyTextFallback(currentPopupCode);
            showToast(`📋 Код ${currentPopupCode} скопирован!`);
        }

        function copyAllCodes() {
            const text = gameState.days
                .map(d => `Ячейка №${d.number} (${d.day} дек): ${d.code}`)
                .join("\n");
            copyTextFallback(text);
            showToast("📋 Все 10 кодов скопированы!");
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
            closeVictoryModal();
            closeCodePopup();
            santaAudioCache.clear();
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
         * Анимация снегопада и праздничного салюта на Canvas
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
                    x,
                    y,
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

            // Снежинки
            snowflakes.forEach(flake => {
                flake.y += flake.speedY;
                flake.x += flake.speedX;
                if (flake.y > canvas.height) {
                    flake.y = -5;
                    flake.x = Math.random() * canvas.width;
                }
                if (flake.x > canvas.width) flake.x = 0;
                if (flake.x < 0) flake.x = canvas.width;

                ctx.beginPath();
                ctx.arc(flake.x, flake.y, flake.r, 0, Math.PI * 2);
                ctx.fillStyle = `rgba(255, 255, 255, ${flake.opacity})`;
                ctx.fill();
            });

            // Частицы салюта
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.x += p.vx;
                p.y += p.vy;
                p.vy += 0.12;
                p.alpha -= 0.018;

                if (p.alpha <= 0) {
                    particles.splice(i, 1);
                    continue;
                }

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
