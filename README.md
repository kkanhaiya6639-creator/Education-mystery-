<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Education mystery — Premium Indian Exam Preparation</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;800;900&family=Noto+Sans+Devanagari:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-navy: #060b19;
      --bg-card: #0d162d;
      --bg-card-2: #121e3d;
      --border-soft: rgba(255, 255, 255, 0.08);
      --border-gold: rgba(250, 204, 21, 0.45);
      --electric-blue: #2563eb;
      --electric-cyan: #06b6d4;
      --purple: #7c3aed;
      --teal: #14b8a6;
      --gold: #facc15;
      --gold-deep: #eab308;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --success: #22c55e;
      --danger: #ef4444;
      --warning: #f59e0b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: 'Plus Jakarta Sans', 'Noto Sans Devanagari', sans-serif;
      background: radial-gradient(circle at top right, rgba(37, 99, 235, 0.18), transparent 45%),
                  radial-gradient(circle at top left, rgba(124, 58, 237, 0.16), transparent 42%),
                  var(--bg-navy);
      color: var(--text-main);
      min-height: 100vh;
      padding-bottom: 96px;
      line-height: 1.5;
    }

    .app-shell {
      max-width: 980px;
      margin: 0 auto;
      padding: 12px 14px 24px;
    }

    /* Top Header */
    .top-header {
      position: sticky;
      top: 0;
      z-index: 40;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 12px;
      border-radius: 18px;
      background: rgba(10, 18, 38, 0.9);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border-soft);
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 9px;
      min-width: 0;
      flex: 1 1 auto;
    }

    .brand-logo-wrap {
      width: 42px;
      height: 42px;
      border-radius: 13px;
      background: linear-gradient(135deg, rgba(37, 99, 235, 0.25), rgba(124, 58, 237, 0.25));
      border: 1px solid rgba(250, 204, 21, 0.5);
      display: grid;
      place-items: center;
      flex-shrink: 0;
      box-shadow: 0 0 16px rgba(37, 99, 235, 0.35);
    }

    .brand-titles {
      min-width: 0;
    }

    .brand-name {
      font-family: 'Montserrat', 'Plus Jakarta Sans', sans-serif;
      font-weight: 900;
      font-size: 16px;
      letter-spacing: 0.6px;
      background: linear-gradient(90deg, #ffffff 0%, #93c5fd 48%, #facc15 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1.1;
      white-space: nowrap;
    }

    .brand-tag {
      font-size: 10px;
      color: var(--text-muted);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .lang-btn {
      background: rgba(20, 184, 166, 0.14);
      border: 1px solid rgba(20, 184, 166, 0.4);
      color: #5eead4;
      font-weight: 700;
      font-size: 11px;
      padding: 6px 9px;
      border-radius: 11px;
      cursor: pointer;
      white-space: nowrap;
    }

    .icon-btn {
      position: relative;
      width: 34px;
      height: 34px;
      border-radius: 11px;
      border: 1px solid var(--border-soft);
      background: var(--bg-card-2);
      color: var(--text-main);
      display: grid;
      place-items: center;
      cursor: pointer;
      flex-shrink: 0;
    }

    .icon-btn:hover {
      border-color: rgba(56, 189, 248, 0.5);
    }

    .notif-dot {
      position: absolute;
      top: 5px;
      right: 5px;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 8px var(--gold);
    }

    /* Founder & Director Banner */
    .director-banner {
      margin-top: 14px;
      border-radius: 24px;
      padding: 18px;
      background: linear-gradient(135deg, #0f1f4b 0%, #241554 52%, #0b2d3a 100%);
      border: 1px solid rgba(250, 204, 21, 0.35);
      box-shadow: 0 18px 40px rgba(2, 6, 23, 0.65);
      position: relative;
      overflow: hidden;
    }

    .director-banner::before {
      content: "";
      position: absolute;
      width: 220px;
      height: 220px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(250, 204, 21, 0.16), transparent 70%);
      right: -50px;
      top: -50px;
      pointer-events: none;
    }

    .director-grid {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 16px;
      position: relative;
      z-index: 1;
    }

    .director-photo-box {
      width: 96px;
      height: 96px;
      border-radius: 22px;
      border: 2.5px solid var(--gold);
      background: linear-gradient(135deg, #1d4ed8, #7c3aed);
      overflow: hidden;
      display: grid;
      place-items: center;
      flex-shrink: 0;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.45);
    }

    .director-photo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .director-meta {
      flex: 1 1 260px;
    }

    .director-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      font-weight: 700;
      color: var(--gold);
      background: rgba(250, 204, 21, 0.12);
      border: 1px solid rgba(250, 204, 21, 0.35);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 6px;
    }

    .director-name {
      font-size: 22px;
      font-weight: 800;
      color: #ffffff;
      line-height: 1.2;
    }

    .director-sub {
      font-size: 13px;
      color: #cbd5e1;
      margin-top: 3px;
    }

    .director-loc {
      font-size: 12px;
      color: #5eead4;
      margin-top: 4px;
      font-weight: 600;
    }

    .director-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    /* Buttons */
    .btn {
      border: none;
      border-radius: 12px;
      padding: 9px 14px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: transform 0.15s ease, opacity 0.2s ease, box-shadow 0.2s ease;
    }

    .btn:active {
      transform: scale(0.97);
    }

    .btn-gold {
      background: linear-gradient(135deg, #fde047, #eab308);
      color: #090d16;
      box-shadow: 0 6px 18px rgba(234, 179, 8, 0.32);
    }

    .btn-primary {
      background: linear-gradient(135deg, #3b82f6, #6366f1);
      color: #ffffff;
    }

    .btn-teal {
      background: linear-gradient(135deg, #14b8a6, #0284c7);
      color: #ffffff;
    }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.07);
      color: var(--text-main);
      border: 1px solid var(--border-soft);
    }

    /* Sections & Cards */
    .section {
      margin-top: 18px;
    }

    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
    }

    .section-title {
      font-size: 15px;
      font-weight: 800;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .section-badge {
      font-size: 11px;
      color: var(--gold);
      background: rgba(250, 204, 21, 0.1);
      border: 1px solid rgba(250, 204, 21, 0.25);
      padding: 2px 8px;
      border-radius: 999px;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: 18px;
      padding: 14px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 10px;
    }

    @media (max-width: 720px) {
      .grid-4 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 480px) {
      .grid-2 {
        grid-template-columns: 1fr;
      }
      .brand-name {
        font-size: 14px;
      }
    }

    .board-card, .class-card, .sub-card {
      background: var(--bg-card-2);
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      padding: 12px;
      cursor: pointer;
      transition: all 0.2s ease;
      text-align: left;
      width: 100%;
      color: var(--text-main);
    }

    .board-card:hover, .class-card:hover, .sub-card:hover {
      border-color: rgba(56, 189, 248, 0.5);
      transform: translateY(-2px);
    }

    .board-card.active, .class-card.active, .sub-card.active {
      border-color: var(--gold);
      background: linear-gradient(145deg, rgba(37, 99, 235, 0.22), rgba(124, 58, 237, 0.2));
      box-shadow: 0 0 20px rgba(250, 204, 21, 0.16);
    }

    .board-top {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .board-emblem {
      width: 38px;
      height: 38px;
      border-radius: 11px;
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 12px;
      flex-shrink: 0;
    }

    .search-input {
      width: 100%;
      padding: 11px 14px;
      border-radius: 14px;
      border: 1px solid var(--border-soft);
      background: var(--bg-card);
      color: var(--text-main);
      font-size: 13px;
      outline: none;
    }

    .search-input:focus {
      border-color: var(--electric-cyan);
    }

    .pill-tabs {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 4px;
      margin-bottom: 12px;
    }

    .tab-chip {
      padding: 7px 12px;
      border-radius: 999px;
      border: 1px solid var(--border-soft);
      background: var(--bg-card-2);
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    .tab-chip.active {
      background: linear-gradient(135deg, var(--electric-blue), var(--purple));
      color: #ffffff;
      border-color: transparent;
    }

    .test-item {
      display: flex;
      flex-direction: column;
      gap: 10px;
      background: var(--bg-card-2);
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      padding: 13px;
    }

    .test-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .tag {
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.06);
      color: #e2e8f0;
      font-size: 11px;
      font-weight: 600;
    }

    .tag-teal {
      background: rgba(20, 184, 166, 0.16);
      color: #5eead4;
    }

    .tag-gold {
      background: rgba(250, 204, 21, 0.16);
      color: var(--gold);
    }

    .progress-bar {
      width: 100%;
      height: 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.08);
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--teal), var(--electric-blue), var(--gold));
      transition: width 0.25s ease;
    }

    /* Test Runner Modal / Box */
    .runner-box {
      background: #091124;
      border: 1px solid rgba(56, 189, 248, 0.35);
      border-radius: 20px;
      padding: 16px;
      margin-top: 12px;
    }

    .runner-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    .timer-pill {
      padding: 5px 11px;
      border-radius: 999px;
      background: rgba(239, 68, 68, 0.16);
      border: 1px solid rgba(239, 68, 68, 0.4);
      color: #fca5a5;
      font-weight: 800;
      font-size: 12px;
    }

    .option-btn {
      width: 100%;
      text-align: left;
      padding: 11px 13px;
      border-radius: 13px;
      border: 1px solid var(--border-soft);
      background: var(--bg-card);
      color: var(--text-main);
      font-size: 13px;
      cursor: pointer;
      margin-top: 8px;
      transition: all 0.15s ease;
    }

    .option-btn:hover {
      border-color: rgba(56, 189, 248, 0.5);
    }

    .option-btn.selected {
      border-color: var(--gold);
      background: rgba(250, 204, 21, 0.14);
    }

    .q-nav {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin: 12px 0;
    }

    .q-dot {
      width: 30px;
      height: 30px;
      border-radius: 9px;
      border: 1px solid var(--border-soft);
      background: var(--bg-card-2);
      color: var(--text-main);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }

    .q-dot.current {
      border-color: var(--gold);
      box-shadow: 0 0 10px rgba(250, 204, 21, 0.4);
    }

    .q-dot.answered {
      background: rgba(20, 184, 166, 0.25);
      border-color: var(--teal);
    }

    /* Stats */
    .stat-box {
      background: var(--bg-card-2);
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      padding: 12px;
    }

    .stat-val {
      font-size: 20px;
      font-weight: 800;
      color: var(--gold);
    }

    .stat-lbl {
      font-size: 11px;
      color: var(--text-muted);
    }

    /* Fixed Bottom Navigation */
    .bottom-nav {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      z-index: 50;
      background: rgba(8, 14, 30, 0.95);
      backdrop-filter: blur(16px);
      border-top: 1px solid var(--border-soft);
      padding: 6px 10px 10px;
    }

    .nav-inner {
      max-width: 980px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      align-items: center;
      gap: 4px;
    }

    .nav-item {
      background: none;
      border: none;
      color: var(--text-muted);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 3px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      padding: 4px 2px;
    }

    .nav-item.active {
      color: #60a5fa;
    }

    .pass-fab-wrap {
      display: flex;
      justify-content: center;
      position: relative;
      top: -16px;
    }

    .pass-fab {
      width: 58px;
      height: 58px;
      border-radius: 50%;
      border: 2.5px solid #fef08a;
      background: linear-gradient(145deg, #facc15, #d97706);
      color: #090d16;
      font-weight: 900;
      font-size: 11px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 8px 26px rgba(250, 204, 21, 0.45);
    }

    /* Toast & Modal */
    .toast {
      position: fixed;
      bottom: 88px;
      left: 50%;
      transform: translateX(-50%);
      background: #111c38;
      color: #ffffff;
      border: 1px solid rgba(250, 204, 21, 0.5);
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      z-index: 80;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
      display: none;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.78);
      backdrop-filter: blur(6px);
      z-index: 70;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 480px;
      background: var(--bg-card);
      border: 1px solid var(--border-gold);
      border-radius: 22px;
      padding: 18px;
      max-height: 85vh;
      overflow-y: auto;
    }

    .view-panel {
      display: none;
    }

    .view-panel.active {
      display: block;
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- TOP HEADER -->
    <header class="top-header">
      <div class="brand-group">
        <div class="brand-logo-wrap" aria-hidden="true">
          <svg width="26" height="26" viewBox="0 0 32 32" fill="none">
            <path d="M16 3L27 7.5V16.2C27 22.8 22.3 27.6 16 29.5C9.7 27.6 5 22.8 5 16.2V7.5L16 3Z" fill="url(#epGrad)" stroke="#FACC15" stroke-width="1.6"/>
            <path d="M10.5 16.5L14.5 20.5L22 12.5" stroke="#FFFFFF" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>
            <defs>
              <linearGradient id="epGrad" x1="5" y1="3" x2="27" y2="29" gradientUnits="userSpaceOnUse">
                <stop stop-color="#2563EB"/>
                <stop offset="1" stop-color="#7C3AED"/>
              </linearGradient>
            </defs>
          </svg>
        </div>
        <div class="brand-titles">
          <div class="brand-name">EXAM PRO</div>
          <div class="brand-tag" id="headerTagline">Smart Board Prep • 10th &amp; 12th</div>
        </div>
      </div>

      <div class="header-actions">
        <button class="lang-btn" id="langToggleBtn" type="button" title="Switch Language">हिंदी / EN</button>
        <button class="icon-btn" id="searchFocusBtn" type="button" aria-label="Search">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/>
          </svg>
        </button>
        <button class="icon-btn" id="notifBtn" type="button" aria-label="Notifications">
          <span class="notif-dot"></span>
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
            <path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/>
            <path d="M13.73 21a2 2 0 0 1-3.46 0"/>
          </svg>
        </button>
      </div>
    </header>

    <!-- FOUNDER & DIRECTOR PROFILE BANNER -->
    <section class="director-banner" aria-label="Founder and Director">
      <div class="director-grid">
        <div class="director-photo-box" id="directorPhotoBox">
          <span id="directorInitials" style="font-size:28px;font-weight:900;color:#fde047;">KK</span>
        </div>
        <div class="director-meta">
          <div class="director-pill">★ Founder &amp; Director • Exam Pro</div>
          <div class="director-name">Kanhaiya Kumar</div>
          <div class="director-sub">Founder &amp; Director • Exam Pro</div>
          <div class="director-loc">📍 Begusarai, Bihar</div>
          <div class="director-actions">
            <label class="btn btn-gold" for="directorPhotoInput">📷 Upload Photo</label>
            <input type="file" id="directorPhotoInput" accept="image/*" style="display:none;" />
            <button class="btn btn-primary" type="button" onclick="openPassModal()">✦ Test Pass</button>
          </div>
        </div>
      </div>
    </section>

    <!-- HOME VIEW -->
    <main id="view-home" class="view-panel active">
      <!-- Welcome & Search -->
      <section class="section">
        <div class="card">
          <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;margin-bottom:10px;">
            <div>
              <div style="font-size:17px;font-weight:800;" id="welcomeTitle">Welcome back, Student!</div>
              <div style="font-size:12px;color:var(--text-muted);" id="activeContextText">
                Board: Bihar Board (BSEB) • Class: Class 10th – Matric
              </div>
            </div>
            <span class="tag tag-gold" id="netStatusBadge">● Online</span>
          </div>
          <input type="search" id="globalSearchInput" class="search-input" placeholder="Search exams, subjects, chapters, PYQs..." />
        </div>
      </section>

      <!-- 2. SELECT YOUR BOARD -->
      <section class="section">
        <div class="section-head">
          <h2 class="section-title">🏛️ Select Your Board</h2>
          <span class="section-badge">4 State Boards</span>
        </div>
        <div class="grid-4" id="boardGrid"></div>
      </section>

      <!-- 3. SELECT YOUR CLASS -->
      <section class="section">
        <div class="section-head">
          <h2 class="section-title">🎓 Select Your Class</h2>
          <span class="section-badge" id="selectedBoardLabel">Bihar Board (BSEB)</span>
        </div>
        <div class="grid-2" id="classGrid"></div>
      </section>

      <!-- HOME DASHBOARD HIGHLIGHTS -->
      <section class="section">
        <div class="section-head">
          <h2 class="section-title">📚 Subjects &amp; Study Hub</h2>
          <span class="section-badge" id="selectedClassLabel">Class 10th – Matric</span>
        </div>
        <div class="grid-4" id="subjectGrid"></div>
      </section>

      <section class="section">
        <div class="grid-2">
          <div class="card">
            <div style="font-weight:800;font-size:14px;margin-bottom:8px;">🗓️ Upcoming &amp; Latest Tests</div>
            <div id="upcomingList" style="display:flex;flex-direction:column;gap:8px;font-size:12px;"></div>
          </div>
          <div class="card">
            <div style="font-weight:800;font-size:14px;margin-bottom:8px;">📖 PYQs, Notes &amp; Daily Practice</div>
            <div id="studyHubList" style="display:flex;flex-direction:column;gap:8px;font-size:12px;"></div>
          </div>
        </div>
      </section>

      <!-- PERFORMANCE SNAPSHOT ON HOME -->
      <section class="section">
        <div class="section-head">
          <h2 class="section-title">📊 Performance &amp; Progress</h2>
          <button class="btn btn-ghost" type="button" onclick="switchView('performance')">Full Analytics →</button>
        </div>
        <div class="grid-4" id="homeStatsGrid"></div>
      </section>
    </main>

    <!-- EXAMS VIEW -->
    <section id="view-exams" class="view-panel section">
      <div class="section-head">
        <h2 class="section-title">📝 Tests &amp; Exam Center</h2>
        <span class="section-badge" id="examsFilterBadge">All Categories</span>
      </div>

      <div class="pill-tabs" id="categoryTabs">
        <button class="tab-chip active" data-cat="All" type="button">All Tests</button>
        <button class="tab-chip" data-cat="Online Mock Tests" type="button">Online Mock Tests</button>
        <button class="tab-chip" data-cat="Chapter-wise Tests" type="button">Chapter-wise Tests</button>
        <button class="tab-chip" data-cat="Subject-wise Tests" type="button">Subject-wise Tests</button>
        <button class="tab-chip" data-cat="Previous Year Papers" type="button">Previous Year Papers</button>
        <button class="tab-chip" data-cat="Practice Sets" type="button">Practice Sets</button>
        <button class="tab-chip" data-cat="Important Questions" type="button">Important Questions</button>
      </div>

      <div class="grid-2" id="testsListContainer"></div>

      <!-- ACTIVE MCQ TEST RUNNER -->
      <div id="testRunnerContainer"></div>
    </section>

    <!-- OFFLINE VIEW -->
    <section id="view-offline" class="view-panel section">
      <div class="section-head">
        <h2 class="section-title">📥 Offline Downloads &amp; Sync</h2>
        <button class="btn btn-teal" type="button" onclick="syncOfflineResults()">↻ Sync Results</button>
      </div>
      <div class="card" style="margin-bottom:12px;">
        <div style="font-size:12px;color:var(--text-muted);">
          Downloaded tests stay saved locally on your device. You can attempt or continue them without internet, and sync scores when online.
        </div>
      </div>
      <div class="grid-2" id="offlineTestsContainer"></div>
    </section>

    <!-- PERFORMANCE VIEW -->
    <section id="view-performance" class="view-panel section">
      <div class="section-head">
        <h2 class="section-title">📈 Performance Dashboard</h2>
        <span class="section-badge">Analytics</span>
      </div>
      <div class="grid-4" id="perfStatsGrid"></div>

      <div class="grid-2" style="margin-top:12px;">
        <div class="card">
          <div style="font-weight:800;font-size:14px;margin-bottom:10px;">Subject-wise Accuracy</div>
          <div id="subjectPerfBars" style="display:flex;flex-direction:column;gap:10px;"></div>
        </div>
        <div class="card">
          <div style="font-weight:800;font-size:14px;margin-bottom:10px;">Improvement Suggestions</div>
          <div id="improvementTips" style="display:flex;flex-direction:column;gap:8px;font-size:12px;"></div>
        </div>
      </div>

      <div class="card" style="margin-top:12px;">
        <div style="font-weight:800;font-size:14px;margin-bottom:10px;">Previous Test History</div>
        <div id="testHistoryList" style="display:flex;flex-direction:column;gap:8px;font-size:12px;"></div>
      </div>
    </section>

    <!-- PROFILE VIEW -->
    <section id="view-profile" class="view-panel section">
      <div class="card">
        <div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px;">
          <div>
            <div style="font-size:18px;font-weight:800;" id="studentNameDisplay">Aarav Kumar</div>
            <div style="font-size:12px;color:var(--text-muted);" id="studentAccountInfo">Student ID: EP-2026-104 • Begusarai, Bihar</div>
            <div style="font-size:12px;color:#5eead4;margin-top:4px;" id="studentBoardClassInfo">Board: Bihar Board (BSEB) | Class: Class 10th – Matric</div>
          </div>
          <button class="btn btn-gold" type="button" onclick="openPassModal()">👑 Exam Pro Pass</button>
        </div>
      </div>

      <div class="grid-2" style="margin-top:12px;">
        <div class="card">
          <div style="font-weight:800;font-size:14px;margin-bottom:8px;">🛟 Help &amp; Support</div>
          <p style="font-size:12px;color:var(--text-muted);margin-bottom:10px;">
            Need help with exams, test pass, or offline downloads? Reach out to Exam Pro Support Desk.
          </p>
          <button class="btn btn-primary" type="button" onclick="showToast('Support Ticket opened: support@exampro.in')">Contact Support</button>
        </div>
        <div class="card">
          <div style="font-weight:800;font-size:14px;margin-bottom:8px;">❓ FAQ</div>
          <p style="font-size:12px;color:var(--text-muted);">
            <strong>Q: Can I attempt downloaded tests offline?</strong><br/>
            A: Yes, download any eligible test and open it anytime in the Offline tab without internet.
          </p>
        </div>
      </div>

      <div class="grid-2" style="margin-top:12px;">
        <div class="card">
          <div style="font-weight:800;font-size:14px;margin-bottom:8px;">🔒 Privacy Policy</div>
          <p style="font-size:12px;color:var(--text-muted);">
            Your selected board, class, test progress, and offline tests are stored locally in your browser. No social follower tracking is used.
          </p>
        </div>
        <div class="card" style="display:flex;flex-direction:column;justify-content:space-between;">
          <div>
            <div style="font-weight:800;font-size:14px;margin-bottom:8px;">🚪 Session</div>
            <p style="font-size:12px;color:var(--text-muted);">Reset current session state or log out safely.</p>
          </div>
          <div style="margin-top:10px;">
            <button class="btn btn-ghost" type="button" onclick="handleLogout()">Logout</button>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- TEST PASS MODAL -->
  <div class="modal-backdrop" id="passModal">
    <div class="modal-card">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;">
        <div style="font-size:17px;font-weight:800;color:var(--gold);">👑 EXAM PRO TEST PASS</div>
        <button class="btn btn-ghost" type="button" onclick="closePassModal()">✕</button>
      </div>
      <p style="font-size:12px;color:var(--text-muted);margin-bottom:12px;">
        Unlock unlimited Mock Tests, Chapter-wise Tests, PYQs, and Offline Test Downloads across BSEB, UPMSP, JAC &amp; MPBSE.
      </p>
      <div style="display:flex;flex-direction:column;gap:8px;margin-bottom:14px;">
        <div class="card" style="padding:10px;background:var(--bg-card-2);">
          <div style="font-weight:700;font-size:13px;">✓ All 4 State Boards (10th &amp; 12th)</div>
          <div style="font-size:11px;color:var(--text-muted);">Complete syllabus coverage with instant solutions</div>
        </div>
        <div class="card" style="padding:10px;background:var(--bg-card-2);">
          <div style="font-weight:700;font-size:13px;">✓ Unlimited Offline Test Packs</div>
          <div style="font-size:11px;color:var(--text-muted);">Download &amp; practice anytime without data</div>
        </div>
      </div>
      <button class="btn btn-gold" style="width:100%;justify-content:center;" type="button" id="activatePassBtn" onclick="activatePass()">
        Activate Exam Pro Pass
      </button>
    </div>
  </div>

  <!-- FIXED BOTTOM NAVIGATION -->
  <nav class="bottom-nav" aria-label="Bottom Navigation">
    <div class="nav-inner">
      <button class="nav-item active" id="nav-home" type="button" onclick="switchView('home')">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1">
          <path d="M3 10.5L12 3l9 7.5V20a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1v-9.5z"/>
        </svg>
        <span>Home</span>
      </button>

      <button class="nav-item" id="nav-exams" type="button" onclick="switchView('exams')">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1">
          <path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2"/>
          <rect x="9" y="3" width="6" height="4" rx="1"/>
          <path d="M9 12h6M9 16h4"/>
        </svg>
        <span>Exams</span>
      </button>

      <div class="pass-fab-wrap">
        <button class="pass-fab" type="button" onclick="openPassModal()" aria-label="Test Pass">
          <span style="font-size:14px;line-height:1;">👑</span>
          <span>Pass</span>
        </button>
      </div>

      <button class="nav-item" id="nav-offline" type="button" onclick="switchView('offline')">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1">
          <path d="M12 3v12m0 0l-4-4m4 4l4-4"/>
          <path d="M4 17v2a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-2"/>
        </svg>
        <span>Offline</span>
      </button>

      <button class="nav-item" id="nav-profile" type="button" onclick="switchView('profile')">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1">
          <circle cx="12" cy="8" r="4"/>
          <path d="M4 20c0-4 3.6-6 8-6s8 2 8 6"/>
        </svg>
        <span>Profile</span>
      </button>
    </div>
  </nav>

  <div class="toast" id="toastBox"></div>

  <script>
    const STORAGE_KEY = 'exam_pro_state_v1';

    const BOARDS = [
      { id: 'BSEB', name: 'Bihar Board (BSEB)', short: 'BSEB', color: '#f59e0b' },
      { id: 'UPMSP', name: 'UP Board (UPMSP)', short: 'UPMSP', color: '#3b82f6' },
      { id: 'JAC', name: 'Jharkhand Board (JAC)', short: 'JAC', color: '#14b8a6' },
      { id: 'MPBSE', name: 'Madhya Pradesh Board (MPBSE)', short: 'MPBSE', color: '#a855f7' }
    ];

    const CLASSES = [
      { id: '10th', title: 'Class 10th – Matric', subtitle: 'Board Objective & Concept Prep' },
      { id: '12th', title: 'Class 12th – Intermediate', subtitle: 'Science, Arts & Commerce Prep' }
    ];

    const SUBJECTS_BY_CLASS = {
      '10th': ['Mathematics', 'Science', 'Social Science', 'Hindi & English'],
      '12th': ['Physics & Chemistry', 'Biology & Maths', 'History & Pol. Sci.', 'Accountancy & Eco.']
    };

    const TESTS_CATALOG = [
      {
        id: 't1',
        title: 'Full Syllabus Mock Test – Set 01',
        category: 'Online Mock Tests',
        subject: 'Mathematics',
        classes: ['10th', '12th'],
        durationSec: 300,
        offlineEnabled: true,
        questions: [
          { q: 'What is the value of sin²θ + cos²θ for any real angle θ?', opts: ['0', '1', '2', 'tan θ'], ans: 1 },
          { q: 'Which of the following is a prime number?', opts: ['15', '21', '29', '39'], ans: 2 },
          { q: 'If x + 5 = 12, what is the value of x?', opts: ['5', '6', '7', '8'], ans: 2 }
        ]
      },
      {
        id: 't2',
        title: 'Light, Reflection & Refraction – Chapter Test',
        category: 'Chapter-wise Tests',
        subject: 'Science',
        classes: ['10th', '12th'],
        durationSec: 240,
        offlineEnabled: true,
        questions: [
          { q: 'Which mirror is used as a rear-view mirror in vehicles?', opts: ['Plane mirror', 'Concave mirror', 'Convex mirror', 'Parabolic mirror'], ans: 2 },
          { q: 'SI unit of power of a lens is:', opts: ['Watt', 'Dioptre', 'Joule', 'Tesla'], ans: 1 },
          { q: 'Speed of light in vacuum is approximately:', opts: ['3 × 10⁸ m/s', '3 × 10⁵ m/s', '1.5 × 10⁸ m/s', '3 × 10⁶ m/s'], ans: 0 }
        ]
      },
      {
        id: 't3',
        title: 'Previous Year Board Paper – Objective Drill',
        category: 'Previous Year Papers',
        subject: 'Social Science',
        classes: ['10th', '12th'],
        durationSec: 360,
        offlineEnabled: true,
        questions: [
          { q: 'Who is known as the Father of the Indian Constitution?', opts: ['Mahatma Gandhi', 'Dr. B. R. Ambedkar', 'Jawaharlal Nehru', 'Rajendra Prasad'], ans: 1 },
          { q: 'Which river is known as the lifeline of Bihar?', opts: ['Kosi', 'Ganga', 'Son', 'Gandak'], ans: 1 }
        ]
      },
      {
        id: 't4',
        title: 'High-Yield Important Questions Pack',
        category: 'Important Questions',
        subject: 'Hindi & English',
        classes: ['10th', '12th'],
        durationSec: 180,
        offlineEnabled: true,
        questions: [
          { q: 'Choose the correct synonym of "Diligent":', opts: ['Lazy', 'Hardworking', 'Careless', 'Weak'], ans: 1 },
          { q: '"सूर्योदय" का सही संधि-विच्छेद क्या है?', opts: ['सूर्य + उदय', 'सूर्यो + दय', 'सूर + योदय', 'सूर्य + ओदय'], ans: 0 }
        ]
      },
      {
        id: 't5',
        title: 'Live Speed Practice Set – Mixed MCQs',
        category: 'Practice Sets',
        subject: 'Mathematics',
        classes: ['10th', '12th'],
        durationSec: 200,
        offlineEnabled: false,
        questions: [
          { q: 'LCM of 12 and 18 is:', opts: ['24', '36', '54', '72'], ans: 1 },
          { q: 'Value of 2³ × 2² is:', opts: ['2⁵', '2⁶', '4⁶', '8²'], ans: 0 }
        ]
      }
    ];

    const defaultState = {
      lang: 'EN',
      board: 'BSEB',
      classId: '10th',
      subject: 'Mathematics',
      category: 'All',
      search: '',
      passActive: false,
      directorPhoto: '',
      downloads: {}, // testId -> { test, downloadedAt, progress, answers, currentIdx, completed, unsyncedScore }
      history: [
        { id: 'h1', title: 'Science Concept Check', subject: 'Science', score: 80, correct: 4, total: 5, synced: true, date: 'Today' },
        { id: 'h2', title: 'Maths Formula Practice', subject: 'Mathematics', score: 90, correct: 9, total: 10, synced: true, date: 'Yesterday' }
      ],
      activeRunner: null // { test, answers, idx, timeLeft, isOffline }
    };

    let state = loadState();
    let timerInterval = null;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(defaultState);
        return { ...structuredClone(defaultState), ...JSON.parse(raw) };
      } catch {
        return structuredClone(defaultState);
      }
    }

    function saveState() {
      try {
        const toSave = { ...state, activeRunner: null };
        localStorage.setItem(STORAGE_KEY, JSON.stringify(toSave));
      } catch {}
    }

    function showToast(msg) {
      const el = document.getElementById('toastBox');
      el.textContent = msg;
      el.style.display = 'block';
      clearTimeout(el._t);
      el._t = setTimeout(() => { el.style.display = 'none'; }, 2400);
    }

    function switchView(viewName) {
      document.querySelectorAll('.view-panel').forEach(p => p.classList.remove('active'));
      const target = document.getElementById('view-' + viewName);
      if (target) target.classList.add('active');

      document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
      const navBtn = document.getElementById('nav-' + viewName);
      if (navBtn) navBtn.classList.add('active');

      if (viewName === 'offline') renderOffline();
      if (viewName === 'performance') renderPerformance();
      if (viewName === 'exams') renderTests();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function renderDirectorPhoto() {
      const box = document.getElementById('directorPhotoBox');
      if (state.directorPhoto) {
        box.innerHTML = `<img src="${state.directorPhoto}" alt="Kanhaiya Kumar" />`;
      } else {
        box.innerHTML = `<span style="font-size:28px;font-weight:900;color:#fde047;">KK</span>`;
      }
    }

    document.getElementById('directorPhotoInput').addEventListener('change', (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        state.directorPhoto = reader.result;
        saveState();
        renderDirectorPhoto();
        showToast('Director photo updated!');
      };
      reader.readAsDataURL(file);
    });

    function renderBoardsAndClasses() {
      const boardGrid = document.getElementById('boardGrid');
      boardGrid.innerHTML = BOARDS.map(b => {
        const active = state.board === b.id ? 'active' : '';
        return `
          <button type="button" class="board-card ${active}" onclick="selectBoard('${b.id}')">
            <div class="board-top">
              <div class="board-emblem" style="background:${b.color}22;color:${b.color};border:1px solid ${b.color}66;">${b.short}</div>
              <div>
                <div style="font-weight:800;font-size:13px;">${b.name}</div>
                <div style="font-size:11px;color:var(--text-muted);">10th &amp; 12th</div>
              </div>
            </div>
          </button>
        `;
      }).join('');

      const classGrid = document.getElementById('classGrid');
      classGrid.innerHTML = CLASSES.map(c => {
        const active = state.classId === c.id ? 'active' : '';
        return `
          <button type="button" class="class-card ${active}" onclick="selectClass('${c.id}')">
            <div style="font-weight:800;font-size:14px;">${c.title}</div>
            <div style="font-size:12px;color:var(--text-muted);margin-top:2px;">${c.subtitle}</div>
          </button>
        `;
      }).join('');

      const boardObj = BOARDS.find(x => x.id === state.board) || BOARDS[0];
      const classObj = CLASSES.find(x => x.id === state.classId) || CLASSES[0];
      document.getElementById('selectedBoardLabel').textContent = boardObj.name;
      document.getElementById('selectedClassLabel').textContent = classObj.title;
      document.getElementById('activeContextText').textContent = `Board: ${boardObj.name} • Class: ${classObj.title}`;
      document.getElementById('studentBoardClassInfo').textContent = `Board: ${boardObj.name} | Class: ${classObj.title}`;

      renderSubjects();
      renderHomeFeed();
      renderTests();
    }

    function selectBoard(id) {
      state.board = id;
      saveState();
      renderBoardsAndClasses();
      showToast(`Selected ${id}`);
    }

    function selectClass(id) {
      state.classId = id;
      const subs = SUBJECTS_BY_CLASS[id] || [];
      if (!subs.includes(state.subject)) state.subject = subs[0];
      saveState();
      renderBoardsAndClasses();
      showToast(`Selected Class ${id}`);
    }

    function renderSubjects() {
      const subs = SUBJECTS_BY_CLASS[state.classId] || SUBJECTS_BY_CLASS['10th'];
      const grid = document.getElementById('subjectGrid');
      grid.innerHTML = subs.map(s => {
        const active = state.subject === s ? 'active' : '';
        return `
          <button type="button" class="sub-card ${active}" onclick="selectSubject('${s.replace(/'/g, "\\'")}')">
            <div style="font-weight:800;font-size:13px;">${s}</div>
            <div style="font-size:11px;color:var(--text-muted);margin-top:3px;">MCQs • PYQs • Notes</div>
          </button>
        `;
      }).join('');
    }

    function selectSubject(sub) {
      state.subject = sub;
      saveState();
      renderSubjects();
      renderTests();
      switchView('exams');
    }

    function renderHomeFeed() {
      const upcoming = document.getElementById('upcomingList');
      upcoming.innerHTML = TESTS_CATALOG.slice(0, 3).map(t => `
        <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;padding:8px;border-radius:12px;background:var(--bg-card-2);">
          <div>
            <div style="font-weight:700;">${t.title}</div>
            <div style="font-size:11px;color:var(--text-muted);">${t.category} • ${Math.round(t.durationSec / 60)} min</div>
          </div>
          <button class="btn btn-primary" type="button" onclick="startTest('${t.id}', false)">Start</button>
        </div>
      `).join('');

      const study = document.getElementById('studyHubList');
      const items = [
        { label: 'Previous Year Question Bank (2018–2026)', tag: 'PYQ' },
        { label: 'Chapter-wise Formula & Revision Notes', tag: 'Notes' },
        { label: 'Daily Practice Question of the Day', tag: 'Daily' }
      ];
      study.innerHTML = items.map(it => `
        <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;padding:8px;border-radius:12px;background:var(--bg-card-2);">
          <span style="font-weight:600;">${it.label}</span>
          <span class="tag tag-teal">${it.tag}</span>
        </div>
      `).join('');

      renderStatsBoxes('homeStatsGrid');
    }

    function getFilteredTests() {
      const q = (state.search || '').trim().toLowerCase();
      return TESTS_CATALOG.filter(t => {
        const matchCat = state.category === 'All' || t.category === state.category;
        const matchSearch = !q || t.title.toLowerCase().includes(q) || t.subject.toLowerCase().includes(q) || t.category.toLowerCase().includes(q);
        return matchCat && matchSearch;
      });
    }

    function renderTests() {
      const list = getFilteredTests();
      const container = document.getElementById('testsListContainer');
      document.getElementById('examsFilterBadge').textContent = state.category;

      if (!list.length) {
        container.innerHTML = `<div class="card">No tests match your current filter.</div>`;
        return;
      }

      container.innerHTML = list.map(t => {
        const dl = state.downloads[t.id];
        const dlBtn = t.offlineEnabled
          ? (dl
              ? `<button class="btn btn-teal" type="button" onclick="switchView('offline')">✓ Downloaded</button>`
              : `<button class="btn btn-ghost" type="button" onclick="downloadTest('${t.id}')">⬇ Download</button>`)
          : `<span class="tag">Online Only</span>`;

        return `
          <div class="test-item">
            <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;">
              <div style="font-weight:800;font-size:14px;">${t.title}</div>
              <span class="tag tag-gold">${t.category}</span>
            </div>
            <div class="test-meta">
              <span>📘 ${t.subject}</span>
              <span>•</span>
              <span>❓ ${t.questions.length} MCQs</span>
              <span>•</span>
              <span>⏱ ${Math.round(t.durationSec / 60)} min</span>
            </div>
            <div style="display:flex;flex-wrap:wrap;gap:8px;">
              <button class="btn btn-primary" type="button" onclick="startTest('${t.id}', false)">Start Test</button>
              ${dlBtn}
            </div>
          </div>
        `;
      }).join('');
    }

    function downloadTest(testId) {
      const test = TESTS_CATALOG.find(x => x.id === testId);
      if (!test || !test.offlineEnabled) return;

      state.downloads[testId] = {
        test: structuredClone(test),
        downloadedAt: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
        progress: 100,
        answers: {},
        currentIdx: 0,
        completed: false,
        unsyncedScore: null
      };
      saveState();
      renderTests();
      renderOffline();
      showToast(`"${test.title}" saved offline!`);
    }

    function renderOffline() {
      const container = document.getElementById('offlineTestsContainer');
      const entries = Object.values(state.downloads);

      if (!entries.length) {
        container.innerHTML = `
          <div class="card" style="grid-column:1/-1;">
            <div style="font-weight:700;margin-bottom:4px;">No Offline Tests Downloaded Yet</div>
            <div style="font-size:12px;color:var(--text-muted);">Go to Exams and click "Download" on any offline-enabled test to use it without internet.</div>
          </div>
        `;
        return;
      }

      container.innerHTML = entries.map(entry => {
        const t = entry.test;
        const answeredCount = Object.keys(entry.answers || {}).length;
        const pct = Math.round((answeredCount / t.questions.length) * 100);
        const statusLabel = entry.completed
          ? (entry.unsyncedScore !== null ? 'Completed • Pending Sync' : 'Completed & Synced')
          : (answeredCount > 0 ? `In Progress (${answeredCount}/${t.questions.length})` : 'Ready Offline');

        return `
          <div class="test-item">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
              <div style="font-weight:800;font-size:14px;">${t.title}</div>
              <span class="tag tag-teal">${statusLabel}</span>
            </div>
            <div class="test-meta">
              <span>${t.subject} • ${t.questions.length} MCQs • Saved ${entry.downloadedAt}</span>
            </div>
            <div class="progress-bar"><div class="progress-fill" style="width:${entry.completed ? 100 : pct}%;"></div></div>
            <div style="display:flex;flex-wrap:wrap;gap:8px;">
              <button class="btn btn-primary" type="button" onclick="startTest('${t.id}', true)">
                ${answeredCount > 0 && !entry.completed ? 'Continue' : 'Open'}
              </button>
              <button class="btn btn-ghost" type="button" onclick="deleteOfflineTest('${t.id}')">Delete</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function deleteOfflineTest(testId) {
      delete state.downloads[testId];
      saveState();
      renderOffline();
      renderTests();
      showToast('Offline test removed');
    }

    function syncOfflineResults() {
      let syncedCount = 0;
      Object.values(state.downloads).forEach(entry => {
        if (entry.unsyncedScore !== null && entry.unsyncedScore !== undefined) {
          state.history.unshift({
            id: 'sync_' + Date.now() + '_' + entry.test.id,
            title: entry.test.title + ' (Offline)',
            subject: entry.test.subject,
            score: entry.unsyncedScore.score,
            correct: entry.unsyncedScore.correct,
            total: entry.unsyncedScore.total,
            synced: true,
            date: 'Synced Just Now'
          });
          entry.unsyncedScore = null;
          syncedCount++;
        }
      });
      saveState();
      renderOffline();
      renderPerformance();
      showToast(syncedCount ? `Synced ${syncedCount} offline result(s)!` : 'All results are already up to date.');
    }

    function startTest(testId, isOffline) {
      switchView('exams');
      const sourceTest = isOffline && state.downloads[testId]
        ? state.downloads[testId].test
        : TESTS_CATALOG.find(x => x.id === testId);
      if (!sourceTest) return;

      const savedDl = state.downloads[testId];
      state.activeRunner = {
        test: sourceTest,
        answers: isOffline && savedDl ? { ...savedDl.answers } : {},
        idx: isOffline && savedDl ? (savedDl.currentIdx || 0) : 0,
        timeLeft: sourceTest.durationSec,
        isOffline: Boolean(isOffline),
        submitted: false
      };

      clearInterval(timerInterval);
      timerInterval = setInterval(() => {
        if (!state.activeRunner || state.activeRunner.submitted) return;
        state.activeRunner.timeLeft--;
        if (state.activeRunner.timeLeft <= 0) {
          submitActiveTest();
        } else {
          const el = document.getElementById('runnerTimer');
          if (el) el.textContent = formatTime(state.activeRunner.timeLeft);
        }
      }, 1000);

      renderRunner();
      document.getElementById('testRunnerContainer').scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function formatTime(sec) {
      const m = Math.floor(sec / 60);
      const s = sec % 60;
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    function renderRunner() {
      const wrap = document.getElementById('testRunnerContainer');
      const r = state.activeRunner;
      if (!r) {
        wrap.innerHTML = '';
        return;
      }

      if (r.submitted) {
        const total = r.test.questions.length;
        let correct = 0;
        const analysisHtml = r.test.questions.map((q, i) => {
          const picked = r.answers[i];
          const isRight = picked === q.ans;
          if (isRight) correct++;
          return `
            <div style="padding:10px;border-radius:12px;background:var(--bg-card);border:1px solid ${isRight ? 'rgba(34,197,94,0.4)' : 'rgba(239,68,68,0.4)'};margin-top:8px;">
              <div style="font-weight:700;font-size:12px;">Q${i + 1}. ${q.q}</div>
              <div style="font-size:11px;margin-top:4px;color:${isRight ? '#86efac' : '#fca5a5'};">
                Your Answer: ${picked !== undefined ? q.opts[picked] : 'Not Answered'} ${isRight ? '✓' : '✕'}
              </div>
              ${!isRight ? `<div style="font-size:11px;color:#5eead4;">Correct Answer: ${q.opts[q.ans]}</div>` : ''}
            </div>
          `;
        }).join('');

        const pct = Math.round((correct / total) * 100);
        wrap.innerHTML = `
          <div class="runner-box">
            <div style="font-size:17px;font-weight:800;color:var(--gold);">Test Result: ${pct}% (${correct}/${total})</div>
            <div style="font-size:12px;color:var(--text-muted);margin-top:2px;">
              ${r.isOffline ? 'Saved offline & queued for sync.' : 'Recorded to your performance dashboard.'}
            </div>
            ${analysisHtml}
            <div style="margin-top:12px;display:flex;gap:8px;">
              <button class="btn btn-primary" type="button" onclick="state.activeRunner=null;renderRunner();switchView('performance');">View Performance</button>
              <button class="btn btn-ghost" type="button" onclick="state.activeRunner=null;renderRunner();">Close</button>
            </div>
          </div>
        `;
        return;
      }

      const q = r.test.questions[r.idx];
      const dots = r.test.questions.map((_, i) => {
        const cls = ['q-dot'];
        if (i === r.idx) cls.push('current');
        if (r.answers[i] !== undefined) cls.push('answered');
        return `<button type="button" class="${cls.join(' ')}" onclick="jumpQuestion(${i})">${i + 1}</button>`;
      }).join('');

      wrap.innerHTML = `
        <div class="runner-box">
          <div class="runner-top">
            <div>
              <div style="font-weight:800;font-size:15px;">${r.test.title}</div>
              <div style="font-size:11px;color:var(--text-muted);">${r.isOffline ? 'Offline Mode' : 'Online Test'} • Question ${r.idx + 1} of ${r.test.questions.length}</div>
            </div>
            <div class="timer-pill" id="runnerTimer">${formatTime(r.timeLeft)}</div>
          </div>

          <div class="q-nav">${dots}</div>

          <div style="font-size:14px;font-weight:700;margin-top:6px;">Q${r.idx + 1}. ${q.q}</div>
          <div>
            ${q.opts.map((opt, oi) => `
              <button type="button" class="option-btn ${r.answers[r.idx] === oi ? 'selected' : ''}" onclick="chooseOption(${oi})">
                <strong>${String.fromCharCode(65 + oi)}.</strong> ${opt}
              </button>
            `).join('')}
          </div>

          <div style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:8px;margin-top:14px;">
            <div style="display:flex;gap:8px;">
              <button class="btn btn-ghost" type="button" ${r.idx === 0 ? 'disabled' : ''} onclick="jumpQuestion(${r.idx - 1})">← Previous</button>
              <button class="btn btn-ghost" type="button" ${r.idx === r.test.questions.length - 1 ? 'disabled' : ''} onclick="jumpQuestion(${r.idx + 1})">Next →</button>
            </div>
            <button class="btn btn-gold" type="button" onclick="submitActiveTest()">Submit Test</button>
          </div>
        </div>
      `;
    }

    function chooseOption(oi) {
      const r = state.activeRunner;
      if (!r || r.submitted) return;
      r.answers[r.idx] = oi;
      if (r.isOffline && state.downloads[r.test.id]) {
        state.downloads[r.test.id].answers = { ...r.answers };
        state.downloads[r.test.id].currentIdx = r.idx;
        saveState();
      }
      renderRunner();
    }

    function jumpQuestion(newIdx) {
      const r = state.activeRunner;
      if (!r || newIdx < 0 || newIdx >= r.test.questions.length) return;
      r.idx = newIdx;
      if (r.isOffline && state.downloads[r.test.id]) {
        state.downloads[r.test.id].currentIdx = newIdx;
        saveState();
      }
      renderRunner();
    }

    function submitActiveTest() {
      const r = state.activeRunner;
      if (!r || r.submitted) return;
      r.submitted = true;
      clearInterval(timerInterval);

      const total = r.test.questions.length;
      let correct = 0;
      r.test.questions.forEach((q, i) => {
        if (r.answers[i] === q.ans) correct++;
      });
      const score = Math.round((correct / total) * 100);

      if (r.isOffline && state.downloads[r.test.id]) {
        state.downloads[r.test.id].completed = true;
        state.downloads[r.test.id].answers = { ...r.answers };
        state.downloads[r.test.id].unsyncedScore = { score, correct, total };
      } else {
        state.history.unshift({
          id: 'res_' + Date.now(),
          title: r.test.title,
          subject: r.test.subject,
          score,
          correct,
          total,
          synced: true,
          date: 'Just Now'
        });
      }

      saveState();
      renderRunner();
      renderPerformance();
      renderOffline();
      showToast(`Test submitted! Score: ${score}%`);
    }

    function renderStatsBoxes(targetId) {
      const totalTests = state.history.length;
      const avgScore = totalTests
        ? Math.round(state.history.reduce((acc, x) => acc + x.score, 0) / totalTests)
        : 0;
      const highScore = totalTests
        ? Math.max(...state.history.map(x => x.score))
        : 0;
      const offlineCount = Object.keys(state.downloads).length;

      document.getElementById(targetId).innerHTML = `
        <div class="stat-box"><div class="stat-val">${totalTests}</div><div class="stat-lbl">Tests Attempted</div></div>
        <div class="stat-box"><div class="stat-val">${avgScore}%</div><div class="stat-lbl">Average Score</div></div>
        <div class="stat-box"><div class="stat-val">${highScore}%</div><div class="stat-lbl">Highest Score</div></div>
        <div class="stat-box"><div class="stat-val">${offlineCount}</div><div class="stat-lbl">Offline Saved</div></div>
      `;
    }

    function renderPerformance() {
      renderStatsBoxes('perfStatsGrid');

      const subs = SUBJECTS_BY_CLASS[state.classId] || SUBJECTS_BY_CLASS['10th'];
      document.getElementById('subjectPerfBars').innerHTML = subs.map((s, idx) => {
        const matched = state.history.filter(h => h.subject.toLowerCase().includes(s.split(' ')[0].toLowerCase()));
        const val = matched.length
          ? Math.round(matched.reduce((a, b) => a + b.score, 0) / matched.length)
          : [84, 78, 75, 82][idx % 4];
        return `
          <div>
            <div style="display:flex;justify-content:space-between;font-size:12px;font-weight:700;margin-bottom:4px;">
              <span>${s}</span><span>${val}%</span>
            </div>
            <div class="progress-bar"><div class="progress-fill" style="width:${val}%;"></div></div>
          </div>
        `;
      }).join('');

      document.getElementById('improvementTips').innerHTML = `
        <div style="padding:8px;border-radius:10px;background:var(--bg-card-2);">• Revise incorrect MCQs right after each mock test to lift accuracy above 85%.</div>
        <div style="padding:8px;border-radius:10px;background:var(--bg-card-2);">• Download chapter-wise tests for offline revision during commute or low-network hours.</div>
        <div style="padding:8px;border-radius:10px;background:var(--bg-card-2);">• Practice Previous Year Papers under timed countdown conditions.</div>
      `;

      document.getElementById('testHistoryList').innerHTML = state.history.map(h => `
        <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;padding:9px 11px;border-radius:12px;background:var(--bg-card-2);">
          <div>
            <div style="font-weight:700;">${h.title}</div>
            <div style="font-size:11px;color:var(--text-muted);">${h.subject} • ${h.correct}/${h.total} correct • ${h.date}</div>
          </div>
          <span class="tag tag-gold">${h.score}%</span>
        </div>
      `).join('');
    }

    function openPassModal() {
      const btn = document.getElementById('activatePassBtn');
      btn.textContent = state.passActive ? '✓ Exam Pro Pass Active' : 'Activate Exam Pro Pass';
      document.getElementById('passModal').classList.add('open');
    }

    function closePassModal() {
      document.getElementById('passModal').classList.remove('open');
    }

    function activatePass() {
      state.passActive = true;
      saveState();
      openPassModal();
      showToast('Exam Pro Pass activated!');
    }

    function handleLogout() {
      localStorage.removeItem(STORAGE_KEY);
      state = structuredClone(defaultState);
      renderDirectorPhoto();
      renderBoardsAndClasses();
      renderOffline();
      renderPerformance();
      switchView('home');
      showToast('Logged out & reset session');
    }

    function updateNetBadge() {
      const badge = document.getElementById('netStatusBadge');
      const online = navigator.onLine;
      badge.textContent = online ? '● Online' : '● Offline Mode';
      badge.className = online ? 'tag tag-gold' : 'tag tag-teal';
    }

    document.getElementById('langToggleBtn').addEventListener('click', () => {
      state.lang = state.lang === 'EN' ? 'HI' : 'EN';
      saveState();
      const isHi = state.lang === 'HI';
      document.getElementById('welcomeTitle').textContent = isHi ? 'वापसी पर स्वागत है, विद्यार्थी!' : 'Welcome back, Student!';
      document.getElementById('headerTagline').textContent = isHi ? 'बोर्ड परीक्षा तैयारी • 10वीं और 12वीं' : 'Smart Board Prep • 10th & 12th';
      showToast(isHi ? 'भाषा: हिंदी सक्रिय' : 'Language: English active');
    });

    document.getElementById('searchFocusBtn').addEventListener('click', () => {
      switchView('home');
      setTimeout(() => document.getElementById('globalSearchInput').focus(), 120);
    });

    document.getElementById('notifBtn').addEventListener('click', () => {
      showToast('New Board Mock Tests & Offline Packs available!');
    });

    document.getElementById('globalSearchInput').addEventListener('input', (e) => {
      state.search = e.target.value;
      renderTests();
    });

    document.getElementById('categoryTabs').addEventListener('click', (e) => {
      const btn = e.target.closest('.tab-chip');
      if (!btn) return;
      document.querySelectorAll('#categoryTabs .tab-chip').forEach(c => c.classList.remove('active'));
      btn.classList.add('active');
      state.category = btn.dataset.cat;
      renderTests();
    });

    window.addEventListener('online', updateNetBadge);
    window.addEventListener('offline', updateNetBadge);

    renderDirectorPhoto();
    renderBoardsAndClasses();
    renderOffline();
    renderPerformance();
    updateNetBadge();
  </script>
</body>
</html>
