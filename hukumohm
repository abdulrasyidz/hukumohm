<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Petualangan Menelusuri Hukum OHM - IPA MTs</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Nunito & Quicksand -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Quicksand:wght@600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome untuk Ikon Edukasi -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Tone.js untuk Efek Suara Edukatif Sintetis -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Nunito', 'sans-serif'],
                        display: ['Quicksand', 'sans-serif'],
                    },
                    colors: {
                        skyPastel: {
                            50: '#F0F9FF',
                            100: '#E0F2FE',
                            300: '#7DD3FC',
                            500: '#0EA5E9',
                            600: '#0284C7',
                            800: '#075985',
                        },
                        lemonPastel: {
                            100: '#FEF9C3',
                            300: '#FDE047',
                            500: '#EAB308',
                            700: '#A16207',
                        },
                        mintPastel: {
                            100: '#DCFCE7',
                            300: '#86EFAC',
                            500: '#22C55E',
                            600: '#16A34A',
                            800: '#166534',
                        }
                    },
                    animation: {
                        'bounce-slow': 'bounce 3s infinite',
                        'pulse-fast': 'pulse 1.2s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background: linear-gradient(135deg, #E0F2FE 0%, #FEF9C3 50%, #DCFCE7 100%);
            min-height: 100vh;
            color: #1E293B;
            overflow-x: hidden;
        }

        /* Custom Range Slider Ceria */
        input[type=range] {
            -webkit-appearance: none;
            width: 100%;
            background: transparent;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 26px;
            width: 26px;
            border-radius: 50%;
            background: #0284C7;
            border: 4px solid #FFFFFF;
            box-shadow: 0 4px 6px rgba(0,0,0,0.2);
            cursor: pointer;
            margin-top: -9px;
            transition: transform 0.15s ease;
        }
        input[type=range]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
        }
        input[type=range].slider-yellow::-webkit-slider-thumb {
            background: #EAB308;
        }
        input[type=range].slider-green::-webkit-slider-thumb {
            background: #16A34A;
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 10px;
            cursor: pointer;
            background: #CBD5E1;
            border-radius: 999px;
        }

        /* Kartu 3D Gaya Anak/Gamified */
        .kid-card {
            background: rgba(255, 255, 255, 0.94);
            backdrop-filter: blur(8px);
            border: 3px solid #BAE6FD;
            border-radius: 1.5rem;
            box-shadow: 0 10px 25px -5px rgba(2, 132, 199, 0.12), 0 6px 0px #7DD3FC;
            transition: all 0.25s ease;
        }

        .kid-btn {
            transition: all 0.15s ease;
            box-shadow: 0 4px 0px rgba(0, 0, 0, 0.15);
        }
        .kid-btn:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0px rgba(0, 0, 0, 0.15);
        }

        /* Animasi Tab */
        .tab-panel {
            animation: fadeSlideUp 0.35s ease-out;
        }
        @keyframes fadeSlideUp {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Kanvas Responsif */
        #circuitCanvas {
            width: 100%;
            height: 360px;
            border-radius: 1.25rem;
            background: radial-gradient(circle at center, #0F172A 0%, #1E293B 100%);
            box-shadow: inset 0 4px 15px rgba(0,0,0,0.5);
        }
        @media (min-width: 768px) {
            #circuitCanvas {
                height: 410px;
            }
        }
    </style>
</head>
<body class="antialiased pb-12">

    <!-- HEADER UTAMA -->
    <header class="bg-white/90 backdrop-blur-md border-b-4 border-skyPastel-300 sticky top-0 z-40 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- Logo & Judul -->
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-lemonPastel-300 to-lemonPastel-500 flex items-center justify-center text-skyPastel-800 text-2xl font-black shadow-md border-2 border-white transform -rotate-3">
                    <i class="fa-solid fa-bolt"></i>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <span class="bg-skyPastel-100 text-skyPastel-800 text-xs font-extrabold px-2.5 py-0.5 rounded-full border border-skyPastel-300">IPA MTs • Kelas 9</span>
                        <span class="bg-mintPastel-100 text-mintPastel-800 text-xs font-extrabold px-2.5 py-0.5 rounded-full border border-mintPastel-300">Listrik Dinamis</span>
                    </div>
                    <h1 class="font-display font-extrabold text-xl sm:text-2xl text-skyPastel-800 tracking-tight">
                        Petualangan Menelusuri Hukum OHM
                    </h1>
                </div>
            </div>

            <!-- Panel Skor & Bintang Petualang + Tombol Suara -->
            <div class="flex items-center gap-2 sm:gap-3">
                <button id="soundToggleBtn" onclick="toggleSound()" class="p-2.5 rounded-xl bg-skyPastel-100 hover:bg-skyPastel-200 text-skyPastel-800 border-2 border-skyPastel-300 transition" title="Suara Efek">
                    <i id="soundIcon" class="fa-solid fa-volume-high text-base"></i>
                </button>
                <div class="flex items-center gap-2 bg-lemonPastel-100 border-2 border-lemonPastel-500 px-3.5 py-1.5 rounded-2xl shadow-sm">
                    <i class="fa-solid fa-star text-lemonPastel-500 text-lg animate-pulse"></i>
                    <div>
                        <p class="text-[10px] uppercase font-bold text-lemonPastel-700 leading-none">Bintang Petualang</p>
                        <p class="font-display font-extrabold text-base text-slate-800 leading-tight"><span id="totalStarsDisplay">0</span> / 15 Bintang</p>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- NAVIGASI 3 POS PETUALANGAN -->
    <nav class="max-w-6xl mx-auto px-4 pt-5 pb-2">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <!-- Tab Pos 1 -->
            <button onclick="switchTab('pos1')" id="tab-pos1" class="tab-btn active-tab kid-btn flex items-center gap-3 p-3.5 rounded-2xl bg-skyPastel-500 text-white border-2 border-skyPastel-600 text-left">
                <div class="w-11 h-11 rounded-xl bg-white/25 flex items-center justify-center text-xl shrink-0">
                    <i class="fa-solid fa-atom"></i>
                </div>
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-wider opacity-90 block">Pos 1 • Laboratorium</span>
                    <span class="font-display font-bold text-base sm:text-lg leading-tight block">Muatan & Aliran Arus</span>
                </div>
            </button>

            <!-- Tab Pos 2 -->
            <button onclick="switchTab('pos2')" id="tab-pos2" class="tab-btn kid-btn flex items-center gap-3 p-3.5 rounded-2xl bg-white text-slate-700 hover:bg-lemonPastel-100 border-2 border-skyPastel-300 text-left">
                <div class="w-11 h-11 rounded-xl bg-lemonPastel-300 text-lemonPastel-700 flex items-center justify-center text-xl shrink-0">
                    <i class="fa-solid fa-calculator"></i>
                </div>
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-wider text-lemonPastel-700 block">Pos 2 • Tutor Langkah</span>
                    <span class="font-display font-bold text-base sm:text-lg leading-tight block">Kalkulator Pintar Ohm</span>
                </div>
            </button>

            <!-- Tab Pos 3 -->
            <button onclick="switchTab('pos3')" id="tab-pos3" class="tab-btn kid-btn flex items-center gap-3 p-3.5 rounded-2xl bg-white text-slate-700 hover:bg-mintPastel-100 border-2 border-skyPastel-300 text-left">
                <div class="w-11 h-11 rounded-xl bg-mintPastel-300 text-mintPastel-800 flex items-center justify-center text-xl shrink-0">
                    <i class="fa-solid fa-map-location-dot"></i>
                </div>
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-wider text-mintPastel-800 block">Pos 3 • Tantangan</span>
                    <span class="font-display font-bold text-base sm:text-lg leading-tight block">Misi Petualangan Ohm</span>
                </div>
            </button>
        </div>
    </nav>

    <!-- KONTEN UTAMA -->
    <main class="max-w-6xl mx-auto px-4 mt-4">

        <!-- ========================================================= -->
        <!-- POS 1: EKSPLORASI MUATAN & ALIRAN ARUS                    -->
        <!-- ========================================================= -->
        <section id="panel-pos1" class="tab-panel space-y-5">
            <!-- Banner Pengantar Pos 1 -->
            <div class="kid-card p-4 sm:p-5 bg-gradient-to-r from-skyPastel-100 to-white flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
                <div class="flex items-start gap-3.5">
                    <div class="w-12 h-12 rounded-2xl bg-skyPastel-500 text-white flex items-center justify-center text-2xl shrink-0 mt-1">
                        <i class="fa-solid fa-flask-vial"></i>
                    </div>
                    <div>
                        <h2 class="font-display font-extrabold text-xl text-skyPastel-800">Laboratorium Simulasi Rangkaian Tertutup</h2>
                        <p class="text-sm text-slate-600 mt-0.5">
                            Amati bagaimana <b>Tegangan (V)</b> mendorong muatan listrik melewati <b>Hambatan (R)</b> sehingga menghasilkan <b>Kuat Arus (I)</b>!
                        </p>
                    </div>
                </div>
                <!-- Toggle Mode Aliran Muatan -->
                <div class="bg-white p-1.5 rounded-2xl border-2 border-skyPastel-300 flex items-center gap-1 self-stretch md:self-auto shrink-0 shadow-sm">
                    <button id="btnModeElectron" onclick="setFlowMode('electron')" class="flex-1 md:flex-initial px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-skyPastel-600 text-white transition flex items-center justify-center gap-1.5">
                        <span class="w-3 h-3 rounded-full bg-cyan-300 inline-block"></span> Aliran Elektron (-)
                    </button>
                    <button id="btnModeConventional" onclick="setFlowMode('conventional')" class="flex-1 md:flex-initial px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:bg-slate-100 transition flex items-center justify-center gap-1.5">
                        <span class="w-3 h-3 rounded-full bg-rose-500 inline-block"></span> Arus Konvensional (+)
                    </button>
                </div>
            </div>

            <!-- Grid Utama: Kanvas Simulasi + Panel Kontrol -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Kolom Kiri (7 Kolom): Kanvas Simulasi & Alat Ukur Digital -->
                <div class="lg:col-span-7 space-y-4">
                    <div class="kid-card p-3 sm:p-4 relative">
                        <!-- Bar Status Atas Kanvas -->
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                            <div class="flex items-center gap-2">
                                <span id="circuitStatusBadge" class="px-3 py-1 rounded-full text-xs font-extrabold bg-mintPastel-100 text-mintPastel-800 border border-mintPastel-300 flex items-center gap-1.5">
                                    <span class="w-2.5 h-2.5 rounded-full bg-mintPastel-600 animate-ping"></span> Rangkaian Tertutup (Mengalir)
                                </span>
                            </div>
                            <button id="repairBulbBtn" onclick="repairBulb()" class="hidden px-3 py-1 rounded-full text-xs font-extrabold bg-rose-500 hover:bg-rose-600 text-white shadow animate-bounce">
                                <i class="fa-solid fa-wrench mr-1"></i> Ganti Lampu Baru!
                            </button>
                        </div>

                        <!-- Kanvas HTML5 -->
                        <canvas id="circuitCanvas"></canvas>

                        <!-- Alat Ukur Digital Real-Time (Amperemeter, Voltmeter, Muatan Q) -->
                        <div class="grid grid-cols-3 gap-2.5 mt-3">
                            <!-- Voltmeter -->
                            <div class="bg-lemonPastel-100 border-2 border-lemonPastel-300 rounded-2xl p-2.5 text-center">
                                <span class="text-[11px] font-extrabold uppercase text-lemonPastel-700 block">Voltmeter (V)</span>
                                <span id="readoutVolt" class="font-display font-black text-xl sm:text-2xl text-slate-800">9.0 V</span>
                                <span class="text-[10px] text-slate-500 block">Beda Potensial</span>
                            </div>
                            <!-- Amperemeter -->
                            <div class="bg-skyPastel-100 border-2 border-skyPastel-300 rounded-2xl p-2.5 text-center">
                                <span class="text-[11px] font-extrabold uppercase text-skyPastel-800 block">Amperemeter (I)</span>
                                <span id="readoutAmp" class="font-display font-black text-xl sm:text-2xl text-skyPastel-800">1.50 A</span>
                                <span class="text-[10px] text-slate-500 block">Kuat Arus (I = V/R)</span>
                            </div>
                            <!-- Muatan per 10 Detik -->
                            <div class="bg-mintPastel-100 border-2 border-mintPastel-300 rounded-2xl p-2.5 text-center">
                                <span class="text-[11px] font-extrabold uppercase text-mintPastel-800 block">Muatan (Q = I×t)</span>
                                <span id="readoutCharge" class="font-display font-black text-xl sm:text-2xl text-mintPastel-800">0.0 C</span>
                                <span class="text-[10px] text-slate-500 block">Coulomb mengalir</span>
                            </div>
                        </div>
                    </div>

                    <!-- Kotak Konsep Muatan Listrik & Arah Arus -->
                    <div id="flowInfoBox" class="kid-card p-4 bg-skyPastel-50 border-skyPastel-300">
                        <div class="flex items-start gap-3">
                            <div class="w-10 h-10 rounded-xl bg-cyan-500 text-white flex items-center justify-center text-lg shrink-0 mt-0.5">
                                <i class="fa-solid fa-circle-info"></i>
                            </div>
                            <div>
                                <h3 id="flowInfoTitle" class="font-display font-extrabold text-base text-skyPastel-800">Mode Aliran Elektron (Muatan Negatif)</h3>
                                <p id="flowInfoDesc" class="text-sm text-slate-700 mt-1 leading-relaxed">
                                    Secara fisik di dalam kabel logam, partikel yang benar-benar bergerak adalah <b>elektron bermuatan negatif (e⁻)</b>. Elektron ditolak oleh kutub negatif (–) baterai dan ditarik menuju kutub positif (+). Semakin besar arus (I), semakin banyak muatan (Q = I × t) yang lewat setiap detik!
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Kolom Kanan (5 Kolom): Kontrol Interaktif & Analogi Kehidupan Nyata -->
                <div class="lg:col-span-5 space-y-4">
                    <!-- Panel Kontrol Variabel -->
                    <div class="kid-card p-5 space-y-5">
                        <h3 class="font-display font-extrabold text-lg text-slate-800 flex items-center gap-2 border-b-2 border-slate-100 pb-2">
                            <i class="fa-solid fa-sliders text-skyPastel-600"></i> Panel Kendali Rangkaian
                        </h3>

                        <!-- Tombol Saklar ON / OFF -->
                        <div class="flex items-center justify-between bg-slate-50 p-3.5 rounded-2xl border-2 border-slate-200">
                            <div>
                                <span class="font-extrabold text-sm text-slate-800 block">Saklar Rangkaian</span>
                                <span id="switchHintText" class="text-xs text-mintPastel-800 font-semibold">Tertutup: Arus listrik dapat mengalir</span>
                            </div>
                            <button id="switchToggleBtn" onclick="toggleCircuitSwitch()" class="kid-btn px-5 py-2.5 rounded-xl font-extrabold text-sm bg-mintPastel-500 text-white flex items-center gap-2">
                                <i class="fa-solid fa-power-off"></i> <span id="switchBtnLabel">ON (Tutup)</span>
                            </button>
                        </div>

                        <!-- Slider 1: Tegangan Baterai (V) -->
                        <div class="bg-lemonPastel-100/60 p-4 rounded-2xl border-2 border-lemonPastel-300">
                            <div class="flex justify-between items-center mb-2">
                                <label for="voltSlider" class="font-extrabold text-sm text-slate-800 flex items-center gap-1.5">
                                    <i class="fa-solid fa-car-battery text-lemonPastel-700"></i> Tegangan Baterai (V)
                                </label>
                                <span id="voltValueBadge" class="px-3 py-1 rounded-xl bg-lemonPastel-500 text-white font-black text-sm">9 Volt</span>
                            </div>
                            <input type="range" id="voltSlider" class="slider-yellow" min="1" max="24" step="1" value="9" oninput="updateSimulationParams()">
                            <div class="flex justify-between text-[11px] font-bold text-slate-500 mt-1">
                                <span>1 V (Lemah)</span>
                                <span>12 V (Sedang)</span>
                                <span>24 V (Sangat Kuat)</span>
                            </div>
                        </div>

                        <!-- Slider 2: Hambatan Resistor (R) -->
                        <div class="bg-mintPastel-100/60 p-4 rounded-2xl border-2 border-mintPastel-300">
                            <div class="flex justify-between items-center mb-2">
                                <label for="ohmSlider" class="font-extrabold text-sm text-slate-800 flex items-center gap-1.5">
                                    <i class="fa-solid fa-wave-square text-mintPastel-800"></i> Hambatan Resistor (R)
                                </label>
                                <span id="ohmValueBadge" class="px-3 py-1 rounded-xl bg-mintPastel-600 text-white font-black text-sm">6 Ohm (Ω)</span>
                            </div>
                            <input type="range" id="ohmSlider" class="slider-green" min="1" max="20" step="1" value="6" oninput="updateSimulationParams()">
                            <div class="flex justify-between text-[11px] font-bold text-slate-500 mt-1">
                                <span>1 Ω (Jalan Mulus)</span>
                                <span>10 Ω (Sedang)</span>
                                <span>20 Ω (Banyak Batu)</span>
                            </div>
                        </div>

                        <!-- Peringatan Arus Berlebih -->
                        <div class="bg-amber-50 border border-amber-300 rounded-xl p-2.5 text-xs text-amber-900 flex items-center gap-2">
                            <i class="fa-solid fa-triangle-exclamation text-amber-500 text-base"></i>
                            <span><b>Tips Lab:</b> Jika arus melebihi <b>4.5 Ampere</b>, filamen lampu akan kepanasan dan putus!</span>
                        </div>
                    </div>

                    <!-- Kartu Analogi IPA Sederhana -->
                    <div class="kid-card p-4 bg-gradient-to-br from-lemonPastel-100 to-mintPastel-100 border-lemonPastel-300">
                        <h4 class="font-display font-extrabold text-base text-slate-800 mb-2 flex items-center gap-2">
                            <i class="fa-solid fa-lightbulb text-lemonPastel-700"></i> Analogi Mudah Hukum Ohm
                        </h4>
                        <div class="space-y-2 text-xs sm:text-sm text-slate-700">
                            <div class="bg-white/80 p-2.5 rounded-xl flex items-center justify-between">
                                <span><b>Tegangan (V)</b> = Pompa / Dorongan</span>
                                <span id="analogyVolt" class="font-bold text-lemonPastel-700">Dorongan Sedang</span>
                            </div>
                            <div class="bg-white/80 p-2.5 rounded-xl flex items-center justify-between">
                                <span><b>Hambatan (R)</b> = Batu Penghalang</span>
                                <span id="analogyOhm" class="font-bold text-mintPastel-800">Batu Sedang</span>
                            </div>
                            <div class="bg-white/80 p-2.5 rounded-xl flex items-center justify-between">
                                <span><b>Kuat Arus (I)</b> = Deras Aliran Air</span>
                                <span id="analogyAmp" class="font-bold text-skyPastel-800">Aliran Normal</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- POS 2: KALKULATOR PINTAR HUKUM OHM (STEP-BY-STEP TUTOR)   -->
        <!-- ========================================================= -->
        <section id="panel-pos2" class="tab-panel hidden space-y-5">
            <!-- Header Pos 2 & Switch Mode Belajar vs Mode Latihan Mandiri -->
            <div class="kid-card p-4 sm:p-5 bg-gradient-to-r from-lemonPastel-100 to-white flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
                <div class="flex items-start gap-3.5">
                    <div class="w-12 h-12 rounded-2xl bg-lemonPastel-500 text-white flex items-center justify-center text-2xl shrink-0 mt-1">
                        <i class="fa-solid fa-graduation-cap"></i>
                    </div>
                    <div>
                        <h2 class="font-display font-extrabold text-xl text-slate-800">Kalkulator Pintar Hukum Ohm (Tutor Bertahap)</h2>
                        <p class="text-sm text-slate-600 mt-0.5">
                            Belajar menyusun langkah <b>Diketahui → Ditanya → Rumus → Substitusi → Hasil</b> agar mahir mengerjakan soal ujian IPA!
                        </p>
                    </div>
                </div>

                <!-- Toggle Mode Tutor vs Mode Latihan Mandiri -->
                <div class="bg-white p-1.5 rounded-2xl border-2 border-lemonPastel-500 flex items-center gap-1 self-stretch md:self-auto shrink-0 shadow-sm">
                    <button id="calcModeTutorBtn" onclick="setCalcMode('tutor')" class="flex-1 md:flex-initial px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-lemonPastel-500 text-white transition">
                        <i class="fa-solid fa-chalkboard-user mr-1"></i> Mode Bimbingan
                    </button>
                    <button id="calcModePracticeBtn" onclick="setCalcMode('practice')" class="flex-1 md:flex-initial px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:bg-lemonPastel-100 transition">
                        <i class="fa-solid fa-pen-to-square mr-1"></i> Latihan Mandiri
                    </button>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Kolom Kiri (5 Kolom): Segitiga Ajaib Hukum Ohm & Input Soal -->
                <div class="lg:col-span-5 space-y-4">
                    <!-- Segitiga Ajaib Hukum Ohm Interaktif -->
                    <div class="kid-card p-5 text-center bg-white">
                        <h3 class="font-display font-extrabold text-lg text-skyPastel-800 mb-1">Segitiga Ajaib Hukum Ohm</h3>
                        <p class="text-xs text-slate-500 mb-3">Klik huruf yang ingin kamu cari untuk menutupnya!</p>

                        <!-- Visual Segitiga SVG Interaktif -->
                        <div class="max-w-[260px] mx-auto select-none">
                            <svg viewBox="0 0 260 220" class="w-full h-auto drop-shadow-md">
                                <!-- Segitiga Atas (V) -->
                                <g onclick="selectTargetVariable('V')" class="cursor-pointer transition-transform hover:scale-[1.02]">
                                    <polygon id="tri-V" points="130,12 68,112 192,112" fill="#FDE047" stroke="#0284C7" stroke-width="4" stroke-linejoin="round"/>
                                    <text x="130" y="76" text-anchor="middle" font-family="Nunito" font-weight="900" font-size="34" fill="#1E293B">V</text>
                                    <text x="130" y="98" text-anchor="middle" font-family="Nunito" font-weight="700" font-size="11" fill="#475569">Tegangan (Volt)</text>
                                </g>
                                <!-- Segitiga Kiri Bawah (I) -->
                                <g onclick="selectTargetVariable('I')" class="cursor-pointer transition-transform hover:scale-[1.02]">
                                    <polygon id="tri-I" points="68,112 12,205 130,205 130,112" fill="#7DD3FC" stroke="#0284C7" stroke-width="4" stroke-linejoin="round"/>
                                    <text x="76" y="168" text-anchor="middle" font-family="Nunito" font-weight="900" font-size="34" fill="#1E293B">I</text>
                                    <text x="76" y="190" text-anchor="middle" font-family="Nunito" font-weight="700" font-size="11" fill="#075985">Arus (Ampere)</text>
                                </g>
                                <!-- Segitiga Kanan Bawah (R) -->
                                <g onclick="selectTargetVariable('R')" class="cursor-pointer transition-transform hover:scale-[1.02]">
                                    <polygon id="tri-R" points="130,112 130,205 248,205 192,112" fill="#86EFAC" stroke="#0284C7" stroke-width="4" stroke-linejoin="round"/>
                                    <text x="184" y="168" text-anchor="middle" font-family="Nunito" font-weight="900" font-size="34" fill="#1E293B">R</text>
                                    <text x="184" y="190" text-anchor="middle" font-family="Nunito" font-weight="700" font-size="11" fill="#166534">Hambatan (Ω)</text>
                                </g>
                                <!-- Simbol Pembagi & Kali -->
                                <circle cx="130" cy="112" r="13" fill="#0284C7"/>
                                <text x="130" y="117" text-anchor="middle" font-family="Nunito" font-weight="900" font-size="16" fill="#FFFFFF">÷</text>
                                <circle cx="130" cy="162" r="13" fill="#0284C7"/>
                                <text x="130" y="167" text-anchor="middle" font-family="Nunito" font-weight="900" font-size="16" fill="#FFFFFF">×</text>
                            </svg>
                        </div>

                        <!-- Petunjuk Segitiga -->
                        <div id="triangleHintBox" class="mt-3 bg-skyPastel-50 border border-skyPastel-300 rounded-xl p-2.5 text-xs font-bold text-skyPastel-800">
                            Target ditutup: <span class="underline">Kuat Arus (I)</span> → Tersisa V di atas dan R di bawah, maka <b>I = V ÷ R</b>
                        </div>
                    </div>

                    <!-- Form Input Nilai Diketahui -->
                    <div class="kid-card p-5 space-y-4">
                        <div>
                            <label class="block text-xs font-extrabold uppercase text-slate-500 mb-2">1. Pilih Besaran yang Dicari:</label>
                            <div class="grid grid-cols-3 gap-2">
                                <button onclick="selectTargetVariable('V')" id="btnTargetV" class="py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm border-2 border-slate-200 bg-slate-50 text-slate-700 transition">
                                    Cari V (Volt)
                                </button>
                                <button onclick="selectTargetVariable('I')" id="btnTargetI" class="py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm border-2 border-skyPastel-600 bg-skyPastel-500 text-white transition">
                                    Cari I (Ampere)
                                </button>
                                <button onclick="selectTargetVariable('R')" id="btnTargetR" class="py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm border-2 border-slate-200 bg-slate-50 text-slate-700 transition">
                                    Cari R (Ohm)
                                </button>
                            </div>
                        </div>

                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <label class="block text-xs font-extrabold uppercase text-slate-500">2. Masukkan 2 Nilai Diketahui:</label>
                                <button onclick="generateRandomProblem()" class="text-xs font-extrabold text-skyPastel-600 hover:underline flex items-center gap-1">
                                    <i class="fa-solid fa-dice"></i> Soal Acak
                                </button>
                            </div>

                            <div class="space-y-3">
                                <div>
                                    <label id="labelInput1" class="block text-sm font-bold text-slate-700 mb-1">Tegangan Listrik (V) dalam Volt:</label>
                                    <input type="number" id="calcInput1" step="any" min="0.1" value="12" oninput="resetStepsDisplay()" class="w-full px-4 py-2.5 rounded-xl border-2 border-skyPastel-300 focus:border-skyPastel-600 focus:outline-none font-bold text-slate-800 bg-skyPastel-50/50">
                                </div>
                                <div>
                                    <label id="labelInput2" class="block text-sm font-bold text-slate-700 mb-1">Hambatan Listrik (R) dalam Ohm (Ω):</label>
                                    <input type="number" id="calcInput2" step="any" min="0.1" value="4" oninput="resetStepsDisplay()" class="w-full px-4 py-2.5 rounded-xl border-2 border-skyPastel-300 focus:border-skyPastel-600 focus:outline-none font-bold text-slate-800 bg-skyPastel-50/50">
                                </div>
                            </div>
                        </div>

                        <button onclick="startStepByStepProcess()" class="kid-btn w-full py-3 rounded-2xl bg-mintPastel-600 hover:bg-mintPastel-700 text-white font-display font-extrabold text-base flex items-center justify-center gap-2">
                            <i class="fa-solid fa-wand-magic-sparkles"></i> Mulai Proses Langkah Demi Langkah!
                        </button>
                    </div>
                </div>

                <!-- Kolom Kanan (7 Kolom): Papan Tulis Proses Bertahap / Latihan Mandiri -->
                <div class="lg:col-span-7">
                    <div class="kid-card p-5 sm:p-6 min-h-[480px] flex flex-col justify-between bg-white">
                        <div>
                            <div class="flex items-center justify-between border-b-2 border-slate-100 pb-3 mb-4">
                                <h3 id="boardTitle" class="font-display font-extrabold text-lg text-slate-800 flex items-center gap-2">
                                    <i class="fa-solid fa-stairs text-mintPastel-600"></i> Papan Langkah Penyelesaian
                                </h3>
                                <span id="stepProgressBadge" class="px-3 py-1 rounded-full text-xs font-extrabold bg-lemonPastel-100 text-lemonPastel-700 border border-lemonPastel-300">
                                    Siap Mulai
                                </span>
                            </div>

                            <!-- Pesan Error Validasi Ramah -->
                            <div id="calcValidationMsg" class="hidden mb-4 p-3 rounded-xl bg-rose-100 border border-rose-300 text-rose-800 text-sm font-bold"></div>

                            <!-- KONTEN MODE 1: TUTOR STEP-BY-STEP (Buka Satu per Satu) -->
                            <div id="tutorStepsContainer" class="space-y-3">
                                <div class="text-center py-12 px-4 bg-skyPastel-50/70 rounded-2xl border-2 border-dashed border-skyPastel-300">
                                    <div class="w-16 h-16 rounded-full bg-lemonPastel-300 text-lemonPastel-700 flex items-center justify-center text-3xl mx-auto mb-3">
                                        <i class="fa-solid fa-lightbulb"></i>
                                    </div>
                                    <h4 class="font-display font-extrabold text-lg text-slate-800">Yuk, Pecahkan Pelan-Pelan!</h4>
                                    <p class="text-sm text-slate-600 max-w-md mx-auto mt-1">
                                        Pilih besaran yang dicari di sebelah kiri, isi angkanya, lalu klik tombol <b>"Mulai Proses Langkah Demi Langkah!"</b>. Kamu bisa membuka setiap tahapan satu per satu!
                                    </p>
                                </div>
                            </div>

                            <!-- KONTEN MODE 2: LATIHAN MANDIRI INTERAKTIF -->
                            <div id="practiceStepsContainer" class="hidden space-y-4">
                                <!-- Akan diisi secara dinamis oleh JS -->
                            </div>
                        </div>

                        <!-- Kontrol Bawah Papan Tulis (Tombol Buka Langkah Berikutnya) -->
                        <div id="tutorControlsFooter" class="hidden pt-4 mt-4 border-t-2 border-slate-100 flex flex-wrap items-center justify-between gap-3">
                            <button onclick="revealAllSteps()" class="px-4 py-2 rounded-xl text-xs font-extrabold text-slate-600 bg-slate-100 hover:bg-slate-200 transition">
                                Buka Semua Langkah
                            </button>
                            <button id="nextStepBtn" onclick="revealNextStep()" class="kid-btn px-5 py-2.5 rounded-xl bg-skyPastel-600 hover:bg-skyPastel-700 text-white font-extrabold text-sm flex items-center gap-2">
                                <span>Buka Langkah Berikutnya</span> <i class="fa-solid fa-arrow-right"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- POS 3: MISI PETUALANGAN OHM (STUDI KASUS GAMIFIED)        -->
        <!-- ========================================================= -->
        <section id="panel-pos3" class="tab-panel hidden space-y-5">
            <!-- Header & Progress Bar Petualangan -->
            <div class="kid-card p-4 sm:p-5 bg-gradient-to-r from-mintPastel-100 to-white">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                    <div class="flex items-start gap-3.5">
                        <div class="w-12 h-12 rounded-2xl bg-mintPastel-600 text-white flex items-center justify-center text-2xl shrink-0 mt-1">
                            <i class="fa-solid fa-compass"></i>
                        </div>
                        <div>
                            <h2 class="font-display font-extrabold text-xl text-mintPastel-800">Peta Misi Petualangan Hukum Ohm</h2>
                            <p class="text-sm text-slate-600 mt-0.5">
                                Selesaikan 5 misi studi kasus nyata! Setiap misi berhadiah hingga <b>3 Bintang Petualang</b>.
                            </p>
                        </div>
                    </div>
                    <!-- Progress Bar Misi -->
                    <div class="w-full md:w-64 bg-white p-3 rounded-2xl border-2 border-mintPastel-300">
                        <div class="flex justify-between text-xs font-extrabold text-mintPastel-800 mb-1">
                            <span>Progres Misi</span>
                            <span id="missionProgressText">0 / 5 Selesai</span>
                        </div>
                        <div class="w-full h-3 bg-slate-200 rounded-full overflow-hidden">
                            <div id="missionProgressBar" class="h-full bg-mintPastel-500 transition-all duration-500" style="width: 0%"></div>
                        </div>
                    </div>
                </div>

                <!-- Navigasi 5 Kartu Misi -->
                <div id="missionSelectorGrid" class="grid grid-cols-2 sm:grid-cols-5 gap-2.5 mt-4">
                    <!-- Dirender oleh JS -->
                </div>
            </div>

            <!-- Area Pengerjaan Misi Aktif -->
            <div id="activeMissionCard" class="kid-card p-5 sm:p-7 bg-white">
                <!-- Dirender oleh JS -->
            </div>
        </section>

    </main>

    <!-- SCRIPT UTAMA APLIKASI -->
    <script>
        /* =====================================================================
           1. AUDIO FEEDBACK SYSTEM (TONE.JS - TANPA URL EKSTERNAL)
           ===================================================================== */
        let soundEnabled = true;
        let synth = null;

        function initAudio() {
            if (!synth && typeof Tone !== 'undefined') {
                synth = new Tone.PolySynth(Tone.Synth).toDestination();
                synth.volume.value = -10;
            }
        }

        function playSound(type) {
            if (!soundEnabled) return;
            try {
                initAudio();
                if (!synth) return;
                if (Tone.context.state !== 'running') Tone.start();

                if (type === 'click') {
                    synth.triggerAttackRelease('C5', '16n');
                } else if (type === 'step') {
                    synth.triggerAttackRelease('E5', '16n');
                } else if (type === 'success') {
                    const now = Tone.now();
                    synth.triggerAttackRelease('C5', '16n', now);
                    synth.triggerAttackRelease('E5', '16n', now + 0.1);
                    synth.triggerAttackRelease('G5', '8n', now + 0.2);
                } else if (type === 'error') {
                    synth.triggerAttackRelease('A3', '8n');
                } else if (type === 'pop') {
                    synth.triggerAttackRelease('G3', '8n');
                }
            } catch (e) {
                // Abaikan jika browser memblokir audio sebelum interaksi pertama
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const icon = document.getElementById('soundIcon');
            icon.className = soundEnabled ? 'fa-solid fa-volume-high text-base' : 'fa-solid fa-volume-xmark text-base text-rose-500';
            if (soundEnabled) playSound('click');
        }

        /* =====================================================================
           2. NAVIGASI TAB & STATE GLOBAL
           ===================================================================== */
        function switchTab(tabId) {
            playSound('click');
            const tabs = ['pos1', 'pos2', 'pos3'];
            tabs.forEach(t => {
                const panel = document.getElementById(`panel-${t}`);
                const btn = document.getElementById(`tab-${t}`);
                if (t === tabId) {
                    panel.classList.remove('hidden');
                    btn.classList.remove('bg-white', 'text-slate-700', 'border-skyPastel-300');
                    if (t === 'pos1') btn.classList.add('bg-skyPastel-500', 'text-white', 'border-skyPastel-600');
                    if (t === 'pos2') btn.classList.add('bg-lemonPastel-500', 'text-white', 'border-lemonPastel-700');
                    if (t === 'pos3') btn.classList.add('bg-mintPastel-600', 'text-white', 'border-mintPastel-800');
                } else {
                    panel.classList.add('hidden');
                    btn.className = 'tab-btn kid-btn flex items-center gap-3 p-3.5 rounded-2xl bg-white text-slate-700 hover:bg-skyPastel-50 border-2 border-skyPastel-300 text-left';
                }
            });

            if (tabId === 'pos1') {
                resizeCanvas();
            }
        }

        /* =====================================================================
           3. POS 1: SIMULASI RANGKAIAN LISTRIK & PARTIKEL MUATAN (CANVAS)
           ===================================================================== */
        const simState = {
            voltage: 9,        // Volt (1 - 24)
            resistance: 6,     // Ohm (1 - 20)
            current: 1.5,      // Ampere (I = V / R)
            switchClosed: true,
            bulbBlown: false,
            flowMode: 'electron', // 'electron' (- ke +) atau 'conventional' (+ ke -)
            totalCharge: 0,    // Coulomb (Q = I * t)
            lastFrameTime: performance.now(),
            particles: []
        };

        const canvas = document.getElementById('circuitCanvas');
        const ctx = canvas.getContext('2d');

        // Inisialisasi 36 partikel muatan di sepanjang lintasan rangkaian (t dari 0 sampai 1)
        function initParticles() {
            simState.particles = [];
            const count = 36;
            for (let i = 0; i < count; i++) {
                simState.particles.push({ t: i / count });
            }
        }

        function resizeCanvas() {
            if (!canvas) return;
            const rect = canvas.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            canvas.width = rect.width * dpr;
            canvas.height = rect.height * dpr;
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }

        window.addEventListener('resize', resizeCanvas);

        function setFlowMode(mode) {
            playSound('click');
            simState.flowMode = mode;
            const btnElec = document.getElementById('btnModeElectron');
            const btnConv = document.getElementById('btnModeConventional');
            const title = document.getElementById('flowInfoTitle');
            const desc = document.getElementById('flowInfoDesc');

            if (mode === 'electron') {
                btnElec.className = 'flex-1 md:flex-initial px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-skyPastel-600 text-white transition flex items-center justify-center gap-1.5';
                btnConv.className = 'flex-1 md:flex-initial px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:bg-slate-100 transition flex items-center justify-center gap-1.5';
                title.textContent = 'Mode Aliran Elektron (Muatan Negatif e⁻)';
                desc.innerHTML = 'Secara fisik di dalam kabel logam, partikel yang benar-benar bergerak adalah <b>elektron bermuatan negatif (e⁻)</b>. Elektron ditolak oleh kutub negatif (–) baterai dan mengalir menuju kutub positif (+). Besar muatan yang berpindah dihitung dengan <b>Q = I × t</b>.';
            } else {
                btnConv.className = 'flex-1 md:flex-initial px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-rose-600 text-white transition flex items-center justify-center gap-1.5';
                btnElec.className = 'flex-1 md:flex-initial px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:bg-slate-100 transition flex items-center justify-center gap-1.5';
                title.textContent = 'Mode Arus Konvensional (Muatan Positif +)';
                desc.innerHTML = 'Dalam kesepakatan ilmuwan (konvensi buku IPA), arah arus listrik digambarkan mengalir dari <b>potensial tinggi / kutub positif (+) menuju potensial rendah / kutub negatif (–)</b>. Arah ini berlawanan dengan arah gerak elektron, namun nilai kuat arusnya (I) sama persis!';
            }
        }

        function toggleCircuitSwitch() {
            playSound('click');
            simState.switchClosed = !simState.switchClosed;
            updateSimulationParams();
        }

        function repairBulb() {
            playSound('success');
            simState.bulbBlown = false;
            // Turunkan tegangan otomatis ke nilai aman agar tidak langsung putus lagi
            if (simState.voltage / simState.resistance > 4.5) {
                simState.voltage = Math.max(1, Math.floor(simState.resistance * 2));
                document.getElementById('voltSlider').value = simState.voltage;
            }
            document.getElementById('repairBulbBtn').classList.add('hidden');
            updateSimulationParams();
        }

        function updateSimulationParams() {
            simState.voltage = parseFloat(document.getElementById('voltSlider').value);
            simState.resistance = parseFloat(document.getElementById('ohmSlider').value);

            document.getElementById('voltValueBadge').textContent = `${simState.voltage} Volt`;
            document.getElementById('ohmValueBadge').textContent = `${simState.resistance} Ohm (Ω)`;

            // Update tombol saklar
            const switchBtn = document.getElementById('switchToggleBtn');
            const switchLabel = document.getElementById('switchBtnLabel');
            const switchHint = document.getElementById('switchHintText');
            const statusBadge = document.getElementById('circuitStatusBadge');

            if (simState.switchClosed) {
                switchBtn.className = 'kid-btn px-5 py-2.5 rounded-xl font-extrabold text-sm bg-mintPastel-500 text-white flex items-center gap-2';
                switchLabel.textContent = 'ON (Tutup)';
                switchHint.textContent = 'Tertutup: Rangkaian terhubung penuh';
                switchHint.className = 'text-xs text-mintPastel-800 font-semibold';
            } else {
                switchBtn.className = 'kid-btn px-5 py-2.5 rounded-xl font-extrabold text-sm bg-slate-500 text-white flex items-center gap-2';
                switchLabel.textContent = 'OFF (Buka)';
                switchHint.textContent = 'Terbuka: Jalur terputus, arus = 0 A';
                switchHint.className = 'text-xs text-rose-600 font-semibold';
            }

            // Hitung Arus I = V / R
            if (!simState.switchClosed || simState.bulbBlown) {
                simState.current = 0;
            } else {
                const rawCurrent = simState.voltage / simState.resistance;
                if (rawCurrent > 4.5) {
                    // Lampu putus karena arus berlebih!
                    simState.bulbBlown = true;
                    simState.current = 0;
                    playSound('pop');
                    document.getElementById('repairBulbBtn').classList.remove('hidden');
                } else {
                    simState.current = rawCurrent;
                }
            }

            // Update Badge Status
            if (simState.bulbBlown) {
                statusBadge.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-rose-100 text-rose-800 border border-rose-300 flex items-center gap-1.5';
                statusBadge.innerHTML = '<i class="fa-solid fa-burst text-rose-600"></i> Filamen Lampu Putus! (Arus > 4.5 A)';
            } else if (!simState.switchClosed) {
                statusBadge.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-slate-200 text-slate-700 border border-slate-300 flex items-center gap-1.5';
                statusBadge.innerHTML = '<span class="w-2.5 h-2.5 rounded-full bg-slate-500"></span> Rangkaian Terbuka (Arus Berhenti)';
            } else {
                statusBadge.className = 'px-3 py-1 rounded-full text-xs font-extrabold bg-mintPastel-100 text-mintPastel-800 border border-mintPastel-300 flex items-center gap-1.5';
                statusBadge.innerHTML = '<span class="w-2.5 h-2.5 rounded-full bg-mintPastel-600 animate-ping"></span> Rangkaian Tertutup (Mengalir)';
            }

            // Update Readout Digital
            document.getElementById('readoutVolt').textContent = `${simState.voltage.toFixed(1)} V`;
            document.getElementById('readoutAmp').textContent = `${simState.current.toFixed(2)} A`;

            // Update Analogi
            document.getElementById('analogyVolt').textContent =
                simState.voltage <= 6 ? 'Dorongan Lemah' : simState.voltage <= 15 ? 'Dorongan Sedang' : 'Dorongan Sangat Kuat';
            document.getElementById('analogyOhm').textContent =
                simState.resistance <= 5 ? 'Sedikit Hambatan' : simState.resistance <= 13 ? 'Hambatan Sedang' : 'Banyak Hambatan';
            document.getElementById('analogyAmp').textContent =
                simState.current === 0 ? 'Tidak Mengalir (0 A)' :
                simState.current < 1.0 ? 'Aliran Pelan' :
                simState.current <= 2.5 ? 'Aliran Deras Normal' : 'Aliran Sangat Deras!';
        }

        // Mendapatkan koordinat (x, y) pada persegi panjang rangkaian berdasarkan parameter t (0..1)
        // Sudut rangkaian: Kiri-Atas (x1, y1), Kanan-Atas (x2, y1), Kanan-Bawah (x2, y2), Kiri-Bawah (x1, y2)
        function getPointOnCircuit(t, x1, y1, x2, y2) {
            const w = x2 - x1;
            const h = y2 - y1;
            const perimeter = 2 * (w + h);
            let dist = ((t % 1) + 1) % 1 * perimeter;

            if (dist < w) {
                // Sisi Atas (Kiri ke Kanan)
                return { x: x1 + dist, y: y1 };
            }
            dist -= w;
            if (dist < h) {
                // Sisi Kanan (Atas ke Bawah)
                return { x: x2, y: y1 + dist };
            }
            dist -= h;
            if (dist < w) {
                // Sisi Bawah (Kanan ke Kiri)
                return { x: x2 - dist, y: y2 };
            }
            dist -= w;
            // Sisi Kiri (Bawah ke Atas)
            return { x: x1, y: y2 - dist };
        }

        function drawCircuitLoop(now) {
            const dt = Math.min((now - simState.lastFrameTime) / 1000, 0.1);
            simState.lastFrameTime = now;

            const w = canvas.width / (window.devicePixelRatio || 1);
            const h = canvas.height / (window.devicePixelRatio || 1);

            ctx.clearRect(0, 0, w, h);

            // Grid latar laboratorium halus
            ctx.strokeStyle = 'rgba(125, 211, 252, 0.07)';
            ctx.lineWidth = 1;
            for (let gx = 0; gx < w; gx += 25) {
                ctx.beginPath(); ctx.moveTo(gx, 0); ctx.lineTo(gx, h); ctx.stroke();
            }
            for (let gy = 0; gy < h; gy += 25) {
                ctx.beginPath(); ctx.moveTo(0, gy); ctx.lineTo(w, gy); ctx.stroke();
            }

            // Koordinat jalur kabel utama
            const padX = Math.max(55, w * 0.14);
            const padY = Math.max(55, h * 0.18);
            const x1 = padX, y1 = padY;
            const x2 = w - padX, y2 = h - padY;
            const midX = (x1 + x2) / 2;
            const midY = (y1 + y2) / 2;

            // 1. Gambar Kabel Penghantar (Tembaga/Biru Terang)
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            ctx.lineWidth = 10;
            ctx.strokeStyle = '#334155';
            ctx.beginPath();
            // Kiri, Bawah, Kanan
            ctx.moveTo(midX - 45, y1);
            ctx.lineTo(x1, y1);
            ctx.lineTo(x1, y2);
            ctx.lineTo(x2, y2);
            ctx.lineTo(x2, y1);
            ctx.lineTo(midX + 45, y1);
            ctx.stroke();

            // Lapisan dalam kabel menyala jika arus mengalir
            ctx.lineWidth = 4;
            ctx.strokeStyle = simState.current > 0 ? '#38BDF8' : '#64748B';
            ctx.stroke();

            // 2. Gambar Saklar di Sisi Atas Tengah (midX - 45 ke midX + 45)
            ctx.fillStyle = '#F8FAFC';
            ctx.beginPath(); ctx.arc(midX - 45, y1, 6, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.arc(midX + 45, y1, 6, 0, Math.PI * 2); ctx.fill();

            ctx.lineWidth = 6;
            ctx.strokeStyle = simState.switchClosed ? '#22C55E' : '#F43F5E';
            ctx.beginPath();
            ctx.moveTo(midX - 45, y1);
            if (simState.switchClosed) {
                ctx.lineTo(midX + 45, y1);
            } else {
                ctx.lineTo(midX + 32, y1 - 32);
            }
            ctx.stroke();

            ctx.fillStyle = '#E2E8F0';
            ctx.font = '700 12px Nunito';
            ctx.textAlign = 'center';
            ctx.fillText(simState.switchClosed ? 'Saklar TERTUTUP' : 'Saklar TERBUKA', midX, y1 - 36);

            // 3. Gambar Baterai di Sisi Kiri (x1, midY) - Kutub (+) di Atas, (-) di Bawah
            ctx.fillStyle = '#0F172A';
            ctx.fillRect(x1 - 24, midY - 36, 48, 72);

            // Pelat Positif (+) Panjang Kuning
            ctx.lineWidth = 6;
            ctx.strokeStyle = '#FDE047';
            ctx.beginPath(); ctx.moveTo(x1 - 22, midY - 14); ctx.lineTo(x1 + 22, midY - 14); ctx.stroke();

            // Pelat Negatif (-) Pendek Biru
            ctx.lineWidth = 6;
            ctx.strokeStyle = '#38BDF8';
            ctx.beginPath(); ctx.moveTo(x1 - 12, midY + 14); ctx.lineTo(x1 + 12, midY + 14); ctx.stroke();

            // Simbol + dan -
            ctx.fillStyle = '#FDE047';
            ctx.font = '900 16px Nunito';
            ctx.fillText('+', x1 - 30, midY - 10);
            ctx.fillStyle = '#38BDF8';
            ctx.fillText('–', x1 - 30, midY + 19);

            // Label Baterai
            ctx.fillStyle = '#FEF08A';
            ctx.font = '800 12px Nunito';
            ctx.textAlign = 'right';
            ctx.fillText(`Baterai ${simState.voltage}V`, x1 - 36, midY + 4);

            // 4. Gambar Resistor di Sisi Bawah (midX, y2)
            const resW = 90;
            ctx.fillStyle = '#0F172A';
            ctx.fillRect(midX - resW / 2 - 4, y2 - 18, resW + 8, 36);

            // Zigzag Resistor
            ctx.lineWidth = 4;
            ctx.strokeStyle = '#86EFAC';
            ctx.beginPath();
            ctx.moveTo(midX - resW / 2, y2);
            const zigCount = 6;
            const stepZ = resW / zigCount;
            for (let i = 0; i < zigCount; i++) {
                const zx = midX - resW / 2 + i * stepZ + stepZ / 2;
                const zy = (i % 2 === 0) ? y2 - 13 : y2 + 13;
                ctx.lineTo(zx, zy);
            }
            ctx.lineTo(midX + resW / 2, y2);
            ctx.stroke();

            ctx.fillStyle = '#86EFAC';
            ctx.font = '800 12px Nunito';
            ctx.textAlign = 'center';
            ctx.fillText(`Resistor (R = ${simState.resistance} Ω)`, midX, y2 + 32);

            // 5. Gambar Lampu Pijar di Sisi Kanan (x2, midY)
            const brightness = Math.min(simState.current / 3.5, 1.2); // 0 sampai 1.2
            if (!simState.bulbBlown && simState.current > 0) {
                // Efek pendaran cahaya kuning hangat
                const glowRadius = 35 + brightness * 55;
                const grad = ctx.createRadialGradient(x2, midY, 5, x2, midY, glowRadius);
                grad.addColorStop(0, `rgba(253, 224, 71, ${Math.min(0.95, 0.35 + brightness * 0.6)})`);
                grad.addColorStop(0.6, `rgba(250, 204, 21, ${Math.min(0.45, brightness * 0.35)})`);
                grad.addColorStop(1, 'rgba(250, 204, 21, 0)');
                ctx.fillStyle = grad;
                ctx.beginPath();
                ctx.arc(x2, midY, glowRadius, 0, Math.PI * 2);
                ctx.fill();
            }

            // Bola kaca lampu
            ctx.fillStyle = simState.bulbBlown ? 'rgba(100, 116, 139, 0.45)' :
                            simState.current > 0 ? `rgba(254, 240, 138, ${Math.min(0.95, 0.3 + brightness * 0.65)})` :
                            'rgba(226, 232, 240, 0.25)';
            ctx.strokeStyle = '#E2E8F0';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.arc(x2, midY, 24, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();

            // Filamen di dalam lampu
            ctx.strokeStyle = simState.bulbBlown ? '#F43F5E' : (simState.current > 0 ? '#EA580C' : '#94A3B8');
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            if (simState.bulbBlown) {
                // Filamen putus (silang / terbelah)
                ctx.moveTo(x2 - 10, midY + 8); ctx.lineTo(x2 - 3, midY - 4);
                ctx.moveTo(x2 + 10, midY + 8); ctx.lineTo(x2 + 3, midY - 4);
            } else {
                ctx.moveTo(x2 - 10, midY + 8);
                ctx.lineTo(x2 - 5, midY - 6);
                ctx.lineTo(x2, midY + 2);
                ctx.lineTo(x2 + 5, midY - 6);
                ctx.lineTo(x2 + 10, midY + 8);
            }
            ctx.stroke();

            ctx.fillStyle = '#F8FAFC';
            ctx.font = '800 12px Nunito';
            ctx.textAlign = 'left';
            ctx.fillText(simState.bulbBlown ? 'Lampu PUTUS!' : 'Lampu', x2 + 32, midY + 4);

            // 6. Update & Gambar Partikel Muatan Listrik
            // Arah:
            // Kutub (+) di sisi kiri atas, Kutub (-) di sisi kiri bawah.
            // Arus Konvensional (+): keluar dari (+), ke atas, kanan, bawah, kembali ke (-) -> searah jarum jam (t bertambah).
            // Aliran Elektron (-): keluar dari (-), ke bawah, kanan, atas, kembali ke (+) -> berlawanan jarum jam (t berkurang).
            const direction = simState.flowMode === 'conventional' ? 1 : -1;
            const speed = simState.current * 0.085; // Kecepatan proporsional terhadap kuat arus I

            if (simState.current > 0) {
                simState.totalCharge += simState.current * dt;
                document.getElementById('readoutCharge').textContent = `${simState.totalCharge.toFixed(1)} C`;
            }

            simState.particles.forEach(p => {
                p.t += direction * speed * dt;
                const pos = getPointOnCircuit(p.t, x1, y1, x2, y2);

                // Gambar bulatan partikel muatan
                ctx.beginPath();
                ctx.arc(pos.x, pos.y, 6.5, 0, Math.PI * 2);
                ctx.fillStyle = simState.flowMode === 'electron' ? '#22D3EE' : '#FB7185';
                ctx.fill();
                ctx.lineWidth = 1.5;
                ctx.strokeStyle = '#FFFFFF';
                ctx.stroke();

                // Tanda - atau + kecil di dalam partikel
                ctx.fillStyle = '#0F172A';
                ctx.font = '900 10px Nunito';
                ctx.textAlign = 'center';
                ctx.fillText(simState.flowMode === 'electron' ? '–' : '+', pos.x, pos.y + 3.5);
            });

            // Penunjuk Arah Panah di Tengah Rangkaian
            ctx.fillStyle = 'rgba(255, 255, 255, 0.85)';
            ctx.font = '700 12px Nunito';
            ctx.textAlign = 'center';
            const arrowText = simState.current === 0
                ? 'Tidak ada aliran muatan (I = 0 A)'
                : simState.flowMode === 'electron'
                    ? '⟲ Elektron mengalir dari Kutub (–) ke Kutub (+)'
                    : '⟳ Arus Konvensional mengalir dari Kutub (+) ke Kutub (–)';
            ctx.fillText(arrowText, midX, midY);

            requestAnimationFrame(drawCircuitLoop);
        }

        /* =====================================================================
           4. POS 2: KALKULATOR PINTAR HUKUM OHM (STEP-BY-STEP & LATIHAN)
           ===================================================================== */
        const calcState = {
            target: 'I',      // 'V', 'I', atau 'R'
            mode: 'tutor',    // 'tutor' atau 'practice'
            stepsData: [],
            revealedCount: 0,
            practiceStep: 0,
            correctFormula: '',
            correctAnswer: 0,
            unit: 'A'
        };

        function selectTargetVariable(varName) {
            playSound('click');
            calcState.target = varName;

            // Highlight Segitiga SVG
            ['V', 'I', 'R'].forEach(v => {
                const poly = document.getElementById(`tri-${v}`);
                const btn = document.getElementById(`btnTarget${v}`);
                if (v === varName) {
                    poly.setAttribute('opacity', '0.32');
                    btn.className = 'py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm border-2 border-skyPastel-600 bg-skyPastel-500 text-white transition';
                } else {
                    poly.setAttribute('opacity', '1');
                    btn.className = 'py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm border-2 border-slate-200 bg-slate-50 text-slate-700 hover:bg-slate-100 transition';
                }
            });

            // Update Label Input & Petunjuk Segitiga
            const l1 = document.getElementById('labelInput1');
            const l2 = document.getElementById('labelInput2');
            const hint = document.getElementById('triangleHintBox');

            if (varName === 'V') {
                l1.textContent = 'Kuat Arus Listrik (I) dalam Ampere (A):';
                l2.textContent = 'Hambatan Listrik (R) dalam Ohm (Ω):';
                hint.innerHTML = 'Target ditutup: <span class="underline">Tegangan (V)</span> → Tersisa I dan R sejajar di bawah, maka <b>V = I × R</b>';
            } else if (varName === 'I') {
                l1.textContent = 'Tegangan Listrik (V) dalam Volt (V):';
                l2.textContent = 'Hambatan Listrik (R) dalam Ohm (Ω):';
                hint.innerHTML = 'Target ditutup: <span class="underline">Kuat Arus (I)</span> → Tersisa V di atas dan R di bawah, maka <b>I = V ÷ R</b>';
            } else {
                l1.textContent = 'Tegangan Listrik (V) dalam Volt (V):';
                l2.textContent = 'Kuat Arus Listrik (I) dalam Ampere (A):';
                hint.innerHTML = 'Target ditutup: <span class="underline">Hambatan (R)</span> → Tersisa V di atas dan I di bawah, maka <b>R = V ÷ I</b>';
            }

            resetStepsDisplay();
        }

        function setCalcMode(mode) {
            playSound('click');
            calcState.mode = mode;
            const tBtn = document.getElementById('calcModeTutorBtn');
            const pBtn = document.getElementById('calcModePracticeBtn');
            const boardTitle = document.getElementById('boardTitle');

            if (mode === 'tutor') {
                tBtn.className = 'flex-1 md:flex-initial px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-lemonPastel-500 text-white transition';
                pBtn.className = 'flex-1 md:flex-initial px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:bg-lemonPastel-100 transition';
                boardTitle.innerHTML = '<i class="fa-solid fa-stairs text-mintPastel-600"></i> Papan Langkah Penyelesaian';
            } else {
                pBtn.className = 'flex-1 md:flex-initial px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-mintPastel-600 text-white transition';
                tBtn.className = 'flex-1 md:flex-initial px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 hover:bg-lemonPastel-100 transition';
                boardTitle.innerHTML = '<i class="fa-solid fa-pen-ruler text-mintPastel-600"></i> Latihan Mandiri Langkah Demi Langkah';
            }
            resetStepsDisplay();
        }

        function generateRandomProblem() {
            playSound('click');
            const targets = ['V', 'I', 'R'];
            const randTarget = targets[Math.floor(Math.random() * targets.length)];
            selectTargetVariable(randTarget);

            // Buat angka bulat yang ramah siswa MTs
            const I = Math.floor(Math.random() * 5) + 1; // 1..5 A
            const R = (Math.floor(Math.random() * 6) + 2) * 2; // 4, 6, 8, 10, 12, 14 Ohm
            const V = I * R;

            if (randTarget === 'V') {
                document.getElementById('calcInput1').value = I;
                document.getElementById('calcInput2').value = R;
            } else if (randTarget === 'I') {
                document.getElementById('calcInput1').value = V;
                document.getElementById('calcInput2').value = R;
            } else {
                document.getElementById('calcInput1').value = V;
                document.getElementById('calcInput2').value = I;
            }
            startStepByStepProcess();
        }

        function resetStepsDisplay() {
            document.getElementById('calcValidationMsg').classList.add('hidden');
            document.getElementById('tutorControlsFooter').classList.add('hidden');
            document.getElementById('stepProgressBadge').textContent = 'Siap Mulai';

            if (calcState.mode === 'tutor') {
                document.getElementById('practiceStepsContainer').classList.add('hidden');
                document.getElementById('tutorStepsContainer').classList.remove('hidden');
                document.getElementById('tutorStepsContainer').innerHTML = `
                    <div class="text-center py-12 px-4 bg-skyPastel-50/70 rounded-2xl border-2 border-dashed border-skyPastel-300">
                        <div class="w-16 h-16 rounded-full bg-lemonPastel-300 text-lemonPastel-700 flex items-center justify-center text-3xl mx-auto mb-3">
                            <i class="fa-solid fa-lightbulb"></i>
                        </div>
                        <h4 class="font-display font-extrabold text-lg text-slate-800">Klik Tombol "Mulai Proses"</h4>
                        <p class="text-sm text-slate-600 max-w-md mx-auto mt-1">
                            Kita akan membedah soal ini langkah demi langkah agar kamu paham asal-usul jawabannya!
                        </p>
                    </div>`;
            } else {
                document.getElementById('tutorStepsContainer').classList.add('hidden');
                document.getElementById('practiceStepsContainer').classList.remove('hidden');
                document.getElementById('practiceStepsContainer').innerHTML = `
                    <div class="text-center py-12 px-4 bg-mintPastel-100/60 rounded-2xl border-2 border-dashed border-mintPastel-300">
                        <div class="w-16 h-16 rounded-full bg-mintPastel-300 text-mintPastel-800 flex items-center justify-center text-3xl mx-auto mb-3">
                            <i class="fa-solid fa-user-check"></i>
                        </div>
                        <h4 class="font-display font-extrabold text-lg text-slate-800">Mode Latihan Mandiri Siap!</h4>
                        <p class="text-sm text-slate-600 max-w-md mx-auto mt-1">
                            Klik tombol <b>"Mulai Proses Langkah Demi Langkah!"</b>, lalu kamu akan dipandu memilih rumus dan menghitung hasilnya sendiri.
                        </p>
                    </div>`;
            }
        }

        function startStepByStepProcess() {
            const val1 = parseFloat(document.getElementById('calcInput1').value);
            const val2 = parseFloat(document.getElementById('calcInput2').value);
            const errBox = document.getElementById('calcValidationMsg');

            if (isNaN(val1) || isNaN(val2) || val1 <= 0 || val2 <= 0) {
                playSound('error');
                errBox.textContent = 'Ups! Pastikan kedua angka yang diketahui sudah diisi dan bernilai lebih besar dari 0 ya.';
                errBox.classList.remove('hidden');
                return;
            }
            errBox.classList.add('hidden');
            playSound('step');

            // Siapkan 5 langkah sistematis IPA MTs
            let diketahuiText = '', ditanyaText = '', rumusText = '', substitusiText = '', hasilText = '';
            let ans = 0, unit = '', formulaKey = '';

            if (calcState.target === 'V') {
                // val1 = I, val2 = R
                ans = +(val1 * val2).toFixed(2);
                unit = 'Volt (V)';
                formulaKey = 'V = I × R';
                diketahuiText = `Kuat arus (I) = <b>${val1} A</b> dan Hambatan (R) = <b>${val2} Ω</b>`;
                ditanyaText = `Besar Tegangan Listrik (V) = ... ?`;
                rumusText = `Karena V berada di puncak Segitiga Ohm, maka: <span class="px-2 py-0.5 bg-lemonPastel-300 rounded-lg font-black">V = I × R</span>`;
                substitusiText = `V = ${val1} A × ${val2} Ω`;
                hasilText = `V = <b>${ans} Volt (V)</b>`;
            } else if (calcState.target === 'I') {
                // val1 = V, val2 = R
                ans = +(val1 / val2).toFixed(2);
                unit = 'Ampere (A)';
                formulaKey = 'I = V ÷ R';
                diketahuiText = `Tegangan (V) = <b>${val1} V</b> dan Hambatan (R) = <b>${val2} Ω</b>`;
                ditanyaText = `Besar Kuat Arus Listrik (I) = ... ?`;
                rumusText = `Karena I ditutup di kiri bawah, V di atas R, maka: <span class="px-2 py-0.5 bg-skyPastel-300 rounded-lg font-black">I = V ÷ R</span>`;
                substitusiText = `I = ${val1} V ÷ ${val2} Ω`;
                hasilText = `I = <b>${ans} Ampere (A)</b>`;
            } else {
                // val1 = V, val2 = I
                ans = +(val1 / val2).toFixed(2);
                unit = 'Ohm (Ω)';
                formulaKey = 'R = V ÷ I';
                diketahuiText = `Tegangan (V) = <b>${val1} V</b> dan Kuat Arus (I) = <b>${val2} A</b>`;
                ditanyaText = `Besar Hambatan Listrik (R) = ... ?`;
                rumusText = `Karena R ditutup di kanan bawah, V di atas I, maka: <span class="px-2 py-0.5 bg-mintPastel-300 rounded-lg font-black">R = V ÷ I</span>`;
                substitusiText = `R = ${val1} V ÷ ${val2} A`;
                hasilText = `R = <b>${ans} Ohm (Ω)</b>`;
            }

            calcState.correctFormula = formulaKey;
            calcState.correctAnswer = ans;
            calcState.unit = unit;

            calcState.stepsData = [
                { num: 1, title: 'Langkah 1: Menuliskan Diketahui', content: diketahuiText, color: 'skyPastel' },
                { num: 2, title: 'Langkah 2: Menentukan yang Ditanya', content: ditanyaText, color: 'lemonPastel' },
                { num: 3, title: 'Langkah 3: Memilih Rumus dari Segitiga Ohm', content: rumusText, color: 'mintPastel' },
                { num: 4, title: 'Langkah 4: Memasukkan Angka (Substitusi)', content: substitusiText, color: 'skyPastel' },
                { num: 5, title: 'Langkah 5: Hasil Akhir & Satuan SI', content: hasilText, color: 'lemonPastel', isFinal: true }
            ];

            if (calcState.mode === 'tutor') {
                calcState.revealedCount = 1;
                renderTutorSteps();
            } else {
                renderPracticeMode(diketahuiText, ditanyaText);
            }
        }

        function renderTutorSteps() {
            const container = document.getElementById('tutorStepsContainer');
            const footer = document.getElementById('tutorControlsFooter');
            const badge = document.getElementById('stepProgressBadge');
            const nextBtn = document.getElementById('nextStepBtn');

            container.innerHTML = '';
            for (let i = 0; i < calcState.revealedCount; i++) {
                const s = calcState.stepsData[i];
                const bgClass = s.isFinal
                    ? 'bg-gradient-to-r from-mintPastel-100 to-lemonPastel-100 border-mintPastel-500'
                    : 'bg-slate-50 border-skyPastel-300';

                container.innerHTML += `
                    <div class="p-3.5 rounded-2xl border-2 ${bgClass} tab-panel">
                        <div class="flex items-center gap-2 mb-1">
                            <span class="w-6 h-6 rounded-full bg-skyPastel-600 text-white text-xs font-black flex items-center justify-center">${s.num}</span>
                            <span class="font-extrabold text-xs sm:text-sm text-slate-700">${s.title}</span>
                        </div>
                        <p class="text-sm sm:text-base text-slate-800 pl-8">${s.content}</p>
                    </div>
                `;
            }

            badge.textContent = `Langkah ${calcState.revealedCount} dari 5`;
            footer.classList.remove('hidden');

            if (calcState.revealedCount >= 5) {
                nextBtn.disabled = true;
                nextBtn.className = 'px-5 py-2.5 rounded-xl bg-mintPastel-600 text-white font-extrabold text-sm flex items-center gap-2 opacity-90 cursor-default';
                nextBtn.innerHTML = '<i class="fa-solid fa-circle-check"></i> Selesai! Semua Langkah Terbuka';
            } else {
                nextBtn.disabled = false;
                nextBtn.className = 'kid-btn px-5 py-2.5 rounded-xl bg-skyPastel-600 hover:bg-skyPastel-700 text-white font-extrabold text-sm flex items-center gap-2';
                nextBtn.innerHTML = '<span>Buka Langkah Berikutnya</span> <i class="fa-solid fa-arrow-right"></i>';
            }
        }

        function revealNextStep() {
            if (calcState.revealedCount < 5) {
                calcState.revealedCount++;
                playSound(calcState.revealedCount === 5 ? 'success' : 'step');
                renderTutorSteps();
            }
        }

        function revealAllSteps() {
            calcState.revealedCount = 5;
            playSound('success');
            renderTutorSteps();
        }

        // Render Mode Latihan Mandiri Interaktif
        function renderPracticeMode(diketahuiText, ditanyaText) {
            const container = document.getElementById('practiceStepsContainer');
            const badge = document.getElementById('stepProgressBadge');
            badge.textContent = 'Latihan Mandiri';

            container.innerHTML = `
                <div class="p-3.5 rounded-2xl bg-skyPastel-50 border-2 border-skyPastel-300">
                    <p class="text-xs font-extrabold uppercase text-skyPastel-800">Langkah 1 & 2 (Diketahui & Ditanya):</p>
                    <p class="text-sm text-slate-800 mt-1">${diketahuiText}</p>
                    <p class="text-sm text-slate-800">${ditanyaText}</p>
                </div>

                <!-- Tahap A: Pilih Rumus yang Tepat -->
                <div class="p-4 rounded-2xl bg-lemonPastel-100/70 border-2 border-lemonPastel-300 space-y-2.5">
                    <p class="text-sm font-extrabold text-slate-800">Langkah 3: Klik rumus yang tepat berdasarkan Segitiga Ohm!</p>
                    <div class="grid grid-cols-3 gap-2">
                        <button onclick="checkPracticeFormula('V = I × R', this)" class="prac-formula-btn kid-btn py-2.5 px-2 rounded-xl bg-white border-2 border-slate-300 font-black text-sm text-slate-800 hover:bg-lemonPastel-100">V = I × R</button>
                        <button onclick="checkPracticeFormula('I = V ÷ R', this)" class="prac-formula-btn kid-btn py-2.5 px-2 rounded-xl bg-white border-2 border-slate-300 font-black text-sm text-slate-800 hover:bg-lemonPastel-100">I = V ÷ R</button>
                        <button onclick="checkPracticeFormula('R = V ÷ I', this)" class="prac-formula-btn kid-btn py-2.5 px-2 rounded-xl bg-white border-2 border-slate-300 font-black text-sm text-slate-800 hover:bg-lemonPastel-100">R = V ÷ I</button>
                    </div>
                    <p id="pracFormulaFeedback" class="text-xs font-bold hidden"></p>
                </div>

                <!-- Tahap B: Hitung Hasil Akhir -->
                <div id="pracStepCalcBox" class="p-4 rounded-2xl bg-mintPastel-100/70 border-2 border-mintPastel-300 space-y-2.5 opacity-50 pointer-events-none transition">
                    <p class="text-sm font-extrabold text-slate-800">Langkah 4 & 5: Masukkan hasil perhitunganmu (${calcState.unit})!</p>
                    <div class="flex flex-col sm:flex-row gap-2">
                        <input type="number" step="any" id="pracUserAnswer" placeholder="Ketik angka hasil..." class="flex-1 px-4 py-2.5 rounded-xl border-2 border-mintPastel-500 bg-white font-extrabold text-slate-800 focus:outline-none">
                        <button onclick="checkPracticeAnswer()" class="kid-btn px-5 py-2.5 rounded-xl bg-mintPastel-600 text-white font-extrabold text-sm">
                            Periksa Jawaban
                        </button>
                    </div>
                    <div id="pracAnswerFeedback" class="text-sm font-bold hidden p-3 rounded-xl"></div>
                </div>
            `;
        }

        function checkPracticeFormula(selected, btnEl) {
            const fb = document.getElementById('pracFormulaFeedback');
            const calcBox = document.getElementById('pracStepCalcBox');

            document.querySelectorAll('.prac-formula-btn').forEach(b => {
                b.classList.remove('bg-mintPastel-500', 'text-white', 'border-mintPastel-600', 'bg-rose-500', 'border-rose-600');
                b.classList.add('bg-white', 'text-slate-800');
            });

            if (selected === calcState.correctFormula) {
                playSound('step');
                btnEl.classList.remove('bg-white', 'text-slate-800');
                btnEl.classList.add('bg-mintPastel-500', 'text-white', 'border-mintPastel-600');
                fb.textContent = `Hebat! Rumus ${selected} benar sekali. Sekarang lanjutkan menghitung angkanya di bawah!`;
                fb.className = 'text-xs font-extrabold text-mintPastel-800 block';
                calcBox.classList.remove('opacity-50', 'pointer-events-none');
            } else {
                playSound('error');
                btnEl.classList.remove('bg-white', 'text-slate-800');
                btnEl.classList.add('bg-rose-500', 'text-white', 'border-rose-600');
                fb.textContent = `Belum tepat! Coba lihat Segitiga Ajaib di kiri: tutup huruf ${calcState.target}, lalu perhatikan posisi dua huruf yang tersisa.`;
                fb.className = 'text-xs font-extrabold text-rose-700 block';
            }
        }

        function checkPracticeAnswer() {
            const userVal = parseFloat(document.getElementById('pracUserAnswer').value);
            const fb = document.getElementById('pracAnswerFeedback');

            if (isNaN(userVal)) {
                playSound('error');
                fb.textContent = 'Ketik angka hasil perhitunganmu dulu ya!';
                fb.className = 'text-sm font-bold block bg-amber-100 text-amber-800 p-3 rounded-xl';
                return;
            }

            if (Math.abs(userVal - calcState.correctAnswer) <= 0.05) {
                playSound('success');
                fb.innerHTML = `<i class="fa-solid fa-star text-lemonPastel-500 mr-1"></i> <b>Luar Biasa! Jawabanmu Benar!</b><br>Langkah lengkap: ${calcState.stepsData[3].content} → <b>${calcState.correctAnswer} ${calcState.unit}</b>.`;
                fb.className = 'text-sm font-bold block bg-mintPastel-100 border border-mintPastel-500 text-mintPastel-800 p-3 rounded-xl';
            } else {
                playSound('error');
                fb.innerHTML = `<i class="fa-solid fa-circle-question mr-1"></i> Hampir tepat! Petunjuk: Hitunglah <b>${calcState.stepsData[3].content}</b>. Coba periksa kembali pembagian/perkaliannya ya!`;
                fb.className = 'text-sm font-bold block bg-rose-100 border border-rose-300 text-rose-800 p-3 rounded-xl';
            }
        }

        /* =====================================================================
           5. POS 3: MISI PETUALANGAN OHM (5 STUDI KASUS KONTEKSTUAL)
           ===================================================================== */
        const missionsData = [
            {
                id: 1,
                shortTitle: 'Senter Petualang',
                title: 'Misi 1: Menyalakan Senter Petualang',
                badge: 'Konsep Dasar Arus (I)',
                icon: 'fa-flashlight',
                story: 'Raka sedang berkemah di kaki Gunung Lokon. Senter miliknya menggunakan <b>2 buah baterai yang disusun seri dengan tegangan total 6 Volt</b>. Jika bola lampu senter memiliki <b>hambatan sebesar 3 Ohm (Ω)</b>, berapakah kuat arus listrik yang mengalir saat senter dinyalakan?',
                question: 'Pilih nilai kuat arus listrik (I) yang mengalir pada senter Raka:',
                options: [
                    { text: '0,5 Ampere (A)', correct: false },
                    { text: '2,0 Ampere (A)', correct: true },
                    { text: '9,0 Ampere (A)', correct: false },
                    { text: '18,0 Ampere (A)', correct: false }
                ],
                explanation: [
                    '<b>Diketahui:</b> V = 6 Volt, R = 3 Ω',
                    '<b>Ditanya:</b> Kuat Arus (I) = ...?',
                    '<b>Rumus:</b> I = V ÷ R',
                    '<b>Penyelesaian:</b> I = 6 V ÷ 3 Ω = <b>2,0 Ampere (A)</b>.'
                ]
            },
            {
                id: 2,
                shortTitle: 'Lampu Tenda Aman',
                title: 'Misi 2: Menyelamatkan Lampu Tenda agar Tidak Putus',
                badge: 'Analisis Tegangan (V)',
                icon: 'fa-campground',
                story: 'Lampu LED di tenda regu pramuka memiliki <b>hambatan 12 Ohm (Ω)</b> dan dirancang menyala optimal jika dialiri arus sebesar <b>1,5 Ampere (A)</b>. Berapa tegangan baterai yang harus dipasang agar lampu menyala pas dan tidak putus?',
                question: 'Tentukan besar tegangan sumber (V) yang dibutuhkan:',
                options: [
                    { text: '8 Volt (V)', correct: false },
                    { text: '13,5 Volt (V)', correct: false },
                    { text: '18 Volt (V)', correct: true },
                    { text: '24 Volt (V)', correct: false }
                ],
                explanation: [
                    '<b>Diketahui:</b> R = 12 Ω, I = 1,5 A',
                    '<b>Ditanya:</b> Tegangan (V) = ...?',
                    '<b>Rumus:</b> V = I × R',
                    '<b>Penyelesaian:</b> V = 1,5 A × 12 Ω = <b>18 Volt (V)</b>.'
                ]
            },
            {
                id: 3,
                shortTitle: 'Hambatan Misterius',
                title: 'Misi 3: Mengukur Hambatan Misterius',
                badge: 'Menghitung Hambatan (R)',
                icon: 'fa-magnifying-glass',
                story: 'Di laboratorium IPA MTs, Siti menemukan sebuah resistor yang kode warnanya sudah pudar. Siti menghubungkan resistor tersebut ke sumber tegangan <b>12 Volt</b>, lalu jarum Amperemeter menunjukkan angka <b>0,4 Ampere</b>.',
                question: 'Berapakah nilai hambatan resistor misterius tersebut?',
                options: [
                    { text: '4,8 Ohm (Ω)', correct: false },
                    { text: '12,4 Ohm (Ω)', correct: false },
                    { text: '30 Ohm (Ω)', correct: true },
                    { text: '48 Ohm (Ω)', correct: false }
                ],
                explanation: [
                    '<b>Diketahui:</b> V = 12 Volt, I = 0,4 A',
                    '<b>Ditanya:</b> Hambatan (R) = ...?',
                    '<b>Rumus:</b> R = V ÷ I',
                    '<b>Penyelesaian:</b> R = 12 V ÷ 0,4 A = 120 ÷ 4 = <b>30 Ohm (Ω)</b>.'
                ]
            },
            {
                id: 4,
                shortTitle: 'Arah Elektron',
                title: 'Misi 4: Detektif Arah Muatan Listrik',
                badge: 'Konsep Aliran Muatan',
                icon: 'fa-atom',
                story: 'Saat mengamati simulasi rangkaian tertutup dengan baterai, Dimas melihat dua jenis tanda panah yang berbeda di buku IPA: panah <b>Aliran Elektron</b> dan panah <b>Arus Konvensional</b>.',
                question: 'Manakah pernyataan yang BENAR mengenai arah aliran muatan di dalam kabel?',
                options: [
                    { text: 'Elektron mengalir dari kutub positif (+) ke kutub negatif (–)', correct: false },
                    { text: 'Elektron mengalir dari kutub negatif (–) ke kutub positif (+), berlawanan dengan arus konvensional', correct: true },
                    { text: 'Arus listrik tetap mengalir meskipun saklar dalam keadaan terbuka', correct: false },
                    { text: 'Semakin besar hambatan kabel, semakin cepat elektron bergerak', correct: false }
                ],
                explanation: [
                    '<b>Konsep Muatan Listrik:</b> Elektron bermuatan negatif (e⁻), sehingga ditolak kutub negatif (–) dan ditarik menuju kutub positif (+).',
                    'Sebaliknya, <b>arus konvensional</b> disepakati mengalir dari kutub positif (+) ke kutub negatif (–).'
                ]
            },
            {
                id: 5,
                shortTitle: 'Baterai Jam Dinding',
                title: 'Misi 5: Menghitung Muatan Listrik yang Berpindah',
                badge: 'Hubungan Arus & Muatan (Q)',
                icon: 'fa-clock',
                story: 'Sebuah mainan mobil-mobilan memiliki hambatan motor <b>6 Ohm (Ω)</b> dan dijalankan menggunakan baterai <b>9 Volt</b> selama <b>20 detik</b> sebelum saklar dimatikan.',
                question: 'Berapa total muatan listrik (Q) yang telah mengalir melewati motor mainan selama 20 detik tersebut? (Ingat: I = V/R dan Q = I × t)',
                options: [
                    { text: '1,5 Coulomb (C)', correct: false },
                    { text: '15 Coulomb (C)', correct: false },
                    { text: '30 Coulomb (C)', correct: true },
                    { text: '180 Coulomb (C)', correct: false }
                ],
                explanation: [
                    '<b>Langkah 1 (Cari Arus I):</b> I = V ÷ R = 9 V ÷ 6 Ω = <b>1,5 Ampere</b>.',
                    '<b>Langkah 2 (Cari Muatan Q):</b> Q = I × t = 1,5 A × 20 detik = <b>30 Coulomb (C)</b>.'
                ]
            }
        ];

        const missionState = {
            currentIndex: 0,
            completed: [false, false, false, false, false],
            starsEarned: [0, 0, 0, 0, 0],
            attempts: [0, 0, 0, 0, 0]
        };

        function renderMissionSelector() {
            const grid = document.getElementById('missionSelectorGrid');
            grid.innerHTML = '';

            missionsData.forEach((m, idx) => {
                const isActive = idx === missionState.currentIndex;
                const isDone = missionState.completed[idx];

                let cardStyle = 'bg-white border-slate-200 text-slate-700 hover:bg-mintPastel-50';
                if (isActive) cardStyle = 'bg-mintPastel-600 border-mintPastel-800 text-white shadow-md';
                else if (isDone) cardStyle = 'bg-mintPastel-100 border-mintPastel-500 text-mintPastel-800';

                grid.innerHTML += `
                    <button onclick="selectMission(${idx})" class="kid-btn p-2.5 rounded-2xl border-2 ${cardStyle} text-left transition flex flex-col justify-between">
                        <div class="flex items-center justify-between w-full mb-1">
                            <span class="text-[11px] font-black uppercase opacity-85">Misi ${m.id}</span>
                            ${isDone
                                ? `<span class="text-xs font-black text-lemonPastel-500"><i class="fa-solid fa-star"></i> ${missionState.starsEarned[idx]}</span>`
                                : `<i class="fa-solid ${m.icon} text-xs opacity-75"></i>`
                            }
                        </div>
                        <span class="font-display font-extrabold text-xs sm:text-sm leading-tight line-clamp-1">${m.shortTitle}</span>
                    </button>
                `;
            });

            // Update total bintang & progress bar
            const completedCount = missionState.completed.filter(Boolean).length;
            const totalStars = missionState.starsEarned.reduce((a, b) => a + b, 0);

            document.getElementById('totalStarsDisplay').textContent = totalStars;
            document.getElementById('missionProgressText').textContent = `${completedCount} / 5 Selesai`;
            document.getElementById('missionProgressBar').style.width = `${(completedCount / 5) * 100}%`;
        }

        function selectMission(idx) {
            playSound('click');
            missionState.currentIndex = idx;
            renderMissionSelector();
            renderActiveMission();
        }

        function renderActiveMission() {
            const idx = missionState.currentIndex;
            const m = missionsData[idx];
            const isDone = missionState.completed[idx];
            const card = document.getElementById('activeMissionCard');

            const letters = ['A', 'B', 'C', 'D'];
            let optionsHtml = '';

            m.options.forEach((opt, oIdx) => {
                let btnClass = 'bg-skyPastel-50 hover:bg-skyPastel-100 border-skyPastel-300 text-slate-800';
                if (isDone && opt.correct) {
                    btnClass = 'bg-mintPastel-500 border-mintPastel-700 text-white';
                }
                optionsHtml += `
                    <button onclick="submitMissionAnswer(${oIdx})" ${isDone ? 'disabled' : ''} class="mission-opt-btn kid-btn w-full p-3.5 rounded-2xl border-2 ${btnClass} text-left font-bold text-sm sm:text-base flex items-center gap-3 transition">
                        <span class="w-8 h-8 rounded-xl bg-white text-skyPastel-800 font-black flex items-center justify-center shrink-0 border border-skyPastel-300">${letters[oIdx]}</span>
                        <span>${opt.text}</span>
                    </button>
                `;
            });

            card.innerHTML = `
                <div class="flex flex-wrap items-center justify-between gap-2 border-b-2 border-slate-100 pb-3 mb-4">
                    <span class="px-3 py-1 rounded-full text-xs font-extrabold bg-lemonPastel-100 text-lemonPastel-700 border border-lemonPastel-300">
                        <i class="fa-solid ${m.icon} mr-1"></i> ${m.badge}
                    </span>
                    ${isDone ? `<span class="px-3 py-1 rounded-full text-xs font-extrabold bg-mintPastel-100 text-mintPastel-800"><i class="fa-solid fa-circle-check mr-1"></i> Misi Tuntas (+${missionState.starsEarned[idx]} Bintang)</span>` : ''}
                </div>

                <h3 class="font-display font-extrabold text-xl sm:text-2xl text-slate-800 mb-3">${m.title}</h3>

                <!-- Kotak Cerita Kasus -->
                <div class="p-4 sm:p-5 rounded-2xl bg-gradient-to-br from-skyPastel-50 to-lemonPastel-100/50 border-2 border-skyPastel-300 text-slate-800 text-sm sm:text-base leading-relaxed mb-5">
                    ${m.story}
                </div>

                <p class="font-extrabold text-sm sm:text-base text-slate-800 mb-3">${m.question}</p>

                <!-- Pilihan Jawaban -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-4">
                    ${optionsHtml}
                </div>

                <!-- Umpan Balik & Pembahasan Langkah demi Langkah -->
                <div id="missionFeedbackBox" class="${isDone ? '' : 'hidden'} mt-4 p-4 sm:p-5 rounded-2xl bg-mintPastel-100 border-2 border-mintPastel-500 text-slate-800 tab-panel">
                    <h4 class="font-display font-extrabold text-base text-mintPastel-800 mb-2 flex items-center gap-2">
                        <i class="fa-solid fa-award text-lg"></i> Pembahasan Langkah Demi Langkah:
                    </h4>
                    <ul class="space-y-1.5 text-sm text-slate-700 list-disc pl-5">
                        ${m.explanation.map(line => `<li>${line}</li>`).join('')}
                    </ul>
                    ${idx < missionsData.length - 1 ? `
                        <div class="mt-4 text-right">
                            <button onclick="selectMission(${idx + 1})" class="kid-btn px-5 py-2.5 rounded-xl bg-skyPastel-600 text-white font-extrabold text-sm">
                                Lanjut ke Misi ${idx + 2} <i class="fa-solid fa-arrow-right ml-1"></i>
                            </button>
                        </div>
                    ` : `
                        <div class="mt-4 p-3 rounded-xl bg-lemonPastel-300 text-slate-900 font-extrabold text-center text-sm">
                            🎉 Selamat! Kamu telah mencapai misi terakhir Petualangan Hukum OHM!
                        </div>
                    `}
                </div>

                <div id="missionWrongAlert" class="hidden mt-3 p-3.5 rounded-2xl bg-rose-100 border-2 border-rose-300 text-rose-800 font-bold text-sm"></div>
            `;
        }

        function submitMissionAnswer(optIdx) {
            const idx = missionState.currentIndex;
            const m = missionsData[idx];
            const selectedOpt = m.options[optIdx];
            const wrongBox = document.getElementById('missionWrongAlert');

            if (selectedOpt.correct) {
                playSound('success');
                missionState.completed[idx] = true;
                // Jika langsung benar pada percobaan pertama = 3 bintang, jika pernah salah = 2 bintang
                missionState.starsEarned[idx] = missionState.attempts[idx] === 0 ? 3 : 2;
                wrongBox.classList.add('hidden');
                renderMissionSelector();
                renderActiveMission();
            } else {
                playSound('error');
                missionState.attempts[idx]++;
                wrongBox.innerHTML = `<i class="fa-solid fa-circle-xmark mr-1"></i> Belum tepat! Coba ingat kembali Segitiga Ajaib Hukum Ohm (V di atas, I dan R di bawah) atau uji coba angkanya di <b>Pos 2: Kalkulator Pintar</b>!`;
                wrongBox.classList.remove('hidden');
            }
        }

        /* =====================================================================
           6. INISIALISASI SAAT HALAMAN DIMUAT
           ===================================================================== */
        window.onload = function () {
            initParticles();
            resizeCanvas();
            updateSimulationParams();
            selectTargetVariable('I');
            renderMissionSelector();
            renderActiveMission();
            requestAnimationFrame(drawCircuitLoop);
        };
    </script>
</body>
</html>
