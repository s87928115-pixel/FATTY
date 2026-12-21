<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3/3 前 70→65 公斤｜減脂日曆與熱量計算器</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans TC', 'system-ui', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    /* 自訂捲軸與細微過渡效果 */
    body {
      background-color: #f8fafc;
      color: #0f172a;
      -webkit-tap-highlight-color: transparent;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    .task-checkbox:checked + .task-content {
      text-decoration: line-through;
      color: #94a3b8;
    }
    .fade-in {
      animation: fadeIn 0.2s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="min-h-screen pb-24 sm:pb-12 antialiased selection:bg-emerald-200 selection:text-emerald-900">

  <!-- Toast 通知訊息容器 -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

  <!-- 自訂確認彈窗 (取代 window.confirm) -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl shadow-xl max-w-sm w-full p-6 fade-in">
      <h3 id="confirm-title" class="text-lg font-bold text-slate-800 mb-2">確認操作</h3>
      <p id="confirm-message" class="text-sm text-slate-600 mb-6 leading-relaxed"></p>
      <div class="flex justify-end gap-3">
        <button id="confirm-cancel" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-600 bg-slate-100 hover:bg-slate-200 transition">取消</button>
        <button id="confirm-ok" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 transition">確定執行</button>
      </div>
    </div>
  </div>

  <!-- 頂部儀表板 Header -->
  <header class="bg-slate-900 text-white pt-6 pb-8 px-4 sm:px-6 rounded-b-3xl shadow-lg">
    <div class="max-w-5xl mx-auto">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-6">
        <div>
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-300 text-xs font-semibold mb-2 border border-emerald-500/30">
            <span>🔥 10 週減脂計畫</span>
            <span>•</span>
            <span>嚴格無牛版</span>
          </div>
          <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight">3/3 前 70 → 65 kg 減脂日曆</h1>
        </div>
        <div class="flex items-center gap-3 bg-slate-800/80 border border-slate-700 rounded-2xl px-4 py-3 self-start sm:self-auto">
          <div class="text-center">
            <div class="text-xs text-slate-400">距離 2027/03/03</div>
            <div class="text-2xl font-black text-emerald-400"><span id="dash-countdown">--</span> <span class="text-xs font-medium text-slate-300">天</span></div>
          </div>
          <div class="h-8 w-px bg-slate-700"></div>
          <div class="text-center">
            <div class="text-xs text-slate-400">每日目標</div>
            <div class="text-sm font-bold text-white">1,650 <span class="text-xs font-normal text-slate-400">kcal</span></div>
            <div class="text-xs text-emerald-400 font-medium">蛋白質 110g</div>
          </div>
        </div>
      </div>

      <!-- 儀表板三張關鍵進度卡 -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <!-- 體重進度 -->
        <div class="bg-slate-800/70 border border-slate-700/80 rounded-2xl p-4">
          <div class="flex justify-between items-end mb-2">
            <span class="text-xs font-medium text-slate-400">目前體重 vs 目標 65.0 kg</span>
            <span id="dash-weight-text" class="text-lg font-bold text-white">70.0 <span class="text-xs font-normal text-slate-400">kg</span></span>
          </div>
          <div class="w-full bg-slate-700 rounded-full h-2.5 overflow-hidden">
            <div id="dash-weight-bar" class="bg-emerald-400 h-2.5 rounded-full transition-all duration-500" style="width: 0%"></div>
          </div>
          <div class="flex justify-between text-[11px] text-slate-400 mt-1.5">
            <span>起點 70.0 kg</span>
            <span id="dash-weight-diff" class="text-emerald-300 font-medium">還差 5.0 kg</span>
            <span>目標 65.0 kg</span>
          </div>
        </div>

        <!-- 今日任務完成率 -->
        <div class="bg-slate-800/70 border border-slate-700/80 rounded-2xl p-4">
          <div class="flex justify-between items-end mb-2">
            <span class="text-xs font-medium text-slate-400">選定日期任務完成率</span>
            <span id="dash-task-percent" class="text-lg font-bold text-emerald-400">0%</span>
          </div>
          <div class="w-full bg-slate-700 rounded-full h-2.5 overflow-hidden">
            <div id="dash-task-bar" class="bg-emerald-400 h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
          <div class="flex justify-between text-[11px] text-slate-400 mt-1.5">
            <span id="dash-task-date-label">今日進度</span>
            <span id="dash-task-count">0 / 0 項完成</span>
          </div>
        </div>

        <!-- 今日熱量攝取 -->
        <div class="bg-slate-800/70 border border-slate-700/80 rounded-2xl p-4">
          <div class="flex justify-between items-end mb-2">
            <span class="text-xs font-medium text-slate-400">當日熱量攝取</span>
            <span class="text-lg font-bold text-white"><span id="dash-cal-eaten">0</span> <span class="text-xs font-normal text-slate-400">/ 1,650 kcal</span></span>
          </div>
          <div class="w-full bg-slate-700 rounded-full h-2.5 overflow-hidden">
            <div id="dash-cal-bar" class="bg-emerald-400 h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
          <div class="flex justify-between text-[11px] text-slate-400 mt-1.5">
            <span id="dash-protein-text">蛋白質 0 / 110g</span>
            <span id="dash-cal-remain" class="text-emerald-300 font-medium">剩餘 1,650 kcal</span>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- 主內容區 -->
  <main class="max-w-5xl mx-auto px-4 sm:px-6 mt-6">
    <!-- 分頁導覽列 -->
    <nav class="flex bg-white p-1.5 rounded-2xl shadow-xs border border-slate-200 mb-6 sticky top-2 z-30">
      <button data-tab="daily" class="tab-btn flex-1 py-2.5 px-3 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 bg-slate-900 text-white shadow-xs">
        <span>✅</span><span>每日任務</span>
      </button>
      <button data-tab="calculator" class="tab-btn flex-1 py-2.5 px-3 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <span>🥗</span><span>熱量計算器</span>
      </button>
      <button data-tab="overview" class="tab-btn flex-1 py-2.5 px-3 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <span>📈</span><span>體重與總覽</span>
      </button>
    </nav>

    <!-- ==================== 分頁一：每日任務 ==================== -->
    <section id="tab-daily" class="tab-panel fade-in space-y-6">
      <!-- 日期選擇器卡片 -->
      <div class="bg-white rounded-2xl p-4 shadow-xs border border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-2 w-full sm:w-auto justify-between sm:justify-start">
          <button id="btn-prev-day" class="px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition active:scale-95">← 前一天</button>
          <button id="btn-today" class="px-3.5 py-2.5 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-bold text-sm transition active:scale-95">今天</button>
          <button id="btn-next-day" class="px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition active:scale-95">後一天 →</button>
        </div>
        <div class="flex items-center gap-3 w-full sm:w-auto justify-between sm:justify-end">
          <div class="text-left sm:text-right">
            <div id="daily-weekday-badge" class="text-xs font-bold text-emerald-600">星期一 • 居家肌力日</div>
            <div id="daily-week-info" class="text-xs text-slate-500">第 1 週</div>
          </div>
          <input type="date" id="date-picker" min="2026-12-21" max="2027-03-03" class="px-3 py-2 rounded-xl border border-slate-300 text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
        </div>
      </div>

      <!-- 兩欄式內容：飲食 + 運動與習慣 -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- 左欄：今日三餐飲食清單 -->
        <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200 flex flex-col">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h2 class="text-lg font-extrabold text-slate-800 flex items-center gap-2">🍽️ 今日無牛飲食清單</h2>
              <p id="daily-meal-summary" class="text-xs text-slate-500 mt-0.5">預估總計 1,620 kcal • 蛋白質 112g</p>
            </div>
            <button id="btn-sync-meals" class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-xs transition active:scale-95">
              同步已勾選至熱量
            </button>
          </div>
          <div id="daily-meals-list" class="space-y-3 flex-1"></div>
        </div>

        <!-- 右欄：今日運動課表 + 基礎習慣 -->
        <div class="space-y-6">
          <!-- 運動課表 -->
          <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
            <div class="flex items-center justify-between mb-4">
              <div>
                <h2 class="text-lg font-extrabold text-slate-800 flex items-center gap-2">🏋️ 今日運動課表</h2>
                <p id="daily-workout-subtitle" class="text-xs text-emerald-600 font-semibold mt-0.5"></p>
              </div>
              <span id="daily-workout-duration" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-bold"></span>
            </div>
            <div id="daily-workouts-list" class="space-y-3"></div>
          </div>

          <!-- 每日基礎習慣 -->
          <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
            <h2 class="text-lg font-extrabold text-slate-800 mb-3 flex items-center gap-2">💧 每日減脂基礎習慣</h2>
            <div id="daily-habits-list" class="space-y-2.5"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 分頁二：食物熱量計算器 ==================== -->
    <section id="tab-calculator" class="tab-panel hidden fade-in space-y-6">
      <!-- 當日熱量與蛋白質總覽條 -->
      <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-lg font-extrabold text-slate-800">📊 當日熱量追蹤 (<span id="calc-date-label"></span>)</h2>
            <p class="text-xs text-slate-500">建議區間 1,600–1,750 kcal • 目標 1,650 kcal • 蛋白質 110g</p>
          </div>
          <div class="flex items-center gap-2">
            <span id="calc-status-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700">控制良好</span>
            <button id="btn-clear-day-log" class="px-3 py-1.5 rounded-xl text-xs font-semibold text-rose-600 bg-rose-50 hover:bg-rose-100 transition">清空當日</button>
          </div>
        </div>
        <div class="grid grid-cols-3 gap-3 mb-3 text-center">
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
            <div class="text-xs text-slate-500">已攝取熱量</div>
            <div id="calc-total-kcal" class="text-xl font-black text-slate-800">0 <span class="text-xs font-normal">kcal</span></div>
          </div>
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
            <div class="text-xs text-slate-500">剩餘可用</div>
            <div id="calc-remain-kcal" class="text-xl font-black text-emerald-600">1,650 <span class="text-xs font-normal">kcal</span></div>
          </div>
          <div class="bg-slate-50 rounded-xl p-3 border border-slate-100">
            <div class="text-xs text-slate-500">總蛋白質</div>
            <div id="calc-total-protein" class="text-xl font-black text-slate-800">0 <span class="text-xs font-normal">/ 110g</span></div>
          </div>
        </div>
        <div class="w-full bg-slate-200 rounded-full h-3 overflow-hidden">
          <div id="calc-progress-bar" class="bg-emerald-500 h-3 rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- 左側 7 欄：食物資料庫搜尋與選取 -->
        <div class="lg:col-span-7 space-y-4">
          <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
            <div class="flex flex-col sm:flex-row gap-3 mb-4">
              <div class="relative flex-1">
                <input type="text" id="food-search" placeholder="搜尋無牛食物（例如：雞胸、鮭魚、地瓜、自助餐...）" class="w-full pl-9 pr-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <span class="absolute left-3 top-2.5 text-slate-400">🔍</span>
              </div>
              <div class="flex items-center gap-2">
                <span class="text-xs font-semibold text-slate-500 whitespace-nowrap">份數：</span>
                <select id="food-portion" class="px-3 py-2.5 rounded-xl border border-slate-300 text-sm font-bold text-slate-700 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
                  <option value="0.5">0.5 份</option>
                  <option value="1" selected>1 份</option>
                  <option value="1.5">1.5 份</option>
                  <option value="2">2 份</option>
                </select>
              </div>
            </div>

            <!-- 分類篩選按鈕 -->
            <div id="food-categories" class="flex gap-2 overflow-x-auto no-scrollbar pb-2 mb-3"></div>

            <!-- 食物列表 -->
            <div id="food-db-list" class="space-y-2 max-h-[420px] overflow-y-auto pr-1"></div>
          </div>

          <!-- 手動新增自訂食物 -->
          <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
            <h3 class="text-base font-extrabold text-slate-800 mb-3">➕ 手動新增自訂食物</h3>
            <form id="custom-food-form" class="space-y-3">
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                <input type="text" id="custom-name" required placeholder="食物名稱 (如: 煎虱目魚)" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <input type="number" id="custom-kcal" required min="0" max="5000" placeholder="熱量 (kcal)" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <input type="number" id="custom-protein" required min="0" max="300" step="0.5" placeholder="蛋白質 (g)" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <label class="inline-flex items-center gap-2 text-xs font-medium text-slate-600 cursor-pointer">
                  <input type="checkbox" id="custom-save-db" checked class="w-4 h-4 rounded text-emerald-600 focus:ring-emerald-500" />
                  同時存入「我的自訂食物」永久保存
                </label>
                <button type="submit" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-bold transition active:scale-95">
                  加入今日清單
                </button>
              </div>
            </form>
          </div>
        </div>

        <!-- 右側 5 欄：今日已吃清單 -->
        <div class="lg:col-span-5">
          <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200 sticky top-20">
            <h3 class="text-base font-extrabold text-slate-800 mb-3 flex items-center justify-between">
              <span>📝 今日已吃紀錄</span>
              <span id="calc-log-count" class="text-xs font-semibold text-slate-400">0 筆</span>
            </h3>
            <div id="today-food-log" class="space-y-2.5 max-h-[520px] overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 分頁三：體重紀錄與 10 週總覽 ==================== -->
    <section id="tab-overview" class="tab-panel hidden fade-in space-y-6">
      <!-- 體重輸入與趨勢圖 -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-4 bg-white rounded-2xl p-5 shadow-xs border border-slate-200 space-y-4">
          <h2 class="text-lg font-extrabold text-slate-800">⚖️ 記錄今日體重</h2>
          <form id="weight-form" class="space-y-3">
            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">日期</label>
              <input type="date" id="weight-date" min="2026-12-21" max="2027-03-03" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-500 mb-1">體重 (kg)</label>
              <input type="number" id="weight-value" step="0.1" min="40" max="150" placeholder="例如：69.4" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <button type="submit" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-xs transition active:scale-95">
              儲存體重紀錄
            </button>
          </form>

          <div class="pt-3 border-t border-slate-100">
            <h3 class="text-xs font-bold text-slate-500 mb-2">最近紀錄</h3>
            <div id="weight-history-list" class="space-y-1.5 max-h-48 overflow-y-auto pr-1"></div>
          </div>
        </div>

        <div class="lg:col-span-8 bg-white rounded-2xl p-5 shadow-xs border border-slate-200 flex flex-col">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-lg font-extrabold text-slate-800">📉 體重下降趨勢圖</h2>
              <p class="text-xs text-slate-500">起點 70.0 kg ➔ 目標 65.0 kg（每週 -0.5 kg）</p>
            </div>
            <div class="flex items-center gap-3 text-xs font-medium text-slate-500">
              <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500 inline-block"></span>實際體重</span>
              <span class="flex items-center gap-1"><span class="w-3 border-t-2 border-dashed border-rose-400 inline-block"></span>目標 65kg</span>
            </div>
          </div>
          <div id="chart-container" class="w-full flex-1 min-h-[260px] relative">
            <canvas id="weight-chart" class="w-full h-full block"></canvas>
          </div>
        </div>
      </div>

      <!-- 每週七天課表總覽 -->
      <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
        <h2 class="text-lg font-extrabold text-slate-800 mb-1">🗓️ 每週七天飲食與運動課表總覽</h2>
        <p class="text-xs text-slate-500 mb-4">方便週末提前採買與備餐（全程嚴格無牛、外食與自煮各半）</p>
        <div id="weekly-overview-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-3.5"></div>
      </div>

      <!-- 資料備份與重設 -->
      <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-200">
        <h2 class="text-base font-extrabold text-slate-800 mb-3">💾 LocalStorage 資料備份與管理</h2>
        <div class="flex flex-wrap gap-3">
          <button id="btn-export-json" class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">匯出 JSON 備份檔</button>
          <label class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition cursor-pointer">
            匯入 JSON 還原
            <input type="file" id="input-import-json" accept=".json" class="hidden" />
          </label>
          <button id="btn-reset-all" class="px-4 py-2.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600 text-xs font-bold transition ml-auto">重設所有資料</button>
        </div>
      </div>
    </section>
  </main>

  <script>
    // =========================================================================
    // 1. 常數與核心設定
    // =========================================================================
    const STORAGE_KEY = 'fat_loss_app_2027_v1';
    const START_DATE = '2026-12-21';
    const TARGET_DATE = '2027-03-03';
    const START_WEIGHT = 70.0;
    const TARGET_WEIGHT = 65.0;
    const DAILY_KCAL_GOAL = 1650;
    const DAILY_PROTEIN_GOAL = 110;

    // 每日基礎習慣
    const BASE_HABITS = [
      { id: 'h_water', title: '喝水達 2,000 ml 以上', desc: '提升代謝、減少假性飢餓感' },
      { id: 'h_nosugar', title: '完全無含糖飲料與手搖飲', desc: '改喝無糖茶、黑咖啡或氣泡水' },
      { id: 'h_sleep', title: '睡眠滿 7 小時', desc: '穩定瘦體素與皮質醇，避免隔天暴食' },
    ];

    // 週一 (1) 到 週日 (0) 完整無牛飲食與運動課表
    const WEEKLY_PLANS = {
      1: {
        dayName: '星期一',
        tag: '居家肌力日 A',
        workoutSubtitle: '啞鈴＋壺鈴全身燃脂（器材訓練）',
        duration: '30–35 分鐘',
        meals: [
          { id: 'm1', type: '外食 • 超商', name: '早餐：烤地瓜 (中) + 茶葉蛋 2 顆 + 無糖豆漿', kcal: 440, protein: 28 },
          { id: 'm2', type: '外食 • 健康餐盒', name: '午餐：舒肥雞胸健康餐盒（五穀飯減半＋水煮青菜）', kcal: 560, protein: 42 },
          { id: 'm3', type: '自煮 • 電鍋', name: '晚餐：鮭魚毛豆炊飯（半碗飯量＋毛豆加倍）', kcal: 550, protein: 38 },
          { id: 'm4', type: '點心', name: '運動後補充：無糖希臘優格 1 份', kcal: 110, protein: 10 },
        ],
        workouts: [
          { id: 'w1', name: '動態熱身（開合跳＋髖關節繞環）', detail: '5 分鐘' },
          { id: 'w2', name: '啞鈴高腳杯深蹲', detail: '4 組 x 12–15 下｜休 60 秒' },
          { id: 'w3', name: '壺鈴擺盪 (Kettlebell Swing)', detail: '4 組 x 15–20 下｜休 60 秒' },
          { id: 'w4', name: '單手啞鈴划船（左右交替）', detail: '3 組 x 12 下/邊｜休 45 秒' },
          { id: 'w5', name: '收尾跳繩燃脂', detail: '5 分鐘（輕鬆節奏）' },
        ],
      },
      2: {
        dayName: '星期二',
        tag: '日常活動日',
        workoutSubtitle: '低衝擊恢復＋日常步行達標',
        duration: '日常累積',
        meals: [
          { id: 'm1', type: '自煮 • 快速', name: '早餐：全麥吐司 1 片 + 荷包蛋 2 顆 + 黑咖啡', kcal: 380, protein: 19 },
          { id: 'm2', type: '外食 • 自助餐', name: '午餐：烤鯖魚半尾 + 半碗糙米飯 + 3 樣少油青菜', kcal: 610, protein: 35 },
          { id: 'm3', type: '自煮 • 平底鍋', name: '晚餐：香煎雞胸肉沙拉（和風柚子醬＋小番茄）+ 豆腐湯', kcal: 490, protein: 46 },
          { id: 'm4', type: '點心', name: '下午點心：原味毛豆仁 1 小碗', kcal: 130, protein: 12 },
        ],
        workouts: [
          { id: 'w1', name: '日常步行累積 8,000 步', detail: '通勤多走一站或飯後散步 20 分鐘' },
          { id: 'w2', name: '下肢與背部靜態伸展', detail: '10 分鐘（放鬆週一肌力疲勞）' },
        ],
      },
      3: {
        dayName: '星期三',
        tag: '間歇跳繩＋核心',
        workoutSubtitle: '高效率心肺燃脂與核心雕塑',
        duration: '25 分鐘',
        meals: [
          { id: 'm1', type: '外食 • 超商', name: '早餐：鮪魚飯糰 + 無糖高纖豆漿 + 水煮蛋 1 顆', kcal: 460, protein: 27 },
          { id: 'm2', type: '外食 • 健康餐盒', name: '午餐：蒜泥豬里肌健康餐盒（飯減半＋菇類青菜）', kcal: 580, protein: 38 },
          { id: 'm3', type: '自煮 • 烤箱/平底鍋', name: '晚餐：蔬菜豆腐烘蛋 + 燙青花菜 + 半條地瓜', kcal: 490, protein: 32 },
          { id: 'm4', type: '點心', name: '運動後補充：無糖豆漿 1 瓶', kcal: 140, protein: 14 },
        ],
        workouts: [
          { id: 'w1', name: '手腕腳踝暖身＋原地小跑', detail: '3 分鐘' },
          { id: 'w2', name: '間歇跳繩燃脂 (HIIT)', detail: '8–10 回合｜跳 40 秒 / 休 20 秒' },
          { id: 'w3', name: '棒式支撐 (Plank)', detail: '3 組 x 45 秒｜休 30 秒' },
          { id: 'w4', name: '死蟲式核心 (Dead Bug)', detail: '3 組 x 16 下｜休 30 秒' },
          { id: 'w5', name: '小腿與足底放鬆伸展', detail: '5 分鐘' },
        ],
      },
      4: {
        dayName: '星期四',
        tag: '主動恢復日',
        workoutSubtitle: '伸展放鬆＋維持日常活動量',
        duration: '15–20 分鐘',
        meals: [
          { id: 'm1', type: '自煮 • 快速', name: '早餐：燕麥片 40g 泡無糖豆漿 + 水煮蛋 2 顆', kcal: 440, protein: 28 },
          { id: 'm2', type: '外食 • 自助餐', name: '午餐：滷雞腿去皮 + 半碗白飯 + 燙青菜 2 份 + 滷豆腐', kcal: 610, protein: 40 },
          { id: 'm3', type: '外食 • 超商', name: '晚餐：超商舒肥雞胸 + 生菜沙拉盒 + 茶葉蛋 1 顆', kcal: 410, protein: 38 },
          { id: 'm4', type: '點心', name: '水果補充：芭樂 1 顆（不加梅粉）', kcal: 120, protein: 2 },
        ],
        workouts: [
          { id: 'w1', name: '日常步行累積 8,000 步', detail: '維持基礎活動消耗' },
          { id: 'w2', name: '全身瑜珈伸展（貓牛式＋嬰兒式）', detail: '15 分鐘（助眠與舒緩緊繃）' },
        ],
      },
      5: {
        dayName: '星期五',
        tag: '居家肌力日 B',
        workoutSubtitle: '啞鈴＋壺鈴進階全身代謝訓練',
        duration: '30–35 分鐘',
        meals: [
          { id: 'm1', type: '外食 • 早餐店', name: '早餐：里肌豬排蛋吐司（不塗美乃滋）+ 無糖紅茶', kcal: 430, protein: 24 },
          { id: 'm2', type: '自煮 • 便當', name: '午餐：乾煎鱸魚菲力 + 五穀飯半碗 + 炒高麗菜', kcal: 540, protein: 38 },
          { id: 'm3', type: '外食 • 鍋物', name: '晚餐：個人小火鍋（昆布湯底＋梅花豬/鯛魚片＋菜盤，不吃火鍋料、不喝湯）', kcal: 590, protein: 42 },
          { id: 'm4', type: '點心', name: '點心：無糖豆漿半杯或茶葉蛋 1 顆', kcal: 75, protein: 7 },
        ],
        workouts: [
          { id: 'w1', name: '動態熱身（徒手深蹲＋手臂繞環）', detail: '5 分鐘' },
          { id: 'w2', name: '啞鈴保加利亞分腿蹲', detail: '3 組 x 10 下/邊｜休 60 秒' },
          { id: 'w3', name: '啞鈴站姿肩推', detail: '4 組 x 12 下｜休 60 秒' },
          { id: 'w4', name: '壺鈴硬舉 (Kettlebell Deadlift)', detail: '4 組 x 15 下｜休 60 秒' },
          { id: 'w5', name: '壺鈴俄羅斯轉體（核心）', detail: '3 組 x 20 下｜休 45 秒' },
        ],
      },
      6: {
        dayName: '星期六',
        tag: '戶外騎腳踏車',
        workoutSubtitle: '中低強度長距離有氧燃脂（無膝蓋衝擊）',
        duration: '45–60 分鐘',
        meals: [
          { id: 'm1', type: '自煮 • 週末早午餐', name: '早餐：地瓜 1 條 + 嫩煎雞胸 100g + 炒蛋 2 顆 + 黑咖啡', kcal: 520, protein: 40 },
          { id: 'm2', type: '外食 • 餐廳/小吃', name: '午餐：海鮮湯麵（少喝湯）+ 燙青菜 + 嘴邊肉/肝連 1 份', kcal: 580, protein: 36 },
          { id: 'm3', type: '自煮 • 氣炸/乾煎', name: '晚餐：氣炸蒜香豬里肌 + 綜合烤時蔬 + 味噌豆腐湯', kcal: 460, protein: 35 },
          { id: 'm4', type: '點心', name: '騎車補給：香蕉 1 根（中小根）', kcal: 90, protein: 1 },
        ],
        workouts: [
          { id: 'w1', name: '戶外騎腳踏車（Zone 2 燃脂區間）', detail: '45–60 分鐘｜微喘但可正常對話的穩定節奏' },
          { id: 'w2', name: '騎乘後大腿前側與臀部伸展', detail: '10 分鐘' },
        ],
      },
      0: {
        dayName: '星期日',
        tag: '完全休息與備餐',
        workoutSubtitle: '輕鬆散步＋為下週備餐 30 分鐘',
        duration: '自由安排',
        meals: [
          { id: 'm1', type: '外食 • 超商', name: '早餐：雞肉捲餅/握便當 + 無糖拿鐵', kcal: 450, protein: 24 },
          { id: 'm2', type: '自煮 • 電鍋', name: '午餐：鮭魚毛豆炊飯 + 燙青菜 + 蛤蜊薑絲湯', kcal: 580, protein: 40 },
          { id: 'm3', type: '自煮 • 輕食', name: '晚餐：板豆腐炒蛋 + 清炒蝦仁時蔬 + 半碗五穀飯', kcal: 520, protein: 42 },
          { id: 'm4', type: '點心', name: '點心：小番茄 1 碗', kcal: 60, protein: 2 },
        ],
        workouts: [
          { id: 'w1', name: '輕鬆散步 6,000–8,000 步', detail: '放鬆身心，不勉強高強度' },
          { id: 'w2', name: '下週備餐 30 分鐘', detail: '洗切青菜、分裝雞胸肉或預煮五穀飯' },
        ],
      },
    };

    // 內建台灣常見無牛食物資料庫（共 38 種，嚴格無牛）
    const DEFAULT_FOOD_DB = [
      // 超商外食
      { id: 'f01', cat: '超商外食', name: '超商舒肥雞胸肉 (1包)', kcal: 135, protein: 24 },
      { id: 'f02', cat: '超商外食', name: '茶葉蛋 (1顆)', kcal: 75, protein: 7 },
      { id: 'f03', cat: '超商外食', name: '超商烤地瓜 (中型 150g)', kcal: 185, protein: 2 },
      { id: 'f04', cat: '超商外食', name: '無糖高纖豆漿 (400ml)', kcal: 145, protein: 14 },
      { id: 'f05', cat: '超商外食', name: '鮪魚御飯糰 (1個)', kcal: 215, protein: 6 },
      { id: 'f06', cat: '超商外食', name: '鮭魚御飯糰 (1個)', kcal: 195, protein: 6 },
      { id: 'f07', cat: '超商外食', name: '超商生菜沙拉盒 (和風醬)', kcal: 110, protein: 3 },
      { id: 'f08', cat: '超商外食', name: '超商毛豆莢 (1包)', kcal: 130, protein: 11 },
      { id: 'f09', cat: '超商外食', name: '無糖希臘式優格 (1杯)', kcal: 115, protein: 10 },
      { id: 'f10', cat: '超商外食', name: '超商烤雞腿握沙拉/捲餅', kcal: 310, protein: 18 },
      // 自助餐/便當
      { id: 'f11', cat: '自助餐/便當', name: '舒肥雞胸健康餐盒 (飯減半)', kcal: 540, protein: 40 },
      { id: 'f12', cat: '自助餐/便當', name: '蒜泥豬里肌健康餐盒 (飯減半)', kcal: 570, protein: 36 },
      { id: 'f13', cat: '自助餐/便當', name: '滷雞腿去皮 (1隻)', kcal: 230, protein: 26 },
      { id: 'f14', cat: '自助餐/便當', name: '烤鯖魚 (半尾)', kcal: 260, protein: 22 },
      { id: 'f15', cat: '自助餐/便當', name: '自助餐炒青菜 (1份/過油少)', kcal: 70, protein: 2 },
      { id: 'f16', cat: '自助餐/便當', name: '滷板豆腐 (1塊)', kcal: 110, protein: 10 },
      { id: 'f17', cat: '自助餐/便當', name: '蒸蛋 (1碗)', kcal: 110, protein: 8 },
      { id: 'f18', cat: '自助餐/便當', name: '個人昆布小火鍋 (豬/魚+菜盤)', kcal: 580, protein: 40 },
      // 蛋白質主菜 (自煮/單點)
      { id: 'f19', cat: '蛋白質主菜', name: '生雞胸肉 (100g 乾煎/水煮)', kcal: 115, protein: 23 },
      { id: 'f20', cat: '蛋白質主菜', name: '鮭魚菲力 (100g 乾煎/蒸)', kcal: 205, protein: 20 },
      { id: 'f21', cat: '蛋白質主菜', name: '去皮去骨雞腿排 (100g)', kcal: 165, protein: 20 },
      { id: 'f22', cat: '蛋白質主菜', name: '豬里肌肉 (100g 氣炸/水煮)', kcal: 145, protein: 22 },
      { id: 'f23', cat: '蛋白質主菜', name: '鯛魚片 / 鱸魚菲力 (100g)', kcal: 110, protein: 21 },
      { id: 'f24', cat: '蛋白質主菜', name: '白蝦仁 (100g)', kcal: 95, protein: 20 },
      { id: 'f25', cat: '蛋白質主菜', name: '傳統板豆腐 (半盒 150g)', kcal: 130, protein: 13 },
      { id: 'f26', cat: '蛋白質主菜', name: '荷包蛋 / 水煮蛋 (1顆)', kcal: 80, protein: 7 },
      { id: 'f27', cat: '蛋白質主菜', name: '蔬菜豆腐烘蛋 (1份自煮)', kcal: 360, protein: 26 },
      // 澱粉主食
      { id: 'f28', cat: '澱粉主食', name: '白飯 (半碗 100g)', kcal: 140, protein: 2.5 },
      { id: 'f29', cat: '澱粉主食', name: '五穀飯 / 糙米飯 (半碗 100g)', kcal: 135, protein: 3 },
      { id: 'f30', cat: '澱粉主食', name: '大燕麥片 (40g 乾重)', kcal: 150, protein: 5 },
      { id: 'f31', cat: '澱粉主食', name: '全麥吐司 (1片)', kcal: 130, protein: 5 },
      { id: 'f32', cat: '澱粉主食', name: '馬鈴薯 / 南瓜 (150g 蒸煮)', kcal: 120, protein: 3 },
      // 蔬果與飲品
      { id: 'f33', cat: '蔬果與飲品', name: '燙青花菜 / 燙青菜 (1碗無肉燥)', kcal: 40, protein: 3 },
      { id: 'f34', cat: '蔬果與飲品', name: '芭樂 (1顆 中型)', kcal: 110, protein: 2 },
      { id: 'f35', cat: '蔬果與飲品', name: '香蕉 (1根 中小型)', kcal: 90, protein: 1 },
      { id: 'f36', cat: '蔬果與飲品', name: '小番茄 (1碗 150g)', kcal: 50, protein: 1.5 },
      { id: 'f37', cat: '蔬果與飲品', name: '無糖拿鐵 (中杯)', kcal: 130, protein: 7 },
      { id: 'f38', cat: '蔬果與飲品', name: '美式黑咖啡 / 無糖綠茶', kcal: 5, protein: 0 },
    ];

    // =========================================================================
    // 2. 狀態管理與 LocalStorage 讀寫
    // =========================================================================
    let appState = {
      selectedDate: getInitialDate(),
      checks: {},        // { 'YYYY-MM-DD': { 'm1': true, 'w1': true, 'h_water': true } }
      foodLogs: {},      // { 'YYYY-MM-DD': [ { id, name, kcal, protein, portion } ] }
      weights: [         // [ { date: 'YYYY-MM-DD', weight: 70.0 } ]
        { date: START_DATE, weight: START_WEIGHT }
      ],
      customFoods: [],   // [ { id, cat: '我的自訂', name, kcal, protein } ]
    };

    let currentCategory = '全部';
    let confirmCallback = null;

    function getInitialDate() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      const todayStr = `${y}-${m}-${d}`;
      if (todayStr < START_DATE) return START_DATE;
      if (todayStr > TARGET_DATE) return TARGET_DATE;
      return todayStr;
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          appState = {
            ...appState,
            ...parsed,
            selectedDate: appState.selectedDate, // 每次開啟預設回到今天(或範圍內)
          };
          if (!Array.isArray(appState.weights) || appState.weights.length === 0) {
            appState.weights = [{ date: START_DATE, weight: START_WEIGHT }];
          }
        }
      } catch (err) {
        console.error('讀取 LocalStorage 失敗:', err);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (err) {
        console.error('儲存 LocalStorage 失敗:', err);
        showToast('儲存失敗，請檢查瀏覽器空間', 'error');
      }
    }

    // =========================================================================
    // 3. 工具函式 (日期、Toast、Modal)
    // =========================================================================
    function parseDate(str) {
      const [y, m, d] = str.split('-').map(Number);
      return new Date(y, m - 1, d);
    }

    function formatDate(dateObj) {
      const y = dateObj.getFullYear();
      const m = String(dateObj.getMonth() + 1).padStart(2, '0');
      const d = String(dateObj.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function addDays(dateStr, days) {
      const d = parseDate(dateStr);
      d.setDate(d.getDate() + days);
      const next = formatDate(d);
      if (next < START_DATE) return START_DATE;
      if (next > TARGET_DATE) return TARGET_DATE;
      return next;
    }

    function getDaysBetween(d1Str, d2Str) {
      const diff = parseDate(d2Str) - parseDate(d1Str);
      return Math.ceil(diff / (1000 * 60 * 60 * 24));
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const bg = type === 'error' ? 'bg-rose-600' : type === 'info' ? 'bg-slate-800' : 'bg-emerald-600';
      el.className = `${bg} text-white text-xs font-bold px-4 py-3 rounded-xl shadow-lg pointer-events-auto fade-in flex items-center justify-between gap-2`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.3s ease';
        setTimeout(() => el.remove(), 300);
      }, 2400);
    }

    function openConfirm(title, message, onConfirm) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      confirmCallback = onConfirm;
      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirm() {
      const modal = document.getElementById('confirm-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      confirmCallback = null;
    }

    // =========================================================================
    // 4. 渲染頂部儀表板
    // =========================================================================
    function renderDashboard() {
      // 倒數天數 (以今天或選定日計算到 2027/03/03)
      const todayStr = getInitialDate();
      const daysLeft = Math.max(0, getDaysBetween(todayStr, TARGET_DATE));
      document.getElementById('dash-countdown').textContent = daysLeft;

      // 最新體重與進度條
      const sortedWeights = [...appState.weights].sort((a, b) => a.date.localeCompare(b.date));
      const latestWeight = sortedWeights[sortedWeights.length - 1]?.weight ?? START_WEIGHT;
      const lost = Math.max(0, START_WEIGHT - latestWeight);
      const totalGoal = START_WEIGHT - TARGET_WEIGHT;
      const weightPct = Math.min(100, Math.max(0, (lost / totalGoal) * 100));
      const remainWeight = Math.max(0, latestWeight - TARGET_WEIGHT).toFixed(1);

      document.getElementById('dash-weight-text').innerHTML = `${latestWeight.toFixed(1)} <span class="text-xs font-normal text-slate-400">kg</span>`;
      document.getElementById('dash-weight-bar').style.width = `${weightPct}%`;
      document.getElementById('dash-weight-diff').textContent = remainWeight <= 0 ? '🎉 已達標！' : `還差 ${remainWeight} kg`;

      // 選定日期任務完成率
      const dateStr = appState.selectedDate;
      const plan = WEEKLY_PLANS[parseDate(dateStr).getDay()];
      const dayChecks = appState.checks[dateStr] || {};
      const allTaskIds = [
        ...plan.meals.map(m => m.id),
        ...plan.workouts.map(w => w.id),
        ...BASE_HABITS.map(h => h.id),
      ];
      const doneCount = allTaskIds.filter(id => dayChecks[id]).length;
      const taskPct = allTaskIds.length ? Math.round((doneCount / allTaskIds.length) * 100) : 0;

      document.getElementById('dash-task-percent').textContent = `${taskPct}%`;
      document.getElementById('dash-task-bar').style.width = `${taskPct}%`;
      document.getElementById('dash-task-date-label').textContent = `${dateStr} 進度`;
      document.getElementById('dash-task-count').textContent = `${doneCount} / ${allTaskIds.length} 項完成`;

      // 選定日期熱量攝取
      const logs = appState.foodLogs[dateStr] || [];
      const totalKcal = Math.round(logs.reduce((sum, item) => sum + item.kcal, 0));
      const totalProtein = Math.round(logs.reduce((sum, item) => sum + item.protein, 0) * 10) / 10;
      const calPct = Math.min(100, Math.round((totalKcal / DAILY_KCAL_GOAL) * 100));
      const remainKcal = DAILY_KCAL_GOAL - totalKcal;

      document.getElementById('dash-cal-eaten').textContent = totalKcal.toLocaleString();
      const calBar = document.getElementById('dash-cal-bar');
      calBar.style.width = `${calPct}%`;
      calBar.className = `h-2.5 rounded-full transition-all duration-300 ${totalKcal > 1750 ? 'bg-rose-500' : totalKcal > DAILY_KCAL_GOAL ? 'bg-amber-400' : 'bg-emerald-400'}`;
      document.getElementById('dash-protein-text').textContent = `蛋白質 ${totalProtein} / ${DAILY_PROTEIN_GOAL}g`;
      const remainEl = document.getElementById('dash-cal-remain');
      if (remainKcal >= 0) {
        remainEl.textContent = `剩餘 ${remainKcal.toLocaleString()} kcal`;
        remainEl.className = 'text-emerald-300 font-medium';
      } else {
        remainEl.textContent = `超出 ${Math.abs(remainKcal).toLocaleString()} kcal`;
        remainEl.className = 'text-rose-400 font-bold';
      }
    }

    // =========================================================================
    // 5. 分頁一：每日任務渲染與互動
    // =========================================================================
    function renderDailyTab() {
      const dateStr = appState.selectedDate;
      const dateObj = parseDate(dateStr);
      const weekday = dateObj.getDay();
      const plan = WEEKLY_PLANS[weekday];
      const dayChecks = appState.checks[dateStr] || {};

      // 更新日期列資訊
      document.getElementById('date-picker').value = dateStr;
      document.getElementById('daily-weekday-badge').textContent = `${plan.dayName} • ${plan.tag}`;
      const weekNum = Math.floor(getDaysBetween(START_DATE, dateStr) / 7) + 1;
      document.getElementById('daily-week-info').textContent = `第 ${Math.max(1, weekNum)} 週（共 10 週）`;

      // 飲食清單
      const totalMealKcal = plan.meals.reduce((s, m) => s + m.kcal, 0);
      const totalMealProtein = plan.meals.reduce((s, m) => s + m.protein, 0);
      document.getElementById('daily-meal-summary').textContent = `預估總計 ${totalMealKcal.toLocaleString()} kcal • 蛋白質 ${totalMealProtein}g`;

      const mealsContainer = document.getElementById('daily-meals-list');
      mealsContainer.innerHTML = plan.meals.map(meal => {
        const checked = !!dayChecks[meal.id];
        return `
          <label class="flex items-start gap-3 p-3.5 rounded-xl border ${checked ? 'bg-emerald-50/60 border-emerald-200' : 'bg-slate-50/70 border-slate-200 hover:border-emerald-300'} cursor-pointer transition">
            <input type="checkbox" data-task-id="${meal.id}" ${checked ? 'checked' : ''} class="task-checkbox mt-1 w-5 h-5 rounded-md text-emerald-600 border-slate-300 focus:ring-emerald-500 cursor-pointer shrink-0" />
            <div class="task-content flex-1 min-w-0">
              <div class="flex flex-wrap items-center gap-1.5 mb-1">
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold ${meal.type.includes('自煮') ? 'bg-emerald-100 text-emerald-700' : 'bg-sky-100 text-sky-700'}">${meal.type}</span>
                <span class="text-xs font-bold text-slate-500">${meal.kcal} kcal</span>
                <span class="text-xs font-semibold text-emerald-600">• 蛋白 ${meal.protein}g</span>
              </div>
              <div class="text-sm font-semibold text-slate-800 leading-snug">${meal.name}</div>
            </div>
          </label>
        `;
      }).join('');

      // 運動清單
      document.getElementById('daily-workout-subtitle').textContent = plan.workoutSubtitle;
      document.getElementById('daily-workout-duration').textContent = plan.duration;
      const workoutsContainer = document.getElementById('daily-workouts-list');
      workoutsContainer.innerHTML = plan.workouts.map(w => {
        const checked = !!dayChecks[w.id];
        return `
          <label class="flex items-start gap-3 p-3.5 rounded-xl border ${checked ? 'bg-emerald-50/60 border-emerald-200' : 'bg-slate-50/70 border-slate-200 hover:border-emerald-300'} cursor-pointer transition">
            <input type="checkbox" data-task-id="${w.id}" ${checked ? 'checked' : ''} class="task-checkbox mt-0.5 w-5 h-5 rounded-md text-emerald-600 border-slate-300 focus:ring-emerald-500 cursor-pointer shrink-0" />
            <div class="task-content flex-1">
              <div class="text-sm font-bold text-slate-800">${w.name}</div>
              <div class="text-xs text-slate-500 mt-0.5">${w.detail}</div>
            </div>
          </label>
        `;
      }).join('');

      // 基礎習慣
      const habitsContainer = document.getElementById('daily-habits-list');
      habitsContainer.innerHTML = BASE_HABITS.map(h => {
        const checked = !!dayChecks[h.id];
        return `
          <label class="flex items-center gap-3 p-3 rounded-xl border ${checked ? 'bg-emerald-50/60 border-emerald-200' : 'bg-slate-50/70 border-slate-200 hover:border-emerald-300'} cursor-pointer transition">
            <input type="checkbox" data-task-id="${h.id}" ${checked ? 'checked' : ''} class="task-checkbox w-5 h-5 rounded-md text-emerald-600 border-slate-300 focus:ring-emerald-500 cursor-pointer shrink-0" />
            <div class="task-content flex-1">
              <div class="text-sm font-bold text-slate-800">${h.title}</div>
              <div class="text-xs text-slate-500">${h.desc}</div>
            </div>
          </label>
        `;
      }).join('');

      // 綁定打勾事件
      document.querySelectorAll('#tab-daily .task-checkbox').forEach(cb => {
        cb.addEventListener('change', (e) => {
          const id = e.target.dataset.taskId;
          if (!appState.checks[dateStr]) appState.checks[dateStr] = {};
          appState.checks[dateStr][id] = e.target.checked;
          saveState();
          renderDailyTab();
          renderDashboard();
        });
      });
    }

    // 同步已勾選餐點至熱量計算器
    function syncCheckedMealsToCalc() {
      const dateStr = appState.selectedDate;
      const plan = WEEKLY_PLANS[parseDate(dateStr).getDay()];
      const dayChecks = appState.checks[dateStr] || {};
      const checkedMeals = plan.meals.filter(m => dayChecks[m.id]);

      if (checkedMeals.length === 0) {
        showToast('請先勾選至少一項今日餐點！', 'info');
        return;
      }

      if (!appState.foodLogs[dateStr]) appState.foodLogs[dateStr] = [];
      let addedCount = 0;

      checkedMeals.forEach(meal => {
        const syncKey = `sync_${dateStr}_${meal.id}`;
        const exists = appState.foodLogs[dateStr].some(item => item.syncKey === syncKey);
        if (!exists) {
          appState.foodLogs[dateStr].push({
            id: Date.now() + Math.random(),
            syncKey,
            name: meal.name,
            kcal: meal.kcal,
            protein: meal.protein,
            portion: 1,
          });
          addedCount++;
        }
      });

      if (addedCount > 0) {
        saveState();
        renderDashboard();
        renderCalculatorTab();
        showToast(`已同步 ${addedCount} 項餐點至熱量計算器！`);
      } else {
        showToast('勾選的餐點都已經在熱量紀錄中囉！', 'info');
      }
    }

    // =========================================================================
    // 6. 分頁二：食物熱量計算器
    // =========================================================================
    function getAllFoods() {
      return [...appState.customFoods, ...DEFAULT_FOOD_DB];
    }

    function renderCalculatorTab() {
      const dateStr = appState.selectedDate;
      document.getElementById('calc-date-label').textContent = dateStr;

      // 渲染分類按鈕
      const categories = ['全部', '我的自訂', '超商外食', '自助餐/便當', '蛋白質主菜', '澱粉主食', '蔬果與飲品'];
      const catContainer = document.getElementById('food-categories');
      catContainer.innerHTML = categories.map(cat => `
        <button data-cat="${cat}" class="cat-btn px-3.5 py-1.5 rounded-full text-xs font-bold whitespace-nowrap transition ${currentCategory === cat ? 'bg-emerald-600 text-white shadow-xs' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">
          ${cat}
        </button>
      `).join('');

      catContainer.querySelectorAll('.cat-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          currentCategory = btn.dataset.cat;
          renderCalculatorTab();
        });
      });

      // 過濾食物清單
      const keyword = document.getElementById('food-search').value.trim().toLowerCase();
      const filtered = getAllFoods().filter(f => {
        const matchCat = currentCategory === '全部' || f.cat === currentCategory;
        const matchKey = !keyword || f.name.toLowerCase().includes(keyword);
        return matchCat && matchKey;
      });

      const portion = parseFloat(document.getElementById('food-portion').value) || 1;
      const dbList = document.getElementById('food-db-list');

      if (filtered.length === 0) {
        dbList.innerHTML = `<div class="text-center py-8 text-sm text-slate-400">找不到符合的食物，可在下方手動新增喔！</div>`;
      } else {
        dbList.innerHTML = filtered.map(f => {
          const calcKcal = Math.round(f.kcal * portion);
          const calcPro = Math.round(f.protein * portion * 10) / 10;
          return `
            <div class="flex items-center justify-between gap-2 p-3 rounded-xl border border-slate-200 hover:border-emerald-300 bg-slate-50/50 transition">
              <div class="min-w-0">
                <div class="flex items-center gap-1.5">
                  <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-200 text-slate-600">${f.cat}</span>
                  <span class="text-sm font-bold text-slate-800 truncate">${f.name}</span>
                </div>
                <div class="text-xs text-slate-500 mt-0.5">
                  ${portion} 份：<strong class="text-slate-700">${calcKcal} kcal</strong> • 蛋白質 <strong class="text-emerald-600">${calcPro}g</strong>
                </div>
              </div>
              <button data-food-id="${f.id}" class="add-food-btn shrink-0 px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition active:scale-95">
                + 加入
              </button>
            </div>
          `;
        }).join('');
      }

      dbList.querySelectorAll('.add-food-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const food = getAllFoods().find(x => x.id === btn.dataset.foodId);
          if (!food) return;
          const p = parseFloat(document.getElementById('food-portion').value) || 1;
          addFoodToLog(food.name, Math.round(food.kcal * p), Math.round(food.protein * p * 10) / 10, p);
        });
      });

      // 渲染今日已吃清單與統計
      const logs = appState.foodLogs[dateStr] || [];
      const totalKcal = Math.round(logs.reduce((s, i) => s + i.kcal, 0));
      const totalPro = Math.round(logs.reduce((s, i) => s + i.protein, 0) * 10) / 10;
      const remain = DAILY_KCAL_GOAL - totalKcal;
      const pct = Math.min(100, Math.round((totalKcal / DAILY_KCAL_GOAL) * 100));

      document.getElementById('calc-total-kcal').innerHTML = `${totalKcal.toLocaleString()} <span class="text-xs font-normal">kcal</span>`;
      const remainEl = document.getElementById('calc-remain-kcal');
      remainEl.innerHTML = `${Math.abs(remain).toLocaleString()} <span class="text-xs font-normal">kcal</span>`;
      remainEl.className = `text-xl font-black ${remain < 0 ? 'text-rose-600' : 'text-emerald-600'}`;
      remainEl.previousElementSibling.textContent = remain < 0 ? '已超出目標' : '剩餘可用';

      document.getElementById('calc-total-protein').innerHTML = `${totalPro} <span class="text-xs font-normal">/ ${DAILY_PROTEIN_GOAL}g</span>`;

      const bar = document.getElementById('calc-progress-bar');
      bar.style.width = `${pct}%`;
      bar.className = `h-3 rounded-full transition-all duration-300 ${totalKcal > 1750 ? 'bg-rose-500' : totalKcal > DAILY_KCAL_GOAL ? 'bg-amber-500' : 'bg-emerald-500'}`;

      const badge = document.getElementById('calc-status-badge');
      if (totalKcal > 1750) {
        badge.textContent = '超過上限提醒';
        badge.className = 'px-3 py-1 rounded-full text-xs font-bold bg-rose-100 text-rose-700';
      } else if (totalKcal > DAILY_KCAL_GOAL) {
        badge.textContent = '微幅超出(安全區間)';
        badge.className = 'px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-700';
      } else {
        badge.textContent = '控制良好';
        badge.className = 'px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700';
      }

      document.getElementById('calc-log-count').textContent = `${logs.length} 筆`;
      const logContainer = document.getElementById('today-food-log');
      if (logs.length === 0) {
        logContainer.innerHTML = `<div class="text-center py-10 text-sm text-slate-400">尚未記錄任何食物，從左側點選或同步今日餐點吧！</div>`;
      } else {
        logContainer.innerHTML = logs.map((item, idx) => `
          <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 border border-slate-200">
            <div class="min-w-0">
              <div class="text-sm font-bold text-slate-800 truncate">${item.name}</div>
              <div class="text-xs text-slate-500">${item.portion} 份 • ${item.kcal} kcal • 蛋白 ${item.protein}g</div>
            </div>
            <button data-log-idx="${idx}" class="del-log-btn px-2.5 py-1.5 rounded-lg text-xs font-bold text-rose-600 hover:bg-rose-100 transition shrink-0">刪除</button>
          </div>
        `).join('');

        logContainer.querySelectorAll('.del-log-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            const idx = Number(btn.dataset.logIdx);
            appState.foodLogs[dateStr].splice(idx, 1);
            saveState();
            renderDashboard();
            renderCalculatorTab();
          });
        });
      }
    }

    function addFoodToLog(name, kcal, protein, portion = 1) {
      const dateStr = appState.selectedDate;
      if (!appState.foodLogs[dateStr]) appState.foodLogs[dateStr] = [];
      appState.foodLogs[dateStr].push({
        id: Date.now() + Math.random(),
        name,
        kcal,
        protein,
        portion,
      });
      saveState();
      renderDashboard();
      renderCalculatorTab();
      showToast(`已加入：${name} (${kcal} kcal)`);
    }

    // =========================================================================
    // 7. 分頁三：體重紀錄、Canvas 趨勢圖與週課表總覽
    // =========================================================================
    function renderOverviewTab() {
      document.getElementById('weight-date').value = appState.selectedDate;

      // 體重歷史清單
      const sorted = [...appState.weights].sort((a, b) => b.date.localeCompare(a.date));
      const historyEl = document.getElementById('weight-history-list');
      historyEl.innerHTML = sorted.map(w => `
        <div class="flex items-center justify-between text-xs py-1.5 px-2.5 rounded-lg bg-slate-50 border border-slate-100">
          <span class="font-medium text-slate-600">${w.date}</span>
          <div class="flex items-center gap-2">
            <span class="font-bold text-slate-800">${w.weight.toFixed(1)} kg</span>
            ${sorted.length > 1 ? `<button data-w-date="${w.date}" class="del-weight-btn text-rose-500 hover:text-rose-700 font-bold">✕</button>` : ''}
          </div>
        </div>
      `).join('');

      historyEl.querySelectorAll('.del-weight-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          appState.weights = appState.weights.filter(x => x.date !== btn.dataset.wDate);
          saveState();
          renderDashboard();
          renderOverviewTab();
        });
      });

      // 繪製體重趨勢圖
      drawWeightChart();

      // 繪製週一到週日總覽卡片
      const order = [1, 2, 3, 4, 5, 6, 0];
      const grid = document.getElementById('weekly-overview-grid');
      grid.innerHTML = order.map(d => {
        const p = WEEKLY_PLANS[d];
        const totalK = p.meals.reduce((s, m) => s + m.kcal, 0);
        return `
          <div class="rounded-xl border border-slate-200 p-4 bg-slate-50/50 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-2">
                <span class="text-sm font-extrabold text-slate-800">${p.dayName}</span>
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold bg-emerald-100 text-emerald-700">${p.tag}</span>
              </div>
              <div class="text-xs font-semibold text-slate-700 mb-2">🏋️ ${p.workoutSubtitle}</div>
              <ul class="text-[11px] text-slate-600 space-y-1 mb-3">
                ${p.meals.slice(0, 3).map(m => `<li class="truncate">• ${m.name}</li>`).join('')}
              </ul>
            </div>
            <div class="pt-2 border-t border-slate-200 text-[11px] font-bold text-slate-500 flex justify-between">
              <span>預估熱量</span>
              <span class="text-emerald-600">${totalK} kcal</span>
            </div>
          </div>
        `;
      }).join('');
    }

    function drawWeightChart() {
      const canvas = document.getElementById('weight-chart');
      const container = document.getElementById('chart-container');
      if (!canvas || !container) return;

      const dpr = window.devicePixelRatio || 1;
      const rect = container.getBoundingClientRect();
      if (rect.width === 0) return;

      canvas.width = rect.width * dpr;
      canvas.height = Math.max(250, rect.height) * dpr;
      const ctx = canvas.getContext('2d');
      ctx.scale(dpr, dpr);

      const W = rect.width;
      const H = Math.max(250, rect.height);
      const pad = { top: 24, right: 24, bottom: 34, left: 44 };
      const plotW = W - pad.left - pad.right;
      const plotH = H - pad.top - pad.bottom;

      ctx.clearRect(0, 0, W, H);

      const data = [...appState.weights].sort((a, b) => a.date.localeCompare(b.date));
      const allVals = [...data.map(d => d.weight), START_WEIGHT, TARGET_WEIGHT];
      const minW = Math.floor(Math.min(...allVals) - 1);
      const maxW = Math.ceil(Math.max(...allVals) + 1);

      const getY = (val) => pad.top + ((maxW - val) / (maxW - minW)) * plotH;
      const getX = (idx) => {
        if (data.length <= 1) return pad.left + plotW / 2;
        return pad.left + (idx / (data.length - 1)) * plotW;
      };

      // 背景水平網格與 Y 軸刻度
      ctx.strokeStyle = '#e2e8f0';
      ctx.lineWidth = 1;
      ctx.fillStyle = '#64748b';
      ctx.font = '11px Inter, sans-serif';
      ctx.textAlign = 'right';
      for (let w = minW; w <= maxW; w += 1) {
        const y = getY(w);
        ctx.beginPath();
        ctx.moveTo(pad.left, y);
        ctx.lineTo(W - pad.right, y);
        ctx.stroke();
        ctx.fillText(`${w}kg`, pad.left - 8, y + 4);
      }

      // 目標 65kg 虛線
      const targetY = getY(TARGET_WEIGHT);
      ctx.save();
      ctx.strokeStyle = '#fb7185';
      ctx.lineWidth = 1.5;
      ctx.setLineDash([6, 4]);
      ctx.beginPath();
      ctx.moveTo(pad.left, targetY);
      ctx.lineTo(W - pad.right, targetY);
      ctx.stroke();
      ctx.restore();

      // 折線與漸層填色
      if (data.length > 0) {
        ctx.beginPath();
        data.forEach((pt, i) => {
          const x = getX(i);
          const y = getY(pt.weight);
          if (i === 0) ctx.moveTo(x, y);
          else ctx.lineTo(x, y);
        });
        ctx.strokeStyle = '#10b981';
        ctx.lineWidth = 3;
        ctx.lineJoin = 'round';
        ctx.stroke();

        // 資料點與標籤
        ctx.textAlign = 'center';
        data.forEach((pt, i) => {
          const x = getX(i);
          const y = getY(pt.weight);

          ctx.beginPath();
          ctx.arc(x, y, 5, 0, Math.PI * 2);
          ctx.fillStyle = '#ffffff';
          ctx.fill();
          ctx.lineWidth = 2.5;
          ctx.strokeStyle = '#059669';
          ctx.stroke();

          // X 軸日期 (最多顯示 6 個避免重疊)
          const step = Math.max(1, Math.ceil(data.length / 6));
          if (i % step === 0 || i === data.length - 1) {
            ctx.fillStyle = '#64748b';
            ctx.font = '10px Inter, sans-serif';
            ctx.fillText(pt.date.slice(5), x, H - 10);
          }
        });
      }
    }

    // =========================================================================
    // 8. 事件綁定與初始化
    // =========================================================================
    function initEvents() {
      // 分頁切換
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const target = btn.dataset.tab;
          document.querySelectorAll('.tab-btn').forEach(b => {
            b.className = 'tab-btn flex-1 py-2.5 px-3 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100';
          });
          btn.className = 'tab-btn flex-1 py-2.5 px-3 rounded-xl text-sm font-bold transition flex items-center justify-center gap-1.5 bg-slate-900 text-white shadow-xs';

          document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
          document.getElementById(`tab-${target}`).classList.remove('hidden');

          if (target === 'overview') {
            setTimeout(drawWeightChart, 50);
          }
        });
      });

      // 日期切換
      document.getElementById('btn-prev-day').addEventListener('click', () => {
        appState.selectedDate = addDays(appState.selectedDate, -1);
        renderAll();
      });
      document.getElementById('btn-next-day').addEventListener('click', () => {
        appState.selectedDate = addDays(appState.selectedDate, 1);
        renderAll();
      });
      document.getElementById('btn-today').addEventListener('click', () => {
        appState.selectedDate = getInitialDate();
        renderAll();
      });
      document.getElementById('date-picker').addEventListener('change', (e) => {
        if (e.target.value) {
          appState.selectedDate = e.target.value;
          renderAll();
        }
      });

      // 同步餐點
      document.getElementById('btn-sync-meals').addEventListener('click', syncCheckedMealsToCalc);

      // 熱量計算器搜尋與份數
      document.getElementById('food-search').addEventListener('input', renderCalculatorTab);
      document.getElementById('food-portion').addEventListener('change', renderCalculatorTab);

      // 清空當日熱量
      document.getElementById('btn-clear-day-log').addEventListener('click', () => {
        openConfirm('清空當日熱量紀錄', `確定要刪除 ${appState.selectedDate} 的所有飲食熱量紀錄嗎？`, () => {
          appState.foodLogs[appState.selectedDate] = [];
          saveState();
          renderDashboard();
          renderCalculatorTab();
          showToast('已清空當日紀錄', 'info');
        });
      });

      // 新增自訂食物
      document.getElementById('custom-food-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('custom-name').value.trim();
        const kcal = Number(document.getElementById('custom-kcal').value);
        const protein = Number(document.getElementById('custom-protein').value);
        const saveDb = document.getElementById('custom-save-db').checked;

        if (!name || isNaN(kcal) || isNaN(protein)) return;

        if (saveDb) {
          appState.customFoods.unshift({
            id: 'c_' + Date.now(),
            cat: '我的自訂',
            name,
            kcal,
            protein,
          });
        }
        addFoodToLog(name, kcal, protein, 1);
        e.target.reset();
        document.getElementById('custom-save-db').checked = true;
      });

      // 記錄體重
      document.getElementById('weight-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const date = document.getElementById('weight-date').value;
        const val = parseFloat(document.getElementById('weight-value').value);
        if (!date || isNaN(val)) return;

        const existingIdx = appState.weights.findIndex(w => w.date === date);
        if (existingIdx >= 0) {
          appState.weights[existingIdx].weight = val;
        } else {
          appState.weights.push({ date, weight: val });
        }
        saveState();
        document.getElementById('weight-value').value = '';
        renderDashboard();
        renderOverviewTab();
        showToast(`已記錄 ${date} 體重：${val.toFixed(1)} kg`);
      });

      // 匯出 JSON
      document.getElementById('btn-export-json').addEventListener('click', () => {
        const blob = new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `fat_loss_backup_${appState.selectedDate}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('已匯出 JSON 備份檔');
      });

      // 匯入 JSON
      document.getElementById('input-import-json').addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          try {
            const parsed = JSON.parse(ev.target.result);
            if (parsed && typeof parsed === 'object') {
              appState = { ...appState, ...parsed };
              saveState();
              renderAll();
              showToast('資料還原成功！');
            }
          } catch (err) {
            showToast('JSON 格式錯誤，無法匯入', 'error');
          }
        };
        reader.readAsText(file);
        e.target.value = '';
      });

      // 重設所有資料
      document.getElementById('btn-reset-all').addEventListener('click', () => {
        openConfirm('重設所有資料', '這將清除所有打勾紀錄、熱量計算、體重與自訂食物，且無法復原。確定要重設嗎？', () => {
          localStorage.removeItem(STORAGE_KEY);
          appState = {
            selectedDate: getInitialDate(),
            checks: {},
            foodLogs: {},
            weights: [{ date: START_DATE, weight: START_WEIGHT }],
            customFoods: [],
          };
          saveState();
          renderAll();
          showToast('已重設所有資料', 'info');
        });
      });

      // 確認視窗按鈕
      document.getElementById('confirm-cancel').addEventListener('click', closeConfirm);
      document.getElementById('confirm-ok').addEventListener('click', () => {
        if (confirmCallback) confirmCallback();
        closeConfirm();
      });

      // 視窗縮放重繪圖表
      window.addEventListener('resize', () => {
        if (!document.getElementById('tab-overview').classList.contains('hidden')) {
          drawWeightChart();
        }
      });
    }

    function renderAll() {
      renderDashboard();
      renderDailyTab();
      renderCalculatorTab();
      renderOverviewTab();
    }

    // 啟動應用程式
    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      initEvents();
      renderAll();
    });
  </script>
</body>
</html>
