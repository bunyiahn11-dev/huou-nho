
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Happy New Year 2027 • Gửi bạn Hươu nhỏ ❤️</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts hỗ trợ tiếng Việt đẹp -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=Dancing+Script:wght@600;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        script: ['"Dancing Script"', 'cursive'],
                        sans: ['"Be Vietnam Pro"', 'sans-serif'],
                    },
                    colors: {
                        sage: {
                            50: '#f3f9f5',
                            100: '#e2f2e7',
                            200: '#c5e5d0',
                            300: '#98d0ac',
                            400: '#64b383',
                            500: '#3f9663',
                            600: '#2e784d',
                            700: '#265f3f',
                        },
                        blush: {
                            50: '#fff5f7',
                            100: '#ffe6ec',
                            200: '#ffd1dc',
                            300: '#ffadc0',
                            400: '#ff7fa0',
                            500: '#f4537c',
                            600: '#df3260',
                        },
                        cream: '#fffcf7',
                        gold: '#d4af37',
                    }
                }
            }
        }
    </script>

    <style>
        /* Nền chuyển sắc xanh mint/sage (mệnh Mộc) hòa quyện hồng phấn ngọt ngào */
        body {
            background: linear-gradient(145deg, #f0f9f3 0%, #fffcf7 42%, #fff0f4 78%, #e4f4ea 100%);
            min-height: 100vh;
            overflow-x: hidden;
            -webkit-tap-highlight-color: transparent;
        }

        /* Ánh sáng mờ dịu trên nền */
        .ambient-glow {
            position: fixed;
            border-radius: 9999px;
            filter: blur(70px);
            pointer-events: none;
            z-index: 0;
            opacity: 0.45;
        }

        /* Ánh sao lấp lánh nhẹ */
        .bg-sparkle {
            position: fixed;
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
            animation: twinkle var(--duration) ease-in-out infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.2; transform: scale(0.75); }
            50% { opacity: 0.9; transform: scale(1.25); }
        }

        /* Lá xanh, cánh hoa và trái tim bay nhẹ */
        .floating-item {
            position: fixed;
            bottom: -40px;
            pointer-events: none;
            z-index: 1;
            animation: floatUp var(--duration) linear forwards;
            opacity: 0.72;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) translateX(0) rotate(0deg) scale(0.75);
                opacity: 0;
            }
            15% { opacity: 0.78; }
            85% { opacity: 0.65; }
            100% {
                transform: translateY(-110vh) translateX(var(--drift)) rotate(var(--rot)) scale(1.1);
                opacity: 0;
            }
        }

        /* Phong bì 3D mở đầu */
        .envelope-wrapper {
            perspective: 1200px;
        }

        .envelope {
            position: relative;
            width: 310px;
            height: 210px;
            background: linear-gradient(145deg, #c5e5d0 0%, #f9dce4 100%);
            border-radius: 14px;
            box-shadow: 0 20px 45px rgba(63, 150, 99, 0.22), 0 8px 20px rgba(244, 83, 124, 0.14);
            transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.6s ease;
        }

        @media (min-width: 640px) {
            .envelope {
                width: 360px;
                height: 240px;
            }
        }

        .envelope-flap {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 55%;
            background: linear-gradient(180deg, #98d0ac 0%, #c5e5d0 100%);
            clip-path: polygon(0 0, 100% 0, 50% 100%);
            transform-origin: top center;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
            z-index: 4;
            border-top-left-radius: 14px;
            border-top-right-radius: 14px;
            filter: drop-shadow(0 4px 6px rgba(46, 120, 77, 0.14));
        }

        .envelope-pocket {
            position: absolute;
            inset: 0;
            background: linear-gradient(145deg, #e2f2e7 0%, #ffe6ec 100%);
            clip-path: polygon(0 0, 50% 52%, 100% 0, 100% 100%, 0 100%);
            border-radius: 14px;
            z-index: 3;
        }

        .envelope-letter-preview {
            position: absolute;
            left: 7%;
            right: 7%;
            bottom: 12px;
            height: 78%;
            background: #fffcf7;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
            z-index: 2;
            transition: transform 0.8s cubic-bezier(0.22, 1, 0.36, 1) 0.25s;
            border: 1px solid #c5e5d0;
        }

        .wax-seal {
            position: absolute;
            top: 47%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 5;
            transition: transform 0.4s ease, opacity 0.4s ease;
            box-shadow: 0 6px 18px rgba(223, 50, 96, 0.38), inset 0 2px 4px rgba(255, 255, 255, 0.45);
        }

        .envelope.open .envelope-flap {
            transform: rotateX(180deg);
            z-index: 1;
        }

        .envelope.open .wax-seal {
            transform: translate(-50%, -50%) scale(0.6);
            opacity: 0;
            pointer-events: none;
        }

        .envelope.open .envelope-letter-preview {
            transform: translateY(-72px);
        }

        /* Hiệu ứng xuất hiện nội dung */
        .fade-in-up {
            opacity: 0;
            animation: fadeInUp 0.85s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(24px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Thẻ kính mờ phối xanh - hồng dịu */
        .glass-card {
            background: rgba(255, 252, 247, 0.84);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(152, 208, 172, 0.55);
            box-shadow: 0 12px 32px rgba(63, 150, 99, 0.1), 0 4px 14px rgba(244, 83, 124, 0.08);
        }

        /* Hiệu ứng lật thẻ 3D */
        .flip-card {
            perspective: 900px;
            cursor: pointer;
        }

        .flip-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
            transform-style: preserve-3d;
        }

        .flip-card.flipped .flip-card-inner {
            transform: rotateY(180deg);
        }

        .flip-card-front, .flip-card-back {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            border-radius: 1.15rem;
        }

        .flip-card-back {
            transform: rotateY(180deg);
        }

        /* Hiệu ứng nhịp nhẹ */
        .pulse-soft {
            animation: pulseSoft 2.3s ease-in-out infinite;
        }

        @keyframes pulseSoft {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.045); }
        }

        .spin-slow {
            animation: spinSlow 6s linear infinite;
        }

        @keyframes spinSlow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Thanh cuộn tinh tế */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #f3f9f5; }
        ::-webkit-scrollbar-thumb { background: #98d0ac; border-radius: 9999px; }
    </style>
</head>
<body class="font-sans text-sage-700 antialiased selection:bg-sage-200 selection:text-sage-700">

    <!-- Ánh sáng dịu trên nền -->
    <div class="ambient-glow w-72 h-72 bg-sage-200 -top-16 -left-16"></div>
    <div class="ambient-glow w-72 h-72 bg-blush-200 bottom-10 -right-16"></div>

    <!-- Canvas cho hiệu ứng confetti / lá / tim -->
    <canvas id="confetti-canvas" class="fixed inset-0 pointer-events-none z-50"></canvas>

    <!-- Nút bật / tắt nhạc nền hộp nhạc -->
    <button id="music-toggle" type="button" aria-label="Bật hoặc tắt nhạc nền"
        class="fixed top-4 right-4 z-40 flex items-center gap-2 px-3.5 py-2 rounded-full glass-card text-sage-700 shadow-lg hover:bg-sage-50 active:scale-95 transition-all">
        <span id="music-icon" class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-blush-100 text-blush-500">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6z"/>
            </svg>
        </span>
        <span id="music-label" class="text-xs font-semibold tracking-wide">Bật nhạc</span>
    </button>

    <!-- ==================== 1. MÀN HÌNH MỞ ĐẦU (PHONG BÌ) ==================== -->
    <section id="envelope-screen" class="fixed inset-0 z-30 flex flex-col items-center justify-center px-5 transition-all duration-700">
        <div class="text-center mb-7 max-w-sm">
            <div class="inline-flex items-center gap-1.5 px-4 py-1 rounded-full bg-white/80 border border-sage-200 text-sage-600 font-semibold text-xs tracking-widest uppercase mb-3 shadow-sm">
                <span>🌿</span>
                <span>31 • 12 • 2026</span>
                <span>🌸</span>
            </div>
            <p class="font-script text-4xl sm:text-5xl text-sage-600 leading-snug drop-shadow-sm">
                Gửi bạn Hươu nhỏ ❤️
            </p>
            <p class="text-xs sm:text-sm text-blush-500 font-medium mt-1">
                Có một tấm thiệp nhỏ đón năm mới 2027 dành cho em
            </p>
        </div>

        <div class="envelope-wrapper mb-8">
            <div id="envelope" class="envelope cursor-pointer" role="button" tabindex="0" aria-label="Chạm để mở thiệp">
                <!-- Mảnh thiệp ló ra -->
                <div class="envelope-letter-preview flex flex-col items-center justify-center p-4 text-center">
                    <span class="text-lg mb-1">🦌🌿</span>
                    <span class="text-[11px] uppercase tracking-widest text-sage-600 font-semibold">Happy New Year 2027</span>
                    <span class="font-script text-2xl text-blush-500 mt-0.5">Gửi bạn Hươu nhỏ ❤️</span>
                </div>
                <!-- Thân dưới phong bì -->
                <div class="envelope-pocket"></div>
                <!-- Nắp phong bì -->
                <div class="envelope-flap"></div>
                <!-- Dấu sáp trái tim & lá -->
                <button id="wax-seal-btn" type="button" aria-label="Mở dấu sáp"
                    class="wax-seal w-14 h-14 sm:w-16 sm:h-16 rounded-full bg-gradient-to-br from-blush-400 via-blush-500 to-sage-500 flex items-center justify-center text-white pulse-soft">
                    <!-- Icon trái tim -->
                    <svg class="w-7 h-7 sm:w-8 sm:h-8 drop-shadow" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                    </svg>
                </button>
            </div>
        </div>

        <button id="open-btn" type="button"
            class="px-8 py-3.5 rounded-full bg-gradient-to-r from-sage-500 via-sage-400 to-blush-400 text-white font-semibold text-base shadow-[0_10px_25px_rgba(63,150,99,0.32)] hover:shadow-[0_14px_30px_rgba(244,83,124,0.38)] active:scale-95 transition-all flex items-center gap-2">
            <span>Chạm để mở thiệp</span>
            <span>🌿</span>
        </button>
    </section>

    <!-- ==================== 2. NỘI DUNG CHÍNH ==================== -->
    <main id="main-content" class="hidden relative z-10 max-w-xl mx-auto px-4 pt-16 pb-16 sm:px-6">

        <!-- Header -->
        <header class="text-center mb-7 fade-in-up">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/85 border border-sage-200 text-sage-600 text-xs font-bold tracking-widest uppercase shadow-sm mb-3">
                <span>🦌</span>
                <span>Happy New Year 2027</span>
                <span>🌿</span>
            </div>
            <h1 class="font-script text-4xl sm:text-5xl text-blush-500 leading-tight drop-shadow-sm">
                Happy New Year 2027 • Gửi bạn Hươu nhỏ ❤️
            </h1>
            <p class="text-xs sm:text-sm text-sage-600 mt-2 font-medium">
                Gửi cô giáo tiếng Anh dịu dàng một năm mới thật xanh tươi & ngọt ngào 🌸
            </p>
        </header>

        <!-- Đồng hồ đếm ngược đến 00:00:00 ngày 01/01/2027 -->
        <section class="glass-card rounded-3xl p-5 sm:p-6 mb-7 text-center fade-in-up" style="animation-delay: 0.1s;">
            <p id="countdown-title" class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-sage-600 mb-4 flex items-center justify-center gap-1.5">
                <span>✨</span>
                <span>Đếm ngược đến giao thừa 2027</span>
                <span>✨</span>
            </p>
            <div id="countdown-grid" class="grid grid-cols-4 gap-2.5 sm:gap-3">
                <div class="bg-white/90 rounded-2xl py-3 px-1 border border-sage-100 shadow-sm">
                    <div id="cd-days" class="text-2xl sm:text-3xl font-bold text-sage-600 tabular-nums">00</div>
                    <div class="text-[11px] font-semibold text-blush-500 mt-0.5">Ngày</div>
                </div>
                <div class="bg-white/90 rounded-2xl py-3 px-1 border border-sage-100 shadow-sm">
                    <div id="cd-hours" class="text-2xl sm:text-3xl font-bold text-sage-600 tabular-nums">00</div>
                    <div class="text-[11px] font-semibold text-blush-500 mt-0.5">Giờ</div>
                </div>
                <div class="bg-white/90 rounded-2xl py-3 px-1 border border-sage-100 shadow-sm">
                    <div id="cd-minutes" class="text-2xl sm:text-3xl font-bold text-sage-600 tabular-nums">00</div>
                    <div class="text-[11px] font-semibold text-blush-500 mt-0.5">Phút</div>
                </div>
                <div class="bg-white/90 rounded-2xl py-3 px-1 border border-sage-100 shadow-sm">
                    <div id="cd-seconds" class="text-2xl sm:text-3xl font-bold text-sage-600 tabular-nums">00</div>
                    <div class="text-[11px] font-semibold text-blush-500 mt-0.5">Giây</div>
                </div>
            </div>
            <!-- Khi đã qua 00:00:00 ngày 01/01/2027 -->
            <div id="newyear-arrived" class="hidden py-3">
                <p class="font-script text-3xl sm:text-4xl text-blush-500">Chúc mừng năm mới 2027! 🎆🌿</p>
                <p class="text-sm text-sage-700 mt-2">Chúc bạn Hươu nhỏ một năm mới rực rỡ, bình an và thật nhiều niềm vui!</p>
            </div>
        </section>

        <!-- Thiệp lời chúc chính (giữ nguyên chính xác từng dòng & emoji) -->
        <section class="glass-card rounded-3xl p-6 sm:p-8 mb-7 relative overflow-hidden fade-in-up" style="animation-delay: 0.2s;">
            <div class="absolute top-0 right-0 w-28 h-28 bg-gradient-to-bl from-blush-100/80 via-sage-100/40 to-transparent rounded-bl-full pointer-events-none"></div>
            <div class="absolute bottom-0 left-0 w-24 h-24 bg-gradient-to-tr from-sage-100/70 to-transparent rounded-tr-full pointer-events-none"></div>

            <div class="flex items-center gap-2.5 mb-4 relative">
                <span class="w-9 h-9 rounded-full bg-sage-100 text-sage-600 flex items-center justify-center text-base shadow-sm">💌</span>
                <h2 class="font-script text-3xl sm:text-4xl text-sage-600">Gửi bạn Hươu nhỏ ❤️</h2>
            </div>

            <div class="relative text-sm sm:text-base leading-relaxed text-sage-700 whitespace-pre-line font-normal">Năm mới chúc cô giáo tiếng Anh của anh luôn xinh đẹp, vui vẻ và hạnh phúc nhé! Chúc em sớm chinh phục và hoàn thành tất cả những dự định mà em đang ấp ủ.

Mong năm 2027 sẽ là một năm thật rực rỡ với em, mọi điều em mong muốn đều dần trở thành hiện thực. À, nếu có một điều ước nhỏ dành cho anh, thì anh mong năm nay sẽ có thêm nhiều cơ hội được trò chuyện và hiểu em hơn. 😊

Happy New Year, cô giáo!</div>
        </section>

        <!-- 4 Thẻ lật tương tác (màu xanh & hồng) -->
        <section class="mb-8 fade-in-up" style="animation-delay: 0.3s;">
            <div class="text-center mb-4">
                <h2 class="font-script text-3xl sm:text-4xl text-sage-600">Những lời chúc nhỏ xinh 🌿</h2>
                <p class="text-xs sm:text-sm text-blush-500 mt-1">Chạm vào từng tấm thẻ để mở lời nhắn bí mật nhé</p>
            </div>

            <div class="grid grid-cols-2 gap-3 sm:gap-4">
                <!-- Thẻ 1 -->
                <div class="flip-card h-36 sm:h-40" onclick="this.classList.toggle('flipped')">
                    <div class="flip-card-inner">
                        <div class="flip-card-front glass-card flex flex-col items-center justify-center p-3 text-center border-blush-200/80">
                            <span class="text-2xl mb-1.5">🌸</span>
                            <span class="text-sm font-bold text-blush-500">Cô giáo xinh đẹp</span>
                            <span class="text-[11px] text-sage-500 mt-1">Chạm để mở</span>
                        </div>
                        <div class="flip-card-back bg-gradient-to-br from-blush-400 to-blush-500 text-white flex items-center justify-center p-3.5 text-center shadow-lg">
                            <p class="text-xs sm:text-sm font-medium leading-snug">
                                Chúc em luôn giữ được nụ cười tươi và năng lượng tích cực mỗi ngày lên lớp!
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Thẻ 2 -->
                <div class="flip-card h-36 sm:h-40" onclick="this.classList.toggle('flipped')">
                    <div class="flip-card-inner">
                        <div class="flip-card-front glass-card flex flex-col items-center justify-center p-3 text-center border-sage-200">
                            <span class="text-2xl mb-1.5">✨</span>
                            <span class="text-sm font-bold text-sage-600">Dự định 2027</span>
                            <span class="text-[11px] text-blush-400 mt-1">Chạm để mở</span>
                        </div>
                        <div class="flip-card-back bg-gradient-to-br from-sage-500 to-sage-600 text-white flex items-center justify-center p-3.5 text-center shadow-lg">
                            <p class="text-xs sm:text-sm font-medium leading-snug">
                                Mọi kế hoạch em đang ấp ủ đều suôn sẻ và sớm về đích thật rực rỡ nhé.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Thẻ 3 -->
                <div class="flip-card h-36 sm:h-40" onclick="this.classList.toggle('flipped')">
                    <div class="flip-card-inner">
                        <div class="flip-card-front glass-card flex flex-col items-center justify-center p-3 text-center border-sage-200">
                            <span class="text-2xl mb-1.5">🌿</span>
                            <span class="text-sm font-bold text-sage-600">Mệnh Mộc xanh tươi</span>
                            <span class="text-[11px] text-blush-400 mt-1">Chạm để mở</span>
                        </div>
                        <div class="flip-card-back bg-gradient-to-br from-sage-400 to-emerald-500 text-white flex items-center justify-center p-3.5 text-center shadow-lg">
                            <p class="text-xs sm:text-sm font-medium leading-snug">
                                Chúc năm mới của em nhẹ nhàng, bình yên và tràn đầy sức sống như cây lá mùa xuân.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Thẻ 4 -->
                <div class="flip-card h-36 sm:h-40" onclick="this.classList.toggle('flipped')">
                    <div class="flip-card-inner">
                        <div class="flip-card-front glass-card flex flex-col items-center justify-center p-3 text-center border-blush-200/80">
                            <span class="text-2xl mb-1.5">🦌</span>
                            <span class="text-sm font-bold text-blush-500">Điều ước nhỏ</span>
                            <span class="text-[11px] text-sage-500 mt-1">Chạm để mở</span>
                        </div>
                        <div class="flip-card-back bg-gradient-to-br from-blush-400 via-pink-400 to-sage-500 text-white flex items-center justify-center p-3.5 text-center shadow-lg">
                            <p class="text-xs sm:text-sm font-medium leading-snug">
                                Hy vọng năm 2027 mình sẽ có thêm thật nhiều buổi trò chuyện vui vẻ cùng nhau! 😊
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Nút bấm nhận lời chúc bí mật -->
        <section class="text-center fade-in-up" style="animation-delay: 0.4s;">
            <button id="secret-btn" type="button"
                class="pulse-soft inline-flex items-center justify-center gap-2 w-full sm:w-auto px-8 py-4 rounded-full bg-gradient-to-r from-sage-500 via-sage-400 to-blush-400 text-white font-semibold text-sm sm:text-base shadow-[0_12px_28px_rgba(63,150,99,0.34)] hover:shadow-[0_16px_34px_rgba(244,83,124,0.4)] active:scale-95 transition-all">
                <span>Nhấn vào đây nhận lời chúc bí mật 🌿</span>
            </button>
            <p class="text-xs text-sage-500 mt-5">
                Dành riêng cho bạn Hươu nhỏ • Đêm 31/12/2026
            </p>
        </section>
    </main>

    <!-- Popup lời chúc bí mật -->
    <div id="secret-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-sage-700/35 backdrop-blur-sm px-5">
        <div id="secret-modal-card" class="bg-cream border-2 border-sage-200 rounded-3xl p-6 sm:p-8 max-w-sm w-full text-center shadow-2xl transform transition-all scale-95 opacity-0">
            <div class="w-16 h-16 mx-auto mb-3 rounded-full bg-gradient-to-br from-sage-100 to-blush-100 flex items-center justify-center text-3xl animate-bounce">
                🦌
            </div>
            <h3 class="font-script text-3xl sm:text-4xl text-sage-600 mb-2">Happy New Year 2027!</h3>
            <p class="text-sm sm:text-base text-sage-700 leading-relaxed mb-5">
                Happy New Year 2027! Chúc bạn Hươu nhỏ một năm mới thật dịu dàng và nhiều niềm vui. Cảm ơn em vì đã xuất hiện! ❤️
            </p>
            <button id="close-secret-modal" type="button"
                class="px-7 py-2.5 rounded-full bg-gradient-to-r from-sage-500 to-blush-400 text-white font-semibold text-sm shadow-md hover:opacity-95 active:scale-95 transition-all">
                Nhận rồi nè 🌸
            </button>
        </div>
    </div>

    <script>
        /* =========================================================
           1. HIỆU ỨNG NỀN: ÁNH SAO & LÁ / HOA / TIM BAY NHẸ
        ========================================================= */
        function createBackgroundSparkles() {
            const count = window.innerWidth < 640 ? 18 : 28;
            const colors = ['#98d0ac', '#ffadc0', '#d4af37', '#ffffff'];
            for (let i = 0; i < count; i++) {
                const dot = document.createElement('div');
                dot.className = 'bg-sparkle';
                const size = Math.random() * 5 + 2;
                dot.style.width = `${size}px`;
                dot.style.height = `${size}px`;
                dot.style.left = `${Math.random() * 100}vw`;
                dot.style.top = `${Math.random() * 100}vh`;
                dot.style.background = colors[Math.floor(Math.random() * colors.length)];
                dot.style.boxShadow = `0 0 ${size * 2.5}px ${dot.style.background}`;
                dot.style.setProperty('--duration', `${Math.random() * 3 + 2.2}s`);
                dot.style.animationDelay = `${Math.random() * 3}s`;
                document.body.appendChild(dot);
            }
        }

        function spawnFloatingItem() {
            const item = document.createElement('div');
            item.className = 'floating-item';
            const symbols = ['🌿', '🍃', '🌸', '💗', '✨', '🌷'];
            item.textContent = symbols[Math.floor(Math.random() * symbols.length)];
            item.style.left = `${Math.random() * 96 + 2}vw`;
            item.style.fontSize = `${Math.random() * 11 + 13}px`;
            item.style.setProperty('--duration', `${Math.random() * 5 + 7}s`);
            item.style.setProperty('--drift', `${(Math.random() - 0.5) * 65}px`);
            item.style.setProperty('--rot', `${(Math.random() - 0.5) * 60}deg`);
            document.body.appendChild(item);
            setTimeout(() => item.remove(), 12500);
        }

        /* =========================================================
           2. HIỆU ỨNG CONFETTI XANH LÁ - HỒNG - VÀNG TRÊN CANVAS
        ========================================================= */
        const canvas = document.getElementById('confetti-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];
        let animId = null;

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        function burstConfetti(amount = 85) {
            const colors = ['#64b383', '#98d0ac', '#3f9663', '#ff7fa0', '#ffd1dc', '#f4537c', '#d4af37'];
            const originX = canvas.width / 2;
            const originY = canvas.height * 0.42;

            for (let i = 0; i < amount; i++) {
                const angle = Math.random() * Math.PI * 2;
                const speed = Math.random() * 7 + 3;
                const randShape = Math.random();
                particles.push({
                    x: originX + (Math.random() - 0.5) * 40,
                    y: originY + (Math.random() - 0.5) * 20,
                    vx: Math.cos(angle) * speed,
                    vy: Math.sin(angle) * speed - 3.5,
                    size: Math.random() * 8 + 5,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    rotation: Math.random() * 360,
                    rotSpeed: (Math.random() - 0.5) * 10,
                    gravity: 0.13,
                    alpha: 1,
                    shape: randShape < 0.35 ? 'heart' : (randShape < 0.65 ? 'leaf' : 'rect')
                });
            }
            if (!animId) updateParticles();
        }

        function drawHeart(ctx, x, y, size, color, rotation) {
            ctx.save();
            ctx.translate(x, y);
            ctx.rotate((rotation * Math.PI) / 180);
            ctx.fillStyle = color;
            ctx.beginPath();
            const topCurveHeight = size * 0.3;
            ctx.moveTo(0, topCurveHeight);
            ctx.bezierCurveTo(0, 0, -size / 2, 0, -size / 2, topCurveHeight);
            ctx.bezierCurveTo(-size / 2, (size + topCurveHeight) / 2, 0, (size + topCurveHeight) / 1.4, 0, size);
            ctx.bezierCurveTo(0, (size + topCurveHeight) / 1.4, size / 2, (size + topCurveHeight) / 2, size / 2, topCurveHeight);
            ctx.bezierCurveTo(size / 2, 0, 0, 0, 0, topCurveHeight);
            ctx.closePath();
            ctx.fill();
            ctx.restore();
        }

        function drawLeaf(ctx, x, y, size, color, rotation) {
            ctx.save();
            ctx.translate(x, y);
            ctx.rotate((rotation * Math.PI) / 180);
            ctx.fillStyle = color;
            ctx.beginPath();
            ctx.ellipse(0, 0, size * 0.75, size * 0.35, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.restore();
        }

        function updateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.x += p.vx;
                p.y += p.vy;
                p.vy += p.gravity;
                p.rotation += p.rotSpeed;
                p.alpha -= 0.008;

                if (p.alpha <= 0 || p.y > canvas.height + 30) {
                    particles.splice(i, 1);
                    continue;
                }

                ctx.globalAlpha = Math.max(p.alpha, 0);
                if (p.shape === 'heart') {
                    drawHeart(ctx, p.x, p.y, p.size * 1.25, p.color, p.rotation);
                } else if (p.shape === 'leaf') {
                    drawLeaf(ctx, p.x, p.y, p.size * 1.2, p.color, p.rotation);
                } else {
                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate((p.rotation * Math.PI) / 180);
                    ctx.fillStyle = p.color;
                    ctx.fillRect(-p.size / 2, -p.size / 4, p.size, p.size / 2);
                    ctx.restore();
                }
            }
            ctx.globalAlpha = 1;

            if (particles.length > 0) {
                animId = requestAnimationFrame(updateParticles);
            } else {
                animId = null;
            }
        }

        /* =========================================================
           3. NHẠC NỀN HỘP NHẠC (WEB AUDIO API)
        ========================================================= */
        let audioCtx = null;
        let isMusicPlaying = false;
        let melodyTimer = null;
        let noteIndex = 0;

        const musicBoxMelody = [
            { f: 523.25, d: 0.5 }, { f: 659.25, d: 0.5 }, { f: 783.99, d: 0.5 }, { f: 1046.5, d: 1.0 },
            { f: 880.00, d: 0.5 }, { f: 783.99, d: 0.5 }, { f: 659.25, d: 1.0 },
            { f: 587.33, d: 0.5 }, { f: 659.25, d: 0.5 }, { f: 783.99, d: 0.5 }, { f: 659.25, d: 0.5 },
            { f: 523.25, d: 1.4 },
            { f: 493.88, d: 0.5 }, { f: 587.33, d: 0.5 }, { f: 783.99, d: 0.5 }, { f: 987.77, d: 1.0 },
            { f: 880.00, d: 0.5 }, { f: 698.46, d: 0.5 }, { f: 587.33, d: 1.0 },
            { f: 523.25, d: 0.5 }, { f: 587.33, d: 0.5 }, { f: 659.25, d: 0.5 }, { f: 587.33, d: 0.5 },
            { f: 523.25, d: 1.5 }
        ];

        function playMusicBoxNote(freq, duration) {
            if (!audioCtx || !isMusicPlaying) return;
            try {
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const overtone = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                const overtoneGain = audioCtx.createGain();

                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, now);

                overtone.type = 'triangle';
                overtone.frequency.setValueAtTime(freq * 2, now);
                overtoneGain.gain.setValueAtTime(0.05, now);

                gain.gain.setValueAtTime(0.0001, now);
                gain.gain.exponentialRampToValueAtTime(0.11, now + 0.03);
                gain.gain.exponentialRampToValueAtTime(0.0001, now + duration + 0.65);

                osc.connect(gain);
                overtone.connect(overtoneGain);
                overtoneGain.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start(now);
                overtone.start(now);
                osc.stop(now + duration + 0.7);
                overtone.stop(now + duration + 0.7);
            } catch (err) {
                console.error('Lỗi phát âm thanh:', err);
            }
        }

        function scheduleNextNote() {
            if (!isMusicPlaying) return;
            const note = musicBoxMelody[noteIndex];
            playMusicBoxNote(note.f, note.d);
            noteIndex = (noteIndex + 1) % musicBoxMelody.length;
            melodyTimer = setTimeout(scheduleNextNote, note.d * 720);
        }

        function updateMusicUI() {
            const label = document.getElementById('music-label');
            const icon = document.getElementById('music-icon');
            if (isMusicPlaying) {
                label.textContent = 'Tắt nhạc';
                icon.classList.add('spin-slow', 'bg-sage-500', 'text-white');
                icon.classList.remove('bg-blush-100', 'text-blush-500');
            } else {
                label.textContent = 'Bật nhạc';
                icon.classList.remove('spin-slow', 'bg-sage-500', 'text-white');
                icon.classList.add('bg-blush-100', 'text-blush-500');
            }
        }

        function toggleMusic(forcePlay = false) {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContextClass();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            if (forcePlay && isMusicPlaying) return;

            isMusicPlaying = forcePlay ? true : !isMusicPlaying;
            clearTimeout(melodyTimer);
            if (isMusicPlaying) {
                scheduleNextNote();
            }
            updateMusicUI();
        }

        document.getElementById('music-toggle').addEventListener('click', () => toggleMusic(false));

        /* =========================================================
           4. MỞ PHONG BÌ
        ========================================================= */
        let isEnvelopeOpened = false;
        function openEnvelope() {
            if (isEnvelopeOpened) return;
            isEnvelopeOpened = true;

            const envelope = document.getElementById('envelope');
            const envelopeScreen = document.getElementById('envelope-screen');
            const mainContent = document.getElementById('main-content');

            envelope.classList.add('open');
            burstConfetti(90);

            try { toggleMusic(true); } catch (e) {}

            setTimeout(() => {
                envelopeScreen.classList.add('opacity-0', 'scale-95', 'pointer-events-none');
                setTimeout(() => {
                    envelopeScreen.classList.add('hidden');
                    mainContent.classList.remove('hidden');
                    window.scrollTo({ top: 0, behavior: 'smooth' });
                }, 650);
            }, 900);
        }

        document.getElementById('open-btn').addEventListener('click', openEnvelope);
        document.getElementById('wax-seal-btn').addEventListener('click', (e) => {
            e.stopPropagation();
            openEnvelope();
        });
        document.getElementById('envelope').addEventListener('click', openEnvelope);

        /* =========================================================
           5. ĐỒNG HỒ ĐẾM NGƯỢC ĐẾN 00:00:00 NGÀY 01/01/2027
        ========================================================= */
        const targetTime = new Date(2027, 0, 1, 0, 0, 0).getTime();
        let hasCelebratedNewYear = false;

        function updateCountdown() {
            const now = Date.now();
            const diff = targetTime - now;

            const grid = document.getElementById('countdown-grid');
            const title = document.getElementById('countdown-title');
            const arrived = document.getElementById('newyear-arrived');

            if (diff <= 0) {
                grid.classList.add('hidden');
                title.classList.add('hidden');
                arrived.classList.remove('hidden');
                if (!hasCelebratedNewYear && isEnvelopeOpened) {
                    hasCelebratedNewYear = true;
                    burstConfetti(130);
                }
                return;
            }

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const minutes = Math.floor((diff / (1000 * 60)) % 60);
            const seconds = Math.floor((diff / 1000) % 60);

            document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
            document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('cd-minutes').textContent = String(minutes).padStart(2, '0');
            document.getElementById('cd-seconds').textContent = String(seconds).padStart(2, '0');
        }

        /* =========================================================
           6. POPUP LỜI CHÚC BÍ MẬT
        ========================================================= */
        const secretBtn = document.getElementById('secret-btn');
        const secretModal = document.getElementById('secret-modal');
        const secretModalCard = document.getElementById('secret-modal-card');
        const closeSecretModal = document.getElementById('close-secret-modal');

        function showSecretModal() {
            burstConfetti(110);
            secretModal.classList.remove('hidden');
            secretModal.classList.add('flex');
            requestAnimationFrame(() => {
                secretModalCard.classList.remove('scale-95', 'opacity-0');
                secretModalCard.classList.add('scale-100', 'opacity-100');
            });
        }

        function hideSecretModal() {
            secretModalCard.classList.remove('scale-100', 'opacity-100');
            secretModalCard.classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                secretModal.classList.add('hidden');
                secretModal.classList.remove('flex');
            }, 250);
        }

        secretBtn.addEventListener('click', showSecretModal);
        closeSecretModal.addEventListener('click', hideSecretModal);
        secretModal.addEventListener('click', (e) => {
            if (e.target === secretModal) hideSecretModal();
        });

        /* =========================================================
           7. KHỞI CHẠY
        ========================================================= */
        window.onload = function () {
            createBackgroundSparkles();
            updateCountdown();
            setInterval(updateCountdown, 1000);
            setInterval(spawnFloatingItem, 950);
        };
    </script>
</body>
</html>
