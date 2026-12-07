# treasury-risk[index.html](https://github.com/user-attachments/files/35989978/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Treasury Risk Assessment & Profitability Dashboard</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,600;8..60,700&display=swap" rel="stylesheet">
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
            serif: ['"Source Serif 4"', 'serif'],
          },
          colors: {
            surface: {
              bg: '#f8fafc',
              card: '#ffffff',
              border: '#e2e8f0',
              hover: '#f1f5f9',
              input: '#eff6ff',
              inputBorder: '#bfdbfe'
            },
            accent: {
              red: '#e11d48',
              amber: '#d97706',
              emerald: '#16a34a',
              cyan: '#0284c7',
              purple: '#7c3aed',
              blue: '#2563eb'
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #f8fafc;
      color: #1e293b;
      font-family: 'Plus Jakarta Sans', sans-serif;
    }
    .custom-scrollbar::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scrollbar::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 4px;
    }
    .glow-red {
      box-shadow: 0 4px 20px -2px rgba(225, 29, 72, 0.12);
    }
    .glow-sky {
      box-shadow: 0 4px 20px -2px rgba(2, 132, 199, 0.12);
    }
    input[type=range] {
      accent-color: #0284c7;
    }
    .active-card {
      border-color: #0284c7 !important;
      background-color: #f0f9ff !important;
      box-shadow: 0 4px 15px -2px rgba(2, 132, 199, 0.18);
    }
    input[type=number]::-webkit-inner-spin-button, 
    input[type=number]::-webkit-outer-spin-button { 
      -webkit-appearance: none; 
      margin: 0; 
    }
  </style>
</head>
<body class="min-h-screen p-3 sm:p-6 lg:p-8 custom-scrollbar">

  <div class="max-w-7xl mx-auto space-y-6">

    <!-- 1. HEADER SECTION -->
    <header class="bg-white border border-slate-200 rounded-2xl p-6 lg:p-8 flex flex-col md:flex-row md:items-center md:justify-between gap-4 relative overflow-hidden shadow-sm">
      <div class="absolute -right-20 -top-20 w-80 h-80 bg-sky-500/10 rounded-full blur-3xl pointer-events-none"></div>
      <div class="absolute right-60 -bottom-20 w-60 h-60 bg-blue-500/10 rounded-full blur-3xl pointer-events-none"></div>
      
      <div class="space-y-2 z-10">
        <div class="flex items-center gap-3">
          <div class="p-2.5 bg-sky-50 border border-sky-200 rounded-xl text-sky-700">
            <i data-lucide="landmark" class="w-7 h-7"></i>
          </div>
          <div>
            <h1 class="text-2xl lg:text-3xl font-extrabold tracking-tight text-slate-900 flex items-center gap-2">
              Treasury Risk & Profitability Assessment Dashboard
            </h1>
            <p class="text-slate-600 text-sm font-medium">
              Automated Quantitative Risk Modeling, Live Market Feeds & Strategic Mitigation
            </p>
          </div>
        </div>
      </div>

      <div class="flex flex-col sm:flex-row items-start sm:items-center gap-3 z-10">
        <div class="flex flex-col items-end gap-1.5">
          <div class="flex items-center gap-2">
            <button id="fetchLiveBtn" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-emerald-600 hover:bg-emerald-700 text-white transition flex items-center gap-1.5 shadow-sm">
              <i data-lucide="zap" class="w-3.5 h-3.5"></i>
              Sync Live Data
            </button>
            <button id="resetBtn" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-900 text-white transition flex items-center gap-1.5 shadow-sm">
              <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
              Reset
            </button>
          </div>
          <span id="syncStatus" class="text-[11px] font-mono text-emerald-700 font-medium flex items-center">
            <span class="inline-block w-2 h-2 rounded-full bg-emerald-500 animate-pulse mr-1.5"></span>
            Automated Live Market Sync Active
          </span>
        </div>
        <div class="flex flex-wrap gap-2">
          <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 border border-slate-300 text-slate-700">
            <i data-lucide="graduation-cap" class="w-4 h-4 text-sky-600"></i>
            PGDM Securities Markets
          </span>
        </div>
      </div>
    </header>

    <!-- 2. KPI METRIC CARDS -->
    <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4">
      
      <!-- KPI 1 -->
      <div class="bg-white border border-slate-200 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between hover:border-slate-300 shadow-sm transition">
        <div class="flex items-center justify-between text-slate-500">
          <span class="text-xs uppercase tracking-wider font-semibold">Composite Risk Level</span>
          <i data-lucide="shield-alert" class="w-5 h-5 text-amber-600" id="kpi-risk-icon"></i>
        </div>
        <div class="my-3">
          <span id="kpi-overall-level" class="inline-flex items-center gap-2 px-3 py-1 bg-amber-50 border border-amber-200 text-amber-800 font-bold rounded-lg text-lg">
            Medium
          </span>
        </div>
        <div class="text-[11px] text-slate-500 flex justify-between">
          <span>Avg Macro Score:</span>
          <span id="kpi-avg-score" class="font-mono font-bold text-slate-800">65.2 / 100</span>
        </div>
      </div>

      <!-- KPI 2 -->
      <div class="bg-white border border-slate-200 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between hover:border-slate-300 shadow-sm transition">
        <div class="flex items-center justify-between text-slate-500">
          <span class="text-xs uppercase tracking-wider font-semibold">Borrowing Exposure</span>
          <i data-lucide="wallet" class="w-5 h-5 text-sky-600"></i>
        </div>
        <div class="my-3">
          <span id="kpi-borrowing" class="text-2xl font-bold font-mono text-slate-900 tracking-tight">₹10.00 Crore</span>
        </div>
        <div class="text-[11px] text-slate-500">Total Floating Debt Liability</div>
      </div>

      <!-- KPI 3 -->
      <div class="bg-white border border-slate-200 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between hover:border-slate-300 shadow-sm transition">
        <div class="flex items-center justify-between text-slate-500">
          <span class="text-xs uppercase tracking-wider font-semibold">Real Rate Cushion</span>
          <i data-lucide="percent" class="w-5 h-5 text-emerald-600"></i>
        </div>
        <div class="my-3">
          <span id="kpi-real-rate" class="text-2xl font-bold font-mono text-emerald-600 tracking-tight">+0.80%</span>
        </div>
        <div id="kpi-real-rate-sub" class="text-[11px] text-slate-500">Repo minus CPI</div>
      </div>

      <!-- KPI 4 -->
      <div class="bg-white border border-slate-200 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between hover:border-slate-300 shadow-sm transition">
        <div class="flex items-center justify-between text-slate-500">
          <span class="text-xs uppercase tracking-wider font-semibold">Adverse Interest Rate</span>
          <i data-lucide="trending-up" class="w-5 h-5 text-rose-600"></i>
        </div>
        <div class="my-3">
          <span id="kpi-adverse-rate" class="text-2xl font-bold font-mono text-rose-600 tracking-tight">9.00%</span>
        </div>
        <div id="kpi-adverse-sub" class="text-[11px] text-slate-500">Stressed Market Rate (+200 bps)</div>
      </div>

      <!-- KPI 5: Dynamic Additional Interest Cost -->
      <div class="bg-rose-50/70 border-2 border-rose-300 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between glow-red">
        <div class="flex items-center justify-between text-rose-900">
          <span class="text-xs uppercase tracking-wider font-semibold text-rose-800">Additional Cost</span>
          <span class="p-1 rounded-md bg-rose-200/80 text-rose-700">
            <i data-lucide="alert-octagon" class="w-4 h-4"></i>
          </span>
        </div>
        <div class="my-3">
          <span id="kpi-additional-cost" class="text-2xl font-extrabold font-mono text-rose-700 tracking-tight">₹20.00 Lakh</span>
        </div>
        <div class="text-[11px] text-rose-800/90 font-medium">Profitability Erosion (Dynamic)</div>
      </div>

    </section>

    <!-- 3. LIVE MACRO MARKET INPUTS & AUTOMATED ENGINE -->
    <section class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-200 pb-4">
        <div>
          <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
            <i data-lucide="sliders" class="w-5 h-5 text-sky-600"></i>
            Live Market Inputs & Automated Mathematical Engine
          </h2>
          <p class="text-xs text-slate-500 mt-0.5">Blue cells auto-fetch or are manually editable. All quantitative scores update live on keypress/sync.</p>
        </div>
        <div class="flex items-center gap-3 text-xs">
          <label class="flex items-center gap-2 cursor-pointer font-semibold text-slate-700">
            <input type="checkbox" id="autoSyncToggle" checked class="w-4 h-4 text-emerald-600 rounded accent-emerald-600">
            <span>Auto-Refresh Market Rates (30s)</span>
          </label>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        
        <!-- Input 1 -->
        <div class="bg-sky-50/50 border border-sky-200 p-3.5 rounded-xl space-y-1.5 focus-within:border-sky-500 focus-within:bg-sky-50 transition">
          <label for="repo" class="text-xs font-semibold text-slate-700 flex justify-between">
            <span>RBI Repo Rate</span>
            <span class="text-[10px] font-mono text-slate-500">MPC Benchmark</span>
          </label>
          <div class="flex items-center bg-white border border-sky-300 rounded-lg px-3 py-1.5 shadow-sm">
            <input type="number" id="repo" step="0.01" value="6.00" class="w-full bg-transparent text-sky-800 font-mono font-bold text-lg outline-none">
            <span class="text-sky-700 font-bold font-mono text-sm">%</span>
          </div>
          <span class="text-[10px] text-slate-500 block"><span id="src-repo">Source: RBI MPC Policy Rate</span></span>
        </div>

        <!-- Input 2 -->
        <div class="bg-sky-50/50 border border-sky-200 p-3.5 rounded-xl space-y-1.5 focus-within:border-sky-500 focus-within:bg-sky-50 transition">
          <label for="inflation" class="text-xs font-semibold text-slate-700 flex justify-between">
            <span>CPI Inflation (YoY)</span>
            <span class="text-[10px] font-mono text-slate-500">Latest Print</span>
          </label>
          <div class="flex items-center bg-white border border-sky-300 rounded-lg px-3 py-1.5 shadow-sm">
            <input type="number" id="inflation" step="0.01" value="4.45" class="w-full bg-transparent text-sky-800 font-mono font-bold text-lg outline-none">
            <span class="text-sky-700 font-bold font-mono text-sm">%</span>
          </div>
          <span class="text-[10px] text-slate-500 block"><span id="src-inflation">Source: MOSPI Retail Inflation</span></span>
        </div>

        <!-- Input 3 -->
        <div class="bg-sky-50/50 border border-sky-200 p-3.5 rounded-xl space-y-1.5 focus-within:border-sky-500 focus-within:bg-sky-50 transition">
          <label for="yield10y" class="text-xs font-semibold text-slate-700 flex justify-between">
            <span>10Y G-Sec Yield</span>
            <span class="text-[10px] font-mono text-slate-500">Benchmark Bond</span>
          </label>
          <div class="flex items-center bg-white border border-sky-300 rounded-lg px-3 py-1.5 shadow-sm">
            <input type="number" id="yield10y" step="0.01" value="6.83" class="w-full bg-transparent text-sky-800 font-mono font-bold text-lg outline-none">
            <span class="text-sky-700 font-bold font-mono text-sm">%</span>
          </div>
          <span class="text-[10px] text-slate-500 block"><span id="src-yield10y">Source: CCIL Market Close</span></span>
        </div>

        <!-- Input 4 -->
        <div class="bg-sky-50/50 border border-sky-200 p-3.5 rounded-xl space-y-1.5 focus-within:border-sky-500 focus-within:bg-sky-50 transition">
          <label for="usdinr" class="text-xs font-semibold text-slate-700 flex justify-between">
            <span>USD / INR Spot</span>
            <span class="text-[10px] font-mono text-emerald-600 font-bold" id="fxLiveBadge">● Live API</span>
          </label>
          <div class="flex items-center bg-white border border-sky-300 rounded-lg px-3 py-1.5 shadow-sm">
            <span class="text-sky-700 font-bold font-mono text-sm mr-1">₹</span>
            <input type="number" id="usdinr" step="0.01" value="95.71" class="w-full bg-transparent text-sky-800 font-mono font-bold text-lg outline-none">
          </div>
          <span class="text-[10px] text-slate-500 block"><span id="src-usdinr">Source: ExchangeRate API Stream</span></span>
        </div>

      </div>

      <!-- Advanced Range Parameters -->
      <details class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 text-xs">
        <summary class="cursor-pointer font-semibold text-sky-700 hover:text-sky-800 flex items-center justify-between select-none">
          <span class="flex items-center gap-2">
            <i data-lucide="settings-2" class="w-4 h-4"></i>
            Advanced Range Parameters (Used by FX & Market Risk Formulas)
          </span>
          <span class="text-[11px] text-slate-500 font-normal">Expand range parameters</span>
        </summary>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mt-3 pt-3 border-t border-slate-200">
          <div class="cell space-y-1">
            <label for="fxLow" class="text-slate-600 font-semibold">USD/INR 52-Week Low</label>
            <div class="flex items-center bg-white border border-slate-300 rounded-lg px-2.5 py-1">
              <span class="text-slate-500 font-mono mr-1">₹</span>
              <input type="number" id="fxLow" step="0.01" value="86.92" class="w-full bg-transparent text-slate-800 font-mono font-bold outline-none">
            </div>
          </div>
          <div class="cell space-y-1">
            <label for="fxHigh" class="text-slate-600 font-semibold">USD/INR 52-Week High</label>
            <div class="flex items-center bg-white border border-slate-300 rounded-lg px-2.5 py-1">
              <span class="text-slate-500 font-mono mr-1">₹</span>
              <input type="number" id="fxHigh" step="0.01" value="96.97" class="w-full bg-transparent text-slate-800 font-mono font-bold outline-none">
            </div>
          </div>
          <div class="cell space-y-1">
            <label for="yLow" class="text-slate-600 font-semibold">10Y Yield 4-Week Low</label>
            <div class="flex items-center bg-white border border-slate-300 rounded-lg px-2.5 py-1">
              <input type="number" id="yLow" step="0.01" value="6.75" class="w-full bg-transparent text-slate-800 font-mono font-bold outline-none">
              <span class="text-slate-500 font-mono ml-1">%</span>
            </div>
          </div>
          <div class="cell space-y-1">
            <label for="yHigh" class="text-slate-600 font-semibold">10Y Yield 4-Week High</label>
            <div class="flex items-center bg-white border border-slate-300 rounded-lg px-2.5 py-1">
              <input type="number" id="yHigh" step="0.01" value="6.86" class="w-full bg-transparent text-slate-800 font-mono font-bold outline-none">
              <span class="text-slate-500 font-mono ml-1">%</span>
            </div>
          </div>
        </div>
      </details>
    </section>

    <!-- 4. RISK OVERVIEW MATRIX -->
    <section class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-200 pb-4">
        <div>
          <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
            <i data-lucide="layout-grid" class="w-5 h-5 text-sky-600"></i>
            Treasury Risk Universe & Live Impact Matrix
          </h2>
          <p class="text-xs text-slate-500 mt-0.5">Categorized breakdown of primary balance sheet risks, dynamic scores, and mitigations</p>
        </div>
        <div id="matrix-counts" class="flex items-center gap-2 text-xs">
          <!-- Populated by JavaScript -->
        </div>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-700 border-collapse">
          <thead>
            <tr class="border-b border-slate-200 text-xs uppercase tracking-wider text-slate-500 bg-slate-50">
              <th class="py-3.5 px-4 font-semibold rounded-l-lg">Code</th>
              <th class="py-3.5 px-4 font-semibold">Risk Factor</th>
              <th class="py-3.5 px-4 font-semibold">Live Score</th>
              <th class="py-3.5 px-4 font-semibold">Risk Level</th>
              <th class="py-3.5 px-4 font-semibold">Profitability Impact</th>
              <th class="py-3.5 px-4 font-semibold rounded-r-lg">Key Mitigation Strategy</th>
            </tr>
          </thead>
          <tbody id="risk-matrix-body" class="divide-y divide-slate-200">
            <!-- Dynamically populated by recalculateModel() -->
          </tbody>
        </table>
      </div>
    </section>

    <!-- 5. RISK VS PROFITABILITY CHART & ACTIVE INSPECTOR -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- Chart Card -->
      <div class="lg:col-span-8 bg-white border border-slate-200 rounded-2xl p-6 shadow-sm flex flex-col justify-between">
        <div class="flex items-center justify-between border-b border-slate-200 pb-3 mb-4">
          <div>
            <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
              <i data-lucide="bar-chart-3" class="w-5 h-5 text-sky-600"></i>
              Quantitative Risk Score Overview (0 – 100 Scale)
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Bars dynamically recalculate from live macro formulas. Click or hover any bar to inspect.</p>
          </div>
          <span class="text-xs bg-slate-100 text-slate-700 px-3 py-1 rounded-md border border-slate-300 font-mono">Live Sync</span>
        </div>

        <div class="relative h-72 sm:h-80 w-full">
          <canvas id="riskChart"></canvas>
        </div>
      </div>

      <!-- Active Insight Card -->
      <div class="lg:col-span-4 bg-white border border-slate-200 rounded-2xl p-6 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between border-b border-slate-200 pb-3 mb-4">
            <h3 class="text-sm uppercase tracking-wider font-bold text-slate-700 flex items-center gap-2">
              <i data-lucide="info" class="w-4 h-4 text-sky-600"></i>
              Active Risk Inspector
            </h3>
            <span id="detail-risk-level" class="px-2 py-0.5 text-xs font-bold rounded bg-rose-100 text-rose-800 border border-rose-300">High Impact</span>
          </div>

          <div id="risk-detail-content" class="space-y-3">
            <div>
              <div class="text-[11px] uppercase tracking-wider text-slate-500 font-semibold">Selected Risk</div>
              <div id="detail-risk-name" class="text-base font-bold text-slate-900 flex items-center justify-between">
                <span>Interest Rate Risk</span>
                <span id="detail-risk-score-badge" class="font-mono text-xs text-rose-700 font-bold">73.4 / 100</span>
              </div>
            </div>
            
            <!-- Live Plugged Formula Block -->
            <div>
              <div class="text-[11px] uppercase tracking-wider text-slate-500 font-semibold mb-1">Live Formula Calculation</div>
              <div id="detail-formula-block" class="font-mono text-xs text-sky-900 bg-sky-50 border border-sky-200 rounded-lg p-2.5 leading-relaxed">
                <!-- Plugged formula injected via JS -->
              </div>
            </div>

            <div>
              <div class="text-[11px] uppercase tracking-wider text-slate-500 font-semibold">Underlying Cause</div>
              <div id="detail-cause" class="text-xs text-slate-700">Macro rate hikes & upward yield curve shifts</div>
            </div>
            <div>
              <div class="text-[11px] uppercase tracking-wider text-slate-500 font-semibold">Profitability Impact</div>
              <div id="detail-impact" class="text-xs text-rose-700 font-medium">Higher interest payout on floating liabilities & bond price drops</div>
            </div>
            <div>
              <div class="text-[11px] uppercase tracking-wider text-slate-500 font-semibold">Prescribed Mitigation</div>
              <div id="detail-mitigation" class="text-xs text-emerald-700 font-mono">Interest Rate Swaps (IRS), Duration matching</div>
            </div>
          </div>
        </div>

        <div class="mt-4 pt-3 border-t border-slate-200 text-[11px] text-slate-500 flex items-center gap-1.5">
          <i data-lucide="mouse-pointer" class="w-3.5 h-3.5 text-sky-600"></i>
          Select any risk to sync Inspector & Mitigation panel.
        </div>
      </div>

    </section>

    <!-- 6. MATHEMATICAL METHODOLOGY CARDS (GRID) -->
    <section class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-4">
      <div class="border-b border-slate-200 pb-3">
        <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
          <i data-lucide="function-square" class="w-5 h-5 text-sky-600"></i>
          Formula Breakdown & Qualitative Risk Selectors
        </h2>
        <p class="text-xs text-slate-500 mt-0.5">Plugged formulas update instantly as macro inputs change. Qualitative risks use analyst assessment selectors.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="detailGrid">
        <!-- Dynamically rendered formula cards -->
      </div>
    </section>

    <!-- 7 & 8. INTERACTIVE SCENARIO CALCULATORS (GRID) -->
    <section class="grid grid-cols-1 lg:grid-cols-2 gap-6">

      <!-- 7. INTEREST RATE SCENARIO CALCULATOR -->
      <div class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-5">
        
        <div class="flex items-center justify-between border-b border-slate-200 pb-3">
          <div>
            <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
              <i data-lucide="calculator" class="w-5 h-5 text-sky-600"></i>
              Interest Rate Risk Scenario Analysis
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Model the impact of benchmark rate changes on debt servicing expenses</p>
          </div>
          
          <div class="flex items-center gap-1">
            <button onclick="setInterestPresetBps(100000000, 200)" class="text-[11px] bg-slate-100 hover:bg-slate-200 text-slate-700 px-2 py-1 rounded border border-slate-300 transition">Base</button>
            <button onclick="setInterestPresetBps(100000000, 150)" class="text-[11px] bg-sky-50 hover:bg-sky-100 text-sky-800 px-2 py-1 rounded border border-sky-200 transition">+150bps</button>
            <button onclick="setInterestPresetBps(250000000, 300)" class="text-[11px] bg-rose-50 hover:bg-rose-100 text-rose-800 px-2 py-1 rounded border border-rose-200 transition">Stress</button>
          </div>
        </div>

        <!-- Inputs -->
        <div class="space-y-4 text-sm">
          <div>
            <div class="flex justify-between text-xs mb-1.5">
              <label class="text-slate-700 font-semibold">Borrowing Principal</label>
              <span id="label-borrowing" class="font-mono text-sky-700 font-bold">₹10.00 Crore</span>
            </div>
            <input id="input-borrowing" type="range" min="10000000" max="1000000000" step="5000000" value="100000000" class="w-full h-2 bg-slate-200 rounded-lg cursor-pointer">
            <div class="flex justify-between text-[10px] text-slate-500 mt-1">
              <span>₹1 Cr</span>
              <span>₹50 Cr</span>
              <span>₹100 Cr</span>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-4">
            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <label class="text-slate-700 font-semibold">Current Rate</label>
                <span id="label-current-rate" class="font-mono text-emerald-700 font-bold">7.00%</span>
              </div>
              <input id="input-current-rate" type="range" min="3" max="15" step="0.05" value="7.25" class="w-full h-2 bg-slate-200 rounded-lg cursor-pointer">
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <label class="text-slate-700 font-semibold">New / Stressed Rate</label>
                <span id="label-new-rate" class="font-mono text-rose-700 font-bold">9.00%</span>
              </div>
              <input id="input-new-rate" type="range" min="3" max="18" step="0.05" value="9.25" class="w-full h-2 bg-slate-200 rounded-lg cursor-pointer">
            </div>
          </div>
        </div>

        <!-- Calculated Summary Box -->
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
          <div class="grid grid-cols-2 gap-3 text-xs">
            <div class="bg-white p-2.5 rounded-lg border border-slate-200 shadow-sm">
              <span class="text-slate-500 block text-[11px]">Current Interest Cost</span>
              <span id="calc-current-interest" class="font-mono text-sm font-bold text-slate-900">₹70.00 Lakh</span>
            </div>
            <div class="bg-white p-2.5 rounded-lg border border-slate-200 shadow-sm">
              <span class="text-slate-500 block text-[11px]">New Interest Cost</span>
              <span id="calc-new-interest" class="font-mono text-sm font-bold text-slate-800">₹90.00 Lakh</span>
            </div>
          </div>

          <div class="p-3 bg-rose-100/70 border border-rose-300 rounded-xl flex items-center justify-between">
            <div>
              <span class="text-xs uppercase tracking-wider text-rose-900 font-bold block">Additional Interest Cost</span>
              <span class="text-[11px] text-rose-700">Direct hit to net profit</span>
            </div>
            <div id="calc-diff-interest" class="text-xl font-mono font-extrabold text-rose-700">
              ₹20.00 Lakh
            </div>
          </div>

          <p class="text-xs text-slate-600 italic bg-white p-2.5 rounded-lg border-l-2 border-amber-500 shadow-sm">
            “An increase in the borrowing rate reduces treasury profitability by increasing financing costs.”
          </p>
        </div>

      </div>

      <!-- 8. FX RISK SCENARIO CALCULATOR -->
      <div class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-5">
        
        <div class="flex items-center justify-between border-b border-slate-200 pb-3">
          <div>
            <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
              <i data-lucide="badge-dollar-sign" class="w-5 h-5 text-emerald-600"></i>
              Foreign Exchange (FX) Risk Scenario Model
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">Examine rupee depreciation impact on foreign payables / imports</p>
          </div>
          
          <div class="flex items-center gap-1">
            <button onclick="setFxPresetDelta(1000000, 3)" class="text-[11px] bg-slate-100 hover:bg-slate-200 text-slate-700 px-2 py-1 rounded border border-slate-300 transition">Base</button>
            <button onclick="setFxPresetDelta(2000000, 4.5)" class="text-[11px] bg-emerald-50 hover:bg-emerald-100 text-emerald-800 px-2 py-1 rounded border border-emerald-200 transition">Depr +4.5</button>
            <button onclick="setFxPresetDelta(5000000, 6.5)" class="text-[11px] bg-rose-50 hover:bg-rose-100 text-rose-800 px-2 py-1 rounded border border-rose-200 transition">Shock</button>
          </div>
        </div>

        <!-- Inputs -->
        <div class="space-y-4 text-sm">
          <div>
            <div class="flex justify-between text-xs mb-1.5">
              <label class="text-slate-700 font-semibold">Foreign Currency Exposure (USD)</label>
              <span id="label-fx-exposure" class="font-mono text-emerald-700 font-bold">$1,000,000 ($1M)</span>
            </div>
            <input id="input-fx-exposure" type="range" min="100000" max="10000000" step="100000" value="1000000" class="w-full h-2 bg-slate-200 rounded-lg cursor-pointer">
            <div class="flex justify-between text-[10px] text-slate-500 mt-1">
              <span>$100K</span>
              <span>$5M</span>
              <span>$10M</span>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-4">
            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <label class="text-slate-700 font-semibold">Current USD/INR</label>
                <span id="label-fx-spot" class="font-mono text-emerald-700 font-bold">₹84.00</span>
              </div>
              <input id="input-fx-spot" type="range" min="70" max="130" step="0.01" value="95.71" class="w-full h-2 bg-slate-200 rounded-lg cursor-pointer">
            </div>

            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <label class="text-slate-700 font-semibold">Adverse USD/INR</label>
                <span id="label-fx-stress" class="font-mono text-rose-700 font-bold">₹87.00</span>
              </div>
              <input id="input-fx-stress" type="range" min="70" max="140" step="0.01" value="98.71" class="w-full h-2 bg-slate-200 rounded-lg cursor-pointer">
            </div>
          </div>
        </div>

        <!-- FX Calculated Summary Box -->
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
          <div class="grid grid-cols-2 gap-3 text-xs">
            <div class="bg-white p-2.5 rounded-lg border border-slate-200 shadow-sm">
              <span class="text-slate-500 block text-[11px]">Current INR Cost</span>
              <span id="calc-fx-current" class="font-mono text-sm font-bold text-slate-900">₹8.40 Crore</span>
            </div>
            <div class="bg-white p-2.5 rounded-lg border border-slate-200 shadow-sm">
              <span class="text-slate-500 block text-[11px]">Adverse INR Cost</span>
              <span id="calc-fx-adverse" class="font-mono text-sm font-bold text-slate-800">₹8.70 Crore</span>
            </div>
          </div>

          <div class="p-3 bg-rose-100/70 border border-rose-300 rounded-xl flex items-center justify-between">
            <div>
              <span class="text-xs uppercase tracking-wider text-rose-900 font-bold block">Additional INR Obligation</span>
              <span class="text-[11px] text-rose-700">Forex exchange loss</span>
            </div>
            <div id="calc-fx-diff" class="text-xl font-mono font-extrabold text-rose-700">
              ₹30.00 Lakh
            </div>
          </div>

          <p class="text-xs text-slate-600 italic bg-white p-2.5 rounded-lg border-l-2 border-emerald-500 shadow-sm">
            “An increase in USD/INR increases the domestic INR cost of foreign currency liabilities, eroding net operating margins.”
          </p>
        </div>

      </div>

    </section>

    <!-- 9. RISK TRANSMISSION MECHANISM CASCADE -->
    <section class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-5">
      <div class="flex items-center justify-between border-b border-slate-200 pb-3">
        <div>
          <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
            <i data-lucide="git-branch" class="w-5 h-5 text-sky-600"></i>
            Risk Transmission Cascade Flow
          </h2>
          <p class="text-xs text-slate-500 mt-0.5">Visualizing propagation sequence: Macro Trigger → Financial Consequence → Profitability Erosion</p>
        </div>
        <span class="text-xs font-mono bg-slate-100 text-slate-700 px-3 py-1 rounded border border-slate-300">6-Stage Cascade</span>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        
        <!-- Card 1 -->
        <div onclick="selectRiskByName('Interest Rate Risk')" class="bg-slate-50 border border-slate-200 p-4 rounded-xl space-y-3 hover:border-sky-400 cursor-pointer transition">
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-rose-600"></span>
              Interest Rate Risk
            </span>
            <span class="text-[10px] text-rose-800 font-mono bg-rose-100 px-2 py-0.5 rounded border border-rose-200">High Impact</span>
          </div>
          <div class="flex items-center gap-2 text-xs text-slate-700">
            <span class="px-2 py-1 bg-white rounded border border-slate-200 text-slate-800 flex-1 shadow-sm">Higher borrowing cost</span>
            <i data-lucide="arrow-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
            <span class="px-2 py-1 bg-rose-50 border border-rose-200 text-rose-800 font-semibold rounded shrink-0">Lower Profit</span>
          </div>
        </div>

        <!-- Card 2 -->
        <div onclick="selectRiskByName('FX Risk')" class="bg-slate-50 border border-slate-200 p-4 rounded-xl space-y-3 hover:border-sky-400 cursor-pointer transition">
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-rose-600"></span>
              FX Risk
            </span>
            <span class="text-[10px] text-rose-800 font-mono bg-rose-100 px-2 py-0.5 rounded border border-rose-200">High Impact</span>
          </div>
          <div class="flex items-center gap-2 text-xs text-slate-700">
            <span class="px-2 py-1 bg-white rounded border border-slate-200 text-slate-800 flex-1 shadow-sm">Higher INR obligation</span>
            <i data-lucide="arrow-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
            <span class="px-2 py-1 bg-rose-50 border border-rose-200 text-rose-800 font-semibold rounded shrink-0">Lower Profit</span>
          </div>
        </div>

        <!-- Card 3 -->
        <div onclick="selectRiskByName('Liquidity Risk')" class="bg-slate-50 border border-slate-200 p-4 rounded-xl space-y-3 hover:border-sky-400 cursor-pointer transition">
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-rose-600"></span>
              Liquidity Risk
            </span>
            <span class="text-[10px] text-rose-800 font-mono bg-rose-100 px-2 py-0.5 rounded border border-rose-200">High Impact</span>
          </div>
          <div class="flex items-center gap-2 text-xs text-slate-700">
            <span class="px-2 py-1 bg-white rounded border border-slate-200 text-slate-800 flex-1 shadow-sm">Expensive emergency funding</span>
            <i data-lucide="arrow-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
            <span class="px-2 py-1 bg-rose-50 border border-rose-200 text-rose-800 font-semibold rounded shrink-0">Lower Profit</span>
          </div>
        </div>

        <!-- Card 4 -->
        <div onclick="selectRiskByName('Credit Risk')" class="bg-slate-50 border border-slate-200 p-4 rounded-xl space-y-3 hover:border-sky-400 cursor-pointer transition">
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-amber-500"></span>
              Credit Risk
            </span>
            <span class="text-[10px] text-amber-800 font-mono bg-amber-100 px-2 py-0.5 rounded border border-amber-200">Medium Impact</span>
          </div>
          <div class="flex items-center gap-2 text-xs text-slate-700">
            <span class="px-2 py-1 bg-white rounded border border-slate-200 text-slate-800 flex-1 shadow-sm">Default / investment loss</span>
            <i data-lucide="arrow-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
            <span class="px-2 py-1 bg-rose-50 border border-rose-200 text-rose-800 font-semibold rounded shrink-0">Lower Profit</span>
          </div>
        </div>

        <!-- Card 5 -->
        <div onclick="selectRiskByName('Market Risk')" class="bg-slate-50 border border-slate-200 p-4 rounded-xl space-y-3 hover:border-sky-400 cursor-pointer transition">
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-amber-500"></span>
              Market Risk
            </span>
            <span class="text-[10px] text-amber-800 font-mono bg-amber-100 px-2 py-0.5 rounded border border-amber-200">Medium Impact</span>
          </div>
          <div class="flex items-center gap-2 text-xs text-slate-700">
            <span class="px-2 py-1 bg-white rounded border border-slate-200 text-slate-800 flex-1 shadow-sm">Valuation / MTM write-down</span>
            <i data-lucide="arrow-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
            <span class="px-2 py-1 bg-rose-50 border border-rose-200 text-rose-800 font-semibold rounded shrink-0">Lower Profit</span>
          </div>
        </div>

        <!-- Card 6 -->
        <div onclick="selectRiskByName('Operational Risk')" class="bg-slate-50 border border-slate-200 p-4 rounded-xl space-y-3 hover:border-sky-400 cursor-pointer transition">
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-amber-500"></span>
              Operational Risk
            </span>
            <span class="text-[10px] text-amber-800 font-mono bg-amber-100 px-2 py-0.5 rounded border border-amber-200">Medium Impact</span>
          </div>
          <div class="flex items-center gap-2 text-xs text-slate-700">
            <span class="px-2 py-1 bg-white rounded border border-slate-200 text-slate-800 flex-1 shadow-sm">Transaction / system leak</span>
            <i data-lucide="arrow-right" class="w-4 h-4 text-slate-400 shrink-0"></i>
            <span class="px-2 py-1 bg-rose-50 border border-rose-200 text-rose-800 font-semibold rounded shrink-0">Lower Profit</span>
          </div>
        </div>

      </div>
    </section>

    <!-- 10. RISK MITIGATION PANEL -->
    <section class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm space-y-5" id="mitigation-section">
      <div class="flex items-center justify-between border-b border-slate-200 pb-3">
        <div>
          <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
            <i data-lucide="shield-check" class="w-5 h-5 text-emerald-600"></i>
            Treasury Risk Mitigation Architecture
          </h2>
          <p class="text-xs text-slate-500 mt-0.5">Click on any risk card to highlight and review specific defensive protocols</p>
        </div>
        <span class="text-xs bg-slate-100 text-slate-700 px-3 py-1 rounded border border-slate-300 font-medium">6 Tactical Pillars</span>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="mitigation-cards">
        
        <!-- Panel 1 -->
        <div data-risk="Interest Rate Risk" class="mitigation-card active-card bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-sky-400 cursor-pointer transition flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-bold text-slate-900 group-hover:text-sky-700 transition flex items-center gap-2">
                <i data-lucide="trending-up" class="w-4 h-4 text-sky-600"></i>
                Interest Rate Risk
              </h3>
              <span class="text-[10px] uppercase font-bold text-sky-800 bg-sky-100 px-2 py-0.5 rounded border border-sky-200">Hedging</span>
            </div>
            <ul class="space-y-2 text-xs text-slate-700">
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Monitor interest-rate exposure continuously across tenors</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Use Interest Rate Swaps (IRS) & FRAs where appropriate</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Actively manage asset-liability modified duration gap</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Panel 2 -->
        <div data-risk="FX Risk" class="mitigation-card bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-sky-400 cursor-pointer transition flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-bold text-slate-900 group-hover:text-sky-700 transition flex items-center gap-2">
                <i data-lucide="refresh-cw" class="w-4 h-4 text-emerald-600"></i>
                FX Risk
              </h3>
              <span class="text-[10px] uppercase font-bold text-emerald-800 bg-emerald-100 px-2 py-0.5 rounded border border-emerald-200">Derivatives</span>
            </div>
            <ul class="space-y-2 text-xs text-slate-700">
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Lock forward contracts for committed foreign liabilities</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Execute currency options for asymmetric downside protection</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Match foreign currency inflows and outflows (Natural hedge)</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Panel 3 -->
        <div data-risk="Liquidity Risk" class="mitigation-card bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-sky-400 cursor-pointer transition flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-bold text-slate-900 group-hover:text-sky-700 transition flex items-center gap-2">
                <i data-lucide="droplets" class="w-4 h-4 text-cyan-600"></i>
                Liquidity Risk
              </h3>
              <span class="text-[10px] uppercase font-bold text-cyan-800 bg-cyan-100 px-2 py-0.5 rounded border border-cyan-200">Buffer</span>
            </div>
            <ul class="space-y-2 text-xs text-slate-700">
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Maintain adequate High-Quality Liquid Asset (HQLA) buffer</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Forecast multi-horizon rolling cash flows (Daily to 90-day)</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Diversify funding sources across CP, CD, Repo & lines of credit</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Panel 4 -->
        <div data-risk="Credit Risk" class="mitigation-card bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-sky-400 cursor-pointer transition flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-bold text-slate-900 group-hover:text-sky-700 transition flex items-center gap-2">
                <i data-lucide="award" class="w-4 h-4 text-purple-600"></i>
                Credit Risk
              </h3>
              <span class="text-[10px] uppercase font-bold text-purple-800 bg-purple-100 px-2 py-0.5 rounded border border-purple-200">Limits</span>
            </div>
            <ul class="space-y-2 text-xs text-slate-700">
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Set and enforce granular single & group counterparty limits</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Monitor external credit rating migrations and CDS spreads</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Diversify exposures across top-tier banking counterparties</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Panel 5 -->
        <div data-risk="Market Risk" class="mitigation-card bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-sky-400 cursor-pointer transition flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-bold text-slate-900 group-hover:text-sky-700 transition flex items-center gap-2">
                <i data-lucide="line-chart" class="w-4 h-4 text-amber-600"></i>
                Market Risk
              </h3>
              <span class="text-[10px] uppercase font-bold text-amber-800 bg-amber-100 px-2 py-0.5 rounded border border-amber-200">VaR Control</span>
            </div>
            <ul class="space-y-2 text-xs text-slate-700">
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Establish strict Value-at-Risk (VaR) & stop-loss mandates</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Diversify investments across G-Secs, T-Bills, and High-grade CPs</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Daily Mark-to-Market (MTM) revaluation and stress tests</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Panel 6 -->
        <div data-risk="Operational Risk" class="mitigation-card bg-slate-50 border border-slate-200 rounded-xl p-5 hover:border-sky-400 cursor-pointer transition flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-bold text-slate-900 group-hover:text-sky-700 transition flex items-center gap-2">
                <i data-lucide="settings" class="w-4 h-4 text-slate-600"></i>
                Operational Risk
              </h3>
              <span class="text-[10px] uppercase font-bold text-slate-800 bg-slate-200 px-2 py-0.5 rounded border border-slate-300">Governance</span>
            </div>
            <ul class="space-y-2 text-xs text-slate-700">
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Strengthen Maker-Checker internal financial controls</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Rigorous segregation of duties (Front, Mid, and Back Office)</span>
              </li>
              <li class="flex items-start gap-2">
                <i data-lucide="check" class="w-3.5 h-3.5 text-emerald-600 shrink-0 mt-0.5"></i>
                <span>Automate Straight-Through Processing (STP) and reconciliation</span>
              </li>
            </ul>
          </div>
        </div>

      </div>
    </section>

    <!-- 11. ASSUMPTIONS & FINAL TAKEAWAY -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      
      <!-- Assumptions Note -->
      <div class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm flex flex-col justify-between">
        <div class="space-y-2">
          <div class="flex items-center gap-2 text-slate-700 text-sm font-bold uppercase tracking-wider">
            <i data-lucide="file-text" class="w-4 h-4 text-sky-600"></i>
            Assumptions & Live Data Sync
          </div>
          <p id="assumptionsText" class="text-xs text-slate-600 leading-relaxed">Loading latest market snapshot…</p>
        </div>
        <div class="mt-4 pt-3 border-t border-slate-200 text-[11px] text-slate-500 font-mono">
          PGDM Securities Markets / NISM Framework Reference
        </div>
      </div>

      <!-- Key Takeaway -->
      <div class="lg:col-span-2 bg-gradient-to-r from-sky-50 via-white to-slate-50 border border-sky-200 rounded-2xl p-6 shadow-sm flex flex-col justify-between relative overflow-hidden">
        <div class="absolute right-0 bottom-0 w-60 h-60 bg-sky-500/5 rounded-full blur-2xl pointer-events-none"></div>

        <div class="space-y-4 z-10">
          <div class="flex items-center gap-2 text-sky-800 font-bold text-sm uppercase tracking-wider">
            <i data-lucide="target" class="w-5 h-5 text-sky-600"></i>
            Executive Summary & Key Takeaway
          </div>

          <div class="space-y-3">
            <blockquote class="border-l-4 border-sky-600 pl-3 text-sm md:text-base font-semibold text-slate-900 italic">
              “Treasury profitability is not only about generating returns. It depends on controlling interest rate, FX, liquidity, credit, market and operational risks.”
            </blockquote>

            <p class="text-xs md:text-sm text-slate-700 pl-4 leading-relaxed">
              “Effective risk management protects cash flows, controls financial costs and supports sustainable profitability.”
            </p>
          </div>
        </div>

        <div class="mt-4 pt-3 border-t border-slate-200 flex items-center justify-between text-xs text-slate-500 z-10">
          <span>PGDM (Securities Markets) Treasury Risk & Analytics</span>
          <span class="text-sky-700 font-medium">Executive Summary</span>
        </div>
      </div>

    </div>

    <!-- FOOTER -->
    <footer class="text-center text-xs text-slate-500 py-3 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-2">
      <div>PGDM Securities Markets &bull; Treasury Risk Assessment & Profitability Dashboard</div>
      <div>Designed for Interactive Classroom & Treasury Desk Presentation</div>
    </footer>

  </div>

  <!-- JAVASCRIPT LOGIC & MATHEMATICAL MODEL ENGINE -->
  <script>
    // Risk Level Definition Maps (Light Mode Palette)
    const LEVEL = { 
      high: { key:'High', color:'#e11d48', bg:'#ffe4e6', border:'#fecdd3' }, 
      mid: { key:'Medium', color:'#d97706', bg:'#fef3c7', border:'#fde68a' }, 
      low: { key:'Low', color:'#16a34a', bg:'#dcfce7', border:'#bbf7d0' } 
    };

    function levelFor(score) {
      if (score >= 66) return LEVEL.high;
      if (score >= 33) return LEVEL.mid;
      return LEVEL.low;
    }

    function clamp(v, min, max) { return Math.max(min, Math.min(max, v)); }
    function n(id) { return parseFloat(document.getElementById(id).value) || 0; }
    function fmt(v) { return (Math.round(v * 10) / 10).toFixed(1); }

    // Built-in snapshot: used when data.json cannot be loaded (e.g. file opened by double-click).
    // Latest official prints as of 7 Dec 2026: RBI repo 6.00% (MPC 4 Dec), CPI 6.09% (Oct, MoSPI), 10Y ~7.38% (4 Dec).
    const DEFAULTS = {
      repo: 6.00,
      inflation: 6.09,
      yield10y: 7.38,
      usdinr: 95.71,
      fxLow: 86.92,
      fxHigh: 96.97,
      yLow: 7.29,
      yHigh: 7.49
    };
    const SNAPSHOT = {
      repo:      { source: 'RBI MPC Resolution',          asOf: '2026-12-04' },
      inflation: { source: 'MoSPI CPI (Oct 2026)',        asOf: '2026-11-12' },
      yield10y:  { source: 'Benchmark 10Y G-Sec, post-policy', asOf: '2026-12-04' }
    };
    let snapshotApplied = false;

    // Manual Qualitative Override State
    const manualLevels = { credit: 'mid', operational: 'mid' };
    const manualScoreOf = { low: 15, mid: 50, high: 82 };

    // Indian Currency Formatter Helper
    function formatIndianCurrency(num) {
      if (isNaN(num)) return '₹0.00';
      const absNum = Math.abs(num);
      const sign = num < 0 ? '-' : '';
      
      if (absNum >= 10000000) { // >= 1 Crore
        return sign + '₹' + (absNum / 10000000).toFixed(2) + ' Crore';
      } else if (absNum >= 100000) { // >= 1 Lakh
        return sign + '₹' + (absNum / 100000).toFixed(2) + ' Lakh';
      } else {
        return sign + '₹' + absNum.toLocaleString('en-IN', { maximumFractionDigits: 2 });
      }
    }

    // Dynamic Treasury Risk Calculation Engine
    function computeAllRisks() {
      const repo = n('repo'), inflation = n('inflation'), yield10y = n('yield10y'), usdinr = n('usdinr');
      const fxLow = n('fxLow'), fxHigh = n('fxHigh'), yLow = n('yLow'), yHigh = n('yHigh');

      const realRate = repo - inflation;
      const interestScore = clamp(100 - realRate * 33.3, 0, 100);

      const termSpread = yield10y - repo;
      const liquidityScore = clamp(100 - termSpread * 40, 0, 100);

      const fxRange = Math.max(fxHigh - fxLow, 0.01);
      const fxScore = clamp(((usdinr - fxLow) / fxRange) * 100, 0, 100);

      const yRange = Math.max(yHigh - yLow, 0.01);
      const marketScore = clamp(((yield10y - yLow) / yRange) * 100, 0, 100);

      const creditScore = manualScoreOf[manualLevels.credit];
      const operationalScore = manualScoreOf[manualLevels.operational];

      return [
        {
          code: 'TR-01', 
          name: 'Interest Rate Risk', 
          score: interestScore, 
          hasFormula: true,
          formula: 'Score = 100 − (Repo − CPI) × 33.3',
          plugged: `= 100 − (${fmt(repo)} − ${fmt(inflation)}) × 33.3 = ${fmt(interestScore)}`,
          cause: 'Macro monetary tightening, repo hikes & yield shifts',
          impact: 'Higher borrowing cost & marked-to-market bond valuation loss',
          mitigation: 'Interest Rate Swaps (IRS), duration matching',
          source: 'Inputs: Repo Rate, CPI Inflation'
        },
        {
          code: 'TR-02', 
          name: 'Liquidity Risk', 
          score: liquidityScore, 
          hasFormula: true,
          formula: 'Score = 100 − (10Y Yield − Repo) × 40',
          plugged: `= 100 − (${fmt(yield10y)} − ${fmt(repo)}) × 40 = ${fmt(liquidityScore)}`,
          cause: 'Asset-liability maturity mismatch & sudden cash drain',
          impact: 'Emergency expensive short-term borrowing & liquidity crunch',
          mitigation: 'HQLA liquidity buffers, multi-horizon cash forecasts',
          source: 'Inputs: 10Y G-Sec Yield, Repo Rate'
        },
        {
          code: 'TR-03', 
          name: 'Credit Risk', 
          score: creditScore, 
          hasFormula: false, 
          manualId: 'credit',
          formula: 'Analyst Rating Assessment',
          plugged: `Current Setting: ${manualLevels.credit.toUpperCase()} (${creditScore} / 100)`,
          cause: 'Counterparty insolvency & bond issuer rating downgrade',
          impact: 'Principal default write-offs & bad loan provisions',
          mitigation: 'Counterparty exposure limits, continuous rating tracking',
          source: 'Analyst judgment — set from exposure list'
        },
        {
          code: 'TR-04', 
          name: 'FX Risk', 
          score: fxScore, 
          hasFormula: true,
          formula: 'Score = (USD/INR − 52W Low) ÷ (52W High − 52W Low) × 100',
          plugged: `= (${fmt(usdinr)} − ${fmt(fxLow)}) ÷ (${fmt(fxHigh)} − ${fmt(fxLow)}) × 100 = ${fmt(fxScore)}`,
          cause: 'Exchange rate volatility & INR depreciation vs USD',
          impact: 'Currency exchange losses & escalating foreign payment burdens',
          mitigation: 'Forwards, currency options & natural hedging',
          source: 'Inputs: USD/INR spot, 52-week range'
        },
        {
          code: 'TR-05', 
          name: 'Market Risk', 
          score: marketScore, 
          hasFormula: true,
          formula: 'Score = (10Y Yield − 4W Low) ÷ (4W High − 4W Low) × 100',
          plugged: `= (${fmt(yield10y)} − ${fmt(yLow)}) ÷ (${fmt(yHigh)} − ${fmt(yLow)}) × 100 = ${fmt(marketScore)}`,
          cause: 'Asset price fluctuation, equity & yield curve shifts',
          impact: 'MTM revaluation write-downs in trading book',
          mitigation: 'Value-at-Risk (VaR) monitoring, asset diversification',
          source: 'Inputs: 10Y G-Sec Yield, 4-week range'
        },
        {
          code: 'TR-06', 
          name: 'Operational Risk', 
          score: operationalScore, 
          hasFormula: false, 
          manualId: 'operational',
          formula: 'Internal Control Audit Log',
          plugged: `Current Setting: ${manualLevels.operational.toUpperCase()} (${operationalScore} / 100)`,
          cause: 'Execution blunders, trade errors, cyber & dealer fraud',
          impact: 'Direct financial leakage, regulatory penalty & legal loss',
          mitigation: 'Maker-checker controls, STP, front/mid/back segregation',
          source: 'Analyst judgment — set from control log'
        }
      ];
    }

    // Currently Selected Active Risk Object for Inspector
    let activeRiskObj = null;

    let riskChart;
    function initChart() {
      const ctx = document.getElementById('riskChart').getContext('2d');
      const initialData = computeAllRisks();
      activeRiskObj = initialData[0];

      riskChart = new Chart(ctx, {
        type: 'bar',
        data: {
          labels: initialData.map(r => r.name),
          datasets: [{
            label: 'Quantitative Risk Score (0-100)',
            data: initialData.map(r => Math.round(r.score)),
            backgroundColor: initialData.map(r => levelFor(r.score).color + '22'),
            borderColor: initialData.map(r => levelFor(r.score).color),
            borderWidth: 2,
            borderRadius: 8,
            hoverBackgroundColor: initialData.map(r => levelFor(r.score).color + '55'),
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#0f172a',
              borderColor: '#cbd5e1',
              borderWidth: 1,
              titleColor: '#ffffff',
              bodyColor: '#e2e8f0',
              padding: 12,
              callbacks: {
                label: function(context) {
                  const risks = computeAllRisks();
                  const r = risks[context.dataIndex];
                  const lvl = levelFor(r.score);
                  return [
                    `Score: ${Math.round(r.score)}/100 (${lvl.key} Level)`,
                    `Formula: ${r.formula}`,
                    `Mitigation: ${r.mitigation}`
                  ];
                }
              }
            }
          },
          scales: {
            x: {
              min: 0,
              max: 100,
              grid: { color: '#e2e8f0' },
              ticks: { color: '#475569', font: { family: 'JetBrains Mono', size: 11 } }
            },
            y: {
              grid: { display: false },
              ticks: { color: '#0f172a', font: { family: 'Plus Jakarta Sans', weight: '600', size: 12 } }
            }
          },
          onHover: (event, activeElements) => {
            if (activeElements.length > 0) {
              const index = activeElements[0].index;
              const risks = computeAllRisks();
              selectRiskObj(risks[index]);
            }
          },
          onClick: (event, activeElements) => {
            if (activeElements.length > 0) {
              const index = activeElements[0].index;
              const risks = computeAllRisks();
              selectRiskObj(risks[index]);
            }
          }
        }
      });
    }

    function updateChart(risks) {
      if (!riskChart) return;
      riskChart.data.labels = risks.map(r => r.name);
      riskChart.data.datasets[0].data = risks.map(r => Math.round(r.score));
      riskChart.data.datasets[0].backgroundColor = risks.map(r => levelFor(r.score).color + '22');
      riskChart.data.datasets[0].borderColor = risks.map(r => levelFor(r.score).color);
      riskChart.data.datasets[0].hoverBackgroundColor = risks.map(r => levelFor(r.score).color + '55');
      riskChart.update();
    }

    function selectRiskByName(name) {
      const risks = computeAllRisks();
      const found = risks.find(r => r.name.toLowerCase() === name.toLowerCase());
      if (found) {
        selectRiskObj(found);
      }
    }

    function selectRiskObj(risk) {
      activeRiskObj = risk;
      updateRiskInspector(risk);
      highlightMitigationCard(risk.name);
    }

    function updateRiskInspector(risk) {
      if (!risk) return;
      const lvl = levelFor(risk.score);
      
      document.getElementById('detail-risk-name').innerHTML = `
        <span>${risk.name}</span>
        <span class="font-mono text-xs font-bold" style="color:${lvl.color}">${Math.round(risk.score)} / 100</span>
      `;
      document.getElementById('detail-formula-block').innerHTML = `
        <div class="text-[10px] text-slate-500 mb-0.5">${risk.formula}</div>
        <div class="font-bold text-sky-900">${risk.plugged}</div>
      `;
      document.getElementById('detail-cause').innerText = risk.cause;
      document.getElementById('detail-impact').innerText = risk.impact;
      document.getElementById('detail-mitigation').innerText = risk.mitigation;
      
      const levelEl = document.getElementById('detail-risk-level');
      levelEl.innerText = `${lvl.key} Level (${Math.round(risk.score)}/100)`;
      levelEl.style.color = lvl.color;
      levelEl.style.backgroundColor = lvl.bg;
      levelEl.style.borderColor = lvl.border;
    }

    function highlightMitigationCard(riskName) {
      const cards = document.querySelectorAll('.mitigation-card');
      cards.forEach(card => {
        const cardRisk = card.getAttribute('data-risk');
        if (cardRisk && cardRisk.toLowerCase() === riskName.toLowerCase()) {
          card.classList.add('active-card');
        } else {
          card.classList.remove('active-card');
        }
      });
    }

    function renderRiskMatrix(risks) {
      const body = document.getElementById('risk-matrix-body');
      let highCount = 0, midCount = 0, lowCount = 0;
      
      body.innerHTML = risks.map(r => {
        const lvl = levelFor(r.score);
        if (lvl.key === 'High') highCount++;
        else if (lvl.key === 'Medium') midCount++;
        else lowCount++;

        return `
          <tr class="hover:bg-slate-50 transition cursor-pointer" onclick="selectRiskByName('${r.name}')">
            <td class="py-3.5 px-4 font-mono text-xs text-slate-500">${r.code}</td>
            <td class="py-3.5 px-4 font-semibold text-slate-900 flex items-center gap-2">
              <span class="w-2 h-2 rounded-full" style="background-color:${lvl.color}"></span>
              ${r.name}
            </td>
            <td class="py-3.5 px-4 font-mono font-bold text-slate-900">${Math.round(r.score)} / 100</td>
            <td class="py-3.5 px-4">
              <span class="px-2.5 py-1 rounded-full text-xs font-bold border" style="color:${lvl.color}; background-color:${lvl.bg}; border-color:${lvl.border}">
                ${lvl.key}
              </span>
            </td>
            <td class="py-3.5 px-4 text-slate-700 text-xs">${r.impact}</td>
            <td class="py-3.5 px-4 text-slate-600 font-mono text-xs">${r.mitigation}</td>
          </tr>
        `;
      }).join('');

      document.getElementById('matrix-counts').innerHTML = `
        <span class="px-2.5 py-1 rounded bg-rose-100 text-rose-800 border border-rose-300 font-semibold">High: ${highCount}</span>
        <span class="px-2.5 py-1 rounded bg-amber-100 text-amber-800 border border-amber-300 font-semibold">Medium: ${midCount}</span>
        ${lowCount > 0 ? `<span class="px-2.5 py-1 rounded bg-emerald-100 text-emerald-800 border border-emerald-300 font-semibold">Low: ${lowCount}</span>` : ''}
      `;
    }

    function renderDetailGrid(risks) {
      const grid = document.getElementById('detailGrid');
      grid.innerHTML = risks.map(r => {
        const lvl = levelFor(r.score);
        const formulaBlock = r.hasFormula
          ? `<div class="bg-sky-50/70 border border-sky-200 rounded-lg p-3 space-y-1 font-mono text-xs">
              <span class="text-slate-500 block text-[11px]">${r.formula}</span>
              <span class="text-sky-900 font-bold block">${r.plugged}</span>
             </div>`
          : `<div class="bg-slate-50 border border-slate-200 rounded-lg p-2.5">
              <label class="text-[11px] text-slate-600 font-semibold block mb-1">Select Rating Assessment</label>
              <select data-manual="${r.manualId}" class="bg-white border border-sky-300 text-sky-900 font-mono text-xs font-bold rounded-lg p-2 w-full outline-none shadow-sm">
                <option value="low" ${manualLevels[r.manualId]==='low'?'selected':''}>LOW (Score 15)</option>
                <option value="mid" ${manualLevels[r.manualId]==='mid'?'selected':''}>MEDIUM (Score 50)</option>
                <option value="high" ${manualLevels[r.manualId]==='high'?'selected':''}>HIGH (Score 82)</option>
              </select>
             </div>`;

        return `
          <div class="bg-white border border-slate-200 rounded-xl p-4 flex flex-col justify-between space-y-3 hover:border-sky-400 shadow-sm transition cursor-pointer" onclick="selectRiskByName('${r.name}')">
            <div>
              <div class="flex items-center justify-between mb-2">
                <div>
                  <span class="font-mono text-[10px] text-slate-500">${r.code}</span>
                  <h3 class="font-bold text-slate-900 text-base">${r.name}</h3>
                </div>
                <span class="px-2.5 py-0.5 text-xs font-bold rounded border" style="color:${lvl.color}; background-color:${lvl.bg}; border-color:${lvl.border}">
                  ${lvl.key}
                </span>
              </div>
              
              <div class="flex items-baseline gap-1 my-2">
                <span class="font-mono text-2xl font-extrabold text-slate-900">${Math.round(r.score)}</span>
                <span class="font-mono text-xs text-slate-500">/ 100</span>
              </div>

              ${formulaBlock}
            </div>

            <div>
              <p class="text-xs text-slate-600 line-clamp-2 my-2">${r.cause}</p>
              <div class="text-[10px] font-mono text-slate-500 pt-2 border-t border-slate-200">${r.source}</div>
            </div>
          </div>
        `;
      }).join('');

      grid.querySelectorAll('select[data-manual]').forEach(sel => {
        sel.addEventListener('change', (e) => {
          e.stopPropagation();
          manualLevels[sel.dataset.manual] = sel.value;
          recalculateModel();
        });
      });
    }

    function recalculateModel() {
      const risks = computeAllRisks();
      
      // Update Composite Risk Level KPI
      const avgScore = risks.reduce((acc, curr) => acc + curr.score, 0) / risks.length;
      const compositeLvl = levelFor(avgScore);
      
      document.getElementById('kpi-overall-level').innerText = compositeLvl.key;
      document.getElementById('kpi-overall-level').style.color = compositeLvl.color;
      document.getElementById('kpi-overall-level').style.backgroundColor = compositeLvl.bg;
      document.getElementById('kpi-overall-level').style.borderColor = compositeLvl.border;
      document.getElementById('kpi-avg-score').innerText = `${fmt(avgScore)} / 100`;

      // Update Real Rate KPI
      const realRate = n('repo') - n('inflation');
      const realSub = document.getElementById('kpi-real-rate-sub');
      if (realSub) realSub.innerText = `Repo (${n('repo').toFixed(2)}%) minus CPI (${n('inflation').toFixed(2)}%)`;
      document.getElementById('kpi-real-rate').innerText = (realRate >= 0 ? '+' : '') + realRate.toFixed(2) + '%';
      document.getElementById('kpi-real-rate').className = `text-2xl font-bold font-mono tracking-tight ${realRate >= 0 ? 'text-emerald-700' : 'text-rose-700'}`;

      // Render Visualizations & Inspectors
      renderRiskMatrix(risks);
      updateChart(risks);
      renderDetailGrid(risks);

      // Refresh currently inspected risk
      if (activeRiskObj) {
        const refreshed = risks.find(r => r.code === activeRiskObj.code) || risks[0];
        updateRiskInspector(refreshed);
      } else {
        selectRiskObj(risks[0]);
      }
    }

    // ======================= LIVE DATA ENGINE =======================
    // Official prints (repo, CPI, 10Y yield) come from data.json, refreshed by a scheduled GitHub Action.
    // USD/INR spot and the 52-week range are fetched straight from the browser on every open / sync.
    const BORROW_SPREAD = 1.75;     // borrowing rate = repo + 175 bps (same spread as the original 5.25% -> 7.00%)
    let interestStressBps = 200;    // stress shock applied on top of the current rate
    let fxStressDelta = 3;          // INR depreciation applied on top of live spot
    let interestTouched = false;    // true once the user drags an interest slider manually
    let fxTouched = false;          // true once the user drags an FX slider manually
    let fxRangeLoaded = false;

    function fmtDate(iso) {
      const d = new Date(iso + 'T00:00:00');
      return isNaN(d) ? iso : d.toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' });
    }

    function setSrcLabel(id, text, stale) {
      const el = document.getElementById(id);
      if (!el) return;
      el.innerText = text;
      el.style.color = stale ? '#d97706' : '';
    }

    async function loadOfficialData() {
      try {
        const res = await fetch('data.json?t=' + Date.now(), { cache: 'no-store' });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const d = await res.json();
        let anyStale = false;
        ['repo', 'inflation', 'yield10y'].forEach(id => {
          const f = d[id];
          if (!f || typeof f.value !== 'number') return;
          document.getElementById(id).value = f.value;
          const stale = f.status === 'stale';
          anyStale = anyStale || stale;
          setSrcLabel('src-' + id, `Source: ${f.source} · as of ${fmtDate(f.asOf)}${stale ? ' · ⚠ could not refresh' : ''}`, stale);
        });
        if (d.yield10y_range) {
          document.getElementById('yLow').value = d.yield10y_range.low;
          document.getElementById('yHigh').value = d.yield10y_range.high;
        }
        const a = document.getElementById('assumptionsText');
        if (a && d.repo && d.inflation && d.yield10y) {
          a.innerText = `Market snapshot loads from data.json every time the page opens (refreshed by a scheduled job on weekdays). ` +
            `RBI repo rate ${d.repo.value.toFixed(2)}% (as of ${fmtDate(d.repo.asOf)}); CPI inflation ${d.inflation.value.toFixed(2)}% (as of ${fmtDate(d.inflation.asOf)}); ` +
            `10-year G-Sec yield ${d.yield10y.value.toFixed(2)}% (as of ${fmtDate(d.yield10y.asOf)}). ` +
            `USD/INR spot is fetched live from open.er-api.com and its 52-week range from Frankfurter (ECB reference rates). ` +
            `Credit and Operational risks rely on analyst rating inputs.`;
        }
        return { ok: true, anyStale };
      } catch (e) {
        console.log('data.json unavailable, using built-in snapshot:', e);
        ['repo', 'inflation', 'yield10y'].forEach(id => {
          const f = SNAPSHOT[id];
          if (!snapshotApplied) document.getElementById(id).value = DEFAULTS[id];
          setSrcLabel('src-' + id, `Source: ${f.source} · as of ${fmtDate(f.asOf)} · built-in snapshot (edit the box to override)`, false);
        });
        snapshotApplied = true;
        const a = document.getElementById('assumptionsText');
        if (a) a.innerText = `data.json not found, so the built-in snapshot is used: RBI repo ${DEFAULTS.repo.toFixed(2)}% (MPC, 4 Dec 2026), CPI ${DEFAULTS.inflation.toFixed(2)}% (Oct 2026), 10-year G-Sec ${DEFAULTS.yield10y.toFixed(2)}%. You can type new values into the boxes any time. USD/INR is still fetched live.`;
        return { ok: true, anyStale: false };
      }
    }

    async function loadFxRange() {
      if (fxRangeLoaded) return;
      try {
        const end = new Date(), start = new Date(end);
        start.setFullYear(end.getFullYear() - 1);
        const iso = d => d.toISOString().slice(0, 10);
        const res = await fetch(`https://api.frankfurter.dev/v1/${iso(start)}..${iso(end)}?base=USD&symbols=INR`);
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const j = await res.json();
        const vals = Object.values(j.rates || {}).map(r => r.INR).filter(Boolean);
        if (vals.length) {
          document.getElementById('fxLow').value = Math.min(...vals).toFixed(2);
          document.getElementById('fxHigh').value = Math.max(...vals).toFixed(2);
          fxRangeLoaded = true;
        }
      } catch (e) { console.log('FX range fetch failed, keeping existing range.'); }
    }

    async function loadFxSpot() {
      try {
        const res = await fetch('https://open.er-api.com/v6/latest/USD');
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const data = await res.json();
        if (!(data && data.rates && data.rates.INR)) throw new Error('no INR');
        const spot = parseFloat(data.rates.INR.toFixed(2));
        document.getElementById('usdinr').value = spot;
        const hi = parseFloat(document.getElementById('fxHigh').value) || spot;
        const lo = parseFloat(document.getElementById('fxLow').value) || spot;
        if (spot > hi) document.getElementById('fxHigh').value = spot.toFixed(2);
        if (spot < lo) document.getElementById('fxLow').value = spot.toFixed(2);
        setSrcLabel('src-usdinr', 'Source: open.er-api.com · live ' + new Date().toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit' }), false);
        return true;
      } catch (e) {
        setSrcLabel('src-usdinr', 'Source: live feed unreachable · showing last value', true);
        return false;
      }
    }

    // Keep both scenario calculators anchored to LIVE repo / spot, unless the user is playing with the sliders
    function syncScenarioCalculators() {
      if (!interestTouched) {
        const cur = n('repo') + BORROW_SPREAD;
        inputCurrentRate.value = cur.toFixed(2);
        inputNewRate.value = (cur + interestStressBps / 100).toFixed(2);
        calculateInterestRisk();
      }
      if (!fxTouched) {
        const spot = n('usdinr');
        inputFxSpot.value = spot.toFixed(2);
        inputFxStress.value = (spot + fxStressDelta).toFixed(2);
        calculateFxRisk();
      }
    }

    function initLiveEngine() {
      ['input-borrowing', 'input-current-rate', 'input-new-rate'].forEach(id =>
        document.getElementById(id).addEventListener('input', () => { interestTouched = true; }));
      ['input-fx-exposure', 'input-fx-spot', 'input-fx-stress'].forEach(id =>
        document.getElementById(id).addEventListener('input', () => { fxTouched = true; }));
      document.getElementById('resetBtn').addEventListener('click', () => {
        interestTouched = false; fxTouched = false; fxRangeLoaded = false;
        interestStressBps = 200; fxStressDelta = 3;
      });
    }

    async function fetchLiveMarketData() {
      const syncBtn = document.getElementById('fetchLiveBtn');
      const syncStatus = document.getElementById('syncStatus');
      const fxBadge = document.getElementById('fxLiveBadge');

      if (syncBtn) {
        syncBtn.innerHTML = `<i data-lucide="refresh-cw" class="w-3.5 h-3.5 animate-spin"></i> Syncing...`;
        if (window.lucide) lucide.createIcons();
      }

      let official = { ok: false, anyStale: true }, fxOk = false;
      try {
        const [o] = await Promise.all([
          loadOfficialData(),
          loadFxRange().then(() => loadFxSpot()).then(ok => { fxOk = ok; })
        ]);
        official = o;
      } finally {
        const timeStr = new Date().toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
        const warn = (!official.ok || official.anyStale || !fxOk);
        if (syncStatus) {
          const dot = warn ? 'bg-amber-500' : 'bg-emerald-500';
          const note = !official.ok ? ' · official data file unavailable' : (official.anyStale ? ' · some rates stale' : '') + (!fxOk ? ' · FX feed offline' : '');
          syncStatus.innerHTML = `<span class="inline-block w-2 h-2 rounded-full ${dot} animate-pulse mr-1.5"></span> Synced at ${timeStr}${note}`;
        }
        if (fxBadge) {
          fxBadge.innerText = fxOk ? '● Live API' : '● Offline';
          fxBadge.className = 'text-[10px] font-mono font-bold ' + (fxOk ? 'text-emerald-600' : 'text-amber-600');
        }
        if (syncBtn) {
          syncBtn.innerHTML = `<i data-lucide="zap" class="w-3.5 h-3.5"></i> Sync Live Data`;
          if (window.lucide) lucide.createIcons();
        }
        recalculateModel();
        syncScenarioCalculators();
      }
    }

    function setInterestPresetBps(borrowing, bps) {
      interestStressBps = bps;
      interestTouched = false;
      inputBorrowing.value = borrowing;
      syncScenarioCalculators();
    }

    function setFxPresetDelta(exposure, delta) {
      fxStressDelta = delta;
      fxTouched = false;
      inputFxExposure.value = exposure;
      syncScenarioCalculators();
    }

    // CALCULATOR 1: INTEREST RATE RISK CALCULATOR & SYNCHRONIZATION
    const inputBorrowing = document.getElementById('input-borrowing');
    const inputCurrentRate = document.getElementById('input-current-rate');
    const inputNewRate = document.getElementById('input-new-rate');

    const labelBorrowing = document.getElementById('label-borrowing');
    const labelCurrentRate = document.getElementById('label-current-rate');
    const labelNewRate = document.getElementById('label-new-rate');

    const calcCurrentInterest = document.getElementById('calc-current-interest');
    const calcNewInterest = document.getElementById('calc-new-interest');
    const calcDiffInterest = document.getElementById('calc-diff-interest');

    const kpiBorrowing = document.getElementById('kpi-borrowing');
    const kpiAdverseRate = document.getElementById('kpi-adverse-rate');
    const kpiAdditionalCost = document.getElementById('kpi-additional-cost');

    function calculateInterestRisk() {
      const borrowing = parseFloat(inputBorrowing.value);
      const currentRate = parseFloat(inputCurrentRate.value);
      const newRate = parseFloat(inputNewRate.value);

      const currentCost = borrowing * (currentRate / 100);
      const newCost = borrowing * (newRate / 100);
      const additionalCost = newCost - currentCost;

      labelBorrowing.innerText = formatIndianCurrency(borrowing);
      labelCurrentRate.innerText = currentRate.toFixed(2) + '%';
      labelNewRate.innerText = newRate.toFixed(2) + '%';

      calcCurrentInterest.innerText = formatIndianCurrency(currentCost);
      calcNewInterest.innerText = formatIndianCurrency(newCost);
      calcDiffInterest.innerText = (additionalCost >= 0 ? '+' : '') + formatIndianCurrency(additionalCost);

      kpiBorrowing.innerText = formatIndianCurrency(borrowing);
      kpiAdverseRate.innerText = newRate.toFixed(2) + '%';
      const advSub = document.getElementById('kpi-adverse-sub');
      if (advSub) { const bps = Math.round((newRate - currentRate) * 100); advSub.innerText = `Stressed Market Rate (${bps >= 0 ? '+' : ''}${bps} bps)`; }
      kpiAdditionalCost.innerText = formatIndianCurrency(additionalCost);
    }

    function setInterestPreset(borrowing, current, adverse) {
      inputBorrowing.value = borrowing;
      inputCurrentRate.value = current;
      inputNewRate.value = adverse;
      calculateInterestRisk();
    }

    inputBorrowing.addEventListener('input', calculateInterestRisk);
    inputCurrentRate.addEventListener('input', calculateInterestRisk);
    inputNewRate.addEventListener('input', calculateInterestRisk);

    // CALCULATOR 2: FX RISK SCENARIO CALCULATOR
    const inputFxExposure = document.getElementById('input-fx-exposure');
    const inputFxSpot = document.getElementById('input-fx-spot');
    const inputFxStress = document.getElementById('input-fx-stress');

    const labelFxExposure = document.getElementById('label-fx-exposure');
    const labelFxSpot = document.getElementById('label-fx-spot');
    const labelFxStress = document.getElementById('label-fx-stress');

    const calcFxCurrent = document.getElementById('calc-fx-current');
    const calcFxAdverse = document.getElementById('calc-fx-adverse');
    const calcFxDiff = document.getElementById('calc-fx-diff');

    function calculateFxRisk() {
      const exposureUSD = parseFloat(inputFxExposure.value);
      const spotRate = parseFloat(inputFxSpot.value);
      const stressRate = parseFloat(inputFxStress.value);

      const currentInr = exposureUSD * spotRate;
      const adverseInr = exposureUSD * stressRate;
      const fxLoss = adverseInr - currentInr;

      let usdFormatted = '$' + exposureUSD.toLocaleString('en-US');
      if (exposureUSD >= 1000000) {
        usdFormatted += ` ($${(exposureUSD / 1000000).toFixed(1).replace(/\.0$/, '')}M)`;
      } else if (exposureUSD >= 1000) {
        usdFormatted += ` ($${(exposureUSD / 1000).toFixed(0)}K)`;
      }

      labelFxExposure.innerText = usdFormatted;
      labelFxSpot.innerText = '₹' + spotRate.toFixed(2);
      labelFxStress.innerText = '₹' + stressRate.toFixed(2);

      calcFxCurrent.innerText = formatIndianCurrency(currentInr);
      calcFxAdverse.innerText = formatIndianCurrency(adverseInr);
      calcFxDiff.innerText = (fxLoss >= 0 ? '+' : '') + formatIndianCurrency(fxLoss);
    }

    function setFxPreset(exposure, spot, stress) {
      inputFxExposure.value = exposure;
      inputFxSpot.value = spot;
      inputFxStress.value = stress;
      calculateFxRisk();
    }

    inputFxExposure.addEventListener('input', calculateFxRisk);
    inputFxSpot.addEventListener('input', calculateFxRisk);
    inputFxStress.addEventListener('input', calculateFxRisk);

    function applyDefaults() {
      Object.entries(DEFAULTS).forEach(([id, val]) => { 
        const el = document.getElementById(id);
        if (el) el.value = val; 
      });
      recalculateModel();
    }

    function initMitigationListeners() {
      const cards = document.querySelectorAll('.mitigation-card');
      cards.forEach(card => {
        card.addEventListener('click', () => {
          const riskName = card.getAttribute('data-risk');
          if (riskName) {
            selectRiskByName(riskName);
          }
        });
      });
    }

    // Auto-refresh interval (30 seconds)
    let autoRefreshTimer = null;
    function setupAutoSync() {
      const toggle = document.getElementById('autoSyncToggle');
      if (toggle && toggle.checked) {
        if (!autoRefreshTimer) {
          autoRefreshTimer = setInterval(fetchLiveMarketData, 30000);
        }
      } else {
        if (autoRefreshTimer) {
          clearInterval(autoRefreshTimer);
          autoRefreshTimer = null;
        }
      }
    }

    // Attach listeners
    ['repo', 'inflation', 'yield10y', 'usdinr', 'fxLow', 'fxHigh', 'yLow', 'yHigh'].forEach(id => {
      const el = document.getElementById(id);
      if (el) el.addEventListener('input', recalculateModel);
    });

    document.getElementById('resetBtn').addEventListener('click', () => {
      applyDefaults();
      fetchLiveMarketData();
    });
    document.getElementById('fetchLiveBtn').addEventListener('click', fetchLiveMarketData);
    document.getElementById('autoSyncToggle').addEventListener('change', setupAutoSync);

    // Initial Execution on Load
    window.addEventListener('DOMContentLoaded', () => {
      if (window.lucide) {
        lucide.createIcons();
      }
      initChart();
      initMitigationListeners();
      applyDefaults();
      calculateInterestRisk();
      calculateFxRisk();
      initLiveEngine();
      fetchLiveMarketData();
      setupAutoSync();
    });
  </script>
</body>
</html>
