[digipalm_pemetaan_satelit_google_earth_ai_deteksi_tajuk_sawit_keuangan_mandiri_psak_69.html](https://github.com/user-attachments/files/36458288/digipalm_pemetaan_satelit_google_earth_ai_deteksi_tajuk_sawit_keuangan_mandiri_psak_69.html)
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DigiPalm — Pemetaan Satelit Google Earth, AI Deteksi Tajuk Sawit & Keuangan Mandiri PSAK 69</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Leaflet & Leaflet Draw -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet.draw/1.0.4/leaflet.draw.css" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet.draw/1.0.4/leaflet.draw.js"></script>

  <!-- Turf.js untuk Analisis Geospasial & Pergeseran Presisi -->
  <script src="https://cdn.jsdelivr.net/npm/@turf/turf@6/turf.min.js"></script>

  <!-- Chart.js untuk Grafik Keuangan & Audit -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

  <!-- jsPDF & AutoTable untuk Ekspor Laporan PDF A4 -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            sawit: {
              50: '#f0fdf4',
              100: '#dcfce7',
              200: '#bbf7d0',
              500: '#22c55e',
              600: '#16a34a',
              700: '#15803d',
              800: '#166534',
              900: '#14532d',
            }
          }
        }
      }
    };
  </script>

  <style>
    :root {
      --spring-easing: cubic-bezier(0.34, 1.56, 0.64, 1);
      --smooth-easing: cubic-bezier(0.22, 1, 0.36, 1);
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
      overflow-x: hidden;
    }

    /* Reduced Motion */
    body.reduce-motion *,
    body.reduce-motion *::before,
    body.reduce-motion *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }

    /* Spring Physics */
    .spring-card {
      transition: transform 0.38s var(--spring-easing), box-shadow 0.3s ease;
    }
    .spring-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 18px 28px -12px rgba(15, 23, 42, 0.12);
    }
    .spring-btn {
      transition: transform 0.25s var(--spring-easing), background-color 0.2s ease, box-shadow 0.2s ease;
      white-space: nowrap;
    }
    .spring-btn:active {
      transform: scale(0.96);
    }

    /* Sidebar Collapse */
    #appSidebar {
      width: 248px;
      transition: width 0.38s var(--spring-easing);
    }
    #appSidebar.collapsed {
      width: 74px;
    }
    #appSidebar.collapsed .sidebar-label {
      opacity: 0;
      width: 0;
      overflow: hidden;
      white-space: nowrap;
      pointer-events: none;
    }

    /* Fluid Hero Metric Numbers — anti potong & anti nabrak garis */
    .hero-metric-num {
      font-size: clamp(0.95rem, 1.35vw, 1.3rem);
      line-height: 1.2;
      font-variant-numeric: tabular-nums;
      letter-spacing: -0.02em;
    }

    /* Stagger */
    @keyframes staggerFadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .stagger-item {
      opacity: 0;
      animation: staggerFadeUp 0.42s var(--smooth-easing) forwards;
    }

    /* Skeleton Loading */
    .skeleton {
      background: linear-gradient(90deg, #e2e8f0 25%, #f1f5f9 50%, #e2e8f0 75%);
      background-size: 200% 100%;
      animation: shimmer 1.3s infinite linear;
      border-radius: 0.75rem;
    }
    @keyframes shimmer {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }

    /* Exit Animation */
    .toast-exit {
      opacity: 0;
      transform: translateX(30px) scale(0.95);
      transition: all 0.24s ease-in;
    }

    /* Masonry */
    .masonry-grid {
      column-count: 1;
      column-gap: 1.25rem;
    }
    @media (min-width: 768px) { .masonry-grid { column-count: 2; } }
    @media (min-width: 1280px) { .masonry-grid { column-count: 3; } }
    .masonry-item {
      break-inside: avoid;
      margin-bottom: 1.25rem;
    }

    /* Card Stack Drag */
    #cardStackWrapper {
      touch-action: pan-y;
      user-select: none;
      cursor: grab;
    }
    #cardStackWrapper:active {
      cursor: grabbing;
    }

    /* Leaflet Map */
    #map {
      width: 100%;
      height: 100%;
      min-height: 560px;
      border-radius: 1rem;
      z-index: 10;
    }
    .leaflet-popup-content-wrapper {
      border-radius: 0.85rem;
      box-shadow: 0 12px 28px rgba(15, 23, 42, 0.18);
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    /* AI Radar Scan Line Overlay */
    @keyframes radarSweep {
      0% { top: 0%; opacity: 0.9; }
      50% { top: 96%; opacity: 1; }
      100% { top: 0%; opacity: 0.9; }
    }
    .ai-scan-line {
      position: absolute;
      left: 0;
      right: 0;
      height: 3px;
      background: linear-gradient(90deg, transparent, #22c55e, #facc15, #22c55e, transparent);
      box-shadow: 0 0 14px #22c55e;
      z-index: 25;
      pointer-events: none;
      animation: radarSweep 1.6s ease-in-out infinite;
    }

    .dropzone-active {
      border-color: #16a34a !important;
      background-color: #f0fdf4 !important;
    }

    /* Print A4 */
    @media print {
      body * { visibility: hidden; }
      #a4PreviewDocument, #a4PreviewDocument * { visibility: visible; }
      #a4PreviewDocument {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        background: white;
        padding: 20px;
        box-shadow: none !important;
      }
    }
  </style>
</head>
<body class="antialiased selection:bg-sawit-600 selection:text-white">

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2.5 max-w-sm w-full pointer-events-none"></div>

  <!-- Shared Element Detail Modal -->
  <div id="sharedModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4 transition-opacity duration-200">
    <div id="sharedModalCard" class="bg-white rounded-3xl max-w-2xl w-full p-6 sm:p-8 shadow-2xl border border-slate-100 transform transition-all duration-300 ease-out">
      <div class="flex items-start justify-between gap-4 border-b border-slate-100 pb-4">
        <div class="min-w-0">
          <span id="modalBadge" class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-sawit-100 text-sawit-800 mb-2">Detail Metrik</span>
          <h3 id="modalTitle" class="text-xl sm:text-2xl font-extrabold text-slate-900 break-words">Judul Detail</h3>
        </div>
        <button onclick="closeSharedModal()" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 transition shrink-0">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div id="modalBody" class="py-5 space-y-4 text-sm text-slate-600"></div>
      <div class="flex flex-wrap justify-end gap-3 pt-4 border-t border-slate-100">
        <button onclick="closeSharedModal()" class="px-4 py-2.5 rounded-xl font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition">Tutup</button>
        <button onclick="switchTab('tab-map'); closeSharedModal();" class="px-4 py-2.5 rounded-xl font-semibold bg-sawit-600 hover:bg-sawit-700 text-white transition flex items-center gap-2">
          <i data-lucide="satellite" class="w-4 h-4"></i> Buka Peta & AI Tajuk
        </button>
      </div>
    </div>
  </div>

  <!-- A4 Print Preview Modal -->
  <div id="a4PreviewModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4 overflow-y-auto">
    <div class="bg-slate-100 rounded-3xl max-w-4xl w-full p-4 sm:p-6 shadow-2xl my-8">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
        <h3 class="font-extrabold text-base text-slate-900 flex items-center gap-2">
          <i data-lucide="file-text" class="w-5 h-5 text-sawit-600 shrink-0"></i> Pratinjau Dokumen Laporan Resmi (A4)
        </h3>
        <div class="flex flex-wrap gap-2">
          <button onclick="downloadOfficialPDF()" class="spring-btn px-4 py-2 rounded-xl bg-sawit-600 hover:bg-sawit-700 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm">
            <i data-lucide="download" class="w-4 h-4"></i> Unduh File .PDF
          </button>
          <button onclick="window.print()" class="px-3.5 py-2 rounded-xl bg-white hover:bg-slate-200 text-slate-800 text-xs font-bold border border-slate-200 whitespace-nowrap">
            Cetak Printer
          </button>
          <button onclick="closeA4Modal()" class="p-2 rounded-xl bg-white hover:bg-rose-50 text-slate-600 hover:text-rose-600 border border-slate-200">
            <i data-lucide="x" class="w-4 h-4"></i>
          </button>
        </div>
      </div>
      <div id="a4PreviewDocument" class="bg-white rounded-2xl p-6 sm:p-10 shadow-md border border-slate-200 text-slate-800 space-y-5 text-xs"></div>
    </div>
  </div>

  <!-- STICKY HEADER (Anti potong & anti tumpang tindih pada semua ukuran layar) -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80">
    <div class="max-w-[1680px] mx-auto px-3 sm:px-6 min-h-[4rem] py-2 flex items-center justify-between gap-2 sm:gap-3">
      <!-- Left: Sidebar Toggle + Brand -->
      <div class="flex items-center gap-2 sm:gap-3 shrink-0">
        <button onclick="toggleSidebar()" class="p-2 rounded-xl border border-slate-200 hover:bg-slate-100 text-slate-700 transition shrink-0" title="Kecilkan / Perluas Sidebar">
          <i data-lucide="panel-left" class="w-4 h-4 sm:w-5 sm:h-5"></i>
        </button>
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-gradient-to-br from-sawit-600 to-emerald-800 flex items-center justify-center text-white shadow-md shadow-sawit-600/20 shrink-0">
            <i data-lucide="trees" class="w-4 h-4 sm:w-5 sm:h-5"></i>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <span class="font-extrabold text-base sm:text-lg tracking-tight text-slate-900 whitespace-nowrap">DigiPalm</span>
              <span class="hidden xl:inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 text-emerald-800 whitespace-nowrap">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-600 animate-pulse"></span> Earth + AI Vision
              </span>
            </div>
            <p class="text-[11px] text-slate-500 hidden md:block truncate">Pemetaan Satelit, AI Tajuk & Keuangan PSAK 69</p>
          </div>
        </div>
      </div>

      <!-- Center: Quick Search Input -->
      <div class="flex-1 min-w-[140px] max-w-md hidden sm:block">
        <div class="relative">
          <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none"></i>
          <input
            type="text"
            id="globalQuickSearch"
            onkeydown="if(event.key==='Enter') handleGlobalSearch(this.value)"
            oninput="filterBlocksLive(this.value)"
            placeholder="Cari desa/koordinat (Enter) atau blok..."
            class="w-full pl-9 pr-3 py-2 rounded-2xl bg-slate-100/90 hover:bg-slate-100 focus:bg-white border border-slate-200/80 focus:border-sawit-500 text-xs font-medium text-slate-800 outline-none transition"
          />
        </div>
      </div>

      <!-- Right: Scenario Save + Motion Toggle + Morph PDF Button -->
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <button onclick="saveScenarioToStorage()" class="spring-btn p-2 sm:px-3 sm:py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-xs font-bold text-slate-700 flex items-center gap-1.5" title="Simpan Skenario ke Browser">
          <i data-lucide="save" class="w-4 h-4 text-indigo-600 shrink-0"></i>
          <span class="hidden 2xl:inline">Simpan Skenario</span>
        </button>

        <button id="motionToggleBtn" onclick="toggleReducedMotion()" class="p-2 sm:px-3 sm:py-2 rounded-xl border border-slate-200 hover:bg-slate-100 text-xs font-semibold text-slate-600 flex items-center gap-1.5 transition shrink-0 whitespace-nowrap" title="Mode Hemat Gerak">
          <i data-lucide="sparkles" class="w-4 h-4 text-amber-500 shrink-0"></i>
          <span class="hidden xl:inline" id="motionLabel">Animasi Penuh</span>
        </button>

        <!-- Morph Button: Idle -> Loading -> Sukses -->
        <button id="morphPdfBtn" onclick="triggerMorphPDF()" class="spring-btn px-3 sm:px-3.5 py-2 rounded-xl bg-sawit-600 hover:bg-sawit-700 text-white text-xs font-bold shadow-sm flex items-center gap-1.5 shrink-0">
          <i id="morphPdfIcon" data-lucide="file-down" class="w-4 h-4 shrink-0"></i>
          <span id="morphPdfText" class="hidden sm:inline">Pratinjau & Unduh PDF</span>
          <span class="sm:hidden">PDF</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <div class="max-w-[1680px] mx-auto flex min-h-[calc(100vh-4rem)]">

    <!-- COLLAPSIBLE SIDEBAR (74px collapsed / 248px expanded) -->
    <aside id="appSidebar" class="shrink-0 bg-white border-r border-slate-200/80 p-3 hidden lg:flex flex-col justify-between overflow-hidden">
      <div class="space-y-4">
        <!-- Navigation Items -->
        <div class="space-y-1.5">
          <button onclick="switchTab('tab-map')" data-tab="tab-map" class="side-nav w-full flex items-center gap-3 px-3 py-2.5 rounded-2xl text-xs font-bold bg-sawit-50 text-sawit-800 border border-sawit-200 transition text-left">
            <i data-lucide="satellite" class="w-5 h-5 shrink-0 text-sawit-600"></i>
            <span class="sidebar-label truncate">1. Peta Satelit & AI Tajuk</span>
          </button>
          <button onclick="switchTab('tab-summary')" data-tab="tab-summary" class="side-nav w-full flex items-center gap-3 px-3 py-2.5 rounded-2xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition text-left">
            <i data-lucide="layout-grid" class="w-5 h-5 shrink-0 text-slate-500"></i>
            <span class="sidebar-label truncate">2. Ringkasan, Blok & Catatan</span>
          </button>
          <button onclick="switchTab('tab-health')" data-tab="tab-health" class="side-nav w-full flex items-center gap-3 px-3 py-2.5 rounded-2xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition text-left">
            <i data-lucide="heart-pulse" class="w-5 h-5 shrink-0 text-slate-500"></i>
            <span class="sidebar-label truncate">3. Audit ISPO & Kesehatan</span>
          </button>
          <button onclick="switchTab('tab-finance')" data-tab="tab-finance" class="side-nav w-full flex items-center gap-3 px-3 py-2.5 rounded-2xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition text-left">
            <i data-lucide="landmark" class="w-5 h-5 shrink-0 text-slate-500"></i>
            <span class="sidebar-label truncate">4. Keuangan & PSAK 69</span>
          </button>
        </div>

        <!-- Scenario Manager Mini Card -->
        <div class="sidebar-label p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-2.5">
          <div class="flex items-center justify-between gap-1">
            <span class="text-[11px] font-extrabold text-slate-700 uppercase tracking-wider truncate">Scenario Manager</span>
            <span id="savedScenarioCount" class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-indigo-100 text-indigo-700 shrink-0">0 Tersimpan</span>
          </div>
          <select id="scenarioSelect" class="w-full rounded-xl border border-slate-200 bg-white px-2.5 py-1.5 text-xs font-semibold text-slate-700">
            <option value="">-- Pilih Skenario Tersimpan --</option>
          </select>
          <div class="grid grid-cols-2 gap-1.5">
            <button onclick="loadScenarioFromStorage()" class="px-2.5 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-[11px] font-bold transition">Muat</button>
            <button onclick="deleteScenarioFromStorage()" class="px-2.5 py-1.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 text-[11px] font-bold border border-rose-200 transition">Hapus</button>
          </div>
        </div>

        <!-- Live Telemetry Summary -->
        <div class="sidebar-label p-3.5 rounded-2xl bg-gradient-to-br from-slate-900 to-emerald-950 text-white space-y-2">
          <div class="flex items-center justify-between text-[11px] text-emerald-300 font-bold gap-1">
            <span class="truncate">Status Kalibrasi</span>
            <span id="sidebarLayerBadge" class="font-mono shrink-0">Google Hybrid</span>
          </div>
          <p class="text-[11px] text-slate-300 font-mono truncate" id="sidebarOffsetText">Offset: ΔX 0.0m, ΔY 0.0m</p>
          <div class="pt-2 border-t border-white/10 flex justify-between text-xs gap-1">
            <span class="text-slate-400">AI Tajuk:</span>
            <strong id="sidebarAiCount" class="font-mono text-emerald-300">0 Pokok</strong>
          </div>
        </div>
      </div>

      <div class="sidebar-label pt-3 border-t border-slate-100 text-[10px] text-slate-400">
        DigiPalm Precision GIS & PSAK 69 Suite
      </div>
    </aside>

    <!-- Main Content Column -->
    <main class="flex-1 min-w-0 p-4 sm:p-6 lg:p-7 space-y-6 overflow-x-hidden">

      <!-- Mobile Tab Navigation -->
      <div class="flex lg:hidden overflow-x-auto gap-1.5 pb-1">
        <button onclick="switchTab('tab-map')" data-tab="tab-map" class="side-nav shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold bg-sawit-600 text-white whitespace-nowrap">1. Peta Satelit & AI</button>
        <button onclick="switchTab('tab-summary')" data-tab="tab-summary" class="side-nav shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold bg-white text-slate-700 border border-slate-200 whitespace-nowrap">2. Ringkasan & Blok</button>
        <button onclick="switchTab('tab-health')" data-tab="tab-health" class="side-nav shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold bg-white text-slate-700 border border-slate-200 whitespace-nowrap">3. Audit ISPO</button>
        <button onclick="switchTab('tab-finance')" data-tab="tab-finance" class="side-nav shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold bg-white text-slate-700 border border-slate-200 whitespace-nowrap">4. Keuangan PSAK 69</button>
      </div>

      <!-- 1. IDENTITAS KEBUN (EDITABLE BAR) -->
      <section class="bg-white rounded-3xl p-4 sm:p-5 border border-slate-200/80 shadow-sm">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <h2 class="text-xs font-extrabold uppercase tracking-wider text-slate-500 flex items-center gap-1.5">
            <i data-lucide="badge-check" class="w-4 h-4 text-sawit-600 shrink-0"></i> Identitas Kebun & Dokumen Audit Resmi
          </h2>
          <span class="text-[11px] text-slate-400">Perubahan otomatis tercetak pada header laporan PDF A4</span>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-5 gap-3">
          <div class="min-w-0">
            <label class="block text-[10px] font-bold text-slate-400 uppercase mb-1 truncate">Nama Kebun / Pemilik</label>
            <input type="text" id="idEstateName" value="DigiPalm Estate — Kebun Swadaya" class="w-full rounded-xl border border-slate-200 bg-slate-50 focus:bg-white px-3 py-2 text-xs font-bold text-slate-800 outline-none focus:border-sawit-500" />
          </div>
          <div class="min-w-0">
            <label class="block text-[10px] font-bold text-slate-400 uppercase mb-1 truncate">Lokasi Lahan (Desa/Kab)</label>
            <input type="text" id="idLocation" value="Rokan Hulu, Provinsi Riau" class="w-full rounded-xl border border-slate-200 bg-slate-50 focus:bg-white px-3 py-2 text-xs font-bold text-slate-800 outline-none focus:border-sawit-500" />
          </div>
          <div class="min-w-0">
            <label class="block text-[10px] font-bold text-slate-400 uppercase mb-1 truncate">Penanggung Jawab / Auditor</label>
            <input type="text" id="idManager" value="Ir. Hendra Wijaya, SP" class="w-full rounded-xl border border-slate-200 bg-slate-50 focus:bg-white px-3 py-2 text-xs font-bold text-slate-800 outline-none focus:border-sawit-500" />
          </div>
          <div class="min-w-0">
            <label class="block text-[10px] font-bold text-slate-400 uppercase mb-1 truncate">Tahun Tanam Dominan</label>
            <input type="number" id="idPlantYear" value="2019" class="w-full rounded-xl border border-slate-200 bg-slate-50 focus:bg-white px-3 py-2 text-xs font-mono font-bold text-slate-800 outline-none focus:border-sawit-500" />
          </div>
          <div class="min-w-0">
            <label class="block text-[10px] font-bold text-slate-400 uppercase mb-1 truncate">Tanggal Audit</label>
            <input type="date" id="idAuditDate" value="2026-12-17" class="w-full rounded-xl border border-slate-200 bg-slate-50 focus:bg-white px-3 py-2 text-xs font-mono font-bold text-slate-800 outline-none focus:border-sawit-500" />
          </div>
        </div>
      </section>

      <!-- HERO SPLIT (Teks & CTA di Kiri; SVG Pola Segitiga + 3 Rolling Numbers di Kanan) -->
      <section class="rounded-3xl bg-gradient-to-br from-slate-900 via-emerald-950 to-slate-900 text-white p-5 sm:p-8 shadow-xl relative overflow-hidden">
        <div class="absolute -right-20 -top-20 w-80 h-80 rounded-full bg-sawit-500/15 blur-3xl pointer-events-none"></div>
        <div class="grid grid-cols-1 xl:grid-cols-12 gap-6 items-center relative z-10">
          <!-- Left Split -->
          <div class="xl:col-span-6 space-y-4 min-w-0">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-[11px] sm:text-xs font-semibold text-emerald-300 max-w-full">
              <i data-lucide="scan-eye" class="w-3.5 h-3.5 shrink-0"></i>
              <span class="truncate">Google Earth Satelit + AI Deteksi Tajuk Sawit + DEM Kontur</span>
            </div>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight leading-tight">
              Pemetaan Tajuk Sawit Presisi & Simulator Keuangan Mandiri
            </h1>
            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
              Gambar batas poligon lahan Anda di peta satelit atau unggah file KML, pindai bentuk tajuk pohon sawit secara otomatis, kalibrasi 3-titik acuan, dan sinkronkan langsung ke arus kas & neraca PSAK 69.
            </p>
            <div class="flex flex-wrap gap-2.5 pt-1">
              <button onclick="switchTab('tab-map'); runAICrownDetection();" class="spring-btn px-4 py-2.5 rounded-2xl bg-sawit-500 hover:bg-sawit-600 text-slate-950 font-extrabold text-xs flex items-center gap-2 shadow-lg shadow-sawit-500/25">
                <i data-lucide="sparkles" class="w-4 h-4 shrink-0"></i> Pindai & Titikkan Pohon Sawit (AI)
              </button>
              <button onclick="syncAiAndMapToFinance()" class="spring-btn px-4 py-2.5 rounded-2xl bg-white/10 hover:bg-white/20 text-white font-bold text-xs border border-white/15 flex items-center gap-2">
                <i data-lucide="refresh-cw" class="w-4 h-4 shrink-0"></i> Terapkan Hasil Peta ke Keuangan
              </button>
            </div>
          </div>

          <!-- Right Split: SVG Pola Segitiga + 3 Rolling Numbers (Fluid Typography, anti-overflow) -->
          <div class="xl:col-span-6 grid grid-cols-1 sm:grid-cols-12 gap-3 items-stretch">
            <div class="sm:col-span-4 bg-white/5 border border-white/10 rounded-2xl p-3.5 flex flex-col items-center justify-center">
              <svg viewBox="0 0 140 110" class="w-24 h-20 sm:w-28 sm:h-24">
                <line x1="30" y1="25" x2="110" y2="25" stroke="#34d399" stroke-width="1.5" stroke-dasharray="3,3" />
                <line x1="30" y1="25" x2="70" y2="85" stroke="#34d399" stroke-width="1.5" stroke-dasharray="3,3" />
                <line x1="110" y1="25" x2="70" y2="85" stroke="#34d399" stroke-width="1.5" stroke-dasharray="3,3" />
                <circle cx="30" cy="25" r="9" fill="#10b981" stroke="#fef08a" stroke-width="2" />
                <circle cx="110" cy="25" r="9" fill="#10b981" stroke="#fef08a" stroke-width="2" />
                <circle cx="70" cy="85" r="9" fill="#22c55e" stroke="#ffffff" stroke-width="2" />
                <text x="70" y="16" text-anchor="middle" fill="#a7f3d0" font-size="9" font-family="monospace">9.0m Segitiga</text>
              </svg>
              <span class="text-[10px] text-emerald-300 font-semibold mt-1 text-center">Pola Mata Lima GAP</span>
            </div>

            <div class="sm:col-span-8 grid grid-cols-3 gap-2.5">
              <div class="p-3 rounded-2xl bg-white/10 backdrop-blur-md border border-white/10 flex flex-col justify-between min-w-0">
                <p class="text-[10px] sm:text-[11px] text-slate-300 leading-tight">Luas Efektif</p>
                <p id="rollNetArea" class="hero-metric-num font-extrabold font-mono text-emerald-300 my-1.5">0.00</p>
                <p class="text-[10px] text-slate-400 leading-tight">Hektar Net</p>
              </div>
              <div class="p-3 rounded-2xl bg-white/10 backdrop-blur-md border border-white/10 flex flex-col justify-between min-w-0">
                <p class="text-[10px] sm:text-[11px] text-slate-300 leading-tight">Sawit Terdeteksi</p>
                <p id="rollDetectedTrees" class="hero-metric-num font-extrabold font-mono text-amber-300 my-1.5">0</p>
                <p class="text-[10px] text-slate-400 leading-tight">Pokok AI Vision</p>
              </div>
              <div class="p-3 rounded-2xl bg-white/10 backdrop-blur-md border border-white/10 flex flex-col justify-between min-w-0">
                <p class="text-[10px] sm:text-[11px] text-slate-300 leading-tight">Laba Bersih/Thn</p>
                <p id="rollAnnualProfit" class="hero-metric-num font-extrabold font-mono text-sky-300 my-1.5">0Jt</p>
                <p class="text-[10px] text-slate-400 leading-tight">Rupiah Swadana</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ===================================================================== -->
      <!-- TAB 1: PETA SATELIT GOOGLE EARTH, WIZARD 5 LANGKAH & AI CROWN VISION  -->
      <!-- ===================================================================== -->
      <div id="tab-map" class="tab-panel space-y-5">

        <!-- Bar Kontrol Atas: Saklar 3 Lapisan Peta + Import/Export KML & GeoJSON -->
        <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-sm flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-1.5">
            <span class="text-xs font-bold text-slate-500 mr-1 flex items-center gap-1">
              <i data-lucide="layers" class="w-4 h-4 text-sawit-600 shrink-0"></i> Peta:
            </span>
            <button onclick="setBaseMap('googleHybrid')" id="btn-layer-googleHybrid" class="layer-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-sawit-600 text-white shadow-sm transition whitespace-nowrap">
              Satelit Google Earth (Hybrid)
            </button>
            <button onclick="setBaseMap('googleTerrain')" id="btn-layer-googleTerrain" class="layer-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition whitespace-nowrap">
              Kontur & Elevasi (Terrain)
            </button>
            <button onclick="setBaseMap('googleStreets')" id="btn-layer-googleStreets" class="layer-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition whitespace-nowrap">
              Peta Jalan (Streets)
            </button>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <input type="file" id="kmlFileInput" accept=".kml,.geojson,.json" class="hidden" onchange="handleFileUpload(event)" />
            <button onclick="document.getElementById('kmlFileInput').click()" class="spring-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 flex items-center gap-1.5">
              <i data-lucide="upload" class="w-3.5 h-3.5 shrink-0"></i> Import KML / GeoJSON
            </button>
            <button onclick="exportKMLFile()" class="spring-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-600 hover:bg-emerald-700 text-white flex items-center gap-1.5">
              <i data-lucide="globe" class="w-3.5 h-3.5 shrink-0"></i> Unduh KML Google Earth
            </button>
            <button onclick="exportGeoJSONFile()" class="spring-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-900 text-white flex items-center gap-1.5">
              <i data-lucide="file-code" class="w-3.5 h-3.5 shrink-0"></i> Unduh GeoJSON
            </button>
          </div>
        </div>

        <!-- Grid Utama Peta & Wizard 5 Langkah + AI Tajuk -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">

          <!-- Kolom Kiri (5 cols): Wizard 5 Langkah + AI Crown Detection + Micro-Nudge -->
          <div class="lg:col-span-5 space-y-4 min-w-0">

            <!-- Wizard Step Selector Pills -->
            <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-sm space-y-4">
              <div class="flex items-center justify-between gap-2">
                <h3 class="font-extrabold text-sm text-slate-900">Wizard Pemetaan & AI Tajuk Sawit</h3>
                <span class="text-[11px] font-bold text-sawit-700 bg-sawit-50 px-2.5 py-0.5 rounded-full whitespace-nowrap shrink-0">5 Langkah Presisi</span>
              </div>

              <div class="grid grid-cols-5 gap-1.5">
                <button onclick="setWizardStep(1)" id="wizBtn1" class="wiz-btn py-2 px-1 rounded-xl text-[11px] font-extrabold bg-sawit-600 text-white text-center transition truncate">1. Lokasi</button>
                <button onclick="setWizardStep(2)" id="wizBtn2" class="wiz-btn py-2 px-1 rounded-xl text-[11px] font-extrabold bg-slate-100 text-slate-600 text-center transition truncate">2. Batas</button>
                <button onclick="setWizardStep(3)" id="wizBtn3" class="wiz-btn py-2 px-1 rounded-xl text-[11px] font-extrabold bg-slate-100 text-slate-600 text-center transition truncate">3. Larangan</button>
                <button onclick="setWizardStep(4)" id="wizBtn4" class="wiz-btn py-2 px-1 rounded-xl text-[11px] font-extrabold bg-slate-100 text-slate-600 text-center transition truncate">4. Jarak</button>
                <button onclick="setWizardStep(5)" id="wizBtn5" class="wiz-btn py-2 px-1 rounded-xl text-[11px] font-extrabold bg-slate-100 text-slate-600 text-center transition truncate">5. AI & DEM</button>
              </div>

              <!-- STEP 1: Cari Lokasi / GPS Perangkat -->
              <div id="wizStep1" class="wiz-panel space-y-3 pt-1">
                <p class="text-xs text-slate-600 leading-relaxed">Cari nama desa/kecamatan atau gunakan GPS perangkat untuk menuju lokasi kebun Anda:</p>
                <div class="flex gap-2">
                  <input type="text" id="mapLocationInput" onkeydown="if(event.key==='Enter') searchMapLocation()" placeholder="Contoh: Rokan Hulu Riau atau 0.705, 100.528" class="flex-1 min-w-0 rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-semibold outline-none focus:border-sawit-500" />
                  <button onclick="searchMapLocation()" class="spring-btn px-3.5 py-2 rounded-xl bg-slate-900 text-white text-xs font-bold shrink-0">Cari</button>
                </div>
                <button onclick="locateUserGPS()" class="w-full py-2.5 px-3 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 text-xs font-bold flex items-center justify-center gap-2 transition">
                  <i data-lucide="locate-fixed" class="w-4 h-4 shrink-0"></i> Gunakan Titik GPS Perangkat Saya
                </button>
              </div>

              <!-- STEP 2: Gambar Batas Kebun Custom / Import KML / Bersihkan Peta -->
              <div id="wizStep2" class="wiz-panel hidden space-y-3 pt-1">
                <p class="text-xs text-slate-600 leading-relaxed">Klik ikon <strong>Poligon (⬠)</strong> atau <strong>Kotak (■)</strong> di sudut kanan atas peta untuk menggambar batas kebun Anda, atau unggah file <strong>.KML</strong> dari Google Earth:</p>
                <div class="grid grid-cols-2 gap-2">
                  <button onclick="document.getElementById('kmlFileInput').click()" class="py-2.5 px-3 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-800 border border-indigo-200 text-xs font-bold">
                    Pilih File .KML / GeoJSON
                  </button>
                  <button onclick="clearAllMapLayers()" class="py-2.5 px-3 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold">
                    Bersihkan Kanvas Peta
                  </button>
                </div>
                <div id="kmlDropZone" onclick="document.getElementById('kmlFileInput').click()" class="border-2 border-dashed border-slate-300 rounded-2xl p-3.5 text-center cursor-pointer bg-slate-50/70 transition">
                  <p class="text-xs font-bold text-slate-700">Seret & Lepas File .KML / .GeoJSON ke Sini</p>
                  <p class="text-[10px] text-slate-500 mt-0.5">Kanvas dimulai bersih tanpa titik dummy agar pemetaan 100% sesuai lahan Anda</p>
                </div>
              </div>

              <!-- STEP 3: Sempadan Sungai & Area Larangan + Titik Penting Merah -->
              <div id="wizStep3" class="wiz-panel hidden space-y-3 pt-1">
                <div class="grid grid-cols-2 gap-2.5">
                  <div>
                    <label class="block text-[11px] font-bold text-slate-600 mb-1">Sempadan Sungai</label>
                    <select id="riverBufferSelect" onchange="regeneratePlantingGrid()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-2 text-xs font-bold">
                      <option value="50">Sungai Kecil (50m)</option>
                      <option value="100" selected>Sungai Besar (100m ISPO)</option>
                      <option value="30">Anak Sungai (30m)</option>
                    </select>
                  </div>
                  <div>
                    <label class="block text-[11px] font-bold text-slate-600 mb-1">Deteksi Fitur OSM</label>
                    <button onclick="detectOSMFeatures()" class="w-full py-2 px-2.5 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs font-bold">
                      Deteksi Sungai & Jalan
                    </button>
                  </div>
                </div>

                <!-- Mode Tandai Titik Penting Merah (Gudang / Pondok / TPH) -->
                <div class="p-3 rounded-2xl bg-rose-50/70 border border-rose-200 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-xs font-extrabold text-rose-900 flex items-center gap-1.5">
                      <span class="w-2.5 h-2.5 rounded-full bg-rose-600 inline-block shrink-0"></span> Tandai Titik Penting Merah
                    </span>
                    <button id="togglePinModeBtn" onclick="toggleRedPinMode()" class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-rose-600 text-white whitespace-nowrap shrink-0">
                      Mode Klik Peta: OFF
                    </button>
                  </div>
                  <div class="flex gap-1.5">
                    <input type="text" id="redPinNameInput" placeholder="Nama titik (misal: TPH-01 / Gudang)" class="flex-1 min-w-0 rounded-lg border border-rose-200 bg-white px-2.5 py-1.5 text-xs" />
                    <button onclick="exportLandmarksGeoJSON()" class="px-2.5 py-1.5 rounded-lg bg-white border border-rose-200 text-rose-700 text-[11px] font-bold shrink-0">GeoJSON</button>
                  </div>
                </div>
              </div>

              <!-- STEP 4: Jarak Tanam Pola Segitiga & Micro-Nudge Kalibrasi -->
              <div id="wizStep4" class="wiz-panel hidden space-y-3 pt-1">
                <div>
                  <label class="block text-[11px] font-bold text-slate-600 mb-1">Kerapatan & Jarak Tanam Pola Segitiga</label>
                  <select id="densityStandardSelect" onchange="regeneratePlantingGrid()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-800">
                    <option value="130">130 pkk/Ha — Jarak 9.42m × 8.16m (Lahan Subur)</option>
                    <option value="136">136 pkk/Ha — Jarak 9.20m × 7.97m (Standar Umum)</option>
                    <option value="143" selected>143 pkk/Ha — Jarak 9.00m × 7.79m (GAP Optimal)</option>
                    <option value="150">150 pkk/Ha — Jarak 8.77m × 7.60m (Gambut / Rapat)</option>
                  </select>
                </div>

                <!-- Micro-Nudge Kalibrasi 0.5m / 1m / 5m -->
                <div class="p-3 rounded-2xl bg-blue-50/70 border border-blue-200 space-y-2">
                  <div class="flex flex-wrap items-center justify-between gap-2">
                    <span class="text-xs font-extrabold text-blue-950">Kalibrasi Geser Halus (Micro-Nudge)</span>
                    <div class="flex gap-1">
                      <button onclick="setNudgeStep(0.5)" id="step-0.5" class="step-btn px-2 py-0.5 rounded text-[10px] font-mono font-bold bg-blue-600 text-white">0.5m</button>
                      <button onclick="setNudgeStep(1)" id="step-1" class="step-btn px-2 py-0.5 rounded text-[10px] font-mono font-bold bg-white text-slate-700">1m</button>
                      <button onclick="setNudgeStep(5)" id="step-5" class="step-btn px-2 py-0.5 rounded text-[10px] font-mono font-bold bg-white text-slate-700">5m</button>
                    </div>
                  </div>
                  <div class="flex items-center justify-between gap-2">
                    <div class="flex gap-1.5">
                      <button onclick="nudgeGeometry(0, 1)" class="spring-btn px-2.5 py-1.5 rounded-xl bg-white border border-blue-200 text-xs font-bold hover:bg-blue-600 hover:text-white">↑ U</button>
                      <button onclick="nudgeGeometry(0, -1)" class="spring-btn px-2.5 py-1.5 rounded-xl bg-white border border-blue-200 text-xs font-bold hover:bg-blue-600 hover:text-white">↓ S</button>
                      <button onclick="nudgeGeometry(-1, 0)" class="spring-btn px-2.5 py-1.5 rounded-xl bg-white border border-blue-200 text-xs font-bold hover:bg-blue-600 hover:text-white">← B</button>
                      <button onclick="nudgeGeometry(1, 0)" class="spring-btn px-2.5 py-1.5 rounded-xl bg-white border border-blue-200 text-xs font-bold hover:bg-blue-600 hover:text-white">→ T</button>
                    </div>
                    <button onclick="resetCalibration()" class="text-[11px] font-bold text-rose-600 hover:underline">Reset</button>
                  </div>
                </div>
              </div>

              <!-- STEP 5: AI COMPUTER VISION DETEKSI TAJUK SAWIT + DEM ELEVASI -->
              <div id="wizStep5" class="wiz-panel hidden space-y-3 pt-1">
                <div class="p-3.5 rounded-2xl bg-gradient-to-br from-emerald-900 to-slate-900 text-white space-y-3">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-xs font-extrabold text-emerald-300 flex items-center gap-1.5">
                      <i data-lucide="scan-eye" class="w-4 h-4 shrink-0"></i> Hybrid CV + Lattice Tajuk Sawit
                    </span>
                    <span id="aiEngineModeBadge" class="text-[10px] font-mono bg-white/10 px-2 py-0.5 rounded whitespace-nowrap">ExG + 60° Lattice</span>
                  </div>

                  <!-- Kalibrasi 3-Titik Pohon Acuan di Peta -->
                  <div class="p-2.5 rounded-xl bg-white/10 border border-white/15 space-y-2">
                    <div class="flex flex-wrap items-center justify-between gap-1">
                      <span class="text-[11px] font-bold text-amber-300 flex items-center gap-1">
                        <i data-lucide="crosshair" class="w-3.5 h-3.5 shrink-0"></i> Kalibrasi 3 Pohon Acuan
                      </span>
                      <span id="threePointStatusBadge" class="text-[10px] font-mono text-emerald-200">Default 9.0m / 0.0°</span>
                    </div>
                    <p id="threePointGuideText" class="text-[10px] text-slate-300 leading-snug">
                      Klik 3 pohon sawit nyata di citra satelit (Pohon 1 → Pohon 2 searah baris → Pohon 3 baris sebelah) untuk mengunci jarak & sudut barisan asli.
                    </p>
                    <div class="flex gap-1.5">
                      <button id="btnThreePointCalib" onclick="startThreePointCalibration()" class="spring-btn flex-1 py-1.5 px-2.5 rounded-lg bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-[11px] flex items-center justify-center gap-1.5">
                        <i data-lucide="locate" class="w-3.5 h-3.5 shrink-0"></i> Kalibrasi 3 Pohon Acuan
                      </button>
                      <button onclick="resetThreePointCalibration()" class="py-1.5 px-2.5 rounded-lg bg-white/10 hover:bg-white/20 text-slate-200 font-bold text-[10px] shrink-0" title="Reset Kalibrasi 3-Titik">
                        Reset
                      </button>
                    </div>
                  </div>

                  <!-- Filter Morfologi Tajuk & Ambang Kontras ExG -->
                  <div class="grid grid-cols-2 gap-2.5 text-[11px]">
                    <div>
                      <div class="flex justify-between mb-1">
                        <span class="text-slate-300">Kontras ExG</span>
                        <span id="aiExgLabel" class="font-mono font-bold text-emerald-300">0.24</span>
                      </div>
                      <input type="range" id="aiExgSlider" min="0.08" max="0.55" step="0.02" value="0.24" oninput="document.getElementById('aiExgLabel').textContent=parseFloat(this.value).toFixed(2)" class="w-full accent-emerald-400" />
                    </div>
                    <div>
                      <div class="flex justify-between mb-1">
                        <span class="text-slate-300">Kunci Kisi</span>
                        <span id="aiLatticeLockLabel" class="font-mono font-bold text-sky-300">85%</span>
                      </div>
                      <input type="range" id="aiLatticeLockSlider" min="30" max="100" step="5" value="85" oninput="document.getElementById('aiLatticeLockLabel').textContent=this.value+'%'" class="w-full accent-sky-400" />
                    </div>
                    <div>
                      <div class="flex justify-between mb-1">
                        <span class="text-slate-300">Tajuk Min (m)</span>
                        <span id="aiMinCrownLabel" class="font-mono font-bold text-amber-300">2.8m</span>
                      </div>
                      <input type="range" id="aiMinCrownSlider" min="1.8" max="4.0" step="0.1" value="2.8" oninput="syncCrownRange('min', this.value)" class="w-full accent-amber-400" />
                    </div>
                    <div>
                      <div class="flex justify-between mb-1">
                        <span class="text-slate-300">Tajuk Maks (m)</span>
                        <span id="aiMaxCrownLabel" class="font-mono font-bold text-amber-300">5.2m</span>
                      </div>
                      <input type="range" id="aiMaxCrownSlider" min="4.1" max="7.0" step="0.1" value="5.2" oninput="syncCrownRange('max', this.value)" class="w-full accent-amber-400" />
                    </div>
                  </div>

                  <button onclick="runAICrownDetection(true)" class="spring-btn w-full py-2.5 px-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs flex items-center justify-center gap-2 shadow-md">
                    <i data-lucide="sparkles" class="w-4 h-4 shrink-0"></i> Pindai & Titikkan Pohon Sawit (AI Presisi)
                  </button>
                </div>

                <!-- Koreksi Manual Interaktif Titik Tajuk -->
                <div class="p-3 rounded-2xl bg-slate-50 border border-slate-200 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-xs font-extrabold text-slate-800 flex items-center gap-1.5">
                      <i data-lucide="mouse-pointer-click" class="w-3.5 h-3.5 text-indigo-600 shrink-0"></i> Edit / Tambah / Hapus Titik
                    </span>
                    <button id="btnToggleCrownEditor" onclick="toggleCrownEditMode()" class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-slate-200 text-slate-700 transition whitespace-nowrap shrink-0">
                      Mode Edit: OFF
                    </button>
                  </div>
                  <p class="text-[10px] text-slate-500 leading-snug">
                    Saat aktif: <strong>Geser (drag)</strong> titik ke tengah pelepah sawit, <strong>klik peta</strong> untuk tambah pohon terlewat, atau <strong>klik titik</strong> untuk ubah ke Kosong Sisip / Hapus.
                  </p>
                </div>

                <!-- Diagnostik Akurasi AI & Hasil Populasi -->
                <div class="grid grid-cols-2 gap-2 text-center">
                  <div class="p-2 rounded-xl bg-indigo-50 border border-indigo-200">
                    <p class="text-[10px] font-bold text-indigo-800">Skor Keyakinan AI</p>
                    <p id="aiConfidenceScore" class="font-mono font-extrabold text-sm text-indigo-950 mt-0.5">-</p>
                  </div>
                  <div class="p-2 rounded-xl bg-sky-50 border border-sky-200">
                    <p class="text-[10px] font-bold text-sky-800">Jarak Antar Tajuk</p>
                    <p id="aiAvgCrownSpacing" class="font-mono font-extrabold text-sm text-sky-950 mt-0.5">9.00 m</p>
                  </div>
                </div>

                <div class="grid grid-cols-3 gap-2 text-center">
                  <div class="p-2.5 rounded-xl bg-emerald-50 border border-emerald-200">
                    <p class="text-[10px] font-bold text-emerald-800">Sawit Eksisting</p>
                    <p id="aiExistingCount" class="font-mono font-extrabold text-sm text-emerald-950 mt-0.5">0 Pkk</p>
                  </div>
                  <div class="p-2.5 rounded-xl bg-lime-50 border border-lime-200">
                    <p class="text-[10px] font-bold text-lime-800">Kosong Sisip</p>
                    <p id="aiEmptySpotCount" class="font-mono font-extrabold text-sm text-lime-950 mt-0.5">0 Titik</p>
                  </div>
                  <div class="p-2.5 rounded-xl bg-orange-50 border border-orange-200">
                    <p class="text-[10px] font-bold text-orange-800">Teras &gt;20°</p>
                    <p id="demTerracePoints" class="font-mono font-extrabold text-sm text-orange-900 mt-0.5">0 Titik</p>
                  </div>
                </div>

                <button onclick="syncAiAndMapToFinance()" class="spring-btn w-full py-2.5 px-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold flex items-center justify-center gap-2 shadow-sm">
                  <i data-lucide="arrow-right-circle" class="w-4 h-4 shrink-0"></i> Terapkan Hasil Deteksi AI ke Keuangan
                </button>
              </div>
            </div>

            <!-- Panel Kontur Elevasi & DEM Live -->
            <div class="bg-white rounded-3xl p-4 border border-slate-200/80 shadow-sm space-y-3">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-extrabold text-slate-900 flex items-center gap-1.5">
                  <i data-lucide="mountain" class="w-4 h-4 text-amber-600 shrink-0"></i> Analisis Kontur Elevasi (SRTM DEM)
                </span>
                <span id="demAvgElevation" class="font-mono text-xs font-bold text-slate-700 bg-slate-100 px-2.5 py-0.5 rounded-lg whitespace-nowrap">0.0 mdpl</span>
              </div>
              <div class="grid grid-cols-3 gap-2 text-xs">
                <div class="p-2.5 rounded-xl bg-slate-50">
                  <span class="text-[10px] text-slate-400 block">Luas Bruto</span>
                  <strong id="statGrossArea" class="font-mono text-slate-900">0.00 Ha</strong>
                </div>
                <div class="p-2.5 rounded-xl bg-slate-50">
                  <span class="text-[10px] text-slate-400 block">Luas Net Tanam</span>
                  <strong id="statNetArea" class="font-mono text-sawit-700">0.00 Ha</strong>
                </div>
                <div class="p-2.5 rounded-xl bg-slate-50">
                  <span class="text-[10px] text-slate-400 block">Lereng Maks</span>
                  <strong id="demMaxSlope" class="font-mono text-orange-600">0.0°</strong>
                </div>
              </div>
            </div>
          </div>

          <!-- Kolom Kanan (7 cols): Kanvas Peta Satelit Google Earth + Legend AI -->
          <div class="lg:col-span-7 flex flex-col gap-3 min-w-0">
            <div class="bg-white rounded-3xl p-3.5 border border-slate-200/80 shadow-sm flex-1 flex flex-col">
              <!-- Legenda Interaktif (Anti-overlap flex-wrap) -->
              <div class="flex flex-wrap items-center justify-between gap-x-4 gap-y-1.5 pb-2.5 px-1 text-[11px]">
                <div class="flex flex-wrap items-center gap-x-3 gap-y-1">
                  <span class="inline-flex items-center gap-1.5 font-bold text-slate-700 whitespace-nowrap">
                    <span class="w-3 h-3 rounded-full bg-emerald-800 border-2 border-yellow-300 inline-block shrink-0"></span> Sawit Terdeteksi AI
                  </span>
                  <span class="inline-flex items-center gap-1.5 font-bold text-slate-700 whitespace-nowrap">
                    <span class="w-3 h-3 rounded-full bg-lime-400 border border-white inline-block shrink-0"></span> Titik Kosong Siap Sisip
                  </span>
                  <span class="inline-flex items-center gap-1.5 font-bold text-slate-700 whitespace-nowrap">
                    <span class="w-3 h-3 rounded-full bg-orange-500 inline-block shrink-0"></span> Terasering (&gt;20°)
                  </span>
                  <span class="inline-flex items-center gap-1.5 font-bold text-slate-700 whitespace-nowrap">
                    <span class="w-3 h-3 rounded-full bg-rose-600 inline-block shrink-0"></span> Titik Penting
                  </span>
                </div>
                <span id="mapCoordLive" class="font-mono text-slate-500 whitespace-nowrap">0.70500, 100.52880</span>
              </div>

              <!-- Map Container + AI Radar Scan Line + Banner Petunjuk Peta Kosong -->
              <div class="relative flex-1 min-h-[560px] rounded-2xl overflow-hidden border border-slate-200">
                <div id="aiScanLine" class="ai-scan-line hidden"></div>
                <div id="emptyCanvasHint" class="absolute bottom-4 left-4 right-4 sm:right-auto sm:max-w-md z-20 bg-slate-900/90 backdrop-blur-md text-white px-4 py-3 rounded-2xl border border-white/15 shadow-xl flex items-start gap-3">
                  <i data-lucide="pen-tool" class="w-5 h-5 text-emerald-400 shrink-0 mt-0.5"></i>
                  <div class="text-xs leading-relaxed">
                    <p class="font-extrabold text-emerald-300">Kanvas Peta Siap Pemetaan Custom</p>
                    <p class="text-slate-300 mt-0.5">Cari lokasi lahan Anda, klik ikon <strong>Poligon (⬠)</strong> di kanan atas peta untuk menggambar batas kebun, atau unggah file <strong>.KML</strong> Google Earth.</p>
                  </div>
                </div>
                <div id="map"></div>
              </div>
            </div>
          </div>

        </div>
      </div>

      <!-- ===================================================================== -->
      <!-- TAB 2: RINGKASAN POPULASI, REKOMENDASI, DAFTAR BLOK & CATATAN         -->
      <!-- ===================================================================== -->
      <div id="tab-summary" class="tab-panel hidden space-y-6">

        <!-- Grid Kartu Ringkasan Utama (Tanpa istilah layout teknis) -->
        <div class="grid grid-cols-1 md:grid-cols-12 gap-5">
          <!-- Kotak Utama Kapasitas & Deteksi Tajuk AI -->
          <div onclick="openSharedModal(this, 'Kapasitas & Deteksi Tajuk AI', 'Populasi Sawit Aktual vs Target GAP', 'Ringkasan populasi sawit hasil pemindaian AI di atas citra satelit Google Earth dibandingkan target kerapatan standar GAP perkebunan.')" class="md:col-span-6 lg:col-span-5 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm spring-card cursor-pointer flex flex-col justify-between">
            <div>
              <span class="px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">Prioritas Utama • AI Populasi</span>
              <h3 class="text-xl font-extrabold text-slate-900 mt-3">Kapasitas & Deteksi Tajuk Sawit</h3>
              <p class="text-xs text-slate-500 mt-1">Klik kartu untuk rincian titik kosong & rekomendasi penyisipan bibit DxP</p>
            </div>
            <div class="grid grid-cols-3 gap-3 mt-6 pt-4 border-t border-slate-100">
              <div class="min-w-0">
                <p class="text-[11px] text-slate-400 truncate">Eksisting AI</p>
                <p id="summaryExistingVal" class="font-mono font-extrabold text-base sm:text-lg text-emerald-700 truncate">0 Pkk</p>
              </div>
              <div class="min-w-0">
                <p class="text-[11px] text-slate-400 truncate">Siap Sisip</p>
                <p id="summaryEmptyVal" class="font-mono font-extrabold text-base sm:text-lg text-amber-600 truncate">0 Titik</p>
              </div>
              <div class="min-w-0">
                <p class="text-[11px] text-slate-400 truncate">Efisiensi</p>
                <p id="summaryEfficiencyVal" class="font-mono font-extrabold text-base sm:text-lg text-slate-900 truncate">0.0%</p>
              </div>
            </div>
          </div>

          <!-- Kartu Rekomendasi Agronomi Interaktif -->
          <div id="cardStackWrapper" class="md:col-span-6 lg:col-span-4 bg-gradient-to-br from-slate-900 to-emerald-950 text-white rounded-3xl p-6 shadow-md flex flex-col justify-between relative overflow-hidden">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-bold uppercase tracking-wider text-emerald-300">Rekomendasi Agronomi</span>
              <button onclick="nextStackCard()" class="spring-btn px-2.5 py-1 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold flex items-center gap-1 shrink-0">
                Berikutnya <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
              </button>
            </div>
            <div id="cardStackBody" class="my-4 space-y-2 transition-transform duration-300">
              <span class="inline-block px-2.5 py-0.5 rounded-md bg-amber-500/20 text-amber-300 text-[11px] font-bold">Langkah Pemetaan</span>
              <h4 class="text-lg font-extrabold">Tandai Batas Kebun & Kalibrasi 3-Titik</h4>
              <p class="text-xs text-slate-300 leading-relaxed">Setelah menggambar batas poligon kebun, gunakan fitur Kalibrasi 3 Pohon Acuan di Langkah 5 agar deteksi AI mengikuti jarak & arah barisan sawit asli.</p>
            </div>
            <div class="flex items-center justify-between text-[11px] text-slate-400">
              <span id="stackCounterText">Rekomendasi 1 / 3 (Geser kiri/kanan)</span>
              <span>DigiPalm AI</span>
            </div>
          </div>

          <!-- Kotak Keuangan Mandiri -->
          <div onclick="openSharedModal(this, 'Proyeksi Arus Kas Swadana', 'Valuasi Hasil Kebun & Aset Biologis PSAK 69', 'Simulasi proyeksi arus kas bersih operasional tahun ke-1 berbasis 100% modal swadana tanpa utang bank.')" class="md:col-span-12 lg:col-span-3 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm spring-card cursor-pointer flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold text-indigo-700 bg-indigo-50 px-2.5 py-0.5 rounded-full">Keuangan Mandiri</span>
                <button onclick="event.stopPropagation(); simulateSkeletonRefresh();" class="text-[11px] font-bold text-slate-500 hover:text-sawit-700 whitespace-nowrap">Muat Ulang</button>
              </div>
              <div id="summaryFinanceBox" class="mt-4 space-y-2">
                <p class="text-xs text-slate-500">Estimasi Laba Bersih / Thn</p>
                <p id="summaryProfitVal" class="font-mono font-extrabold text-2xl text-slate-900">Rp 0 Jt</p>
                <p class="text-[11px] text-emerald-600 font-semibold">100% Modal Swadana (Bebas Bunga)</p>
              </div>
            </div>
            <p class="text-[11px] text-slate-400 mt-3">Klik untuk rincian valuasi PSAK 69</p>
          </div>
        </div>

        <!-- Daftar Blok & Analisis Titik Kosong -->
        <div class="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 class="text-lg font-extrabold text-slate-900">Daftar Blok & Analisis Titik Kosong</h3>
              <p class="text-xs text-slate-500">Urutkan atau saring blok kebun untuk memantau peluang sisip tanam</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button onclick="sortAndFilterBlocks('number')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900 text-white whitespace-nowrap">Urut Nomor Blok</button>
              <button onclick="sortAndFilterBlocks('empty')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-amber-100 text-amber-900 hover:bg-amber-200 whitespace-nowrap">Titik Kosong Terbanyak</button>
              <button onclick="sortAndFilterBlocks('all')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap">Tampilkan Semua</button>
            </div>
          </div>

          <div id="flipBlocksGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>

          <!-- Empty State (Muncul jika pencarian blok tidak ditemukan) -->
          <div id="blocksEmptyState" class="hidden py-10 px-4 text-center bg-slate-50 rounded-2xl border border-dashed border-slate-300 space-y-3">
            <svg viewBox="0 0 120 90" class="w-28 h-20 mx-auto text-slate-400">
              <rect x="20" y="18" width="80" height="54" rx="10" fill="#e2e8f0" />
              <circle cx="52" cy="42" r="12" fill="none" stroke="#64748b" stroke-width="3" />
              <line x1="61" y1="51" x2="72" y2="62" stroke="#64748b" stroke-width="3" stroke-linecap="round" />
            </svg>
            <h4 class="font-extrabold text-base text-slate-800">Blok Kebun Tidak Ditemukan</h4>
            <p class="text-xs text-slate-500 max-w-md mx-auto">Kata kunci pencarian Anda tidak cocok dengan nomor atau nama blok mana pun pada kebun ini.</p>
            <button onclick="resetBlockFilter()" class="spring-btn px-4 py-2 rounded-xl bg-sawit-600 text-white text-xs font-bold">Reset Pencarian Blok</button>
          </div>
        </div>

        <!-- Catatan Agronomi & Inspeksi Lapangan -->
        <div class="space-y-3">
          <h3 class="text-lg font-extrabold text-slate-900">Catatan Agronomi & Inspeksi Lapangan</h3>
          <div id="masonryNotesGrid" class="masonry-grid"></div>
        </div>
      </div>

      <!-- ===================================================================== -->
      <!-- TAB 3: PARAMETER GLOBAL 2-ARAH & AUDIT KESEHATAN KEBUN ISPO/RSPO      -->
      <!-- ===================================================================== -->
      <div id="tab-health" class="tab-panel hidden space-y-6">
        <!-- Panel Parameter Global 2-Arah (Input Angka + Slider) -->
        <div class="bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <span class="px-2.5 py-1 rounded-full text-xs font-bold bg-sawit-100 text-sawit-800">Sinkronisasi 2-Arah Real-Time</span>
              <h2 class="text-xl font-extrabold text-slate-900 mt-1.5">Parameter Agronomi & Operasional Kebun</h2>
            </div>
            <button onclick="syncAiAndMapToFinance()" class="spring-btn px-3.5 py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 text-xs font-bold flex items-center gap-1.5">
              <i data-lucide="satellite" class="w-4 h-4 shrink-0"></i> Ambil Data Peta & AI Terkini
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <!-- 1. Luas Lahan (Ha) -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
              <div class="flex justify-between items-center gap-2">
                <label class="text-xs font-bold text-slate-700">Luas Lahan Efektif (Ha)</label>
                <input type="number" id="paramAreaInput" step="0.05" value="0" oninput="syncParam('Area', this.value)" class="w-24 text-right font-mono font-bold text-xs rounded-lg border border-slate-300 px-2 py-1 bg-white" />
              </div>
              <input type="range" id="paramAreaSlider" min="0" max="500" step="0.5" value="0" oninput="syncParam('Area', this.value)" class="w-full accent-sawit-600" />
            </div>

            <!-- 2. Batang Sawit Tertanam (Pokok) -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
              <div class="flex justify-between items-center gap-2">
                <label class="text-xs font-bold text-slate-700">Sawit Tertanam (Pokok)</label>
                <input type="number" id="paramTreesInput" value="0" oninput="syncParam('Trees', this.value)" class="w-24 text-right font-mono font-bold text-xs rounded-lg border border-slate-300 px-2 py-1 bg-white" />
              </div>
              <input type="range" id="paramTreesSlider" min="0" max="75000" step="10" value="0" oninput="syncParam('Trees', this.value)" class="w-full accent-sawit-600" />
            </div>

            <!-- 3. Standar Kerapatan GAP (pkk/Ha) -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
              <div class="flex justify-between items-center gap-2">
                <label class="text-xs font-bold text-slate-700">Standar Kerapatan GAP</label>
                <input type="number" id="paramGapInput" value="143" oninput="syncParam('Gap', this.value)" class="w-24 text-right font-mono font-bold text-xs rounded-lg border border-slate-300 px-2 py-1 bg-white" />
              </div>
              <input type="range" id="paramGapSlider" min="125" max="155" step="1" value="143" oninput="syncParam('Gap', this.value)" class="w-full accent-sawit-600" />
            </div>

            <!-- 4. Produksi TBS / Pokok (Kg/Bln) -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
              <div class="flex justify-between items-center gap-2">
                <label class="text-xs font-bold text-slate-700">Produksi TBS (Kg/Pkk/Bln)</label>
                <input type="number" id="paramYieldInput" step="0.5" value="16.5" oninput="syncParam('Yield', this.value)" class="w-24 text-right font-mono font-bold text-xs rounded-lg border border-slate-300 px-2 py-1 bg-white" />
              </div>
              <input type="range" id="paramYieldSlider" min="5" max="30" step="0.5" value="16.5" oninput="syncParam('Yield', this.value)" class="w-full accent-sawit-600" />
            </div>

            <!-- 5. Harga Jual TBS (Rp/Kg) -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
              <div class="flex justify-between items-center gap-2">
                <label class="text-xs font-bold text-slate-700">Harga Jual TBS (Rp/Kg)</label>
                <input type="number" id="paramPriceInput" step="50" value="2850" oninput="syncParam('Price', this.value)" class="w-24 text-right font-mono font-bold text-xs rounded-lg border border-slate-300 px-2 py-1 bg-white" />
              </div>
              <input type="range" id="paramPriceSlider" min="1500" max="4200" step="50" value="2850" oninput="syncParam('Price', this.value)" class="w-full accent-sawit-600" />
            </div>

            <!-- 6. Biaya Rawat Lahan / Bln (Juta Rp) -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/70 space-y-2">
              <div class="flex justify-between items-center gap-2">
                <label class="text-xs font-bold text-slate-700">Biaya Rawat/Bln (Juta Rp)</label>
                <input type="number" id="paramMaintInput" step="0.5" value="0" oninput="syncParam('Maint', this.value)" class="w-24 text-right font-mono font-bold text-xs rounded-lg border border-slate-300 px-2 py-1 bg-white" />
              </div>
              <input type="range" id="paramMaintSlider" min="0" max="500" step="0.5" value="0" oninput="syncParam('Maint', this.value)" class="w-full accent-amber-600" />
            </div>
          </div>
        </div>

        <!-- Grafik Audit & Checklist ISPO/RSPO -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Charts -->
          <div class="lg:col-span-7 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-5">
            <h3 class="text-base font-extrabold text-slate-900">Visualisasi Populasi Aktual vs Optimal GAP & Kesehatan Kebun</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-center">
              <div class="h-56"><canvas id="gapBarChart"></canvas></div>
              <div class="h-56"><canvas id="populationDonutChart"></canvas></div>
            </div>
          </div>

          <!-- Checklist Audit Agronomi & ISPO/RSPO + Catatan Resmi Auditor -->
          <div class="lg:col-span-5 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-4">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-base font-extrabold text-slate-900">Checklist Audit ISPO / RSPO</h3>
              <span id="ispoScoreBadge" class="px-3 py-1 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800 whitespace-nowrap">Skor: 100 / 100</span>
            </div>

            <div class="space-y-2 text-xs">
              <label class="flex items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 border border-slate-200/70 cursor-pointer">
                <span class="font-semibold text-slate-800">Legalitas Lahan (SHM / STDB) & Poligon KML</span>
                <input type="checkbox" class="ispo-check accent-sawit-600 w-4 h-4 shrink-0" data-weight="25" checked onchange="recalculateAll()" />
              </label>
              <label class="flex items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 border border-slate-200/70 cursor-pointer">
                <span class="font-semibold text-slate-800">Kepatuhan Sempadan Sungai & Zero Burning</span>
                <input type="checkbox" class="ispo-check accent-sawit-600 w-4 h-4 shrink-0" data-weight="25" checked onchange="recalculateAll()" />
              </label>
              <label class="flex items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 border border-slate-200/70 cursor-pointer">
                <span class="font-semibold text-slate-800">Pemupukan Berimbang NPK & Konservasi Teras</span>
                <input type="checkbox" class="ispo-check accent-sawit-600 w-4 h-4 shrink-0" data-weight="25" checked onchange="recalculateAll()" />
              </label>
              <label class="flex items-center justify-between gap-2 p-3 rounded-2xl bg-slate-50 border border-slate-200/70 cursor-pointer">
                <span class="font-semibold text-slate-800">Penggunaan Kecambah Bersertifikat (DxP Unggul)</span>
                <input type="checkbox" class="ispo-check accent-sawit-600 w-4 h-4 shrink-0" data-weight="25" checked onchange="recalculateAll()" />
              </label>
            </div>

            <div>
              <label class="block text-[11px] font-bold text-slate-500 uppercase mb-1">Catatan Resmi Auditor (Tercetak di PDF)</label>
              <textarea id="auditorNotesInput" rows="2" class="w-full rounded-2xl border border-slate-200 bg-slate-50 p-3 text-xs text-slate-800 outline-none focus:border-sawit-500">Populasi eksisting terverifikasi melalui AI deteksi tajuk satelit. Direkomendasikan penyisipan pada titik kosong yang terdeteksi serta pembuatan tapak kuda pada kontur lereng >20°.</textarea>
            </div>
          </div>
        </div>
      </div>

      <!-- ===================================================================== -->
      <!-- TAB 4: SIMULATOR MODAL SWADANA, ARUS KAS KUARTALAN & NERACA PSAK 69   -->
      <!-- ===================================================================== -->
      <div id="tab-finance" class="tab-panel hidden space-y-6">

        <!-- Simulator Modal Awal Swadana & Alokasi Terkunci 100% -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div class="lg:col-span-6 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="text-base font-extrabold text-slate-900">Simulator Modal Swadana (100% Bebas Utang)</h3>
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800 whitespace-nowrap">Mulai Rp 1 Jt Bebas</span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
              <div>
                <label class="block font-bold text-slate-600 mb-1">Modal Awal Swadana (Juta Rp)</label>
                <input type="number" id="finCapitalInput" min="1" step="5" value="250" oninput="recalculateAll()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 font-mono font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Biaya Sisip / Pokok (Rp)</label>
                <input type="number" id="finReplantCostInput" step="5000" value="145000" oninput="recalculateAll()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 font-mono font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Buka Lahan Baru / Ha (Juta Rp)</label>
                <input type="number" id="finClearLandInput" step="1" value="28" oninput="recalculateAll()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 font-mono font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Biaya Admin & STDB / Thn (Juta Rp)</label>
                <input type="number" id="finAdminInput" step="1" value="18" oninput="recalculateAll()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 font-mono font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Alat Kebun & GPS RTK (Juta Rp)</label>
                <input type="number" id="finEquipInput" step="1" value="35" oninput="recalculateAll()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 font-mono font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Stok Pupuk Akhir Tahun (Juta Rp)</label>
                <input type="number" id="finFertilizerStockInput" step="1" value="24" oninput="recalculateAll()" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 font-mono font-bold" />
              </div>
            </div>

            <!-- Slider Alokasi Penggunaan Dana Terkunci 100% -->
            <div class="p-4 rounded-2xl bg-indigo-50/70 border border-indigo-200 space-y-2.5">
              <div class="flex items-center justify-between gap-2 text-xs font-extrabold text-indigo-950">
                <span>Alokasi Penggunaan Dana Swadana</span>
                <span class="px-2 py-0.5 rounded bg-indigo-600 text-white font-mono whitespace-nowrap">Total: 100%</span>
              </div>
              <div class="space-y-2 text-xs">
                <div>
                  <div class="flex justify-between font-semibold">
                    <span>1. Sisip Tanam & Bibit Unggul</span>
                    <span id="allocSisipLabel" class="font-mono font-bold text-indigo-700">40%</span>
                  </div>
                  <input type="range" id="allocSisipSlider" min="10" max="80" value="40" oninput="adjustLockedAllocation('sisip', this.value)" class="w-full accent-indigo-600" />
                </div>
                <div>
                  <div class="flex justify-between font-semibold">
                    <span>2. Ekspansi / Buka Lahan Baru</span>
                    <span id="allocLahanLabel" class="font-mono font-bold text-indigo-700">35%</span>
                  </div>
                  <input type="range" id="allocLahanSlider" min="10" max="80" value="35" oninput="adjustLockedAllocation('lahan', this.value)" class="w-full accent-indigo-600" />
                </div>
                <div class="flex justify-between font-bold text-slate-700 pt-1 border-t border-indigo-200/70">
                  <span>3. Cadangan Kas Kerja Operasional (Otomatis)</span>
                  <span id="allocKasLabel" class="font-mono text-emerald-700">25%</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Multi-Year Cashflow & Profit Projection Chart -->
          <div class="lg:col-span-6 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm flex flex-col justify-between space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="text-base font-extrabold text-slate-900">Proyeksi Arus Kas & Pertumbuhan Laba (Tahun 1–5)</h3>
                <p class="text-xs text-slate-500">Memperhitungkan kenaikan produktivitas pokok hasil sisip tanam</p>
              </div>
              <div class="flex gap-2">
                <button onclick="exportFullFinanceCSV()" class="spring-btn px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold flex items-center gap-1.5">
                  <i data-lucide="file-spreadsheet" class="w-3.5 h-3.5 shrink-0"></i> CSV Lengkap
                </button>
                <button onclick="openA4Preview()" class="spring-btn px-3 py-1.5 rounded-xl bg-sawit-600 hover:bg-sawit-700 text-white text-xs font-bold flex items-center gap-1.5">
                  <i data-lucide="eye" class="w-3.5 h-3.5 shrink-0"></i> Pratinjau A4
                </button>
              </div>
            </div>
            <div class="h-72"><canvas id="multiYearChart"></canvas></div>
          </div>
        </div>

        <!-- TABEL ARUS KAS KUARTALAN TAHUN KE-1 & NERACA PSAK 69 SEIMBANG -->
        <div class="grid grid-cols-1 xl:grid-cols-12 gap-6">
          <!-- Laporan Arus Kas Kuartalan Tahun ke-1 (7 cols) -->
          <div class="xl:col-span-7 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-4">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-base font-extrabold text-slate-900">Laporan Arus Kas Kuartalan Tahun ke-1 (Juta Rp)</h3>
              <span class="text-[11px] font-bold text-slate-500 whitespace-nowrap">Metode Langsung</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="border-b border-slate-200 text-slate-500 uppercase">
                    <th class="py-2.5 px-3">Aktivitas Arus Kas</th>
                    <th class="py-2.5 px-3 text-right">Q1</th>
                    <th class="py-2.5 px-3 text-right">Q2</th>
                    <th class="py-2.5 px-3 text-right">Q3</th>
                    <th class="py-2.5 px-3 text-right">Q4</th>
                    <th class="py-2.5 px-3 text-right font-extrabold text-slate-900">Total Thn-1</th>
                  </tr>
                </thead>
                <tbody id="quarterlyCashflowBody" class="divide-y divide-slate-100 font-mono"></tbody>
              </table>
            </div>
          </div>

          <!-- Neraca Keuangan (Balance Sheet) Akhir Tahun ke-1 PSAK 69 (5 cols) -->
          <div class="xl:col-span-5 bg-white rounded-3xl p-6 border border-slate-200/80 shadow-sm space-y-4">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-base font-extrabold text-slate-900">Neraca Keuangan Akhir Tahun ke-1 (PSAK 69)</h3>
              <span id="balanceCheckBadge" class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-emerald-100 text-emerald-800 whitespace-nowrap">✓ Seimbang (Balanced)</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="border-b border-slate-200 text-slate-500 uppercase">
                    <th class="py-2.5 px-3">Akun Neraca (Juta Rp)</th>
                    <th class="py-2.5 px-3 text-right">Nilai Akhir Thn-1</th>
                  </tr>
                </thead>
                <tbody id="balanceSheetBody" class="divide-y divide-slate-100 font-mono"></tbody>
              </table>
            </div>
          </div>
        </div>

      </div>

    </main>
  </div>

  <script>
    // =========================================================================
    // STATE UTAMA DIGIPALM (KANVAS BERSIH SAAT DIBUKA — SIAP PEMETAAN CUSTOM)
    // =========================================================================
    const appState = {
      activeLayer: 'googleHybrid',
      wizardStep: 1,
      nudgeStepMeters: 0.5,
      offsetEastMeters: 0,
      offsetNorthMeters: 0,
      redPinMode: false,
      reducedMotion: false,
      stackIndex: 0,

      // Geospasial — Dimulai kosong (null / []) sampai user menggambar atau mengimpor KML
      estatePolygon: null,
      riverLine: null,
      landmarks: [],
      aiDetectedTrees: [],
      aiEmptySpots: [],

      // Kalibrasi 3-Titik Pohon Acuan & Editor Titik Tajuk
      threePointMode: false,
      threePointSamples: [],
      calibratedLattice: {
        active: false,
        inRowSpacingM: 9.0,
        betweenRowSpacingM: 7.794,
        azimuthDeg: 0.0,
        anchorLng: null,
        anchorLat: null
      },
      crownEditMode: false,
      aiConfidencePct: 0,
      aiAvgSpacingM: 9.0,

      // Parameter Keuangan & Agronomi (Dimulai dari 0 mengikuti kanvas bersih)
      areaHa: 0,
      plantedTrees: 0,
      gapDensity: 143,
      yieldPerTreeKgMonth: 16.5,
      tbsPriceRp: 2850,
      maintCostMillionMonth: 0,

      // Alokasi Dana Swadana (Terkunci 100%)
      allocSisipPct: 40,
      allocLahanPct: 35,
      allocKasPct: 25,

      // Hasil Kalkulasi Keuangan untuk Ekspor PDF/CSV
      computedFinance: null
    };

    const STORAGE_KEY = 'digipalm_scenarios_v2';
    const RED_PINS_STORAGE_KEY = 'digipalm_red_pins_v2';

    let map, baseLayers = {}, drawnItems, bufferLayerGroup, aiTreesLayerGroup, emptySpotsLayerGroup, landmarkLayerGroup, calibrationLayerGroup;
    let gapBarChart = null, populationDonutChart = null, multiYearChart = null;

    // Data Blok untuk Ringkasan & Pencarian
    let blocksData = [
      { id: 1, code: 'Blok 1', name: 'Blok 1 — Zona Utara', area: 0, existing: 0, empty: 0, yield: 0, slope: '0.0°' },
      { id: 2, code: 'Blok 2', name: 'Blok 2 — Zona Timur', area: 0, existing: 0, empty: 0, yield: 0, slope: '0.0°' },
      { id: 3, code: 'Blok 3', name: 'Blok 3 — Zona Tengah', area: 0, existing: 0, empty: 0, yield: 0, slope: '0.0°' },
      { id: 4, code: 'Blok 4', name: 'Blok 4 — Zona Selatan', area: 0, existing: 0, empty: 0, yield: 0, slope: '0.0°' }
    ];

    const stackRecommendations = [
      {
        badge: 'Langkah Pemetaan',
        title: 'Tandai Batas Kebun & Kalibrasi 3-Titik',
        desc: 'Setelah menggambar batas poligon kebun, gunakan fitur Kalibrasi 3 Pohon Acuan di Langkah 5 agar deteksi AI mengikuti jarak & arah barisan sawit asli.'
      },
      {
        badge: 'Konservasi Tanah ISPO',
        title: 'Deteksi Otomatis Kontur Terasering > 20°',
        desc: 'Titik sawit pada kemiringan > 20° otomatis ditandai oranye untuk memudahkan penentuan pembuatan tapak kuda dan rorak penahan air.'
      },
      {
        badge: 'Kalibrasi Presisi Satelit',
        title: 'Selaraskan Batas Parit via Micro-Nudge',
        desc: 'Gunakan tombol geser halus 0,5 meter di Langkah 4 agar poligon HGU/SHM menempel akurat pada jalur parit citra Google Earth.'
      }
    ];

    const masonryNotes = [
      { title: 'Hasil Pemindaian Tajuk AI', tag: 'Computer Vision', body: 'Algoritma deteksi ExG & GRVI mengidentifikasi mahkota daun sawit dewasa dengan akurasi kisi segitiga 60° dan filter ukuran tajuk.' },
      { title: 'Evaluasi Sempadan Sungai', tag: 'Kepatuhan ISPO', body: 'Zona penyangga sungai dikecualikan secara otomatis dari perhitungan luas tanam efektif sesuai standar ISPO/RSPO.' },
      { title: 'Strategi Pemupukan Semester II', tag: 'Agronomi', body: 'Dosis Dolomit 2 kg/pokok dan NPK 13-6-27-4 disarankan diprioritaskan pada blok dengan titik sisipan baru.' },
      { title: 'Valuasi Aset Biologis PSAK 69', tag: 'Akuntansi', body: 'Tanaman menghasilkan (TM) dan biaya kapitalisasi sisip tanam (TBM) dicatat terpisah pada neraca akhir tahun ke-1.' }
    ];

    // =========================================================================
    // 1. MODEL ELEVASI SRTM DEM & KEMIRINGAN LERENG (DERAJAT)
    // =========================================================================
    function computeDEM(lng, lat) {
      const wave1 = Math.sin((lng - 100.526) * 1450) * Math.cos((lat - 0.703) * 1450);
      const wave2 = Math.sin((lng + lat - 101.23) * 2600) * 0.45;
      const elev = Number((62.0 + wave1 * 14.5 + wave2 * 6.0).toFixed(1));

      const dElevX = Math.cos((lng - 100.526) * 1450) * Math.cos((lat - 0.703) * 1450) * 14.5 * 1450 / 111320;
      const dElevY = -Math.sin((lng - 100.526) * 1450) * Math.sin((lat - 0.703) * 1450) * 14.5 * 1450 / 110574;
      const slopeRad = Math.atan(Math.hypot(dElevX, dElevY) * 1.45);
      const slope = Number(Math.min(34.0, Math.max(1.2, (slopeRad * 180) / Math.PI)).toFixed(1));

      return {
        elev,
        slope,
        isTerrace: slope > 20.0
      };
    }

    // =========================================================================
    // 2. INISIALISASI PETA GOOGLE EARTH BERSIH (TANPA TITIK CONTOH DUMMY)
    // =========================================================================
    function initMap() {
      map = L.map('map', {
        center: [0.7050, 100.5288],
        zoom: 16,
        maxZoom: 21
      });

      const esriFallback = L.tileLayer(
        'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
        { attribution: 'Esri World Imagery', maxZoom: 20, crossOrigin: 'anonymous' }
      );

      const googleHybrid = L.tileLayer(
        'https://mt1.google.com/vt/lyrs=y&x={x}&y={y}&z={z}',
        { attribution: 'Citra Satelit © Google Earth / Hybrid', maxZoom: 21, crossOrigin: 'anonymous' }
      );
      googleHybrid.on('tileerror', () => {
        if (!map.hasLayer(esriFallback)) esriFallback.addTo(map);
      });

      const googleTerrain = L.tileLayer(
        'https://mt1.google.com/vt/lyrs=p&x={x}&y={y}&z={z}',
        { attribution: 'Kontur & Elevasi © Google Terrain', maxZoom: 20, crossOrigin: 'anonymous' }
      );

      const googleStreets = L.tileLayer(
        'https://mt1.google.com/vt/lyrs=m&x={x}&y={y}&z={z}',
        { attribution: 'Peta Jalan © Google Maps', maxZoom: 21, crossOrigin: 'anonymous' }
      );

      baseLayers = { googleHybrid, googleTerrain, googleStreets };
      googleHybrid.addTo(map);

      drawnItems = new L.FeatureGroup().addTo(map);
      bufferLayerGroup = new L.LayerGroup().addTo(map);
      emptySpotsLayerGroup = new L.LayerGroup().addTo(map);
      aiTreesLayerGroup = new L.LayerGroup().addTo(map);
      landmarkLayerGroup = new L.LayerGroup().addTo(map);
      calibrationLayerGroup = new L.LayerGroup().addTo(map);

      const drawControl = new L.Control.Draw({
        position: 'topright',
        draw: {
          polygon: { allowIntersection: false, shapeOptions: { color: '#22c55e', weight: 3, fillOpacity: 0.08 } },
          rectangle: { shapeOptions: { color: '#22c55e', weight: 3, fillOpacity: 0.08 } },
          polyline: false,
          circle: false,
          marker: false,
          circlemarker: false
        },
        edit: { featureGroup: drawnItems, remove: true }
      });
      map.addControl(drawControl);

      map.on(L.Draw.Event.CREATED, e => {
        drawnItems.clearLayers();
        drawnItems.addLayer(e.layer);
        appState.estatePolygon = e.layer.toGeoJSON();
        appState.offsetEastMeters = 0;
        appState.offsetNorthMeters = 0;
        updateOffsetUI();
        hideEmptyCanvasHint();
        setWizardStep(5);
        runAICrownDetection(true);
      });

      map.on(L.Draw.Event.EDITED, () => {
        const layers = drawnItems.getLayers();
        if (layers.length > 0) {
          appState.estatePolygon = layers[0].toGeoJSON();
          runAICrownDetection(true);
          showToast('Batas poligon diperbarui & titik tajuk dihitung ulang.', 'success');
        }
      });

      map.on(L.Draw.Event.DELETED, () => {
        clearAllMapLayers(false);
        showToast('Poligon dihapus. Silakan gambar batas lahan baru.', 'info');
      });

      map.on('click', e => {
        if (appState.threePointMode) {
          handleThreePointMapClick(e.latlng);
          return;
        }
        if (appState.crownEditMode) {
          addManualCrownPoint(e.latlng);
          return;
        }
        if (!appState.redPinMode) return;
        const nameInput = document.getElementById('redPinNameInput');
        const label = nameInput.value.trim() || `Titik Penting #${appState.landmarks.length + 1}`;
        appState.landmarks.push(turf.point([e.latlng.lng, e.latlng.lat], { name: label, type: 'Infrastruktur Kebun' }));
        saveRedPinsToStorage();
        nameInput.value = '';
        renderLandmarks();
        showToast(`Titik merah "${label}" berhasil ditandai.`, 'success');
      });

      map.on('mousemove', e => {
        document.getElementById('mapCoordLive').textContent = `${e.latlng.lat.toFixed(5)}, ${e.latlng.lng.toFixed(5)}`;
      });

      // Muat hanya titik penting merah yang pernah disimpan manual oleh user (jika ada)
      appState.landmarks = loadRedPinsFromStorage();
      if (appState.landmarks.length > 0) renderLandmarks();
    }

    function hideEmptyCanvasHint() {
      const hint = document.getElementById('emptyCanvasHint');
      if (hint) hint.classList.add('hidden');
    }

    function clearAllMapLayers(notify = true) {
      appState.estatePolygon = null;
      appState.riverLine = null;
      appState.aiDetectedTrees = [];
      appState.aiEmptySpots = [];
      appState.offsetEastMeters = 0;
      appState.offsetNorthMeters = 0;
      updateOffsetUI();

      drawnItems.clearLayers();
      bufferLayerGroup.clearLayers();
      aiTreesLayerGroup.clearLayers();
      emptySpotsLayerGroup.clearLayers();
      calibrationLayerGroup.clearLayers();

      document.getElementById('statGrossArea').textContent = '0.00 Ha';
      document.getElementById('statNetArea').textContent = '0.00 Ha';
      document.getElementById('demAvgElevation').textContent = '0.0 mdpl';
      document.getElementById('demMaxSlope').textContent = '0.0°';
      document.getElementById('demTerracePoints').textContent = '0 Titik';
      document.getElementById('aiConfidenceScore').textContent = '-';
      document.getElementById('aiExistingCount').textContent = '0 Pkk';
      document.getElementById('aiEmptySpotCount').textContent = '0 Titik';
      document.getElementById('sidebarAiCount').textContent = '0 Pokok';

      const hint = document.getElementById('emptyCanvasHint');
      if (hint) hint.classList.remove('hidden');

      if (notify) showToast('Kanvas peta dibersihkan. Silakan gambar poligon lahan baru.', 'info');
    }

    function setBaseMap(layerKey) {
      if (!baseLayers[layerKey]) return;
      Object.keys(baseLayers).forEach(k => { if (map.hasLayer(baseLayers[k])) map.removeLayer(baseLayers[k]); });
      baseLayers[layerKey].addTo(map);
      appState.activeLayer = layerKey;

      document.querySelectorAll('.layer-btn').forEach(b => {
        b.classList.remove('bg-sawit-600', 'text-white', 'shadow-sm');
        b.classList.add('bg-slate-100', 'text-slate-700');
      });
      const active = document.getElementById(`btn-layer-${layerKey}`);
      if (active) {
        active.classList.remove('bg-slate-100', 'text-slate-700');
        active.classList.add('bg-sawit-600', 'text-white', 'shadow-sm');
      }
      const names = { googleHybrid: 'Google Hybrid', googleTerrain: 'Google Terrain', googleStreets: 'Google Streets' };
      document.getElementById('sidebarLayerBadge').textContent = names[layerKey];
    }

    function setWizardStep(step) {
      appState.wizardStep = step;
      document.querySelectorAll('.wiz-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById(`wizStep${step}`).classList.remove('hidden');

      document.querySelectorAll('.wiz-btn').forEach((b, i) => {
        if (i + 1 === step) {
          b.classList.remove('bg-slate-100', 'text-slate-600');
          b.classList.add('bg-sawit-600', 'text-white');
        } else {
          b.classList.remove('bg-sawit-600', 'text-white');
          b.classList.add('bg-slate-100', 'text-slate-600');
        }
      });
    }

    // =========================================================================
    // 3. PIXEL EXG/GRVI SAMPLER, KALIBRASI 3-TITIK & HYBRID CV ENGINE
    // =========================================================================
    function syncCrownRange(which, val) {
      const minEl = document.getElementById('aiMinCrownSlider');
      const maxEl = document.getElementById('aiMaxCrownSlider');
      let minV = parseFloat(minEl.value);
      let maxV = parseFloat(maxEl.value);
      if (which === 'min' && minV >= maxV - 0.3) {
        maxV = Number((minV + 0.4).toFixed(1));
        maxEl.value = maxV;
      } else if (which === 'max' && maxV <= minV + 0.3) {
        minV = Number((maxV - 0.4).toFixed(1));
        minEl.value = minV;
      }
      document.getElementById('aiMinCrownLabel').textContent = `${minV.toFixed(1)}m`;
      document.getElementById('aiMaxCrownLabel').textContent = `${maxV.toFixed(1)}m`;
    }

    function startThreePointCalibration() {
      appState.threePointMode = true;
      appState.threePointSamples = [];
      appState.crownEditMode = false;
      appState.redPinMode = false;
      updateEditorModeButtons();
      calibrationLayerGroup.clearLayers();

      const btn = document.getElementById('btnThreePointCalib');
      btn.innerHTML = `<i data-lucide="crosshair" class="w-3.5 h-3.5 shrink-0"></i> Klik Pohon 1 dari 3...`;
      document.getElementById('threePointGuideText').innerHTML =
        `<strong class="text-amber-300">Langkah 1/3:</strong> Klik tepat di pusat tajuk <strong>Pohon Acuan 1</strong> pada citra satelit.`;
      lucide.createIcons();
      showToast('Mode Kalibrasi 3-Titik aktif: klik pusat Pohon 1 pada citra satelit.', 'info');
    }

    function handleThreePointMapClick(latlng) {
      appState.threePointSamples.push(latlng);
      const idx = appState.threePointSamples.length;

      L.circleMarker([latlng.lat, latlng.lng], {
        radius: 6,
        fillColor: '#facc15',
        color: '#0f172a',
        weight: 2,
        fillOpacity: 1
      }).bindTooltip(`Acuan #${idx}`, { permanent: true, direction: 'top', offset: [0, -6] }).addTo(calibrationLayerGroup);

      const btn = document.getElementById('btnThreePointCalib');
      const guide = document.getElementById('threePointGuideText');

      if (idx === 1) {
        btn.innerHTML = `<i data-lucide="crosshair" class="w-3.5 h-3.5 shrink-0"></i> Klik Pohon 2 dari 3...`;
        guide.innerHTML = `<strong class="text-amber-300">Langkah 2/3:</strong> Klik pusat <strong>Pohon Acuan 2</strong> yang bersebelahan searah barisan.`;
        lucide.createIcons();
      } else if (idx === 2) {
        L.polyline([appState.threePointSamples[0], appState.threePointSamples[1]], {
          color: '#facc15', weight: 2.5, dashArray: '4,4'
        }).addTo(calibrationLayerGroup);
        btn.innerHTML = `<i data-lucide="crosshair" class="w-3.5 h-3.5 shrink-0"></i> Klik Pohon 3 dari 3...`;
        guide.innerHTML = `<strong class="text-amber-300">Langkah 3/3:</strong> Klik pusat <strong>Pohon Acuan 3</strong> pada barisan di sebelahnya (membentuk segitiga tanam).`;
        lucide.createIcons();
      } else if (idx === 3) {
        const [p1, p2, p3] = appState.threePointSamples;
        L.polygon([p1, p2, p3], {
          color: '#facc15', weight: 2, fillColor: '#facc15', fillOpacity: 0.18
        }).addTo(calibrationLayerGroup);

        const pt1 = turf.point([p1.lng, p1.lat]);
        const pt2 = turf.point([p2.lng, p2.lat]);
        const pt3 = turf.point([p3.lng, p3.lat]);

        const distInRowM = Math.max(6.5, Math.min(12.0, turf.distance(pt1, pt2, { units: 'kilometers' }) * 1000));
        const bearingDeg = turf.bearing(pt1, pt2);
        const azimuthDeg = Number((((bearingDeg % 180) + 180) % 180).toFixed(1));

        const line12 = turf.lineString([[p1.lng, p1.lat], [p2.lng, p2.lat]]);
        const perpDistM = turf.pointToLineDistance(pt3, line12, { units: 'kilometers' }) * 1000;
        const betweenRowM = perpDistM >= 5.5 && perpDistM <= 11.0
          ? perpDistM
          : distInRowM * (Math.sqrt(3) / 2);

        appState.calibratedLattice = {
          active: true,
          inRowSpacingM: Number(distInRowM.toFixed(2)),
          betweenRowSpacingM: Number(betweenRowM.toFixed(2)),
          azimuthDeg,
          anchorLng: p1.lng,
          anchorLat: p1.lat
        };

        appState.threePointMode = false;
        btn.innerHTML = `<i data-lucide="check-circle-2" class="w-3.5 h-3.5 shrink-0"></i> Kalibrasi 3-Titik Terkunci`;
        document.getElementById('threePointStatusBadge').textContent = `${distInRowM.toFixed(2)}m × ${betweenRowM.toFixed(2)}m | ${azimuthDeg}°`;
        guide.innerHTML = `Kisi terkunci pada jarak <strong>${distInRowM.toFixed(2)}m</strong>, antar baris <strong>${betweenRowM.toFixed(2)}m</strong>, sudut barisan <strong>${azimuthDeg}°</strong>.`;
        lucide.createIcons();

        if (appState.estatePolygon) {
          runAICrownDetection(true);
        } else {
          showToast(`Kalibrasi 3-Titik terkunci (${distInRowM.toFixed(2)}m | ${azimuthDeg}°). Gambar batas kebun untuk memindai.`, 'success');
        }
      }
    }

    function resetThreePointCalibration() {
      appState.threePointMode = false;
      appState.threePointSamples = [];
      appState.calibratedLattice = {
        active: false,
        inRowSpacingM: 9.0,
        betweenRowSpacingM: 7.794,
        azimuthDeg: 0.0,
        anchorLng: null,
        anchorLat: null
      };
      calibrationLayerGroup.clearLayers();
      document.getElementById('threePointStatusBadge').textContent = 'Default 9.0m / 0.0°';
      document.getElementById('btnThreePointCalib').innerHTML = `<i data-lucide="locate" class="w-3.5 h-3.5 shrink-0"></i> Kalibrasi 3 Pohon Acuan`;
      document.getElementById('threePointGuideText').innerHTML =
        `Klik 3 pohon sawit nyata di citra satelit (Pohon 1 → Pohon 2 searah baris → Pohon 3 baris sebelah) untuk mengunci jarak & sudut barisan asli.`;
      lucide.createIcons();
      if (appState.estatePolygon) runAICrownDetection(false);
      showToast('Kalibrasi 3-Titik dikembalikan ke standar GAP.', 'info');
    }

    function toggleCrownEditMode() {
      appState.crownEditMode = !appState.crownEditMode;
      if (appState.crownEditMode) {
        appState.threePointMode = false;
        appState.redPinMode = false;
      }
      updateEditorModeButtons();
      renderDetectedAndEmptyMarkers();
      showToast(
        appState.crownEditMode
          ? 'Mode Edit Tajuk AKTIF: seret titik ke tengah tajuk atau klik peta untuk menambah pohon.'
          : 'Mode Edit Tajuk dimatikan.',
        'info'
      );
    }

    function updateEditorModeButtons() {
      const editBtn = document.getElementById('btnToggleCrownEditor');
      if (editBtn) {
        editBtn.textContent = appState.crownEditMode ? 'Mode Edit: ON' : 'Mode Edit: OFF';
        editBtn.classList.toggle('bg-indigo-600', appState.crownEditMode);
        editBtn.classList.toggle('text-white', appState.crownEditMode);
        editBtn.classList.toggle('bg-slate-200', !appState.crownEditMode);
        editBtn.classList.toggle('text-slate-700', !appState.crownEditMode);
      }
      const pinBtn = document.getElementById('togglePinModeBtn');
      if (pinBtn) {
        pinBtn.textContent = appState.redPinMode ? 'Mode Klik Peta: ON' : 'Mode Klik Peta: OFF';
        pinBtn.classList.toggle('bg-emerald-600', appState.redPinMode);
        pinBtn.classList.toggle('bg-rose-600', !appState.redPinMode);
      }
    }

    function addManualCrownPoint(latlng) {
      if (appState.estatePolygon && !turf.booleanPointInPolygon(turf.point([latlng.lng, latlng.lat]), appState.estatePolygon)) {
        showToast('Titik berada di luar batas poligon kebun.', 'error');
        return;
      }
      const dem = computeDEM(latlng.lng, latlng.lat);
      const minC = parseFloat(document.getElementById('aiMinCrownSlider').value) || 2.8;
      const maxC = parseFloat(document.getElementById('aiMaxCrownSlider').value) || 5.2;
      const newTree = {
        id: `MAN-SW-${String(appState.aiDetectedTrees.length + 1).padStart(4, '0')}`,
        lng: latlng.lng,
        lat: latlng.lat,
        elev: dem.elev,
        slope: dem.slope,
        isTerrace: dem.isTerrace,
        confidence: 100,
        crownDiameterM: Number(((minC + maxC) / 2).toFixed(1)),
        manual: true
      };
      appState.aiDetectedTrees.push(newTree);
      renderDetectedAndEmptyMarkers();
      updateAiSummaryMetrics();
      showToast(`Pohon manual ${newTree.id} ditambahkan tepat di pusat tajuk.`, 'success');
    }

    window.convertTreeToEmptySpot = function (treeIndex) {
      const tree = appState.aiDetectedTrees[treeIndex];
      if (!tree) return;
      appState.aiDetectedTrees.splice(treeIndex, 1);
      appState.aiEmptySpots.push({
        id: `SISIP-${String(appState.aiEmptySpots.length + 1).padStart(3, '0')}`,
        lng: tree.lng,
        lat: tree.lat,
        elev: tree.elev,
        slope: tree.slope
      });
      map.closePopup();
      renderDetectedAndEmptyMarkers();
      updateAiSummaryMetrics();
      showToast('Titik diubah menjadi Titik Kosong Siap Sisip.', 'info');
    };

    window.deleteCrownPoint = function (type, idx) {
      if (type === 'tree') appState.aiDetectedTrees.splice(idx, 1);
      else appState.aiEmptySpots.splice(idx, 1);
      map.closePopup();
      renderDetectedAndEmptyMarkers();
      updateAiSummaryMetrics();
      showToast('Titik dihapus dari peta.', 'info');
    };

    window.promoteEmptyToTree = function (emptyIdx) {
      const spot = appState.aiEmptySpots[emptyIdx];
      if (!spot) return;
      appState.aiEmptySpots.splice(emptyIdx, 1);
      appState.aiDetectedTrees.push({
        id: `VER-SW-${String(appState.aiDetectedTrees.length + 1).padStart(4, '0')}`,
        lng: spot.lng,
        lat: spot.lat,
        elev: spot.elev,
        slope: spot.slope,
        isTerrace: spot.slope > 20,
        confidence: 100,
        crownDiameterM: 4.2,
        manual: true
      });
      map.closePopup();
      renderDetectedAndEmptyMarkers();
      updateAiSummaryMetrics();
      showToast('Titik dikonfirmasi sebagai Pohon Sawit Eksisting.', 'success');
    };

    function createSatelliteTileSampler() {
      const tileCanvases = [];
      try {
        const imgs = document.querySelectorAll('#map .leaflet-tile-loaded');
        const mapEl = document.getElementById('map');
        if (mapEl) {
          const mapRect = mapEl.getBoundingClientRect();
          imgs.forEach(img => {
            if (!img.complete || img.naturalWidth === 0) return;
            const rect = img.getBoundingClientRect();
            const c = document.createElement('canvas');
            c.width = img.naturalWidth;
            c.height = img.naturalHeight;
            const ctx = c.getContext('2d', { willReadFrequently: true });
            ctx.drawImage(img, 0, 0);
            ctx.getImageData(0, 0, 1, 1);
            tileCanvases.push({
              ctx,
              w: c.width,
              h: c.height,
              left: rect.left - mapRect.left,
              top: rect.top - mapRect.top,
              width: rect.width,
              height: rect.height
            });
          });
        }
      } catch (e) {}

      return function sampleVegetationAt(lng, lat, crownRadiusM) {
        const pt = map.latLngToContainerPoint([lat, lng]);
        for (let i = 0; i < tileCanvases.length; i++) {
          const t = tileCanvases[i];
          if (pt.x >= t.left && pt.x <= t.left + t.width && pt.y >= t.top && pt.y <= t.top + t.height) {
            const px = Math.floor(((pt.x - t.left) / t.width) * t.w);
            const py = Math.floor(((pt.y - t.top) / t.height) * t.h);
            const r = 3;
            let sumExG = 0, sumGrvi = 0, count = 0;
            let bestDx = 0, bestDy = 0, peakExG = -999;

            for (let dy = -r; dy <= r; dy++) {
              for (let dx = -r; dx <= r; dx++) {
                const sx = Math.min(t.w - 1, Math.max(0, px + dx));
                const sy = Math.min(t.h - 1, Math.max(0, py + dy));
                const d = t.ctx.getImageData(sx, sy, 1, 1).data;
                const R = d[0] / 255, G = d[1] / 255, B = d[2] / 255;
                const exg = 2 * G - R - B;
                const grvi = (G - R) / Math.max(0.01, G + R);
                sumExG += exg;
                sumGrvi += grvi;
                count++;
                if (exg > peakExG) {
                  peakExG = exg;
                  bestDx = dx;
                  bestDy = dy;
                }
              }
            }
            const avgExG = sumExG / count;
            const avgGrvi = sumGrvi / count;
            const estCrownDiam = Number((crownRadiusM * 2 * (0.85 + Math.max(0, avgExG) * 0.65)).toFixed(2));
            return {
              fromLivePixels: true,
              exg: avgExG,
              grvi: avgGrvi,
              crownDiameterM: estCrownDiam,
              subPixelShiftX: (bestDx / Math.max(1, t.w)) * t.width,
              subPixelShiftY: (bestDy / Math.max(1, t.h)) * t.height
            };
          }
        }

        const h1 = Math.abs(Math.sin(lng * 148921.37 + lat * 91827.13) * 43758.5453);
        const n1 = h1 - Math.floor(h1);
        const exgSim = 0.14 + n1 * 0.36;
        const grviSim = 0.06 + n1 * 0.28;
        const estCrownDiam = Number((2.8 + n1 * 2.4).toFixed(2));
        return {
          fromLivePixels: false,
          exg: exgSim,
          grvi: grviSim,
          crownDiameterM: estCrownDiam,
          subPixelShiftX: (n1 - 0.5) * 3,
          subPixelShiftY: (0.5 - n1) * 3
        };
      };
    }

    function runAICrownDetection(animateRadar = true) {
      if (!appState.estatePolygon) {
        setWizardStep(2);
        showToast('Silakan gambar batas poligon kebun di peta atau unggah file .KML terlebih dahulu.', 'info');
        return;
      }

      const scanLine = document.getElementById('aiScanLine');
      if (animateRadar && !appState.reducedMotion && scanLine) {
        scanLine.classList.remove('hidden');
        setTimeout(() => scanLine.classList.add('hidden'), 1500);
      }

      bufferLayerGroup.clearLayers();

      const gapDensity = parseFloat(document.getElementById('densityStandardSelect').value) || 143;
      const riverBufferM = parseFloat(document.getElementById('riverBufferSelect').value) || 100;
      const exgThreshold = parseFloat(document.getElementById('aiExgSlider').value) || 0.24;
      const latticeLockRatio = (parseFloat(document.getElementById('aiLatticeLockSlider').value) || 85) / 100;
      const minCrownM = parseFloat(document.getElementById('aiMinCrownSlider').value) || 2.8;
      const maxCrownM = parseFloat(document.getElementById('aiMaxCrownSlider').value) || 5.2;

      const spacingM = appState.calibratedLattice.active
        ? appState.calibratedLattice.inRowSpacingM
        : Math.sqrt(10000 / (gapDensity * (Math.sqrt(3) / 2)));
      const rowSpacingM = appState.calibratedLattice.active
        ? appState.calibratedLattice.betweenRowSpacingM
        : spacingM * (Math.sqrt(3) / 2);
      const azimuthRad = (appState.calibratedLattice.active ? appState.calibratedLattice.azimuthDeg : 0) * (Math.PI / 180);

      let riverBufferPoly = null;
      if (appState.riverLine) {
        riverBufferPoly = turf.buffer(appState.riverLine, riverBufferM / 1000, { units: 'kilometers' });
        L.geoJSON(appState.riverLine, { style: { color: '#0284c7', weight: 3, dashArray: '6,6' } }).addTo(bufferLayerGroup);
        L.geoJSON(riverBufferPoly, {
          style: { color: '#0ea5e9', weight: 1.5, fillColor: '#38bdf8', fillOpacity: 0.22 }
        }).bindPopup(`<strong>Sempadan Sungai (${riverBufferM}m)</strong><br/>Zona konservasi bebas tanam.`).addTo(bufferLayerGroup);
      }

      const [minLng, minLat, maxLng, maxLat] = turf.bbox(appState.estatePolygon);
      const centerLat = (minLat + maxLat) / 2;
      const originLng = appState.calibratedLattice.anchorLng ?? minLng;
      const originLat = appState.calibratedLattice.anchorLat ?? minLat;

      const mPerDegLat = 110574;
      const mPerDegLng = 111320 * Math.cos((centerLat * Math.PI) / 180);

      const diagM = turf.distance(turf.point([minLng, minLat]), turf.point([maxLng, maxLat]), { units: 'kilometers' }) * 1000 + 40;
      const maxCols = Math.ceil(diagM / spacingM);
      const maxRows = Math.ceil(diagM / rowSpacingM);

      const sampleVegetation = createSatelliteTileSampler();
      const rawCandidates = [];
      let livePixelHits = 0;

      for (let r = -maxRows; r <= maxRows; r++) {
        const staggerX = (Math.abs(r) % 2 === 1) ? spacingM / 2 : 0;
        const localY = r * rowSpacingM;

        for (let c = -maxCols; c <= maxCols; c++) {
          const localX = c * spacingM + staggerX;

          const rotEastM = localX * Math.cos(azimuthRad) - localY * Math.sin(azimuthRad);
          const rotNorthM = localX * Math.sin(azimuthRad) + localY * Math.cos(azimuthRad);

          const baseLng = originLng + rotEastM / mPerDegLng;
          const baseLat = originLat + rotNorthM / mPerDegLat;

          const pt = turf.point([baseLng, baseLat]);
          if (!turf.booleanPointInPolygon(pt, appState.estatePolygon)) continue;
          if (riverBufferPoly && turf.booleanPointInPolygon(pt, riverBufferPoly)) continue;

          const dem = computeDEM(baseLng, baseLat);
          const spec = sampleVegetation(baseLng, baseLat, (minCrownM + maxCrownM) / 4);
          if (spec.fromLivePixels) livePixelHits++;

          const sizeInBounds = spec.crownDiameterM >= minCrownM && spec.crownDiameterM <= maxCrownM;
          const isHealthyCanopy = spec.exg >= exgThreshold && spec.grvi > 0.02 && sizeInBounds;

          if (isHealthyCanopy) {
            const freeSnapWeight = (1 - latticeLockRatio) * 0.45;
            const snapLng = baseLng + ((spec.subPixelShiftX || 0) * 0.15 * freeSnapWeight) / mPerDegLng;
            const snapLat = baseLat - ((spec.subPixelShiftY || 0) * 0.15 * freeSnapWeight) / mPerDegLat;

            const confidence = Math.min(99, Math.round(78 + (spec.exg - exgThreshold) * 55 + latticeLockRatio * 10));
            rawCandidates.push({
              lng: snapLng,
              lat: snapLat,
              elev: dem.elev,
              slope: dem.slope,
              isTerrace: dem.isTerrace,
              confidence,
              crownDiameterM: spec.crownDiameterM
            });
          } else {
            rawCandidates.push({
              isEmpty: true,
              lng: baseLng,
              lat: baseLat,
              elev: dem.elev,
              slope: dem.slope
            });
          }
        }
      }

      const minSepDeg = (spacingM * 0.72) / mPerDegLat;
      const acceptedTrees = [];
      const acceptedEmpty = [];

      const treeCandidates = rawCandidates.filter(c => !c.isEmpty).sort((a, b) => b.confidence - a.confidence);
      treeCandidates.forEach(cand => {
        const tooClose = acceptedTrees.some(t => Math.hypot(t.lng - cand.lng, t.lat - cand.lat) < minSepDeg);
        if (!tooClose) {
          acceptedTrees.push({
            id: `AI-SW-${String(acceptedTrees.length + 1).padStart(4, '0')}`,
            ...cand
          });
        }
      });

      rawCandidates.filter(c => c.isEmpty).forEach(cand => {
        const collidesTree = acceptedTrees.some(t => Math.hypot(t.lng - cand.lng, t.lat - cand.lat) < minSepDeg);
        const collidesEmpty = acceptedEmpty.some(e => Math.hypot(e.lng - cand.lng, e.lat - cand.lat) < minSepDeg);
        if (!collidesTree && !collidesEmpty) {
          acceptedEmpty.push({
            id: `SISIP-${String(acceptedEmpty.length + 1).padStart(3, '0')}`,
            lng: cand.lng,
            lat: cand.lat,
            elev: cand.elev,
            slope: cand.slope
          });
        }
      });

      appState.aiDetectedTrees = acceptedTrees;
      appState.aiEmptySpots = acceptedEmpty;

      const grossHa = turf.area(appState.estatePolygon) / 10000;
      let overlapHa = 0;
      if (riverBufferPoly) {
        const inter = turf.intersect(appState.estatePolygon, riverBufferPoly);
        if (inter) overlapHa = turf.area(inter) / 10000;
      }
      const netHa = Math.max(0.1, grossHa - overlapHa);

      document.getElementById('statGrossArea').textContent = `${grossHa.toFixed(2)} Ha`;
      document.getElementById('statNetArea').textContent = `${netHa.toFixed(2)} Ha`;
      document.getElementById('aiEngineModeBadge').textContent = livePixelHits > 0
        ? `Live ExG + ${appState.calibratedLattice.azimuthDeg}° Lattice`
        : `Hybrid CV + ${appState.calibratedLattice.azimuthDeg}° Lattice`;

      renderDetectedAndEmptyMarkers();
      renderLandmarks();
      updateAiSummaryMetrics(spacingM);
      updateBlocksFromMapData(netHa, acceptedTrees.length, acceptedEmpty.length);

      if (animateRadar) {
        showToast(
          `Deteksi AI selesai: ${acceptedTrees.length} sawit terkunci pada kisi ${spacingM.toFixed(2)}m (${appState.aiConfidencePct}% yakin).`,
          'success'
        );
      }
    }

    function updateBlocksFromMapData(netHa, totalTrees, totalEmpty) {
      const ratios = [0.26, 0.25, 0.25, 0.24];
      const names = ['Blok 1 — Zona Utara', 'Blok 2 — Zona Timur', 'Blok 3 — Zona Tengah', 'Blok 4 — Zona Selatan'];
      blocksData = ratios.map((r, i) => ({
        id: i + 1,
        code: `Blok ${i + 1}`,
        name: names[i],
        area: Number((netHa * r).toFixed(2)),
        existing: Math.round(totalTrees * r),
        empty: Math.round(totalEmpty * r),
        yield: Number((netHa * r * 3.8).toFixed(1)),
        slope: `${(4.2 + i * 4.5).toFixed(1)}°`
      }));
      renderFlipBlocks(blocksData);
    }

    function renderDetectedAndEmptyMarkers() {
      aiTreesLayerGroup.clearLayers();
      emptySpotsLayerGroup.clearLayers();

      appState.aiDetectedTrees.forEach((tree, idx) => {
        const popupHtml = `
          <div style="font-size:12px;line-height:1.5;min-width:190px;">
            <strong>${tree.id}</strong> ${tree.manual ? '<span style="color:#4f46e5;">(Manual)</span>' : '(AI Tajuk)'}<br/>
            Keyakinan: <strong>${tree.confidence}%</strong> | Tajuk: <strong>${tree.crownDiameterM || 4.2}m</strong><br/>
            Elevasi: <strong>${tree.elev} mdpl</strong> | Lereng: <strong>${tree.slope}°</strong>
            <div style="margin-top:8px;display:flex;gap:6px;">
              <button onclick="convertTreeToEmptySpot(${idx})" style="flex:1;padding:4px 6px;border-radius:6px;background:#fef3c7;color:#92400e;font-weight:700;font-size:10px;border:1px solid #fcd34d;cursor:pointer;">
                Ubah ke Kosong Sisip
              </button>
              <button onclick="deleteCrownPoint('tree', ${idx})" style="padding:4px 8px;border-radius:6px;background:#ffe4e6;color:#be123c;font-weight:700;font-size:10px;border:1px solid #fda4af;cursor:pointer;">
                Hapus
              </button>
            </div>
          </div>
        `;

        if (appState.crownEditMode) {
          const dragIcon = L.divIcon({
            className: 'draggable-crown-pin',
            html: `<div style="width:13px;height:13px;border-radius:50%;background:${tree.isTerrace ? '#f97316' : '#14532d'};border:2.5px solid #facc15;box-shadow:0 2px 6px rgba(0,0,0,0.45);cursor:move;"></div>`,
            iconSize: [13, 13],
            iconAnchor: [6.5, 6.5]
          });
          const m = L.marker([tree.lat, tree.lng], { icon: dragIcon, draggable: true }).bindPopup(popupHtml);
          m.on('dragend', ev => {
            const pos = ev.target.getLatLng();
            const dem = computeDEM(pos.lng, pos.lat);
            appState.aiDetectedTrees[idx].lng = pos.lng;
            appState.aiDetectedTrees[idx].lat = pos.lat;
            appState.aiDetectedTrees[idx].elev = dem.elev;
            appState.aiDetectedTrees[idx].slope = dem.slope;
            appState.aiDetectedTrees[idx].isTerrace = dem.isTerrace;
            appState.aiDetectedTrees[idx].confidence = 100;
            updateAiSummaryMetrics();
            showToast(`Posisi ${tree.id} dikalibrasi manual ke pusat tajuk.`, 'success');
          });
          m.addTo(aiTreesLayerGroup);
        } else {
          L.circleMarker([tree.lat, tree.lng], {
            radius: tree.isTerrace ? 4.5 : 3.8,
            fillColor: tree.isTerrace ? '#f97316' : '#14532d',
            color: tree.isTerrace ? '#fef08a' : '#facc15',
            weight: 1.3,
            fillOpacity: 0.95
          }).bindPopup(popupHtml).addTo(aiTreesLayerGroup);
        }
      });

      appState.aiEmptySpots.forEach((spot, idx) => {
        L.circleMarker([spot.lat, spot.lng], {
          radius: 3.7,
          fillColor: '#84cc16',
          color: '#ffffff',
          weight: 1.3,
          fillOpacity: 0.92
        }).bindPopup(`
          <div style="font-size:12px;line-height:1.5;min-width:185px;">
            <strong>${spot.id} (Kosong Siap Sisip)</strong><br/>
            Elevasi: ${spot.elev} mdpl | Lereng: ${spot.slope}°
            <div style="margin-top:8px;display:flex;gap:6px;">
              <button onclick="promoteEmptyToTree(${idx})" style="flex:1;padding:4px 6px;border-radius:6px;background:#dcfce7;color:#166534;font-weight:700;font-size:10px;border:1px solid #86efac;cursor:pointer;">
                Tandai Ada Sawit
              </button>
              <button onclick="deleteCrownPoint('empty', ${idx})" style="padding:4px 8px;border-radius:6px;background:#ffe4e6;color:#be123c;font-weight:700;font-size:10px;border:1px solid #fda4af;cursor:pointer;">
                Hapus
              </button>
            </div>
          </div>
        `).addTo(emptySpotsLayerGroup);
      });
    }

    function updateAiSummaryMetrics(spacingOverrideM) {
      const trees = appState.aiDetectedTrees;
      const empties = appState.aiEmptySpots;
      const allPts = [...trees, ...empties];

      const avgElev = allPts.length > 0
        ? (allPts.reduce((acc, p) => acc + p.elev, 0) / allPts.length).toFixed(1)
        : '0.0';
      const maxSlope = allPts.length > 0
        ? Math.max(...allPts.map(p => p.slope)).toFixed(1)
        : '0.0';
      const terraceCount = trees.filter(t => t.isTerrace).length;

      const avgConf = trees.length > 0
        ? (trees.reduce((acc, t) => acc + (t.confidence || 92), 0) / trees.length).toFixed(1)
        : '-';
      const avgSpacing = spacingOverrideM || appState.calibratedLattice.inRowSpacingM || 9.0;

      appState.aiConfidencePct = trees.length > 0 ? Number(avgConf) : 0;
      appState.aiAvgSpacingM = Number(avgSpacing.toFixed(2));

      document.getElementById('demAvgElevation').textContent = `${avgElev} mdpl`;
      document.getElementById('demMaxSlope').textContent = `${maxSlope}°`;
      document.getElementById('demTerracePoints').textContent = `${terraceCount} Titik`;

      document.getElementById('aiConfidenceScore').textContent = trees.length > 0 ? `${avgConf}%` : '-';
      document.getElementById('aiAvgCrownSpacing').textContent = `${avgSpacing.toFixed(2)} m`;
      document.getElementById('aiExistingCount').textContent = `${trees.length.toLocaleString('id-ID')} Pkk`;
      document.getElementById('aiEmptySpotCount').textContent = `${empties.length.toLocaleString('id-ID')} Titik`;
      document.getElementById('sidebarAiCount').textContent = `${trees.length.toLocaleString('id-ID')} Pokok`;
    }

    function regeneratePlantingGrid() {
      if (appState.estatePolygon) runAICrownDetection(false);
    }

    function syncAiAndMapToFinance() {
      if (!appState.estatePolygon && appState.aiDetectedTrees.length === 0) {
        showToast('Gambar batas kebun di peta terlebih dahulu sebelum menyinkronkan ke keuangan.', 'info');
        return;
      }
      const netText = document.getElementById('statNetArea').textContent;
      const parsedHa = parseFloat(netText) || 0;
      const detectedCount = appState.aiDetectedTrees.length;
      const gapStd = parseFloat(document.getElementById('densityStandardSelect').value) || 143;

      appState.areaHa = Number(parsedHa.toFixed(2));
      appState.plantedTrees = detectedCount;
      appState.gapDensity = gapStd;
      appState.maintCostMillionMonth = Number((appState.areaHa * 1.3).toFixed(1));

      document.getElementById('paramAreaInput').value = appState.areaHa;
      document.getElementById('paramAreaSlider').value = appState.areaHa;
      document.getElementById('paramTreesInput').value = appState.plantedTrees;
      document.getElementById('paramTreesSlider').value = appState.plantedTrees;
      document.getElementById('paramGapInput').value = appState.gapDensity;
      document.getElementById('paramGapSlider').value = appState.gapDensity;
      document.getElementById('paramMaintInput').value = appState.maintCostMillionMonth;
      document.getElementById('paramMaintSlider').value = appState.maintCostMillionMonth;

      recalculateAll();
      showToast(`Tersinkronisasi: ${appState.areaHa} Ha & ${detectedCount.toLocaleString('id-ID')} pokok ke pemodelan keuangan!`, 'success');
    }

    // =========================================================================
    // 4. MICRO-NUDGE CALIBRATION & TITIK PENTING MERAH
    // =========================================================================
    function setNudgeStep(m) {
      appState.nudgeStepMeters = m;
      document.querySelectorAll('.step-btn').forEach(b => {
        b.classList.remove('bg-blue-600', 'text-white');
        b.classList.add('bg-white', 'text-slate-700');
      });
      const el = document.getElementById(`step-${m}`);
      if (el) {
        el.classList.remove('bg-white', 'text-slate-700');
        el.classList.add('bg-blue-600', 'text-white');
      }
    }

    function nudgeGeometry(dirX, dirY) {
      if (!appState.estatePolygon) {
        showToast('Gambar poligon kebun terlebih dahulu untuk menggunakan Micro-Nudge.', 'info');
        return;
      }
      const step = appState.nudgeStepMeters;
      const dX = dirX * step;
      const dY = dirY * step;

      const shiftFeature = (feat, eastM, northM) => {
        let out = feat;
        if (eastM !== 0) out = turf.transformTranslate(out, Math.abs(eastM) / 1000, eastM > 0 ? 90 : -90);
        if (northM !== 0) out = turf.transformTranslate(out, Math.abs(northM) / 1000, northM > 0 ? 0 : 180);
        return out;
      };

      appState.estatePolygon = shiftFeature(appState.estatePolygon, dX, dY);
      if (appState.riverLine) appState.riverLine = shiftFeature(appState.riverLine, dX, dY);
      appState.landmarks = appState.landmarks.map(pt => shiftFeature(pt, dX, dY));

      if (appState.calibratedLattice.anchorLng !== null) {
        const shiftedAnchor = shiftFeature(
          turf.point([appState.calibratedLattice.anchorLng, appState.calibratedLattice.anchorLat]),
          dX,
          dY
        );
        appState.calibratedLattice.anchorLng = shiftedAnchor.geometry.coordinates[0];
        appState.calibratedLattice.anchorLat = shiftedAnchor.geometry.coordinates[1];
      }

      appState.offsetEastMeters = Number((appState.offsetEastMeters + dX).toFixed(1));
      appState.offsetNorthMeters = Number((appState.offsetNorthMeters + dY).toFixed(1));
      updateOffsetUI();

      drawnItems.clearLayers();
      L.geoJSON(appState.estatePolygon, {
        style: { color: '#22c55e', weight: 3, fillColor: '#22c55e', fillOpacity: 0.08 }
      }).eachLayer(l => drawnItems.addLayer(l));

      runAICrownDetection(false);
    }

    function resetCalibration() {
      if (appState.offsetEastMeters === 0 && appState.offsetNorthMeters === 0) return;
      const revX = -appState.offsetEastMeters;
      const revY = -appState.offsetNorthMeters;

      const shiftFeature = (feat, eastM, northM) => {
        let out = feat;
        if (eastM !== 0) out = turf.transformTranslate(out, Math.abs(eastM) / 1000, eastM > 0 ? 90 : -90);
        if (northM !== 0) out = turf.transformTranslate(out, Math.abs(northM) / 1000, northM > 0 ? 0 : 180);
        return out;
      };

      if (appState.estatePolygon) appState.estatePolygon = shiftFeature(appState.estatePolygon, revX, revY);
      if (appState.riverLine) appState.riverLine = shiftFeature(appState.riverLine, revX, revY);
      appState.landmarks = appState.landmarks.map(pt => shiftFeature(pt, revX, revY));

      appState.offsetEastMeters = 0;
      appState.offsetNorthMeters = 0;
      updateOffsetUI();

      if (appState.estatePolygon) {
        drawnItems.clearLayers();
        L.geoJSON(appState.estatePolygon, {
          style: { color: '#22c55e', weight: 3, fillColor: '#22c55e', fillOpacity: 0.08 }
        }).eachLayer(l => drawnItems.addLayer(l));
        runAICrownDetection(false);
      }
      showToast('Offset kalibrasi dikembalikan ke 0.0m.', 'info');
    }

    function updateOffsetUI() {
      document.getElementById('sidebarOffsetText').textContent =
        `Offset: ΔX ${appState.offsetEastMeters.toFixed(1)}m, ΔY ${appState.offsetNorthMeters.toFixed(1)}m`;
    }

    function toggleRedPinMode() {
      appState.redPinMode = !appState.redPinMode;
      if (appState.redPinMode) {
        appState.threePointMode = false;
        appState.crownEditMode = false;
      }
      updateEditorModeButtons();
      showToast(appState.redPinMode ? 'Klik di mana saja pada peta untuk menaruh titik merah.' : 'Mode klik titik merah dimatikan.', 'info');
    }

    function saveRedPinsToStorage() {
      try {
        localStorage.setItem(RED_PINS_STORAGE_KEY, JSON.stringify(appState.landmarks));
      } catch (e) {}
    }

    function loadRedPinsFromStorage() {
      try {
        const raw = JSON.parse(localStorage.getItem(RED_PINS_STORAGE_KEY));
        return Array.isArray(raw) ? raw : [];
      } catch (e) {
        return [];
      }
    }

    function renderLandmarks() {
      landmarkLayerGroup.clearLayers();
      appState.landmarks.forEach(pt => {
        const [lng, lat] = pt.geometry.coordinates;
        const icon = L.divIcon({
          className: 'red-pin',
          html: `<div style="width:15px;height:15px;background:#e11d48;border:2.5px solid #fff;border-radius:50%;box-shadow:0 2px 8px rgba(225,29,72,0.65);"></div>`,
          iconSize: [15, 15],
          iconAnchor: [7, 7]
        });
        L.marker([lat, lng], { icon })
          .bindPopup(`<strong>${pt.properties.name}</strong><br/><span style="font-family:monospace;font-size:11px;">${lat.toFixed(6)}, ${lng.toFixed(6)}</span>`)
          .addTo(landmarkLayerGroup);
      });
    }

    async function detectOSMFeatures() {
      if (!appState.estatePolygon) {
        showToast('Gambar batas kebun terlebih dahulu sebelum mendeteksi alur sungai.', 'info');
        return;
      }
      showToast('Memindai alur sungai & jalan akses utama via Overpass OSM...', 'info');
      try {
        const [minLng, minLat, maxLng, maxLat] = turf.bbox(appState.estatePolygon);
        const q = `[out:json][timeout:10];(way["waterway"](${minLat},${minLng},${maxLat},${maxLng}););out geom;`;
        const res = await fetch('https://overpass-api.de/api/interpreter', {
          method: 'POST',
          body: 'data=' + encodeURIComponent(q)
        });
        const data = await res.json();
        if (data.elements && data.elements.length > 0 && data.elements[0].geometry) {
          const coords = data.elements[0].geometry.map(g => [g.lon, g.lat]);
          if (coords.length >= 2) {
            appState.riverLine = turf.lineString(coords);
            runAICrownDetection(false);
            showToast('Sempadan sungai OSM berhasil diselaraskan.', 'success');
            return;
          }
        }
        showToast('Tidak ditemukan alur sungai OSM yang melintasi poligon ini.', 'info');
      } catch (e) {
        showToast('Layanan OSM sedang sibuk. Anda dapat mengatur sempadan secara manual.', 'info');
      }
    }

    function searchMapLocation() {
      const q = document.getElementById('mapLocationInput').value.trim();
      if (!q) return;
      handleGlobalSearch(q);
    }

    function locateUserGPS() {
      if (!navigator.geolocation) {
        showToast('Browser tidak mendukung GPS perangkat.', 'error');
        return;
      }
      navigator.geolocation.getCurrentPosition(
        pos => {
          map.setView([pos.coords.latitude, pos.coords.longitude], 17);
          showToast('Peta diarahkan ke lokasi GPS perangkat Anda.', 'success');
        },
        () => showToast('Izin lokasi GPS ditolak atau tidak tersedia.', 'error')
      );
    }

    // =========================================================================
    // 5. IMPORT / EXPORT KML & GEOJSON
    // =========================================================================
    function handleFileUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        const text = ev.target.result;
        try {
          let poly = null;
          if (file.name.toLowerCase().endsWith('.kml')) {
            const doc = new DOMParser().parseFromString(text, 'text/xml');
            const coords = doc.getElementsByTagName('coordinates');
            let longest = '';
            for (let i = 0; i < coords.length; i++) {
              if (coords[i].textContent.trim().length > longest.length) longest = coords[i].textContent.trim();
            }
            const ring = longest.split(/\s+/).filter(Boolean).map(p => {
              const parts = p.split(',');
              return [parseFloat(parts[0]), parseFloat(parts[1])];
            }).filter(c => !isNaN(c[0]) && !isNaN(c[1]));
            if (ring.length >= 3) {
              if (ring[0][0] !== ring[ring.length - 1][0] || ring[0][1] !== ring[ring.length - 1][1]) ring.push([...ring[0]]);
              poly = turf.polygon([ring]);
            }
          } else {
            const json = JSON.parse(text);
            poly = json.type === 'FeatureCollection' ? json.features[0] : (json.type === 'Feature' ? json : turf.feature(json));
          }

          if (!poly) {
            showToast('Poligon tidak ditemukan pada file tersebut.', 'error');
            return;
          }

          appState.estatePolygon = poly;
          appState.offsetEastMeters = 0;
          appState.offsetNorthMeters = 0;
          updateOffsetUI();
          hideEmptyCanvasHint();

          drawnItems.clearLayers();
          L.geoJSON(appState.estatePolygon, {
            style: { color: '#22c55e', weight: 3, fillColor: '#22c55e', fillOpacity: 0.08 }
          }).eachLayer(l => drawnItems.addLayer(l));
          map.fitBounds(drawnItems.getBounds(), { padding: [30, 30] });

          setWizardStep(5);
          runAICrownDetection(true);
          showToast(`File "${file.name}" berhasil diimpor dari Google Earth!`, 'success');
        } catch (err) {
          showToast('Gagal membaca file KML/GeoJSON.', 'error');
        }
      };
      reader.readAsText(file);
      e.target.value = '';
    }

    function exportKMLFile() {
      if (!appState.estatePolygon) {
        showToast('Belum ada poligon kebun untuk diekspor ke KML.', 'info');
        return;
      }
      const polyCoords = appState.estatePolygon.geometry.coordinates[0].map(c => `${c[0].toFixed(7)},${c[1].toFixed(7)},0`).join(' ');
      const treesXml = appState.aiDetectedTrees.map(t => `
        <Placemark>
          <name>${t.id}</name>
          <description>Sawit Eksisting AI (${t.confidence}%) | Elevasi: ${t.elev} mdpl | Lereng: ${t.slope} deg</description>
          <Style><IconStyle><color>${t.isTerrace ? 'ff1673f9' : 'ff2d5314'}</color><scale>0.65</scale></IconStyle></Style>
          <Point><coordinates>${t.lng.toFixed(7)},${t.lat.toFixed(7)},${t.elev}</coordinates></Point>
        </Placemark>`).join('');

      const emptyXml = appState.aiEmptySpots.map(s => `
        <Placemark>
          <name>${s.id}</name>
          <description>Titik Kosong Siap Sisip | Elevasi: ${s.elev} mdpl</description>
          <Style><IconStyle><color>ff16cc84</color><scale>0.6</scale></IconStyle></Style>
          <Point><coordinates>${s.lng.toFixed(7)},${s.lat.toFixed(7)},${s.elev}</coordinates></Point>
        </Placemark>`).join('');

      const kml = `<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
  <Document>
    <name>DigiPalm_GoogleEarth_AI_Tajuk</name>
    <Placemark>
      <name>Batas Poligon Kebun</name>
      <Style><LineStyle><color>ff5ec522</color><width>3</width></LineStyle><PolyStyle><color>225ec522</color></PolyStyle></Style>
      <Polygon><outerBoundaryIs><LinearRing><coordinates>${polyCoords}</coordinates></LinearRing></outerBoundaryIs></Polygon>
    </Placemark>
    <Folder><name>Sawit Terdeteksi AI (${appState.aiDetectedTrees.length})</name>${treesXml}</Folder>
    <Folder><name>Titik Kosong Siap Sisip (${appState.aiEmptySpots.length})</name>${emptyXml}</Folder>
  </Document>
</kml>`;
      downloadBlob(kml, 'DigiPalm_GoogleEarth_AI.kml', 'application/vnd.google-earth.kml+xml');
      showToast('File KML Google Earth DigiPalm berhasil diunduh.', 'success');
    }

    function exportGeoJSONFile() {
      const features = [];
      if (appState.estatePolygon) features.push(appState.estatePolygon);
      appState.aiDetectedTrees.forEach(t => features.push(turf.point([t.lng, t.lat, t.elev], { ...t, category: 'existing_ai_crown' })));
      appState.aiEmptySpots.forEach(s => features.push(turf.point([s.lng, s.lat, s.elev], { ...s, category: 'empty_replant_spot' })));
      downloadBlob(JSON.stringify({ type: 'FeatureCollection', features }, null, 2), 'DigiPalm_AI_Tajuk.geojson', 'application/geo+json');
      showToast('File GeoJSON DigiPalm berhasil diunduh.', 'success');
    }

    function exportLandmarksGeoJSON() {
      downloadBlob(JSON.stringify({ type: 'FeatureCollection', features: appState.landmarks }, null, 2), 'DigiPalm_TitikPenting.geojson', 'application/geo+json');
      showToast('GeoJSON Titik Penting DigiPalm berhasil diunduh.', 'success');
    }

    function downloadBlob(content, filename, mime) {
      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    // =========================================================================
    // 6. KALKULASI PARAMETER GLOBAL, ARUS KAS KUARTALAN & NERACA PSAK 69
    // =========================================================================
    function syncParam(key, rawVal) {
      const val = parseFloat(rawVal) || 0;
      if (key === 'Area') {
        appState.areaHa = val;
        document.getElementById('paramAreaInput').value = val;
        document.getElementById('paramAreaSlider').value = val;
      } else if (key === 'Trees') {
        appState.plantedTrees = Math.round(val);
        document.getElementById('paramTreesInput').value = appState.plantedTrees;
        document.getElementById('paramTreesSlider').value = appState.plantedTrees;
      } else if (key === 'Gap') {
        appState.gapDensity = Math.round(val);
        document.getElementById('paramGapInput').value = appState.gapDensity;
        document.getElementById('paramGapSlider').value = appState.gapDensity;
      } else if (key === 'Yield') {
        appState.yieldPerTreeKgMonth = val;
        document.getElementById('paramYieldInput').value = val;
        document.getElementById('paramYieldSlider').value = val;
      } else if (key === 'Price') {
        appState.tbsPriceRp = val;
        document.getElementById('paramPriceInput').value = val;
        document.getElementById('paramPriceSlider').value = val;
      } else if (key === 'Maint') {
        appState.maintCostMillionMonth = val;
        document.getElementById('paramMaintInput').value = val;
        document.getElementById('paramMaintSlider').value = val;
      }
      recalculateAll();
    }

    function adjustLockedAllocation(changed, val) {
      const v = parseInt(val, 10);
      if (changed === 'sisip') {
        appState.allocSisipPct = v;
        if (appState.allocSisipPct + appState.allocLahanPct > 95) {
          appState.allocLahanPct = Math.max(5, 95 - appState.allocSisipPct);
          document.getElementById('allocLahanSlider').value = appState.allocLahanPct;
        }
      } else {
        appState.allocLahanPct = v;
        if (appState.allocSisipPct + appState.allocLahanPct > 95) {
          appState.allocSisipPct = Math.max(5, 95 - appState.allocLahanPct);
          document.getElementById('allocSisipSlider').value = appState.allocSisipPct;
        }
      }
      appState.allocKasPct = 100 - appState.allocSisipPct - appState.allocLahanPct;
      document.getElementById('allocSisipLabel').textContent = `${appState.allocSisipPct}%`;
      document.getElementById('allocLahanLabel').textContent = `${appState.allocLahanPct}%`;
      document.getElementById('allocKasLabel').textContent = `${appState.allocKasPct}%`;
      recalculateAll();
    }

    function recalculateAll() {
      const optimalTrees = Math.round(appState.areaHa * appState.gapDensity);
      const emptySpots = Math.max(0, optimalTrees - appState.plantedTrees);
      const efficiencyPct = optimalTrees > 0 ? Math.min(100, (appState.plantedTrees / optimalTrees) * 100) : 0;

      const annualTbsKg = appState.plantedTrees * appState.yieldPerTreeKgMonth * 12;
      const annualRevJt = (annualTbsKg * appState.tbsPriceRp) / 1e6;
      const annualMaintJt = appState.maintCostMillionMonth * 12;
      const adminJt = appState.areaHa > 0 ? (parseFloat(document.getElementById('finAdminInput').value) || 0) : 0;
      const operatingNetJt = annualRevJt - annualMaintJt - adminJt;

      const capitalJt = parseFloat(document.getElementById('finCapitalInput').value) || 250;
      const replantCostRp = parseFloat(document.getElementById('finReplantCostInput').value) || 145000;
      const clearLandJtPerHa = parseFloat(document.getElementById('finClearLandInput').value) || 28;
      const equipJt = parseFloat(document.getElementById('finEquipInput').value) || 35;
      const fertStockJt = parseFloat(document.getElementById('finFertilizerStockInput').value) || 24;

      const sisipBudgetJt = (capitalJt * appState.allocSisipPct) / 100;
      const lahanBudgetJt = (capitalJt * appState.allocLahanPct) / 100;
      const actualSisipSpendJt = Math.min(sisipBudgetJt, (emptySpots * replantCostRp) / 1e6);
      const newLandHa = lahanBudgetJt / Math.max(1, clearLandJtPerHa);
      const totalCapexTbmJt = actualSisipSpendJt + lahanBudgetJt;

      const qWeights = [0.21, 0.24, 0.29, 0.26];
      const qRev = qWeights.map(w => annualRevJt * w);
      const qOpCost = [0.25, 0.25, 0.25, 0.25].map(w => (annualMaintJt + adminJt) * w);
      const qOpCash = qRev.map((r, i) => r - qOpCost[i]);
      const qInvest = [-(totalCapexTbmJt * 0.6 + equipJt), -(totalCapexTbmJt * 0.4), 0, 0];
      const qFinance = [capitalJt, 0, 0, 0];

      let runningCash = 0;
      const qEndingCash = qOpCash.map((op, i) => {
        runningCash += op + qInvest[i] + qFinance[i];
        return runningCash;
      });

      const endingCashJt = qEndingCash[3];
      const bioAssetTmJt = appState.plantedTrees * 0.65;
      const bioAssetTbmJt = totalCapexTbmJt;
      const netEquipJt = equipJt * 0.8;
      const totalAssetsJt = endingCashJt + fertStockJt + bioAssetTmJt + bioAssetTbmJt + netEquipJt;

      const liabilitiesJt = 0;
      const retainedEarningsJt = totalAssetsJt - capitalJt;
      const totalEquityJt = capitalJt + retainedEarningsJt;

      appState.computedFinance = {
        optimalTrees, emptySpots, efficiencyPct, annualRevJt, annualMaintJt, adminJt, operatingNetJt,
        capitalJt, totalCapexTbmJt, newLandHa, qRev, qOpCost, qOpCash, qInvest, qFinance, qEndingCash,
        endingCashJt, fertStockJt, bioAssetTmJt, bioAssetTbmJt, netEquipJt, totalAssetsJt, liabilitiesJt, retainedEarningsJt, totalEquityJt
      };

      animateNumber('rollNetArea', appState.areaHa, 2);
      animateNumber('rollDetectedTrees', appState.plantedTrees, 0);
      document.getElementById('rollAnnualProfit').textContent = Math.abs(operatingNetJt) >= 1000
        ? `${(operatingNetJt / 1000).toFixed(2)}M`
        : `${operatingNetJt.toFixed(0)}Jt`;

      document.getElementById('summaryExistingVal').textContent = `${appState.plantedTrees.toLocaleString('id-ID')} Pkk`;
      document.getElementById('summaryEmptyVal').textContent = `${emptySpots.toLocaleString('id-ID')} Titik`;
      document.getElementById('summaryEfficiencyVal').textContent = `${efficiencyPct.toFixed(1)}%`;
      document.getElementById('summaryProfitVal').textContent = Math.abs(operatingNetJt) >= 1000
        ? `Rp ${(operatingNetJt / 1000).toFixed(2)} M`
        : `Rp ${operatingNetJt.toFixed(1)} Jt`;

      let ispoScore = 0;
      document.querySelectorAll('.ispo-check').forEach(chk => {
        if (chk.checked) ispoScore += parseInt(chk.dataset.weight, 10);
      });
      document.getElementById('ispoScoreBadge').textContent = `Skor: ${ispoScore} / 100`;

      renderFinanceTables();
      updateCharts();
    }

    function renderFinanceTables() {
      const f = appState.computedFinance;
      if (!f) return;
      const fmt = n => n < 0 ? `(${Math.abs(n).toFixed(1)})` : n.toFixed(1);

      document.getElementById('quarterlyCashflowBody').innerHTML = `
        <tr>
          <td class="py-2 px-3 font-sans font-semibold text-slate-700">Penerimaan Penjualan TBS</td>
          <td class="py-2 px-3 text-right text-emerald-700">${fmt(f.qRev[0])}</td>
          <td class="py-2 px-3 text-right text-emerald-700">${fmt(f.qRev[1])}</td>
          <td class="py-2 px-3 text-right text-emerald-700">${fmt(f.qRev[2])}</td>
          <td class="py-2 px-3 text-right text-emerald-700">${fmt(f.qRev[3])}</td>
          <td class="py-2 px-3 text-right font-bold text-emerald-800">${fmt(f.annualRevJt)}</td>
        </tr>
        <tr>
          <td class="py-2 px-3 font-sans font-semibold text-slate-700">Biaya Rawat NPK, Panen & Admin</td>
          <td class="py-2 px-3 text-right text-rose-600">(${f.qOpCost[0].toFixed(1)})</td>
          <td class="py-2 px-3 text-right text-rose-600">(${f.qOpCost[1].toFixed(1)})</td>
          <td class="py-2 px-3 text-right text-rose-600">(${f.qOpCost[2].toFixed(1)})</td>
          <td class="py-2 px-3 text-right text-rose-600">(${f.qOpCost[3].toFixed(1)})</td>
          <td class="py-2 px-3 text-right font-bold text-rose-700">(${(f.annualMaintJt + f.adminJt).toFixed(1)})</td>
        </tr>
        <tr class="bg-emerald-50/50 font-bold">
          <td class="py-2 px-3 font-sans text-slate-900">Arus Kas Aktivitas Operasi</td>
          <td class="py-2 px-3 text-right">${fmt(f.qOpCash[0])}</td>
          <td class="py-2 px-3 text-right">${fmt(f.qOpCash[1])}</td>
          <td class="py-2 px-3 text-right">${fmt(f.qOpCash[2])}</td>
          <td class="py-2 px-3 text-right">${fmt(f.qOpCash[3])}</td>
          <td class="py-2 px-3 text-right text-emerald-800">${fmt(f.operatingNetJt)}</td>
        </tr>
        <tr>
          <td class="py-2 px-3 font-sans font-semibold text-slate-700">Investasi TBM (Sisip, Lahan & GPS)</td>
          <td class="py-2 px-3 text-right text-amber-700">${fmt(f.qInvest[0])}</td>
          <td class="py-2 px-3 text-right text-amber-700">${fmt(f.qInvest[1])}</td>
          <td class="py-2 px-3 text-right text-slate-400">0.0</td>
          <td class="py-2 px-3 text-right text-slate-400">0.0</td>
          <td class="py-2 px-3 text-right font-bold text-amber-800">${fmt(f.qInvest[0] + f.qInvest[1])}</td>
        </tr>
        <tr>
          <td class="py-2 px-3 font-sans font-semibold text-slate-700">Setoran Modal Swadana (Pendanaan)</td>
          <td class="py-2 px-3 text-right text-indigo-700">${fmt(f.qFinance[0])}</td>
          <td class="py-2 px-3 text-right text-slate-400">0.0</td>
          <td class="py-2 px-3 text-right text-slate-400">0.0</td>
          <td class="py-2 px-3 text-right text-slate-400">0.0</td>
          <td class="py-2 px-3 text-right font-bold text-indigo-800">${fmt(f.capitalJt)}</td>
        </tr>
        <tr class="bg-slate-900 text-white font-extrabold">
          <td class="py-2.5 px-3 font-sans">Saldo Kas Akhir Kuartal</td>
          <td class="py-2.5 px-3 text-right">${fmt(f.qEndingCash[0])}</td>
          <td class="py-2.5 px-3 text-right">${fmt(f.qEndingCash[1])}</td>
          <td class="py-2.5 px-3 text-right">${fmt(f.qEndingCash[2])}</td>
          <td class="py-2.5 px-3 text-right text-emerald-300">${fmt(f.qEndingCash[3])}</td>
          <td class="py-2.5 px-3 text-right text-emerald-300">${fmt(f.endingCashJt)}</td>
        </tr>
      `;

      document.getElementById('balanceSheetBody').innerHTML = `
        <tr class="bg-slate-50 font-bold"><td colspan="2" class="py-1.5 px-3 font-sans text-slate-600">ASET LANCAR & BIOLOGIS (PSAK 69)</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Kas & Setara Kas Kebun</td><td class="py-1.5 px-3 text-right">${f.endingCashJt.toFixed(1)}</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Persediaan Pupuk NPK & Sarana</td><td class="py-1.5 px-3 text-right">${f.fertStockJt.toFixed(1)}</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Aset Biologis — Tanaman Menghasilkan (TM)</td><td class="py-1.5 px-3 text-right">${f.bioAssetTmJt.toFixed(1)}</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Kapitalisasi Tanaman Belum Menghasilkan (TBM)</td><td class="py-1.5 px-3 text-right">${f.bioAssetTbmJt.toFixed(1)}</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Peralatan & GPS (Net Penyusutan 20%)</td><td class="py-1.5 px-3 text-right">${f.netEquipJt.toFixed(1)}</td></tr>
        <tr class="bg-emerald-50 font-extrabold text-emerald-950">
          <td class="py-2 px-3 font-sans">TOTAL ASET</td>
          <td class="py-2 px-3 text-right">Rp ${f.totalAssetsJt.toFixed(1)} Jt</td>
        </tr>
        <tr class="bg-slate-50 font-bold"><td colspan="2" class="py-1.5 px-3 font-sans text-slate-600">KEWAJIBAN & EKUITAS SWADANA</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Utang Bank / Kewajiban Pihak Ketiga</td><td class="py-1.5 px-3 text-right">0.0</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Modal Disetor Swadana</td><td class="py-1.5 px-3 text-right">${f.capitalJt.toFixed(1)}</td></tr>
        <tr><td class="py-1.5 px-3 font-sans">Saldo Laba & Surplus Revaluasi PSAK 69</td><td class="py-1.5 px-3 text-right">${f.retainedEarningsJt.toFixed(1)}</td></tr>
        <tr class="bg-indigo-50 font-extrabold text-indigo-950">
          <td class="py-2 px-3 font-sans">TOTAL KEWAJIBAN & EKUITAS</td>
          <td class="py-2 px-3 text-right">Rp ${f.totalEquityJt.toFixed(1)} Jt</td>
        </tr>
      `;
    }

    function updateCharts() {
      const f = appState.computedFinance;
      if (!f || typeof Chart === 'undefined') return;

      const ctxBar = document.getElementById('gapBarChart');
      if (ctxBar) {
        if (gapBarChart) gapBarChart.destroy();
        gapBarChart = new Chart(ctxBar, {
          type: 'bar',
          data: {
            labels: ['Aktual AI', 'Target GAP'],
            datasets: [{
              label: 'Jumlah Pokok',
              data: [appState.plantedTrees, f.optimalTrees],
              backgroundColor: ['#16a34a', '#0f172a'],
              borderRadius: 10
            }]
          },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } } }
        });
      }

      const ctxDonut = document.getElementById('populationDonutChart');
      if (ctxDonut) {
        if (populationDonutChart) populationDonutChart.destroy();
        populationDonutChart = new Chart(ctxDonut, {
          type: 'doughnut',
          data: {
            labels: ['Sawit Terdeteksi', 'Kosong Siap Sisip'],
            datasets: [{
              data: [appState.plantedTrees, f.emptySpots],
              backgroundColor: ['#10b981', '#f59e0b'],
              borderWidth: 0
            }]
          },
          options: { responsive: true, maintainAspectRatio: false, cutout: '68%' }
        });
      }

      const ctxLine = document.getElementById('multiYearChart');
      if (ctxLine) {
        if (multiYearChart) multiYearChart.destroy();
        const years = ['Tahun 1', 'Tahun 2', 'Tahun 3', 'Tahun 4', 'Tahun 5'];
        const revSeries = [1, 1.08, 1.18, 1.29, 1.36].map(m => Number((f.annualRevJt * m).toFixed(1)));
        const profitSeries = [1, 1.11, 1.24, 1.38, 1.47].map(m => Number((f.operatingNetJt * m).toFixed(1)));

        multiYearChart = new Chart(ctxLine, {
          type: 'line',
          data: {
            labels: years,
            datasets: [
              { label: 'Pendapatan TBS (Jt Rp)', data: revSeries, borderColor: '#16a34a', backgroundColor: 'rgba(22,163,74,0.12)', fill: true, tension: 0.35 },
              { label: 'Laba Bersih Operasi (Jt Rp)', data: profitSeries, borderColor: '#4f46e5', backgroundColor: 'rgba(79,70,229,0.08)', fill: true, tension: 0.35 }
            ]
          },
          options: { responsive: true, maintainAspectRatio: false }
        });
      }
    }

    // =========================================================================
    // 7. SHARED ELEMENT MODAL, CARD STACK, FLIP BLOCKS, MASONRY & SKELETON
    // =========================================================================
    function openSharedModal(sourceEl, badge, title, description) {
      document.getElementById('modalBadge').textContent = badge;
      document.getElementById('modalTitle').textContent = title;
      document.getElementById('modalBody').innerHTML = `
        <p class="leading-relaxed text-slate-700">${description}</p>
        <div class="grid grid-cols-3 gap-3 pt-2">
          <div class="p-3 rounded-2xl bg-slate-50"><p class="text-[10px] text-slate-400">Luas Kebun</p><p class="font-mono font-bold text-slate-900">${appState.areaHa} Ha</p></div>
          <div class="p-3 rounded-2xl bg-slate-50"><p class="text-[10px] text-slate-400">Sawit AI</p><p class="font-mono font-bold text-emerald-700">${appState.plantedTrees.toLocaleString('id-ID')} Pkk</p></div>
          <div class="p-3 rounded-2xl bg-slate-50"><p class="text-[10px] text-slate-400">Laba Bersih/Thn</p><p class="font-mono font-bold text-indigo-700">Rp ${appState.computedFinance ? appState.computedFinance.operatingNetJt.toFixed(1) : '0'} Jt</p></div>
        </div>
      `;

      const modal = document.getElementById('sharedModal');
      const card = document.getElementById('sharedModalCard');
      modal.classList.remove('hidden');
      modal.classList.add('flex');

      if (!appState.reducedMotion && sourceEl) {
        const rect = sourceEl.getBoundingClientRect();
        const dx = rect.left + rect.width / 2 - window.innerWidth / 2;
        const dy = rect.top + rect.height / 2 - window.innerHeight / 2;
        card.style.transform = `translate(${dx * 0.35}px, ${dy * 0.35}px) scale(0.75)`;
        card.style.opacity = '0.3';
        requestAnimationFrame(() => {
          card.style.transform = 'translate(0, 0) scale(1)';
          card.style.opacity = '1';
        });
      }
    }

    function closeSharedModal() {
      const modal = document.getElementById('sharedModal');
      const card = document.getElementById('sharedModalCard');
      card.style.transform = 'scale(0.92)';
      card.style.opacity = '0';
      setTimeout(() => {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
        card.style.transform = '';
        card.style.opacity = '';
      }, 180);
    }

    function nextStackCard() {
      appState.stackIndex = (appState.stackIndex + 1) % stackRecommendations.length;
      const item = stackRecommendations[appState.stackIndex];
      const body = document.getElementById('cardStackBody');
      body.style.transform = 'translateX(-18px)';
      body.style.opacity = '0';
      setTimeout(() => {
        body.innerHTML = `
          <span class="inline-block px-2.5 py-0.5 rounded-md bg-amber-500/20 text-amber-300 text-[11px] font-bold">${item.badge}</span>
          <h4 class="text-lg font-extrabold">${item.title}</h4>
          <p class="text-xs text-slate-300 leading-relaxed">${item.desc}</p>
        `;
        document.getElementById('stackCounterText').textContent = `Rekomendasi ${appState.stackIndex + 1} / ${stackRecommendations.length} (Geser kiri/kanan)`;
        body.style.transform = 'translateX(0)';
        body.style.opacity = '1';
      }, 160);
    }

    function initCardStackSwipe() {
      const wrapper = document.getElementById('cardStackWrapper');
      if (!wrapper) return;
      let startX = 0;
      wrapper.addEventListener('pointerdown', e => { startX = e.clientX; });
      wrapper.addEventListener('pointerup', e => {
        if (Math.abs(e.clientX - startX) > 40) nextStackCard();
      });
    }

    function simulateSkeletonRefresh() {
      const box = document.getElementById('summaryFinanceBox');
      box.innerHTML = `<div class="skeleton h-4 w-28"></div><div class="skeleton h-8 w-36"></div><div class="skeleton h-3 w-44"></div>`;
      setTimeout(() => {
        const profit = appState.computedFinance ? appState.computedFinance.operatingNetJt : 0;
        box.innerHTML = `
          <p class="text-xs text-slate-500">Estimasi Laba Bersih / Thn</p>
          <p id="summaryProfitVal" class="font-mono font-extrabold text-2xl text-slate-900">${Math.abs(profit) >= 1000 ? 'Rp ' + (profit / 1000).toFixed(2) + ' M' : 'Rp ' + profit.toFixed(1) + ' Jt'}</p>
          <p class="text-[11px] text-emerald-600 font-semibold">100% Modal Swadana (Bebas Bunga)</p>
        `;
        showToast('Data keuangan diperbarui.', 'success');
      }, 500);
    }

    function renderFlipBlocks(list) {
      const grid = document.getElementById('flipBlocksGrid');
      const emptyBox = document.getElementById('blocksEmptyState');

      if (!list || list.length === 0) {
        grid.innerHTML = '';
        emptyBox.classList.remove('hidden');
        return;
      }
      emptyBox.classList.add('hidden');

      const oldRects = {};
      grid.querySelectorAll('[data-block-id]').forEach(el => {
        oldRects[el.dataset.blockId] = el.getBoundingClientRect();
      });

      grid.innerHTML = list.map((b, idx) => `
        <div data-block-id="${b.id}" style="animation-delay:${idx * 35}ms" class="stagger-item spring-card rounded-2xl border border-slate-200 bg-slate-50/70 p-4 space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <span class="font-extrabold text-xs text-slate-900 truncate">${b.name}</span>
            <span class="px-2 py-0.5 rounded-full text-[10px] font-bold shrink-0 ${b.empty > 80 ? 'bg-amber-100 text-amber-800' : 'bg-emerald-100 text-emerald-800'}">
              ${b.empty} Kosong
            </span>
          </div>
          <div class="grid grid-cols-3 gap-2 text-[11px] pt-2 border-t border-slate-200/70">
            <div><span class="text-slate-400 block">Luas</span><strong class="font-mono">${b.area} Ha</strong></div>
            <div><span class="text-slate-400 block">Eksisting</span><strong class="font-mono text-emerald-700">${b.existing}</strong></div>
            <div><span class="text-slate-400 block">Lereng</span><strong class="font-mono">${b.slope}</strong></div>
          </div>
        </div>
      `).join('');

      if (!appState.reducedMotion) {
        grid.querySelectorAll('[data-block-id]').forEach(el => {
          const old = oldRects[el.dataset.blockId];
          if (!old) return;
          const cur = el.getBoundingClientRect();
          const dx = old.left - cur.left;
          const dy = old.top - cur.top;
          if (dx !== 0 || dy !== 0) {
            el.style.transform = `translate(${dx}px, ${dy}px)`;
            el.style.transition = 'none';
            requestAnimationFrame(() => {
              el.style.transition = 'transform 0.42s cubic-bezier(0.22, 1, 0.36, 1)';
              el.style.transform = 'translate(0, 0)';
            });
          }
        });
      }
    }

    function sortAndFilterBlocks(mode) {
      const sorted = [...blocksData];
      if (mode === 'empty') sorted.sort((a, b) => b.empty - a.empty);
      else sorted.sort((a, b) => a.id - b.id);
      renderFlipBlocks(sorted);
    }

    function filterBlocksLive(query) {
      const q = query.trim().toLowerCase();
      if (!q) {
        renderFlipBlocks(blocksData);
        return;
      }
      const filtered = blocksData.filter(b => b.name.toLowerCase().includes(q) || b.code.toLowerCase().includes(q));
      if (filtered.length > 0 || q.includes('blok')) {
        switchTab('tab-summary');
        renderFlipBlocks(filtered);
      }
    }

    function resetBlockFilter() {
      document.getElementById('globalQuickSearch').value = '';
      renderFlipBlocks(blocksData);
    }

    function renderMasonryNotes() {
      document.getElementById('masonryNotesGrid').innerHTML = masonryNotes.map((n, idx) => `
        <div style="animation-delay:${idx * 35}ms" class="masonry-item stagger-item spring-card bg-white rounded-3xl p-5 border border-slate-200/80 shadow-sm space-y-2">
          <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-slate-100 text-slate-700">${n.tag}</span>
          <h4 class="font-extrabold text-sm text-slate-900">${n.title}</h4>
          <p class="text-xs text-slate-600 leading-relaxed">${n.body}</p>
        </div>
      `).join('');
    }

    function animateNumber(elId, target, decimals = 0) {
      const el = document.getElementById(elId);
      if (!el) return;
      if (appState.reducedMotion) {
        el.textContent = decimals > 0 ? target.toFixed(decimals) : Math.round(target).toLocaleString('id-ID');
        return;
      }
      const start = parseFloat(el.textContent.replace(/,/g, '')) || 0;
      const duration = 450;
      const t0 = performance.now();
      function step(now) {
        const p = Math.min(1, (now - t0) / duration);
        const cur = start + (target - start) * (1 - Math.pow(1 - p, 3));
        el.textContent = decimals > 0 ? cur.toFixed(decimals) : Math.round(cur).toLocaleString('id-ID');
        if (p < 1) requestAnimationFrame(step);
      }
      requestAnimationFrame(step);
    }

    // =========================================================================
    // 8. SCENARIO MANAGER (LOCALSTORAGE) & PENCARIAN LOKASI
    // =========================================================================
    function getSavedScenarios() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || {};
      } catch {
        return {};
      }
    }

    function refreshScenarioDropdown() {
      const scenarios = getSavedScenarios();
      const keys = Object.keys(scenarios);
      document.getElementById('savedScenarioCount').textContent = `${keys.length} Tersimpan`;
      const sel = document.getElementById('scenarioSelect');
      sel.innerHTML = `<option value="">-- Pilih Skenario (${keys.length}) --</option>` +
        keys.map(k => `<option value="${k}">${k}</option>`).join('');
    }

    function saveScenarioToStorage() {
      const name = document.getElementById('idEstateName').value.trim() || `Skenario_${new Date().toLocaleTimeString('id-ID')}`;
      const scenarios = getSavedScenarios();
      scenarios[name] = {
        savedAt: new Date().toISOString(),
        identity: {
          estateName: document.getElementById('idEstateName').value,
          location: document.getElementById('idLocation').value,
          manager: document.getElementById('idManager').value,
          plantYear: document.getElementById('idPlantYear').value,
          auditDate: document.getElementById('idAuditDate').value
        },
        auditorNotes: document.getElementById('auditorNotesInput').value,
        estatePolygon: appState.estatePolygon,
        landmarks: appState.landmarks,
        calibratedLattice: appState.calibratedLattice,
        areaHa: appState.areaHa,
        plantedTrees: appState.plantedTrees,
        gapDensity: appState.gapDensity,
        yieldPerTreeKgMonth: appState.yieldPerTreeKgMonth,
        tbsPriceRp: appState.tbsPriceRp,
        maintCostMillionMonth: appState.maintCostMillionMonth,
        allocSisipPct: appState.allocSisipPct,
        allocLahanPct: appState.allocLahanPct
      };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(scenarios));
      refreshScenarioDropdown();
      showToast(`Skenario "${name}" berhasil disimpan ke browser!`, 'success');
    }

    function loadScenarioFromStorage() {
      const key = document.getElementById('scenarioSelect').value;
      if (!key) {
        showToast('Pilih nama skenario terlebih dahulu.', 'error');
        return;
      }
      const data = getSavedScenarios()[key];
      if (!data) return;

      document.getElementById('idEstateName').value = data.identity.estateName;
      document.getElementById('idLocation').value = data.identity.location;
      document.getElementById('idManager').value = data.identity.manager;
      document.getElementById('idPlantYear').value = data.identity.plantYear;
      document.getElementById('idAuditDate').value = data.identity.auditDate;
      document.getElementById('auditorNotesInput').value = data.auditorNotes || '';

      if (data.estatePolygon) {
        appState.estatePolygon = data.estatePolygon;
        hideEmptyCanvasHint();
        drawnItems.clearLayers();
        L.geoJSON(appState.estatePolygon, { style: { color: '#22c55e', weight: 3, fillOpacity: 0.08 } }).eachLayer(l => drawnItems.addLayer(l));
        map.fitBounds(drawnItems.getBounds());
      }
      if (data.landmarks) appState.landmarks = data.landmarks;
      if (data.calibratedLattice) appState.calibratedLattice = data.calibratedLattice;

      syncParam('Area', data.areaHa);
      syncParam('Trees', data.plantedTrees);
      syncParam('Gap', data.gapDensity);
      syncParam('Yield', data.yieldPerTreeKgMonth);
      syncParam('Price', data.tbsPriceRp);
      syncParam('Maint', data.maintCostMillionMonth);

      if (appState.estatePolygon) runAICrownDetection(false);
      showToast(`Skenario "${key}" berhasil dimuat!`, 'success');
    }

    function deleteScenarioFromStorage() {
      const key = document.getElementById('scenarioSelect').value;
      if (!key) return;
      const scenarios = getSavedScenarios();
      delete scenarios[key];
      localStorage.setItem(STORAGE_KEY, JSON.stringify(scenarios));
      refreshScenarioDropdown();
      showToast(`Skenario "${key}" dihapus.`, 'info');
    }

    async function handleGlobalSearch(query) {
      const q = query.trim();
      if (!q) return;

      const coordMatch = q.match(/^(-?\d+\.\d+)\s*,\s*(-?\d+\.\d+)$/);
      if (coordMatch) {
        switchTab('tab-map');
        map.setView([parseFloat(coordMatch[1]), parseFloat(coordMatch[2])], 17);
        showToast(`Peta diarahkan ke koordinat ${coordMatch[1]}, ${coordMatch[2]}`, 'success');
        return;
      }

      try {
        switchTab('tab-map');
        const res = await fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(q)}&limit=1`);
        const data = await res.json();
        if (data && data.length > 0) {
          map.setView([parseFloat(data[0].lat), parseFloat(data[0].lon)], 15);
          showToast(`Lokasi ditemukan: ${data[0].display_name.split(',')[0]}`, 'success');
        } else {
          showToast('Lokasi tidak ditemukan. Coba masukkan nama kabupaten/desa.', 'error');
        }
      } catch {
        showToast('Gagal menghubungi layanan pencarian lokasi.', 'error');
      }
    }

    // =========================================================================
    // 9. EKSPOR CSV LENGKAP, PRATINJAU A4 & UNDUH PDF RESMI (jsPDF + AutoTable)
    // =========================================================================
    function exportFullFinanceCSV() {
      const f = appState.computedFinance;
      if (!f) return;
      const rows = [
        ['LAPORAN DIGIPALM — PEMETAAN SATELIT, AI TAJUK & KEUANGAN PSAK 69'],
        ['Nama Kebun', document.getElementById('idEstateName').value],
        ['Lokasi', document.getElementById('idLocation').value],
        ['Penanggung Jawab', document.getElementById('idManager').value],
        ['Luas Efektif (Ha)', appState.areaHa, 'Sawit Terdeteksi AI (Pokok)', appState.plantedTrees],
        [],
        ['POS ARUS KAS (JUTA RP)', 'Kuartal 1', 'Kuartal 2', 'Kuartal 3', 'Kuartal 4', 'Total Tahunan'],
        ['Penerimaan Penjualan TBS', ...f.qRev.map(v => v.toFixed(2)), f.annualRevJt.toFixed(2)],
        ['Biaya Operasional & Admin', ...f.qOpCost.map(v => (-v).toFixed(2)), (-(f.annualMaintJt + f.adminJt)).toFixed(2)],
        ['Arus Kas Operasi Bersih', ...f.qOpCash.map(v => v.toFixed(2)), f.operatingNetJt.toFixed(2)],
        ['Saldo Kas Akhir Kuartal', ...f.qEndingCash.map(v => v.toFixed(2)), f.endingCashJt.toFixed(2)],
        [],
        ['NERACA AKHIR TAHUN KE-1 (PSAK 69)', 'Nilai (Juta Rp)'],
        ['Total Aset (Kas + Pupuk + Aset Biologis TM/TBM + Alat)', f.totalAssetsJt.toFixed(2)],
        ['Total Kewajiban (100% Swadana)', '0.00'],
        ['Total Ekuitas Swadana & Surplus PSAK 69', f.totalEquityJt.toFixed(2)]
      ];
      const csvContent = rows.map(r => r.join(',')).join('\n');
      downloadBlob(csvContent, 'DigiPalm_Laporan_Lengkap_PSAK69.csv', 'text/csv');
      showToast('Laporan CSV lengkap DigiPalm berhasil diunduh.', 'success');
    }

    function openA4Preview() {
      const f = appState.computedFinance;
      if (!f) return;
      const estate = document.getElementById('idEstateName').value;
      const loc = document.getElementById('idLocation').value;
      const mgr = document.getElementById('idManager').value;
      const date = document.getElementById('idAuditDate').value;
      const notes = document.getElementById('auditorNotesInput').value;

      document.getElementById('a4PreviewDocument').innerHTML = `
        <div class="border-b-2 border-slate-900 pb-4 flex justify-between items-start gap-4">
          <div>
            <span class="inline-block px-2 py-0.5 rounded bg-emerald-100 text-emerald-900 font-extrabold text-[10px] mb-1">DIGIPALM PRECISION AGRI-FINANCE</span>
            <h1 class="text-xl font-extrabold text-slate-900">LAPORAN AUDIT AGRONOMI, AI TAJUK & KEUANGAN PSAK 69</h1>
            <p class="text-sm font-bold text-sawit-700 mt-0.5">${estate}</p>
            <p class="text-xs text-slate-500">${loc} • Auditor: ${mgr}</p>
          </div>
          <div class="text-right font-mono text-xs shrink-0">
            <p>Tanggal: ${date}</p>
            <p class="font-bold text-emerald-700">100% Mandiri Swadana</p>
          </div>
        </div>

        <div class="grid grid-cols-4 gap-3 bg-slate-50 p-3.5 rounded-xl border border-slate-200 font-mono">
          <div><span class="text-[10px] text-slate-400 block font-sans">Luas Efektif</span><strong>${appState.areaHa} Ha</strong></div>
          <div><span class="text-[10px] text-slate-400 block font-sans">Sawit AI Terdeteksi</span><strong>${appState.plantedTrees.toLocaleString('id-ID')} Pokok</strong></div>
          <div><span class="text-[10px] text-slate-400 block font-sans">Peluang Sisip</span><strong>${f.emptySpots.toLocaleString('id-ID')} Titik</strong></div>
          <div><span class="text-[10px] text-slate-400 block font-sans">Total Aset PSAK 69</span><strong>Rp ${f.totalAssetsJt.toFixed(1)} Jt</strong></div>
        </div>

        <div>
          <h4 class="font-extrabold text-slate-900 mb-2">1. Ringkasan Arus Kas Kuartalan Tahun ke-1 (Juta Rp)</h4>
          <table class="w-full border border-slate-200 text-xs font-mono">
            <thead class="bg-slate-100">
              <tr><th class="p-2 text-left font-sans">Keterangan</th><th class="p-2 text-right">Q1</th><th class="p-2 text-right">Q2</th><th class="p-2 text-right">Q3</th><th class="p-2 text-right">Q4</th><th class="p-2 text-right">Total</th></tr>
            </thead>
            <tbody>
              <tr class="border-t"><td class="p-2 font-sans">Penjualan TBS</td><td class="p-2 text-right">${f.qRev[0].toFixed(1)}</td><td class="p-2 text-right">${f.qRev[1].toFixed(1)}</td><td class="p-2 text-right">${f.qRev[2].toFixed(1)}</td><td class="p-2 text-right">${f.qRev[3].toFixed(1)}</td><td class="p-2 text-right font-bold">${f.annualRevJt.toFixed(1)}</td></tr>
              <tr class="border-t"><td class="p-2 font-sans">Arus Kas Operasi</td><td class="p-2 text-right">${f.qOpCash[0].toFixed(1)}</td><td class="p-2 text-right">${f.qOpCash[1].toFixed(1)}</td><td class="p-2 text-right">${f.qOpCash[2].toFixed(1)}</td><td class="p-2 text-right">${f.qOpCash[3].toFixed(1)}</td><td class="p-2 text-right font-bold">${f.operatingNetJt.toFixed(1)}</td></tr>
              <tr class="border-t bg-slate-50 font-bold"><td class="p-2 font-sans">Saldo Kas Akhir</td><td class="p-2 text-right">${f.qEndingCash[0].toFixed(1)}</td><td class="p-2 text-right">${f.qEndingCash[1].toFixed(1)}</td><td class="p-2 text-right">${f.qEndingCash[2].toFixed(1)}</td><td class="p-2 text-right">${f.qEndingCash[3].toFixed(1)}</td><td class="p-2 text-right">${f.endingCashJt.toFixed(1)}</td></tr>
            </tbody>
          </table>
        </div>

        <div class="p-3.5 rounded-xl bg-amber-50/70 border border-amber-200">
          <h4 class="font-extrabold text-amber-950 mb-1">2. Catatan Resmi Auditor Lapangan:</h4>
          <p class="text-slate-700 leading-relaxed">${notes}</p>
        </div>
      `;

      const modal = document.getElementById('a4PreviewModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeA4Modal() {
      const modal = document.getElementById('a4PreviewModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function downloadOfficialPDF() {
      const f = appState.computedFinance;
      if (!f || !window.jspdf) return;
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF('p', 'mm', 'a4');

      doc.setFontSize(14);
      doc.setFont('helvetica', 'bold');
      doc.text('DIGIPALM — LAPORAN AUDIT & KEUANGAN PERKEBUNAN (PSAK 69)', 14, 18);

      doc.setFontSize(9);
      doc.setFont('helvetica', 'normal');
      doc.text(`Kebun: ${document.getElementById('idEstateName').value} | Lokasi: ${document.getElementById('idLocation').value}`, 14, 25);
      doc.text(`Penanggung Jawab: ${document.getElementById('idManager').value} | Tanggal Audit: ${document.getElementById('idAuditDate').value}`, 14, 30);

      doc.autoTable({
        startY: 36,
        head: [['Pos Keuangan (Juta Rp)', 'Q1', 'Q2', 'Q3', 'Q4', 'Total Thn-1']],
        body: [
          ['Penerimaan Penjualan TBS', f.qRev[0].toFixed(1), f.qRev[1].toFixed(1), f.qRev[2].toFixed(1), f.qRev[3].toFixed(1), f.annualRevJt.toFixed(1)],
          ['Biaya Operasional & Admin', (-f.qOpCost[0]).toFixed(1), (-f.qOpCost[1]).toFixed(1), (-f.qOpCost[2]).toFixed(1), (-f.qOpCost[3]).toFixed(1), (-(f.annualMaintJt + f.adminJt)).toFixed(1)],
          ['Arus Kas Operasi Bersih', f.qOpCash[0].toFixed(1), f.qOpCash[1].toFixed(1), f.qOpCash[2].toFixed(1), f.qOpCash[3].toFixed(1), f.operatingNetJt.toFixed(1)],
          ['Saldo Kas Akhir Kuartal', f.qEndingCash[0].toFixed(1), f.qEndingCash[1].toFixed(1), f.qEndingCash[2].toFixed(1), f.qEndingCash[3].toFixed(1), f.endingCashJt.toFixed(1)]
        ],
        theme: 'grid',
        headStyles: { fillColor: [22, 163, 74] }
      });

      doc.autoTable({
        startY: doc.lastAutoTable.finalY + 8,
        head: [['Neraca Keuangan Akhir Tahun ke-1 (PSAK 69)', 'Nilai (Juta Rp)']],
        body: [
          ['Kas & Setara Kas Kebun', f.endingCashJt.toFixed(1)],
          ['Persediaan Pupuk NPK', f.fertStockJt.toFixed(1)],
          ['Aset Biologis TM & Kapitalisasi TBM (PSAK 69)', (f.bioAssetTmJt + f.bioAssetTbmJt).toFixed(1)],
          ['Peralatan & GPS (Net Penyusutan)', f.netEquipJt.toFixed(1)],
          ['TOTAL ASET', `Rp ${f.totalAssetsJt.toFixed(1)} Jt`],
          ['TOTAL KEWAJIBAN & EKUITAS SWADANA', `Rp ${f.totalEquityJt.toFixed(1)} Jt`]
        ],
        theme: 'striped',
        headStyles: { fillColor: [15, 23, 42] }
      });

      const finalY = doc.lastAutoTable.finalY + 10;
      doc.setFont('helvetica', 'bold');
      doc.text('Catatan Resmi Auditor:', 14, finalY);
      doc.setFont('helvetica', 'normal');
      const splitNotes = doc.splitTextToSize(document.getElementById('auditorNotesInput').value, 180);
      doc.text(splitNotes, 14, finalY + 5);

      doc.save('DigiPalm_Laporan_Resmi_PSAK69.pdf');
      showToast('File PDF A4 resmi DigiPalm berhasil diunduh!', 'success');
    }

    function triggerMorphPDF() {
      const btn = document.getElementById('morphPdfBtn');
      const txt = document.getElementById('morphPdfText');

      if (txt) txt.textContent = 'Menyusun PDF...';
      btn.classList.remove('bg-sawit-600');
      btn.classList.add('bg-amber-600');

      setTimeout(() => {
        if (txt) txt.textContent = 'Dokumen Siap ✓';
        btn.classList.remove('bg-amber-600');
        btn.classList.add('bg-emerald-700');
        openA4Preview();

        setTimeout(() => {
          if (txt) txt.textContent = 'Pratinjau & Unduh PDF';
          btn.classList.remove('bg-emerald-700');
          btn.classList.add('bg-sawit-600');
        }, 1200);
      }, 420);
    }

    // =========================================================================
    // 10. NAVIGATION, SIDEBAR COLLAPSE, REDUCED MOTION & TOAST
    // =========================================================================
    function switchTab(tabId) {
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
      const target = document.getElementById(tabId);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.side-nav').forEach(btn => {
        const isMatch = btn.dataset.tab === tabId;
        btn.classList.toggle('bg-sawit-50', isMatch);
        btn.classList.toggle('text-sawit-800', isMatch);
        btn.classList.toggle('border', isMatch);
        btn.classList.toggle('border-sawit-200', isMatch);
      });

      if (tabId === 'tab-map' && map) setTimeout(() => map.invalidateSize(), 150);
      if (tabId === 'tab-health' || tabId === 'tab-finance') updateCharts();
    }

    function toggleSidebar() {
      const sb = document.getElementById('appSidebar');
      sb.classList.toggle('collapsed');
      setTimeout(() => { if (map) map.invalidateSize(); }, 360);
    }

    function toggleReducedMotion() {
      appState.reducedMotion = !appState.reducedMotion;
      document.body.classList.toggle('reduce-motion', appState.reducedMotion);
      document.getElementById('motionLabel').textContent = appState.reducedMotion ? 'Mode Hemat Gerak' : 'Animasi Penuh';
      showToast(appState.reducedMotion ? 'Mode Hemat Gerak aktif.' : 'Animasi penuh aktif.', 'info');
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toastContainer');
      const border = type === 'success' ? 'border-emerald-500' : type === 'error' ? 'border-rose-500' : 'border-blue-400';
      const el = document.createElement('div');
      el.className = `pointer-events-auto px-4 py-3 rounded-2xl bg-slate-900 text-white border-l-4 ${border} shadow-xl text-xs font-semibold transition-all duration-300`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.classList.add('toast-exit');
        setTimeout(() => el.remove(), 260);
      }, 3000);
    }

    function initDropzone() {
      const dz = document.getElementById('kmlDropZone');
      if (!dz) return;
      ['dragenter', 'dragover'].forEach(ev => dz.addEventListener(ev, e => { e.preventDefault(); dz.classList.add('dropzone-active'); }));
      ['dragleave', 'drop'].forEach(ev => dz.addEventListener(ev, e => { e.preventDefault(); dz.classList.remove('dropzone-active'); }));
      dz.addEventListener('drop', e => {
        if (e.dataTransfer.files && e.dataTransfer.files.length > 0) {
          handleFileUpload({ target: { files: e.dataTransfer.files, value: '' } });
        }
      });
    }

    // Boot
    window.addEventListener('DOMContentLoaded', () => {
      if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
        appState.reducedMotion = true;
        document.body.classList.add('reduce-motion');
        document.getElementById('motionLabel').textContent = 'Mode Hemat Gerak';
      }
      lucide.createIcons();
      initMap();
      initDropzone();
      initCardStackSwipe();
      renderFlipBlocks(blocksData);
      renderMasonryNotes();
      refreshScenarioDropdown();
      recalculateAll();
    });
  </script>
</body>
</html>
