<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ברבר - תזכורת תרופות ומשחק אנימה</title>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Rubik:wght@500;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #181425;
            --bg-box: #262b44;
            --bg-inner: #3a4466;
            --retro-teal: #2ce8f5;
            --retro-green: #63c74d;
            --retro-gold: #fee761;
            --retro-red: #e43b44;
            --text-light: #ffffff;
            --text-dim: #8b9bb4;
            --border-light: #c0cbdc;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Rubik', sans-serif;
            image-rendering: pixelated;
        }

        body {
            background-color: var(--bg-dark);
            background-image: 
                linear-gradient(rgba(38, 43, 68, 0.3) 1px, transparent 1px),
                linear-gradient(90deg, rgba(38, 43, 68, 0.3) 1px, transparent 1px);
            background-size: 16px 16px;
            color: var(--text-light);
            padding-bottom: 90px;
            min-height: 100vh;
        }

        .retro-box {
            background: var(--bg-box);
            border: 3px solid var(--border-light);
            box-shadow: 
                inset -3px -3px 0px #121521,
                inset 3px 3px 0px #5a6988,
                0 4px 0 #0d0b14;
        }

        header {
            background: #120f1d;
            border-bottom: 3px solid var(--border-light);
            padding: 12px 16px;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-inner {
            max-width: 600px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .pixel-title {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.85rem;
            color: var(--retro-gold);
            text-shadow: 2px 2px 0 #000;
        }

        .sub-date {
            font-size: 0.75rem;
            color: var(--text-dim);
            margin-top: 4px;
        }

        .scroll-badge {
            background: var(--bg-box);
            border: 2px solid var(--retro-gold);
            padding: 5px 10px;
            font-weight: 900;
            font-size: 0.85rem;
            color: var(--retro-gold);
            box-shadow: 2px 2px 0 #000;
        }

        /* Barbar Anime Companion Box */
        .barbar-dialogue-box {
            max-width: 568px;
            margin: 14px auto 0;
            padding: 12px 14px;
            display: flex;
            align-items: center;
            gap: 14px;
            cursor: pointer;
            position: relative;
        }

        .barbar-dialogue-box:active {
            transform: translateY(2px);
        }

        .barbar-portrait {
            width: 76px;
            height: 76px;
            background: #141824;
            border: 3px solid var(--retro-gold);
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.8);
        }

        .barbar-speech {
            flex: 1;
        }

        .barbar-name-tag {
            display: inline-block;
            background: var(--retro-red);
            color: #fff;
            font-size: 0.72rem;
            font-weight: 900;
            padding: 2px 8px;
            border: 1px solid #fff;
            margin-bottom: 6px;
        }

        .barbar-text {
            font-size: 0.92rem;
            line-height: 1.4;
            color: #fff;
            font-weight: 500;
        }

        .next-arrow {
            position: absolute;
            bottom: 8px;
            left: 10px;
            color: var(--retro-gold);
            font-size: 0.75rem;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.2; }
        }

        /* Tabs */
        .tabs {
            display: flex;
            max-width: 600px;
            margin: 14px auto 16px;
            padding: 0 16px;
            gap: 10px;
        }

        .tab-btn {
            flex: 1;
            padding: 12px 8px;
            background: var(--bg-box);
            border: 3px solid #5a6988;
            color: var(--text-dim);
            font-weight: 800;
            font-size: 0.95rem;
            cursor: pointer;
            box-shadow: 0 3px 0 #0d0b14;
        }

        .tab-btn.active {
            background: var(--bg-inner);
            border-color: var(--retro-gold);
            color: var(--retro-gold);
            transform: translateY(-2px);
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 0 16px;
        }

        .view { display: none; }
        .view.active { display: block; }

        /* Retro Column Bar Chart */
        .chart-panel {
            padding: 16px;
            margin-bottom: 18px;
        }

        .chart-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 14px;
            border-bottom: 2px dashed #5a6988;
            padding-bottom: 8px;
        }

        .chart-top h2 {
            font-size: 0.95rem;
            color: var(--retro-teal);
            text-shadow: 1px 1px 0 #000;
        }

        .status-tag {
            font-size: 0.78rem;
            background: #181425;
            border: 1px solid var(--retro-green);
            color: var(--retro-green);
            padding: 2px 8px;
            font-weight: 700;
        }

        .bars-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            height: 125px;
            align-items: end;
            padding-bottom: 8px;
            border-bottom: 2px solid var(--border-light);
        }

        .bar-col {
            display: flex;
            flex-direction: column;
            align-items: center;
            height: 100%;
            justify-content: flex-end;
        }

        .bar-val {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.6rem;
            color: var(--text-light);
            margin-bottom: 6px;
        }

        .bar-slot {
            width: 34px;
            height: 85px;
            background: #141824;
            border: 2px solid #5a6988;
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
        }

        .bar-plan {
            width: 100%;
            background: rgba(139, 155, 180, 0.25);
            position: absolute;
            bottom: 0;
        }

        .bar-fill {
            width: 100%;
            background: repeating-linear-gradient(
                0deg,
                var(--retro-green),
                var(--retro-green) 6px,
                #3e8948 6px,
                #3e8948 10px
            );
            position: relative;
            z-index: 2;
            transition: height 0.3s steps(6);
        }

        .bar-names {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            text-align: center;
            margin-top: 8px;
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--text-dim);
        }

        /* Medication Cards */
        .med-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .med-card {
            background: var(--bg-box);
            border: 3px solid #5a6988;
            padding: 12px;
            display: flex;
            align-items: center;
            gap: 10px;
            box-shadow: 0 3px 0 #0d0b14;
        }

        .med-card.taken {
            opacity: 0.6;
            border-color: var(--retro-green);
            background: #1c2233;
        }

        .med-card.taken .med-name {
            text-decoration: line-through;
            color: var(--text-dim);
        }

        .time-tag {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.68rem;
            background: #141824;
            border: 2px solid var(--retro-teal);
            color: var(--retro-teal);
            padding: 8px 6px;
            text-align: center;
            min-width: 64px;
        }

        .med-info {
            flex: 1;
            min-width: 0;
        }

        .med-name {
            font-weight: 800;
            font-size: 1.02rem;
            margin-bottom: 2px;
        }

        .med-notes {
            font-size: 0.8rem;
            color: var(--text-dim);
        }

        .stock-lbl {
            display: inline-block;
            font-size: 0.7rem;
            background: #141824;
            padding: 2px 6px;
            margin-top: 4px;
            color: var(--text-dim);
        }

        .stock-lbl.low {
            color: var(--retro-red);
            border: 1px solid var(--retro-red);
            font-weight: 700;
        }

        .actions {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .btn-act {
            width: 34px;
            height: 34px;
            background: var(--bg-inner);
            border: 2px solid var(--border-light);
            color: #fff;
            cursor: pointer;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .btn-check {
            width: 38px;
            height: 38px;
            border: 3px solid var(--retro-gold);
            background: #141824;
            color: transparent;
            font-size: 1.1rem;
            font-weight: 900;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .med-card.taken .btn-check {
            background: var(--retro-green);
            border-color: #fff;
            color: #141824;
        }

        .fab-add {
            position: fixed;
            bottom: 22px;
            left: 22px;
            background: var(--retro-red);
            color: #fff;
            border: 3px solid #fff;
            padding: 12px 18px;
            font-size: 0.95rem;
            font-weight: 900;
            box-shadow: 0 4px 0 #000;
            cursor: pointer;
            z-index: 90;
        }

        /* 90s Barbar Runner Game */
        .game-wrapper {
            padding: 12px;
            text-align: center;
        }

        .hud-bar {
            display: flex;
            justify-content: space-between;
            background: #120f1d;
            border: 2px solid #5a6988;
            padding: 8px 12px;
            margin-bottom: 10px;
            font-size: 0.85rem;
            font-weight: 700;
        }

        canvas {
            background: #120f1d;
            border: 3px solid var(--border-light);
            width: 100%;
            max-width: 420px;
            height: 260px;
            display: block;
            margin: 0 auto;
            touch-action: none;
        }

        .controls-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 12px;
        }

        .arcade-btn {
            padding: 16px 10px;
            font-size: 1rem;
            font-weight: 900;
            border: 3px solid #fff;
            color: #fff;
            cursor: pointer;
            box-shadow: 0 4px 0 #000;
            user-select: none;
        }

        .arcade-btn:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 #000;
        }

        .btn-jump { background: var(--retro-teal); color: #120f1d; }
        .btn-throw { background: var(--retro-red); }

        .shield-btn {
            width: 100%;
            margin-top: 10px;
            padding: 10px;
            background: var(--bg-inner);
            border: 2px solid var(--retro-gold);
            color: var(--retro-gold);
            font-weight: 800;
            cursor: pointer;
        }

        .shield-btn:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(10, 8, 18, 0.85);
            z-index: 200;
            align-items: center;
            justify-content: center;
            padding: 16px;
        }

        .modal.open { display: flex; }

        .modal-content {
            width: 100%;
            max-width: 400px;
            padding: 20px;
        }

        .modal-content h2 {
            margin-bottom: 14px;
            color: var(--retro-gold);
            font-size: 1.1rem;
        }

        .form-group { margin-bottom: 12px; }
        .form-group label {
            display: block;
            font-size: 0.8rem;
            color: var(--text-dim);
            margin-bottom: 4px;
        }

        .form-group input {
            width: 100%;
            padding: 10px;
            background: #141824;
            border: 2px solid #5a6988;
            color: #fff;
            font-size: 0.95rem;
        }

        .modal-btns {
            display: flex;
            gap: 10px;
            margin-top: 16px;
        }

        .btn-m {
            flex: 1;
            padding: 11px;
            border: 2px solid #fff;
            font-weight: 800;
            cursor: pointer;
        }

        .toast {
            position: fixed;
            top: 75px;
            left: 50%;
            transform: translateX(-50%);
            background: #120f1d;
            border: 2px solid var(--retro-gold);
            color: var(--retro-gold);
            padding: 8px 16px;
            font-size: 0.85rem;
            font-weight: 800;
            z-index: 300;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.2s;
        }

        .toast.show { opacity: 1; }
    </style>
</head>
<body>

<header>
    <div class="header-inner">
        <div>
            <div class="pixel-title">BARBAR MED 94</div>
            <div class="sub-date" id="dateDisplay"></div>
        </div>
        <div class="scroll-badge" title="מגילות כוח שברבר אסף">
            📜 <span id="scrollsDisplay">2</span>
        </div>
    </div>
</header>

<div style="padding: 0 16px;">
    <!-- 90s Anime Companion Dialogue Box: BARBAR -->
    <div class="retro-box barbar-dialogue-box" onclick="barbarSpeakRandom()">
        <div class="barbar-portrait" id="barbarPortrait">
            <!-- Classic 90s Anime Illustration of Barbar (Chubby boy, curly hair, freckles) -->
            <svg width="72" height="72" viewBox="0 0 80 80">
                <!-- Background sky -->
                <rect width="80" height="80" fill="#1d243b"/>
                <!-- Chubby Shoulders & Anime Tunic -->
                <path d="M12 80 C12 62, 68 62, 68 80 Z" fill="#2563eb" stroke="#0f172a" stroke-width="2.5"/>
                <path d="M30 63 L40 73 L50 63" fill="#fee761" stroke="#0f172a" stroke-width="2"/>
                
                <!-- Curly Hair Back Volume -->
                <circle cx="20" cy="34" r="11" fill="#4a2511" stroke="#0f172a" stroke-width="2"/>
                <circle cx="60" cy="34" r="11" fill="#4a2511" stroke="#0f172a" stroke-width="2"/>
                <circle cx="24" cy="20" r="11" fill="#4a2511" stroke="#0f172a" stroke-width="2"/>
                <circle cx="56" cy="20" r="11" fill="#4a2511" stroke="#0f172a" stroke-width="2"/>

                <!-- Chubby Round Anime Face -->
                <path d="M22 32 C20 50, 26 62, 40 62 C54 62, 60 50, 58 32 C58 20, 22 20, 22 32 Z" fill="#ffdbac" stroke="#0f172a" stroke-width="2.5"/>
                <!-- Chubby Cheeks Highlight -->
                <ellipse cx="27" cy="47" rx="4.5" ry="2.5" fill="#fca5a5" opacity="0.75"/>
                <ellipse cx="53" cy="47" rx="4.5" ry="2.5" fill="#fca5a5" opacity="0.75"/>

                <!-- Freckles (נמשים) -->
                <circle cx="26" cy="44" r="1.2" fill="#9a3412"/>
                <circle cx="29" cy="46" r="1.2" fill="#9a3412"/>
                <circle cx="25" cy="47" r="1.2" fill="#9a3412"/>
                <circle cx="54" cy="44" r="1.2" fill="#9a3412"/>
                <circle cx="51" cy="46" r="1.2" fill="#9a3412"/>
                <circle cx="55" cy="47" r="1.2" fill="#9a3412"/>

                <!-- Classic 90s Big Anime Eyes -->
                <ellipse cx="32" cy="38" rx="4" ry="5" fill="#0f172a"/>
                <circle cx="30.8" cy="36" r="1.8" fill="#ffffff"/>
                <circle cx="33" cy="40" r="0.9" fill="#ffffff"/>

                <ellipse cx="48" cy="38" rx="4" ry="5" fill="#0f172a"/>
                <circle cx="46.8" cy="36" r="1.8" fill="#ffffff"/>
                <circle cx="49" cy="40" r="0.9" fill="#ffffff"/>

                <!-- Eyebrows -->
                <path d="M27 31 Q32 29 36 31" stroke="#3b1d0e" stroke-width="2" fill="none" stroke-linecap="round"/>
                <path d="M44 31 Q48 29 53 31" stroke="#3b1d0e" stroke-width="2" fill="none" stroke-linecap="round"/>

                <!-- Cute Nose & Cheerful Anime Mouth -->
                <path d="M39 42 L41 44 L39 45" stroke="#b45309" stroke-width="1.5" fill="none"/>
                <path id="barbarMouth" d="M33 50 Q40 57 47 50 Z" fill="#e11d48" stroke="#0f172a" stroke-width="1.8"/>

                <!-- Red Anime Headband -->
                <path d="M21 25 Q40 22 59 25 L59 29 Q40 26 21 29 Z" fill="#e43b44" stroke="#0f172a" stroke-width="1.8"/>

                <!-- Curly Hair Bangs (תלתלים מקדימה) -->
                <circle cx="24" cy="21" r="7.5" fill="#5c2e16" stroke="#0f172a" stroke-width="2"/>
                <circle cx="34" cy="17" r="8" fill="#5c2e16" stroke="#0f172a" stroke-width="2"/>
                <circle cx="46" cy="17" r="8" fill="#5c2e16" stroke="#0f172a" stroke-width="2"/>
                <circle cx="56" cy="21" r="7.5" fill="#5c2e16" stroke="#0f172a" stroke-width="2"/>
                <circle cx="40" cy="12" r="7" fill="#5c2e16" stroke="#0f172a" stroke-width="2"/>
            </svg>
        </div>
        <div class="barbar-speech">
            <span class="barbar-name-tag">ברבר (Barbar)</span>
            <div class="barbar-text" id="barbarMessage">היי! אני ברבר! בוא נבדוק איזו תרופה צריך לקחת עכשיו.</div>
        </div>
        <span class="next-arrow">▼</span>
    </div>
</div>

<div class="tabs">
    <button class="tab-btn active" onclick="switchTab('meds')">💊 תרופות וגרף</button>
    <button class="tab-btn" onclick="switchTab('game')">🏃‍♂️ הריצה של ברבר</button>
</div>

<div class="container">
    <!-- Medications & Bar Chart View -->
    <div id="medsView" class="view active">
        <div class="retro-box chart-panel">
            <div class="chart-top">
                <h2>📊 מדד תרופות יומי</h2>
                <span id="summaryTag" class="status-tag">0/0 הושלמו</span>
            </div>
            <div class="bars-grid" id="barsGrid"></div>
            <div class="bar-names">
                <span>בוקר</span>
                <span>צהריים</span>
                <span>ערב</span>
                <span>לילה</span>
            </div>
        </div>

        <div id="medsList" class="med-list"></div>
        <button class="fab-add" onclick="openModal()">+ הוסף תרופה</button>
    </div>

    <!-- 90s Barbar Rooftop Runner Game -->
    <div id="gameView" class="view">
        <div class="retro-box game-wrapper">
            <div class="hud-bar">
                <span>ניקוד: <strong id="scoreVal" style="color:var(--retro-teal)">0</strong></span>
                <span>שיא: <strong id="highScoreVal" style="color:var(--retro-gold)">0</strong></span>
                <span>מגן: <strong id="shieldStatus" style="color:var(--retro-green)">כבוי</strong></span>
            </div>

            <canvas id="ninjaCanvas" width="420" height="260"></canvas>

            <button id="startBtn" class="arcade-btn btn-jump" style="width:100%; margin-top:10px; padding:12px;" onclick="startGame()">
                ▶ רוץ עם ברבר! (Start)
            </button>

            <div id="playControls" class="controls-row" style="display:none;">
                <button class="arcade-btn btn-jump" onpointerdown="jumpNinja()">⬆️ קפוץ</button>
                <button class="arcade-btn btn-throw" onpointerdown="throwShuriken()">✴️ זרוק כוכב</button>
            </div>

            <button id="useScrollBtn" class="shield-btn" onclick="activateShield()">
                📜 הפעל מגן לברבר (עלות: 1 מגילה | מציל מפגיעה!)
            </button>
        </div>
    </div>
</div>

<!-- Modal -->
<div id="medModal" class="modal">
    <div class="retro-box modal-content">
        <h2 id="modalTitle">הוספת תרופה</h2>
        <input type="hidden" id="editId">
        <div class="form-group">
            <label>שם התרופה</label>
            <input type="text" id="medName" placeholder="לדוגמה: ויטמין D, אספירין...">
        </div>
        <div class="form-group">
            <label>שעת נטילה</label>
            <input type="time" id="medTime" value="08:00">
        </div>
        <div class="form-group">
            <label>הערות</label>
            <input type="text" id="medNotes" placeholder="כדור 1 אחרי האוכל">
        </div>
        <div class="form-group">
            <label>מלאי כדורים</label>
            <input type="number" id="medStock" value="30" min="0">
        </div>
        <div class="modal-btns">
            <button class="btn-m" style="background:#3a4466; color:#fff;" onclick="closeModal()">ביטול</button>
            <button class="btn-m" style="background:var(--retro-green); color:#120f1d;" onclick="saveMed()">שמור</button>
        </div>
    </div>
</div>

<div id="toast" class="toast"></div>

<script>
    let state = {
        meds: [],
        scrolls: 2,
        highScore: 0,
        lastDate: new Date().toDateString()
    };

    function loadState() {
        const saved = localStorage.getItem('barbarMed94');
        if (saved) {
            state = JSON.parse(saved);
        } else {
            state.meds = [
                { id: 1, name: 'ויטמין C', time: '08:00', notes: 'כדור 1 בבוקר', stock: 25, taken: false },
                { id: 2, name: 'מגנזיום', time: '14:00', notes: 'אחרי צהריים', stock: 16, taken: false },
                { id: 3, name: 'אומגה 3', time: '20:30', notes: 'קפסולה 1 בערב', stock: 4, taken: false }
            ];
            saveState();
        }

        const today = new Date().toDateString();
        if (state.lastDate !== today) {
            state.meds.forEach(m => m.taken = false);
            state.lastDate = today;
            saveState();
        }
    }

    function saveState() {
        localStorage.setItem('barbarMed94', JSON.stringify(state));
        updateUI();
    }

    function showToast(msg) {
        const t = document.getElementById('toast');
        t.textContent = msg;
        t.classList.add('show');
        setTimeout(() => t.classList.remove('show'), 2200);
    }

    // --- Barbar Reminder Dialogue System ---
    function updateBarbarReminder() {
        const msgEl = document.getElementById('barbarMessage');
        const sorted = [...state.meds].sort((a, b) => (a.time || '00:00').localeCompare(b.time || '00:00'));
        const pending = sorted.filter(m => !m.taken);

        if (sorted.length === 0) {
            msgEl.textContent = 'היי! אני ברבר! תוסיף לי תרופות למטה ואני אדאג להזכיר לך בזמן!';
        } else if (pending.length === 0) {
            msgEl.textContent = 'יש!! סיימנו את כל התרופות להיום! אני גאה בך, בוא נשחק קצת!';
        } else {
            const nextMed = pending[0];
            msgEl.innerHTML = `תזכורת מברבר: אל תשכח לקחת <strong style="color:var(--retro-gold)">${nextMed.name}</strong> בשעה <strong style="color:var(--retro-teal)">${nextMed.time}</strong>!`;
        }
    }

    function barbarSpeakRandom() {
        const sorted = [...state.meds].sort((a, b) => (a.time || '00:00').localeCompare(b.time || '00:00'));
        const pending = sorted.filter(m => !m.taken);
        const msgEl = document.getElementById('barbarMessage');

        if (pending.length > 0) {
            const m = pending[Math.floor(Math.random() * pending.length)];
            const quotes = [
                `הלו! ברבר מזכיר: מחכה לך "${m.name}" של שעה ${m.time}!`,
                `אל תיתן לי לחכות סתם – בוא ניקח את "${m.name}" (${m.time}) ונקבל מגילת כוח!`,
                `בריאות זה כוח! קח את "${m.name}" של ${m.time} ונעלה שלב!`
            ];
            msgEl.textContent = quotes[Math.floor(Math.random() * quotes.length)];
        } else {
            msgEl.textContent = 'הכל נלקח להיום! התלתלים שלי קופצים מרוב שמחה!';
        }
    }

    function renderChart() {
        const slots = [
            { min: 5, max: 11, plan: 0, done: 0 },
            { min: 12, max: 16, plan: 0, done: 0 },
            { min: 17, max: 20, plan: 0, done: 0 },
            { min: 21, max: 4, plan: 0, done: 0 }
        ];

        state.meds.forEach(m => {
            const h = parseInt((m.time || '08:00').split(':')[0], 10);
            let s = slots[3];
            if (h >= 5 && h <= 11) s = slots[0];
            else if (h >= 12 && h <= 16) s = slots[1];
            else if (h >= 17 && h <= 20) s = slots[2];
            s.plan++;
            if (m.taken) s.done++;
        });

        const max = Math.max(1, ...slots.map(s => s.plan));
        const grid = document.getElementById('barsGrid');
        grid.innerHTML = '';

        slots.forEach(s => {
            const pH = (s.plan / max) * 100;
            const dH = (s.done / max) * 100;
            grid.innerHTML += `
                <div class="bar-col">
                    <span class="bar-val">${s.done}/${s.plan}</span>
                    <div class="bar-slot">
                        <div class="bar-plan" style="height:${pH}%"></div>
                        <div class="bar-fill" style="height:${dH}%"></div>
                    </div>
                </div>
            `;
        });

        const totalDone = state.meds.filter(m => m.taken).length;
        document.getElementById('summaryTag').textContent = `${totalDone}/${state.meds.length} הושלמו`;
    }

    function updateUI() {
        document.getElementById('dateDisplay').textContent = new Date().toLocaleDateString('he-IL', {
            weekday: 'short', day: 'numeric', month: 'short'
        });
        document.getElementById('scrollsDisplay').textContent = state.scrolls;
        document.getElementById('highScoreVal').textContent = state.highScore;
        document.getElementById('useScrollBtn').disabled = state.scrolls < 1 || hasShield;

        updateBarbarReminder();
        renderChart();

        const sorted = [...state.meds].sort((a, b) => (a.time || '00:00').localeCompare(b.time || '00:00'));
        const list = document.getElementById('medsList');
        list.innerHTML = '';

        if (sorted.length === 0) {
            list.innerHTML = `<div style="text-align:center; padding:30px; color:var(--text-dim);">אין תרופות. לחץ על "+ הוסף תרופה"</div>`;
        } else {
            sorted.forEach(m => {
                const low = m.stock <= 5;
                list.innerHTML += `
                    <div class="med-card ${m.taken ? 'taken' : ''}">
                        <div class="time-tag">${m.time || '08:00'}</div>
                        <div class="med-info">
                            <div class="med-name">${m.name}</div>
                            <div class="med-notes">${m.notes || ''}</div>
                            <span class="stock-lbl ${low ? 'low' : ''}">${low ? '⚠️ מלאי: ' : 'מלאי: '}${m.stock}</span>
                        </div>
                        <div class="actions">
                            <button class="btn-act" onclick="openModal(${m.id})">✏️</button>
                            <button class="btn-act" onclick="delMed(${m.id})">🗑️</button>
                            <button class="btn-check" onclick="toggleMed(${m.id})">✓</button>
                        </div>
                    </div>
                `;
            });
        }
    }

    function toggleMed(id) {
        const m = state.meds.find(x => x.id === id);
        if (!m) return;
        if (!m.taken) {
            m.taken = true;
            if (m.stock > 0) m.stock--;
            state.scrolls++;
            showToast('ברבר שמח! קיבלת +1 📜 מגילת כוח!');
        } else {
            m.taken = false;
            m.stock++;
            state.scrolls = Math.max(0, state.scrolls - 1);
        }
        saveState();
    }

    function delMed(id) {
        if (confirm('למחוק תרופה זו?')) {
            state.meds = state.meds.filter(x => x.id !== id);
            saveState();
        }
    }

    function openModal(id = null) {
        const modal = document.getElementById('medModal');
        if (id) {
            const m = state.meds.find(x => x.id === id);
            document.getElementById('modalTitle').textContent = 'עריכת תרופה';
            document.getElementById('editId').value = m.id;
            document.getElementById('medName').value = m.name;
            document.getElementById('medTime').value = m.time || '08:00';
            document.getElementById('medNotes').value = m.notes || '';
            document.getElementById('medStock').value = m.stock;
        } else {
            document.getElementById('modalTitle').textContent = 'הוספת תרופה';
            document.getElementById('editId').value = '';
            document.getElementById('medName').value = '';
            document.getElementById('medTime').value = '08:00';
            document.getElementById('medNotes').value = '';
            document.getElementById('medStock').value = '30';
        }
        modal.classList.add('open');
    }

    function closeModal() {
        document.getElementById('medModal').classList.remove('open');
    }

    function saveMed() {
        const id = document.getElementById('editId').value;
        const name = document.getElementById('medName').value.trim();
        const time = document.getElementById('medTime').value || '08:00';
        const notes = document.getElementById('medNotes').value.trim();
        const stock = parseInt(document.getElementById('medStock').value) || 0;
        if (!name) return alert('הזן שם תרופה');

        if (id) {
            const m = state.meds.find(x => x.id == id);
            if (m) { m.name = name; m.time = time; m.notes = notes; m.stock = stock; }
        } else {
            state.meds.push({ id: Date.now(), name, time, notes, stock, taken: false });
        }
        saveState();
        closeModal();
    }

    function switchTab(tab) {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
        if (tab === 'meds') {
            document.querySelectorAll('.tab-btn')[0].classList.add('active');
            document.getElementById('medsView').classList.add('active');
            running = false;
        } else {
            document.querySelectorAll('.tab-btn')[1].classList.add('active');
            document.getElementById('gameView').classList.add('active');
            drawTitleScreen();
        }
    }

    // --- 90s Barbar Rooftop Runner Game ---
    const canvas = document.getElementById('ninjaCanvas');
    const ctx = canvas.getContext('2d');
    const GROUND_Y = 215;

    let running = false;
    let score = 0;
    let speed = 4.2;
    let hasShield = false;
    let ninja = { x: 55, y: GROUND_Y, vy: 0, jumps: 0 };
    let shurikens = [];
    let obstacles = [];
    let stars = [];
    let spawnTimer = 0;
    let frameCount = 0;

    for (let i = 0; i < 25; i++) {
        stars.push({ x: Math.random() * 420, y: Math.random() * 140, s: Math.random() > 0.5 ? 2 : 1 });
    }

    function activateShield() {
        if (state.scrolls < 1 || hasShield) return;
        state.scrolls--;
        hasShield = true;
        document.getElementById('shieldStatus').textContent = 'פעיל!';
        saveState();
        showToast('📜 מגן עשן הופעל לברבר!');
    }

    function startGame() {
        running = true;
        score = 0;
        speed = 4.2;
        ninja = { x: 55, y: GROUND_Y, vy: 0, jumps: 0 };
        shurikens = [];
        obstacles = [];
        spawnTimer = 0;
        document.getElementById('startBtn').style.display = 'none';
        document.getElementById('playControls').style.display = 'grid';
        requestAnimationFrame(loop);
    }

    function jumpNinja() {
        if (!running) return;
        if (ninja.jumps < 2) {
            ninja.vy = -10.5;
            ninja.jumps++;
        }
    }

    function throwShuriken() {
        if (!running) return;
        if (shurikens.length < 3) {
            shurikens.push({ x: ninja.x + 22, y: ninja.y - 18 });
        }
    }

    window.addEventListener('keydown', e => {
        if (!running) return;
        if (e.code === 'Space' || e.code === 'ArrowUp') jumpNinja();
        if (e.code === 'KeyZ' || e.code === 'ArrowRight') throwShuriken();
    });

    // Draw Barbar in Pixel Art (Chubby body, curly hair, freckles)
    function drawPixelBarbar(x, y, frame) {
        // Chubby Blue Tunic Body
        ctx.fillStyle = '#2563eb';
        ctx.fillRect(x - 11, y - 27, 22, 19);
        // Gold Belt
        ctx.fillStyle = '#fee761';
        ctx.fillRect(x - 11, y - 14, 22, 3);

        // Legs running
        ctx.fillStyle = '#1e293b';
        if (ninja.y < GROUND_Y) {
            ctx.fillRect(x - 9, y - 8, 7, 8);
            ctx.fillRect(x + 2, y - 10, 7, 8);
        } else {
            const step = Math.floor(frame / 5) % 2 === 0;
            ctx.fillRect(step ? x - 9 : x - 2, y - 8, 7, 8);
            ctx.fillRect(step ? x + 2 : x - 7, y - 8, 7, 8);
        }

        // Round Chubby Head
        ctx.fillStyle = '#ffdbac';
        ctx.fillRect(x - 10, y - 41, 20, 15);

        // Freckles
        ctx.fillStyle = '#9a3412';
        ctx.fillRect(x - 7, y - 32, 2, 2);
        ctx.fillRect(x + 4, y - 32, 2, 2);

        // Eyes
        ctx.fillStyle = '#0f172a';
        ctx.fillRect(x - 2, y - 36, 3, 4);
        ctx.fillRect(x + 5, y - 36, 3, 4);

        // Red Headband
        ctx.fillStyle = '#e43b44';
        ctx.fillRect(x - 11, y - 40, 22, 3);

        // Fluffy Curly Hair (Brown puffs)
        ctx.fillStyle = '#5c2e16';
        const bounce = Math.sin(frame * 0.4) * 1.5;
        ctx.beginPath();
        ctx.arc(x - 9, y - 42 + bounce, 5, 0, Math.PI * 2);
        ctx.arc(x - 2, y - 45 + bounce, 6, 0, Math.PI * 2);
        ctx.arc(x + 6, y - 43 + bounce, 5, 0, Math.PI * 2);
        ctx.arc(x - 12, y - 36 + bounce, 4.5, 0, Math.PI * 2);
        ctx.fill();

        // Shield aura
        if (hasShield) {
            ctx.strokeStyle = '#2ce8f5';
            ctx.lineWidth = 2;
            ctx.strokeRect(x - 16, y - 50, 32, 52);
        }
    }

    function drawTitleScreen() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#fee761';
        ctx.beginPath();
        ctx.arc(340, 55, 24, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#262b44';
        ctx.fillRect(0, GROUND_Y, 420, 45);
        ctx.fillStyle = '#5a6988';
        ctx.fillRect(0, GROUND_Y, 420, 4);

        drawPixelBarbar(70, GROUND_Y, 0);

        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 18px Rubik';
        ctx.textAlign = 'center';
        ctx.fillText('עזור לברבר לקפוץ ולחסל שדים!', 210, 115);
    }

    function loop() {
        if (!running) return;
        frameCount++;
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = '#fee761';
        ctx.beginPath();
        ctx.arc(345, 50, 22, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#8b9bb4';
        stars.forEach(st => {
            st.x -= 0.4;
            if (st.x < 0) st.x = 420;
            ctx.fillRect(st.x, st.y, st.s, st.s);
        });

        ctx.fillStyle = '#262b44';
        ctx.fillRect(0, GROUND_Y, 420, 45);
        ctx.fillStyle = '#5a6988';
        ctx.fillRect(0, GROUND_Y, 420, 4);
        ctx.fillStyle = '#181425';
        for (let i = -(frameCount * speed) % 30; i < 420; i += 30) {
            ctx.fillRect(i, GROUND_Y + 4, 3, 41);
        }

        ninja.y += ninja.vy;
        if (ninja.y < GROUND_Y) {
            ninja.vy += 0.55;
        } else {
            ninja.y = GROUND_Y;
            ninja.vy = 0;
            ninja.jumps = 0;
        }
        drawPixelBarbar(ninja.x, ninja.y, frameCount);

        for (let i = shurikens.length - 1; i >= 0; i--) {
            let s = shurikens[i];
            s.x += 9;
            ctx.fillStyle = '#2ce8f5';
            ctx.fillRect(s.x - 6, s.y - 2, 12, 4);
            ctx.fillRect(s.x - 2, s.y - 6, 4, 12);
            if (s.x > 430) shurikens.splice(i, 1);
        }

        spawnTimer--;
        if (spawnTimer <= 0) {
            const isDemon = Math.random() > 0.45;
            obstacles.push({
                x: 430,
                y: isDemon ? GROUND_Y - 18 : GROUND_Y,
                type: isDemon ? 'demon' : 'spike',
                w: 22,
                h: isDemon ? 28 : 18
            });
            spawnTimer = Math.max(48, 95 - Math.floor(score / 15));
        }

        for (let i = obstacles.length - 1; i >= 0; i--) {
            let o = obstacles[i];
            o.x -= speed;

            if (o.type === 'spike') {
                ctx.fillStyle = '#c0cbdc';
                ctx.beginPath();
                ctx.moveTo(o.x - 10, GROUND_Y);
                ctx.lineTo(o.x, GROUND_Y - 20);
                ctx.lineTo(o.x + 10, GROUND_Y);
                ctx.fill();
            } else {
                ctx.fillStyle = '#b55088';
                ctx.fillRect(o.x - 11, o.y - 26, 22, 24);
                ctx.fillStyle = '#fee761';
                ctx.fillRect(o.x - 7, o.y - 20, 4, 4);
                ctx.fillRect(o.x + 3, o.y - 20, 4, 4);
                ctx.fillStyle = '#fff';
                ctx.fillRect(o.x - 9, o.y - 31, 3, 5);
                ctx.fillRect(o.x + 6, o.y - 31, 3, 5);
            }

            if (o.type === 'demon') {
                for (let j = shurikens.length - 1; j >= 0; j--) {
                    let s = shurikens[j];
                    if (Math.abs(s.x - o.x) < 16 && Math.abs(s.y - (o.y - 12)) < 18) {
                        obstacles.splice(i, 1);
                        shurikens.splice(j, 1);
                        score += 15;
                        break;
                    }
                }
            }

            if (!obstacles[i]) continue;

            if (Math.abs(ninja.x - o.x) < 14 && ninja.y > o.y - o.h + 4) {
                if (hasShield) {
                    hasShield = false;
                    document.getElementById('shieldStatus').textContent = 'כבוי';
                    updateUI();
                    obstacles.splice(i, 1);
                    showToast('💨 מגן העשן הציל את ברבר!');
                    continue;
                } else {
                    running = false;
                    if (score > state.highScore) {
                        state.highScore = score;
                        saveState();
                    }
                    ctx.fillStyle = 'rgba(18, 15, 29, 0.88)';
                    ctx.fillRect(0, 0, 420, 260);
                    ctx.fillStyle = '#e43b44';
                    ctx.font = 'bold 26px Rubik';
                    ctx.textAlign = 'center';
                    ctx.fillText('GAME OVER', 210, 115);
                    ctx.fillStyle = '#fee761';
                    ctx.font = 'bold 18px Rubik';
                    ctx.fillText(`הניקוד של ברבר: ${score}`, 210, 150);

                    document.getElementById('playControls').style.display = 'none';
                    document.getElementById('startBtn').style.display = 'block';
                    document.getElementById('startBtn').textContent = '🔄 שחק שוב עם ברבר';
                    return;
                }
            }

            if (o.x < -30) {
                obstacles.splice(i, 1);
                score += 5;
                speed = Math.min(8.5, 4.2 + score * 0.008);
            }
        }

        document.getElementById('scoreVal').textContent = score;
        requestAnimationFrame(loop);
    }

    loadState();
    updateUI();
</script>
</body>
</html>י
