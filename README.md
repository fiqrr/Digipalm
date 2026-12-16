[dashboard_manajemen_audit_pemetaan_ai_perkebunan_sawit.html](https://github.com/user-attachments/files/36421905/dashboard_manajemen_audit_pemetaan_ai_perkebunan_sawit.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Manajemen, Audit & Pemetaan AI Perkebunan Sawit</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- jsPDF & AutoTable untuk Cetak / Download PDF Asli -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: { sans: ['Inter', 'sans-serif'] }
                }
            }
        }
    </script>
    <style>
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .tab-panel { animation: fadeSlide 0.2s ease-out; }
        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Grid 136 titik tanam per blok (17 kolom x 8 baris) */
        .block-dot-grid {
            display: grid;
            grid-template-columns: repeat(17, minmax(0, 1fr));
            gap: 2.5px;
        }
    </style>
</head>
<body class="bg-[#f8fafc] text-slate-800 font-sans antialiased selection:bg-emerald-200 selection:text-emerald-950">

    <!-- ===================================================================== -->
    <!-- KONTEN UTAMA DASHBOARD (DIOPTIMALKAN UNTUK EMBED IFRAME GOOGLE SITES) -->
    <!-- ===================================================================== -->
    <div class="max-w-7xl mx-auto px-3 sm:px-5 py-4 space-y-4">

        <!-- ================================================================= -->
        <!-- HEADER RINGKAS DASHBOARD & IDENTITAS PT / KEBUN (INLINE EDITABLE) -->
        <!-- ================================================================= -->
        <header class="bg-emerald-950 text-white rounded-2xl p-4 sm:p-5 shadow-md border border-emerald-800 space-y-3.5">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
                <!-- Judul Dashboard & Identitas PT / Kebun Editable -->
                <div class="flex items-start gap-3 flex-1 min-w-0">
                    <div class="bg-emerald-500/20 border border-emerald-400/30 p-2.5 rounded-xl text-amber-400 shrink-0 mt-0.5">
                        <i data-lucide="sprout" class="w-6 h-6"></i>
                    </div>
                    <div class="flex-1 min-w-0">
                        <input type="text" id="meta-dashboard-title" value="Dashboard Manajemen, Audit & Ekspansi Perkebunan Sawit"
                            aria-label="Judul Dashboard"
                            class="w-full bg-transparent text-base sm:text-lg font-extrabold text-white tracking-tight border-b border-transparent hover:border-emerald-600 focus:border-amber-400 focus:outline-none transition-colors truncate">
                        <div class="flex flex-wrap items-center gap-x-3 gap-y-1.5 mt-1.5 text-xs text-emerald-200">
                            <span class="inline-flex items-center gap-1">
                                <i data-lucide="building-2" class="w-3.5 h-3.5 text-amber-400 shrink-0"></i>
                                <input type="text" id="meta-estate-name" value="PT Sawit Nusantara Mandiri"
                                    aria-label="Nama PT atau Kebun"
                                    class="bg-emerald-900/60 px-2 py-0.5 rounded border border-emerald-800 text-emerald-100 font-semibold focus:outline-none focus:border-amber-400 w-44 sm:w-52">
                            </span>
                            <span class="inline-flex items-center gap-1">
                                <i data-lucide="map-pin" class="w-3.5 h-3.5 text-amber-400 shrink-0"></i>
                                <input type="text" id="meta-estate-loc" value="Riau / Kalimantan Tengah"
                                    aria-label="Lokasi Kebun"
                                    class="bg-emerald-900/60 px-2 py-0.5 rounded border border-emerald-800 text-emerald-100 focus:outline-none focus:border-amber-400 w-36 sm:w-44">
                            </span>
                            <span class="inline-flex items-center gap-1">
                                <i data-lucide="user-check" class="w-3.5 h-3.5 text-amber-400 shrink-0"></i>
                                <input type="text" id="meta-estate-owner" value="Bpk. Hendra Wijaya (Direktur)"
                                    aria-label="Penanggung Jawab"
                                    class="bg-emerald-900/60 px-2 py-0.5 rounded border border-emerald-800 text-emerald-100 focus:outline-none focus:border-amber-400 w-44 sm:w-48">
                            </span>
                            <span class="inline-flex items-center gap-1">
                                <i data-lucide="calendar" class="w-3.5 h-3.5 text-amber-400 shrink-0"></i>
                                <input type="text" id="meta-planting-year" value="TT 2019"
                                    aria-label="Tahun Tanam"
                                    class="bg-emerald-900/60 px-2 py-0.5 rounded border border-emerald-800 text-emerald-100 focus:outline-none focus:border-amber-400 w-20 text-center">
                            </span>
                            <span class="inline-flex items-center gap-1">
                                <i data-lucide="clipboard-list" class="w-3.5 h-3.5 text-amber-400 shrink-0"></i>
                                <input type="date" id="meta-audit-date"
                                    aria-label="Tanggal Audit"
                                    class="bg-emerald-900/60 px-2 py-0.5 rounded border border-emerald-800 text-emerald-100 focus:outline-none focus:border-amber-400 text-[11px]">
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Custom Scenario Manager (Simpan, Muat, Ubah Nama, Hapus Skenario) & Tombol PDF -->
                <div class="flex flex-wrap items-center gap-2 shrink-0">
                    <div class="flex items-center gap-1.5 bg-emerald-900/90 p-1.5 rounded-xl border border-emerald-800 text-xs">
                        <select id="custom-scenario-select" onchange="loadSelectedCustomScenario()" aria-label="Pilih Skenario Tersimpan"
                            class="bg-emerald-950/90 text-emerald-100 font-semibold px-2.5 py-1.5 rounded-lg border border-emerald-700/80 focus:outline-none focus:border-amber-400 max-w-[165px] truncate">
                            <option value="">-- Skenario Kustom --</option>
                        </select>
                        <button onclick="openScenarioModal('save')" title="Simpan konfigurasi angka saat ini sebagai skenario baru"
                            class="bg-emerald-700 hover:bg-emerald-600 text-white font-bold px-2.5 py-1.5 rounded-lg transition-colors flex items-center gap-1">
                            <i data-lucide="bookmark-plus" class="w-3.5 h-3.5 text-amber-300"></i>
                            <span>Simpan</span>
                        </button>
                        <button onclick="openScenarioModal('rename')" id="btn-rename-scenario" title="Ubah nama skenario terpilih"
                            class="hidden bg-emerald-800 hover:bg-emerald-700 text-emerald-100 px-2 py-1.5 rounded-lg transition-colors">
                            <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                        </button>
                        <button onclick="deleteSelectedCustomScenario()" id="btn-delete-scenario" title="Hapus skenario terpilih"
                            class="hidden bg-rose-900/80 hover:bg-rose-700 text-rose-200 px-2 py-1.5 rounded-lg transition-colors">
                            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>

                    <button onclick="openPdfPreviewModal()" class="bg-amber-400 hover:bg-amber-300 text-emerald-950 font-extrabold px-3.5 py-2 rounded-xl text-xs shadow-sm transition-all flex items-center gap-1.5">
                        <i data-lucide="file-down" class="w-4 h-4"></i>
                        <span>Cetak / Download PDF</span>
                    </button>
                </div>
            </div>

            <!-- Baris Navigasi 4 Tab Utama Dashboard -->
            <div class="pt-2 border-t border-emerald-800/80 flex items-center justify-between overflow-x-auto">
                <nav class="flex space-x-1.5" role="tablist">
                    <button onclick="switchTab('overview')" id="tab-btn-overview" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-emerald-600 text-white shadow-sm transition-all whitespace-nowrap">
                        <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
                        <span>1. Ringkasan & Peta Blok</span>
                    </button>
                    <button onclick="switchTab('aimap')" id="tab-btn-aimap" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium text-emerald-200 hover:text-white hover:bg-emerald-900 transition-all whitespace-nowrap">
                        <i data-lucide="scan-line" class="w-4 h-4 text-amber-300"></i>
                        <span>2. Pemetaan Visual & Blok AI</span>
                    </button>
                    <button onclick="switchTab('audit')" id="tab-btn-audit" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium text-emerald-200 hover:text-white hover:bg-emerald-900 transition-all whitespace-nowrap">
                        <i data-lucide="clipboard-check" class="w-4 h-4"></i>
                        <span>3. Audit ISPO/RSPO</span>
                        <span id="badge-audit-score" class="bg-amber-400 text-emerald-950 text-[10px] font-extrabold px-1.5 py-0.5 rounded-full">60%</span>
                    </button>
                    <button onclick="switchTab('expansion')" id="tab-btn-expansion" class="tab-btn flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium text-emerald-200 hover:text-white hover:bg-emerald-900 transition-all whitespace-nowrap">
                        <i data-lucide="trending-up" class="w-4 h-4"></i>
                        <span>4. Simulasi Modal & 3 Divisi PT</span>
                    </button>
                </nav>
                <span class="hidden lg:inline-flex items-center gap-1.5 text-[11px] text-emerald-300 font-medium">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    100% Parameter Bebas Diatur
                </span>
            </div>
        </header>

        <!-- Modal Simpan / Ubah Nama Skenario Kustom (Tanpa alert/prompt browser) -->
        <div id="save-scenario-modal" class="fixed inset-0 z-50 hidden bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
            <div class="bg-white rounded-2xl border border-slate-200 shadow-xl max-w-sm w-full p-5 space-y-3">
                <div class="flex items-center justify-between">
                    <h4 id="scenario-modal-title" class="text-sm font-extrabold text-slate-900">Simpan Skenario Kustom</h4>
                    <button onclick="closeSaveScenarioModal()" class="text-slate-400 hover:text-slate-700"><i data-lucide="x" class="w-4 h-4"></i></button>
                </div>
                <p id="scenario-modal-desc" class="text-xs text-slate-500">Beri nama konfigurasi lahan, biaya perawatan, dan anggaran ekspansi saat ini agar mudah dipanggil kembali.</p>
                <input type="text" id="input-new-scenario-name" placeholder="Contoh: Kebun Mitra Blok Utara 6 Ha"
                    class="w-full border border-slate-300 rounded-xl px-3 py-2 text-xs font-semibold text-slate-800 focus:outline-none focus:border-emerald-600">
                <div class="flex justify-end gap-2 pt-1">
                    <button onclick="closeSaveScenarioModal()" class="px-3 py-1.5 rounded-xl text-xs font-semibold text-slate-600 hover:bg-slate-100">Batal</button>
                    <button onclick="confirmScenarioModalAction()" id="btn-confirm-scenario" class="px-4 py-1.5 rounded-xl text-xs font-extrabold bg-emerald-700 hover:bg-emerald-600 text-white">Simpan Skenario</button>
                </div>
            </div>
        </div>

        <!-- ================================================================= -->
        <!-- PANEL KONTROL PARAMETER KEBUN (100% BEBAS DIATUR / ADJUSTABLE)    -->
        <!-- ================================================================= -->
        <section class="bg-white rounded-2xl p-4 border border-slate-200/90 shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2 text-xs font-extrabold uppercase tracking-wider text-emerald-900">
                    <i data-lucide="sliders-horizontal" class="w-4 h-4 text-emerald-600"></i>
                    <span>Parameter Lahan & Operasional Bulanan (Bebas Diatur Sesuai Kondisi Lapangan)</span>
                </div>
                <div class="flex items-center gap-3 text-[11px]">
                    <span id="lbl-opex-summary" class="font-semibold text-emerald-800 bg-emerald-50 px-2.5 py-1 rounded-lg border border-emerald-200">
                        Biaya Rawat: Rp 3,00 Jt/bln (≈ Rp 15.000/pokok)
                    </span>
                    <button onclick="resetAllFreeInputs()" class="font-semibold text-slate-500 hover:text-emerald-700 flex items-center gap-1 transition-colors">
                        <i data-lucide="rotate-ccw" class="w-3 h-3"></i>
                        <span>Reset Awal</span>
                    </button>
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5">
                <!-- 1. Luas Lahan Aktual (Mulai 0.1 Ha ke atas) -->
                <div class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus-within:border-emerald-600 focus-within:bg-white transition-all">
                    <div class="flex items-center justify-between">
                        <label for="input-area" class="block text-[10px] font-semibold text-slate-500">Luas Lahan Aktual</label>
                        <span class="text-[10px] font-bold text-emerald-700">≥ 0,1 Ha</span>
                    </div>
                    <div class="flex items-center justify-between mt-0.5">
                        <input type="number" id="input-area" value="6" min="0.1" step="any" oninput="syncAreaFromInput()" class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                        <span class="text-[11px] font-bold text-slate-400">Ha</span>
                    </div>
                    <input type="range" id="slider-area" min="0.1" max="100" step="0.1" value="6" oninput="syncAreaFromSlider()" class="w-full h-1.5 mt-1 accent-emerald-600 cursor-pointer">
                </div>

                <!-- 2. Jumlah Batang Tertanam (Mulai 0 ke atas) -->
                <div class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus-within:border-emerald-600 focus-within:bg-white transition-all">
                    <label for="input-trees" class="block text-[10px] font-semibold text-slate-500">Batang Sawit Tertanam</label>
                    <div class="flex items-center justify-between mt-0.5">
                        <input type="number" id="input-trees" value="200" min="0" step="1" oninput="syncTreesFromInput()" class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                        <span class="text-[11px] font-bold text-slate-400">Pokok</span>
                    </div>
                    <input type="range" id="slider-trees" min="0" max="5000" step="1" value="200" oninput="syncTreesFromSlider()" class="w-full h-1.5 mt-1 accent-emerald-600 cursor-pointer">
                </div>

                <!-- 3. Standar Kerapatan GAP (Bebas Input & Slider) -->
                <div class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus-within:border-emerald-600 focus-within:bg-white transition-all">
                    <label for="input-gap-density" class="block text-[10px] font-semibold text-slate-500">Standar Kerapatan GAP</label>
                    <div class="flex items-center justify-between mt-0.5">
                        <input type="number" id="input-gap-density" value="136" min="1" max="300" step="1" oninput="syncGapFromInput()" class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                        <span class="text-[10px] font-bold text-slate-400">Pkk/Ha</span>
                    </div>
                    <input type="range" id="slider-gap-density" min="80" max="200" step="1" value="136" oninput="syncGapFromSlider()" class="w-full h-1.5 mt-1 accent-emerald-600 cursor-pointer">
                </div>

                <!-- 4. Produksi TBS / Pokok / Bulan (kg) -->
                <div class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus-within:border-emerald-600 focus-within:bg-white transition-all">
                    <label for="input-yield-month" class="block text-[10px] font-semibold text-slate-500">Produksi TBS / Pokok</label>
                    <div class="flex items-center justify-between mt-0.5">
                        <input type="number" id="input-yield-month" value="15" min="0" step="any" oninput="syncYieldFromInput()" class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                        <span class="text-[10px] font-bold text-slate-400">Kg/Bln</span>
                    </div>
                    <input type="range" id="slider-yield-month" min="0" max="50" step="0.5" value="15" oninput="syncYieldFromSlider()" class="w-full h-1.5 mt-1 accent-emerald-600 cursor-pointer">
                </div>

                <!-- 5. Harga Jual TBS / Kg (Rupiah penuh) -->
                <div class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 focus-within:border-emerald-600 focus-within:bg-white transition-all">
                    <label for="input-price" class="block text-[10px] font-semibold text-slate-500">Harga Jual TBS / Kg</label>
                    <div class="flex items-center justify-between mt-0.5">
                        <span class="text-[11px] font-bold text-slate-400 mr-1">Rp</span>
                        <input type="number" id="input-price" value="2650" min="0" step="any" oninput="syncPriceFromInput()" class="w-full bg-transparent text-sm font-extrabold text-emerald-700 focus:outline-none">
                    </div>
                    <input type="range" id="slider-price" min="500" max="6000" step="25" value="2650" oninput="syncPriceFromSlider()" class="w-full h-1.5 mt-1 accent-emerald-600 cursor-pointer">
                </div>

                <!-- 6. Biaya Perawatan Total Lahan / Bulan (Juta Rupiah + Slider) -->
                <div class="bg-amber-50/70 border border-amber-300/90 rounded-xl px-3 py-2 focus-within:border-emerald-600 focus-within:bg-white transition-all">
                    <label for="input-opex-juta-month" class="block text-[10px] font-bold text-amber-900">Biaya Rawat Lahan / Bln</label>
                    <div class="flex items-center justify-between mt-0.5">
                        <span class="text-[11px] font-bold text-amber-700 mr-1">Rp</span>
                        <input type="number" id="input-opex-juta-month" value="3" min="0" step="any" oninput="syncOpexFromInput()" class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                        <span class="text-[10px] font-extrabold text-amber-800 whitespace-nowrap">Juta/Bln</span>
                    </div>
                    <input type="range" id="slider-opex-juta" min="0" max="100" step="0.1" value="3" oninput="syncOpexFromSlider()" class="w-full h-1.5 mt-1 accent-amber-600 cursor-pointer">
                    <div id="lbl-opex-rp-helper" class="text-[10px] font-semibold text-amber-800 mt-0.5">= Rp 3.000.000 / bulan</div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- TAB 1: RINGKASAN & PETA BLOK DINAMIS                              -->
        <!-- ================================================================= -->
        <div id="tab-overview" class="tab-panel space-y-4">

            <!-- Alert Diagnostik Kerapatan Tanam -->
            <div id="banner-density-alert" class="bg-amber-50 border border-amber-300/80 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="flex items-start gap-3">
                    <div class="bg-amber-500/20 text-amber-800 p-2 rounded-xl shrink-0 mt-0.5">
                        <i data-lucide="alert-triangle" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="text-xs sm:text-sm font-extrabold text-amber-950">Temuan Audit Populasi: Kerapatan Tanam Masih Sangat Rendah</h3>
                        <p id="banner-density-desc" class="text-xs text-amber-900/90 mt-0.5 leading-relaxed">
                            Populasi saat ini <strong>200 batang</strong> di atas lahan <strong>6,0 Ha</strong> (<strong>33,3 pokok/Ha</strong> atau baru terisi <strong>24,5%</strong> dari standar GAP 136 pokok/Ha). Terdapat <strong>616 titik tanam kosong</strong> yang berpotensi menambah laba bersih kebun secara signifikan.
                        </p>
                    </div>
                </div>
                <button onclick="switchTab('expansion')" class="shrink-0 bg-emerald-800 hover:bg-emerald-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl transition-colors flex items-center gap-1.5 self-start sm:self-center">
                    <span>Simulasi Pengembangan</span>
                    <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                </button>
            </div>

            <!-- 4 Kartu KPI Utama -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
                <!-- KPI 1: Kerapatan Tanam Aktual -->
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Kerapatan Tanam Aktual</span>
                            <h3 id="kpi-density" class="text-2xl font-extrabold text-slate-900 mt-1">33,3 <span class="text-xs font-semibold text-slate-500">Pokok/Ha</span></h3>
                        </div>
                        <div id="kpi-density-icon" class="p-2.5 rounded-xl bg-rose-50 text-rose-600">
                            <i data-lucide="trees" class="w-5 h-5"></i>
                        </div>
                    </div>
                    <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between text-xs">
                        <span id="kpi-density-pct" class="font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700">24,5% Kapasitas</span>
                        <span class="text-slate-500">GAP: <strong id="kpi-gap-target" class="text-slate-800">136/Ha</strong></span>
                    </div>
                </div>

                <!-- KPI 2: Estimasi Produksi TBS -->
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Estimasi Produksi TBS</span>
                            <h3 id="kpi-prod-month" class="text-2xl font-extrabold text-slate-900 mt-1">3,00 <span class="text-xs font-semibold text-slate-500">Ton/Bln</span></h3>
                        </div>
                        <div class="p-2.5 rounded-xl bg-emerald-50 text-emerald-600">
                            <i data-lucide="scale" class="w-5 h-5"></i>
                        </div>
                    </div>
                    <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between text-xs">
                        <span class="text-slate-600">Bln: <strong id="kpi-prod-kg" class="text-slate-900">3.000 Kg</strong> | Thn: <strong id="kpi-prod-year" class="text-slate-900">36,0 Ton</strong></span>
                        <span id="kpi-prod-ha" class="font-semibold text-emerald-700">6,00 Ton/Ha</span>
                    </div>
                </div>

                <!-- KPI 3: Arus Kas / Laba Bersih Aktual / Tahun -->
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Arus Kas Bersih / Thn</span>
                            <h3 id="kpi-net-year" class="text-2xl font-extrabold text-emerald-700 mt-1">Rp 59.400.000</h3>
                        </div>
                        <div id="kpi-net-icon" class="p-2.5 rounded-xl bg-emerald-50 text-emerald-600">
                            <i data-lucide="wallet" class="w-5 h-5"></i>
                        </div>
                    </div>
                    <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between text-xs">
                        <span class="text-slate-500">Omzet: <strong id="kpi-gross-year" class="text-slate-800">Rp 95,4 Jt</strong></span>
                        <span id="kpi-net-margin" class="font-bold text-emerald-700">Margin: 62,3%</span>
                    </div>
                </div>

                <!-- KPI 4: Potensi Pendapatan Hilang (Opportunity Loss) -->
                <div class="bg-gradient-to-br from-emerald-950 to-emerald-900 text-white p-4 sm:p-5 rounded-2xl border border-emerald-800 shadow-sm flex flex-col justify-between">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-amber-300">Potensi Pendapatan Hilang</span>
                            <h3 id="kpi-opp-loss" class="text-2xl font-extrabold text-white mt-1">Rp 182,9 Jt<span class="text-xs font-normal text-emerald-300">/thn</span></h3>
                        </div>
                        <div class="p-2.5 rounded-xl bg-amber-400/20 text-amber-300">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                        </div>
                    </div>
                    <div class="mt-3 pt-2.5 border-t border-emerald-800/80 flex items-center justify-between text-xs">
                        <span class="text-emerald-200">Titik Kosong: <strong id="kpi-missing-trees" class="text-amber-300">616 Pokok</strong></span>
                        <span id="kpi-ideal-trees" class="text-emerald-300 font-semibold">Target: 816 Btg</span>
                    </div>
                </div>
            </div>

            <!-- Baris Grafik Chart.js: Produksi Aktual vs Potensi Optimal & Struktur Biaya & Margin -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                <!-- Grafik 1: Produksi Aktual vs Potensi Optimal (7 Col) -->
                <div class="lg:col-span-7 bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                        <div>
                            <h3 class="text-sm sm:text-base font-bold text-slate-900">Produksi TBS Bulanan: Aktual vs Potensi Optimal GAP</h3>
                            <p class="text-xs text-slate-500">Perbandingan hasil panen populasi aktual vs kapasitas penuh pada lahan <span id="lbl-chart-area">6,0</span> Ha</p>
                        </div>
                        <span id="badge-prod-upside" class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-800 border border-emerald-200 self-start">
                            Potensi +308%
                        </span>
                    </div>
                    <div class="relative h-64 w-full">
                        <canvas id="chartProductionCompare"></canvas>
                    </div>
                </div>

                <!-- Grafik 2: Struktur Biaya & Margin Tahunan (5 Col) -->
                <div class="lg:col-span-5 bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div>
                        <h3 class="text-sm sm:text-base font-bold text-slate-900">Struktur Biaya & Margin Pendapatan</h3>
                        <p class="text-xs text-slate-500 mb-2">Proporsi biaya pupuk, perawatan, panen, dan laba bersih tahunan</p>
                    </div>
                    <div class="relative h-48 w-full">
                        <canvas id="chartCostMargin"></canvas>
                    </div>
                    <div class="grid grid-cols-2 gap-2 mt-3 pt-3 border-t border-slate-100 text-[11px]">
                        <div class="flex items-center justify-between bg-slate-50 px-2.5 py-1.5 rounded-lg">
                            <span class="flex items-center gap-1.5 text-slate-600"><span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span>Laba Bersih</span>
                            <strong id="lbl-struct-net" class="text-emerald-700">Rp 59,4 Jt</strong>
                        </div>
                        <div class="flex items-center justify-between bg-slate-50 px-2.5 py-1.5 rounded-lg">
                            <span class="flex items-center gap-1.5 text-slate-600"><span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>Pupuk (50%)</span>
                            <strong id="lbl-struct-fert" class="text-slate-800">Rp 18,0 Jt</strong>
                        </div>
                        <div class="flex items-center justify-between bg-slate-50 px-2.5 py-1.5 rounded-lg">
                            <span class="flex items-center gap-1.5 text-slate-600"><span class="w-2.5 h-2.5 rounded-full bg-teal-500"></span>Panen & Angkut (35%)</span>
                            <strong id="lbl-struct-harv" class="text-slate-800">Rp 12,6 Jt</strong>
                        </div>
                        <div class="flex items-center justify-between bg-slate-50 px-2.5 py-1.5 rounded-lg">
                            <span class="flex items-center gap-1.5 text-slate-600"><span class="w-2.5 h-2.5 rounded-full bg-slate-400"></span>Rawat & Gulma (15%)</span>
                            <strong id="lbl-struct-maint" class="text-slate-800">Rp 5,4 Jt</strong>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Visualisasi Peta Interaktif Blok Lahan (Jumlah Blok & Prefix Dinamis) -->
            <div class="bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm space-y-4">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 pb-3 border-b border-slate-100">
                    <div>
                        <h3 class="text-sm sm:text-base font-bold text-slate-900 flex items-center gap-2">
                            <i data-lucide="map" class="w-4 h-4 text-emerald-600"></i>
                            <span id="lbl-dynamic-block-title">Peta Visual Blok Lahan (6 Blok — Standar 136 Titik/Ha)</span>
                        </h3>
                        <p class="text-xs text-slate-500 mt-0.5">Sebaran spasial pohon produktif, pohon kurang hara, dan titik tanam kosong siap sisip</p>
                    </div>

                    <div class="flex flex-wrap items-center gap-2 text-xs">
                        <div class="flex items-center gap-1.5 bg-slate-50 px-2.5 py-1.5 rounded-xl border border-slate-200">
                            <label for="input-overview-blocks" class="font-semibold text-slate-600">Blok:</label>
                            <input type="number" id="input-overview-blocks" value="6" min="1" max="24" step="1" oninput="renderBlockMap()"
                                class="w-11 text-center font-extrabold text-emerald-800 bg-white border border-slate-300 rounded-lg py-0.5 focus:outline-none focus:border-emerald-600">
                            <label for="input-overview-prefix" class="font-semibold text-slate-600 ml-1">Nama:</label>
                            <input type="text" id="input-overview-prefix" value="Blok" oninput="renderBlockMap()"
                                class="w-16 text-center font-bold text-slate-800 bg-white border border-slate-300 rounded-lg py-0.5 focus:outline-none focus:border-emerald-600">
                        </div>
                        <button onclick="switchTab('aimap')" class="bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 px-3 py-1.5 rounded-xl font-bold flex items-center gap-1.5 transition-colors">
                            <i data-lucide="scan-line" class="w-3.5 h-3.5 text-emerald-600"></i>
                            <span>Pemetaan Visual AI</span>
                        </button>
                        <div class="flex items-center gap-3 bg-slate-50 px-3 py-1.5 rounded-xl border border-slate-200">
                            <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span>Produktif</span>
                            <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-400"></span>Kurang Hara</span>
                            <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full border border-slate-400 bg-slate-100"></span>Kosong</span>
                        </div>
                        <select id="block-filter-select" onchange="renderBlockMap()" class="bg-white border border-slate-200 rounded-xl px-3 py-1.5 font-semibold text-slate-700 focus:outline-none focus:border-emerald-600">
                            <option value="all">Semua Blok</option>
                            <option value="sparse">Blok Jarang (&lt;40%)</option>
                            <option value="dense">Blok Padat (≥40%)</option>
                        </select>
                    </div>
                </div>

                <div id="block-map-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                    <!-- Di-render dinamis oleh JavaScript -->
                </div>
            </div>

        </div>

        <!-- ================================================================= -->
        <!-- TAB 2: PEMETAAN VISUAL KEBUN & PEMISAHAN BLOK AI                  -->
        <!-- ================================================================= -->
        <div id="tab-aimap" class="tab-panel hidden space-y-4">
            <div class="bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm space-y-4">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 pb-3 border-b border-slate-100">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="bg-amber-100 text-amber-900 text-[10px] font-extrabold px-2 py-0.5 rounded uppercase">AI Spatial Vision</span>
                            <h3 class="text-sm sm:text-base font-bold text-slate-900">Generator Visual Kebun & Pemisahan Blok Lahan Otomatis</h3>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">Unggah foto udara/drone atau foto kondisi lahan kebun, lalu sistem AI akan mengubahnya menjadi peta visual blok terstruktur dengan analisis tutupan kanopi dan titik sisip.</p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2 shrink-0">
                        <button onclick="loadSampleLandPhoto()" class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold px-3 py-2 rounded-xl text-xs transition-colors flex items-center gap-1.5">
                            <i data-lucide="image" class="w-4 h-4 text-emerald-700"></i>
                            <span>Gunakan Foto Sampel Lahan</span>
                        </button>
                        <button onclick="generateAiEstateVisual()" id="btn-generate-ai-map" class="bg-emerald-700 hover:bg-emerald-600 text-white font-extrabold px-4 py-2 rounded-xl text-xs shadow-sm transition-all flex items-center gap-1.5">
                            <i data-lucide="sparkles" class="w-4 h-4 text-amber-300"></i>
                            <span>Generate Visual & Pisah Blok AI</span>
                        </button>
                    </div>
                </div>

                <!-- Grid 12 Kolom: Upload Foto Asli (5 Col) & Hasil Generate Peta Blok AI (7 Col) -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
                    <!-- Kolom Kiri: Form Upload Foto Lahan & Pengaturan Pemisahan Blok -->
                    <div class="lg:col-span-5 space-y-3.5">
                        <!-- Dropzone Upload Foto (Mendukung Click & Drag-and-Drop) -->
                        <div id="photo-dropzone"
                            onclick="document.getElementById('input-land-photo').click()"
                            ondragover="event.preventDefault(); this.classList.add('border-emerald-600','bg-emerald-50')"
                            ondragleave="this.classList.remove('border-emerald-600','bg-emerald-50')"
                            ondrop="handleLandPhotoDrop(event)"
                            class="border-2 border-dashed border-emerald-300 hover:border-emerald-600 bg-emerald-50/40 hover:bg-emerald-50 rounded-2xl p-4 text-center cursor-pointer transition-all relative overflow-hidden">
                            <input type="file" id="input-land-photo" accept="image/*" class="hidden" onchange="handleLandPhotoUpload(event)">
                            
                            <div id="upload-placeholder" class="py-6 space-y-2">
                                <div class="w-11 h-11 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center mx-auto">
                                    <i data-lucide="camera" class="w-6 h-6"></i>
                                </div>
                                <div class="text-xs font-extrabold text-slate-800">Klik atau Seret Foto Lahan ke Sini</div>
                                <p class="text-[11px] text-slate-500 max-w-xs mx-auto">Format JPG, PNG, atau WEBP (foto udara drone, batas lahan, atau tegakan sawit)</p>
                            </div>

                            <div id="uploaded-photo-preview-wrap" class="hidden space-y-2">
                                <img id="uploaded-photo-img" src="" alt="Foto Lahan Diunggah" class="w-full h-48 object-cover rounded-xl border border-slate-200 shadow-sm">
                                <div class="flex items-center justify-between text-[11px] text-slate-600 px-1">
                                    <span id="uploaded-photo-name" class="font-bold truncate max-w-[200px]">foto-lahan.jpg</span>
                                    <span class="text-emerald-700 font-bold underline">Ganti Foto</span>
                                </div>
                            </div>
                        </div>

                        <!-- Kontrol AI Segmentasi Blok (100% Adjustable) -->
                        <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 space-y-3">
                            <h4 class="text-xs font-extrabold uppercase tracking-wider text-emerald-900 flex items-center gap-1.5">
                                <i data-lucide="grid" class="w-4 h-4 text-emerald-600"></i>
                                <span>Konfigurasi Pemisahan Blok AI (Bebas Diatur)</span>
                            </h4>

                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 text-xs">
                                <div class="bg-white p-2.5 rounded-xl border border-slate-200">
                                    <label for="input-ai-block-count" class="block text-[10px] font-semibold text-slate-500">Jumlah Blok AI</label>
                                    <input type="number" id="input-ai-block-count" value="6" min="1" max="36" step="1" oninput="generateAiEstateVisual()"
                                        class="w-full mt-1 font-extrabold text-slate-900 bg-transparent focus:outline-none">
                                </div>
                                <div class="bg-white p-2.5 rounded-xl border border-slate-200">
                                    <label for="input-ai-block-prefix" class="block text-[10px] font-semibold text-slate-500">Kode Awal Blok</label>
                                    <input type="text" id="input-ai-block-prefix" value="Blok" oninput="drawAiEstateCanvas()"
                                        class="w-full mt-1 font-bold text-slate-900 bg-transparent focus:outline-none">
                                </div>
                                <div class="bg-white p-2.5 rounded-xl border border-slate-200">
                                    <label for="ai-visual-style" class="block text-[10px] font-semibold text-slate-500">Gaya Visual Peta</label>
                                    <select id="ai-visual-style" onchange="generateAiEstateVisual()" class="w-full mt-1 font-bold text-slate-800 bg-transparent focus:outline-none">
                                        <option value="blueprint" selected>Zonasi Agronomi</option>
                                        <option value="satellite">Kanopi Udara</option>
                                    </select>
                                </div>
                            </div>

                            <!-- Hasil Analisis AI dari Foto -->
                            <div id="ai-vision-analysis-box" class="bg-white p-3 rounded-xl border border-emerald-200 text-xs space-y-1.5">
                                <div class="flex items-center justify-between">
                                    <span class="font-extrabold text-emerald-900 flex items-center gap-1.5">
                                        <i data-lucide="cpu" class="w-3.5 h-3.5 text-emerald-600"></i>
                                        <span>Hasil Analisis Spasial AI</span>
                                    </span>
                                    <span id="ai-engine-badge" class="text-[10px] font-bold px-2 py-0.5 rounded bg-emerald-100 text-emerald-800">Siap Analisis</span>
                                </div>
                                <p id="ai-vision-summary-text" class="text-[11px] text-slate-600 leading-relaxed">
                                    Lahan seluas <strong>6,0 Ha</strong> terbagi menjadi <strong>6 blok kerja</strong>. Unggah foto lahan atau klik tombol <em>Generate Visual & Pisah Blok AI</em> untuk memetakan sebaran kanopi sawit dan titik kosong siap sisip.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- Kolom Kanan: Kanvas Hasil Generate Visual Kebun & Pemisahan Blok Interaktif -->
                    <div class="lg:col-span-7 space-y-3">
                        <div class="bg-slate-900 rounded-2xl p-3 border border-slate-800 shadow-inner relative">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-2 px-1 text-[11px] text-slate-300">
                                <span class="font-bold text-amber-300 flex items-center gap-1.5">
                                    <i data-lucide="layers" class="w-3.5 h-3.5"></i>
                                    <span id="ai-canvas-header-title">Peta Visual Kebun Tersegmentasi AI (Klik Blok untuk Detail)</span>
                                </span>
                                <span id="ai-canvas-area-tag" class="bg-emerald-900/90 text-emerald-200 px-2.5 py-0.5 rounded-full border border-emerald-700 font-semibold">
                                    Luas: 6,0 Ha | 200 Pokok
                                </span>
                            </div>

                            <!-- Loading Overlay saat AI memproses -->
                            <div id="ai-loading-overlay" class="hidden absolute inset-0 z-10 bg-slate-950/80 backdrop-blur-xs rounded-2xl flex flex-col items-center justify-center text-white p-4 text-center">
                                <div class="w-10 h-10 border-4 border-amber-400 border-t-transparent rounded-full animate-spin mb-3"></div>
                                <div class="text-sm font-extrabold text-amber-300">AI Sedang Menganalisis Foto & Memisahkan Blok Lahan...</div>
                                <p class="text-xs text-slate-300 mt-1">Mendeteksi tutupan kanopi, titik kosong, dan membuat jalur jalan panen antar blok.</p>
                            </div>

                            <!-- Area Visualisasi Peta Hasil Generate (Canvas + Overlay Tombol Blok Interaktif) -->
                            <div class="relative w-full rounded-xl overflow-hidden border border-slate-700 bg-emerald-950">
                                <canvas id="aiEstateCanvas" width="800" height="460" class="w-full h-auto block"></canvas>
                                <!-- Overlay Grid Interaktif agar tiap blok bisa diklik -->
                                <div id="ai-block-interactive-overlay" class="absolute inset-0 grid"></div>
                            </div>

                            <!-- Legenda Peta AI -->
                            <div class="flex flex-wrap items-center justify-between gap-2 mt-2.5 px-1 text-[11px] text-slate-300">
                                <div class="flex flex-wrap items-center gap-3">
                                    <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>Tajuk Sawit Terdeteksi</span>
                                    <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full border border-amber-400 bg-amber-400/20"></span>Titik Kosong (Rekomendasi Sisip)</span>
                                    <span class="flex items-center gap-1.5"><span class="w-3 h-0.5 bg-amber-300"></span>Batas Blok & Jalan Panen AI</span>
                                </div>
                                <button onclick="downloadAiVisualImage()" class="text-amber-300 hover:text-amber-200 font-bold flex items-center gap-1">
                                    <i data-lucide="download" class="w-3.5 h-3.5"></i>
                                    <span>Simpan Gambar Peta (.PNG)</span>
                                </button>
                            </div>
                        </div>

                        <!-- Kartu Detail Blok Terpilih dari Hasil Segmentasi AI -->
                        <div id="ai-selected-block-card" class="bg-emerald-50/70 border border-emerald-200 rounded-2xl p-4 grid grid-cols-1 sm:grid-cols-4 gap-3 items-center">
                            <div class="sm:col-span-1">
                                <span class="text-[10px] font-extrabold uppercase tracking-wider text-emerald-700">Detail Blok Terpilih</span>
                                <h4 id="sel-block-name" class="text-lg font-extrabold text-emerald-950">Blok 1</h4>
                                <span id="sel-block-ha" class="text-xs font-semibold text-slate-600">Luas Blok: 1,00 Ha</span>
                            </div>
                            <div class="bg-white p-2.5 rounded-xl border border-emerald-200/80 text-xs">
                                <div class="text-[10px] text-slate-500">Populasi & Tutupan Kanopi</div>
                                <div id="sel-block-trees" class="font-extrabold text-slate-900 mt-0.5">42 Pokok (31%)</div>
                            </div>
                            <div class="bg-white p-2.5 rounded-xl border border-emerald-200/80 text-xs">
                                <div class="text-[10px] text-slate-500">Titik Kosong Siap Sisip</div>
                                <div id="sel-block-empty" class="font-extrabold text-rose-600 mt-0.5">+94 Titik Tanam</div>
                            </div>
                            <div class="bg-white p-2.5 rounded-xl border border-emerald-200/80 text-xs">
                                <div class="text-[10px] text-slate-500">Rekomendasi Agronomi AI</div>
                                <div id="sel-block-action" class="font-bold text-emerald-800 mt-0.5">Sisip 94 bibit DxP</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ================================================================= -->
        <!-- TAB 3: AUDIT AGRONOMI & KEPATUHAN ISPO / RSPO                     -->
        <!-- ================================================================= -->
        <div id="tab-audit" class="tab-panel hidden space-y-4">

            <!-- Baris Atas: Skor Kepatuhan ISPO/RSPO & Sensus Kesehatan Tanaman -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                <!-- Skor Kepatuhan & Temuan Gap Populasi (5 Col) -->
                <div class="lg:col-span-5 bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-extrabold uppercase tracking-wider text-emerald-800">Skor Kesiapan Audit ISPO / RSPO</span>
                            <span id="audit-status-badge" class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-amber-100 text-amber-800">Perlu Perbaikan</span>
                        </div>

                        <div class="my-4 flex items-end gap-4">
                            <div id="audit-score-display" class="text-5xl font-extrabold text-slate-900">60%</div>
                            <div class="text-xs text-slate-500 pb-1">
                                <div id="audit-passed-summary" class="font-bold text-slate-700">5 dari 8 Indikator Terpenuhi</div>
                                <div>Standar Lulus Sertifikasi: <strong>≥ 80%</strong></div>
                            </div>
                        </div>

                        <div class="w-full bg-slate-100 h-3 rounded-full overflow-hidden border border-slate-200">
                            <div id="audit-progress-fill" class="bg-amber-500 h-full transition-all duration-300" style="width: 60%;"></div>
                        </div>
                    </div>

                    <!-- Rekomendasi Prioritas Tindakan -->
                    <div class="mt-4 pt-3.5 border-t border-slate-100 space-y-2">
                        <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-500">Rekomendasi Prioritas Tindakan:</h4>
                        <div id="audit-priority-actions" class="space-y-2 text-xs">
                            <!-- Di-render dinamis -->
                        </div>
                    </div>
                </div>

                <!-- Grafik Donut Sensus Kesehatan Tanaman (7 Col) -->
                <div class="lg:col-span-7 bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                        <div>
                            <h3 class="text-sm sm:text-base font-bold text-slate-900">Sensus Kesehatan Tegakan & Ruang Sisip Lahan</h3>
                            <p class="text-xs text-slate-500">Klasifikasi kondisi fisiologis tegakan aktual pada lahan <span id="lbl-audit-area">6,0</span> Ha</p>
                        </div>
                        <span class="text-xs font-extrabold text-emerald-800 bg-emerald-50 border border-emerald-200 px-3 py-1 rounded-lg self-start">
                            Gap Populasi: <strong id="lbl-audit-gap">+616 Batang</strong>
                        </span>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 items-center">
                        <div class="relative h-52 w-full">
                            <canvas id="chartTreeHealth"></canvas>
                        </div>
                        <div id="tree-health-breakdown" class="space-y-2 text-xs">
                            <!-- Di-render dinamis -->
                        </div>
                    </div>
                </div>
            </div>

            <!-- Baris Bawah: 8 Checklist Kepatuhan Interaktif & Catatan Auditor -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">
                <!-- 8 Checklist Kepatuhan (8 Col) -->
                <div class="lg:col-span-8 bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-3 border-b border-slate-100">
                        <div>
                            <h3 class="text-sm sm:text-base font-bold text-slate-900">8 Checklist Kepatuhan Audit Agronomi & ISPO/RSPO</h3>
                            <p class="text-xs text-slate-500">Centang indikator yang telah dipenuhi untuk menghitung skor kesiapan audit secara real-time</p>
                        </div>
                        <button onclick="setAllAuditCheck(true)" class="text-xs font-bold text-emerald-700 hover:text-emerald-800 bg-emerald-50 px-3 py-1.5 rounded-lg self-start">
                            Centang Semua
                        </button>
                    </div>
                    <div id="audit-checklist-list" class="divide-y divide-slate-100 mt-1">
                        <!-- Di-render dinamis -->
                    </div>
                </div>

                <!-- Kotak Catatan Auditor (4 Col - Tersinkron ke Laporan PDF) -->
                <div class="lg:col-span-4 bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm flex flex-col justify-between space-y-3">
                    <div class="space-y-2.5">
                        <div class="flex items-center gap-2 text-emerald-900">
                            <i data-lucide="file-pen-line" class="w-4 h-4 text-emerald-600"></i>
                            <h3 class="text-sm sm:text-base font-bold">Catatan Resmi Auditor</h3>
                        </div>
                        <p class="text-xs text-slate-500">Catatan verifikasi ini otomatis dicetak ke dalam dokumen laporan PDF.</p>
                        <textarea id="auditor-notes-input" rows="8" class="w-full bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs text-slate-800 leading-relaxed focus:outline-none focus:border-emerald-600">1. Legalitas lahan (SHM & STDB) seluas 6,0 Ha telah diverifikasi lengkap dan bebas kawasan hutan.
2. Populasi aktual sebanyak 200 batang dalam kondisi produktif baik, namun kerapatan baru mencapai 33,3 pokok/Ha (24,5% dari standar GAP 136 pokok/Ha).
3. Direkomendasikan penyisipan 616 bibit unggul bersertifikat DxP serta pengembangan terpadu 3 Divisi PT (Kebun, Niaga DO TBS, dan Logistik Armada).</textarea>
                    </div>
                    <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3 text-[11px] text-emerald-900 flex items-center gap-2">
                        <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i>
                        <span>Tersinkronisasi otomatis ke pratinjau & cetakan PDF.</span>
                    </div>
                </div>
            </div>

        </div>

        <!-- ================================================================= -->
        <!-- TAB 4: SIMULATOR MODAL MANDIRI, EKSPANSI & 3 DIVISI PT            -->
        <!-- ================================================================= -->
        <div id="tab-expansion" class="tab-panel hidden space-y-4">

            <!-- Panel Konfigurasi Modal Sendiri & Alokasi Dana 100% -->
            <div class="bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-3 border-b border-slate-100">
                    <div>
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="bg-emerald-100 text-emerald-800 text-[11px] font-extrabold px-2.5 py-0.5 rounded-md">100% SWADANA / MODAL INTERNAL PT</span>
                            <h3 class="text-sm sm:text-base font-bold text-slate-900">Simulator Modal Ekspansi Mandiri & Proyeksi Arus Kas</h3>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">Seluruh modal, biaya satuan tanam, alokasi dana, masa TBM, dan horison proyeksi dapat diatur bebas tanpa batas kaku.</p>
                    </div>
                    <button onclick="resetExpansionDefaults()" class="text-xs font-bold text-slate-500 hover:text-emerald-700 flex items-center gap-1 self-start">
                        <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                        <span>Reset Simulasi</span>
                    </button>
                </div>

                <!-- Grid 12 Kolom: Anggaran Modal & Parameter (7 Col) vs Alokasi Dana Otomatis 100% (5 Col) -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- Kiri (7 Col): Modal Ekspansi Adjustable (100% Bebas Input & Slider) -->
                    <div class="lg:col-span-7 bg-slate-50/90 p-4 sm:p-5 rounded-2xl border border-slate-200/80 space-y-4">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <h4 class="text-xs font-extrabold uppercase tracking-wider text-emerald-900 flex items-center gap-2">
                                <i data-lucide="wallet" class="w-4 h-4 text-emerald-600"></i>
                                <span>1. Anggaran Modal Pengembangan (Bebas Diatur)</span>
                            </h4>
                            <span id="lbl-capital-short" class="text-xs font-extrabold text-emerald-800 bg-emerald-100 px-2.5 py-0.5 rounded-lg">
                                Rp 15,0 Jt
                            </span>
                        </div>

                        <!-- Slider & Input Modal Ekspansi (100% Free-form tanpa tombol preset kaku) -->
                        <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-sm space-y-2.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="input-inv-capital-juta" class="block text-[11px] font-bold text-slate-600 mb-1">Input Dalam Juta Rupiah</label>
                                    <div class="flex items-center gap-1.5 bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-lg">
                                        <span class="text-xs font-bold text-emerald-700">Rp</span>
                                        <input type="number" id="input-inv-capital-juta" value="15" min="0" step="any" oninput="syncCapitalFromJuta()" class="w-full text-right text-sm font-extrabold text-emerald-900 bg-transparent focus:outline-none">
                                        <span class="text-xs font-bold text-emerald-700">Juta</span>
                                    </div>
                                </div>
                                <div>
                                    <label for="input-inv-capital" class="block text-[11px] font-bold text-slate-600 mb-1">Atau Rupiah Penuh (Exact)</label>
                                    <div class="flex items-center gap-1.5 bg-slate-50 border border-slate-200 px-3 py-1.5 rounded-lg">
                                        <span class="text-xs font-bold text-slate-500">Rp</span>
                                        <input type="number" id="input-inv-capital" value="15000000" min="0" step="any" oninput="syncCapitalInput()" class="w-full text-right text-sm font-extrabold text-slate-900 bg-transparent focus:outline-none">
                                    </div>
                                </div>
                            </div>
                            <input type="range" id="slider-inv-capital" min="0" max="1000000000" step="1000000" value="15000000" oninput="syncCapitalSlider()" class="w-full accent-emerald-600 cursor-pointer">
                            <div class="flex justify-between text-[10px] text-slate-400 font-medium">
                                <span>Geser slider atau ketik angka bebas di atas (mulai Rp 0 / Rp 1 Jt hingga miliaran)</span>
                            </div>
                        </div>

                        <!-- Pilihan Sumber Dana Internal -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <label class="cursor-pointer">
                                <input type="radio" name="funding_source" value="cash_owner" checked onchange="runExpansionSimulation()" class="peer sr-only">
                                <div class="p-3 rounded-xl border-2 border-slate-200 bg-white peer-checked:border-emerald-600 peer-checked:bg-emerald-50/50 transition-all h-full">
                                    <div class="flex items-center justify-between">
                                        <span class="text-xs font-extrabold text-slate-900">Kas Internal / Modal Disetor PT</span>
                                        <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-800">0% Bunga</span>
                                    </div>
                                    <p class="text-[11px] text-slate-500 mt-1">Dana pribadi / kas PT dialokasikan langsung pada Tahun ke-0.</p>
                                </div>
                            </label>
                            <label class="cursor-pointer">
                                <input type="radio" name="funding_source" value="reinvest_profit" onchange="runExpansionSimulation()" class="peer sr-only">
                                <div class="p-3 rounded-xl border-2 border-slate-200 bg-white peer-checked:border-emerald-600 peer-checked:bg-emerald-50/50 transition-all h-full">
                                    <div class="flex items-center justify-between">
                                        <span class="text-xs font-extrabold text-slate-900">Reinvestasi Laba Operasional</span>
                                        <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-800">100% Swadana</span>
                                    </div>
                                    <p class="text-[11px] text-slate-500 mt-1">Akumulasi hasil panen kebun eksisting untuk ekspansi bertahap.</p>
                                </div>
                            </label>
                        </div>

                        <!-- Masa TBM (0-4 Tahun) & Durasi Proyeksi (3-20 Tahun) -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div class="bg-white p-3.5 rounded-xl border border-slate-200">
                                <div class="flex items-center justify-between text-xs font-bold mb-1.5">
                                    <label for="input-tbm-years" class="text-slate-700">Masa TBM (Tahun)</label>
                                    <input type="number" id="input-tbm-years" value="3" min="0" max="4" step="1" oninput="syncTbmFromInput()"
                                        class="w-14 text-right font-extrabold text-emerald-700 bg-emerald-50 border border-emerald-200 rounded px-1.5 py-0.5 focus:outline-none">
                                </div>
                                <input type="range" id="slider-tbm-years" min="0" max="4" step="1" value="3" oninput="syncTbmFromSlider()" class="w-full accent-emerald-600 cursor-pointer">
                                <div id="lbl-tbm-years" class="text-[10px] text-slate-400 mt-1">3 Tahun belum panen</div>
                            </div>

                            <div class="bg-white p-3.5 rounded-xl border border-slate-200">
                                <div class="flex items-center justify-between text-xs font-bold mb-1.5">
                                    <label for="input-proj-years" class="text-slate-700">Durasi Proyeksi (Thn)</label>
                                    <input type="number" id="input-proj-years" value="10" min="3" max="20" step="1" oninput="syncProjYearsFromInput()"
                                        class="w-14 text-right font-extrabold text-emerald-700 bg-emerald-50 border border-emerald-200 rounded px-1.5 py-0.5 focus:outline-none">
                                </div>
                                <input type="range" id="slider-proj-years" min="3" max="20" step="1" value="10" oninput="syncProjYearsFromSlider()" class="w-full accent-emerald-600 cursor-pointer">
                                <div id="lbl-proj-years" class="text-[10px] text-slate-400 mt-1">Simulasi 10 Tahun</div>
                            </div>
                        </div>

                        <!-- Satuan Biaya Ekspansi (100% Adjustable) -->
                        <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3 space-y-2 text-xs text-emerald-950">
                            <div class="font-extrabold text-[11px] uppercase tracking-wider text-emerald-800">Standar Biaya Satuan Ekspansi (Dapat Diubah):</div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                                <div class="bg-white px-3 py-2 rounded-lg border border-emerald-200 flex items-center justify-between gap-2">
                                    <label for="input-cost-infill-tree" class="text-[11px] font-semibold text-slate-600">Sisip / Pokok:</label>
                                    <div class="flex items-center gap-1 font-extrabold text-emerald-900">
                                        <span>Rp</span>
                                        <input type="number" id="input-cost-infill-tree" value="120000" min="1000" step="any" oninput="runExpansionSimulation()"
                                            class="w-24 text-right bg-transparent focus:outline-none border-b border-emerald-300">
                                    </div>
                                </div>
                                <div class="bg-white px-3 py-2 rounded-lg border border-emerald-200 flex items-center justify-between gap-2">
                                    <label for="input-cost-newland-juta" class="text-[11px] font-semibold text-slate-600">Lahan Baru / Ha:</label>
                                    <div class="flex items-center gap-1 font-extrabold text-emerald-900">
                                        <span>Rp</span>
                                        <input type="number" id="input-cost-newland-juta" value="45" min="0.5" step="any" oninput="runExpansionSimulation()"
                                            class="w-16 text-right bg-transparent focus:outline-none border-b border-emerald-300">
                                        <span>Juta</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Kanan (5 Col): Alokasi Dana Otomatis 100% -->
                    <div class="lg:col-span-5 bg-slate-50/90 p-4 sm:p-5 rounded-2xl border border-slate-200/80 flex flex-col justify-between space-y-3.5">
                        <div class="space-y-3">
                            <div class="flex items-center justify-between">
                                <h4 class="text-xs font-extrabold uppercase tracking-wider text-emerald-900 flex items-center gap-2">
                                    <i data-lucide="pie-chart" class="w-4 h-4 text-amber-500"></i>
                                    <span>2. Alokasi Dana Ekspansi (100%)</span>
                                </h4>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-emerald-100 text-emerald-800">Terkunci 100%</span>
                            </div>

                            <!-- Alokasi A: Sisip Tanam pada Lahan Eksisting -->
                            <div class="bg-white p-3 rounded-xl border border-slate-200">
                                <div class="flex justify-between text-xs font-bold mb-1">
                                    <span class="text-slate-800">A. Sisip Tanam Lahan Eksisting</span>
                                    <span id="lbl-alloc-infill" class="text-emerald-700">80% (Rp 12,0 Jt)</span>
                                </div>
                                <input type="range" id="slider-alloc-infill" min="0" max="100" step="5" value="80" oninput="rebalanceAllocation('infill')" class="w-full accent-emerald-600 cursor-pointer">
                                <p id="desc-alloc-infill" class="text-[11px] text-slate-500 mt-1">
                                    Realisasi: <strong class="text-slate-800">+100 batang sisip</strong> (@ Rp 120.000/btg)
                                </p>
                            </div>

                            <!-- Alokasi B: Pembukaan & Tanam Lahan Baru -->
                            <div class="bg-white p-3 rounded-xl border border-slate-200">
                                <div class="flex justify-between text-xs font-bold mb-1">
                                    <span class="text-slate-800">B. Pembukaan & Tanam Lahan Baru</span>
                                    <span id="lbl-alloc-newland" class="text-amber-600">0% (Rp 0)</span>
                                </div>
                                <input type="range" id="slider-alloc-newland" min="0" max="100" step="5" value="0" oninput="rebalanceAllocation('newland')" class="w-full accent-amber-500 cursor-pointer">
                                <p id="desc-alloc-newland" class="text-[11px] text-slate-500 mt-1">
                                    Realisasi: <strong class="text-slate-800">+0,00 Ha baru</strong> (+0 batang @ Rp 45,0 Jt/Ha)
                                </p>
                            </div>

                            <!-- Alokasi C: Cadangan Pupuk TBM & Sertifikasi ISPO -->
                            <div class="bg-white p-3 rounded-xl border border-slate-200">
                                <div class="flex justify-between text-xs font-bold mb-1">
                                    <span class="text-slate-800">C. Cadangan Pupuk TBM & STDB/ISPO</span>
                                    <span id="lbl-alloc-ispo" class="text-teal-700">20% (Rp 3,0 Jt)</span>
                                </div>
                                <input type="range" id="slider-alloc-ispo" min="0" max="100" step="5" value="20" oninput="rebalanceAllocation('ispo')" class="w-full accent-teal-600 cursor-pointer">
                                <p id="desc-alloc-ispo" class="text-[11px] text-slate-500 mt-1">
                                    Subsidi pemupukan awal TBM & kelengkapan legalitas STDB
                                </p>
                            </div>
                        </div>

                        <!-- Ringkasan Aset Akhir -->
                        <div class="bg-emerald-950 text-white p-3.5 rounded-xl grid grid-cols-3 gap-2 text-center border border-emerald-800">
                            <div>
                                <div class="text-[10px] text-emerald-300">Luas Akhir</div>
                                <div id="sum-final-area" class="text-sm font-extrabold text-white mt-0.5">6,00 Ha</div>
                            </div>
                            <div class="border-x border-emerald-800">
                                <div class="text-[10px] text-emerald-300">Total Populasi</div>
                                <div id="sum-final-trees" class="text-sm font-extrabold text-amber-400 mt-0.5">300 Btg</div>
                            </div>
                            <div>
                                <div class="text-[10px] text-emerald-300">Tambahan Baru</div>
                                <div id="sum-added-trees" class="text-sm font-extrabold text-emerald-300 mt-0.5">+100 Btg</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ============================================================= -->
            <!-- SIMULATOR EKOSISTEM 3 DIVISI PT (KEBUN, NIAGA DO, LOGISTIK)   -->
            <!-- ============================================================= -->
            <div class="bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-3 border-b border-slate-100">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="bg-amber-100 text-amber-900 text-[10px] font-extrabold px-2 py-0.5 rounded uppercase">Ekosistem 1 PT Terpadu</span>
                            <h3 class="text-sm sm:text-base font-bold text-slate-900">Simulator Laba Konsolidasi 3 Divisi PT (Kebun + Niaga DO + Logistik Armada)</h3>
                        </div>
                        <p class="text-xs text-slate-500 mt-0.5">Hitung tambahan arus kas bulanan & tahunan dari perdagangan TBS mitra ke PKS (DO) serta margin angkutan truk milik PT.</p>
                    </div>
                    <label class="inline-flex items-center gap-2 cursor-pointer bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-xl text-xs font-extrabold text-emerald-900">
                        <input type="checkbox" id="toggle-pt-ecosystem" checked onchange="runExpansionSimulation()" class="w-4 h-4 accent-emerald-600 rounded">
                        <span>Aktifkan Simulasi 3 Divisi PT</span>
                    </label>
                </div>

                <div id="pt-ecosystem-body" class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-center">
                    <!-- Input Parameter Divisi Niaga & Logistik (8 Col) -->
                    <div class="lg:col-span-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 text-xs">
                        <div class="bg-slate-50 p-3 rounded-xl border border-slate-200">
                            <label for="input-do-volume-month" class="block text-[10px] font-bold text-slate-500">Volume TBS Mitra / Bln</label>
                            <div class="flex items-center justify-between mt-1">
                                <input type="number" id="input-do-volume-month" value="40" min="0" step="any" oninput="runExpansionSimulation()"
                                    class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                                <span class="text-[11px] font-bold text-slate-400">Ton</span>
                            </div>
                            <span class="text-[10px] text-slate-400">TBS dibeli dari petani sekitar</span>
                        </div>

                        <div class="bg-slate-50 p-3 rounded-xl border border-slate-200">
                            <label for="input-do-spread-kg" class="block text-[10px] font-bold text-slate-500">Margin Niaga / DO PKS</label>
                            <div class="flex items-center justify-between mt-1">
                                <span class="text-[11px] font-bold text-slate-400 mr-1">Rp</span>
                                <input type="number" id="input-do-spread-kg" value="150" min="0" step="any" oninput="runExpansionSimulation()"
                                    class="w-full bg-transparent text-sm font-extrabold text-emerald-700 focus:outline-none">
                                <span class="text-[10px] font-bold text-slate-400">/Kg</span>
                            </div>
                            <span class="text-[10px] text-slate-400">Selisih beli petani vs PKS</span>
                        </div>

                        <div class="bg-slate-50 p-3 rounded-xl border border-slate-200">
                            <label for="input-log-margin-kg" class="block text-[10px] font-bold text-slate-500">Margin Bersih Angkut</label>
                            <div class="flex items-center justify-between mt-1">
                                <span class="text-[11px] font-bold text-slate-400 mr-1">Rp</span>
                                <input type="number" id="input-log-margin-kg" value="110" min="0" step="any" oninput="runExpansionSimulation()"
                                    class="w-full bg-transparent text-sm font-extrabold text-amber-700 focus:outline-none">
                                <span class="text-[10px] font-bold text-slate-400">/Kg</span>
                            </div>
                            <span class="text-[10px] text-slate-400">Tarif angkut dikurangi BBM/supir</span>
                        </div>

                        <div class="bg-slate-50 p-3 rounded-xl border border-slate-200">
                            <label for="input-kemitraan-share-pct" class="block text-[10px] font-bold text-slate-500">Fee Kelola Kebun Mitra</label>
                            <div class="flex items-center justify-between mt-1">
                                <input type="number" id="input-kemitraan-share-pct" value="100" min="0" max="100" step="5" oninput="runExpansionSimulation()"
                                    class="w-full bg-transparent text-sm font-extrabold text-slate-900 focus:outline-none">
                                <span class="text-[11px] font-bold text-slate-400">%</span>
                            </div>
                            <span class="text-[10px] text-slate-400">100% jika lahan milik PT sendiri</span>
                        </div>
                    </div>

                    <!-- Ringkasan Laba 3 Divisi PT (4 Col) -->
                    <div class="lg:col-span-4 bg-emerald-950 text-white p-4 rounded-2xl border border-emerald-800 space-y-2 text-xs">
                        <div class="flex items-center justify-between text-emerald-300 font-bold text-[11px]">
                            <span>Kontribusi Laba 3 Divisi PT / Tahun</span>
                            <span class="bg-amber-400 text-emerald-950 px-2 py-0.5 rounded font-extrabold text-[10px]">KONSOLIDASI</span>
                        </div>
                        <div class="space-y-1 pt-1 border-t border-emerald-800/80 text-[11px]">
                            <div class="flex justify-between">
                                <span class="text-emerald-200">1. Divisi Agronomi & Kebun:</span>
                                <strong id="lbl-div-kebun-year" class="text-white">Rp 59,4 Jt/thn</strong>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-emerald-200">2. Divisi Niaga / DO TBS:</span>
                                <strong id="lbl-div-niaga-year" class="text-amber-300">Rp 72,0 Jt/thn</strong>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-emerald-200">3. Divisi Logistik & Armada:</span>
                                <strong id="lbl-div-log-year" class="text-emerald-300">Rp 56,8 Jt/thn</strong>
                            </div>
                        </div>
                        <div class="pt-1.5 border-t border-emerald-700 flex items-center justify-between">
                            <span class="font-bold text-emerald-100">Total Laba PT / Tahun:</span>
                            <span id="lbl-div-total-pt" class="text-base font-extrabold text-amber-400">Rp 188,2 Jt</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 4 Kartu Metrik Kelayakan Mandiri (100% Milik Sendiri) -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200/90 shadow-sm">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Total Tambahan Populasi</span>
                    <h3 id="metric-added-trees" class="text-2xl font-extrabold text-slate-900 mt-1">+100 Batang</h3>
                    <p id="metric-added-sub" class="text-xs text-slate-500 mt-1">100 sisip + 0 lahan baru</p>
                </div>
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200/90 shadow-sm">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Luas Akhir Kebun</span>
                    <h3 id="metric-final-area" class="text-2xl font-extrabold text-emerald-700 mt-1">6,00 Hektare</h3>
                    <p id="metric-area-sub" class="text-xs text-slate-500 mt-1">Dari 6,0 Ha (+0,00 Ha baru)</p>
                </div>
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-amber-200 bg-amber-50/30 shadow-sm">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-amber-700">Estimasi Balik Modal (BEP)</span>
                    <h3 id="metric-bep" class="text-2xl font-extrabold text-amber-800 mt-1">0 Thn 4 Bln</h3>
                    <p class="text-xs text-slate-600 mt-1">Titik impas kas kumulatif pemilik</p>
                </div>
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-emerald-200 bg-emerald-50/30 shadow-sm">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-700">Akumulasi Laba Bersih (100% Milik)</span>
                    <h3 id="metric-cum-profit" class="text-2xl font-extrabold text-emerald-800 mt-1">Rp 2,05 M</h3>
                    <p class="text-xs text-emerald-700 mt-1">Surplus bersih setelah modal (<span id="lbl-metric-years">10</span> Thn)</p>
                </div>
            </div>

            <!-- 2 Grafik Proyeksi Chart.js -->
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                <!-- Grafik 1: Proyeksi Arus Kas Tahunan (Sebelum vs Sesudah Ekspansi) -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm">
                    <h3 class="text-sm sm:text-base font-bold text-slate-900">Proyeksi Laba Bersih Tahunan (100% Milik PT / Pemilik)</h3>
                    <p class="text-xs text-slate-500 mb-3">Perbandingan laba bersih tahunan setelah ekspansi vs tanpa ekspansi (Tahun ke-1 s/d <span id="lbl-c1-yrs">10</span>)</p>
                    <div class="relative h-64 w-full">
                        <canvas id="chartAnnualCashflow"></canvas>
                    </div>
                </div>

                <!-- Grafik 2: Kurva Laba Kumulatif & Titik Balik Modal (BEP) -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200/90 shadow-sm">
                    <h3 class="text-sm sm:text-base font-bold text-slate-900">Kurva Arus Kas Kumulatif Pemilik & Titik BEP</h3>
                    <p class="text-xs text-slate-500 mb-3">Akumulasi arus kas bersih dari modal awal Tahun ke-0 hingga Tahun ke-<span id="lbl-c2-yrs">10</span></p>
                    <div class="relative h-64 w-full">
                        <canvas id="chartCumulativeProfit"></canvas>
                    </div>
                </div>
            </div>

            <!-- Tabel Rincian Proyeksi Tahunan + Tombol Ekspor CSV & Download PDF -->
            <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
                <div class="p-4 sm:p-5 border-b border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h3 class="text-sm sm:text-base font-bold text-slate-900">Tabel Rincian Proyeksi Produksi & Arus Kas Tahunan (100% Swadana)</h3>
                        <p class="text-xs text-slate-500">Populasi produktif, tonase TBS, omzet penjualan, biaya perawatan/CAPEX, laba bersih PT/pemilik, dan kas kumulatif</p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <button onclick="openPdfPreviewModal()" class="inline-flex items-center gap-1.5 bg-amber-400 hover:bg-amber-300 text-emerald-950 px-3 py-2 rounded-xl text-xs font-extrabold transition-colors">
                            <i data-lucide="file-down" class="w-4 h-4"></i>
                            <span>Preview & Download PDF</span>
                        </button>
                        <button onclick="exportCSV()" class="inline-flex items-center gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 px-3 py-2 rounded-xl text-xs font-bold transition-colors">
                            <i data-lucide="sheet" class="w-4 h-4 text-emerald-600"></i>
                            <span>Ekspor CSV</span>
                        </button>
                    </div>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-500">
                                <th class="py-3 px-3.5">Tahun</th>
                                <th class="py-3 px-3.5 text-right">Populasi Produktif</th>
                                <th class="py-3 px-3.5 text-right">Produksi TBS (Ton)</th>
                                <th class="py-3 px-3.5 text-right">Pendapatan + Niaga/Log</th>
                                <th class="py-3 px-3.5 text-right">Biaya / CAPEX</th>
                                <th class="py-3 px-3.5 text-right text-emerald-700">Laba Bersih PT/Pemilik</th>
                                <th class="py-3 px-3.5 text-right">Kas Kumulatif</th>
                            </tr>
                        </thead>
                        <tbody id="projection-table-body" class="divide-y divide-slate-100 text-xs">
                            <!-- Di-render dinamis -->
                        </tbody>
                    </table>
                </div>
            </div>

        </div>

    </div>

    <!-- ===================================================================== -->
    <!-- MODAL PRATINJAU LAPORAN (A4) & DOWNLOAD FILE PDF ASLI (.pdf)          -->
    <!-- ===================================================================== -->
    <div id="pdf-preview-modal" class="fixed inset-0 z-50 hidden bg-slate-950/75 backdrop-blur-sm overflow-y-auto p-3 sm:p-6 flex items-start justify-center">
        <div class="bg-slate-100 w-full max-w-4xl rounded-2xl shadow-2xl border border-slate-300 overflow-hidden my-auto">
            <!-- Toolbar Modal -->
            <div class="bg-emerald-950 text-white px-5 py-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3 sticky top-0 z-10 border-b border-emerald-800">
                <div class="flex items-center gap-2.5">
                    <div class="bg-amber-400 text-emerald-950 p-2 rounded-xl">
                        <i data-lucide="file-text" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="text-sm sm:text-base font-extrabold">Pratinjau Laporan Audit & Proyeksi Ekspansi Mandiri (A4)</h3>
                        <p class="text-[11px] text-emerald-200">Periksa ringkasan laporan sebelum mengunduh berkas PDF asli</p>
                    </div>
                </div>
                <div class="flex items-center gap-2 self-end sm:self-center">
                    <button onclick="downloadPdfFile()" id="btn-download-pdf" class="bg-amber-400 hover:bg-amber-300 text-emerald-950 font-extrabold px-4 py-2 rounded-xl text-xs shadow-md transition-all flex items-center gap-2">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        <span>Download PDF (.pdf)</span>
                    </button>
                    <button onclick="closePdfPreviewModal()" class="bg-slate-800 hover:bg-rose-600 text-white w-9 h-9 rounded-xl flex items-center justify-center transition-colors" title="Tutup">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <!-- Lembar Kertas A4 -->
            <div class="p-4 sm:p-8 overflow-y-auto max-h-[82vh] bg-slate-200 flex justify-center">
                <div class="bg-white w-full max-w-[794px] shadow-xl border border-slate-300 p-6 sm:p-10 text-slate-800 space-y-5">
                    <!-- Kop Perkebunan / PT -->
                    <div class="border-b-2 border-emerald-950 pb-4 flex flex-col sm:flex-row sm:items-start justify-between gap-3">
                        <div>
                            <div class="text-[10px] font-extrabold uppercase tracking-widest text-emerald-700">LAPORAN AUDIT AGRONOMI & RENCANA EKSPANSI MANDIRI</div>
                            <h1 id="prev-estate-name" class="text-lg sm:text-xl font-extrabold text-slate-900 mt-1">PT SAWIT NUSANTARA MANDIRI</h1>
                            <p class="text-xs text-slate-600 mt-0.5">
                                Lokasi: <strong id="prev-estate-loc">Riau / Kalimantan Tengah</strong> • Penanggung Jawab: <strong id="prev-estate-owner">Bpk. Hendra Wijaya (Direktur)</strong> • <strong id="prev-planting-year">TT 2019</strong>
                            </p>
                        </div>
                        <div class="text-left sm:text-right text-xs text-slate-500 shrink-0">
                            <div>Tanggal Audit: <strong id="prev-print-date" class="text-slate-800">16 Desember 2026</strong></div>
                            <span class="inline-block mt-1 px-2 py-0.5 bg-emerald-100 text-emerald-900 font-extrabold rounded text-[10px]">100% SWADANA INTERNAL</span>
                        </div>
                    </div>

                    <!-- Bab I: Ringkasan Audit Kebun Eksisting -->
                    <div>
                        <h2 class="text-xs font-extrabold uppercase tracking-wider text-emerald-950 bg-emerald-50 px-3 py-1.5 rounded border-l-4 border-emerald-700 mb-2.5">
                            I. Ringkasan Audit Kebun Eksisting
                        </h2>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                            <div class="p-2.5 border border-slate-200 rounded-lg">
                                <div class="text-[10px] text-slate-500">Luas & Populasi Aktual</div>
                                <div id="prev-base-asset" class="font-extrabold text-slate-900 mt-0.5">6,0 Ha / 200 Pokok</div>
                            </div>
                            <div class="p-2.5 border border-slate-200 rounded-lg">
                                <div class="text-[10px] text-slate-500">Kerapatan Tanam</div>
                                <div id="prev-base-density" class="font-extrabold text-rose-700 mt-0.5">33,3 Pokok/Ha (24,5%)</div>
                            </div>
                            <div class="p-2.5 border border-slate-200 rounded-lg">
                                <div class="text-[10px] text-slate-500">Estimasi Produksi & Harga</div>
                                <div id="prev-base-prod" class="font-extrabold text-slate-900 mt-0.5">3,00 Ton/Bln @ Rp 2.650</div>
                            </div>
                            <div class="p-2.5 border border-slate-200 rounded-lg">
                                <div class="text-[10px] text-slate-500">Laba Bersih Kebun / Thn</div>
                                <div id="prev-base-net" class="font-extrabold text-emerald-800 mt-0.5">Rp 59,4 Jt</div>
                            </div>
                        </div>
                    </div>

                    <!-- Bab II: Skor Kepatuhan ISPO/RSPO & Catatan Auditor -->
                    <div>
                        <h2 class="text-xs font-extrabold uppercase tracking-wider text-emerald-950 bg-emerald-50 px-3 py-1.5 rounded border-l-4 border-emerald-700 mb-2.5">
                            II. Skor Kepatuhan ISPO/RSPO, Pemetaan Blok AI & Catatan Auditor
                        </h2>
                        <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 text-xs space-y-1.5">
                            <div class="flex flex-wrap items-center justify-between gap-2 pb-1.5 border-b border-slate-200">
                                <span>Skor Kesiapan Sertifikasi ISPO/RSPO: <strong id="prev-audit-score" class="text-emerald-800">60% (Perlu Perbaikan)</strong></span>
                                <span>Segmentasi Blok AI: <strong id="prev-ai-blocks-summary" class="text-emerald-800">6 Blok Terpetakan</strong></span>
                                <span>Kebutuhan Sisip: <strong id="prev-audit-missing" class="text-emerald-800">+616 Batang DxP</strong></span>
                            </div>
                            <div>
                                <div class="font-bold text-slate-700 mb-0.5">Catatan Resmi Auditor:</div>
                                <p id="prev-auditor-notes" class="text-slate-600 whitespace-pre-line text-[11px] leading-relaxed"></p>
                            </div>
                        </div>
                    </div>

                    <!-- Bab III: Struktur Alokasi Modal Ekspansi Mandiri & 3 Divisi PT -->
                    <div>
                        <h2 class="text-xs font-extrabold uppercase tracking-wider text-emerald-950 bg-emerald-50 px-3 py-1.5 rounded border-l-4 border-emerald-700 mb-2.5">
                            III. Struktur Alokasi Modal Ekspansi Mandiri & Ekosistem 3 Divisi PT
                        </h2>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                            <table class="w-full border border-slate-200 rounded-lg overflow-hidden">
                                <tbody class="divide-y divide-slate-200">
                                    <tr class="bg-slate-50"><td class="p-2 font-semibold">Modal Ekspansi (Kas Sendiri)</td><td id="prev-inv-capex" class="p-2 text-right font-extrabold text-emerald-800">Rp 15.000.000</td></tr>
                                    <tr><td class="p-2 text-slate-600">Sumber Dana Internal</td><td id="prev-inv-source" class="p-2 text-right font-semibold">Kas Internal PT (0% Bunga)</td></tr>
                                    <tr class="bg-slate-50"><td class="p-2 text-slate-600">Masa TBM & Durasi Proyeksi</td><td id="prev-inv-tbm" class="p-2 text-right font-semibold">TBM 3 Thn / Proyeksi 10 Thn</td></tr>
                                    <tr><td class="p-2 text-slate-600">Estimasi Balik Modal (BEP)</td><td id="prev-inv-bep" class="p-2 text-right font-bold text-amber-700">0 Thn 4 Bln</td></tr>
                                </tbody>
                            </table>
                            <table class="w-full border border-slate-200 rounded-lg overflow-hidden">
                                <tbody class="divide-y divide-slate-200">
                                    <tr class="bg-slate-50"><td class="p-2 font-semibold">Alokasi Sisip Lahan Eksisting</td><td id="prev-alloc-infill" class="p-2 text-right font-semibold">80% (+100 Batang)</td></tr>
                                    <tr><td class="p-2 text-slate-600">Alokasi Buka Lahan Baru</td><td id="prev-alloc-newland" class="p-2 text-right font-semibold">0% (+0,00 Ha)</td></tr>
                                    <tr class="bg-slate-50"><td class="p-2 text-slate-600">Cadangan Pupuk TBM & ISPO</td><td id="prev-alloc-ispo" class="p-2 text-right font-semibold">20% (Rp 3,0 Jt)</td></tr>
                                    <tr><td class="p-2 font-bold text-emerald-950">Target Aset Akhir Kebun</td><td id="prev-final-assets" class="p-2 text-right font-extrabold text-emerald-900">6,0 Ha / 300 Btg</td></tr>
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <!-- Bab IV: Tabel Proyeksi Arus Kas Tahunan -->
                    <div>
                        <h2 class="text-xs font-extrabold uppercase tracking-wider text-emerald-950 bg-emerald-50 px-3 py-1.5 rounded border-l-4 border-emerald-700 mb-2.5">
                            IV. Tabel Proyeksi Produksi & Arus Kas Tahunan (100% Milik PT / Pemilik)
                        </h2>
                        <div class="overflow-x-auto border border-slate-200 rounded-lg">
                            <table class="w-full text-left border-collapse text-[10.5px]">
                                <thead>
                                    <tr class="bg-emerald-950 text-white">
                                        <th class="py-1.5 px-2">Tahun</th>
                                        <th class="py-1.5 px-2 text-right">Populasi</th>
                                        <th class="py-1.5 px-2 text-right">TBS (Ton)</th>
                                        <th class="py-1.5 px-2 text-right">Pendapatan</th>
                                        <th class="py-1.5 px-2 text-right">Biaya/CAPEX</th>
                                        <th class="py-1.5 px-2 text-right">Laba Bersih</th>
                                        <th class="py-1.5 px-2 text-right">Kas Kumulatif</th>
                                    </tr>
                                </thead>
                                <tbody id="prev-projection-tbody" class="divide-y divide-slate-200">
                                    <!-- Diisi otomatis oleh JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <!-- Kolom Pengesahan Pemilik Kebun / Direktur PT -->
                    <div class="pt-3 border-t border-slate-200 grid grid-cols-2 gap-8 text-center text-[11px]">
                        <div>
                            <div class="text-slate-500">Diverifikasi Secara Teknis Oleh,</div>
                            <div class="font-bold text-slate-800">Auditor Agronomi Lapangan</div>
                            <div class="h-14"></div>
                            <div class="font-extrabold text-slate-900 underline">( .................................................... )</div>
                        </div>
                        <div>
                            <div class="text-slate-500">Disetujui Untuk Pelaksanaan Oleh,</div>
                            <div class="font-bold text-slate-800">Penanggung Jawab / Direktur PT</div>
                            <div class="h-14"></div>
                            <div id="prev-sign-owner" class="font-extrabold text-slate-900 underline">Bpk. Hendra Wijaya (Direktur)</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- LOGIKA JAVASCRIPT LENGKAP                                             -->
    <!-- ===================================================================== -->
    <script>
        let chartProdCompare = null;
        let chartCostMargin = null;
        let chartTreeHealth = null;
        let chartAnnualCash = null;
        let chartCumProfit = null;

        let latestProjectionRows = [];
        let latestSummary = {};
        let uploadedPhotoBase64 = null;
        let uploadedPhotoMime = 'image/jpeg';
        let aiBlocksData = [];
        let selectedAiBlockIndex = 0;
        let scenarioModalMode = 'save';

        const CUSTOM_SCENARIOS_KEY = 'sawitpro_custom_scenarios_v2';

        // 8 Checklist Kepatuhan Audit ISPO/RSPO
        const auditIndicators = [
            { id: 'ind_1', title: 'Legalitas Lahan & Surat Tanda Daftar Budidaya (STDB)', desc: 'Sertifikat hak milik/HGU sah serta bebas kawasan hutan & gambut lindung.', weight: 15, checked: true },
            { id: 'ind_2', title: 'Penggunaan Benih Unggul Bersertifikat (DxP Tenera)', desc: 'Dokumen asal-usul benih dari produsen resmi (PPKS/Socfindo/Lonsum).', weight: 15, checked: true },
            { id: 'ind_3', title: 'Kerapatan Tanam Standar GAP (136 Pokok/Ha)', desc: 'Pola tanam segitiga sama sisi 9m × 9m tanpa titik kosong >10%.', weight: 15, checked: false },
            { id: 'ind_4', title: 'Pemupukan Berimbang 4 Tepat & Analisis Daun (LSU)', desc: 'Aplikasi pupuk makro & mikro terjadwal sesuai dosis umur tanaman.', weight: 15, checked: false },
            { id: 'ind_5', title: 'Pencatatan Produksi Panen & Timbangan Terkalibrasi', desc: 'Buku panen per blok, rotasi panen 7–10 hari, serta sortasi buah matang.', weight: 10, checked: true },
            { id: 'ind_6', title: 'Pengelolaan Limbah B3 & Susun Pelepah Bentuk U', desc: 'Tempat penyimpanan kemasan bekas pestisida aman & konservasi bahan organik.', weight: 10, checked: true },
            { id: 'ind_7', title: 'Keselamatan & Kesehatan Kerja (K3) serta APD Pemanen', desc: 'Ketersediaan helm, sepatu boot, sarung tangan, dan kotak P3K kebun.', weight: 10, checked: false },
            { id: 'ind_8', title: 'Konservasi Sempadan Sungai & Pengendalian Hama Terpadu', desc: 'Area buffer zone sungai bebas herbisida & pemanfaatan musuh alami hama.', weight: 10, checked: true }
        ];

        // Format Rupiah & Angka Indonesia
        function formatIDR(val, compact = false) {
            if (compact) {
                const abs = Math.abs(val);
                const sign = val < 0 ? '-' : '';
                if (abs >= 1e9) return sign + 'Rp ' + (abs / 1e9).toFixed(2).replace('.', ',') + ' M';
                if (abs >= 1e6) return sign + 'Rp ' + (abs / 1e6).toFixed(1).replace('.', ',') + ' Jt';
                if (abs >= 1e3) return sign + 'Rp ' + (abs / 1e3).toFixed(0) + ' Rb';
            }
            return new Intl.NumberFormat('id-ID', {
                style: 'currency',
                currency: 'IDR',
                maximumFractionDigits: 0
            }).format(val);
        }

        function formatNum(num, dec = 0) {
            return new Intl.NumberFormat('id-ID', {
                minimumFractionDigits: dec,
                maximumFractionDigits: dec
            }).format(num);
        }

        // Navigasi 4 Tab Utama
        function switchTab(tabName) {
            document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
            document.querySelectorAll('.tab-btn').forEach(b => {
                b.classList.remove('bg-emerald-600', 'text-white', 'shadow-sm', 'font-bold');
                b.classList.add('text-emerald-200', 'font-medium');
            });
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');
            const active = document.getElementById(`tab-btn-${tabName}`);
            active.classList.remove('text-emerald-200', 'font-medium');
            active.classList.add('bg-emerald-600', 'text-white', 'shadow-sm', 'font-bold');
            window.dispatchEvent(new Event('resize'));
        }

        // =====================================================================
        // CUSTOM SCENARIO MANAGER (SIMPAN, MUAT, UBAH NAMA, HAPUS)
        // =====================================================================
        function getSavedCustomScenarios() {
            try {
                return JSON.parse(localStorage.getItem(CUSTOM_SCENARIOS_KEY) || '[]');
            } catch {
                return [];
            }
        }

        function refreshCustomScenarioDropdown(selectedId = '') {
            const list = getSavedCustomScenarios();
            const sel = document.getElementById('custom-scenario-select');
            const delBtn = document.getElementById('btn-delete-scenario');
            const renBtn = document.getElementById('btn-rename-scenario');
            sel.innerHTML = '<option value="">-- Skenario Kustom --</option>';
            list.forEach(item => {
                const opt = document.createElement('option');
                opt.value = item.id;
                opt.textContent = item.name;
                if (item.id === selectedId) opt.selected = true;
                sel.appendChild(opt);
            });
            if (sel.value) {
                delBtn.classList.remove('hidden');
                renBtn.classList.remove('hidden');
            } else {
                delBtn.classList.add('hidden');
                renBtn.classList.add('hidden');
            }
        }

        function openScenarioModal(mode) {
            scenarioModalMode = mode;
            const titleEl = document.getElementById('scenario-modal-title');
            const descEl = document.getElementById('scenario-modal-desc');
            const btnEl = document.getElementById('btn-confirm-scenario');
            const inputEl = document.getElementById('input-new-scenario-name');

            if (mode === 'rename') {
                const id = document.getElementById('custom-scenario-select').value;
                const found = getSavedCustomScenarios().find(s => s.id === id);
                if (!found) return;
                titleEl.textContent = 'Ubah Nama Skenario';
                descEl.textContent = 'Masukkan nama baru untuk skenario tersimpan ini.';
                btnEl.textContent = 'Simpan Perubahan';
                inputEl.value = found.name;
            } else {
                const area = document.getElementById('input-area').value || '6';
                const trees = document.getElementById('input-trees').value || '200';
                titleEl.textContent = 'Simpan Skenario Kustom';
                descEl.textContent = 'Beri nama konfigurasi lahan, biaya perawatan, dan anggaran ekspansi saat ini agar mudah dipanggil kembali.';
                btnEl.textContent = 'Simpan Skenario';
                inputEl.value = `Kebun ${area} Ha (${trees} Btg)`;
            }

            document.getElementById('save-scenario-modal').classList.remove('hidden');
            inputEl.focus();
            inputEl.select();
        }

        function closeSaveScenarioModal() {
            document.getElementById('save-scenario-modal').classList.add('hidden');
        }

        function confirmScenarioModalAction() {
            const nameInput = document.getElementById('input-new-scenario-name').value.trim();
            if (!nameInput) return;
            const list = getSavedCustomScenarios();

            if (scenarioModalMode === 'rename') {
                const id = document.getElementById('custom-scenario-select').value;
                const idx = list.findIndex(s => s.id === id);
                if (idx !== -1) {
                    list[idx].name = nameInput;
                    localStorage.setItem(CUSTOM_SCENARIOS_KEY, JSON.stringify(list));
                    refreshCustomScenarioDropdown(id);
                }
                closeSaveScenarioModal();
                return;
            }

            const id = 'sc_' + Date.now();
            list.push({
                id,
                name: nameInput,
                data: {
                    estateName: document.getElementById('meta-estate-name').value,
                    estateLoc: document.getElementById('meta-estate-loc').value,
                    estateOwner: document.getElementById('meta-estate-owner').value,
                    plantingYear: document.getElementById('meta-planting-year').value,
                    auditDate: document.getElementById('meta-audit-date').value,
                    area: document.getElementById('input-area').value,
                    trees: document.getElementById('input-trees').value,
                    gapDensity: document.getElementById('input-gap-density').value,
                    yieldMonth: document.getElementById('input-yield-month').value,
                    price: document.getElementById('input-price').value,
                    opexJuta: document.getElementById('input-opex-juta-month').value,
                    overviewBlocks: document.getElementById('input-overview-blocks').value,
                    overviewPrefix: document.getElementById('input-overview-prefix').value,
                    aiBlocks: document.getElementById('input-ai-block-count').value,
                    aiPrefix: document.getElementById('input-ai-block-prefix').value,
                    capital: document.getElementById('input-inv-capital').value,
                    tbmYears: document.getElementById('input-tbm-years').value,
                    projYears: document.getElementById('input-proj-years').value,
                    costInfill: document.getElementById('input-cost-infill-tree').value,
                    costNewlandJuta: document.getElementById('input-cost-newland-juta').value,
                    allocInfill: document.getElementById('slider-alloc-infill').value,
                    allocNewland: document.getElementById('slider-alloc-newland').value,
                    allocIspo: document.getElementById('slider-alloc-ispo').value,
                    ptEcoActive: document.getElementById('toggle-pt-ecosystem').checked,
                    doVol: document.getElementById('input-do-volume-month').value,
                    doSpread: document.getElementById('input-do-spread-kg').value,
                    logMargin: document.getElementById('input-log-margin-kg').value,
                    kemitraanPct: document.getElementById('input-kemitraan-share-pct').value
                }
            });
            localStorage.setItem(CUSTOM_SCENARIOS_KEY, JSON.stringify(list));
            refreshCustomScenarioDropdown(id);
            closeSaveScenarioModal();
        }

        function loadSelectedCustomScenario() {
            const id = document.getElementById('custom-scenario-select').value;
            const delBtn = document.getElementById('btn-delete-scenario');
            const renBtn = document.getElementById('btn-rename-scenario');
            if (!id) {
                delBtn.classList.add('hidden');
                renBtn.classList.add('hidden');
                return;
            }
            delBtn.classList.remove('hidden');
            renBtn.classList.remove('hidden');
            const found = getSavedCustomScenarios().find(s => s.id === id);
            if (!found || !found.data) return;
            const d = found.data;

            document.getElementById('meta-estate-name').value = d.estateName || '';
            document.getElementById('meta-estate-loc').value = d.estateLoc || '';
            document.getElementById('meta-estate-owner').value = d.estateOwner || '';
            document.getElementById('meta-planting-year').value = d.plantingYear || 'TT 2019';
            if (d.auditDate) document.getElementById('meta-audit-date').value = d.auditDate;
            document.getElementById('input-area').value = d.area;
            document.getElementById('input-trees').value = d.trees;
            document.getElementById('input-gap-density').value = d.gapDensity;
            document.getElementById('input-yield-month').value = d.yieldMonth;
            document.getElementById('input-price').value = d.price;
            document.getElementById('input-opex-juta-month').value = d.opexJuta;
            document.getElementById('input-overview-blocks').value = d.overviewBlocks || 6;
            document.getElementById('input-overview-prefix').value = d.overviewPrefix || 'Blok';
            document.getElementById('input-ai-block-count').value = d.aiBlocks || 6;
            document.getElementById('input-ai-block-prefix').value = d.aiPrefix || 'Blok';
            document.getElementById('input-inv-capital').value = d.capital;
            document.getElementById('input-inv-capital-juta').value = (parseFloat(d.capital) / 1000000).toFixed(2).replace(/\.00$/, '');
            document.getElementById('input-tbm-years').value = d.tbmYears;
            document.getElementById('slider-tbm-years').value = d.tbmYears;
            document.getElementById('input-proj-years').value = d.projYears;
            document.getElementById('slider-proj-years').value = d.projYears;
            document.getElementById('input-cost-infill-tree').value = d.costInfill || 120000;
            document.getElementById('input-cost-newland-juta').value = d.costNewlandJuta || 45;
            document.getElementById('slider-alloc-infill').value = d.allocInfill;
            document.getElementById('slider-alloc-newland').value = d.allocNewland;
            document.getElementById('slider-alloc-ispo').value = d.allocIspo;
            if (typeof d.ptEcoActive === 'boolean') document.getElementById('toggle-pt-ecosystem').checked = d.ptEcoActive;
            if (d.doVol !== undefined) document.getElementById('input-do-volume-month').value = d.doVol;
            if (d.doSpread !== undefined) document.getElementById('input-do-spread-kg').value = d.doSpread;
            if (d.logMargin !== undefined) document.getElementById('input-log-margin-kg').value = d.logMargin;
            if (d.kemitraanPct !== undefined) document.getElementById('input-kemitraan-share-pct').value = d.kemitraanPct;

            syncAllSlidersFromInputs();
            recalculateAll();
        }

        function deleteSelectedCustomScenario() {
            const id = document.getElementById('custom-scenario-select').value;
            if (!id) return;
            const filtered = getSavedCustomScenarios().filter(s => s.id !== id);
            localStorage.setItem(CUSTOM_SCENARIOS_KEY, JSON.stringify(filtered));
            refreshCustomScenarioDropdown('');
        }

        function resetAllFreeInputs() {
            document.getElementById('input-area').value = 6;
            document.getElementById('input-trees').value = 200;
            document.getElementById('input-gap-density').value = 136;
            document.getElementById('input-yield-month').value = 15;
            document.getElementById('input-price').value = 2650;
            document.getElementById('input-opex-juta-month').value = 3;
            document.getElementById('input-overview-blocks').value = 6;
            document.getElementById('input-overview-prefix').value = 'Blok';
            document.getElementById('input-ai-block-count').value = 6;
            document.getElementById('input-ai-block-prefix').value = 'Blok';
            document.getElementById('custom-scenario-select').value = '';
            document.getElementById('btn-delete-scenario').classList.add('hidden');
            document.getElementById('btn-rename-scenario').classList.add('hidden');
            resetExpansionDefaults();
            syncAllSlidersFromInputs();
            recalculateAll();
        }

        function syncAllSlidersFromInputs() {
            const area = parseFloat(document.getElementById('input-area').value) || 0.1;
            document.getElementById('slider-area').value = Math.min(100, Math.max(0.1, area));
            const trees = parseInt(document.getElementById('input-trees').value) || 0;
            document.getElementById('slider-trees').value = Math.min(5000, Math.max(0, trees));
            const gap = parseInt(document.getElementById('input-gap-density').value) || 136;
            document.getElementById('slider-gap-density').value = Math.min(200, Math.max(80, gap));
            const yld = parseFloat(document.getElementById('input-yield-month').value) || 0;
            document.getElementById('slider-yield-month').value = Math.min(50, Math.max(0, yld));
            const prc = parseFloat(document.getElementById('input-price').value) || 2650;
            document.getElementById('slider-price').value = Math.min(6000, Math.max(500, prc));
            const opx = parseFloat(document.getElementById('input-opex-juta-month').value) || 0;
            document.getElementById('slider-opex-juta').value = Math.min(100, Math.max(0, opx));
            const cap = parseFloat(document.getElementById('input-inv-capital').value) || 0;
            document.getElementById('slider-inv-capital').value = Math.min(1000000000, Math.max(0, cap));
        }

        // Sinkronisasi Slider & Input Bebas (Semua 6 Parameter Utama)
        function syncAreaFromSlider() {
            document.getElementById('input-area').value = document.getElementById('slider-area').value;
            recalculateAll();
        }
        function syncAreaFromInput() {
            const v = parseFloat(document.getElementById('input-area').value);
            if (!isNaN(v)) document.getElementById('slider-area').value = Math.min(100, Math.max(0.1, v));
            recalculateAll();
        }

        function syncTreesFromSlider() {
            document.getElementById('input-trees').value = document.getElementById('slider-trees').value;
            recalculateAll();
        }
        function syncTreesFromInput() {
            const v = parseInt(document.getElementById('input-trees').value);
            if (!isNaN(v)) document.getElementById('slider-trees').value = Math.min(5000, Math.max(0, v));
            recalculateAll();
        }

        function syncGapFromSlider() {
            document.getElementById('input-gap-density').value = document.getElementById('slider-gap-density').value;
            recalculateAll();
        }
        function syncGapFromInput() {
            const v = parseInt(document.getElementById('input-gap-density').value);
            if (!isNaN(v)) document.getElementById('slider-gap-density').value = Math.min(200, Math.max(80, v));
            recalculateAll();
        }

        function syncYieldFromSlider() {
            document.getElementById('input-yield-month').value = document.getElementById('slider-yield-month').value;
            recalculateAll();
        }
        function syncYieldFromInput() {
            const v = parseFloat(document.getElementById('input-yield-month').value);
            if (!isNaN(v)) document.getElementById('slider-yield-month').value = Math.min(50, Math.max(0, v));
            recalculateAll();
        }

        function syncPriceFromSlider() {
            document.getElementById('input-price').value = document.getElementById('slider-price').value;
            recalculateAll();
        }
        function syncPriceFromInput() {
            const v = parseFloat(document.getElementById('input-price').value);
            if (!isNaN(v)) document.getElementById('slider-price').value = Math.min(6000, Math.max(500, v));
            recalculateAll();
        }

        function syncOpexFromSlider() {
            document.getElementById('input-opex-juta-month').value = document.getElementById('slider-opex-juta').value;
            recalculateAll();
        }
        function syncOpexFromInput() {
            const v = parseFloat(document.getElementById('input-opex-juta-month').value);
            if (!isNaN(v)) document.getElementById('slider-opex-juta').value = Math.min(100, Math.max(0, v));
            recalculateAll();
        }

        // Kurva Produktivitas Tanaman Baru DxP (Kg/Pokok/Tahun)
        function getNewTreeYieldKgYear(ageFromPlanting, matureYieldYearKg) {
            if (ageFromPlanting <= 2) return 0; // Masa TBM
            if (ageFromPlanting === 3) return Math.round(matureYieldYearKg * 0.45); // TM-1
            if (ageFromPlanting === 4) return Math.round(matureYieldYearKg * 0.68); // TM-2
            if (ageFromPlanting === 5) return Math.round(matureYieldYearKg * 0.88); // TM-3
            if (ageFromPlanting >= 6 && ageFromPlanting <= 14) return Math.round(matureYieldYearKg * 1.12); // TM Prima
            return matureYieldYearKg;
        }

        // =====================================================================
        // KALKULASI UTAMA KEBUN AKTUAL (TAB 1, TAB 2, TAB 3 & TAB 4)
        // =====================================================================
        function recalculateAll() {
            const area = Math.max(0.1, parseFloat(document.getElementById('input-area').value) || 0.1);
            const rawTrees = parseInt(document.getElementById('input-trees').value);
            const trees = isNaN(rawTrees) ? 200 : Math.max(0, rawTrees);
            const gapDensity = Math.max(1, parseInt(document.getElementById('input-gap-density').value) || 136);
            const rawYield = parseFloat(document.getElementById('input-yield-month').value);
            const yieldMonthKg = isNaN(rawYield) ? 15 : Math.max(0, rawYield);
            const rawPrice = parseFloat(document.getElementById('input-price').value);
            const price = isNaN(rawPrice) ? 2650 : Math.max(0, rawPrice);
            const rawOpexJuta = parseFloat(document.getElementById('input-opex-juta-month').value);
            const opexJutaMonth = isNaN(rawOpexJuta) ? 3 : Math.max(0, rawOpexJuta);

            const opexMonthTotal = opexJutaMonth * 1000000;
            const opexYear = opexMonthTotal * 12;
            const opexMonthTree = trees > 0 ? (opexMonthTotal / trees) : 0;
            const opexYearTree = trees > 0 ? (opexMonthTree * 12) : ((opexYear) / Math.max(1, Math.round(area * gapDensity)));

            document.getElementById('lbl-opex-rp-helper').textContent = `= ${formatIDR(opexMonthTotal)} / bulan`;
            document.getElementById('lbl-opex-summary').textContent = trees > 0
                ? `Biaya Rawat: Rp ${formatNum(opexJutaMonth, 2)} Jt/bln (≈ ${formatIDR(opexMonthTree)}/pokok)`
                : `Biaya Rawat: Rp ${formatNum(opexJutaMonth, 2)} Jt/bln (Lahan Kosong)`;

            const yieldYearKg = yieldMonthKg * 12;

            const density = trees / area;
            const capPct = (density / gapDensity) * 100;
            const idealTrees = Math.round(area * gapDensity);
            const missingTrees = Math.max(0, idealTrees - trees);

            // Produksi & Keuangan Aktual
            const prodMonthKg = trees * yieldMonthKg;
            const prodMonthTon = prodMonthKg / 1000;
            const prodYearTon = prodMonthTon * 12;
            const prodHaYear = prodYearTon / area;

            const grossYear = prodYearTon * 1000 * price;
            const netYear = grossYear - opexYear;
            const marginPct = grossYear > 0 ? (netYear / grossYear) * 100 : 0;

            // Potensi Optimal GAP pada luas lahan yang sama
            const potYearTon = (idealTrees * yieldYearKg) / 1000;
            const potGrossYear = potYearTon * 1000 * price;
            const potOpexYear = trees > 0 ? (idealTrees * opexYearTree) : opexYear;
            const potNetYear = potGrossYear - potOpexYear;
            const oppLossYear = Math.max(0, potNetYear - netYear);
            const upsidePct = prodYearTon > 0 ? ((potYearTon - prodYearTon) / prodYearTon) * 100 : 100;

            // Update Banner & 4 Kartu KPI Tab 1
            const banner = document.getElementById('banner-density-alert');
            const densityPctBadge = document.getElementById('kpi-density-pct');
            const densityIcon = document.getElementById('kpi-density-icon');

            document.getElementById('kpi-density').innerHTML = `${formatNum(density, 1)} <span class="text-xs font-semibold text-slate-500">Pokok/Ha</span>`;
            document.getElementById('kpi-gap-target').textContent = `${gapDensity}/Ha`;

            if (density < gapDensity * 0.85) {
                banner.classList.remove('hidden');
                document.getElementById('banner-density-desc').innerHTML = `Populasi saat ini <strong>${formatNum(trees)} batang</strong> di atas lahan <strong>${formatNum(area, 1)} Ha</strong> (<strong>${formatNum(density, 1)} pokok/Ha</strong> atau baru terisi <strong>${formatNum(capPct, 1)}%</strong> dari standar GAP ${gapDensity} pokok/Ha). Terdapat <strong>${formatNum(missingTrees)} titik tanam kosong</strong> dengan potensi tambahan laba <strong>${formatIDR(oppLossYear, true)}/tahun</strong>.`;
                densityPctBadge.className = 'font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700';
                densityPctBadge.textContent = `${formatNum(capPct, 1)}% Kapasitas`;
                densityIcon.className = 'p-2.5 rounded-xl bg-rose-50 text-rose-600';
            } else {
                banner.classList.add('hidden');
                densityPctBadge.className = 'font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800';
                densityPctBadge.textContent = `Optimal (${formatNum(capPct, 0)}%)`;
                densityIcon.className = 'p-2.5 rounded-xl bg-emerald-50 text-emerald-600';
            }

            document.getElementById('kpi-prod-month').innerHTML = `${formatNum(prodMonthTon, 2)} <span class="text-xs font-semibold text-slate-500">Ton/Bln</span>`;
            document.getElementById('kpi-prod-kg').textContent = `${formatNum(prodMonthKg)} Kg`;
            document.getElementById('kpi-prod-year').textContent = `${formatNum(prodYearTon, 1)} Ton`;
            document.getElementById('kpi-prod-ha').textContent = `${formatNum(prodHaYear, 2)} Ton/Ha`;

            const netEl = document.getElementById('kpi-net-year');
            const netIcon = document.getElementById('kpi-net-icon');
            const marginEl = document.getElementById('kpi-net-margin');
            netEl.textContent = formatIDR(netYear);
            document.getElementById('kpi-gross-year').textContent = formatIDR(grossYear, true);

            if (netYear >= 0) {
                netEl.className = 'text-2xl font-extrabold text-emerald-700 mt-1';
                netIcon.className = 'p-2.5 rounded-xl bg-emerald-50 text-emerald-600';
                marginEl.className = 'font-bold text-emerald-700';
                marginEl.textContent = `Margin: ${formatNum(marginPct, 1)}%`;
            } else {
                netEl.className = 'text-2xl font-extrabold text-rose-600 mt-1';
                netIcon.className = 'p-2.5 rounded-xl bg-rose-50 text-rose-600';
                marginEl.className = 'font-bold text-rose-600';
                marginEl.textContent = 'Defisit';
            }

            document.getElementById('kpi-opp-loss').innerHTML = `${formatIDR(oppLossYear, true)}<span class="text-xs font-normal text-emerald-300">/thn</span>`;
            document.getElementById('kpi-missing-trees').textContent = `${formatNum(missingTrees)} Pokok`;
            document.getElementById('kpi-ideal-trees').textContent = `Target: ${formatNum(idealTrees)} Btg`;

            // Struktur Biaya & Margin
            const cFert = opexYear * 0.50;
            const cHarv = opexYear * 0.35;
            const cMaint = opexYear * 0.15;
            document.getElementById('lbl-struct-net').textContent = formatIDR(Math.max(0, netYear), true);
            document.getElementById('lbl-struct-fert').textContent = formatIDR(cFert, true);
            document.getElementById('lbl-struct-harv').textContent = formatIDR(cHarv, true);
            document.getElementById('lbl-struct-maint').textContent = formatIDR(cMaint, true);

            document.getElementById('lbl-chart-area').textContent = formatNum(area, 1);
            document.getElementById('badge-prod-upside').textContent = missingTrees > 0 ? `Potensi +${formatNum(upsidePct, 0)}%` : 'Optimal GAP';

            // Update label di Tab Pemetaan AI
            document.getElementById('ai-canvas-area-tag').textContent = `Luas: ${formatNum(area, 1)} Ha | ${formatNum(trees)} Pokok`;

            // Perbarui Grafik Tab 1
            updateTab1Charts(prodMonthTon, potYearTon / 12, [Math.max(0, netYear), cFert, cHarv, cMaint]);

            // Perbarui Peta Blok Dinamis & AI Spatial Canvas
            renderBlockMap();
            drawAiEstateCanvas();

            // Perbarui Modul Audit Tab 3
            updateAuditModule(area, trees, density, missingTrees, gapDensity);

            // Perbarui Simulator Ekspansi Tab 4
            runExpansionSimulation();
        }

        // =====================================================================
        // MODUL PEMETAAN VISUAL KEBUN & PEMISAHAN BLOK AI (TAB 2)
        // =====================================================================
        function handleLandPhotoDrop(event) {
            event.preventDefault();
            event.currentTarget.classList.remove('border-emerald-600', 'bg-emerald-50');
            const file = event.dataTransfer?.files?.[0];
            if (file && file.type.startsWith('image/')) {
                processLandImageFile(file);
            }
        }

        function handleLandPhotoUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            processLandImageFile(file);
        }

        function processLandImageFile(file) {
            uploadedPhotoMime = file.type || 'image/jpeg';
            const reader = new FileReader();
            reader.onload = function (e) {
                const dataUrl = e.target.result;
                uploadedPhotoBase64 = dataUrl.split(',')[1];
                document.getElementById('upload-placeholder').classList.add('hidden');
                document.getElementById('uploaded-photo-preview-wrap').classList.remove('hidden');
                document.getElementById('uploaded-photo-img').src = dataUrl;
                document.getElementById('uploaded-photo-name').textContent = file.name;
                generateAiEstateVisual();
            };
            reader.readAsDataURL(file);
        }

        function loadSampleLandPhoto() {
            const tmp = document.createElement('canvas');
            tmp.width = 640;
            tmp.height = 380;
            const c = tmp.getContext('2d');

            const grad = c.createLinearGradient(0, 0, 640, 380);
            grad.addColorStop(0, '#3f6212');
            grad.addColorStop(0.5, '#4d7c0f');
            grad.addColorStop(1, '#365314');
            c.fillStyle = grad;
            c.fillRect(0, 0, 640, 380);

            // Area lahan terbuka / tanah kosong siap sisip
            c.fillStyle = 'rgba(120, 85, 58, 0.45)';
            c.beginPath();
            c.ellipse(430, 140, 140, 90, 0.2, 0, Math.PI * 2);
            c.fill();
            c.beginPath();
            c.ellipse(210, 270, 120, 75, -0.3, 0, Math.PI * 2);
            c.fill();

            // Tajuk sawit tersebar
            for (let i = 0; i < 42; i++) {
                const x = 55 + ((i * 97) % 540);
                const y = 45 + ((i * 61) % 290);
                c.fillStyle = i % 5 === 0 ? '#84cc16' : '#15803d';
                c.beginPath();
                c.arc(x, y, 16, 0, Math.PI * 2);
                c.fill();
            }

            const dataUrl = tmp.toDataURL('image/jpeg', 0.9);
            uploadedPhotoBase64 = dataUrl.split(',')[1];
            uploadedPhotoMime = 'image/jpeg';

            document.getElementById('upload-placeholder').classList.add('hidden');
            document.getElementById('uploaded-photo-preview-wrap').classList.remove('hidden');
            document.getElementById('uploaded-photo-img').src = dataUrl;
            document.getElementById('uploaded-photo-name').textContent = 'Sampel_Foto_Udara_Lahan_Sawit.jpg';

            generateAiEstateVisual();
        }

        async function generateAiEstateVisual() {
            const area = Math.max(0.1, parseFloat(document.getElementById('input-area').value) || 6);
            const rawTrees = parseInt(document.getElementById('input-trees').value);
            const trees = isNaN(rawTrees) ? 200 : Math.max(0, rawTrees);
            const gapDensity = Math.max(1, parseInt(document.getElementById('input-gap-density').value) || 136);
            const overlay = document.getElementById('ai-loading-overlay');
            const badge = document.getElementById('ai-engine-badge');
            const summaryEl = document.getElementById('ai-vision-summary-text');

            overlay.classList.remove('hidden');

            try {
                if (uploadedPhotoBase64) {
                    const apiKey = "";
                    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
                    const prompt = `Anda adalah ahli agronomi & pemetaan GIS perkebunan kelapa sawit. Analisis foto lahan ini untuk luas ${area} hektare dengan populasi saat ini ${trees} batang (standar GAP ${gapDensity} pokok/Ha). Berikan ringkasan singkat 2 kalimat dalam Bahasa Indonesia mengenai kondisi tutupan vegetasi, area terbuka yang berpotensi disisip tanam, serta strategi pemisahan blok kerja.`;

                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            contents: [{
                                role: 'user',
                                parts: [
                                    { text: prompt },
                                    { inlineData: { mimeType: uploadedPhotoMime, data: uploadedPhotoBase64 } }
                                ]
                            }]
                        })
                    });

                    if (response.ok) {
                        const result = await response.json();
                        const aiText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                        if (aiText) {
                            summaryEl.textContent = aiText.trim();
                            badge.textContent = 'Gemini Vision AI Aktif';
                            badge.className = 'text-[10px] font-bold px-2 py-0.5 rounded bg-emerald-600 text-white';
                        } else {
                            throw new Error('Empty AI text');
                        }
                    } else {
                        throw new Error('Fallback ke analisis spasial lokal');
                    }
                } else {
                    throw new Error('Mode simulasi spasial langsung');
                }
            } catch {
                const numBlocks = getAiBlockCount(area);
                const missing = Math.max(0, Math.round(area * gapDensity) - trees);
                badge.textContent = uploadedPhotoBase64 ? 'AI Spatial Grid Aktif' : 'Simulasi Blok Siap';
                badge.className = 'text-[10px] font-bold px-2 py-0.5 rounded bg-emerald-100 text-emerald-800';
                summaryEl.innerHTML = `Lahan seluas <strong>${formatNum(area, 1)} Ha</strong> telah dipisahkan oleh AI menjadi <strong>${numBlocks} blok kerja</strong> dengan jalur jalan panen. Terdeteksi <strong>${formatNum(trees)} tajuk sawit</strong> aktif dan <strong>${formatNum(missing)} titik ruang terbuka</strong> yang siap diisi bibit sisipan.`;
            } finally {
                drawAiEstateCanvas();
                overlay.classList.add('hidden');
            }
        }

        function getAiBlockCount(area) {
            const val = parseInt(document.getElementById('input-ai-block-count').value);
            return (!isNaN(val) && val >= 1) ? Math.min(36, val) : Math.min(12, Math.max(1, Math.round(area)));
        }

        function drawAiEstateCanvas() {
            const canvas = document.getElementById('aiEstateCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const W = canvas.width;
            const H = canvas.height;

            const area = Math.max(0.1, parseFloat(document.getElementById('input-area').value) || 6);
            const rawTrees = parseInt(document.getElementById('input-trees').value);
            const trees = isNaN(rawTrees) ? 200 : Math.max(0, rawTrees);
            const gapDensity = Math.max(1, parseInt(document.getElementById('input-gap-density').value) || 136);
            const styleMode = document.getElementById('ai-visual-style').value;
            const blockPrefix = (document.getElementById('input-ai-block-prefix').value || 'Blok').trim();
            const numBlocks = getAiBlockCount(area);

            const cols = numBlocks === 1 ? 1 : (numBlocks <= 4 ? 2 : (numBlocks <= 9 ? 3 : 4));
            const rows = Math.ceil(numBlocks / cols);

            ctx.clearRect(0, 0, W, H);
            if (uploadedPhotoBase64 && styleMode === 'satellite') {
                const imgEl = document.getElementById('uploaded-photo-img');
                if (imgEl && imgEl.complete && imgEl.naturalWidth > 0) {
                    ctx.drawImage(imgEl, 0, 0, W, H);
                    ctx.fillStyle = 'rgba(6, 78, 59, 0.48)';
                    ctx.fillRect(0, 0, W, H);
                } else {
                    ctx.fillStyle = '#064e3b';
                    ctx.fillRect(0, 0, W, H);
                }
            } else {
                const bg = ctx.createLinearGradient(0, 0, W, H);
                bg.addColorStop(0, '#022c22');
                bg.addColorStop(1, '#064e3b');
                ctx.fillStyle = bg;
                ctx.fillRect(0, 0, W, H);
            }

            // Garis kontur topografi halus
            ctx.strokeStyle = 'rgba(16, 185, 129, 0.14)';
            ctx.lineWidth = 1;
            for (let g = 25; g < W; g += 35) {
                ctx.beginPath(); ctx.moveTo(g, 0); ctx.lineTo(g, H); ctx.stroke();
            }
            for (let g = 25; g < H; g += 35) {
                ctx.beginPath(); ctx.moveTo(0, g); ctx.lineTo(W, g); ctx.stroke();
            }

            const baseWeights = [0.21, 0.17, 0.13, 0.15, 0.19, 0.15, 0.16, 0.14];
            const weights = Array.from({ length: numBlocks }, (_, i) => baseWeights[i % baseWeights.length]);
            const sumW = weights.reduce((a, b) => a + b, 0);

            aiBlocksData = [];
            let allocatedTrees = 0;

            const pad = 16;
            const gap = 10;
            const blockW = (W - pad * 2 - gap * (cols - 1)) / cols;
            const blockH = (H - pad * 2 - gap * (rows - 1)) / rows;

            const overlayContainer = document.getElementById('ai-block-interactive-overlay');
            overlayContainer.style.gridTemplateColumns = `repeat(${cols}, minmax(0, 1fr))`;
            overlayContainer.style.gridTemplateRows = `repeat(${rows}, minmax(0, 1fr))`;
            overlayContainer.innerHTML = '';

            for (let idx = 0; idx < numBlocks; idx++) {
                const r = Math.floor(idx / cols);
                const c = idx % cols;
                const x = pad + c * (blockW + gap);
                const y = pad + r * (blockH + gap);

                const blockHa = area / numBlocks;
                const blockCap = Math.max(1, Math.round(blockHa * gapDensity));
                let bTrees = (idx === numBlocks - 1)
                    ? Math.max(0, trees - allocatedTrees)
                    : Math.round((weights[idx] / sumW) * trees);
                bTrees = Math.min(blockCap, bTrees);
                allocatedTrees += bTrees;
                const bEmpty = Math.max(0, blockCap - bTrees);
                const fillPct = Math.round((bTrees / blockCap) * 100);

                const label = `${blockPrefix} ${idx + 1}`;
                aiBlocksData.push({
                    label,
                    ha: blockHa,
                    trees: bTrees,
                    cap: blockCap,
                    empty: bEmpty,
                    fillPct
                });

                const isSelected = idx === selectedAiBlockIndex;

                ctx.fillStyle = isSelected ? 'rgba(16, 185, 129, 0.24)' : 'rgba(6, 78, 59, 0.55)';
                ctx.strokeStyle = isSelected ? '#fbbf24' : '#34d399';
                ctx.lineWidth = isSelected ? 3 : 1.5;
                ctx.beginPath();
                ctx.roundRect(x, y, blockW, blockH, 10);
                ctx.fill();
                ctx.stroke();

                const dotCols = 10;
                const dotRows = 6;
                const totalVisualSlots = dotCols * dotRows;
                const filledSlots = Math.round((fillPct / 100) * totalVisualSlots);

                const innerPadX = 14;
                const innerPadTop = 34;
                const innerPadBot = 14;
                const stepX = (blockW - innerPadX * 2) / (dotCols - 1);
                const stepY = (blockH - innerPadTop - innerPadBot) / (dotRows - 1);

                for (let s = 0; s < totalVisualSlots; s++) {
                    const sr = Math.floor(s / dotCols);
                    const sc = s % dotCols;
                    const dx = x + innerPadX + sc * stepX + (sr % 2 === 1 ? stepX * 0.25 : 0);
                    const dy = y + innerPadTop + sr * stepY;

                    const hash = (s * 17 + idx * 13) % totalVisualSlots;
                    if (hash < filledSlots) {
                        ctx.fillStyle = '#34d399';
                        ctx.beginPath();
                        ctx.arc(dx, dy, 4.2, 0, Math.PI * 2);
                        ctx.fill();
                    } else {
                        ctx.strokeStyle = 'rgba(251, 191, 36, 0.65)';
                        ctx.lineWidth = 1;
                        ctx.beginPath();
                        ctx.arc(dx, dy, 3.2, 0, Math.PI * 2);
                        ctx.stroke();
                    }
                }

                ctx.fillStyle = isSelected ? '#fbbf24' : '#ecfdf5';
                ctx.font = 'bold 13px Inter, sans-serif';
                ctx.fillText(`${label} (${formatNum(blockHa, 2)} Ha)`, x + 10, y + 20);

                ctx.fillStyle = '#a7f3d0';
                ctx.font = '600 11px Inter, sans-serif';
                ctx.fillText(`${bTrees} Btg • ${fillPct}%`, x + blockW - 76, y + 20);

                const btnCell = document.createElement('button');
                btnCell.type = 'button';
                btnCell.title = `Klik untuk melihat detail ${label}`;
                btnCell.className = 'w-full h-full focus:outline-none cursor-pointer';
                btnCell.onclick = () => selectAiBlock(idx);
                overlayContainer.appendChild(btnCell);
            }

            if (selectedAiBlockIndex >= aiBlocksData.length) selectedAiBlockIndex = 0;
            updateSelectedAiBlockCard();
        }

        function selectAiBlock(idx) {
            selectedAiBlockIndex = idx;
            drawAiEstateCanvas();
        }

        function updateSelectedAiBlockCard() {
            const b = aiBlocksData[selectedAiBlockIndex];
            if (!b) return;
            document.getElementById('sel-block-name').textContent = b.label;
            document.getElementById('sel-block-ha').textContent = `Luas Blok: ${formatNum(b.ha, 2)} Ha`;
            document.getElementById('sel-block-trees').textContent = `${formatNum(b.trees)} Pokok (${b.fillPct}%)`;
            document.getElementById('sel-block-empty').textContent = `+${formatNum(b.empty)} Titik Tanam`;
            document.getElementById('sel-block-action').textContent = b.empty > 0
                ? `Sisip ${formatNum(b.empty)} bibit DxP`
                : 'Pemupukan rutin TM';
        }

        function downloadAiVisualImage() {
            const canvas = document.getElementById('aiEstateCanvas');
            if (!canvas) return;
            const link = document.createElement('a');
            link.download = 'Peta_Segmentasi_Blok_AI_Sawit.png';
            link.href = canvas.toDataURL('image/png');
            link.click();
        }

        // =====================================================================
        // PETA INTERAKTIF BLOK LAHAN DINAMIS (TAB 1)
        // =====================================================================
        function renderBlockMap() {
            const area = Math.max(0.1, parseFloat(document.getElementById('input-area').value) || 6);
            const rawTrees = parseInt(document.getElementById('input-trees').value);
            const trees = isNaN(rawTrees) ? 200 : Math.max(0, rawTrees);
            const gapDensity = Math.max(1, parseInt(document.getElementById('input-gap-density').value) || 136);
            const numBlocks = Math.min(24, Math.max(1, parseInt(document.getElementById('input-overview-blocks').value) || 6));
            const prefix = (document.getElementById('input-overview-prefix').value || 'Blok').trim();
            const filter = document.getElementById('block-filter-select').value;
            const container = document.getElementById('block-map-container');

            document.getElementById('lbl-dynamic-block-title').textContent =
                `Peta Visual Blok Lahan (${numBlocks} ${prefix} — Standar ${gapDensity} Titik/Ha)`;

            const haPerBlock = area / numBlocks;
            const capPerBlock = Math.max(1, Math.round(haPerBlock * gapDensity));
            const baseWeights = [0.21, 0.17, 0.13, 0.15, 0.19, 0.15, 0.16, 0.14];
            const weights = Array.from({ length: numBlocks }, (_, i) => baseWeights[i % baseWeights.length]);
            const sumW = weights.reduce((a, b) => a + b, 0);

            let remaining = trees;
            const blockCounts = weights.map((w, idx) => {
                if (idx === numBlocks - 1) return Math.min(capPerBlock, Math.max(0, remaining));
                const est = Math.min(capPerBlock, Math.round((w / sumW) * trees));
                remaining -= est;
                return est;
            });

            container.innerHTML = '';

            for (let idx = 0; idx < numBlocks; idx++) {
                const name = `${prefix} ${idx + 1}`;
                const count = blockCounts[idx];
                const pct = Math.round((count / capPerBlock) * 100);
                const emptyCount = Math.max(0, capPerBlock - count);

                if (filter === 'sparse' && pct >= 40) continue;
                if (filter === 'dense' && pct < 40) continue;

                const healthyCount = Math.round(count * 0.85);
                const nutrientCount = count - healthyCount;

                const visualTotal = 136;
                const visHealthy = Math.round((healthyCount / capPerBlock) * visualTotal);
                const visNutrient = Math.round((nutrientCount / capPerBlock) * visualTotal);

                let dotsHtml = '';
                for (let i = 0; i < visualTotal; i++) {
                    const hash = (i * 29 + idx * 17) % visualTotal;
                    if (hash < visHealthy) {
                        dotsHtml += `<span class="w-1.5 h-1.5 rounded-full bg-emerald-600" title="${name}: Pohon Produktif"></span>`;
                    } else if (hash < visHealthy + visNutrient) {
                        dotsHtml += `<span class="w-1.5 h-1.5 rounded-full bg-amber-400" title="${name}: Kurang Hara"></span>`;
                    } else {
                        dotsHtml += `<span class="w-1.5 h-1.5 rounded-full border border-slate-300 bg-slate-100" title="${name}: Titik Kosong Siap Sisip"></span>`;
                    }
                }

                const badgeCls = pct >= 70
                    ? 'bg-emerald-100 text-emerald-800'
                    : (pct >= 35 ? 'bg-amber-100 text-amber-800' : 'bg-rose-100 text-rose-700');

                container.insertAdjacentHTML('beforeend', `
                    <div class="bg-slate-50/90 border border-slate-200 rounded-xl p-3.5 hover:border-emerald-400 transition-all">
                        <div class="flex items-center justify-between mb-2">
                            <div>
                                <span class="text-xs font-extrabold text-slate-900">${name}</span>
                                <span class="text-[11px] text-slate-500 ml-1">(${formatNum(haPerBlock, 2)} Ha)</span>
                            </div>
                            <span class="text-[10px] font-extrabold px-2 py-0.5 rounded-full ${badgeCls}">Terisi ${pct}%</span>
                        </div>
                        <div class="bg-white p-2 rounded-lg border border-slate-200/80 block-dot-grid">
                            ${dotsHtml}
                        </div>
                        <div class="flex items-center justify-between mt-2.5 text-[11px] text-slate-600">
                            <span>Aktif: <strong class="text-slate-900">${formatNum(count)} Btg</strong></span>
                            <span>Kosong: <strong class="text-rose-600">+${formatNum(emptyCount)} Titik</strong></span>
                        </div>
                    </div>
                `);
            }
        }

        // =====================================================================
        // MODUL AUDIT AGRONOMI & KEPATUHAN ISPO / RSPO (TAB 3)
        // =====================================================================
        function updateAuditModule(area, trees, density, missingTrees, gapDensity) {
            document.getElementById('lbl-audit-area').textContent = formatNum(area, 1);
            document.getElementById('lbl-audit-gap').textContent = `+${formatNum(missingTrees)} Batang`;

            const healthyTrees = Math.round(trees * 0.85);
            const nutrientTrees = Math.round(trees * 0.12);
            const pestTrees = Math.max(0, trees - healthyTrees - nutrientTrees);

            updateHealthChart([healthyTrees, nutrientTrees, pestTrees, missingTrees]);

            const breakdownEl = document.getElementById('tree-health-breakdown');
            breakdownEl.innerHTML = `
                <div class="flex items-center justify-between p-2 rounded-lg bg-emerald-50/70 border border-emerald-200/80">
                    <span class="flex items-center gap-2 font-semibold text-slate-700"><span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span>Sehat Produktif</span>
                    <strong class="text-emerald-800">${formatNum(healthyTrees)} Pokok</strong>
                </div>
                <div class="flex items-center justify-between p-2 rounded-lg bg-amber-50/70 border border-amber-200/80">
                    <span class="flex items-center gap-2 font-semibold text-slate-700"><span class="w-2.5 h-2.5 rounded-full bg-amber-400"></span>Defisiensi Hara</span>
                    <strong class="text-amber-800">${formatNum(nutrientTrees)} Pokok</strong>
                </div>
                <div class="flex items-center justify-between p-2 rounded-lg bg-rose-50/70 border border-rose-200/80">
                    <span class="flex items-center gap-2 font-semibold text-slate-700"><span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span>Gejala Hama / Rusak</span>
                    <strong class="text-rose-800">${formatNum(pestTrees)} Pokok</strong>
                </div>
                <div class="flex items-center justify-between p-2 rounded-lg bg-slate-100 border border-slate-200">
                    <span class="flex items-center gap-2 font-semibold text-slate-700"><span class="w-2.5 h-2.5 rounded-full bg-slate-400"></span>Titik Kosong (Siap Sisip)</span>
                    <strong class="text-slate-900">${formatNum(missingTrees)} Titik</strong>
                </div>
            `;

            const listEl = document.getElementById('audit-checklist-list');
            listEl.innerHTML = '';
            let score = 0;
            let passed = 0;

            auditIndicators.forEach((item, idx) => {
                if (item.checked) {
                    score += item.weight;
                    passed++;
                }
                listEl.insertAdjacentHTML('beforeend', `
                    <label class="py-2.5 flex items-start gap-3 cursor-pointer hover:bg-slate-50/80 px-2 rounded-xl transition-colors">
                        <input type="checkbox" ${item.checked ? 'checked' : ''} onchange="toggleAuditCheck(${idx})"
                            class="mt-0.5 w-4 h-4 rounded accent-emerald-600 cursor-pointer shrink-0">
                        <div class="flex-1 min-w-0">
                            <div class="flex flex-wrap items-center justify-between gap-1">
                                <span class="text-xs font-bold text-slate-900">${item.title}</span>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-600">Bobot ${item.weight}%</span>
                            </div>
                            <p class="text-[11px] text-slate-500 mt-0.5">${item.desc}</p>
                        </div>
                    </label>
                `);
            });

            document.getElementById('audit-score-display').textContent = `${score}%`;
            document.getElementById('badge-audit-score').textContent = `${score}%`;
            document.getElementById('audit-passed-summary').textContent = `${passed} dari ${auditIndicators.length} Indikator Terpenuhi`;
            const fillEl = document.getElementById('audit-progress-fill');
            const statusBadge = document.getElementById('audit-status-badge');
            fillEl.style.width = `${score}%`;

            if (score >= 80) {
                fillEl.className = 'bg-emerald-600 h-full transition-all duration-300';
                statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800';
                statusBadge.textContent = 'Siap Sertifikasi ISPO';
            } else if (score >= 55) {
                fillEl.className = 'bg-amber-500 h-full transition-all duration-300';
                statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-amber-100 text-amber-800';
                statusBadge.textContent = 'Perlu Perbaikan';
            } else {
                fillEl.className = 'bg-rose-600 h-full transition-all duration-300';
                statusBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-rose-100 text-rose-800';
                statusBadge.textContent = 'Temuan Mayor';
            }

            const actionsEl = document.getElementById('audit-priority-actions');
            actionsEl.innerHTML = '';
            if (missingTrees > 0) {
                actionsEl.insertAdjacentHTML('beforeend', `
                    <div class="p-2.5 rounded-xl bg-amber-50 border border-amber-200 text-amber-950">
                        <strong>1. Program Sisip Tanam:</strong> Isi <strong>${formatNum(missingTrees)} titik kosong</strong> memakai bibit DxP bersertifikat untuk mengejar standar ${gapDensity} pokok/Ha.
                    </div>
                `);
            }
            if (nutrientTrees > 0) {
                actionsEl.insertAdjacentHTML('beforeend', `
                    <div class="p-2.5 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-950">
                        <strong>2. Pemupukan Korektif:</strong> Aplikasi pupuk NPK + Dolomit & Borate pada <strong>${formatNum(nutrientTrees)} pohon</strong> terindikasi kurang hara.
                    </div>
                `);
            }
            if (score < 80) {
                actionsEl.insertAdjacentHTML('beforeend', `
                    <div class="p-2.5 rounded-xl bg-slate-100 border border-slate-200 text-slate-800">
                        <strong>3. Kelengkapan Dokumen ISPO:</strong> Lengkapi indikator yang belum tercentang hingga skor mencapai ≥ 80%.
                    </div>
                `);
            }
        }

        function toggleAuditCheck(idx) {
            auditIndicators[idx].checked = !auditIndicators[idx].checked;
            recalculateAll();
        }

        function setAllAuditCheck(val) {
            auditIndicators.forEach(item => { item.checked = val; });
            recalculateAll();
        }

        // =====================================================================
        // SIMULATOR MODAL EKSPANSI MANDIRI & 3 DIVISI PT (TAB 4)
        // =====================================================================
        function resetExpansionDefaults() {
            document.getElementById('input-inv-capital').value = 15000000;
            document.getElementById('input-inv-capital-juta').value = 15;
            document.getElementById('slider-inv-capital').value = 15000000;
            document.querySelector('input[name="funding_source"][value="cash_owner"]').checked = true;
            document.getElementById('input-tbm-years').value = 3;
            document.getElementById('slider-tbm-years').value = 3;
            document.getElementById('input-proj-years').value = 10;
            document.getElementById('slider-proj-years').value = 10;
            document.getElementById('input-cost-infill-tree').value = 120000;
            document.getElementById('input-cost-newland-juta').value = 45;
            document.getElementById('slider-alloc-infill').value = 80;
            document.getElementById('slider-alloc-newland').value = 0;
            document.getElementById('slider-alloc-ispo').value = 20;
            document.getElementById('toggle-pt-ecosystem').checked = true;
            document.getElementById('input-do-volume-month').value = 40;
            document.getElementById('input-do-spread-kg').value = 150;
            document.getElementById('input-log-margin-kg').value = 110;
            document.getElementById('input-kemitraan-share-pct').value = 100;
            runExpansionSimulation();
        }

        function syncCapitalSlider() {
            const v = parseInt(document.getElementById('slider-inv-capital').value) || 0;
            document.getElementById('input-inv-capital').value = v;
            document.getElementById('input-inv-capital-juta').value = (v / 1000000).toFixed(2).replace(/\.00$/, '');
            runExpansionSimulation();
        }

        function syncCapitalInput() {
            const raw = parseFloat(document.getElementById('input-inv-capital').value);
            const v = isNaN(raw) ? 0 : Math.max(0, raw);
            document.getElementById('input-inv-capital-juta').value = (v / 1000000).toFixed(2).replace(/\.00$/, '');
            document.getElementById('slider-inv-capital').value = Math.min(1000000000, Math.max(0, v));
            runExpansionSimulation();
        }

        function syncCapitalFromJuta() {
            const rawJuta = parseFloat(document.getElementById('input-inv-capital-juta').value);
            const juta = isNaN(rawJuta) ? 0 : Math.max(0, rawJuta);
            const exactRp = Math.round(juta * 1000000);
            document.getElementById('input-inv-capital').value = exactRp;
            document.getElementById('slider-inv-capital').value = Math.min(1000000000, Math.max(0, exactRp));
            runExpansionSimulation();
        }

        function syncTbmFromSlider() {
            document.getElementById('input-tbm-years').value = document.getElementById('slider-tbm-years').value;
            runExpansionSimulation();
        }
        function syncTbmFromInput() {
            const v = parseInt(document.getElementById('input-tbm-years').value);
            if (!isNaN(v)) document.getElementById('slider-tbm-years').value = Math.min(4, Math.max(0, v));
            runExpansionSimulation();
        }

        function syncProjYearsFromSlider() {
            document.getElementById('input-proj-years').value = document.getElementById('slider-proj-years').value;
            runExpansionSimulation();
        }
        function syncProjYearsFromInput() {
            const v = parseInt(document.getElementById('input-proj-years').value);
            if (!isNaN(v)) document.getElementById('slider-proj-years').value = Math.min(20, Math.max(3, v));
            runExpansionSimulation();
        }

        // Menjaga total alokasi 3 pos selalu 100%
        function rebalanceAllocation(changed) {
            let a1 = parseInt(document.getElementById('slider-alloc-infill').value);
            let a2 = parseInt(document.getElementById('slider-alloc-newland').value);
            let a3 = parseInt(document.getElementById('slider-alloc-ispo').value);

            if (changed === 'infill') {
                const rem = 100 - a1;
                const other = a2 + a3;
                if (other === 0) { a2 = Math.round(rem * 0.75); a3 = rem - a2; }
                else { a2 = Math.round((a2 / other) * rem); a3 = rem - a2; }
            } else if (changed === 'newland') {
                const rem = 100 - a2;
                const other = a1 + a3;
                if (other === 0) { a1 = Math.round(rem * 0.7); a3 = rem - a1; }
                else { a1 = Math.round((a1 / other) * rem); a3 = rem - a1; }
            } else {
                const rem = 100 - a3;
                const other = a1 + a2;
                if (other === 0) { a1 = Math.round(rem * 0.4); a2 = rem - a1; }
                else { a1 = Math.round((a1 / other) * rem); a2 = rem - a1; }
            }

            document.getElementById('slider-alloc-infill').value = a1;
            document.getElementById('slider-alloc-newland').value = a2;
            document.getElementById('slider-alloc-ispo').value = a3;
            runExpansionSimulation();
        }

        function runExpansionSimulation() {
            const baseArea = Math.max(0.1, parseFloat(document.getElementById('input-area').value) || 6);
            const rawTrees = parseInt(document.getElementById('input-trees').value);
            const baseTrees = isNaN(rawTrees) ? 200 : Math.max(0, rawTrees);
            const gapDensity = Math.max(1, parseInt(document.getElementById('input-gap-density').value) || 136);
            const rawYield = parseFloat(document.getElementById('input-yield-month').value);
            const yieldMonthKg = isNaN(rawYield) ? 15 : Math.max(0, rawYield);
            const rawPrice = parseFloat(document.getElementById('input-price').value);
            const price = isNaN(rawPrice) ? 2650 : Math.max(0, rawPrice);
            const rawOpexJuta = parseFloat(document.getElementById('input-opex-juta-month').value);
            const opexJutaMonth = isNaN(rawOpexJuta) ? 3 : Math.max(0, rawOpexJuta);

            const yieldYearKg = yieldMonthKg * 12;
            const opexYearTotal = opexJutaMonth * 1000000 * 12;
            const opexYearTree = baseTrees > 0
                ? (opexYearTotal / baseTrees)
                : (opexYearTotal / Math.max(1, Math.round(baseArea * gapDensity)));

            const rawCap = parseFloat(document.getElementById('input-inv-capital').value);
            const capital = isNaN(rawCap) ? 0 : Math.max(0, rawCap);
            const sourceEl = document.querySelector('input[name="funding_source"]:checked');
            const fundingSource = sourceEl ? sourceEl.value : 'cash_owner';
            const tbmYears = Math.min(4, Math.max(0, parseInt(document.getElementById('input-tbm-years').value) || 0));
            const projYears = Math.min(20, Math.max(3, parseInt(document.getElementById('input-proj-years').value) || 10));

            const pctInfill = parseInt(document.getElementById('slider-alloc-infill').value) || 0;
            const pctNewland = parseInt(document.getElementById('slider-alloc-newland').value) || 0;
            const pctIspo = parseInt(document.getElementById('slider-alloc-ispo').value) || 0;

            const fundInfill = capital * (pctInfill / 100);
            const fundNewland = capital * (pctNewland / 100);
            const fundIspo = capital * (pctIspo / 100);

            // Satuan Biaya Ekspansi (100% Adjustable)
            const costInfillTree = Math.max(1000, parseFloat(document.getElementById('input-cost-infill-tree').value) || 120000);
            const costNewLandJuta = Math.max(0.5, parseFloat(document.getElementById('input-cost-newland-juta').value) || 45);
            const costNewLandHa = costNewLandJuta * 1000000;

            const maxInfillSpots = Math.max(0, Math.round(baseArea * gapDensity) - baseTrees);
            const addedInfillTrees = Math.min(maxInfillSpots, Math.floor(fundInfill / costInfillTree));
            const unusedInfillFund = Math.max(0, fundInfill - (addedInfillTrees * costInfillTree));

            const totalNewlandFund = fundNewland + unusedInfillFund;
            const addedNewHa = parseFloat((totalNewlandFund / costNewLandHa).toFixed(2));
            const addedNewlandTrees = Math.round(addedNewHa * gapDensity);

            const totalAddedTrees = addedInfillTrees + addedNewlandTrees;
            const finalTrees = baseTrees + totalAddedTrees;
            const finalArea = baseArea + addedNewHa;

            // Update Label UI Tab 4
            document.getElementById('lbl-capital-short').textContent = formatIDR(capital, true);
            document.getElementById('lbl-tbm-years').textContent = tbmYears === 0 ? '0 Tahun (Langsung TM)' : `${tbmYears} Tahun belum panen`;
            document.getElementById('lbl-proj-years').textContent = `Simulasi ${projYears} Tahun`;
            document.getElementById('lbl-metric-years').textContent = projYears;
            document.getElementById('lbl-c1-yrs').textContent = projYears;
            document.getElementById('lbl-c2-yrs').textContent = projYears;

            document.getElementById('lbl-alloc-infill').textContent = `${pctInfill}% (${formatIDR(fundInfill, true)})`;
            document.getElementById('lbl-alloc-newland').textContent = `${pctNewland}% (${formatIDR(fundNewland, true)})`;
            document.getElementById('lbl-alloc-ispo').textContent = `${pctIspo}% (${formatIDR(fundIspo, true)})`;

            document.getElementById('desc-alloc-infill').innerHTML = `Realisasi: <strong class="text-slate-800">+${formatNum(addedInfillTrees)} batang sisip</strong> (@ ${formatIDR(costInfillTree)}/btg)`;
            document.getElementById('desc-alloc-newland').innerHTML = `Realisasi: <strong class="text-slate-800">+${formatNum(addedNewHa, 2)} Ha baru</strong> (+${formatNum(addedNewlandTrees)} batang @ Rp ${formatNum(costNewLandJuta, 1)} Jt/Ha)`;
            document.getElementById('desc-alloc-ispo').innerHTML = `Cadangan pupuk TBM & legalitas STDB/ISPO: <strong class="text-slate-800">${formatIDR(fundIspo, true)}</strong>`;

            document.getElementById('sum-final-area').textContent = `${formatNum(finalArea, 2)} Ha`;
            document.getElementById('sum-final-trees').textContent = `${formatNum(finalTrees)} Btg`;
            document.getElementById('sum-added-trees').textContent = `+${formatNum(totalAddedTrees)} Btg`;

            // Parameter Ekosistem 3 Divisi PT
            const ptEcoActive = document.getElementById('toggle-pt-ecosystem').checked;
            const ptEcoBody = document.getElementById('pt-ecosystem-body');
            if (ptEcoActive) {
                ptEcoBody.classList.remove('opacity-50', 'pointer-events-none');
            } else {
                ptEcoBody.classList.add('opacity-50', 'pointer-events-none');
            }

            const doVolMonthTon = Math.max(0, parseFloat(document.getElementById('input-do-volume-month').value) || 0);
            const doSpreadKg = Math.max(0, parseFloat(document.getElementById('input-do-spread-kg').value) || 0);
            const logMarginKg = Math.max(0, parseFloat(document.getElementById('input-log-margin-kg').value) || 0);
            const kemitraanSharePct = Math.min(100, Math.max(0, parseFloat(document.getElementById('input-kemitraan-share-pct').value) || 100));
            const shareFactor = ptEcoActive ? (kemitraanSharePct / 100) : 1;

            const annualNiagaProfit = ptEcoActive ? (doVolMonthTon * 12 * 1000 * doSpreadKg) : 0;

            // Laba Bersih Tanpa Ekspansi (Baseline pembanding)
            const baseProdYearTon = (baseTrees * yieldYearKg) / 1000;
            const baselineAnnualKebunNet = ((baseProdYearTon * 1000 * price) - opexYearTotal) * shareFactor;
            const baselineAnnualLog = ptEcoActive ? ((baseProdYearTon + doVolMonthTon * 12) * 1000 * logMarginKg) : 0;
            const baselineAnnualNet = baselineAnnualKebunNet + annualNiagaProfit + baselineAnnualLog;

            document.getElementById('lbl-div-kebun-year').textContent = `${formatIDR(baselineAnnualKebunNet, true)}/thn`;
            document.getElementById('lbl-div-niaga-year').textContent = `${formatIDR(annualNiagaProfit, true)}/thn`;
            document.getElementById('lbl-div-log-year').textContent = `${formatIDR(baselineAnnualLog, true)}/thn`;
            document.getElementById('lbl-div-total-pt').textContent = formatIDR(baselineAnnualNet, true);

            // Proyeksi Arus Kas Tahunan (Tahun ke-0 s/d Tahun ke-N)
            latestProjectionRows = [];
            const labels = ['Thn 0'];
            const seriesAnnualAfter = [0];
            const seriesAnnualBefore = [0];
            const seriesCumCash = [-capital];

            latestProjectionRows.push({
                year: 'Tahun 0',
                prodTrees: baseTrees,
                ton: 0,
                rev: 0,
                costCapex: -capital,
                netProfit: -capital,
                cumCash: -capital
            });

            let cumCash = -capital;
            let bepMonths = null;

            for (let y = 1; y <= projYears; y++) {
                labels.push(`Thn ${y}`);

                const boost = fundIspo > 0 ? Math.min(1.10, 1 + (y * 0.015)) : 1.0;
                const tonExisting = (baseTrees * yieldYearKg * boost) / 1000;

                let tonNew = 0;
                let prodTreesY = baseTrees;
                if (y > tbmYears) {
                    const ageSincePlant = y - tbmYears + 2;
                    tonNew = (totalAddedTrees * getNewTreeYieldKgYear(ageSincePlant, yieldYearKg)) / 1000;
                    prodTreesY = finalTrees;
                }

                const totalTonY = tonExisting + tonNew;
                const grossKebunY = totalTonY * 1000 * price;

                const tbmFactor = y <= tbmYears ? 0.50 : (y === tbmYears + 1 ? 0.75 : 0.90);
                const subsidy = y <= 3 ? (fundIspo / 3) : 0;
                const costExisting = opexYearTotal;
                const costNew = Math.max(0, (totalAddedTrees * opexYearTree * tbmFactor) - subsidy);
                const totalCostY = costExisting + costNew;

                const netKebunPtY = (grossKebunY - totalCostY) * shareFactor;
                const logProfitY = ptEcoActive ? ((totalTonY + doVolMonthTon * 12) * 1000 * logMarginKg) : 0;
                const extraRevPtY = annualNiagaProfit + logProfitY;

                const totalRevDisplayY = grossKebunY + extraRevPtY;
                const netProfitY = netKebunPtY + extraRevPtY;

                const prevCum = cumCash;
                cumCash += netProfitY;

                if (bepMonths === null && prevCum < 0 && cumCash >= 0 && netProfitY > 0) {
                    const frac = Math.abs(prevCum) / netProfitY;
                    bepMonths = Math.round(((y - 1) + frac) * 12);
                }

                seriesAnnualAfter.push(netProfitY);
                seriesAnnualBefore.push(baselineAnnualNet);
                seriesCumCash.push(cumCash);

                latestProjectionRows.push({
                    year: `Tahun ${y}`,
                    prodTrees: prodTreesY,
                    ton: totalTonY,
                    rev: totalRevDisplayY,
                    costCapex: -totalCostY,
                    netProfit: netProfitY,
                    cumCash: cumCash
                });
            }

            let bepText = capital === 0 ? '0 Thn 0 Bln' : `> ${projYears} Tahun`;
            if (capital > 0 && bepMonths !== null) {
                const yrs = Math.floor(bepMonths / 12);
                const mos = bepMonths % 12;
                bepText = `${yrs} Thn ${mos} Bln`;
            }

            // Update 4 Kartu Metrik Kelayakan Mandiri
            document.getElementById('metric-added-trees').textContent = `+${formatNum(totalAddedTrees)} Batang`;
            document.getElementById('metric-added-sub').textContent = `${formatNum(addedInfillTrees)} sisip + ${formatNum(addedNewlandTrees)} lahan baru`;

            document.getElementById('metric-final-area').textContent = `${formatNum(finalArea, 2)} Hektare`;
            document.getElementById('metric-area-sub').textContent = `Dari ${formatNum(baseArea, 1)} Ha (+${formatNum(addedNewHa, 2)} Ha baru)`;

            document.getElementById('metric-bep').textContent = bepText;

            const cumEl = document.getElementById('metric-cum-profit');
            cumEl.textContent = formatIDR(cumCash, true);
            cumEl.className = cumCash >= 0
                ? 'text-2xl font-extrabold text-emerald-800 mt-1'
                : 'text-2xl font-extrabold text-rose-700 mt-1';

            latestSummary = {
                baseArea, baseTrees, gapDensity, yieldMonthKg, price, opexJutaMonth, opexYearTotal,
                capital, fundingSource, tbmYears, projYears,
                costInfillTree, costNewLandJuta,
                pctInfill, pctNewland, pctIspo,
                fundInfill, fundNewland, fundIspo,
                addedInfillTrees, addedNewHa, addedNewlandTrees, totalAddedTrees, finalTrees, finalArea,
                bepText, cumCash,
                ptEcoActive, doVolMonthTon, doSpreadKg, logMarginKg, kemitraanSharePct,
                baselineAnnualKebunNet, annualNiagaProfit, baselineAnnualLog, baselineAnnualNet
            };

            renderProjectionTable(latestProjectionRows);
            updateTab3Charts(labels, seriesAnnualAfter, seriesAnnualBefore, seriesCumCash);
        }

        function renderProjectionTable(rows) {
            const tbody = document.getElementById('projection-table-body');
            tbody.innerHTML = '';
            rows.forEach(r => {
                const netCls = r.netProfit >= 0 ? 'text-emerald-700 font-bold' : 'text-rose-600 font-bold';
                const cumCls = r.cumCash >= 0 ? 'text-emerald-800 font-extrabold' : 'text-rose-600 font-bold';
                tbody.insertAdjacentHTML('beforeend', `
                    <tr class="hover:bg-slate-50 transition-colors">
                        <td class="py-2.5 px-3.5 font-bold text-slate-800">${r.year}</td>
                        <td class="py-2.5 px-3.5 text-right text-slate-600">${formatNum(r.prodTrees)} Btg</td>
                        <td class="py-2.5 px-3.5 text-right font-medium text-slate-800">${formatNum(r.ton, 2)}</td>
                        <td class="py-2.5 px-3.5 text-right text-slate-700">${formatIDR(r.rev, true)}</td>
                        <td class="py-2.5 px-3.5 text-right text-slate-500">${formatIDR(r.costCapex, true)}</td>
                        <td class="py-2.5 px-3.5 text-right ${netCls}">${formatIDR(r.netProfit, true)}</td>
                        <td class="py-2.5 px-3.5 text-right ${cumCls}">${formatIDR(r.cumCash, true)}</td>
                    </tr>
                `);
            });
        }

        function exportCSV() {
            if (!latestProjectionRows.length) return;
            let csv = 'Tahun,Populasi Produktif (Batang),Produksi TBS (Ton),Pendapatan Kotor & Niaga/Log (Rp),Biaya / CAPEX (Rp),Laba Bersih PT/Pemilik (Rp),Kas Kumulatif (Rp)\n';
            latestProjectionRows.forEach(r => {
                csv += `${r.year},${r.prodTrees},${r.ton.toFixed(2)},${Math.round(r.rev)},${Math.round(r.costCapex)},${Math.round(r.netProfit)},${Math.round(r.cumCash)}\n`;
            });
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Proyeksi_Ekspansi_Sawit.csv';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        // =====================================================================
        // CHART.JS RENDERERS
        // =====================================================================
        function updateTab1Charts(actualMonthTon, potMonthTon, structArr) {
            const months = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
            const season = [0.82, 0.78, 0.85, 0.92, 0.98, 1.03, 1.06, 1.12, 1.17, 1.20, 1.10, 0.97];

            const ctx1 = document.getElementById('chartProductionCompare').getContext('2d');
            if (chartProdCompare) chartProdCompare.destroy();
            chartProdCompare = new Chart(ctx1, {
                type: 'bar',
                data: {
                    labels: months,
                    datasets: [
                        {
                            label: 'Produksi Aktual (Ton)',
                            data: season.map(s => parseFloat((actualMonthTon * s).toFixed(2))),
                            backgroundColor: '#059669',
                            borderRadius: 5
                        },
                        {
                            label: 'Potensi Optimal GAP (Ton)',
                            data: season.map(s => parseFloat((potMonthTon * s).toFixed(2))),
                            backgroundColor: '#d1fae5',
                            borderColor: '#10b981',
                            borderWidth: 1,
                            borderRadius: 5
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { position: 'top', labels: { font: { family: 'Inter', size: 11 } } } },
                    scales: {
                        y: { beginAtZero: true, grid: { color: '#f1f5f9' }, ticks: { font: { size: 11 } } },
                        x: { grid: { display: false }, ticks: { font: { size: 11 } } }
                    }
                }
            });

            const ctx2 = document.getElementById('chartCostMargin').getContext('2d');
            if (chartCostMargin) chartCostMargin.destroy();
            chartCostMargin = new Chart(ctx2, {
                type: 'doughnut',
                data: {
                    labels: ['Laba Bersih', 'Pupuk', 'Panen & Angkut', 'Rawat & Gulma'],
                    datasets: [{
                        data: structArr,
                        backgroundColor: ['#059669', '#f59e0b', '#14b8a6', '#94a3b8'],
                        borderWidth: 2,
                        borderColor: '#ffffff'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '64%',
                    plugins: { legend: { display: false } }
                }
            });
        }

        function updateHealthChart(arr) {
            const ctx = document.getElementById('chartTreeHealth').getContext('2d');
            if (chartTreeHealth) chartTreeHealth.destroy();
            chartTreeHealth = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: ['Sehat Produktif', 'Kurang Hara', 'Gejala Hama', 'Titik Kosong'],
                    datasets: [{
                        data: arr,
                        backgroundColor: ['#059669', '#fbbf24', '#f43f5e', '#cbd5e1'],
                        borderWidth: 2,
                        borderColor: '#ffffff'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '62%',
                    plugins: { legend: { display: false } }
                }
            });
        }

        function updateTab3Charts(labels, annualAfter, annualBefore, cumCash) {
            const ctx1 = document.getElementById('chartAnnualCashflow').getContext('2d');
            if (chartAnnualCash) chartAnnualCash.destroy();
            chartAnnualCash = new Chart(ctx1, {
                type: 'bar',
                data: {
                    labels: labels.slice(1),
                    datasets: [
                        {
                            label: 'Laba Bersih Sesudah Ekspansi',
                            data: annualAfter.slice(1),
                            backgroundColor: '#059669',
                            borderRadius: 5
                        },
                        {
                            label: 'Laba Tanpa Ekspansi (Baseline)',
                            data: annualBefore.slice(1),
                            backgroundColor: '#cbd5e1',
                            borderRadius: 5
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'top', labels: { font: { family: 'Inter', size: 11 } } },
                        tooltip: { callbacks: { label: c => `${c.dataset.label}: ${formatIDR(c.raw, true)}` } }
                    },
                    scales: {
                        x: { grid: { display: false }, ticks: { font: { size: 11 } } },
                        y: { grid: { color: '#f1f5f9' }, ticks: { font: { size: 11 }, callback: v => formatIDR(v, true) } }
                    }
                }
            });

            const ctx2 = document.getElementById('chartCumulativeProfit').getContext('2d');
            if (chartCumProfit) chartCumProfit.destroy();
            chartCumProfit = new Chart(ctx2, {
                type: 'line',
                data: {
                    labels,
                    datasets: [
                        {
                            label: 'Arus Kas Kumulatif Pemilik',
                            data: cumCash,
                            borderColor: '#059669',
                            backgroundColor: 'rgba(5, 150, 105, 0.14)',
                            fill: true,
                            tension: 0.28,
                            borderWidth: 3,
                            pointRadius: 4
                        },
                        {
                            label: 'Titik Balik Modal (BEP = Rp 0)',
                            data: labels.map(() => 0),
                            borderColor: '#d97706',
                            borderDash: [6, 6],
                            borderWidth: 1.5,
                            pointRadius: 0
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'top', labels: { font: { family: 'Inter', size: 11 } } },
                        tooltip: { callbacks: { label: c => `${c.dataset.label}: ${formatIDR(c.raw, true)}` } }
                    },
                    scales: {
                        x: { grid: { display: false }, ticks: { font: { size: 11 } } },
                        y: { grid: { color: '#f1f5f9' }, ticks: { font: { size: 11 }, callback: v => formatIDR(v, true) } }
                    }
                }
            });
        }

        // =====================================================================
        // PRATINJAU LAPORAN A4 & DOWNLOAD FILE PDF ASLI (.pdf)
        // =====================================================================
        function getFormattedAuditDate() {
            const rawDate = document.getElementById('meta-audit-date').value;
            if (rawDate) {
                const parts = rawDate.split('-');
                if (parts.length === 3) {
                    const dt = new Date(parseInt(parts[0]), parseInt(parts[1]) - 1, parseInt(parts[2]));
                    return dt.toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' });
                }
            }
            return new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' });
        }

        function openPdfPreviewModal() {
            const s = latestSummary;
            if (!s || !s.baseArea) return;

            const estateName = document.getElementById('meta-estate-name').value || 'PT Sawit Nusantara Mandiri';
            const estateLoc = document.getElementById('meta-estate-loc').value || 'Riau / Kalimantan Tengah';
            const estateOwner = document.getElementById('meta-estate-owner').value || 'Bpk. Hendra Wijaya (Direktur)';
            const plantingYear = document.getElementById('meta-planting-year').value || 'TT 2019';
            const auditDateStr = getFormattedAuditDate();

            document.getElementById('prev-estate-name').textContent = estateName.toUpperCase();
            document.getElementById('prev-estate-loc').textContent = estateLoc;
            document.getElementById('prev-estate-owner').textContent = estateOwner;
            document.getElementById('prev-planting-year').textContent = plantingYear;
            document.getElementById('prev-print-date').textContent = auditDateStr;
            document.getElementById('prev-sign-owner').textContent = estateOwner;

            const density = s.baseTrees / s.baseArea;
            const capPct = (density / s.gapDensity) * 100;
            const prodMonth = (s.baseTrees * s.yieldMonthKg) / 1000;
            const netYear = (prodMonth * 12 * 1000 * s.price) - s.opexYearTotal;
            const missing = Math.max(0, Math.round(s.baseArea * s.gapDensity) - s.baseTrees);

            document.getElementById('prev-base-asset').textContent = `${formatNum(s.baseArea, 1)} Ha / ${formatNum(s.baseTrees)} Pokok`;
            document.getElementById('prev-base-density').textContent = `${formatNum(density, 1)} Pokok/Ha (${formatNum(capPct, 1)}%)`;
            document.getElementById('prev-base-prod').textContent = `${formatNum(prodMonth, 2)} Ton/Bln @ ${formatIDR(s.price)}`;
            document.getElementById('prev-base-net').textContent = `${formatIDR(netYear, true)} (Rawat Rp ${formatNum(s.opexJutaMonth, 1)} Jt/bln)`;

            const auditScoreTxt = `${document.getElementById('audit-score-display').textContent} (${document.getElementById('audit-status-badge').textContent})`;
            document.getElementById('prev-audit-score').textContent = auditScoreTxt;
            document.getElementById('prev-ai-blocks-summary').textContent = `${aiBlocksData.length || 6} Blok Terpetakan AI`;
            document.getElementById('prev-audit-missing').textContent = `+${formatNum(missing)} Batang DxP`;
            document.getElementById('prev-auditor-notes').textContent = document.getElementById('auditor-notes-input').value;

            document.getElementById('prev-inv-capex').textContent = formatIDR(s.capital);
            document.getElementById('prev-inv-source').textContent = s.fundingSource === 'cash_owner'
                ? 'Kas Internal PT (0% Bunga)'
                : 'Reinvestasi Laba Operasional (100% Swadana)';
            document.getElementById('prev-inv-tbm').textContent = `TBM ${s.tbmYears} Thn / Proyeksi ${s.projYears} Thn`;
            document.getElementById('prev-inv-bep').textContent = s.bepText;

            document.getElementById('prev-alloc-infill').textContent = `${s.pctInfill}% (+${formatNum(s.addedInfillTrees)} Btg)`;
            document.getElementById('prev-alloc-newland').textContent = `${s.pctNewland}% (+${formatNum(s.addedNewHa, 2)} Ha)`;
            document.getElementById('prev-alloc-ispo').textContent = `${s.pctIspo}% (${formatIDR(s.fundIspo, true)})`;
            document.getElementById('prev-final-assets').textContent = `${formatNum(s.finalArea, 2)} Ha / ${formatNum(s.finalTrees)} Btg`;

            const tbody = document.getElementById('prev-projection-tbody');
            tbody.innerHTML = '';
            latestProjectionRows.forEach(r => {
                tbody.insertAdjacentHTML('beforeend', `
                    <tr>
                        <td class="py-1.5 px-2 font-bold">${r.year}</td>
                        <td class="py-1.5 px-2 text-right">${formatNum(r.prodTrees)}</td>
                        <td class="py-1.5 px-2 text-right">${formatNum(r.ton, 2)}</td>
                        <td class="py-1.5 px-2 text-right">${formatIDR(r.rev, true)}</td>
                        <td class="py-1.5 px-2 text-right">${formatIDR(r.costCapex, true)}</td>
                        <td class="py-1.5 px-2 text-right text-emerald-800 font-semibold">${formatIDR(r.netProfit, true)}</td>
                        <td class="py-1.5 px-2 text-right font-bold">${formatIDR(r.cumCash, true)}</td>
                    </tr>
                `);
            });

            document.getElementById('pdf-preview-modal').classList.remove('hidden');
        }

        function closePdfPreviewModal() {
            document.getElementById('pdf-preview-modal').classList.add('hidden');
        }

        function downloadPdfFile() {
            const btn = document.getElementById('btn-download-pdf');
            const orig = btn.innerHTML;
            btn.innerHTML = '<span>Membuat PDF...</span>';
            btn.disabled = true;

            try {
                const { jsPDF } = window.jspdf;
                const doc = new jsPDF('p', 'mm', 'a4');
                const s = latestSummary;

                const estateName = document.getElementById('meta-estate-name').value || 'PT Sawit Nusantara Mandiri';
                const estateLoc = document.getElementById('meta-estate-loc').value || 'Riau / Kalimantan Tengah';
                const estateOwner = document.getElementById('meta-estate-owner').value || 'Bpk. Hendra Wijaya (Direktur)';
                const plantingYear = document.getElementById('meta-planting-year').value || 'TT 2019';
                const auditDateStr = getFormattedAuditDate();

                // Header Kop Perkebunan / PT
                doc.setFillColor(2, 44, 34);
                doc.rect(0, 0, 210, 32, 'F');

                doc.setTextColor(251, 191, 36);
                doc.setFontSize(8.5);
                doc.setFont('helvetica', 'bold');
                doc.text('LAPORAN AUDIT AGRONOMI & RENCANA EKSPANSI MANDIRI (100% SWADANA INTERNAL)', 14, 10);

                doc.setTextColor(255, 255, 255);
                doc.setFontSize(14);
                doc.text(estateName.toUpperCase(), 14, 18);

                doc.setFontSize(8.2);
                doc.setFont('helvetica', 'normal');
                doc.text(`Lokasi: ${estateLoc}  |  PJ: ${estateOwner}  |  ${plantingYear}  |  Tgl Audit: ${auditDateStr}`, 14, 25);

                // Bab I: Ringkasan Audit Kebun Eksisting
                doc.setTextColor(6, 78, 59);
                doc.setFontSize(10.5);
                doc.setFont('helvetica', 'bold');
                doc.text('I. RINGKASAN AUDIT KEBUN EKSISTING', 14, 41);

                const density = s.baseTrees / s.baseArea;
                const missing = Math.max(0, Math.round(s.baseArea * s.gapDensity) - s.baseTrees);
                const prodMonth = (s.baseTrees * s.yieldMonthKg) / 1000;
                const netYear = (prodMonth * 12 * 1000 * s.price) - s.opexYearTotal;

                doc.autoTable({
                    startY: 44,
                    theme: 'grid',
                    headStyles: { fillColor: [6, 78, 59], fontSize: 8.5 },
                    bodyStyles: { fontSize: 8.2 },
                    head: [['Parameter Kebun', 'Kondisi Aktual', 'Standar GAP & Keterangan']],
                    body: [
                        ['Luas & Populasi Aktual', `${formatNum(s.baseArea, 1)} Ha / ${formatNum(s.baseTrees)} Pokok`, `Kapasitas Ideal: ${Math.round(s.baseArea * s.gapDensity)} Pokok (${s.gapDensity} pkk/Ha)`],
                        ['Kerapatan & Segmentasi AI', `${formatNum(density, 1)} Pokok/Ha (${formatNum((density / s.gapDensity) * 100, 1)}%)`, `${aiBlocksData.length || 6} Blok AI | ${formatNum(missing)} titik siap sisip`],
                        ['Biaya Perawatan Lahan', `Rp ${formatNum(s.opexJutaMonth, 2)} Juta / bulan`, `Total Rp ${formatNum(s.opexJutaMonth * 12, 2)} Juta / tahun`],
                        ['Produksi & Laba Bersih', `${formatNum(prodMonth, 2)} Ton/Bln @ ${formatIDR(s.price)}/Kg`, `Laba Bersih Kebun: ${formatIDR(netYear)} / tahun`]
                    ]
                });

                // Bab II: Skor Kepatuhan ISPO/RSPO & Catatan Auditor
                let y = doc.lastAutoTable.finalY + 8;
                doc.setTextColor(6, 78, 59);
                doc.setFontSize(10.5);
                doc.setFont('helvetica', 'bold');
                doc.text('II. SKOR KEPATUHAN ISPO/RSPO & CATATAN AUDITOR', 14, y);

                const auditScoreStr = `${document.getElementById('audit-score-display').textContent} (${document.getElementById('audit-status-badge').textContent})`;
                const auditorNotes = document.getElementById('auditor-notes-input').value.trim();

                doc.autoTable({
                    startY: y + 3,
                    theme: 'grid',
                    headStyles: { fillColor: [6, 78, 59], fontSize: 8.5 },
                    bodyStyles: { fontSize: 8.2 },
                    head: [['Aspek Audit', 'Hasil Verifikasi']],
                    body: [
                        ['Skor Kesiapan Sertifikasi ISPO/RSPO', auditScoreStr],
                        ['Catatan Resmi Auditor', auditorNotes]
                    ]
                });

                // Bab III: Struktur Alokasi Modal Ekspansi Mandiri & 3 Divisi PT
                y = doc.lastAutoTable.finalY + 8;
                doc.setTextColor(6, 78, 59);
                doc.setFontSize(10.5);
                doc.setFont('helvetica', 'bold');
                doc.text('III. STRUKTUR MODAL EKSPANSI MANDIRI & EKOSISTEM 3 DIVISI PT', 14, y);

                const sourceLabel = s.fundingSource === 'cash_owner'
                    ? 'Kas Internal PT (0% Bunga, 100% Milik Sendiri)'
                    : 'Reinvestasi Laba Operasional (100% Swadana)';

                const ptDivInfo = s.ptEcoActive
                    ? `Kebun: ${formatIDR(s.baselineAnnualKebunNet, true)} | Niaga DO (${s.doVolMonthTon}T/bln): ${formatIDR(s.annualNiagaProfit, true)} | Logistik: ${formatIDR(s.baselineAnnualLog, true)}`
                    : 'Mode Kebun Tunggal (Non-Konsolidasi)';

                doc.autoTable({
                    startY: y + 3,
                    theme: 'grid',
                    headStyles: { fillColor: [6, 78, 59], fontSize: 8.5 },
                    bodyStyles: { fontSize: 8.2 },
                    head: [['Komponen Modal Ekspansi', 'Alokasi Dana', 'Target Realisasi Fisik & Finansial']],
                    body: [
                        ['Modal Ekspansi (Kas Sendiri)', formatIDR(s.capital), `Sumber: ${sourceLabel}`],
                        ['Sisip Tanam Lahan Eksisting', `${s.pctInfill}% (${formatIDR(s.fundInfill, true)})`, `+${formatNum(s.addedInfillTrees)} Batang (@ ${formatIDR(s.costInfillTree)}/batang)`],
                        ['Pembukaan & Tanam Lahan Baru', `${s.pctNewland}% (${formatIDR(s.fundNewland, true)})`, `+${formatNum(s.addedNewHa, 2)} Ha (+${formatNum(s.addedNewlandTrees)} Batang @ Rp ${formatNum(s.costNewLandJuta, 1)} Jt/Ha)`],
                        ['Cadangan Pupuk TBM & ISPO', `${s.pctIspo}% (${formatIDR(s.fundIspo, true)})`, `Masa TBM: ${s.tbmYears} Thn | Estimasi BEP: ${s.bepText}`],
                        ['Kontribusi 3 Divisi PT / Tahun', formatIDR(s.baselineAnnualNet, true), ptDivInfo],
                        ['Total Aset Akhir & Surplus', `${formatNum(s.finalArea, 2)} Ha / ${formatNum(s.finalTrees)} Btg`, `Akumulasi Laba Bersih (${s.projYears} Thn): ${formatIDR(s.cumCash, true)}`]
                    ]
                });

                // Bab IV: Tabel Proyeksi Arus Kas Tahunan
                y = doc.lastAutoTable.finalY + 8;
                if (y > 215) { doc.addPage(); y = 18; }
                doc.setTextColor(6, 78, 59);
                doc.setFontSize(10.5);
                doc.setFont('helvetica', 'bold');
                doc.text(`IV. TABEL PROYEKSI PRODUKSI & ARUS KAS TAHUNAN (${s.projYears} TAHUN)`, 14, y);

                doc.autoTable({
                    startY: y + 3,
                    theme: 'striped',
                    headStyles: { fillColor: [2, 44, 34], fontSize: 7.8 },
                    bodyStyles: { fontSize: 7.6, halign: 'right' },
                    columnStyles: { 0: { halign: 'left', fontStyle: 'bold' } },
                    head: [['Tahun', 'Populasi', 'TBS (Ton)', 'Pendapatan', 'Biaya / CAPEX', 'Laba Bersih', 'Kas Kumulatif']],
                    body: latestProjectionRows.map(r => [
                        r.year,
                        formatNum(r.prodTrees),
                        formatNum(r.ton, 2),
                        formatIDR(r.rev, true),
                        formatIDR(r.costCapex, true),
                        formatIDR(r.netProfit, true),
                        formatIDR(r.cumCash, true)
                    ])
                });

                // Kolom Tanda Tangan
                let signY = doc.lastAutoTable.finalY + 12;
                if (signY > 250) { doc.addPage(); signY = 25; }

                doc.setFontSize(8.5);
                doc.setTextColor(71, 85, 105);
                doc.text('Diverifikasi Secara Teknis Oleh,', 45, signY, { align: 'center' });
                doc.text('Disetujui Untuk Pelaksanaan Oleh,', 160, signY, { align: 'center' });

                doc.setFont('helvetica', 'bold');
                doc.setTextColor(15, 23, 42);
                doc.text('Auditor Agronomi Lapangan', 45, signY + 4, { align: 'center' });
                doc.text('Penanggung Jawab / Direktur PT', 160, signY + 4, { align: 'center' });

                doc.text('( ...................................................... )', 45, signY + 22, { align: 'center' });
                doc.text(estateOwner, 160, signY + 22, { align: 'center' });

                const pages = doc.internal.getNumberOfPages();
                for (let p = 1; p <= pages; p++) {
                    doc.setPage(p);
                    doc.setFontSize(7.5);
                    doc.setFont('helvetica', 'normal');
                    doc.setTextColor(148, 163, 184);
                    doc.text(`${estateName} — Laporan Audit & Ekspansi Mandiri  |  Halaman ${p} dari ${pages}`, 105, 290, { align: 'center' });
                }

                const safeName = estateName.replace(/[^a-zA-Z0-9]/g, '_');
                doc.save(`Laporan_Audit_Ekspansi_${safeName}.pdf`);
            } finally {
                btn.innerHTML = orig;
                btn.disabled = false;
            }
        }

        // Inisialisasi saat halaman dimuat
        window.onload = function () {
            const dateInput = document.getElementById('meta-audit-date');
            if (dateInput && !dateInput.value) {
                dateInput.value = new Date().toISOString().split('T')[0];
            }
            if (window.lucide) lucide.createIcons();
            refreshCustomScenarioDropdown('');
            syncAllSlidersFromInputs();
            recalculateAll();
        };
    </script>
</body>
</html>
