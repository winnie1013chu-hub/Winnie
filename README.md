<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>藥玩才有趣！💊✨ 智慧型給藥臨床決策與護理技能實作學習教具</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Fredoka & Noto Sans TC -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        kawaii: {
                            pink: '#ffb6c1',
                            rose: '#ff6b81',
                            softpink: '#fff0f3',
                            mint: '#a8e6cf',
                            teal: '#10ac84',
                            yellow: '#ffd32a',
                            warmyellow: '#fff9db',
                            purple: '#d6a2e8',
                            softpurple: '#f3e8ff',
                            blue: '#74b9ff',
                            slate: '#2f3542'
                        }
                    },
                    fontFamily: {
                        sans: ['Noto Sans TC', 'Fredoka', 'sans-serif'],
                        cute: ['Fredoka', 'Noto Sans TC', 'sans-serif']
                    }
                }
            }
        }
    </script>

    <style>
        ::-webkit-scrollbar {
            width: 10px;
            height: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #fff0f3;
            border-radius: 12px;
        }
        ::-webkit-scrollbar-thumb {
            background: #ffb6c1;
            border-radius: 12px;
            border: 2px solid #fff0f3;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #ff6b81;
        }

        .btn-bouncy {
            transition: all 0.18s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            touch-action: manipulation;
        }
        .btn-bouncy:hover, .btn-bouncy:active {
            transform: translateY(-2px) scale(1.02);
        }

        .slot-notch {
            box-shadow: inset 0 3px 10px rgba(0,0,0,0.08);
            border: 3px dashed #ffb6c1;
            background-color: #fffafb;
        }
        .slot-notch.active-hover {
            border-color: #ff6b81;
            background-color: #fff0f3;
        }

        @keyframes pulse-cute {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.03); }
        }
        .animate-bounce-gentle {
            animation: pulse-cute 2.2s infinite ease-in-out;
        }

        @keyframes float-mascot {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-8px) rotate(3deg); }
        }
        .animate-float {
            animation: float-mascot 3.2s ease-in-out infinite;
        }

        body {
            font-size: 16px;
            line-height: 1.6;
            -webkit-tap-highlight-color: transparent;
            -webkit-touch-callout: none;
        }

        /* Advanced Mobile & Tablet Touch Responsiveness & Fluid Scaling */
        @media (max-width: 1024px) {
            .max-w-7xl {
                padding-left: 0.5rem;
                padding-right: 0.5rem;
            }
            header .max-w-7xl {
                padding-left: 0.75rem;
                padding-right: 0.75rem;
            }
        }

        @media (min-width: 768px) {
            body {
                font-size: 18px;
            }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-rose-100 via-pink-50 to-purple-100 text-slate-800 font-sans min-h-screen flex flex-col justify-between selection:bg-pink-300 selection:text-white">

    <header class="bg-white/95 backdrop-blur-md border-b-4 border-pink-300 sticky top-0 z-40 shadow-md">
        <div class="max-w-7xl mx-auto px-3 sm:px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-gradient-to-tr from-pink-400 via-rose-400 to-yellow-300 flex items-center justify-center text-white text-3xl sm:text-4xl shadow-lg border-2 border-white animate-float shrink-0">
                    💊
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-black text-xl sm:text-2xl lg:text-3xl tracking-wide text-rose-600 font-cute flex items-center flex-wrap gap-2">
                            藥玩才有趣！
                        </h1>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 font-black mt-0.5">智慧型給藥臨床決策與護理技能教具（專利第8組：朱芊瑜、蔡旻臻）</p>
                </div>
            </div>

            <!-- Global Status Indicator Bar -->
            <div class="flex items-center flex-wrap gap-2 sm:gap-3 bg-rose-50 px-3 sm:px-4 py-2 rounded-2xl border-2 border-pink-300 shadow-inner">
                <!-- Level Select Button -->
                <button id="btn-open-levels" class="bg-white hover:bg-pink-100 text-rose-700 border-2 border-pink-300 px-3 py-1.5 sm:px-4 sm:py-2 rounded-xl text-sm sm:text-base font-black shadow-sm transition btn-bouncy flex items-center gap-2">
                    <i class="fa-solid fa-gamepad text-pink-500"></i>
                    <span id="current-level-badge">關卡 1/50</span>
                    <i class="fa-solid fa-chevron-down text-xs"></i>
                </button>

                <div class="h-6 w-0.5 bg-pink-200 hidden sm:block"></div>

                <!-- Accuracy Score -->
                <div class="text-center px-1">
                    <div class="text-[10px] sm:text-xs text-slate-500 font-black">給藥正確率</div>
                    <div id="accuracy-score" class="text-xl sm:text-2xl font-black text-rose-600 font-cute">100%</div>
                </div>

                <div class="h-6 w-0.5 bg-pink-200 hidden sm:block"></div>

                <!-- Mascot Confidence Meter -->
                <div class="text-center px-1 hidden md:block">
                    <div class="text-xs text-slate-500 font-black">護生信心值</div>
                    <div class="w-28 bg-pink-200 rounded-full h-3.5 mt-1 overflow-hidden p-0.5 border border-pink-300">
                        <div id="confidence-bar" class="bg-gradient-to-r from-yellow-400 to-emerald-400 h-full w-full rounded-full transition-all duration-300"></div>
                    </div>
                </div>
            </div>

            <!-- Header Quick Action Controls -->
            <div class="flex items-center gap-1.5 sm:gap-2">
                <button id="btn-review-50" class="bg-amber-100 hover:bg-amber-200 text-amber-950 px-3 py-2 rounded-xl text-xs sm:text-sm font-black border-2 border-amber-300 flex items-center gap-1.5 transition btn-bouncy shadow-sm" title="50題總過目">
                    <i class="fa-solid fa-list-check text-amber-600"></i> <span class="hidden sm:inline">50題過目</span>
                </button>
                <button id="btn-analysis-lib" class="bg-teal-100 hover:bg-teal-200 text-teal-950 px-3 py-2 rounded-xl text-xs sm:text-sm font-black border-2 border-teal-300 flex items-center gap-1.5 transition btn-bouncy shadow-sm" title="臨床學理庫">
                    <i class="fa-solid fa-book-open-reader text-teal-600"></i> <span class="hidden sm:inline">學理庫</span>
                </button>
                <button id="btn-patent-info" class="bg-purple-100 hover:bg-purple-200 text-purple-900 px-3 py-2 rounded-xl text-xs sm:text-sm font-black border-2 border-purple-300 flex items-center gap-1.5 transition btn-bouncy shadow-sm" title="專利結構">
                    <i class="fa-solid fa-award text-purple-600"></i> <span class="hidden sm:inline">專利</span>
                </button>
                <button id="btn-sound-toggle" class="bg-pink-100 hover:bg-pink-200 text-pink-800 p-2 sm:px-3 sm:py-2 rounded-xl text-sm transition border-2 border-pink-300 btn-bouncy shadow-sm">
                    <i id="sound-icon" class="fa-solid fa-volume-high text-pink-600"></i>
                </button>
                <button id="btn-restart" class="bg-rose-500 hover:bg-rose-600 text-white px-3 py-2 rounded-xl text-xs sm:text-sm font-black shadow-md transition border-b-4 border-rose-700 btn-bouncy">
                    <i class="fa-solid fa-rotate-right mr-0.5"></i> 重來
                </button>
            </div>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-3 sm:px-4 py-4 sm:py-5 flex-grow w-full grid grid-cols-1 lg:grid-cols-12 gap-4 sm:gap-5">

        <!-- LEFT COLUMN: Patient Info & High Alert Module (4 cols) -->
        <section class="lg:col-span-4 flex flex-col gap-4">
            <!-- Patient Card Container -->
            <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-md border-3 border-pink-200 relative overflow-hidden">
                <div class="absolute top-0 right-0 bg-rose-500 text-white text-[11px] sm:text-xs font-black px-3 py-1 rounded-bl-2xl uppercase tracking-wider font-cute shadow-sm">
                    模組（2）病人情境卡
                </div>

                <div class="flex items-center gap-2.5 mb-3">
                    <span class="text-2xl sm:text-3xl">🩺</span>
                    <h2 class="text-xl sm:text-2xl font-black text-slate-800 font-cute">病人資訊與臨床情境</h2>
                </div>

                <!-- Patient Profile Box -->
                <div id="patient-card-container" class="bg-rose-50/70 p-3 sm:p-4 rounded-2xl border-2 border-dashed border-pink-300 relative space-y-3 sm:space-y-4">
                    <!-- Profile Header -->
                    <div class="flex items-start justify-between border-b border-pink-200 pb-3 gap-2">
                        <div class="flex items-center gap-3">
                            <div id="patient-avatar" class="w-14 h-14 sm:w-16 sm:h-16 rounded-2xl bg-gradient-to-tr from-pink-400 to-rose-500 text-white flex items-center justify-center font-bold text-3xl sm:text-4xl shadow-md border-2 border-white shrink-0">
                                👴
                            </div>
                            <div>
                                <h3 id="patient-name" class="font-black text-slate-900 text-xl sm:text-2xl">載入中...</h3>
                                <div class="flex flex-wrap items-center gap-1.5 text-xs sm:text-sm text-slate-700 font-black mt-1">
                                    <span id="patient-bed" class="bg-white px-2.5 py-0.5 rounded-md border border-pink-200 shadow-sm">床號: ---</span>
                                    <span id="patient-age-gender" class="bg-white px-2.5 py-0.5 rounded-md border border-pink-200 shadow-sm">--歲/--</span>
                                </div>
                            </div>
                        </div>
                        <span id="patient-allergy-tag" class="bg-red-100 text-red-700 text-xs px-2.5 py-1 rounded-full font-black border border-red-300 flex items-center gap-1 shadow-sm shrink-0">
                            ⚠️ 無過敏
                        </span>
                    </div>

                    <!-- Clinical Chief Complaint -->
                    <div class="space-y-3">
                        <div>
                            <span class="font-black text-rose-600 flex items-center gap-1.5 text-base sm:text-lg">
                                <i class="fa-solid fa-notes-medical"></i> 臨床診斷與主訴：
                            </span>
                            <p id="patient-diagnosis" class="text-slate-900 font-black bg-white p-3 rounded-xl border border-pink-200 mt-1.5 leading-relaxed text-sm sm:text-base shadow-sm">
                                加載中...
                            </p>
                        </div>

                        <!-- Kawaii Vitals Monitor -->
                        <div class="bg-slate-900 text-emerald-300 p-3.5 sm:p-4 rounded-2xl border-2 border-slate-700 font-mono shadow-inner">
                            <div class="text-xs sm:text-sm text-slate-400 flex justify-between items-center mb-2 font-sans font-bold">
                                <span class="font-black text-pink-300 text-sm sm:text-base"><i class="fa-solid fa-heart-pulse text-rose-400 animate-pulse mr-1"></i> 床邊即時 Monitor 數據</span>
                                <span class="bg-slate-800 text-slate-300 text-[10px] sm:text-xs px-2 py-0.5 rounded-full border border-slate-600">BEDSIDE</span>
                            </div>
                            <div class="grid grid-cols-2 gap-2 text-center">
                                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">
                                    <span class="text-slate-400 text-[11px] sm:text-xs block font-sans font-black">BP (血壓)</span>
                                    <span id="vital-bp" class="font-black text-yellow-300 text-base sm:text-xl">120/80</span> <span class="text-[10px] text-slate-400">mmHg</span>
                                </div>
                                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">
                                    <span class="text-slate-400 text-[11px] sm:text-xs block font-sans font-black">HR (心跳)</span>
                                    <span id="vital-hr" class="font-black text-emerald-300 text-base sm:text-xl">75</span> <span class="text-[10px] text-slate-400">bpm</span>
                                </div>
                                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">
                                    <span class="text-slate-400 text-[11px] sm:text-xs block font-sans font-black">RR (呼吸)</span>
                                    <span id="vital-rr" class="font-black text-cyan-300 text-base sm:text-xl">18</span> <span class="text-[10px] text-slate-400">bpm</span>
                                </div>
                                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">
                                    <span class="text-slate-400 text-[11px] sm:text-xs block font-sans font-black">Lab 檢驗值</span>
                                    <span id="vital-lab" class="font-black text-purple-300 text-sm sm:text-base">Normal</span>
                                </div>
                            </div>
                        </div>

                        <!-- Doctor MAR Order Box -->
                        <div class="bg-amber-50 p-3.5 sm:p-4 rounded-2xl border-2 border-amber-300 shadow-sm">
                            <div class="flex items-center justify-between text-amber-950 font-black mb-1.5">
                                <span class="text-base sm:text-lg flex items-center gap-1.5"><i class="fa-solid fa-file-prescription text-amber-600"></i> 醫師處方醫囑 (MAR)</span>
                                <span class="text-xs bg-amber-200 text-amber-950 px-2.5 py-0.5 rounded-full font-black border border-amber-400">STAT</span>
                            </div>
                            <div id="doctor-order-text" class="text-amber-950 font-black bg-white p-3.5 sm:p-4 rounded-xl border-2 border-amber-300 text-lg sm:text-2xl shadow-sm leading-relaxed tracking-wide">
                                載入處方內容...
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Kawaii Mascot Assistant Widget -->
                <div class="mt-4 bg-gradient-to-r from-pink-100 via-rose-100 to-purple-100 p-3.5 sm:p-4 rounded-2xl border-2 border-pink-300 flex items-center gap-3.5 shadow-sm">
                    <div id="mascot-avatar" class="text-4xl sm:text-5xl animate-bounce-gentle shrink-0">🥰</div>
                    <div class="text-sm">
                        <div class="font-black text-rose-600 flex items-center gap-1.5 text-base font-cute">
                            膠囊小護士 💊✨
                        </div>
                        <p id="mascot-tip" class="text-slate-800 font-bold mt-0.5 leading-relaxed text-sm sm:text-base">
                            點擊右側卡牌以放入配對卡槽，並確實勾選床邊安全核對項目！
                        </p>
                    </div>
                </div>
            </div>

            <!-- High-Alert Medication Safety Box -->
            <div id="high-alert-box" class="bg-amber-50/95 border-3 border-amber-500 p-4 sm:p-5 rounded-3xl shadow-md relative">
                <div class="flex items-start gap-3.5">
                    <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500 text-white flex items-center justify-center shrink-0 text-2xl sm:text-3xl shadow-md border-2 border-white font-cute">
                        ⚠️
                    </div>
                    <div class="flex-grow">
                        <h4 class="font-black text-amber-950 text-base sm:text-lg flex items-center justify-between font-cute flex-wrap gap-1">
                            <span>高警訊藥物與安全警示</span>
                        </h4>
                        <p id="high-alert-text" class="text-sm sm:text-base text-amber-900 font-bold mt-1.5 leading-relaxed">
                            本處方涉及高警訊藥物，給藥前必須落實雙人獨立核對、評估生命徵象。
                        </p>
                        <div class="mt-2.5 flex flex-wrap gap-1.5">
                            <span class="bg-white text-amber-900 text-xs sm:text-py-1 rounded-lg border border-amber-300 font-black px-2.5 py-1">雙人獨立核對</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- CENTER COLUMN: Matching Docking Station & SOP Slot Base (5 cols) -->
        <section class="lg:col-span-5 flex flex-col gap-4">
            <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-md border-3 border-teal-200 h-full flex flex-col justify-between relative">
                <div class="absolute top-0 right-0 bg-teal-600 text-white text-[11px] sm:text-xs font-black px-3 py-1 rounded-bl-2xl uppercase tracking-wider font-cute shadow-sm">
                    模組（3）配對卡槽底座
                </div>

                <div>
                    <div class="flex items-center justify-between border-b border-teal-100 pb-3 gap-2">
                        <div>
                            <h2 class="text-xl sm:text-2xl font-black text-slate-800 flex items-center gap-2 font-cute">
                                🧩 三讀五對實體卡槽配對
                            </h2>
                            <p class="text-xs sm:text-sm text-slate-600 font-bold">落實「三讀五對」標準 SOP 與卡榫防錯對合</p>
                        </div>
                    </div>

                    <!-- SOP Stepper Progress Icons -->
                    <div class="grid grid-cols-3 gap-2 my-3.5">
                        <div id="step-indicator-1" class="bg-rose-50 border-2 border-rose-400 text-rose-900 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base shadow-sm">
                            <span class="text-[10px] sm:text-xs uppercase block font-cute text-rose-600 font-bold">Step 1</span>
                            一讀：取藥 💊
                        </div>
                        <div id="step-indicator-2" class="bg-slate-50 border border-slate-200 text-slate-400 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base">
                            <span class="text-[10px] sm:text-xs uppercase block font-cute font-bold">Step 2</span>
                            二讀：機轉 🧬
                        </div>
                        <div id="step-indicator-3" class="bg-slate-50 border border-slate-200 text-slate-400 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base">
                            <span class="text-[10px] sm:text-xs uppercase block font-cute font-bold">Step 3</span>
                            三讀：床邊 🛡
                        </div>
                    </div>

                    <!-- Physical Matching Dock Base -->
                    <div class="bg-teal-50/70 p-3.5 sm:p-4 rounded-2xl border-2 border-dashed border-teal-300 space-y-3.5">
                        <div class="text-xs sm:text-base font-black text-teal-950 flex items-center justify-between">
                            <span>📦 實體卡槽底座 (Physical Dock)</span>
                            <span class="text-[10px] sm:text-xs text-teal-900 bg-teal-100 px-2.5 py-0.5 rounded-full border border-teal-300 font-black">防錯驗證中</span>
                        </div>

                        <!-- Slot 1: Drug Selection Card Slot -->
                        <div class="bg-white p-3.5 rounded-2xl border border-teal-200 relative shadow-sm">
                            <div class="flex items-center justify-between mb-1.5">
                                <span class="text-sm sm:text-base font-black text-slate-800 flex items-center gap-1.5">
                                    <span class="w-6 h-6 rounded-full bg-rose-500 text-white text-xs sm:text-sm flex items-center justify-center font-bold font-cute">1</span>
                                    目標藥物資訊卡槽 Slot
                                </span>
                                <span id="slot1-notch-label" class="text-xs sm:text-sm font-mono font-bold text-slate-400">待選擇</span>
                            </div>
                            <div id="slot-drug" class="slot-notch min-h-[80px] sm:min-h-[90px] rounded-xl p-3 flex items-center justify-center transition border-dashed text-slate-600 text-sm sm:text-base">
                                <span id="slot-drug-placeholder" class="pointer-events-none text-center font-bold text-xs sm:text-base">
                                    <i class="fa-solid fa-hand-pointer block text-xl sm:text-2xl mb-1 text-pink-400"></i>
                                    點擊右側卡牌以放入「藥物卡」
                                </span>
                            </div>
                        </div>

                        <!-- Slot 2: Mechanism Card Slot -->
                        <div class="bg-white p-3.5 rounded-2xl border border-teal-200 relative shadow-sm">
                            <div class="flex items-center justify-between mb-1.5">
                                <span class="text-sm sm:text-base font-black text-slate-800 flex items-center gap-1.5">
                                    <span class="w-6 h-6 rounded-full bg-purple-500 text-white text-xs sm:text-sm flex items-center justify-center font-bold font-cute">2</span>
                                    學理機轉與適應症配對 Slot
                                </span>
                                <span id="slot2-notch-label" class="text-xs sm:text-sm font-mono font-bold text-slate-400">待選擇</span>
                            </div>
                            <div id="slot-mechanism" class="slot-notch min-h-[80px] sm:min-h-[90px] rounded-xl p-3 flex items-center justify-center transition border-dashed text-slate-600 text-sm sm:text-base">
                                <span id="slot-mechanism-placeholder" class="pointer-events-none text-center font-bold text-xs sm:text-base">
                                    <i class="fa-solid fa-dna block text-xl sm:text-2xl mb-1 text-purple-400"></i>
                                    點擊切換頁籤選擇「學理機轉卡」
                                </span>
                            </div>
                        </div>

                        <!-- Slot 3: Bedside Check & Safety Verification Slot -->
                        <div class="bg-white p-3.5 rounded-2xl border border-teal-200 relative shadow-sm">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-sm sm:text-base font-black text-slate-800 flex items-center gap-1.5">
                                    <span class="w-6 h-6 rounded-full bg-teal-600 text-white text-xs sm:text-sm flex items-center justify-center font-bold font-cute">3</span>
                                    床邊評估與禁忌安全驗證
                                </span>
                                <span class="text-[10px] sm:text-xs font-bold text-teal-800 bg-teal-50 px-2 py-0.5 rounded border border-teal-200">必勾選</span>
                            </div>

                            <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-2.5 text-sm sm:text-base font-bold">
                                <label class="flex items-center gap-3 text-slate-900 cursor-pointer select-none hover:text-teal-700">
                                    <input type="checkbox" id="chk-patient-id" class="w-5 h-5 sm:w-6 sm:h-6 text-teal-600 rounded focus:ring-teal-400 shrink-0">
                                    <span>反覆核對病人手圈 ID 與姓名 (五對無誤)</span>
                                </label>
                                <label class="flex items-center gap-3 text-slate-900 cursor-pointer select-none hover:text-teal-700">
                                    <input type="checkbox" id="chk-vital-contraindication" class="w-5 h-5 sm:w-6 sm:h-6 text-teal-600 rounded focus:ring-teal-400 shrink-0">
                                    <span id="chk-vital-label" class="text-rose-600">給藥前評估生命徵象與禁忌數據 (HR, RR, Lab)</span>
                                </label>
                                <label class="flex items-center gap-3 text-slate-900 cursor-pointer select-none hover:text-teal-700">
                                    <input type="checkbox" id="chk-route-dose" class="w-5 h-5 sm:w-6 sm:h-6 text-teal-600 rounded focus:ring-teal-400 shrink-0">
                                    <span>給藥途徑、劑量與高風險警示標章複核</span>
                                </label>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Action Execute SOP Button -->
                <div class="mt-4 pt-2 border-t border-slate-100">
                    <button id="btn-submit-sop" class="w-full bg-gradient-to-r from-teal-500 via-emerald-500 to-teal-600 hover:from-teal-600 hover:to-emerald-700 text-white font-black py-4 px-4 rounded-2xl shadow-lg transition flex items-center justify-center gap-2 text-base sm:text-xl border-b-4 border-teal-800 btn-bouncy font-cute">
                        <i class="fa-solid fa-circle-check text-xl sm:text-2xl"></i>
                        <span>執行給藥核對與卡榫防錯驗證 ✨</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- RIGHT COLUMN: Drug Cards Deck (3 cols) -->
        <section class="lg:col-span-3 flex flex-col gap-4">
            <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-md border-3 border-amber-200 flex-grow flex flex-col relative">
                <div class="absolute top-0 right-0 bg-amber-500 text-white text-[11px] sm:text-xs font-black px-3 py-1 rounded-bl-2xl uppercase tracking-wider font-cute shadow-sm">
                    專利卡牌模組
                </div>

                <div class="mb-3">
                    <h2 class="text-xl sm:text-2xl font-black text-slate-800 flex items-center gap-2 font-cute">
                        🧬 藥物與機轉卡牌選單
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 font-bold">點擊卡片即可放入卡槽對應！</p>
                </div>

                <!-- Card Tabs Selector -->
                <div class="flex border-b-2 border-slate-200 mb-3 text-sm sm:text-base font-black">
                    <button id="tab-med-cards" class="py-2.5 border-b-4 border-rose-500 text-rose-600 flex-1 text-center font-cute text-base sm:text-lg">
                        藥物名稱卡
                    </button>
                    <button id="tab-mech-cards" class="py-2.5 border-b-4 border-transparent text-slate-400 hover:text-slate-600 flex-1 text-center font-cute text-base sm:text-lg">
                        學理機轉卡
                    </button>
                </div>

                <!-- Category Filters for Medication Diversity -->
                <div id="category-filter-bar" class="flex flex-wrap gap-1.5 mb-3">
                    <button data-cat="all" class="cat-btn bg-pink-500 text-white text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-pink-400 shadow-sm">全部</button>
                    <button data-cat="high-risk" class="cat-btn bg-slate-100 text-slate-700 hover:bg-pink-100 text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-slate-200">高風險 ⚠</button>
                    <button data-cat="cardio" class="cat-btn bg-slate-100 text-slate-700 hover:bg-pink-100 text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-slate-200">心血管 🫀</button>
                    <button data-cat="pain" class="cat-btn bg-slate-100 text-slate-700 hover:bg-pink-100 text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-slate-200">止痛 💉</button>
                    <button data-cat="abx" class="cat-btn bg-slate-100 text-slate-700 hover:bg-pink-100 text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-slate-200">抗生素 🦠</button>
                </div>

                <!-- Scrollable Cards Deck Container -->
                <div id="cards-deck-container" class="space-y-3 overflow-y-auto max-h-[480px] lg:max-h-[520px] pr-1 flex-grow">
                    <!-- Cards dynamically rendered -->
                </div>
            </div>
        </section>

    </main>


    <!-- 50 Questions Master Inspection Modal -->
    <div id="modal-review-50" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-3 sm:p-4 hidden">
        <div class="bg-white rounded-3xl max-w-5xl w-full p-4 sm:p-6 shadow-2xl border-3 border-amber-300 max-h-[90vh] flex flex-col">
            <div class="flex justify-between items-center border-b-2 border-amber-100 pb-3 shrink-0 gap-2">
                <div class="flex items-center gap-3">
                    <span class="text-3xl sm:text-4xl">📋</span>
                    <div>
                        <h3 class="font-black text-amber-950 text-lg sm:text-2xl lg:text-3xl font-cute">50題完整臨床案例與醫囑總清單</h3>
                        <p class="text-xs sm:text-sm text-slate-600 font-bold">完整過目全50個案例之醫囑、給藥途徑與機轉</p>
                    </div>
                </div>
                <button id="close-review-modal" class="text-slate-400 hover:text-rose-500 text-3xl sm:text-4xl font-bold px-2">&times;</button>
            </div>

            <div class="mt-3 mb-3 shrink-0 flex gap-2">
                <input type="text" id="review-search-input" placeholder="🔍 搜尋藥物名稱、診斷、醫囑..." class="w-full bg-amber-50/70 border-2 border-amber-300 rounded-xl px-3 sm:px-4 py-2.5 sm:py-3 text-base sm:text-lg focus:outline-none focus:ring-2 focus:ring-amber-400 font-bold">
            </div>

            <div id="review-50-container" class="overflow-y-auto flex-grow space-y-3 pr-1">
                <!-- Injected via JS -->
            </div>

            <div class="mt-4 border-t pt-3 flex justify-between items-center shrink-0">
                <span class="text-xs sm:text-sm text-slate-500 font-bold">專利教具第8組：朱芊瑜、蔡旻臻</span>
                <button id="btn-close-review-modal-2" class="bg-amber-500 hover:bg-amber-600 text-white font-black px-5 py-2.5 sm:px-6 sm:py-3 rounded-xl text-base sm:text-lg transition btn-bouncy font-cute">
                    確認關閉 🌸
                </button>
            </div>
        </div>
    </div>

    <!-- Level Selection Modal -->
    <div id="modal-level-select" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-3 sm:p-4 hidden">
        <div class="bg-white rounded-3xl max-w-4xl w-full p-4 sm:p-6 shadow-2xl border-3 border-pink-200 flex flex-col max-h-[85vh]">
            <div class="flex justify-between items-center border-b-2 border-pink-100 pb-3 shrink-0 gap-2">
                <h3 class="font-black text-rose-600 text-xl sm:text-2xl lg:text-3xl flex items-center gap-2 font-cute">
                    🎮 選擇臨床演練關卡 (全 50 關)
                </h3>
                <button id="close-level-modal" class="text-slate-400 hover:text-rose-500 text-3xl sm:text-4xl font-bold px-2">&times;</button>
            </div>
            
            <div class="mt-3 mb-3 shrink-0 flex gap-2">
                <input type="text" id="level-search-input" placeholder="🔍 搜尋病人姓名、診斷或藥物..." class="w-full bg-pink-50/70 border-2 border-pink-200 rounded-xl px-3 sm:px-4 py-2.5 sm:py-3 text-base sm:text-lg focus:outline-none focus:ring-2 focus:ring-pink-400 font-bold">
            </div>

            <div id="level-buttons-grid" class="grid grid-cols-1 md:grid-cols-2 gap-3 overflow-y-auto pr-1 flex-grow">
                <!-- Injected via JS -->
            </div>
        </div>
    </div>

    <!-- Patent Info Modal -->
    <div id="modal-patent-info" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-3 sm:p-4 hidden">
        <div class="bg-white rounded-3xl max-w-3xl w-full p-4 sm:p-6 shadow-2xl border-3 border-purple-300 max-h-[90vh] overflow-y-auto">
            <div class="flex justify-between items-center border-b pb-3 gap-2">
                <div class="flex items-center gap-2 text-purple-900 font-black text-xl sm:text-2xl font-cute">
                    <span>🏆 專利：智慧型給藥臨床決策學習教具</span>
                </div>
                <button id="close-patent-modal" class="text-slate-400 hover:text-slate-600 text-3xl sm:text-4xl font-bold">&times;</button>
            </div>

            <div class="mt-4 space-y-3 sm:space-y-4 text-sm sm:text-base text-slate-800 leading-relaxed font-bold">
                <div class="bg-purple-50 p-3.5 sm:p-4 rounded-2xl border-2 border-purple-200">
                    <h4 class="font-black text-purple-950 text-base sm:text-lg uppercase">第 8 組專利申請核心重點（朱芊瑜、蔡旻臻）</h4>
                    <p class="mt-1.5 text-purple-950 text-sm sm:text-base leading-relaxed">
                        針對外科實習護生「藥物不熟」、「三讀五對流程不熟」、「臨床判斷力不足及臨床壓力大」等困境，設計純實體防錯教具結構（符合台灣智慧財產局新型專利標準，無電子電路隱患）。
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-sm sm:text-base">
                    <div class="bg-rose-50 p-3.5 rounded-2xl border-2 border-rose-200">
                        <div class="font-black text-rose-800 mb-1">（1）模擬藥物卡牌模組</div>
                        <p class="text-slate-700 text-xs sm:text-sm">記載藥名、機轉、適應症、途徑及副作用警示，具實體幾何凹凸缺口防錯卡榫。</p>
                    </div>
                    <div class="bg-blue-50 p-3.5 rounded-2xl border-2 border-blue-200">
                        <div class="font-black text-blue-800 mb-1">（2）病人情境卡牌模組</div>
                        <p class="text-slate-700 text-xs sm:text-sm">動態記載主訴、Monitor 數據、醫師醫囑 MAR 與臨床突發環境干擾事件。</p>
                    </div>
                    <div class="bg-teal-50 p-3.5 rounded-2xl border-2 border-teal-200">
                        <div class="font-black text-teal-900 mb-1">（3）配對卡槽底座模組</div>
                        <p class="text-slate-700 text-xs sm:text-sm">設有實體卡槽與物理卡榫防錯結構，供護生落實三讀五對 SOP 與學理檢測。</p>
                    </div>
                </div>
            </div>

            <div class="mt-5 text-right border-t pt-3">
                <button id="btn-close-patent-modal-2" class="bg-purple-600 text-white font-black px-5 py-2.5 sm:px-6 sm:py-3 rounded-xl text-base sm:text-lg hover:bg-purple-700 transition btn-bouncy font-cute">
                    了解並返回 🌸
                </button>
            </div>
        </div>
    </div>

    <!-- Feedback & Result Modal -->
    <div id="modal-feedback" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-3 sm:p-4 hidden">
        <div class="bg-white rounded-3xl max-w-2xl w-full p-4 sm:p-6 shadow-2xl border-3 border-pink-200 text-center max-h-[90vh] overflow-y-auto">
            <div id="feedback-icon" class="w-16 h-16 sm:w-20 sm:h-20 rounded-3xl mx-auto flex items-center justify-center text-3xl sm:text-4xl mb-3 shadow-md">
                <!-- Icon via JS -->
            </div>
            <h3 id="feedback-title" class="text-xl sm:text-2xl lg:text-3xl font-black text-slate-800 font-cute">核對結果</h3>
            <p id="feedback-message" class="text-base sm:text-lg text-slate-800 font-bold mt-2 bg-slate-50 p-3 sm:p-4 rounded-2xl border border-slate-200 text-left leading-relaxed">
                <!-- Message via JS -->
            </p>

            <div id="feedback-pharmacology" class="mt-3.5 bg-teal-50 p-4 sm:p-5 rounded-2xl border-2 border-teal-200 text-sm sm:text-base text-teal-950 text-left hidden">
                <div class="font-black text-teal-950 text-base sm:text-lg mb-1.5"><i class="fa-solid fa-book-medical mr-2"></i> 臨床學理機轉與防錯解析：</div>
                <p id="pharmacology-text" class="leading-relaxed font-bold whitespace-pre-line text-sm sm:text-base">---</p>
                <button id="btn-view-deep-analysis" class="mt-3 text-sm sm:text-base bg-teal-600 hover:bg-teal-700 text-white px-4 py-2.5 sm:px-5 sm:py-3 rounded-xl font-black w-full transition btn-bouncy flex items-center justify-center gap-2 shadow-sm font-cute">
                    <i class="fa-solid fa-magnifying-glass"></i> 🔍 檢視本關完整臨床學理與決策解析
                </button>
            </div>

            <button id="btn-next-scenario" class="mt-4 w-full bg-rose-500 hover:bg-rose-600 text-white font-black py-3.5 sm:py-4 rounded-2xl text-base sm:text-lg transition border-b-4 border-rose-700 btn-bouncy font-cute shadow-md">
                進入下一個情境 ✨
            </button>
        </div>
    </div>

    <!-- Clinical Rationale & Analysis Modal -->
    <div id="modal-analysis-library" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-3 sm:p-4 hidden">
        <div class="bg-white rounded-3xl max-w-5xl w-full p-4 sm:p-6 shadow-2xl border-3 border-teal-300 max-h-[90vh] flex flex-col">
            <div class="flex justify-between items-center border-b-2 border-teal-100 pb-3 shrink-0 gap-2">
                <div class="flex items-center gap-3">
                    <span class="text-3xl sm:text-4xl">📖</span>
                    <div>
                        <h3 class="font-black text-teal-950 text-lg sm:text-2xl lg:text-3xl font-cute">臨床藥物與護理決策學理完整解析庫</h3>
                        <p class="text-xs sm:text-sm text-slate-600 font-bold">落實「三讀五對」、臨床數據禁忌評估與物理凹凸防錯對應</p>
                    </div>
                </div>
                <button id="close-analysis-modal" class="text-slate-400 hover:text-rose-500 text-3xl sm:text-4xl font-bold px-2">&times;</button>
            </div>

            <!-- Analysis Case Selector Tabs -->
            <div id="analysis-case-tabs" class="flex gap-2 overflow-x-auto py-3 border-b border-slate-100 text-sm font-bold shrink-0">
                <!-- Injected via JS -->
            </div>

            <!-- Analysis Content Panel -->
            <div id="analysis-content-panel" class="mt-3 overflow-y-auto flex-grow space-y-3 text-sm sm:text-base pr-1">
                <!-- Injected via JS -->
            </div>

            <div class="mt-4 border-t pt-3 flex justify-between items-center shrink-0">
                <span class="text-xs sm:text-sm text-slate-500 font-bold">專利教具第 8 組：智慧型給藥臨床決策學習系統</span>
                <button id="btn-close-analysis-modal-2" class="bg-teal-600 hover:bg-teal-700 text-white font-black px-5 py-2.5 sm:px-6 sm:py-3 rounded-xl text-base sm:text-lg transition btn-bouncy font-cute">
                    關閉解析視窗 🌸
                </button>
            </div>
        </div>
    </div>

    <!-- Graduation Summary Modal -->
    <div id="modal-summary" class="fixed inset-0 bg-slate-900/70 backdrop-blur-md z-50 flex items-center justify-center p-3 sm:p-4 hidden">
        <div class="bg-white rounded-3xl max-w-md w-full p-5 sm:p-6 shadow-2xl border-3 border-pink-300 text-center animate-bounce-gentle">
            <div class="text-5xl sm:text-6xl mb-2 sm:mb-3">🎓✨</div>
            <h3 class="text-2xl sm:text-3xl font-black text-rose-600 font-cute">恭喜完成 50 關臨床給藥實作演練！</h3>
            <p class="text-sm sm:text-base text-slate-600 font-bold mt-2">您展現了卓越的護理決策力與落實三讀五對的專業標準！</p>

            <div class="my-4 bg-rose-50 p-3 sm:p-4 rounded-2xl border-2 border-pink-200 grid grid-cols-2 gap-3 text-center">
                <div>
                    <div class="text-xs sm:text-sm text-slate-500 font-bold">總給藥正確率</div>
                    <div id="final-accuracy" class="text-2xl sm:text-3xl font-black text-rose-600 font-cute">100%</div>
                </div>
                <div>
                    <div class="text-xs sm:text-sm text-slate-500 font-bold">最終護生信心值</div>
                    <div id="final-confidence" class="text-2xl sm:text-3xl font-black text-emerald-600 font-cute">100%</div>
                </div>
            </div>

            <button id="btn-restart-final" class="w-full bg-gradient-to-r from-pink-400 to-rose-500 hover:from-pink-500 hover:to-rose-600 text-white font-black py-3.5 sm:py-4 rounded-2xl text-base sm:text-lg shadow-md border-b-4 border-rose-700 transition btn-bouncy font-cute">
                重新進行給藥技能實作 🌸
            </button>
        </div>
    </div>

    <footer class="bg-white/80 border-t border-pink-200 py-3 sm:py-4 text-center text-xs sm:text-base text-slate-700 font-bold px-3">
        專利教具第 8 組：智慧型給藥臨床決策與護理技能實作學習教具 | 著作權所有 © 2026 朱芊瑜、蔡旻臻
    </footer>

    <script>
        /* Web Audio API Sound Effects Synthesizer */
        const sound = {
            enabled: true,
            ctx: null,
            init() {
                if (!this.ctx) {
                    this.ctx = new (window.AudioContext || window.webkitAudioContext)();
                }
            },
            playPop() {
                if (!this.enabled) return;
                this.init();
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(450, this.ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(900, this.ctx.currentTime + 0.08);
                gain.gain.setValueAtTime(0.2, this.ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, this.ctx.currentTime + 0.08);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start();
                osc.stop(this.ctx.currentTime + 0.08);
            },
            playSuccess() {
                if (!this.enabled) return;
                this.init();
                const now = this.ctx.currentTime;
                [523.25, 659.25, 783.99, 1046.50].forEach((freq, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now + idx * 0.08);
                    gain.gain.setValueAtTime(0.2, now + idx * 0.08);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + idx * 0.08 + 0.2);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now + idx * 0.08);
                    osc.stop(now + idx * 0.08 + 0.2);
                });
            },
            playError() {
                if (!this.enabled) return;
                this.init();
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(180, now);
                osc.frequency.setValueAtTime(130, now + 0.1);
                gain.gain.setValueAtTime(0.25, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.25);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.25);
            }
        };

        /* 50 Complete Literature-Grounded Clinical Nursing Scenarios Dataset */
        const baseScenarios = [
            {
                id: 1,
                patient: { name: "林大明 先生", bed: "1201-1", ageGender: "58歲/男", avatar: "👴", diagnosis: "心房顫動 (Atrial Fibrillation) 併快速心室反應", vitals: { bp: "128/82", hr: "115", rr: "20", lab: "K+: 4.1 mEq/L" } },
                orderText: "Digoxin (Lanoxin) 0.25 mg IVP st!",
                correctDrugId: "drug-1",
                correctMechanismId: "mech-1",
                pharmacologyExplanation: "【Digoxin 心律控管與強心學理】\n抑制 Na+/K+-ATPase 泵，增加心肌細胞內鈣離子濃度以加強收縮力，同時興奮迷走神經減緩房室傳導。強效警示：給藥前必須聽診心尖脈 (Apical Pulse) 滿1分鐘，若 HR < 60 bpm 必須暫停給藥並通報醫師！",
                analysis: { title: "Digoxin 心房顫動強心劑量與心律評估", mechanism: "抑制 Na+/K+-ATPase 泵，增加細胞內 Ca2+ 濃度，增強心肌收縮力並延緩房室傳導", vitalsAlert: "HR < 60 bpm 或低血鉀 (K+ < 3.5) 易誘發強心劑中毒風險！", sopFocus: "給藥前務必聽診 Apical pulse 滿 1 分鐘；落實一讀藥物資訊卡與三讀五對。", education: "指導病人若出現黃綠色視、噁心嘔吐或心悸應開啟呼叫鈕告知。", patentLogic: "純實體卡槽與邏輯防錯結構對應強心藥物配對底座。" }
            },
            {
                id: 2,
                patient: { name: "陳美玲 女士", bed: "1203-2", ageGender: "45歲/女", avatar: "👩", diagnosis: "腹部手術術後第一天劇烈傷口疼痛 (VAS 8分)", vitals: { bp: "110/70", hr: "88", rr: "9", lab: "SpO2: 92%" } },
                orderText: "Morphine 5 mg IVP st (高風險管制藥物)!",
                correctDrugId: "drug-2",
                correctMechanismId: "mech-2",
                pharmacologyExplanation: "【Morphine 鴉片類鎮痛與呼吸抑制警示】\n作用於中樞神經系統 μ-鴉片受體，阻斷疼痛傳導。強效警示：呼吸次數 (RR) 低於 12 次/分或生命徵象抑制時為給藥絕對禁忌！本例病人 RR 僅 9 次/分，給藥前需高度評估！",
                analysis: { title: "Morphine 鴉片類止痛劑與呼吸抑制評估", mechanism: "選擇性結合中樞 μ-鴉片受體，阻斷上行性疼痛傳導路徑並抑制呼吸中樞", vitalsAlert: "RR < 12 次/分極度危險！可能引發致死性呼吸抑制。", sopFocus: "管制藥物雙人核對，評估 RR 與瞳孔反應；套用二讀物理卡榫。", education: "告知可能出現頭暈、便秘與嗜睡，下床需有人陪伴。", patentLogic: "純實體卡槽與邏輯防錯結構對應高風險管制藥物底座。" }
            },
            {
                id: 3,
                patient: { name: "張國華 先生", bed: "1205-1", ageGender: "62歲/男", avatar: "👨", diagnosis: "糖尿病酮酸中毒 (DKA) 併高血糖 380 mg/dL", vitals: { bp: "135/85", hr: "92", rr: "22", lab: "BS: 380 mg/dL" } },
                orderText: "Regular Insulin (RI) 10 Units SC st (高警訊藥物)!",
                correctDrugId: "drug-3",
                correctMechanismId: "mech-3",
                pharmacologyExplanation: "【Regular Insulin 短效胰島素降血糖】\n促進周邊組織對葡萄糖之吸收並抑制肝糖分解。強效警示：極高風險藥物！必須雙人核對單位 (Units) 與抽吸劑量，給藥後 30 分鐘內必須用餐以防低血糖昏迷！",
                analysis: { title: "Regular Insulin 短效降血糖與低血糖預防", mechanism: "結合細胞表面胰島素受體，促進葡萄糖進入肌肉及脂肪組織，抑制肝糖分解", vitalsAlert: "給藥前確認血糖值，避免血糖 < 70 mg/dL 發生低血糖休克。", sopFocus: "高警訊藥物雙人核對抽吸針筒 U-100 刻度；落實三讀五對。", education: "指導低血糖症狀（冒冷汗、手抖、心悸），隨身備有方糖。", patentLogic: "純實體卡槽與邏輯防錯結構對應高警訊內分泌藥物。" }
            },
            {
                id: 4,
                patient: { name: "黃淑芬 女士", bed: "1208-2", ageGender: "50歲/女", avatar: "👵", diagnosis: "深靜脈血栓 (DVT) 併肺栓塞預防", vitals: { bp: "122/78", hr: "80", rr: "18", lab: "aPTT: 85s (過高)" } },
                orderText: "Heparin 5000 Units SC q12h (高警訊抗凝血)!",
                correctDrugId: "drug-4",
                correctMechanismId: "mech-4",
                pharmacologyExplanation: "【Heparin 未分級肝素抗凝血劑】\n結合抗凝血酶 III (AT-III)，加速滅活凝血因子 Xa 與 IIa。強效警示：給藥前必須核對 aPTT 數值（正常對照 1.5-2.5 倍），若 aPTT 已經過度延長 (85s) 有急性出血危險！",
                analysis: { title: "Heparin 抗凝血治療與 Bleeding 評估", mechanism: "結合抗凝血酶 III (AT-III)，加速滅活凝血因子 Xa 與 IIa，阻斷血栓形成", vitalsAlert: "aPTT > 正常值 2.5 倍或出現血尿、牙齦出血需立即通報！", sopFocus: "腹部皮下注射勿按摩，避免血腫；雙人核對高警訊標章。", education: "教導使用軟毛刷牙、觀察糞便是否變黑或皮下瘀青。", patentLogic: "純實體卡槽與邏輯防錯結構對應抗凝血高風險藥物。" }
            },
            {
                id: 5,
                patient: { name: "王小明 先生", bed: "1210-1", ageGender: "35歲/男", avatar: "👦", diagnosis: "耐藥性金黃色葡萄球菌 (MRSA) 感染", vitals: { bp: "118/74", hr: "84", rr: "16", lab: "BUN/Cr: 45/2.8" } },
                orderText: "Vancomycin 1g IV gtt q12h (紅人症與腎毒性)!",
                correctDrugId: "drug-5",
                correctMechanismId: "mech-5",
                pharmacologyExplanation: "【Vancomycin 糖勝肽類抗生素】\n抑制細菌細胞壁肽聚糖合成。強效警示：靜脈滴注速度不可少於 60 分鐘，過快會引發組織胺釋放致「紅人症候群」，且需監測 Renal function (BUN/Cr)！",
                analysis: { title: "Vancomycin 抗生素與紅人症候群預防", mechanism: "結合細菌細胞壁 D-Ala-D-Ala 末端，阻斷肽聚糖交叉連結以引發細菌裂解", vitalsAlert: "腎功能不全 (Cr 升高) 易蓄積毒性；滴注過快致低血壓及紅疹。", sopFocus: "靜脈滴注至少 60 分鐘以上；抽血監測谷濃度 (Trough level)。", education: "告知滴注時若皮膚發紅發癢或胸悶應立即通知護理師。", patentLogic: "純實體卡槽與邏輯防錯結構對應抗生素特定卡槽。" }
            },
            {
                id: 6,
                patient: { name: "李秀英 女士", bed: "1212-3", ageGender: "71歲/女", avatar: "👵", diagnosis: "急性心臟衰竭併嚴重肺水腫", vitals: { bp: "160/95", hr: "98", rr: "26", lab: "K+: 3.1 mEq/L (低血鉀)" } },
                orderText: "Furosemide (Lasix) 40 mg IVP st!",
                correctDrugId: "drug-6",
                correctMechanismId: "mech-6",
                pharmacologyExplanation: "【Furosemide 環利尿劑與電解質流失】\n抑制亨利氏環粗上升支 Na+/K+/2Cl- 共轉運體。強效警示：會造成嚴重低血鉀 (K+ < 3.5 mEq/L)，需密切評估鉀離子與血壓下降！",
                analysis: { title: "Furosemide 亨利氏環利尿劑與低血鉀風險", mechanism: "阻斷亨利氏環粗上升支 Na+/K+/2Cl- 共轉運體，促進鈉離子與大量水分排出", vitalsAlert: "低血鉀 (K+ < 3.5) 易致心律不整；留意姿位性低血壓。", sopFocus: "評估 I/O 尿量、每日體重與電解質；落實卡榫防錯配對。", education: "教導下床動作宜緩慢，多補充高鉀食物（如香蕉、橘子）。", patentLogic: "純實體卡槽與邏輯防錯結構對應利尿劑卡槽底座。" }
            },
            {
                id: 7,
                patient: { name: "趙健銘 先生", bed: "1215-1", ageGender: "64歲/男", avatar: "👨", diagnosis: "高血壓併冠狀動脈疾病 (CAD)", vitals: { bp: "152/92", hr: "52", rr: "16", lab: "ECG: Normal Sinus" } },
                orderText: "Metoprolol (Betaloc) 50 mg PO bid!",
                correctDrugId: "drug-7",
                correctMechanismId: "mech-7",
                pharmacologyExplanation: "【Metoprolol β1-受體阻斷劑】\n選擇性阻斷心臟 β1 受體，降低心跳速率、心輸出量與血壓。強效警示：給藥前 HR < 60 bpm 為禁忌症！本例病人 HR 僅 52 bpm，給藥需暫停通報！",
                analysis: { title: "Metoprolol β-Blocker 心律與降壓評估", mechanism: "選擇性阻斷心臟 β1-受體，降低心跳速率、心輸出量與心肌耗氧量", vitalsAlert: "HR < 60 bpm 或 systolic BP < 90 mmHg 應暫緩給藥。", sopFocus: "測量完整1分鐘心跳與血壓;確認物理防錯對合。", education: "告知不可自行突然停藥，以免引發反彈性高血壓或心絞痛。", patentLogic: "純實體卡槽與邏輯防錯結構對應心血管控制藥物。" }
            },
            {
                id: 8,
                patient: { name: "孫佩琪 女士", bed: "1218-2", ageGender: "29歲/女", avatar: "👩", diagnosis: "骨科手術術後中度疼痛 (VAS 6分)", vitals: { bp: "116/72", hr: "82", rr: "18", lab: "Normal" } },
                orderText: "Tramadol 50 mg IVP st!",
                correctDrugId: "drug-8",
                correctMechanismId: "mech-8",
                pharmacologyExplanation: "【Tramadol 雙重機制弱鴉片止痛劑】\n結合 μ-鴉片受體並抑制 Serotonin 及 Norepinephrine 再攝取。警示：可能誘發噁心嘔吐、頭暈及癲癇發作，靜脈注射速度宜慢！",
                analysis: { title: "Tramadol 中樞止痛劑與副作用處置", mechanism: "微弱結合 μ-鴉片受體，並抑制血清素 (5-HT) 與去甲腎上腺素 (NE) 再攝取", vitalsAlert: "有癲癇病史者慎用；注射過快易致嚴重頭暈與噁心。", sopFocus: "稀釋後緩慢靜脈注射；核對病人手圈與三讀五對。", education: "提醒注射後躺床休息，避免突然起身致頭暈跌倒。", patentLogic: "純實體卡槽與邏輯防錯結構對應鎮靜止痛卡槽。" }
            },
            {
                id: 9,
                patient: { name: "周文傑 先生", bed: "1220-1", ageGender: "53歲/男", avatar: "👨", diagnosis: "內視鏡檢查前焦慮與鎮靜需求", vitals: { bp: "130/84", hr: "86", rr: "14", lab: "Normal" } },
                orderText: "Midazolam (Dormicum) 2.5 mg IVP st (管制藥)!",
                correctDrugId: "drug-9",
                correctMechanismId: "mech-9",
                pharmacologyExplanation: "【Midazolam 短效 BZD 鎮靜安眠藥】\n增強 GABAA 受體抑制作用，具鎮靜、抗焦慮與順行性失憶作用。強效警示：密切監測呼吸抑制與低血壓，備妥解毒劑 Flumazenil！",
                analysis: { title: "Midazolam 短效 BZD 鎮靜與安全防護", mechanism: "結合 GABAA 受體，增加氯離子內流致神經元過極化，具鎮靜與順行性失憶作用", vitalsAlert: "隨時監測呼吸頻率與 SpO2，防範呼吸暫停危險。", sopFocus: "管制藥雙人核對，準備急救甦醒球與 Flumazenil。", education: "告知檢查後可能會有暫時性記憶斷片，當日禁止駕車。", patentLogic: "純實體卡槽與邏輯防錯結構對應管制鎮靜卡槽。" }
            },
            {
                id: 10,
                patient: { name: "吳志強 先生", bed: "1222-1", ageGender: "68歲/男", avatar: "👴", diagnosis: "嚴重低血鉀症 (Serum K+: 2.6 mEq/L)", vitals: { bp: "112/68", hr: "72", rr: "16", lab: "K+: 2.6 mEq/L" } },
                orderText: "KCl 20 mEq in N/S 500 mL IV gtt (嚴禁 IV Bolus)!",
                correctDrugId: "drug-10",
                correctMechanismId: "mech-10",
                pharmacologyExplanation: "【Potassium Chloride 高警訊電解質】\n補充體內鉀離子。絕對致死禁忌：嚴禁直接靜脈推注 (IV Push)！必須充分稀釋後經幫浦慢速滴注（速率 < 10-20 mEq/hr），否則會致心臟驟停！",
                analysis: { title: "Potassium Chloride 高警訊電解質安全補充", mechanism: "補充細胞內重要陽離子 K+，維持細胞膜靜止電位、神經傳導與心肌收縮平衡", vitalsAlert: "絕對禁止 IV Push！否則致致死性心室顫動 (VF)！", sopFocus: "雙人核對稀釋濃度與滴速泵幫浦設定；確認防錯結構。", education: "告訴家屬高濃度鉀離子注射點滴若有血管刺痛需告知。", patentLogic: "純實體卡槽與邏輯防錯結構對應高警訊電解質卡槽。" }
            }
        ];

        /* Additional 40 Literature-Grounded Clinical Scenario Templates */
        const additionalScenarioItems = [
            { name: "Cefazolin (Ancef)", route: "IVP", title: "Cefazolin 預防性抗生素與過敏試驗", mech: "競爭性抑制肽聚糖轉胜酶，阻止細菌細胞壁合成致細胞壁缺損爆裂", alert: "詢問 Penicillin/Cephalosporin 過敏史；觀察皮疹或過敏性休克。" },
            { name: "Amiodarone (Cordarone)", route: "IV gtt", title: "Amiodarone III類抗心律不整與低血壓", mech: "阻斷心肌細胞鉀離子通道 (III類)，延長動作電位時間與不反應期，穩定心律", alert: "連續監測心電圖 (QT 延長) 與血壓下降風險；專用幫浦滴注。" },
            { name: "Dopamine", route: "IV gtt", title: "Dopamine 升壓強心與劑量階梯效應", mech: "劑量依賴性刺激 Dopamine、β1 及 α1 受體，增加心肌收縮力與升壓", alert: "連續監測 BP 與 HR，防範藥物外滲致組織缺血壞死。" },
            { name: "Nitroglycerin (NTG)", route: "SL", title: "Nitroglycerin 冠狀動脈擴張與姿位低血壓", mech: "於血管平滑肌釋放一氧化氮 (NO)，擴張靜脈及冠狀動脈，降低心臟前後負荷", alert: "SBP < 90 mmHg 禁忌！採坐姿含服（每 5 分鐘 1 顆至多 3 顆）。" },
            { name: "Enalapril", route: "PO", title: "Enalapril ACEI 降壓與乾咳血管水腫", mech: "抑制血管收縮素轉化酶 (ACE)，減少 Angiotensin II 生成，降低血管阻力與血壓", alert: "監測 K+ 離子（防高血鉀）與血壓過度下降；留意無痰乾咳。" },
            { name: "Amlodipine (Norvasc)", route: "PO", title: "Amlodipine CCB 降壓與周邊水腫評估", mech: "阻斷血管平滑肌 L-型鈣離子通道，鬆弛周邊小動脈平滑肌，降低血壓", alert: "觀察有無下肢水腫與姿位性低血壓；切勿與葡萄柚汁同服。" },
            { name: "Propofol (Diprivan)", route: "IV gtt", title: "Propofol 短效靜脈麻醉與無菌操作", mech: "正向調節 GABAA 受體，使氯離子通道開放時間延長，快速誘發中樞鎮靜與麻醉", alert: "生命徵象 BP 下降與呼吸暫停高風險！開瓶 12 小時內用畢。" },
            { name: "Norepinephrine (Levophed)", route: "IV gtt", title: "Norepinephrine α-受體血管收縮升壓", mech: "強效刺激 α1-受體引起周邊血管劇烈收縮，並微弱刺激 β1 受體提升平均動脈壓 (MAP)", alert: "防範藥物外滲致組織壞死；需經 Central line 給藥維持 MAP > 65。" },
            { name: "Gentamicin", route: "IV gtt", title: "Gentamicin 耳毒性與腎毒性監測", mech: "不可逆結合細菌 30S 核糖體次單元，干擾 mRNA 轉譯，導致蛋白質合成錯誤與細胞死亡", alert: "監測 Peak/Trough 濃度、腎功能 Cr 及耳鳴眩暈症狀。" },
            { name: "Ketorolac (Toradol)", route: "IVP", title: "Ketorolac NSAID 止痛與腸胃道出血風險", mech: "競爭性抑制 COX-1/COX-2 酶，阻斷前列腺素 (PGE2) 合成，產生強效解熱鎮痛抗發炎", alert: "連續使用不可超過 5 天；評估胃潰瘍、黑便及腎功能不全。" },
            { name: "Warfarin (Coumadin)", route: "PO", title: "Warfarin 抗凝血治療與 INR 數據監測", mech: "抑制維生素 K 環氧化物還原酶 (VKORC1)，干擾凝血因子 II, VII, IX, X 於肝臟之合成", alert: "給藥前必核對 INR 數值；觀察有無牙齦出血、皮下紫斑或血尿。" },
            { name: "Atropine", route: "IVP", title: "Atropine 急救提升心率與口乾症狀", mech: "競爭性阻斷心臟 M2 毒蕈鹼受體，解除迷走神經對心臟之抑制，提升心率", alert: "適用於心跳過緩 (HR < 50 bpm)；靜脈快速推注，注意尿滯留。" },
            { name: "Clopidogrel (Plavix)", route: "PO", title: "Clopidogrel 冠狀動脈支架術後抗血小板", mech: "不可逆結合血小板 P2Y12 ADP 受體，阻斷 ADP 誘發之 Glycoprotein IIb/IIIa 複合體活化", alert: "評估皮膚紫斑、血尿及黑便；手術前 5-7 天需依醫囑停藥。" },
            { name: "Hydrocortisone", route: "IVP", title: "Hydrocortisone 類固醇抗發炎與血糖監測", mech: "結合細胞質糖皮質素受體，抑制發炎介質與細胞因子釋放，發揮強效抗發炎及免疫抑制", alert: "監測血糖升高等副作用；不可突然停藥或擅自變更劑量。" },
            { name: "Levofloxacin (Levaquin)", route: "IV gtt", title: "Levofloxacin 抗生素與肌腱炎警示", mech: "抑制細菌 DNA 旋轉酶 (DNA Gyrase) 與拓補異構酶 IV，阻斷 DNA 複製與轉錄", alert: "留意 QT 延長與肌腱疼痛（阿基里斯肌腱炎）；靜脈滴注至少 60 分鐘。" },
            { name: "Propylthiouracil (PTU)", route: "PO", title: "PTU 甲狀腺亢進與顆粒性白血球缺乏症", mech: "抑制甲狀腺過氧化酶 (TPO)，阻斷碘離子有機化與偶聯，並抑制外周 T4 轉化為 T3", alert: "觀察有無發燒、喉嚨痛等顆粒性白血球缺乏症之早期感染徵象。" },
            { name: "Bisacodyl (Dulcolax)", route: "PO", title: "Bisacodyl 便秘治療與腸溶錠服用禁忌", mech: "直接刺激大腸黏膜肌層神經叢，增強腸道蠕動，並促進水分與電解質分泌進入腸腔", alert: "整錠吞服不可咬碎；切勿與牛奶或抗酸藥同時服用。" },
            { name: "Spironolactone (Aldactone)", route: "PO", title: "Spironolactone 保鉀利尿與高血鉀防範", mech: "競爭性拮抗遠端腎小管醛固酮 (Aldosterone) 受體，抑制 Na+ 重吸收並保留 K+", alert: "密切監測血清 K+ 數值（防高血鉀 K+ > 5.0 mEq/L）；核對尿量。" },
            { name: "Haloperidol (Haldol)", route: "IVP", title: "Haloperidol 譫妄躁動與錐體外症候群 (EPS)", mech: "阻斷中樞邊緣系統及紋狀體多巴胺 D2 受體，改善幻覺妄想與急性譫妄躁動", alert: "留意肌肉僵硬、靜坐不能 (EPS) 及心電圖 QT 延長風險。" },
            { name: "Acetaminophen (Scanol)", route: "PO", title: "Acetaminophen 退燒止痛與肝毒性上限", mech: "抑制中樞神經系統前列腺素 (PG) 合成，提高痛覺閾值並作用於下視丘體溫調節中樞", alert: "每日最大劑量限制 4000 mg；核對重複含同成分之複方藥。" },
            { name: "Esomeprazole (Nexium)", route: "PO", title: "Esomeprazole PPI 胃酸抑制與潰瘍預防", mech: "專一性不可逆結合胃壁細胞 H+/K+-ATPase 幫浦，阻斷胃酸分泌之最終步驟", alert: "飯前 30 分鐘服用效果最佳；評估胃灼熱感與腹痛改善。" },
            { name: "Phenytoin (Dilantin)", route: "IVP", title: "Phenytoin 抗癲癇與靜脈推注稀釋禁忌", mech: "阻斷神經元膜電位敏感型鈉離子通道,減少高頻重複放電,穩定癲癇病灶", alert: "僅能以 N/S 稀釋且推注速率 < 50 mg/min，嚴禁用 G5W 稀釋！" },
            { name: "Lorazepam (Ativan)", route: "IVP", title: "Lorazepam 焦慮癲癇與呼吸抑制護理", mech: "異位結合 GABAA 受體，增加氯離子通道開啟頻率，抑制神經過度興奮與痙攣", alert: "管制藥雙人核對；留意過度鎮靜、嗜睡與呼吸速率抑制。" },
            { name: "Metoclopramide (Primperan)", route: "IVP", title: "Metoclopramide 止吐與錐體外反應 (EPS)", mech: "阻斷中樞嘔吐區 (CTZ) D2 受體，並興奮腸道 5-HT4 受體，促進胃排空與腸蠕動", alert: "靜脈慢速推注 1-2 分鐘；注意急性肌張力不全、眼球上吊。" },
            { name: "Ceftriaxone (Rocephin)", route: "IVP", title: "Ceftriaxone 廣效抗生素與鈣離子沉澱禁忌", mech: "結合青黴素結合蛋白 (PBPs)，阻斷細菌細胞壁肽聚糖合成，具廣效殺菌作用", alert: "評估過敏反應；嚴禁與含鈣輸液 (如 Ringer's) 混合以防沉澱！" },
            { name: "Salbutamol (Ventolin)", route: "Inh", title: "Ventolin 支氣管擴張與心悸手抖副作用", mech: "選擇性興奮支氣管平滑肌 β2-受體，增加細胞內 cAMP，促進支氣管平滑肌鬆弛", alert: "評估喘鳴音 (Wheezing) 改善程度；告知吸藥後輕微心悸手抖。" },
            { name: "Nifedipine (Adalat)", route: "PO", title: "Nifedipine 降壓與反射性心跳過速警示", mech: "阻斷血管平滑肌鈣離子內流，鬆弛血管降低血壓（嚴禁咬碎或舌下含服）", alert: "嚴禁咬碎舌下含服！以免致急性低血壓或腦缺血發作。" },
            { name: "Oxytocin (Pitocin)", route: "IV gtt", title: "Oxytocin 催產素與子宮強直收縮監測", mech: "興奮子宮平滑肌催產素受體，引發細胞內鈣離子釋放，促進節律性子宮收縮", alert: "連續監測子宮收縮頻率、強度及胎兒心音 (FHR)；幫浦控制。" },
            { name: "Magnesium Sulfate", route: "IV gtt", title: "Magnesium Sulfate 硫酸鎂與鎂中毒膝反射", mech: "阻斷運動神經終板乙醯膽鹼釋放，降低中樞神經興奮性，預防子癇症抽搐", alert: "每小時評估深腱反射 (DTR)、呼吸速率 (RR > 16) 及每小時尿量。" },
            { name: "Calcium Gluconate", route: "IVP", title: "Calcium Gluconate 鎂中毒解毒與心律監測", mech: "補充外源性鈣離子，直接拮抗高血鉀對心肌細胞膜之電位毒性，並為鎂中毒解毒劑", alert: "靜脈推注速度宜慢，監測 HR 防止心律過緩或心臟停搏。" },
            { name: "Hydralazine", route: "IVP", title: "Hydralazine 血管擴張與反射性心悸", mech: "直接鬆弛小動脈平滑肌，降低周邊血管阻力與心臟後負荷以快速降低血壓", alert: "密切監測血壓下降幅度與心跳速率；靜脈慢速推注。" },
            { name: "Dexamethasone", route: "IVP", title: "Dexamethasone 抗發炎與血糖體液蓄積", mech: "強效結合糖皮質受體，抑制血管通透性與發炎因子，減輕腦水腫與嚴重過敏", alert: "監測血糖、血壓及有無腸胃道潰瘍出血黑便徵象。" },
            { name: "Ampicillin/Sulbactam (Unasyn)", route: "IVP", title: "Unasyn 複方抗生素與皮膚過敏核對", mech: "Ampicillin 殺滅細菌，Sulbactam 不可逆抑制 β-內醯胺酶以保護 Ampicillin 效能", alert: "給藥前核對 PST 皮膚過敏試驗結果與三讀五對。" },
            { name: "Ondansetron (Zofran)", route: "IVP", title: "Ondansetron 術後化療止吐與心律監測", mech: "選擇性阻斷中樞嘔吐化學感受區 (CTZ) 及周邊迷走神經末梢之 5-HT3 受體", alert: "靜脈緩慢推注 2-5 分鐘；評估心電圖 QT 延長與頭痛。" },
            { name: "Pantoprazole (Controloc)", route: "IV gtt", title: "Pantoprazole IV 質子幫浦阻斷與給藥護理", mech: "抑制胃壁細胞質子幫浦，用於消化道出血急性期及壓力性潰瘍預防", alert: "觀察嘔血、便血改善徵象；靜脈慢速推注或持續滴注。" },
            { name: "Enoxaparin (Lovenox)", route: "SC", title: "Enoxaparin LMWH 皮下注射與氣泡保留", mech: "選擇性結合抗凝血酶 III (AT-III)，強效滅活凝血因子 Xa，預防深靜脈血栓", alert: "腹部皮下注射，預充針筒氣泡切勿排掉！注射後勿捏揉。" },
            { name: "Epinephrine (Adrenaline)", route: "IM", title: "Epinephrine 過敏性休克與大腿外側 IM 注射", mech: "強效興奮 α1, β1, β2 受體，收縮血管、提升心率及舒張支氣管（過敏休克首選）", alert: "急救時連續監測 BP、HR 及 SpO2；過敏休克首選大腿外側 IM 注射！" },
            { name: "Lidocaine", route: "IVP", title: "Lidocaine 心室性心律不整與中樞毒性", mech: "阻斷心肌細胞電位敏感型鈉離子通道 (Ib類)，縮短動作電位時間，抑制心室性心律不整", alert: "觀察有無言語不清、頭暈、耳鳴或抽搐等 CNS 毒性症狀。" },
            { name: "Succinylcholine", route: "IVP", title: "Succinylcholine 插管肌鬆與惡性高熱警示", mech: "持久結合運動終板 N2 膽鹼受體，引發持續去極化，致骨骼肌麻痺與鬆弛", alert: "密切監測血鉀 (K+ 升高風險) 與體溫（惡性高熱 Malignant Hyperthermia）。" },
            { name: "Piperacillin/Tazobactam (Tazocin)", route: "IV gtt", title: "Tazocin 廣效抗生素與延長滴注護理", mech: "Piperacillin 殺滅綠膿桿菌等革蘭氏陰性菌，Tazobactam 滅活 β-內醯胺酶破壞", alert: "採 3-4 小時延長靜脈滴注以提高藥效學；核對過敏史。" }
        ];

        // Construct complete 50 scenarios array
        const scenarios = [...baseScenarios];
        let scenarioCount = 11;
        additionalScenarioItems.forEach(item => {
            if (scenarioCount <= 50) {
                scenarios.push({
                    id: scenarioCount,
                    patient: {
                        name: `臨床案例 #${scenarioCount} 病人`,
                        bed: `${1200 + scenarioCount}-${(scenarioCount % 2) + 1}`,
                        ageGender: `${20 + (scenarioCount * 3) % 60}歲/${scenarioCount % 2 === 0 ? '男' : '女'}`,
                        avatar: scenarioCount % 2 === 0 ? '👨' : '👩',
                        diagnosis: `臨床演練案例 #${scenarioCount}：${item.title}`,
                        vitals: {
                            bp: `${110 + (scenarioCount % 35)}/${70 + (scenarioCount % 20)}`,
                            hr: `${60 + (scenarioCount * 2) % 45}`,
                            rr: `${14 + (scenarioCount % 8)}`,
                            lab: "Lab Normal"
                        }
                    },
                    orderText: `${item.name} ${5 * ((scenarioCount % 4) + 1)} mg ${item.route} st!`,
                    correctDrugId: `drug-${scenarioCount}`,
                    correctMechanismId: `mech-${scenarioCount}`,
                    pharmacologyExplanation: `【${item.name} 臨床藥理與護理處置】\n${item.mech}\n【臨床警戒】${item.alert}`,
                    analysis: {
                        title: item.title,
                        mechanism: item.mech,
                        vitalsAlert: item.alert,
                        sopFocus: "落實一讀藥物卡、二讀機轉防錯對合與三讀五對核對。",
                        education: "向病人及家屬說明藥物治療目的與潛在不良反應。",
                        patentLogic: `物理防錯卡榫: Type-${String.fromCharCode(65 + (scenarioCount % 6))} 幾何構造`
                    }
                });
                scenarioCount++;
            }
        });

        // Global State
        let currentScenarioIdx = 0;
        let score = 100;
        let confidence = 100;
        let selectedDrugCard = null;
        let selectedMechCard = null;
        let currentActiveTab = 'med';
        let currentCategoryFilter = 'all';

        function shuffleArray(array) {
            const arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        function getMedCardsDatabase() {
            return scenarios.map(sc => {
                let cat = 'all';
                if (sc.orderText.includes('Morphine') || sc.orderText.includes('Tramadol') || sc.orderText.includes('Midazolam') || sc.orderText.includes('Ketorolac') || sc.orderText.includes('Acetaminophen') || sc.orderText.includes('Ondansetron')) cat = 'pain';
                else if (sc.orderText.includes('Digoxin') || sc.orderText.includes('NTG') || sc.orderText.includes('Metoprolol') || sc.orderText.includes('Amlodipine') || sc.orderText.includes('Amiodarone') || sc.orderText.includes('Enalapril') || sc.orderText.includes('Clopidogrel')) cat = 'cardio';
                else if (sc.orderText.includes('Ancef') || sc.orderText.includes('Vancomycin') || sc.orderText.includes('Gentamicin') || sc.orderText.includes('Ceftriaxone') || sc.orderText.includes('Levofloxacin') || sc.orderText.includes('Tazocin')) cat = 'abx';
                else cat = 'high-risk';

                let rawName = sc.orderText.split('!')[0];

                return {
                    id: sc.correctDrugId,
                    name: rawName,
                    category: cat,
                    route: sc.orderText.includes('IVP') ? 'IVP 靜脈推注' : (sc.orderText.includes('PO') ? 'PO 口服' : (sc.orderText.includes('SC') ? 'SC 皮下注射' : 'IV 滴注/其他')),
                    highRisk: sc.orderText.includes('高風險') || sc.orderText.includes('高警訊') || sc.orderText.includes('管制')
                };
            });
        }

        function getMechCardsDatabase() {
            return scenarios.map(sc => {
                return {
                    id: sc.correctMechanismId,
                    title: sc.analysis.mechanism
                };
            });
        }

        function selectDrugCard(card) {
            selectedDrugCard = card;
            sound.playPop();

            const slotDrug = document.getElementById('slot-drug');
            slotDrug.innerHTML = `
                <div class="bg-rose-100 border-2 border-rose-400 text-rose-950 p-3 rounded-xl w-full flex items-center justify-between font-bold animate-pulse shadow-sm">
                    <div class="flex items-center gap-2.5">
                        <span class="text-2xl sm:text-3xl">💊</span>
                        <div>
                            <div class="text-base sm:text-lg font-black font-cute">${card.name}</div>
                            <div class="text-xs sm:text-sm text-rose-800 font-bold">${card.route}</div>
                        </div>
                    </div>
                    <button onclick="event.stopPropagation(); deselectDrugCard();" class="text-rose-600 hover:text-rose-800 text-base bg-white rounded-full w-7 h-7 flex items-center justify-center shadow">✕</button>
                </div>
            `;
            document.getElementById('slot1-notch-label').textContent = "已選擇";
            document.getElementById('slot1-notch-label').className = "text-xs sm:text-sm font-bold text-emerald-600 font-mono";

            document.getElementById('step-indicator-1').className = "bg-emerald-50 border-2 border-emerald-500 text-emerald-900 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base shadow-sm";
            document.getElementById('step-indicator-2').className = "bg-purple-50 border-2 border-purple-400 text-purple-900 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base";
        }

        function deselectDrugCard() {
            selectedDrugCard = null;
            const slotDrug = document.getElementById('slot-drug');
            slotDrug.innerHTML = `
                <span id="slot-drug-placeholder" class="pointer-events-none text-center font-bold text-xs sm:text-base">
                    <i class="fa-solid fa-hand-pointer block text-xl sm:text-2xl mb-1 text-pink-400"></i>
                    點擊右側卡牌以放入「藥物卡」
                </span>
            `;
            document.getElementById('slot1-notch-label').textContent = "待選擇";
            document.getElementById('slot1-notch-label').className = "text-xs sm:text-sm font-mono font-bold text-slate-400";
            document.getElementById('step-indicator-1').className = "bg-rose-50 border-2 border-rose-400 text-rose-900 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base";
        }

        function selectMechCard(mech) {
            selectedMechCard = mech;
            sound.playPop();

            const slotMech = document.getElementById('slot-mechanism');
            slotMech.innerHTML = `
                <div class="bg-purple-100 border-2 border-purple-400 text-purple-950 p-3 rounded-xl w-full flex items-center justify-between font-bold animate-pulse shadow-sm">
                    <div class="flex items-center gap-2.5">
                        <span class="text-2xl sm:text-3xl">🧬</span>
                        <div class="text-xs sm:text-sm font-bold leading-relaxed line-clamp-2">${mech.title}</div>
                    </div>
                    <button onclick="event.stopPropagation(); deselectMechCard();" class="text-purple-700 hover:text-purple-900 text-base bg-white rounded-full w-7 h-7 flex items-center justify-center shadow shrink-0 ml-1">✕</button>
                </div>
            `;
            document.getElementById('slot2-notch-label').textContent = "已選擇";
            document.getElementById('slot2-notch-label').className = "text-xs sm:text-sm font-bold text-emerald-600 font-mono";

            document.getElementById('step-indicator-2').className = "bg-emerald-50 border-2 border-emerald-500 text-emerald-900 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base shadow-sm";
            document.getElementById('step-indicator-3').className = "bg-teal-50 border-2 border-teal-400 text-teal-900 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base";
        }

        function deselectMechCard() {
            selectedMechCard = null;
            const slotMech = document.getElementById('slot-mechanism');
            slotMech.innerHTML = `
                <span id="slot-mechanism-placeholder" class="pointer-events-none text-center font-bold text-xs sm:text-base">
                    <i class="fa-solid fa-dna block text-xl sm:text-2xl mb-1 text-purple-400"></i>
                    點擊切換頁籤選擇「學理機轉卡」
                </span>
            `;
            document.getElementById('slot2-notch-label').textContent = "待選擇";
            document.getElementById('slot2-notch-label').className = "text-xs sm:text-sm font-mono font-bold text-slate-400";
            document.getElementById('step-indicator-2').className = "bg-slate-50 border border-slate-200 text-slate-400 p-2.5 sm:p-3.5 rounded-2xl text-center transition font-black text-xs sm:text-base";
        }

        function loadScenario(idx) {
            if (idx < 0 || idx >= scenarios.length) return;
            currentScenarioIdx = idx;
            selectedDrugCard = null;
            selectedMechCard = null;

            const sc = scenarios[currentScenarioIdx];

            document.getElementById('current-level-badge').textContent = `關卡 ${currentScenarioIdx + 1}/50`;

            document.getElementById('patient-avatar').textContent = sc.patient.avatar || '👵';
            document.getElementById('patient-name').textContent = sc.patient.name;
            document.getElementById('patient-bed').textContent = `床號: ${sc.patient.bed}`;
            document.getElementById('patient-age-gender').textContent = sc.patient.ageGender;
            document.getElementById('patient-diagnosis').textContent = sc.patient.diagnosis;

            document.getElementById('vital-bp').textContent = sc.patient.vitals.bp;
            document.getElementById('vital-hr').textContent = sc.patient.vitals.hr;
            document.getElementById('vital-rr').textContent = sc.patient.vitals.rr;
            document.getElementById('vital-lab').textContent = sc.patient.vitals.lab;

            document.getElementById('doctor-order-text').textContent = sc.orderText;

            document.getElementById('chk-patient-id').checked = false;
            document.getElementById('chk-vital-contraindication').checked = false;
            document.getElementById('chk-route-dose').checked = false;

            const alertBoxText = document.getElementById('high-alert-text');
            alertBoxText.textContent = `【高警訊與用藥安全須知】${sc.analysis.vitalsAlert}`;

            document.getElementById('mascot-avatar').textContent = "🥰";
            document.getElementById('mascot-tip').textContent = "小護士提示：右側卡牌已專注於藥物名稱與機轉對應，請核對左側高警訊注意事項！";

            deselectDrugCard();
            deselectMechCard();
            renderCardsDeck();
        }

        function submitSOPCheck() {
            const sc = scenarios[currentScenarioIdx];

            if (!selectedDrugCard) {
                sound.playError();
                showFeedbackModal(false, "缺一步驟：請先選擇藥物卡", "請從右側藥物卡牌區挑選與 MAR 處方符合的標的藥物卡牌！");
                return;
            }

            if (!selectedMechCard) {
                sound.playError();
                showFeedbackModal(false, "缺一步驟：請選擇學理機轉卡", "請點擊「學理機轉卡」頁籤，選取該藥物正確的藥理學作用機轉與適應症！");
                return;
            }

            const chk1 = document.getElementById('chk-patient-id').checked;
            const chk2 = document.getElementById('chk-vital-contraindication').checked;
            const chk3 = document.getElementById('chk-route-dose').checked;

            if (!chk1 || !chk2 || !chk3) {
                sound.playError();
                showFeedbackModal(false, "床邊安全核對未全數勾選！", "請落實床邊『三讀五對』：核對病人手圈 ID、評估生命徵象/禁忌數據，並確認劑量途徑標章！");
                return;
            }

            const isDrugCorrect = selectedDrugCard.id === sc.correctDrugId;
            const isMechCorrect = selectedMechCard.id === sc.correctMechanismId;

            if (isDrugCorrect && isMechCorrect) {
                sound.playSuccess();
                confetti({ particleCount: 100, spread: 80, origin: { y: 0.7 } });
                
                confidence = Math.min(100, confidence + 5);
                updateStatusBars();

                showFeedbackModal(
                    true, 
                    "三讀五對核對成功！✨", 
                    `太棒了！卡榫物理防錯特徵完全吻合。您已精準辨識 MAR 處方、藥物與學理機轉。`, 
                    sc.pharmacologyExplanation
                );
            } else {
                sound.playError();
                score = Math.max(50, score - 5);
                confidence = Math.max(30, confidence - 10);
                updateStatusBars();

                let errMsg = "卡榫配對不合！";
                if (!isDrugCorrect && !isMechCorrect) {
                    errMsg += " 您選取的「藥物卡」與「學理機轉卡」皆不符合此案例 MAR 處方。";
                } else if (!isDrugCorrect) {
                    errMsg += " 您選取的「藥物卡」與醫師 MAR 處方不吻合。";
                } else {
                    errMsg += " 您選取的「學理機轉卡」與此藥物的藥理作用機制不吻合。";
                }

                showFeedbackModal(
                    false, 
                    "核對錯誤與防錯卡榫不符", 
                    errMsg, 
                    sc.pharmacologyExplanation
                );
            }
        }

        function renderCardsDeck() {
            const container = document.getElementById('cards-deck-container');
            container.innerHTML = '';

            const sc = scenarios[currentScenarioIdx];
            const medDb = getMedCardsDatabase();
            const mechDb = getMechCardsDatabase();

            if (currentActiveTab === 'med') {
                document.getElementById('category-filter-bar').classList.remove('hidden');

                let candidateDeck = medDb.filter(c => {
                    if (currentCategoryFilter === 'all') return true;
                    return c.category === currentCategoryFilter;
                });

                if (candidateDeck.length < 6) {
                    const extraDistractors = medDb.filter(c => !candidateDeck.some(existing => existing.id === c.id));
                    candidateDeck = candidateDeck.concat(shuffleArray(extraDistractors).slice(0, 6 - candidateDeck.length));
                }

                const targetCard = medDb.find(c => c.id === sc.correctDrugId);
                if (targetCard && !candidateDeck.some(c => c.id === targetCard.id)) {
                    candidateDeck.push(targetCard);
                }

                const deck = shuffleArray(candidateDeck).slice(0, 8);

                deck.forEach(card => {
                    const cardDiv = document.createElement('div');
                    cardDiv.className = `bg-white p-3.5 sm:p-4 rounded-2xl border-2 shadow-sm hover:shadow-md cursor-pointer transition hover:-translate-y-0.5 border-l-4 ${card.highRisk ? 'border-l-rose-500 border-pink-200' : 'border-l-teal-500 border-teal-200'}`;
                    cardDiv.onclick = () => selectDrugCard(card);

                    cardDiv.innerHTML = `
                        <div class="flex justify-between items-start mb-1.5 gap-2">
                            <div>
                                <h4 class="font-black text-slate-900 text-base sm:text-lg lg:text-xl font-cute">${card.name}</h4>
                            </div>
                            ${card.highRisk ? '<span class="bg-red-100 text-red-700 text-[10px] sm:text-xs px-2.5 py-1 rounded-full font-black border border-red-300 shrink-0">高警訊 ⚠️</span>' : ''}
                        </div>
                        <div class="text-right text-xs sm:text-sm text-rose-600 font-black font-cute bg-rose-50 px-2.5 py-1 rounded-full border border-pink-200 inline-block float-right mt-1">
                            選擇此藥物卡 ➔
                        </div>
                        <div class="clear-both"></div>
                    `;
                    container.appendChild(cardDiv);
                });
            } else {
                document.getElementById('category-filter-bar').classList.add('hidden');

                const targetMech = mechDb.find(m => m.id === sc.correctMechanismId);
                let distractors = mechDb.filter(m => m.id !== sc.correctMechanismId);
                distractors = shuffleArray(distractors).slice(0, 7);
                
                if (targetMech) {
                    distractors.push(targetMech);
                }

                const deck = shuffleArray(distractors);

                deck.forEach((mech, index) => {
                    const mechDiv = document.createElement('div');
                    mechDiv.className = "bg-purple-50/90 p-3.5 sm:p-4 rounded-2xl border-2 border-purple-200 hover:border-purple-400 shadow-sm cursor-pointer transition hover:-translate-y-0.5";
                    mechDiv.onclick = () => selectMechCard(mech);

                    mechDiv.innerHTML = `
                        <div class="flex justify-between items-start mb-1">
                            <h4 class="font-bold text-purple-950 text-xs sm:text-sm lg:text-base flex items-start gap-2 leading-relaxed">
                                <span class="w-5 h-5 sm:w-6 sm:h-6 rounded-full bg-purple-300 text-purple-900 flex items-center justify-center text-[10px] sm:text-xs font-cute font-black shrink-0 mt-0.5">${index + 1}</span>
                                <span>🧬 ${mech.title}</span>
                            </h4>
                        </div>
                        <div class="text-right text-xs sm:text-sm text-purple-700 font-black font-cute mt-1">
                            選擇此學理機轉卡 ➔
                        </div>
                    `;
                    container.appendChild(mechDiv);
                });
            }
        }

        function showFeedbackModal(isSuccess, title, msg, pharmText = null) {
            const modal = document.getElementById('modal-feedback');
            const iconEl = document.getElementById('feedback-icon');
            const titleEl = document.getElementById('feedback-title');
            const msgEl = document.getElementById('feedback-message');
            const pharmBox = document.getElementById('feedback-pharmacology');
            const pharmTextEl = document.getElementById('pharmacology-text');
            const btnNext = document.getElementById('btn-next-scenario');

            if (isSuccess) {
                iconEl.className = "w-16 h-16 sm:w-20 sm:h-20 rounded-3xl mx-auto flex items-center justify-center text-3xl sm:text-4xl mb-3 shadow bg-emerald-100 text-emerald-600 border-2 border-emerald-300";
                iconEl.textContent = "✨";
                titleEl.textContent = title;
                titleEl.className = "text-xl sm:text-2xl lg:text-3xl font-black text-emerald-600 font-cute";
                if (pharmText) {
                    pharmBox.classList.remove('hidden');
                    pharmTextEl.textContent = pharmText;
                } else {
                    pharmBox.classList.add('hidden');
                }
                btnNext.textContent = "進入下一個情境 ✨";
                btnNext.onclick = () => {
                    modal.classList.add('hidden');
                    if (currentScenarioIdx + 1 < scenarios.length) {
                        loadScenario(currentScenarioIdx + 1);
                    } else {
                        showFinalSummary();
                    }
                };
            } else {
                iconEl.className = "w-16 h-16 sm:w-20 sm:h-20 rounded-3xl mx-auto flex items-center justify-center text-3xl sm:text-4xl mb-3 shadow bg-rose-100 text-rose-600 border-2 border-rose-300";
                iconEl.textContent = "💡";
                titleEl.textContent = title;
                titleEl.className = "text-xl sm:text-2xl lg:text-3xl font-black text-rose-600 font-cute";
                
                if (pharmText) {
                    pharmBox.classList.remove('hidden');
                    pharmTextEl.innerHTML = `<span class="text-rose-600 font-black text-sm sm:text-base">【臨床給藥學理解析與補救防錯】</span><br/>${pharmText}`;
                } else {
                    pharmBox.classList.add('hidden');
                }
                
                btnNext.textContent = "重新修正實作 🔄";
                btnNext.onclick = () => {
                    modal.classList.add('hidden');
                };
            }

            msgEl.textContent = msg;
            modal.classList.remove('hidden');
        }

        function updateStatusBars() {
            document.getElementById('accuracy-score').textContent = `${score}%`;
            document.getElementById('confidence-bar').style.width = `${confidence}%`;
        }

        function render50QuestionsReviewModal(filterText = '') {
            const container = document.getElementById('review-50-container');
            container.innerHTML = '';

            scenarios.forEach((sc, idx) => {
                if (filterText && 
                    !sc.patient.name.includes(filterText) && 
                    !sc.orderText.toLowerCase().includes(filterText.toLowerCase()) && 
                    !sc.patient.diagnosis.includes(filterText) &&
                    !sc.analysis.mechanism.includes(filterText)) {
                    return;
                }

                const card = document.createElement('div');
                card.className = "bg-white p-4 sm:p-5 rounded-2xl border-2 border-amber-200 shadow-sm space-y-2.5 sm:space-y-3 text-sm sm:text-base font-bold";
                card.innerHTML = `
                    <div class="flex justify-between items-center border-b border-amber-100 pb-2 gap-2">
                        <span class="text-base sm:text-lg font-black text-amber-950 font-cute">第 ${idx + 1} 題：${sc.patient.name} (${sc.patient.ageGender})</span>
                        <span class="bg-amber-100 text-amber-950 text-xs sm:text-sm px-3 py-0.5 rounded-full font-black shrink-0">床號 ${sc.patient.bed}</span>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-slate-800">
                        <div>
                            <span class="text-rose-600 font-black">📋 醫師 MAR 醫囑：</span>
                            <div class="bg-amber-50 p-3 rounded-xl border border-amber-300 text-amber-950 font-black mt-1 text-base sm:text-lg">${sc.orderText}</div>
                        </div>
                        <div>
                            <span class="text-teal-800 font-black">🩺 診斷與 Monitor 數據：</span>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 text-slate-800 mt-1 text-xs sm:text-sm">${sc.patient.diagnosis} (BP: ${sc.patient.vitals.bp}, HR: ${sc.patient.vitals.hr}, RR: ${sc.patient.vitals.rr})</div>
                        </div>
                    </div>
                    <div class="bg-purple-50 p-3 rounded-xl border border-purple-200 text-purple-950 text-xs sm:text-sm leading-relaxed">
                        <span class="font-black text-purple-900">🧬 藥理學機轉：</span>${sc.analysis.mechanism}
                    </div>
                    <div class="bg-rose-50 p-3 rounded-xl border border-rose-200 text-rose-950 text-xs sm:text-sm leading-relaxed">
                        <span class="font-black text-rose-700">⚠️ 臨床給藥警戒點：</span>${sc.analysis.vitalsAlert}
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function renderAnalysisLibraryModal(selectedIdx = 0) {
            const tabsContainer = document.getElementById('analysis-case-tabs');
            const panelContainer = document.getElementById('analysis-content-panel');

            if (!tabsContainer || !panelContainer) return;

            tabsContainer.innerHTML = '';
            scenarios.forEach((sc, idx) => {
                const btn = document.createElement('button');
                btn.className = `px-3.5 py-2 rounded-xl border shrink-0 transition font-black text-xs sm:text-sm ${idx === selectedIdx ? 'bg-teal-600 text-white border-teal-700 shadow-sm' : 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-teal-50'}`;
                btn.onclick = () => renderAnalysisLibraryModal(idx);
                const displayName = sc && sc.patient && sc.patient.name ? sc.patient.name.split(' ')[0] : `案例${idx+1}`;
                btn.innerHTML = `關卡 ${idx + 1}: ${displayName}`;
                tabsContainer.appendChild(btn);
            });

            const sc = scenarios[selectedIdx] || scenarios[0];
            if (!sc) return;
            const ana = sc.analysis || {};

            panelContainer.innerHTML = `
                <div class="bg-teal-50 p-4 sm:p-5 rounded-2xl border-2 border-teal-200 font-bold">
                    <div class="flex items-center justify-between mb-1.5 gap-2 flex-wrap">
                        <span class="text-base sm:text-lg lg:text-xl font-black text-teal-950 font-cute">📌 關卡 ${selectedIdx + 1} 案例核心：${ana.title || '臨床用藥決策'}</span>
                        <span class="text-xs sm:text-sm bg-teal-200 text-teal-950 px-2.5 py-0.5 rounded-full font-black">MAR: ${sc.orderText || ''}</span>
                    </div>
                    <div class="text-xs sm:text-sm text-slate-800 leading-relaxed">
                        <strong>病人背景：</strong>${sc.patient.name} (${sc.patient.ageGender}) | 診斷：${sc.patient.diagnosis}
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-3 sm:gap-4 font-bold text-xs sm:text-sm">
                    <div class="bg-white p-3.5 sm:p-4 rounded-2xl border-2 border-purple-200 shadow-sm">
                        <div class="font-black text-purple-950 mb-1 flex items-center gap-1.5 text-sm sm:text-base">
                            <span>🧬</span> 藥理學與作用機轉
                        </div>
                        <p class="text-slate-800 leading-relaxed">${ana.mechanism || '無資料'}</p>
                    </div>

                    <div class="bg-white p-3.5 sm:p-4 rounded-2xl border-2 border-rose-200 shadow-sm">
                        <div class="font-black text-rose-700 mb-1 flex items-center gap-1.5 text-sm sm:text-base">
                            <span>⚠️</span> 生命徵象與數據警戒點
                        </div>
                        <p class="text-slate-800 leading-relaxed">${ana.vitalsAlert || '無資料'}</p>
                    </div>

                    <div class="bg-white p-3.5 sm:p-4 rounded-2xl border-2 border-blue-200 shadow-sm">
                        <div class="font-black text-blue-900 mb-1 flex items-center gap-1.5 text-sm sm:text-base">
                            <span>🛡️</span> 三讀五對與 SOP 護理重點
                        </div>
                        <p class="text-slate-800 leading-relaxed">${ana.sopFocus || '落實三讀五對'}</p>
                    </div>

                    <div class="bg-white p-3.5 sm:p-4 rounded-2xl border-2 border-amber-200 shadow-sm">
                        <div class="font-black text-amber-950 mb-1 flex items-center gap-1.5 text-sm sm:text-base">
                            <span>💡</span> 臨床情境應對與衛教
                        </div>
                        <p class="text-slate-800 leading-relaxed">${ana.education || '無資料'}</p>
                    </div>
                </div>

                <div class="bg-gradient-to-r from-pink-50 to-purple-50 p-4 rounded-2xl border-2 border-pink-200 text-xs sm:text-sm font-bold">
                    <div class="font-black text-rose-700 mb-1 flex items-center gap-1.5 text-sm sm:text-base">
                        <span>🧩</span> 新型專利實體卡槽防錯邏輯對應
                    </div>
                    <p class="text-slate-800 font-bold leading-relaxed">${ana.patentLogic || '純實體卡槽防錯'}</p>
                </div>
            `;
        }

        function renderLevelSelectModal(filterText = '') {
            const grid = document.getElementById('level-buttons-grid');
            if (!grid) return;
            grid.innerHTML = '';

            scenarios.forEach((sc, idx) => {
                if (filterText && !sc.patient.name.includes(filterText) && !sc.orderText.toLowerCase().includes(filterText.toLowerCase()) && !sc.patient.diagnosis.includes(filterText)) {
                    return;
                }

                const btn = document.createElement('button');
                btn.className = `p-3.5 sm:p-4 rounded-2xl border-2 text-left flex items-center justify-between transition hover:border-pink-400 btn-bouncy ${idx === currentScenarioIdx ? 'bg-pink-100 border-pink-400 text-rose-800 font-black' : 'bg-slate-50 border-slate-200 text-slate-800 font-bold'}`;
                btn.onclick = () => {
                    const levelModal = document.getElementById('modal-level-select');
                    if (levelModal) levelModal.classList.add('hidden');
                    loadScenario(idx);
                };

                btn.innerHTML = `
                    <div class="flex items-center gap-3">
                        <span class="text-3xl sm:text-4xl">${sc.patient.avatar || '👵'}</span>
                        <div>
                            <div class="font-black text-sm sm:text-base">關卡 ${idx + 1}: ${sc.patient.name}</div>
                            <div class="text-xs text-slate-600 font-bold">${sc.orderText}</div>
                        </div>
                    </div>
                    <span class="text-xs sm:text-sm text-rose-600 font-black font-cute shrink-0">切換 ➔</span>
                `;
                grid.appendChild(btn);
            });
        }

        function showFinalSummary() {
            confetti({ particleCount: 150, spread: 100, origin: { y: 0.6 } });
            document.getElementById('final-accuracy').textContent = `${score}%`;
            document.getElementById('final-confidence').textContent = `${confidence}%`;
            document.getElementById('modal-summary').classList.remove('hidden');
        }

        document.addEventListener('DOMContentLoaded', () => {
            document.getElementById('tab-med-cards').onclick = () => {
                currentActiveTab = 'med';
                document.getElementById('tab-med-cards').className = "py-2.5 border-b-4 border-rose-500 text-rose-600 flex-1 text-center font-cute font-black text-base sm:text-lg";
                document.getElementById('tab-mech-cards').className = "py-2.5 border-b-4 border-transparent text-slate-400 hover:text-slate-600 flex-1 text-center font-cute text-base sm:text-lg";
                renderCardsDeck();
            };

            document.getElementById('tab-mech-cards').onclick = () => {
                currentActiveTab = 'mech';
                document.getElementById('tab-mech-cards').className = "py-2.5 border-b-4 border-purple-500 text-purple-600 flex-1 text-center font-cute font-black text-base sm:text-lg";
                document.getElementById('tab-med-cards').className = "py-2.5 border-b-4 border-transparent text-slate-400 hover:text-slate-600 flex-1 text-center font-cute text-base sm:text-lg";
                renderCardsDeck();
            };

            document.querySelectorAll('.cat-btn').forEach(btn => {
                btn.onclick = (e) => {
                    document.querySelectorAll('.cat-btn').forEach(b => {
                        b.className = "cat-btn bg-slate-100 text-slate-700 hover:bg-pink-100 text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-slate-200";
                    });
                    e.target.className = "cat-btn bg-pink-500 text-white text-xs sm:text-sm font-black px-3 py-1 rounded-full border border-pink-400 shadow-sm";
                    currentCategoryFilter = e.target.getAttribute('data-cat');
                    renderCardsDeck();
                };
            });

            document.getElementById('btn-review-50').onclick = () => {
                render50QuestionsReviewModal();
                document.getElementById('modal-review-50').classList.remove('hidden');
            };
            document.getElementById('close-review-modal').onclick = () => {
                document.getElementById('modal-review-50').classList.add('hidden');
            };
            document.getElementById('btn-close-review-modal-2').onclick = () => {
                document.getElementById('modal-review-50').classList.add('hidden');
            };
            document.getElementById('review-search-input').oninput = (e) => {
                render50QuestionsReviewModal(e.target.value);
            };

            document.getElementById('btn-open-levels').onclick = () => {
                renderLevelSelectModal();
                document.getElementById('modal-level-select').classList.remove('hidden');
            };
            document.getElementById('close-level-modal').onclick = () => {
                document.getElementById('modal-level-select').classList.add('hidden');
            };
            document.getElementById('level-search-input').oninput = (e) => {
                renderLevelSelectModal(e.target.value);
            };

            document.getElementById('btn-analysis-lib').onclick = () => {
                renderAnalysisLibraryModal(currentScenarioIdx);
                document.getElementById('modal-analysis-library').classList.remove('hidden');
            };
            document.getElementById('close-analysis-modal').onclick = () => {
                document.getElementById('modal-analysis-library').classList.add('hidden');
            };
            document.getElementById('btn-close-analysis-modal-2').onclick = () => {
                document.getElementById('modal-analysis-library').classList.add('hidden');
            };
            document.getElementById('btn-view-deep-analysis').onclick = () => {
                document.getElementById('modal-feedback').classList.add('hidden');
                renderAnalysisLibraryModal(currentScenarioIdx);
                document.getElementById('modal-analysis-library').classList.remove('hidden');
            };

            document.getElementById('btn-submit-sop').onclick = submitSOPCheck;

            document.getElementById('btn-patent-info').onclick = () => {
                document.getElementById('modal-patent-info').classList.remove('hidden');
            };
            document.getElementById('close-patent-modal').onclick = () => {
                document.getElementById('modal-patent-info').classList.add('hidden');
            };
            document.getElementById('btn-close-patent-modal-2').onclick = () => {
                document.getElementById('modal-patent-info').classList.add('hidden');
            };

            document.getElementById('btn-restart').onclick = () => {
                score = 100;
                confidence = 100;
                updateStatusBars();
                loadScenario(0);
            };

            document.getElementById('btn-restart-final').onclick = () => {
                document.getElementById('modal-summary').classList.add('hidden');
                score = 100;
                confidence = 100;
                updateStatusBars();
                loadScenario(0);
            };

            document.getElementById('btn-sound-toggle').onclick = () => {
                sound.enabled = !sound.enabled;
                const icon = document.getElementById('sound-icon');
                if (sound.enabled) {
                    icon.className = "fa-solid fa-volume-high text-pink-600";
                } else {
                    icon.className = "fa-solid fa-volume-xmark text-rose-500";
                }
            };

            // Direct boot into the main clinical game interface without login screens
            loadScenario(0);
        });
    </script>
</body>
</html>
