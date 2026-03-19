<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>小芮的台南大冒險 🍼</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            background-color: #fdfaf9; 
            transition: background-color 0.3s ease;
            -webkit-tap-highlight-color: transparent;
        }
        body.is-rainy {
            background-color: #f0f9ff; 
        }
        .timeline-line::before {
            content: '';
            position: absolute;
            left: 20px;
            top: 0;
            bottom: 0;
            width: 2px;
            background: #f1f5f9;
        }
        .active-tab {
            color: #ec4899;
            border-bottom: 3px solid #ec4899;
        }
        .baby-tag {
            background-color: #f5f3ff;
            color: #7c3aed;
            border: 1px solid #ddd6fe;
            display: inline-block;
            font-size: 11px;
            padding: 2px 8px;
            border-radius: 8px;
            margin-bottom: 4px;
        }
        .feeding-box {
            background-color: #f5f3ff;
            border: 1px solid #ddd6fe;
            color: #7c3aed;
            padding: 10px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: bold;
        }
        .card-shadow {
            box-shadow: 0 4px 15px -3px rgba(236, 72, 153, 0.1);
        }
        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #fbcfe8;
            position: relative;
            z-index: 10;
        }
        .dot-active {
            background: #ec4899;
            box-shadow: 0 0 0 3px rgba(236, 72, 153, 0.2);
        }
        /* 只有帶有連結的地圖標記才顯示底線 */
        .map-link {
            text-decoration: underline;
            text-decoration-color: rgba(236, 72, 153, 0.3);
            text-underline-offset: 4px;
            font-weight: 600;
        }
        .switch {
            position: relative;
            display: inline-block;
            width: 50px;
            height: 26px;
        }
        .switch input { opacity: 0; width: 0; height: 0; }
        .slider {
            position: absolute;
            cursor: pointer;
            top: 0; left: 0; right: 0; bottom: 0;
            background-color: #e2e8f0;
            transition: .4s;
            border-radius: 34px;
        }
        .slider:before {
            position: absolute;
            content: "";
            height: 18px; width: 18px;
            left: 4px; bottom: 4px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }
        input:checked + .slider { background-color: #0ea5e9; }
        input:checked + .slider:before { transform: translateX(24px); }
        
        .rain-content { display: none; }
        .is-rainy .sun-content { display: none; }
        .is-rainy .rain-content { display: block; }

        .check-item {
            display: flex;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid #f1f5f9;
        }
        .check-item:last-child { border-bottom: none; }
        input[type="checkbox"] {
            width: 20px;
            height: 20px;
            accent-color: #ec4899;
            margin-right: 12px;
            cursor: pointer;
        }
    </style>
</head>
<body class="text-slate-800 pb-24">

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-pink-100 p-4 px-6">
        <div class="flex justify-between items-center max-w-lg mx-auto">
            <div>
                <h1 class="text-xl font-bold text-slate-900 tracking-tight">小芮的台南大冒險 🍼</h1>
                <p class="text-[10px] uppercase tracking-widest text-pink-400 font-bold">Apr 6 - Apr 8</p>
            </div>
            <div class="flex flex-col items-end">
                <span class="text-[10px] font-bold text-slate-400 mb-1" id="mode-text">☀️ 晴天模式</span>
                <label class="switch">
                    <input type="checkbox" id="mode-toggle" onchange="toggleMode()">
                    <span class="slider"></span>
                </label>
            </div>
        </div>
    </header>

    <!-- Navigation Tabs -->
    <div class="sticky top-[86px] z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 max-w-lg mx-auto">
        <div class="flex text-center">
            <button onclick="switchTab('day1')" id="tab-day1" class="flex-1 py-4 text-sm font-bold active-tab transition-all">Day 1</button>
            <button onclick="switchTab('day2')" id="tab-day2" class="flex-1 py-4 text-sm font-bold text-slate-400 transition-all">Day 2</button>
            <button onclick="switchTab('day3')" id="tab-day3" class="flex-1 py-4 text-sm font-bold text-slate-400 transition-all">Day 3</button>
            <button onclick="switchTab('checklist')" id="tab-checklist" class="flex-1 py-4 text-sm font-bold text-slate-400 transition-all">🧳 準備清單</button>
        </div>
    </div>

    <main class="max-w-lg mx-auto p-5">
        
        <!-- Day 1 Content -->
        <div id="content-day1" class="tab-content">
            <div class="relative timeline-line">
                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot dot-active"></div>
                    <div class="flex-1 text-sm">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">11:30</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <h3 class="font-bold text-slate-900">從公婆家出發囉！ 🚗</h3>
                            <p class="text-xs text-slate-500 mt-1">📍 竹南龍天路 → 往台南前進</p>
                            <div class="mt-3 feeding-box">
                                🍼 註：芮在車上喝奶＋午睡模式
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1 text-sm">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">14:30 - 16:30</span>
                        <div class="sun-content bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <h3 class="font-bold text-slate-900">
                                <a href="https://www.google.com/maps/search/?api=1&query=頑皮世界野生動物園" target="_blank" class="map-link">看水豚君去！🦒</a>
                            </h3>
                            <p class="text-xs text-slate-500 mt-1">頑皮世界野生動物園 (學甲)</p>
                            <div class="mt-3 feeding-box">
                                🍼 16:00~16:30 芮芮補奶時間
                            </div>
                        </div>
                        <div class="rain-content bg-white p-4 rounded-2xl card-shadow border border-blue-100 ring-2 ring-blue-50">
                            <h3 class="font-bold text-blue-700">
                                <a href="https://maps.app.goo.gl/PQqv1twFVRaprCgDA" target="_blank" class="map-link text-blue-800">雨天首選：南紡購物中心 🛍️</a>
                            </h3>
                            <p class="text-xs text-slate-500 mt-1">室內空間大，育嬰室設施完善</p>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1 text-sm">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">17:30 - 18:30</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <h3 class="font-bold text-slate-900">府城第一餐 🍜</h3>
                            <div class="mt-2 space-y-2">
                                <p class="text-sm text-slate-700 font-semibold">首選：<a href="https://maps.app.goo.gl/wPXsqtPpQPQXyQEJ7" target="_blank" class="map-link">原眼鏡鱔魚意麵</a></p>
                                <p class="text-sm text-slate-700 font-semibold">牛肉湯：<a href="https://www.google.com/maps/search/?api=1&query=美鮮牛肉湯" target="_blank" class="map-link">美鮮牛肉湯</a></p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1 text-sm">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">19:00 - 21:00</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-indigo-50">
                            <h3 class="font-bold text-slate-900">
                                <a href="https://maps.app.goo.gl/MqidqN7SmJh6M9or7" target="_blank" class="map-link">煙波飯店 Check-in 🏨</a>
                            </h3>
                            <div class="mt-2 space-y-2">
                                <p class="text-xs text-slate-600 font-bold">🌙 20:30~21:00 睡前儀式</p>
                                <p class="text-xs text-pink-500 font-bold">芮芮進入正式睡眠模式 😴</p>
                                <div class="mt-3 p-3 bg-indigo-50 rounded-lg text-xs text-indigo-600 font-bold">
                                    ♨️ 爸媽輪流去三溫暖放鬆時間！
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Day 2 Content -->
        <div id="content-day2" class="tab-content hidden text-sm">
            <div class="relative timeline-line">
                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot dot-active"></div>
                    <div class="flex-1">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">07:00 - 09:30</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <div class="feeding-box mb-3">
                                🍼 07:00 晨間補奶
                            </div>
                            <h3 class="font-bold text-slate-900">
                                活力早餐：<a href="https://share.google/sX3UA2y2Njx9YY9bu" target="_blank" class="map-link">幸福鍋貼 🥟</a>
                            </h3>
                            <div class="mt-3 p-2 bg-pink-50 rounded-lg text-xs text-pink-600 font-bold">
                                💤 09:30~10:30 芮芮補眠回籠覺
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">12:00 - 13:30</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <div class="feeding-box mb-3">
                                🍼 12:00 補奶/副食品
                            </div>
                            <h3 class="font-bold text-slate-900">府城特色午餐 🍲</h3>
                            <div class="mt-3 space-y-3">
                                <p class="font-bold text-slate-700">主食：<a href="https://www.google.com/maps/search/?api=1&query=鼎富發豬油拌飯" target="_blank" class="map-link">鼎富發豬油拌飯</a></p>
                                <p class="text-pink-600 font-bold">飲料必喝：<a href="https://maps.app.goo.gl/MukUo9vk4naQDeZy8" target="_blank" class="map-link">小仙島 (府城店) 🍵</a></p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1 text-sm">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">14:00 - 17:00</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-purple-50 ring-1 ring-purple-100">
                            <h3 class="font-bold text-purple-900">🏡 彈性拜訪朋友 / 景點二選一</h3>
                            <p class="text-xs text-slate-500 mt-2 font-bold">此時段最適合安排聚會</p>
                            
                            <div class="sun-content mt-4 p-3 bg-amber-50 rounded-xl border border-amber-100">
                                <p class="text-xs font-bold text-amber-700 uppercase tracking-tighter">☀️ 晴天方案</p>
                                <p class="text-sm font-bold text-slate-800 mt-1">📍 <a href="https://share.google/IFz6dOuVhbEp848EM" target="_blank" class="map-link text-amber-900">安平運河遊船</a></p>
                            </div>

                            <div class="rain-content mt-4 p-3 bg-cyan-50 rounded-xl border border-cyan-100">
                                <p class="text-xs font-bold text-cyan-700 uppercase tracking-tighter">🌧️ 雨天方案</p>
                                <p class="text-sm font-bold text-slate-800 mt-1">📍 <a href="https://maps.app.goo.gl/2PVXTnSKocKhVAHw8" target="_blank" class="map-link text-cyan-900">台南西松屋</a> (採買備品)</p>
                            </div>
                            
                            <div class="mt-4 feeding-box">
                                🍼 16:00~16:30 芮芮補奶時間
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">17:30 - 21:00</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50 text-sm">
                            <h3 class="font-bold text-slate-900">晚餐與休息 🌙</h3>
                            <div class="mt-3 space-y-3">
                                <p class="font-bold text-slate-700">晚餐必吃：<a href="https://share.google/SZT7G9KIHP4B40mL3" target="_blank" class="map-link">進福炒鱔魚專家</a></p>
                                <p class="text-xs text-slate-600 font-bold mt-4">🌙 20:30~21:00 睡前儀式</p>
                                <p class="text-xs text-pink-500 font-bold">芮芮進入正式睡眠模式 😴</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Day 3 Content -->
        <div id="content-day3" class="tab-content hidden text-sm">
            <div class="relative timeline-line">
                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot dot-active"></div>
                    <div class="flex-1">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">07:30 - 11:30</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <div class="space-y-4">
                                <div class="feeding-box">
                                    🍼 07:30 ~ 08:30 芮芮起床/餵奶
                                </div>
                                <div class="font-bold text-slate-700 px-1">爸媽飯店早餐 🥗</div>
                                <div class="p-3 bg-pink-50 rounded-lg">
                                    <span class="baby-tag bg-pink-200">09:30 ~ 10:30</span>
                                    <p class="text-xs text-pink-600 font-bold">芮芮補眠回籠覺 💤</p>
                                    <p class="text-[10px] text-pink-400 font-medium">爸媽最後整理行李</p>
                                </div>
                                <div class="feeding-box">
                                    🥄 11:00 芮芮副食品時間
                                </div>
                                <div class="mt-2">
                                    <span class="baby-tag bg-slate-200 text-slate-600">11:15</span>
                                    <p class="font-bold text-slate-900">辦理 Check-out 退房 🏨</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">11:30 - 13:00</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-slate-50">
                            <h3 class="font-bold text-slate-900">伴手禮與最後午餐 🍜</h3>
                            <div class="mt-3 space-y-4">
                                <div class="feeding-box">
                                    🍼 12:00 ~ 12:30 芮芮補奶時間
                                </div>
                                <p class="font-bold text-slate-700">📍 牛肉湯：<a href="https://www.google.com/maps/search/?api=1&query=阿財牛肉湯+西門店" target="_blank" class="map-link">阿財牛肉湯</a></p>
                                <p class="text-pink-600 font-bold">📍 必吃：<a href="https://share.google/VWkapm3SMKZ68YIpC" target="_blank" class="map-link">白糖粿</a></p>
                                <p class="text-slate-700 font-medium">📍 伴手禮：<a href="https://www.google.com/maps/search/?api=1&query=堯平+布朗尼" target="_blank" class="map-link">堯平布朗尼</a></p>
                                <p class="text-pink-600 font-bold text-sm">📍 補貨：<a href="https://maps.app.goo.gl/MukUo9vk4naQDeZy8" target="_blank" class="map-link">小仙島 🍵</a></p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-8 flex items-start">
                    <div class="mt-2 mr-4 ml-[14px] dot"></div>
                    <div class="flex-1">
                        <span class="text-xs font-bold text-slate-400 mb-1 block">13:30</span>
                        <div class="bg-white p-4 rounded-2xl card-shadow border border-indigo-50">
                            <h3 class="font-bold text-indigo-900">準備啟程，回桃園家！ 🏠</h3>
                            <p class="text-xs text-slate-500 mt-2">📍 台南 → 往桃園前進</p>
                            <p class="text-xs font-bold text-indigo-600 mt-3">芮：啟動午睡模式 🚗💤</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Checklist Content -->
        <div id="content-checklist" class="tab-content hidden">
            <div class="space-y-8">
                <section>
                    <h3 class="text-sm font-bold text-slate-800 mb-4 flex items-center">
                        <span class="w-8 h-8 bg-pink-100 rounded-full flex items-center justify-center mr-3 text-xs">🍴</span> 喝奶與用餐 (4天份)
                    </h3>
                    <div class="bg-white p-5 rounded-2xl card-shadow border border-slate-50">
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">奶粉 (分裝盒或整罐)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">奶瓶 x 4 支 (安全感充足)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">寶寶專用水壺</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">保溫瓶 (裝熱水)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">粥品 (準備 4 天份量)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">寶寶零食/米餅 (備足)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">寶寶餐具 + 圍兜</span></div>
                    </div>
                </section>

                <section>
                    <h3 class="text-sm font-bold text-slate-800 mb-4 flex items-center">
                        <span class="w-8 h-8 bg-blue-100 rounded-full flex items-center justify-center mr-3 text-xs">👕</span> 衣物更換
                    </h3>
                    <div class="bg-white p-5 rounded-2xl card-shadow border border-slate-50">
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">外出服 (預備 6-7 套)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">睡衣 x 3 (替換用)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">防風外套/背心</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">襪子 + 小帽子</span></div>
                    </div>
                </section>

                <section>
                    <h3 class="text-sm font-bold text-slate-800 mb-4 flex items-center">
                        <span class="w-8 h-8 bg-orange-100 rounded-full flex items-center justify-center mr-3 text-xs">🧸</span> 行程必備
                    </h3>
                    <div class="bg-white p-5 rounded-2xl card-shadow border border-slate-50">
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">輕便推車 + 雨罩 (必帶)</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">安撫巾/被被</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">尿布 (一整包) + 濕紙巾</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">防蚊噴霧/防蚊貼</span></div>
                        <div class="check-item"><input type="checkbox"> <span class="text-sm font-medium text-slate-700">健保卡 + 常用藥品</span></div>
                    </div>
                </section>
            </div>
        </div>

        <!-- Notes Section -->
        <div id="notes-section" class="mt-12 space-y-5">
            <h2 class="font-bold text-slate-900 px-1 border-l-4 border-pink-400 pl-4 text-base">📝 <span id="note-day-title">Day 1</span> 冒險指南</h2>
            <div class="bg-white p-6 rounded-2xl card-shadow border border-slate-50 min-h-[120px]">
                <div id="note-day1" class="note-content space-y-3">
                    <p class="text-sm text-red-600 font-bold tracking-tighter">● 重要：務必與飯店確認退房後車子是否能延後至 14:00 離開！</p>
                    <p class="text-sm text-slate-600 font-medium">● 飯店備品確認：澡盆、床圍、消毒鍋是否已就緒。</p>
                </div>
                <div id="note-day2" class="note-content hidden space-y-3">
                    <p class="text-sm text-purple-700 font-bold tracking-tighter">● 4/7 拜訪提醒：建議約在 14:00~16:30，環境最好適合推車停放。</p>
                    <p class="text-sm text-slate-600 font-medium">● 運河遊船風較大，記得給小芮穿背心避免吹風感冒。</p>
                    <p class="text-sm text-blue-600 font-bold tracking-tighter">● 安平靠水，搭船前一定要噴好防蚊液！</p>
                    <p class="text-sm text-slate-600 font-medium">● 鼎富發豬油拌飯人潮多，建議早點去 or 避開高峰。</p>
                </div>
                <div id="note-day3" class="note-content hidden space-y-3">
                    <p class="text-sm text-red-600 font-bold tracking-tighter">● 重要：務必與飯店確認退房後車子是否能延後至 14:00 離開！</p>
                    <p class="text-sm text-slate-600 font-medium">● 買白糖粿人潮多時，可以一個人排隊一個人顧小孩。</p>
                    <p class="text-sm text-slate-600 font-medium">● 堯平布朗尼建議用保冷袋裝著，回桃園路上比較安心。</p>
                    <p class="text-sm text-slate-600 font-medium tracking-tighter">● 回程前一定要把副食品和奶補齊，讓芮好睡。</p>
                </div>
            </div>
        </div>

    </main>

    <script>
        function toggleMode() {
            const isChecked = document.getElementById('mode-toggle').checked;
            const body = document.body;
            const modeText = document.getElementById('mode-text');
            if (isChecked) {
                body.classList.add('is-rainy');
                modeText.innerText = '🌧️ 雨天模式';
                modeText.classList.replace('text-slate-400', 'text-cyan-600');
            } else {
                body.classList.remove('is-rainy');
                modeText.innerText = '☀️ 晴天模式';
                modeText.classList.replace('text-cyan-600', 'text-slate-400');
            }
        }

        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.querySelectorAll('.note-content').forEach(el => el.classList.add('hidden'));
            
            document.getElementById('content-' + tabId).classList.remove('hidden');
            
            const notesSection = document.getElementById('notes-section');
            if (tabId === 'checklist') {
                notesSection.classList.add('hidden');
            } else {
                notesSection.classList.remove('hidden');
                document.getElementById('note-' + tabId).classList.remove('hidden');
                document.getElementById('note-day-title').innerText = tabId.charAt(0).toUpperCase() + tabId.slice(1).replace('day', 'Day ');
            }

            document.querySelectorAll('button[id^="tab-"]').forEach(el => {
                el.classList.remove('active-tab');
                el.classList.add('text-slate-400');
            });
            const activeTab = document.getElementById('tab-' + tabId);
            activeTab.classList.add('active-tab');
            activeTab.classList.remove('text-slate-400');
            
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
    </script>
</body>
</html>
