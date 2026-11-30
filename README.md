<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>RETRO MED // 1994</title>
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
            --retro-purple: #b55088;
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

        /* 90s Pixel Frame Box */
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

        .logo-area {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .pixel-title {
            font-family: 'Press Start 2P', monospace;
            font-size: 0.85rem;
            color: var(--retro-gold);
            text-shadow: 2px 2px 0 #000;
            letter-spacing: 1px;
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

        /* 90s Ninja Action Game */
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
        <div class="logo-area">
            <span style="font-size:1.6rem;">🥷</span>
            <div>
                <div class="pixel-title">NINJA MED 94</div>
                <div class="sub-date" id="dateDisplay"></div>
            </div>
        </div>
        <div class="scroll-badge" title="מגילות כוח שנצברו מנטילת תרופות">
            📜 <span id="scrollsDisplay">2</span>
        </div>
    </div>
</header>

<div class="tabs">
    <button class="tab-btn active" onclick="switchTab('meds')">💊 תרופות וגרף</button>
    <button class="tab-btn" onclick="switchTab('game')">⚔️ מרוץ הנינג'ה</button>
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

    <!-- 90s Ninja Action Runner Game -->
    <div id="gameView" class="view">
        <div class="retro-box game-wrapper">
            <div class="hud-bar">
                <span>ניקוד: <strong id="scoreVal" style="color:var(--retro-teal)">0</strong></span>
                <span>שיא: <strong id="highScoreVal" style="color:var(--retro-gold)">0</strong></span>
                <span>מגן: <strong id="shieldStatus" style="color:var(--retro-green)">כבוי</strong></span>
            </div>

            <canvas id="ninjaCanvas" width="420" height="260"></canvas>

            <button id="startBtn" class="arcade-btn btn-jump" style="width:100%; margin-top:10px; padding:12px;" onclick="startGame()">
                ▶ התחל ריצה (Start)
            </button>

            <div id="playControls" class="controls-row" style="display:none;">
                <button class="arcade-btn btn-jump" onpointerdown="jumpNinja()">⬆️ קפוץ</button>
                <button class="arcade-btn btn-throw" onpointerdown="throwShuriken()">✴️ זרוק כוכב</button>
            </div>

            <button id="useScrollBtn" class="shield-btn" onclick="activateShield()">
                📜 הפעל מגן עשן (עלות: 1 מגילה | מציל מפגיעה!)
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
        const saved = localStorage.getItem('ninjaMed94');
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
        localStorage.setItem('ninjaMed94', JSON.stringify(state));
        updateUI();
    }

    function showToast(msg) {
        const t = document.getElementById('toast');
        t.textContent = msg;
        t.classList.add('show');
        setTimeout(() => t.classList.remove('show'), 2200);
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
            showToast('קיבלת +1 📜 מגילת נינג\'ה!');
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

    // --- 90s Ninja Rooftop Runner Game ---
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
        showToast('📜 מגן עשן הופעל!');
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
            shurikens.push({ x: ninja.x + 20, y: ninja.y - 16, rot: 0 });
        }
    }

    window.addEventListener('keydown', e => {
        if (!running) return;
        if (e.code === 'Space' || e.code === 'ArrowUp') jumpNinja();
        if (e.code === 'KeyZ' || e.code === 'ArrowRight') throwShuriken();
    });

    function drawPixelNinja(x, y, frame) {
        // Scarf flowing
        ctx.fillStyle = '#e43b44';
        const wave = Math.sin(frame * 0.3) * 3;
        ctx.fillRect(x - 16, y - 24 + wave, 14, 5);

        // Body
        ctx.fillStyle = '#262b44';
        ctx.fillRect(x - 8, y - 26, 16, 18);
        // Legs running
        ctx.fillStyle = '#181425';
        if (ninja.y < GROUND_Y) {
            ctx.fillRect(x - 8, y - 8, 6, 8);
            ctx.fillRect(x + 2, y - 10, 6, 8);
        } else {
            const step = Math.floor(frame / 5) % 2 === 0;
            ctx.fillRect(step ? x - 8 : x - 2, y - 8, 6, 8);
            ctx.fillRect(step ? x + 2 : x - 6, y - 8, 6, 8);
        }

        // Head & Headband
        ctx.fillStyle = '#262b44';
        ctx.fillRect(x - 9, y - 38, 18, 13);
        ctx.fillStyle = '#e43b44';
        ctx.fillRect(x - 9, y - 35, 18, 3);
        // Eyes
        ctx.fillStyle = '#fee761';
        ctx.fillRect(x - 2, y - 32, 9, 4);
        ctx.fillStyle = '#000';
        ctx.fillRect(x + 2, y - 32, 2, 4);

        // Shield aura
        if (hasShield) {
            ctx.strokeStyle = '#2ce8f5';
            ctx.lineWidth = 2;
            ctx.strokeRect(x - 14, y - 42, 28, 44);
        }
    }

    function drawTitleScreen() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        // Moon
        ctx.fillStyle = '#fee761';
        ctx.beginPath();
        ctx.arc(340, 55, 24, 0, Math.PI * 2);
        ctx.fill();

        // Rooftop
        ctx.fillStyle = '#262b44';
        ctx.fillRect(0, GROUND_Y, 420, 45);
        ctx.fillStyle = '#5a6988';
        ctx.fillRect(0, GROUND_Y, 420, 4);

        drawPixelNinja(70, GROUND_Y, 0);

        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 18px Rubik';
        ctx.textAlign = 'center';
        ctx.fillText('קפוץ מעל מלכודות וחסל שדים!', 210, 115);
    }

    function loop() {
        if (!running) return;
        frameCount++;
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Night sky & Retro Moon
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

        // Rooftop tiles scrolling
        ctx.fillStyle = '#262b44';
        ctx.fillRect(0, GROUND_Y, 420, 45);
        ctx.fillStyle = '#5a6988';
        ctx.fillRect(0, GROUND_Y, 420, 4);
        ctx.fillStyle = '#181425';
        for (let i = -(frameCount * speed) % 30; i < 420; i += 30) {
            ctx.fillRect(i, GROUND_Y + 4, 3, 41);
        }

        // Ninja Physics
        ninja.y += ninja.vy;
        if (ninja.y < GROUND_Y) {
            ninja.vy += 0.55;
        } else {
            ninja.y = GROUND_Y;
            ninja.vy = 0;
            ninja.jumps = 0;
        }
        drawPixelNinja(ninja.x, ninja.y, frameCount);

        // Shurikens
        for (let i = shurikens.length - 1; i >= 0; i--) {
            let s = shurikens[i];
            s.x += 9;
            ctx.fillStyle = '#2ce8f5';
            ctx.fillRect(s.x - 6, s.y - 2, 12, 4);
            ctx.fillRect(s.x - 2, s.y - 6, 4, 12);
            if (s.x > 430) shurikens.splice(i, 1);
        }

        // Spawn Enemies & Spikes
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
                // Pixel Spike Trap
                ctx.fillStyle = '#c0cbdc';
                ctx.beginPath();
                ctx.moveTo(o.x - 10, GROUND_Y);
                ctx.lineTo(o.x, GROUND_Y - 20);
                ctx.lineTo(o.x + 10, GROUND_Y);
                ctx.fill();
            } else {
                // Retro Oni Demon
                ctx.fillStyle = '#b55088';
                ctx.fillRect(o.x - 11, o.y - 26, 22, 24);
                ctx.fillStyle = '#fee761';
                ctx.fillRect(o.x - 7, o.y - 20, 4, 4);
                ctx.fillRect(o.x + 3, o.y - 20, 4, 4);
                // Horns
                ctx.fillStyle = '#fff';
                ctx.fillRect(o.x - 9, o.y - 31, 3, 5);
                ctx.fillRect(o.x + 6, o.y - 31, 3, 5);
            }

            // Shuriken hits Demon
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

            // Collision with Ninja
            if (Math.abs(ninja.x - o.x) < 14 && ninja.y > o.y - o.h + 4) {
                if (hasShield) {
                    hasShield = false;
                    document.getElementById('shieldStatus').textContent = 'כבוי';
                    updateUI();
                    obstacles.splice(i, 1);
                    showToast('💨 מגן העשן הציל אותך!');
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
                    ctx.fillText(`ניקוד: ${score}`, 210, 150);

                    document.getElementById('playControls').style.display = 'none';
                    document.getElementById('startBtn').style.display = 'block';
                    document.getElementById('startBtn').textContent = '🔄 שחק שוב';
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
