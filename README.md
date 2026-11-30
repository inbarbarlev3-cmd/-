<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>יער המרפא - יומן תרופות ומשחק</title>
    <link href="https://fonts.googleapis.com/css2?family=Rubik:wght@400;500;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-night: #14191f;
            --bg-wood: #1d242b;
            --bg-card: #242d36;
            --lantern-gold: #eab308;
            --lantern-warm: #f59e0b;
            --forest-sage: #6ee7b7;
            --forest-moss: #34d399;
            --spirit-blue: #93c5fd;
            --berry-red: #fca5a5;
            --text-cream: #f3f4f6;
            --text-muted: #9ca3af;
            --border-warm: #374151;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Rubik', system-ui, sans-serif;
        }

        body {
            background-color: var(--bg-night);
            background-image: radial-gradient(circle at 50% 0%, #1f2b38 0%, #14191f 70%);
            color: var(--text-cream);
            padding-bottom: 90px;
            min-height: 100vh;
        }

        /* Classic Anime Warm Header */
        header {
            background: rgba(29, 36, 43, 0.92);
            border-bottom: 2px solid #333e4a;
            padding: 14px 18px;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 18px rgba(0, 0, 0, 0.35);
        }

        .header-inner {
            max-width: 600px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .spirit-header {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .spirit-portrait {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: radial-gradient(circle, #2d3b48 0%, #1a222a 100%);
            border: 2px solid var(--lantern-gold);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 14px rgba(234, 179, 8, 0.25);
        }

        .title-box h1 {
            font-size: 1.15rem;
            font-weight: 800;
            color: #fef3c7;
        }

        .title-box p {
            font-size: 0.78rem;
            color: var(--text-muted);
        }

        .dew-counter {
            background: rgba(234, 179, 8, 0.14);
            border: 1px solid rgba(234, 179, 8, 0.45);
            padding: 6px 14px;
            border-radius: 20px;
            font-weight: 700;
            font-size: 0.9rem;
            color: #fde68a;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        /* Tabs */
        .tabs {
            display: flex;
            max-width: 600px;
            margin: 14px auto 18px;
            padding: 0 16px;
            gap: 10px;
        }

        .tab-btn {
            flex: 1;
            padding: 12px;
            background: var(--bg-wood);
            border: 1px solid var(--border-warm);
            border-radius: 14px;
            color: var(--text-muted);
            font-weight: 700;
            font-size: 0.95rem;
            cursor: pointer;
            transition: all 0.2s;
        }

        .tab-btn.active {
            background: var(--bg-card);
            border-color: var(--lantern-gold);
            color: #fef3c7;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 0 16px;
        }

        .view { display: none; }
        .view.active { display: block; animation: fadeIn 0.3s ease; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Column Bar Chart */
        .chart-card {
            background: var(--bg-wood);
            border: 1px solid var(--border-warm);
            border-radius: 18px;
            padding: 18px;
            margin-bottom: 20px;
            box-shadow: 0 6px 20px rgba(0,0,0,0.25);
        }

        .chart-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
        }

        .chart-top h2 {
            font-size: 1rem;
            font-weight: 700;
            color: #fef3c7;
        }

        .chart-pill {
            font-size: 0.78rem;
            background: rgba(110, 231, 183, 0.15);
            color: var(--forest-sage);
            padding: 4px 10px;
            border-radius: 12px;
            font-weight: 600;
        }

        .columns-area {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
            height: 135px;
            align-items: end;
            border-bottom: 1px solid var(--border-warm);
            padding-bottom: 10px;
        }

        .col-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            height: 100%;
            justify-content: flex-end;
        }

        .col-num {
            font-size: 0.75rem;
            color: var(--text-muted);
            margin-bottom: 6px;
            font-weight: 600;
        }

        .col-bar-bg {
            width: 36px;
            height: 90px;
            background: #151a20;
            border-radius: 10px;
            position: relative;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            border: 1px solid #2d3742;
        }

        .col-planned {
            width: 100%;
            background: rgba(234, 179, 8, 0.2);
            position: absolute;
            bottom: 0;
            transition: height 0.4s ease;
        }

        .col-done {
            width: 100%;
            background: linear-gradient(180deg, #fde047, #eab308);
            position: relative;
            z-index: 2;
            transition: height 0.4s ease;
            border-radius: 6px 6px 0 0;
        }

        .col-labels {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
            text-align: center;
            margin-top: 10px;
        }

        .col-lbl {
            font-size: 0.8rem;
            font-weight: 600;
            color: var(--text-muted);
        }

        /* Medication Cards */
        .med-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .med-card {
            background: var(--bg-wood);
            border: 1px solid var(--border-warm);
            border-radius: 16px;
            padding: 14px;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: all 0.2s;
        }

        .med-card.taken {
            opacity: 0.65;
            background: #181e24;
            border-color: rgba(110, 231, 183, 0.3);
        }

        .med-card.taken .med-name {
            text-decoration: line-through;
            color: var(--text-muted);
        }

        .time-badge {
            background: var(--bg-card);
            border: 1px solid #3f4b59;
            color: #fde68a;
            font-weight: 700;
            font-size: 0.92rem;
            padding: 7px 11px;
            border-radius: 12px;
            min-width: 64px;
            text-align: center;
        }

        .med-info {
            flex: 1;
            min-width: 0;
        }

        .med-name {
            font-weight: 700;
            font-size: 1.05rem;
            margin-bottom: 3px;
        }

        .med-notes {
            font-size: 0.82rem;
            color: var(--text-muted);
        }

        .stock-tag {
            display: inline-block;
            font-size: 0.72rem;
            padding: 2px 8px;
            border-radius: 8px;
            background: var(--bg-card);
            color: var(--text-muted);
            margin-top: 6px;
        }

        .stock-tag.low {
            background: rgba(252, 165, 165, 0.15);
            color: var(--berry-red);
            font-weight: 700;
        }

        .card-btns {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .btn-small {
            width: 34px;
            height: 34px;
            border-radius: 10px;
            background: var(--bg-card);
            border: 1px solid var(--border-warm);
            color: var(--text-muted);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
        }

        .btn-small:hover {
            color: #fff;
            border-color: var(--lantern-gold);
        }

        .btn-check {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            border: 2px solid var(--lantern-gold);
            background: rgba(234, 179, 8, 0.1);
            color: transparent;
            font-size: 1.15rem;
            font-weight: 800;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
        }

        .med-card.taken .btn-check {
            background: var(--forest-moss);
            border-color: var(--forest-moss);
            color: #064e3b;
        }

        .fab-add {
            position: fixed;
            bottom: 24px;
            left: 24px;
            background: linear-gradient(135deg, #f59e0b, #d97706);
            color: #14191f;
            border: none;
            border-radius: 16px;
            padding: 14px 22px;
            font-size: 0.95rem;
            font-weight: 800;
            box-shadow: 0 6px 20px rgba(217, 119, 6, 0.4);
            cursor: pointer;
            z-index: 90;
        }

        /* Classic Anime Forest Game */
        .game-box {
            background: var(--bg-wood);
            border: 1px solid var(--border-warm);
            border-radius: 18px;
            padding: 16px;
            text-align: center;
        }

        .game-top-bar {
            display: flex;
            justify-content: space-between;
            background: var(--bg-night);
            padding: 10px 14px;
            border-radius: 12px;
            margin-bottom: 12px;
            font-size: 0.88rem;
            border: 1px solid var(--border-warm);
        }

        canvas {
            background: #101715;
            border-radius: 14px;
            width: 100%;
            max-width: 380px;
            height: 380px;
            display: block;
            margin: 0 auto;
            border: 2px solid #374151;
            touch-action: none;
        }

        .dpad {
            display: grid;
            grid-template-columns: repeat(3, 56px);
            grid-template-rows: repeat(2, 50px);
            gap: 6px;
            justify-content: center;
            margin-top: 14px;
        }

        .dpad-btn {
            background: var(--bg-card);
            border: 1px solid var(--border-warm);
            color: #fef3c7;
            border-radius: 12px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            user-select: none;
        }

        .dpad-btn:active {
            background: var(--lantern-gold);
            color: #14191f;
        }

        .lantern-boost-btn {
            width: 100%;
            margin-top: 12px;
            padding: 11px;
            border-radius: 12px;
            border: 1px solid var(--lantern-gold);
            background: rgba(234, 179, 8, 0.15);
            color: #fde68a;
            font-weight: 700;
            cursor: pointer;
        }

        .lantern-boost-btn:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(10, 14, 18, 0.82);
            backdrop-filter: blur(4px);
            z-index: 200;
            align-items: center;
            justify-content: center;
            padding: 16px;
        }

        .modal.open { display: flex; }

        .modal-content {
            background: var(--bg-wood);
            border: 1px solid var(--border-warm);
            border-radius: 18px;
            padding: 20px;
            width: 100%;
            max-width: 400px;
        }

        .modal-content h2 {
            margin-bottom: 16px;
            font-size: 1.15rem;
            color: #fef3c7;
        }

        .form-group { margin-bottom: 12px; }

        .form-group label {
            display: block;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        .form-group input {
            width: 100%;
            padding: 10px 12px;
            background: var(--bg-night);
            border: 1px solid var(--border-warm);
            color: #fff;
            border-radius: 10px;
            font-size: 0.95rem;
        }

        .modal-buttons {
            display: flex;
            gap: 10px;
            margin-top: 16px;
        }

        .btn {
            flex: 1;
            padding: 11px;
            border: none;
            border-radius: 10px;
            font-weight: 700;
            cursor: pointer;
        }

        .btn-primary { background: var(--lantern-gold); color: #14191f; }
        .btn-secondary { background: var(--bg-card); color: var(--text-cream); }

        .toast {
            position: fixed;
            top: 80px;
            left: 50%;
            transform: translateX(-50%);
            background: #1e293b;
            border: 1px solid var(--lantern-gold);
            color: #fde68a;
            padding: 10px 18px;
            border-radius: 12px;
            font-size: 0.88rem;
            font-weight: 700;
            z-index: 300;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s;
        }

        .toast.show { opacity: 1; }
    </style>
</head>
<body>

<header>
    <div class="header-inner">
        <div class="spirit-header">
            <div class="spirit-portrait">
                <!-- Classic Anime Forest Spirit SVG -->
                <svg width="32" height="32" viewBox="0 0 64 64">
                    <path d="M22 14 L18 4 L27 11 Z" fill="#e5e7eb"/>
                    <path d="M42 14 L46 4 L37 11 Z" fill="#e5e7eb"/>
                    <ellipse cx="32" cy="36" rx="20" ry="22" fill="#f3f4f6"/>
                    <ellipse cx="32" cy="40" rx="13" ry="12" fill="#d1d5db"/>
                    <circle cx="24" cy="26" r="3" fill="#1f2937"/>
                    <circle cx="40" cy="26" r="3" fill="#1f2937"/>
                    <circle cx="25" cy="25" r="1" fill="#ffffff"/>
                    <circle cx="41" cy="25" r="1" fill="#ffffff"/>
                    <path d="M29 30 Q32 33 35 30" stroke="#1f2937" stroke-width="2" fill="none" stroke-linecap="round"/>
                    <path d="M32 6 Q38 2 41 8 Q35 11 32 6 Z" fill="#34d399"/>
                </svg>
            </div>
            <div class="title-box">
                <h1>יער המרפא</h1>
                <p id="dateSubtitle"></p>
            </div>
        </div>
        <div class="dew-counter" title="טיפות אור שנאספו מנטילת תרופות">
            🏮 <span id="dewDisplay">40</span>
        </div>
    </div>
</header>

<div class="tabs">
    <button class="tab-btn active" onclick="switchTab('meds')">🌿 תרופות וגרף</button>
    <button class="tab-btn" onclick="switchTab('game')">🏮 הרפתקת היער</button>
</div>

<div class="container">
    <!-- Medications & Bar Chart View -->
    <div id="medsView" class="view active">
        <div class="chart-card">
            <div class="chart-top">
                <h2>📊 גרף עמודות יומי</h2>
                <span id="progressPill" class="chart-pill">0 מתוך 0 נלקחו</span>
            </div>
            <div class="columns-area" id="columnsArea"></div>
            <div class="col-labels">
                <span class="col-lbl">בוקר</span>
                <span class="col-lbl">צהריים</span>
                <span class="col-lbl">ערב</span>
                <span class="col-lbl">לילה</span>
            </div>
        </div>

        <div id="medsContainer" class="med-list"></div>
        <button class="fab-add" onclick="openModal()">+ הוסף תרופה</button>
    </div>

    <!-- Classic Anime Forest Spirit Maze Game -->
    <div id="gameView" class="view">
        <div class="game-box">
            <div class="game-top-bar">
                <span>עשבי מרפא: <strong id="herbsScore" style="color:var(--forest-sage)">0</strong></span>
                <span>יער: <strong id="forestLevel" style="color:var(--lantern-gold)">1</strong></span>
            </div>

            <canvas id="forestCanvas" width="360" height="360"></canvas>

            <button id="lanternBtn" class="lantern-boost-btn" onclick="useLanternLight()">
                🏮 הדלק עששית קסם (מעלים צללים ל-8 שניות | עלות: 20 🏮)
            </button>

            <div class="dpad">
                <div></div>
                <button class="dpad-btn" onclick="moveSpirit(0, -1)">▲</button>
                <div></div>
                <button class="dpad-btn" onclick="moveSpirit(1, 0)">▶</button>
                <button class="dpad-btn" onclick="moveSpirit(0, 1)">▼</button>
                <button class="dpad-btn" onclick="moveSpirit(-1, 0)">◀</button>
            </div>
        </div>
    </div>
</div>

<!-- Add / Edit Modal -->
<div id="medModal" class="modal">
    <div class="modal-content">
        <h2 id="modalTitle">הוספת תרופה</h2>
        <input type="hidden" id="editMedId">
        <div class="form-group">
            <label>שם התרופה</label>
            <input type="text" id="medName" placeholder="לדוגמה: ויטמין D, אספירין...">
        </div>
        <div class="form-group">
            <label>שעת נטילה</label>
            <input type="time" id="medTime" value="08:00">
        </div>
        <div class="form-group">
            <label>הערות ומינון</label>
            <input type="text" id="medNotes" placeholder="לדוגמה: כדור 1 אחרי האוכל">
        </div>
        <div class="form-group">
            <label>כמות כדורים במלאי</label>
            <input type="number" id="medStock" value="30" min="0">
        </div>
        <div class="modal-buttons">
            <button class="btn btn-secondary" onclick="closeModal()">ביטול</button>
            <button class="btn btn-primary" onclick="saveMed()">שמור</button>
        </div>
    </div>
</div>

<div id="toast" class="toast"></div>

<script>
    let state = {
        meds: [],
        dew: 40,
        lastDate: new Date().toDateString()
    };

    function loadState() {
        const saved = localStorage.getItem('healingForestData');
        if (saved) {
            state = JSON.parse(saved);
        } else {
            state.meds = [
                { id: 1, name: 'ויטמין C', time: '08:00', notes: 'כדור 1 בבוקר', stock: 24, taken: false },
                { id: 2, name: 'מגנזיום', time: '13:30', notes: 'אחרי ארוחת צהריים', stock: 16, taken: false },
                { id: 3, name: 'אומגה 3', time: '20:00', notes: 'קפסולה 1 בערב', stock: 4, taken: false }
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
        localStorage.setItem('healingForestData', JSON.stringify(state));
        updateUI();
    }

    function showToast(msg) {
        const toast = document.getElementById('toast');
        toast.textContent = msg;
        toast.classList.add('show');
        setTimeout(() => toast.classList.remove('show'), 2500);
    }

    // --- Column Bar Chart ---
    function renderBarChart() {
        const slots = [
            { min: 5, max: 11, planned: 0, done: 0 },   // Morning
            { min: 12, max: 16, planned: 0, done: 0 },  // Noon
            { min: 17, max: 20, planned: 0, done: 0 },  // Evening
            { min: 21, max: 4, planned: 0, done: 0 }    // Night
        ];

        state.meds.forEach(m => {
            const hour = parseInt((m.time || '08:00').split(':')[0], 10);
            let s = slots[3];
            if (hour >= 5 && hour <= 11) s = slots[0];
            else if (hour >= 12 && hour <= 16) s = slots[1];
            else if (hour >= 17 && hour <= 20) s = slots[2];

            s.planned++;
            if (m.taken) s.done++;
        });

        const maxVal = Math.max(1, ...slots.map(s => s.planned));
        const area = document.getElementById('columnsArea');
        area.innerHTML = '';

        slots.forEach(s => {
            const pHeight = (s.planned / maxVal) * 100;
            const dHeight = (s.done / maxVal) * 100;

            area.innerHTML += `
                <div class="col-item">
                    <span class="col-num">${s.done}/${s.planned}</span>
                    <div class="col-bar-bg">
                        <div class="col-planned" style="height: ${pHeight}%"></div>
                        <div class="col-done" style="height: ${dHeight}%"></div>
                    </div>
                </div>
            `;
        });

        const doneCount = state.meds.filter(m => m.taken).length;
        document.getElementById('progressPill').textContent = `${doneCount} מתוך ${state.meds.length} נלקחו`;
    }

    function updateUI() {
        document.getElementById('dateSubtitle').textContent = new Date().toLocaleDateString('he-IL', {
            weekday: 'long', day: 'numeric', month: 'long'
        });
        document.getElementById('dewDisplay').textContent = state.dew;
        document.getElementById('lanternBtn').disabled = state.dew < 20 || lanternActive;

        renderBarChart();

        const sorted = [...state.meds].sort((a, b) => (a.time || '00:00').localeCompare(b.time || '00:00'));
        const container = document.getElementById('medsContainer');
        container.innerHTML = '';

        if (sorted.length === 0) {
            container.innerHTML = `<div style="text-align:center; padding:40px; color:var(--text-muted);">אין תרופות ברשימה.<br>לחץ על "+ הוסף תרופה" כדי להתחיל.</div>`;
        } else {
            sorted.forEach(med => {
                const isLow = med.stock <= 5;
                const card = document.createElement('div');
                card.className = `med-card ${med.taken ? 'taken' : ''}`;
                card.innerHTML = `
                    <div class="time-badge">${med.time || '08:00'}</div>
                    <div class="med-info">
                        <div class="med-name">${med.name}</div>
                        <div class="med-notes">${med.notes || 'ללא הערות'}</div>
                        <span class="stock-tag ${isLow ? 'low' : ''}">
                            ${isLow ? '⚠️ מלאי נמוך: ' : 'במלאי: '}${med.stock}
                        </span>
                    </div>
                    <div class="card-btns">
                        <button class="btn-small" onclick="openModal(${med.id})" title="ערוך שם או שעה">✏️</button>
                        <button class="btn-small" onclick="deleteMed(${med.id})" title="מחק">🗑️</button>
                        <button class="btn-check" onclick="toggleMed(${med.id})" title="סמן כנלקח">✓</button>
                    </div>
                `;
                container.appendChild(card);
            });
        }
    }

    function toggleMed(id) {
        const med = state.meds.find(m => m.id === id);
        if (!med) return;

        if (!med.taken) {
            med.taken = true;
            if (med.stock > 0) med.stock--;
            state.dew += 20;
            showToast('כל הכבוד! +20 🏮 אור עששית למשחק');
        } else {
            med.taken = false;
            med.stock++;
            state.dew = Math.max(0, state.dew - 20);
        }
        saveState();
    }

    function deleteMed(id) {
        if (confirm('למחוק תרופה זו?')) {
            state.meds = state.meds.filter(m => m.id !== id);
            saveState();
        }
    }

    function openModal(id = null) {
        const modal = document.getElementById('medModal');
        const title = document.getElementById('modalTitle');
        const editId = document.getElementById('editMedId');

        if (id) {
            const med = state.meds.find(m => m.id === id);
            if (!med) return;
            title.textContent = 'עריכת תרופה';
            editId.value = med.id;
            document.getElementById('medName').value = med.name;
            document.getElementById('medTime').value = med.time || '08:00';
            document.getElementById('medNotes').value = med.notes || '';
            document.getElementById('medStock').value = med.stock;
        } else {
            title.textContent = 'הוספת תרופה חדשה';
            editId.value = '';
            document.getElementById('medName').value = '';
            document.getElementById('medTime').value = '08:00';
            document.getElementById('medNotes').value = '';
            document.getElementById('medStock').value = '30';
        }
        modal.classList.add('open');
        document.getElementById('medName').focus();
    }

    function closeModal() {
        document.getElementById('medModal').classList.remove('open');
    }

    function saveMed() {
        const idVal = document.getElementById('editMedId').value;
        const name = document.getElementById('medName').value.trim();
        const time = document.getElementById('medTime').value || '08:00';
        const notes = document.getElementById('medNotes').value.trim();
        const stock = parseInt(document.getElementById('medStock').value) || 0;

        if (!name) {
            alert('נא להזין שם תרופה');
            return;
        }

        if (idVal) {
            const med = state.meds.find(m => m.id == idVal);
            if (med) {
                med.name = name;
                med.time = time;
                med.notes = notes;
                med.stock = stock;
            }
            showToast('התרופה עודכנה!');
        } else {
            state.meds.push({
                id: Date.now(),
                name,
                time,
                notes,
                stock,
                taken: false
            });
            showToast('התרופה נוספה!');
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
            inGame = false;
        } else {
            document.querySelectorAll('.tab-btn')[1].classList.add('active');
            document.getElementById('gameView').classList.add('active');
            inGame = true;
            drawForest();
        }
    }

    // --- Classic Anime Forest Spirit Maze Game ---
    const canvas = document.getElementById('forestCanvas');
    const ctx = canvas.getContext('2d');
    const GRID = 9;
    const TILE = canvas.width / GRID;

    let inGame = false;
    let level = 1;
    let herbsCollected = 0;
    let spirit = { x: 4, y: 4 };
    let trees = [];
    let herbs = [];
    let shadows = [];
    let lanternActive = false;

    function initForestLevel() {
        spirit = { x: 4, y: 4 };
        trees = [];
        herbs = [];
        shadows = [];

        // Place trees
        const treeCount = Math.min(18, 8 + level);
        while (trees.length < treeCount) {
            let tx = Math.floor(Math.random() * GRID);
            let ty = Math.floor(Math.random() * GRID);
            if ((tx === 4 && ty === 4) || isOccupied(tx, ty)) continue;
            trees.push({ x: tx, y: ty });
        }

        // Place glowing healing herbs
        const herbCount = 5 + Math.min(4, level);
        while (herbs.length < herbCount) {
            let hx = Math.floor(Math.random() * GRID);
            let hy = Math.floor(Math.random() * GRID);
            if ((hx === 4 && hy === 4) || isOccupied(hx, hy)) continue;
            herbs.push({ x: hx, y: hy });
        }

        // Place forest soot shadows
        const shadowCount = Math.min(4, 1 + Math.floor(level / 2));
        while (shadows.length < shadowCount) {
            let sx = Math.floor(Math.random() * GRID);
            let sy = Math.floor(Math.random() * GRID);
            if (Math.hypot(sx - 4, sy - 4) < 3 || isOccupied(sx, sy)) continue;
            shadows.push({ x: sx, y: sy });
        }

        document.getElementById('forestLevel').textContent = level;
        document.getElementById('herbsScore').textContent = herbsCollected;
    }

    function isOccupied(x, y) {
        return trees.some(t => t.x === x && t.y === y) ||
               herbs.some(h => h.x === x && h.y === y) ||
               shadows.some(s => s.x === x && s.y === y);
    }

    function useLanternLight() {
        if (state.dew < 20 || lanternActive) return;
        state.dew -= 20;
        lanternActive = true;
        saveState();
        showToast('🏮 העששית מאירה! הצללים נעלמו ל-8 שניות');
        drawForest();
        setTimeout(() => {
            lanternActive = false;
            updateUI();
            drawForest();
        }, 8000);
    }

    function moveSpirit(dx, dy) {
        if (!inGame) return;
        const nx = spirit.x + dx;
        const ny = spirit.y + dy;

        if (nx < 0 || nx >= GRID || ny < 0 || ny >= GRID) return;
        if (trees.some(t => t.x === nx && t.y === ny)) return;

        spirit.x = nx;
        spirit.y = ny;

        // Collect herb
        const hIdx = herbs.findIndex(h => h.x === nx && h.y === ny);
        if (hIdx !== -1) {
            herbs.splice(hIdx, 1);
            herbsCollected++;
            document.getElementById('herbsScore').textContent = herbsCollected;
            if (herbs.length === 0) {
                level++;
                showToast(`🌿 כל עשבי המרפא נאספו! עוברים ליער ${level}`);
                initForestLevel();
                drawForest();
                return;
            }
        }

        // Move shadows slightly toward spirit if lantern is off
        if (!lanternActive) {
            shadows.forEach(s => {
                if (Math.random() > 0.45) {
                    const sdx = Math.sign(spirit.x - s.x);
                    const sdy = Math.sign(spirit.y - s.y);
                    const tryX = s.x + (Math.random() > 0.5 ? sdx : 0);
                    const tryY = s.y + (tryX === s.x ? sdy : 0);
                    if (!trees.some(t => t.x === tryX && t.y === tryY)) {
                        s.x = tryX;
                        s.y = tryY;
                    }
                }
            });

            // Check shadow touch
            if (shadows.some(s => s.x === spirit.x && s.y === spirit.y)) {
                showToast('💨 צל היער תפס אותך! מתחילים את היער מחדש');
                initForestLevel();
            }
        }

        drawForest();
    }

    // Keyboard & Swipe support
    window.addEventListener('keydown', e => {
        if (!inGame) return;
        if (e.key === 'ArrowUp') moveSpirit(0, -1);
        if (e.key === 'ArrowDown') moveSpirit(0, 1);
        if (e.key === 'ArrowRight') moveSpirit(1, 0);
        if (e.key === 'ArrowLeft') moveSpirit(-1, 0);
    });

    let touchStartX = 0, touchStartY = 0;
    canvas.addEventListener('touchstart', e => {
        touchStartX = e.touches[0].clientX;
        touchStartY = e.touches[0].clientY;
    }, { passive: true });

    canvas.addEventListener('touchend', e => {
        const dx = e.changedTouches[0].clientX - touchStartX;
        const dy = e.changedTouches[0].clientY - touchStartY;
        if (Math.abs(dx) < 15 && Math.abs(dy) < 15) return;
        if (Math.abs(dx) > Math.abs(dy)) moveSpirit(dx > 0 ? 1 : -1, 0);
        else moveSpirit(0, dy > 0 ? 1 : -1);
    });

    function drawForest() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Soft forest floor grid
        for (let r = 0; r < GRID; r++) {
            for (let c = 0; c < GRID; c++) {
                ctx.fillStyle = (r + c) % 2 === 0 ? '#141d1a' : '#111916';
                ctx.fillRect(c * TILE, r * TILE, TILE, TILE);
            }
        }

        // Lantern warm aura around spirit
        const grad = ctx.createRadialGradient(
            spirit.x * TILE + TILE / 2, spirit.y * TILE + TILE / 2, 5,
            spirit.x * TILE + TILE / 2, spirit.y * TILE + TILE / 2, lanternActive ? 220 : 95
        );
        grad.addColorStop(0, lanternActive ? 'rgba(253, 224, 71, 0.28)' : 'rgba(234, 179, 8, 0.14)');
        grad.addColorStop(1, 'transparent');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // Draw Trees
        ctx.font = '26px system-ui';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        trees.forEach(t => {
            ctx.fillText('🌲', t.x * TILE + TILE / 2, t.y * TILE + TILE / 2);
        });

        // Draw Glowing Herbs
        herbs.forEach(h => {
            ctx.shadowBlur = 10;
            ctx.shadowColor = '#6ee7b7';
            ctx.fillText('🌿', h.x * TILE + TILE / 2, h.y * TILE + TILE / 2);
            ctx.shadowBlur = 0;
        });

        // Draw Soot Shadows (if lantern not active)
        if (!lanternActive) {
            shadows.forEach(s => {
                ctx.fillText('⚫', s.x * TILE + TILE / 2, s.y * TILE + TILE / 2);
            });
        }

        // Draw Classic Anime Spirit
        const cx = spirit.x * TILE + TILE / 2;
        const cy = spirit.y * TILE + TILE / 2;
        ctx.fillStyle = '#f3f4f6';
        ctx.beginPath();
        ctx.arc(cx, cy + 2, 13, 0, Math.PI * 2);
        ctx.fill();
        // Ears
        ctx.beginPath();
        ctx.moveTo(cx - 8, cy - 8); ctx.lineTo(cx - 10, cy - 17); ctx.lineTo(cx - 3, cy - 10);
        ctx.moveTo(cx + 8, cy - 8); ctx.lineTo(cx + 10, cy - 17); ctx.lineTo(cx + 3, cy - 10);
        ctx.fill();
        // Eyes
        ctx.fillStyle = '#1f2937';
        ctx.beginPath();
        ctx.arc(cx - 4, cy, 2, 0, Math.PI * 2);
        ctx.arc(cx + 4, cy, 2, 0, Math.PI * 2);
        ctx.fill();
    }

    loadState();
    initForestLevel();
    updateUI();
</script>
</body>
</html>
