<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Vận Tải Larue Đà Nẵng - Thuê Xe Tải & Chuyển Trọ Trọn Gói | vantailarue.com</title>
    <meta name="description" content="Vận Tải Larue Đà Nẵng - Chuyên cho thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng, bốc xếp tháo lắp nội thất. Hotline: 0775.685.648.">

    <!-- Ảnh thumbnail (Open Graph / Zalo / Facebook Share) sử dụng trực tiếp ảnh logo trang web -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg">
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Vận Tải Larue">
    <meta property="og:url" content="https://vantailarue.com/">
    <meta property="og:title" content="Vận Tải Larue Đà Nẵng - Chuyển Trọ Trọn Gói & Thuê Xe Tải Giá Rẻ">
    <meta property="og:description" content="Dịch vụ vận tải chuyên nghiệp tại Đà Nẵng: Thuê xe tải 500kg - 2 tấn, chuyển trọ sinh viên, chuyển nhà trọn gói A-Z. Hotline/Zalo: 0775.685.648">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg">
    <meta property="og:image:width" content="600">
    <meta property="og:image:height" content="600">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg">

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        larue: {
                            navy: '#002B5B',      /* Xanh Navy đậm chủ đạo theo logo Larue */
                            blue: '#004A99',      /* Xanh dương nổi bật */
                            light: '#EBF3FB',     /* Nền xanh nhạt tinh tế */
                            gold: '#F5A623',      /* Vàng kim điểm nhấn logo Larue */
                            goldHover: '#D98C12', /* Vàng đậm khi hover */
                            red: '#D62828',       /* Màu giá khuyến mãi chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch trang tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            background-color: #F7F9FC;
            color: #1E293B;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, cân giữa tuyệt đối */
        .larue-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .larue-container {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Menu máy tính: chữ nhỏ gọn, nằm trọn trên 1 hàng, không xuống dòng tên danh mục */
        .desktop-nav-link {
            white-space: nowrap;
            font-size: 12.5px;
            font-weight: 700;
            letter-spacing: 0.02em;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        /* Dropdown menu mượt mà chuẩn Flatsome */
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item:hover .nav-dropdown,
        .nav-item:focus-within .nav-dropdown,
        .nav-item.open .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* =========================================================
           BANNER CHUYÊN NGHIỆP:
           - Điện thoại: đúng kích thước 300 x 250 px, căn giữa chuẩn
           - Máy tính: đúng tỷ lệ 1920 x 1000 px, chiều ngang full container
           ========================================================= */
        .banner-viewport {
            position: relative;
            overflow: hidden;
            margin-left: auto;
            margin-right: auto;
            width: 300px;
            max-width: 100%;
            height: 250px;
            background-color: #001B3A;
            border-radius: 10px;
        }
        @media (min-width: 768px) {
            .banner-viewport {
                width: 100%;
                height: auto;
                aspect-ratio: 1920 / 1000;
                max-height: 760px; /* Tránh quá cao trên màn hình siêu rộng vẫn giữ tỷ lệ cân đối */
                border-radius: 12px;
            }
        }
        @media (min-width: 1920px) {
            .banner-viewport {
                max-height: 1000px;
            }
        }

        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .banner-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* =========================================================
           THẺ SẢN PHẨM / DỊCH VỤ CHUẨN FLATSOME
           ========================================================= */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #E2E8F0;
            border-radius: 8px;
            overflow: hidden;
            transition: transform 0.22s ease, box-shadow 0.22s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        .flatsome-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(0, 43, 91, 0.10);
        }
        .flatsome-img-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background: #EEF2F7;
        }
        .flatsome-img-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.35s ease;
        }
        .flatsome-card:hover .flatsome-img-wrap img {
            transform: scale(1.05);
        }

        /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #D62828;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 9999px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không cắt mất chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 600;
            color: #0F172A;
            word-wrap: break-word;
            overflow-wrap: break-word;
        }
        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        /* Tiêu đề Section kiểu Flatsome có đường gạch ngang hai bên */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 18px;
        }
        .flatsome-section-title::before,
        .flatsome-section-title::after {
            content: "";
            flex: 1;
            height: 2px;
            background: #CBD5E1;
        }
        .flatsome-section-title span {
            font-size: 15px;
            font-weight: 800;
            text-transform: uppercase;
            color: #002B5B;
            letter-spacing: 0.03em;
            text-align: center;
            white-space: nowrap;
        }
        @media (min-width: 768px) {
            .flatsome-section-title span {
                font-size: 19px;
            }
        }

        /* Nút liên hệ nổi bên phải màn hình */
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(214, 40, 40, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(214, 40, 40, 0); }
            100% { box-shadow: 0 0 0 0 rgba(214, 40, 40, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 1.8s infinite;
        }
    </style>
</head>
<body class="bg-[#F7F9FC] text-slate-800 antialiased">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME:
         - Hàng trên: Logo (gọn nhỏ) + Ô tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay)
         - Hàng dưới: Danh mục 1 hàng trên máy tính + Dropdown gọn đẹp
         ========================================================= -->
    <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="larue-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-larue-navy hover:bg-larue-light transition shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo Vận Tải Larue chỉnh gọn nhỏ lại -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <img src="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg"
                        alt="Logo Vận Tải Larue Đà Nẵng"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded-md"
                        onerror="handleImgError(this, '1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg', 'LARUE')">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-larue-navy tracking-tight">VẬN TẢI LARUE</span>
                        <span class="text-[10px] font-medium text-slate-500">vantailarue.com • Đà Nẵng</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm ở hàng trên -->
                <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-2">
                    <div class="relative flex items-center w-full">
                        <input id="header-search-input" type="text"
                            placeholder="Tìm xe tải, chuyển trọ, bốc xếp..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-larue-blue focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-larue-navy hover:bg-larue-blue text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Giỏ hàng chuẩn Flatsome -->
                <button id="cart-open-btn" type="button" aria-label="Giỏ hàng dịch vụ"
                    class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full bg-larue-light hover:bg-larue-navy hover:text-white text-larue-navy font-semibold text-xs sm:text-sm transition shrink-0">
                    <i class="fa-solid fa-cart-shopping text-sm md:text-base"></i>
                    <span class="hidden md:inline text-xs font-bold">Giỏ hàng</span>
                    <span id="cart-count"
                        class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold rounded-full bg-larue-gold text-larue-navy">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục máy tính (1 hàng gọn gàng, không xuống dòng, có dropdown) -->
        <nav class="hidden lg:block bg-larue-navy text-white border-t border-blue-900/50">
            <div class="larue-container">
                <ul class="flex items-center justify-center gap-1 xl:gap-3 h-10">
                    <!-- 1. TRANG CHỦ -->
                    <li class="nav-item relative">
                        <a href="#trang-chu" class="desktop-nav-link flex items-center gap-1 px-3 py-2.5 hover:text-larue-gold">
                            <i class="fa-solid fa-house text-[11px]"></i> TRANG CHỦ
                        </a>
                    </li>

                    <!-- 2. DỊCH VỤ (Dropdown 6 mục) -->
                    <li class="nav-item relative">
                        <button type="button" onclick="scrollToSection('dich-vu')"
                            class="desktop-nav-link flex items-center gap-1.5 px-3 py-2.5 hover:text-larue-gold">
                            <span>DỊCH VỤ</span>
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </button>
                        <div class="nav-dropdown absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
                            <a href="#dich-vu" onclick="filterCategory('xe-tai')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-truck text-larue-gold w-4 text-center"></i> Thuê xe tải chở đồ
                            </a>
                            <a href="#dich-vu" onclick="filterCategory('chuyen-tro-az')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-box-open text-larue-gold w-4 text-center"></i> Chuyển trọ trọn gói (A-Z)
                            </a>
                            <a href="#dich-vu" onclick="filterCategory('sinh-vien')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-graduation-cap text-larue-gold w-4 text-center"></i> Chuyển phòng trọ sinh viên (Giá rẻ)
                            </a>
                            <a href="#dich-vu" onclick="filterCategory('chung-cu')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-building text-larue-gold w-4 text-center"></i> Chuyển nhà / Căn hộ chung cư
                            </a>
                            <a href="#dich-vu" onclick="filterCategory('van-phong')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-briefcase text-larue-gold w-4 text-center"></i> Chuyển văn phòng nhỏ
                            </a>
                            <a href="#dich-vu" onclick="filterCategory('boc-xep')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-people-carry-box text-larue-gold w-4 text-center"></i> Dịch vụ bốc xếp / Tháo lắp nội thất
                            </a>
                        </div>
                    </li>

                    <!-- 3. BẢNG GIÁ (Dropdown 3 mục) -->
                    <li class="nav-item relative">
                        <button type="button" onclick="scrollToSection('bang-gia')"
                            class="desktop-nav-link flex items-center gap-1.5 px-3 py-2.5 hover:text-larue-gold">
                            <span>BẢNG GIÁ</span>
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </button>
                        <div class="nav-dropdown absolute left-0 top-full w-80 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
                            <a href="#bang-gia" onclick="switchPriceTab('tab-xe-tai')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-scale-balanced text-larue-gold w-4 text-center"></i> Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)
                            </a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-tags text-larue-gold w-4 text-center"></i> Bảng giá gói chuyển trọ trọn gói
                            </a>
                            <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="flex items-center gap-2.5 px-4 py-2 text-xs font-medium hover:bg-larue-light hover:text-larue-navy transition">
                                <i class="fa-solid fa-circle-info text-larue-gold w-4 text-center"></i> Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)
                            </a>
                        </div>
                    </li>

                    <!-- 4. QUY TRÌNH -->
                    <li class="nav-item relative">
                        <a href="#quy-trinh" class="desktop-nav-link flex items-center gap-1 px-3 py-2.5 hover:text-larue-gold">
                            QUY TRÌNH
                        </a>
                    </li>

                    <!-- 5. TIN TỨC -->
                    <li class="nav-item relative">
                        <a href="#tin-tuc" class="desktop-nav-link flex items-center gap-1 px-3 py-2.5 hover:text-larue-gold">
                            TIN TỨC
                        </a>
                    </li>

                    <!-- 6. LIÊN HỆ -->
                    <li class="nav-item relative">
                        <a href="#lien-he" class="desktop-nav-link flex items-center gap-1 px-3 py-2.5 hover:text-larue-gold">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục rút gọn trên điện thoại (trượt nhanh 1 chạm + dropdown gọn) -->
        <div class="lg:hidden bg-larue-navy text-white border-t border-blue-900/40">
            <div class="flex items-center justify-between px-2 py-1.5 text-[11px] font-bold">
                <a href="#trang-chu" class="px-1.5 py-1 hover:text-larue-gold whitespace-nowrap">TRANG CHỦ</a>
                <button type="button" onclick="openMobileMenu('mobile-sub-dichvu')" class="px-1.5 py-1 hover:text-larue-gold flex items-center gap-1 whitespace-nowrap">
                    DỊCH VỤ <i class="fa-solid fa-caret-down text-[10px]"></i>
                </button>
                <button type="button" onclick="openMobileMenu('mobile-sub-banggia')" class="px-1.5 py-1 hover:text-larue-gold flex items-center gap-1 whitespace-nowrap">
                    BẢNG GIÁ <i class="fa-solid fa-caret-down text-[10px]"></i>
                </button>
                <a href="#quy-trinh" class="px-1.5 py-1 hover:text-larue-gold whitespace-nowrap">QUY TRÌNH</a>
                <a href="#tin-tuc" class="px-1.5 py-1 hover:text-larue-gold whitespace-nowrap">TIN TỨC</a>
                <a href="#lien-he" class="px-1.5 py-1 hover:text-larue-gold whitespace-nowrap">LIÊN HỆ</a>
            </div>
        </div>
    </header>

    <!-- DRAWER MENU ĐIỆN THOẠI (Có nút Dropdown mượt mà) -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[285px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-larue-navy text-white">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg" alt="Vận Tải Larue" class="h-8 w-auto rounded bg-white p-0.5"
                    onerror="handleImgError(this, '1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg', 'LARUE')">
                <span class="font-bold text-sm">VẬN TẢI LARUE</span>
            </div>
            <button id="mobile-drawer-close" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/15">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-xs font-semibold text-slate-700">
            <a href="#trang-chu" onclick="closeMobileDrawer()" class="flex items-center gap-2.5 px-4 py-3.5 hover:bg-larue-light text-larue-navy">
                <i class="fa-solid fa-house w-4 text-larue-gold"></i> TRANG CHỦ
            </a>

            <!-- Dropdown DỊCH VỤ -->
            <div>
                <button type="button" onclick="toggleMobileSub('mobile-sub-dichvu', 'icon-sub-dv')"
                    class="w-full flex items-center justify-between px-4 py-3.5 hover:bg-larue-light text-larue-navy">
                    <span class="flex items-center gap-2.5"><i class="fa-solid fa-truck-fast w-4 text-larue-gold"></i> DỊCH VỤ</span>
                    <i id="icon-sub-dv" class="fa-solid fa-chevron-down text-[11px] transition-transform duration-200"></i>
                </button>
                <div id="mobile-sub-dichvu" class="hidden bg-slate-50 pl-9 pr-3 py-1.5 space-y-1 font-medium text-slate-600">
                    <a href="#dich-vu" onclick="filterCategory('xe-tai'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Thuê xe tải chở đồ</a>
                    <a href="#dich-vu" onclick="filterCategory('chuyen-tro-az'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Chuyển trọ trọn gói (A-Z)</a>
                    <a href="#dich-vu" onclick="filterCategory('sinh-vien'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                    <a href="#dich-vu" onclick="filterCategory('chung-cu'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Chuyển nhà / Căn hộ chung cư</a>
                    <a href="#dich-vu" onclick="filterCategory('van-phong'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Chuyển văn phòng nhỏ</a>
                    <a href="#dich-vu" onclick="filterCategory('boc-xep'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
                </div>
            </div>

            <!-- Dropdown BẢNG GIÁ -->
            <div>
                <button type="button" onclick="toggleMobileSub('mobile-sub-banggia', 'icon-sub-bg')"
                    class="w-full flex items-center justify-between px-4 py-3.5 hover:bg-larue-light text-larue-navy">
                    <span class="flex items-center gap-2.5"><i class="fa-solid fa-tags w-4 text-larue-gold"></i> BẢNG GIÁ</span>
                    <i id="icon-sub-bg" class="fa-solid fa-chevron-down text-[11px] transition-transform duration-200"></i>
                </button>
                <div id="mobile-sub-banggia" class="hidden bg-slate-50 pl-9 pr-3 py-1.5 space-y-1 font-medium text-slate-600">
                    <a href="#bang-gia" onclick="switchPriceTab('tab-xe-tai'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</a>
                    <a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Bảng giá gói chuyển trọ trọn gói</a>
                    <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi'); closeMobileDrawer()" class="block py-2 hover:text-larue-navy">Phụ phí (phí chờ, đi tỉnh, lên lầu)</a>
                </div>
            </div>

            <a href="#quy-trinh" onclick="closeMobileDrawer()" class="flex items-center gap-2.5 px-4 py-3.5 hover:bg-larue-light text-larue-navy">
                <i class="fa-solid fa-list-check w-4 text-larue-gold"></i> QUY TRÌNH ĐẶT XE
            </a>
            <a href="#tin-tuc" onclick="closeMobileDrawer()" class="flex items-center gap-2.5 px-4 py-3.5 hover:bg-larue-light text-larue-navy">
                <i class="fa-solid fa-newspaper w-4 text-larue-gold"></i> TIN TỨC
            </a>
            <a href="#lien-he" onclick="closeMobileDrawer()" class="flex items-center gap-2.5 px-4 py-3.5 hover:bg-larue-light text-larue-navy">
                <i class="fa-solid fa-phone-volume w-4 text-larue-gold"></i> LIÊN HỆ & BÁO GIÁ
            </a>
        </div>

        <div class="p-3 bg-slate-50 border-t border-slate-200 text-[11px] text-slate-600">
            <p class="font-bold text-larue-navy">Vận Tải Larue Đà Nẵng</p>
            <p class="mt-0.5"><i class="fa-solid fa-phone text-larue-gold mr-1"></i> 0775.685.648</p>
            <p class="mt-0.5"><i class="fa-solid fa-globe text-larue-gold mr-1"></i> vantailarue.com</p>
        </div>
    </aside>

    <!-- =========================================================
         MAIN CONTENT (Cấu trúc từng Section đơn giản dễ dựng lại UX Builder Flatsome)
         ========================================================= -->
    <main id="trang-chu" class="w-full pb-12">

        <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 giây sang phải)
             - Desktop: 1920 x 1000 px (tỷ lệ chuẩn)
             - Mobile: 300 x 250 px (căn giữa, chữ nổi bật, cách xa viền, không mất chữ) -->
        <section class="larue-container pt-3 md:pt-4 pb-4">
            <div id="banner-viewport" class="banner-viewport shadow-lg select-none">
                <div id="banner-track" class="banner-track">

                    <!-- BANNER 1 -->
                    <div class="banner-slide">
                        <!-- Ảnh nền thực tế mờ nhẹ + lớp phủ màu nền đậm đọc cực rõ chữ -->
                        <img src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                            alt="Vận Tải Larue Đà Nẵng - Thuê xe tải chở đồ"
                            class="absolute inset-0 w-full h-full object-cover opacity-30"
                            onerror="handleImgError(this, '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I', 'VAN TAI LARUE')">
                        <div class="absolute inset-0 bg-gradient-to-r from-[#001836]/95 via-[#002B5B]/90 to-[#001F44]/85"></div>

                        <!-- Nội dung nằm trọn trong banner, cách xa viền trên cả điện thoại và máy tính -->
                        <div class="relative z-10 w-full h-full flex items-center px-7 py-5 md:px-16 lg:px-24">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-10 items-center">
                                <div class="md:col-span-7 text-left space-y-2 md:space-y-5">
                                    <p class="text-[10px] md:text-sm font-bold uppercase tracking-widest text-larue-gold">
                                        VẬN TẢI LARUE • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-[15px] leading-snug md:text-4xl lg:text-5xl font-extrabold text-white md:leading-tight">
                                        Thuê Xe Tải & Chuyển Trọ Trọn Gói Đà Nẵng
                                    </h1>
                                    <p class="text-[11px] leading-relaxed md:text-base lg:text-lg text-slate-200 max-w-xl">
                                        Đa dạng xe tải 500kg – 2 tấn, hỗ trợ sinh viên giá rẻ, bốc xếp an toàn, báo giá minh bạch không phát sinh.
                                    </p>
                                    <div class="pt-1 md:pt-2 flex items-center gap-2 md:gap-3">
                                        <a href="#form-bao-gia"
                                            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-larue-gold hover:bg-larue-goldHover text-larue-navy font-extrabold text-[11px] md:text-sm shadow-md transition">
                                            Nhận Báo Giá <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                        </a>
                                        <a href="#bang-gia"
                                            class="inline-flex items-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg border border-white/50 hover:bg-white/10 text-white font-semibold text-[11px] md:text-sm transition">
                                            Xem Bảng Giá
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh thực tế gọn đẹp hiển thị bên phải trên máy tính -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-md rounded-xl overflow-hidden border-2 border-larue-gold/70 shadow-2xl bg-[#001836]">
                                        <img src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                                            alt="Xe tải chở đồ Vận Tải Larue"
                                            class="w-full aspect-[4/3] object-cover"
                                            onerror="handleImgError(this, '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I', 'XE TAI LARUE')">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="banner-slide">
                        <img src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                            alt="Chuyển nhà căn hộ và văn phòng Vận Tải Larue"
                            class="absolute inset-0 w-full h-full object-cover opacity-30"
                            onerror="handleImgError(this, '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0', 'CHUYEN NHA LARUE')">
                        <div class="absolute inset-0 bg-gradient-to-r from-[#001C3D]/95 via-[#003366]/90 to-[#001B38]/85"></div>

                        <!-- Nội dung nằm trọn trong banner, cách xa viền -->
                        <div class="relative z-10 w-full h-full flex items-center px-7 py-5 md:px-16 lg:px-24">
                            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-10 items-center">
                                <div class="md:col-span-7 text-left space-y-2 md:space-y-5">
                                    <p class="text-[10px] md:text-sm font-bold uppercase tracking-widest text-larue-gold">
                                        CHUYỂN NHÀ A-Z • PHỤC VỤ 24/7
                                    </p>
                                    <h2 class="text-[15px] leading-snug md:text-4xl lg:text-5xl font-extrabold text-white md:leading-tight">
                                        Chuyển Căn Hộ, Văn Phòng & Tháo Lắp Nội Thất
                                    </h2>
                                    <p class="text-[11px] leading-relaxed md:text-base lg:text-lg text-slate-200 max-w-xl">
                                        Đội ngũ bốc xếp tận tâm, bọc lót kỹ lưỡng bằng màng PE & thùng carton, đúng giờ hẹn tại mọi quận Đà Nẵng.
                                    </p>
                                    <div class="pt-1 md:pt-2 flex items-center gap-2 md:gap-3">
                                        <a href="#dich-vu"
                                            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-larue-gold hover:bg-larue-goldHover text-larue-navy font-extrabold text-[11px] md:text-sm shadow-md transition">
                                            Chọn Dịch Vụ <i class="fa-solid fa-truck text-[10px] md:text-xs"></i>
                                        </a>
                                        <a href="tel:0775685648"
                                            class="inline-flex items-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg border border-white/50 hover:bg-white/10 text-white font-semibold text-[11px] md:text-sm transition">
                                            0775.685.648
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh thực tế gọn đẹp hiển thị bên phải trên máy tính -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-md rounded-xl overflow-hidden border-2 border-larue-gold/70 shadow-2xl bg-[#001836]">
                                        <img src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                                            alt="Chuyển trọ trọn gói A-Z Larue"
                                            class="w-full aspect-[4/3] object-cover"
                                            onerror="handleImgError(this, '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0', 'CHUYEN TRO A-Z')">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng banner nhỏ gọn sát viền an toàn -->
                <button id="banner-prev" type="button" aria-label="Banner trước"
                    class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-20 w-6 h-6 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-larue-gold hover:text-larue-navy text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-[10px] md:text-sm"></i>
                </button>
                <button id="banner-next" type="button" aria-label="Banner tiếp theo"
                    class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-20 w-6 h-6 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-larue-gold hover:text-larue-navy text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-[10px] md:text-sm"></i>
                </button>

                <!-- Chấm chỉ báo slide -->
                <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToBanner(0)" id="banner-dot-0" aria-label="Slide 1"
                        class="w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-larue-gold transition-all"></button>
                    <button type="button" onclick="goToBanner(1)" id="banner-dot-1" aria-label="Slide 2"
                        class="w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
                </div>
            </div>
        </section>

        <!-- SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (Chữ danh mục nhỏ gọn, chuẩn UX Builder Grid) -->
        <section class="larue-container py-4 md:py-6">
            <div class="flatsome-section-title">
                <span>Danh Mục Dịch Vụ</span>
            </div>

            <div class="grid grid-cols-3 md:grid-cols-6 gap-2 sm:gap-3">
                <button type="button" onclick="filterCategory('xe-tai')"
                    class="cat-shortcut bg-white border border-slate-200 hover:border-larue-navy rounded-lg p-2.5 text-center transition shadow-sm flex flex-col items-center justify-center gap-1.5">
                    <div class="w-10 h-10 rounded-full bg-larue-light text-larue-navy flex items-center justify-center">
                        <i class="fa-solid fa-truck text-base"></i>
                    </div>
                    <span class="text-[11px] sm:text-xs font-semibold text-slate-800 leading-tight">Thuê xe tải chở đồ</span>
                </button>

                <button type="button" onclick="filterCategory('chuyen-tro-az')"
                    class="cat-shortcut bg-white border border-slate-200 hover:border-larue-navy rounded-lg p-2.5 text-center transition shadow-sm flex flex-col items-center justify-center gap-1.5">
                    <div class="w-10 h-10 rounded-full bg-larue-light text-larue-navy flex items-center justify-center">
                        <i class="fa-solid fa-box-open text-base"></i>
                    </div>
                    <span class="text-[11px] sm:text-xs font-semibold text-slate-800 leading-tight">Chuyển trọ trọn gói (A-Z)</span>
                </button>

                <button type="button" onclick="filterCategory('sinh-vien')"
                    class="cat-shortcut bg-white border border-slate-200 hover:border-larue-navy rounded-lg p-2.5 text-center transition shadow-sm flex flex-col items-center justify-center gap-1.5">
                    <div class="w-10 h-10 rounded-full bg-larue-light text-larue-navy flex items-center justify-center">
                        <i class="fa-solid fa-graduation-cap text-base"></i>
                    </div>
                    <span class="text-[11px] sm:text-xs font-semibold text-slate-800 leading-tight">Chuyển trọ sinh viên</span>
                </button>

                <button type="button" onclick="filterCategory('chung-cu')"
                    class="cat-shortcut bg-white border border-slate-200 hover:border-larue-navy rounded-lg p-2.5 text-center transition shadow-sm flex flex-col items-center justify-center gap-1.5">
                    <div class="w-10 h-10 rounded-full bg-larue-light text-larue-navy flex items-center justify-center">
                        <i class="fa-solid fa-building text-base"></i>
                    </div>
                    <span class="text-[11px] sm:text-xs font-semibold text-slate-800 leading-tight">Chuyển nhà / Chung cư</span>
                </button>

                <button type="button" onclick="filterCategory('van-phong')"
                    class="cat-shortcut bg-white border border-slate-200 hover:border-larue-navy rounded-lg p-2.5 text-center transition shadow-sm flex flex-col items-center justify-center gap-1.5">
                    <div class="w-10 h-10 rounded-full bg-larue-light text-larue-navy flex items-center justify-center">
                        <i class="fa-solid fa-briefcase text-base"></i>
                    </div>
                    <span class="text-[11px] sm:text-xs font-semibold text-slate-800 leading-tight">Chuyển văn phòng nhỏ</span>
                </button>

                <button type="button" onclick="filterCategory('boc-xep')"
                    class="cat-shortcut bg-white border border-slate-200 hover:border-larue-navy rounded-lg p-2.5 text-center transition shadow-sm flex flex-col items-center justify-center gap-1.5">
                    <div class="w-10 h-10 rounded-full bg-larue-light text-larue-navy flex items-center justify-center">
                        <i class="fa-solid fa-people-carry-box text-base"></i>
                    </div>
                    <span class="text-[11px] sm:text-xs font-semibold text-slate-800 leading-tight">Bốc xếp / Tháo lắp</span>
                </button>
            </div>
        </section>

        <!-- SECTION 3: DỊCH VỤ / SẢN PHẨM CHUẨN FLATSOME
             - 2 cột trên điện thoại, 3-4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không mất chữ
             - % giảm giá ở góc trái bên trên, giá gốc gạch ngang + giá giảm -->
        <section id="dich-vu" class="larue-container py-5 md:py-7 scroll-mt-24">
            <div class="flatsome-section-title">
                <span>Dịch Vụ Vận Tải Nổi Bật</span>
            </div>

            <!-- Bộ lọc danh mục nhỏ gọn -->
            <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-5">
                <button type="button" data-filter="all" onclick="filterCategory('all')"
                    class="filter-btn active-filter px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-larue-navy text-white transition">
                    Tất cả dịch vụ
                </button>
                <button type="button" data-filter="xe-tai" onclick="filterCategory('xe-tai')"
                    class="filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition">
                    Thuê xe tải
                </button>
                <button type="button" data-filter="chuyen-tro-az" onclick="filterCategory('chuyen-tro-az')"
                    class="filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition">
                    Chuyển trọ A-Z
                </button>
                <button type="button" data-filter="sinh-vien" onclick="filterCategory('sinh-vien')"
                    class="filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition">
                    Trọ sinh viên
                </button>
                <button type="button" data-filter="chung-cu" onclick="filterCategory('chung-cu')"
                    class="filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition">
                    Nhà / Chung cư
                </button>
                <button type="button" data-filter="van-phong" onclick="filterCategory('van-phong')"
                    class="filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition">
                    Văn phòng
                </button>
                <button type="button" data-filter="boc-xep" onclick="filterCategory('boc-xep')"
                    class="filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition">
                    Bốc xếp / Tháo lắp
                </button>
            </div>

            <!-- Lưới sản phẩm chuẩn Flatsome: 2 cột trên điện thoại, 3 cột tablet, 4 cột desktop -->
            <div id="product-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Render bằng JavaScript để đồng bộ tìm kiếm, lọc danh mục và giỏ hàng -->
            </div>

            <div id="no-product-msg" class="hidden text-center py-8 bg-white rounded-lg border border-slate-200 mt-3">
                <p class="text-sm text-slate-600">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
                <button type="button" onclick="resetSearch()" class="mt-2 px-4 py-1.5 bg-larue-navy text-white text-xs font-semibold rounded-md">
                    Xem tất cả dịch vụ
                </button>
            </div>
        </section>

        <!-- SECTION 4: BẢNG GIÁ VẬN CHUYỂN CHI TIẾT (3 TAB RÕ RÀNG) -->
        <section id="bang-gia" class="larue-container py-5 md:py-7 scroll-mt-24">
            <div class="flatsome-section-title">
                <span>Bảng Giá Dịch Vụ Đà Nẵng</span>
            </div>

            <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                <!-- Thanh chọn Tab Bảng Giá -->
                <div class="grid grid-cols-1 sm:grid-cols-3 border-b border-slate-200 bg-slate-50">
                    <button type="button" id="btn-tab-xe-tai" onclick="switchPriceTab('tab-xe-tai')"
                        class="price-tab-btn px-4 py-3 text-xs sm:text-sm font-bold text-larue-navy bg-white border-b-2 border-larue-navy transition text-center">
                        1. Thuê Xe Theo Tải Trọng
                    </button>
                    <button type="button" id="btn-tab-tron-goi" onclick="switchPriceTab('tab-tron-goi')"
                        class="price-tab-btn px-4 py-3 text-xs sm:text-sm font-bold text-slate-600 hover:text-larue-navy border-b-2 border-transparent transition text-center">
                        2. Gói Chuyển Trọ Trọn Gói
                    </button>
                    <button type="button" id="btn-tab-phu-phi" onclick="switchPriceTab('tab-phu-phi')"
                        class="price-tab-btn px-4 py-3 text-xs sm:text-sm font-bold text-slate-600 hover:text-larue-navy border-b-2 border-transparent transition text-center">
                        3. Phụ Phí (Chờ, Đi Tỉnh, Lên Lầu)
                    </button>
                </div>

                <!-- TAB 1: Bảng giá thuê xe theo tải trọng -->
                <div id="tab-xe-tai" class="price-tab-content p-3 sm:p-5">
                    <p class="text-xs text-slate-600 mb-3">
                        Bảng giá thuê xe tải chở đồ nội thành Đà Nẵng (tài xế hỗ trợ sắp xếp đồ trên thùng xe):
                    </p>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-larue-navy text-white">
                                    <th class="p-2.5 sm:p-3 font-semibold rounded-tl-md">Loại Xe Tải</th>
                                    <th class="p-2.5 sm:p-3 font-semibold">Kích Thước Thùng</th>
                                    <th class="p-2.5 sm:p-3 font-semibold">Giá Mở Cửa (4km đầu)</th>
                                    <th class="p-2.5 sm:p-3 font-semibold">Từ Km Thứ 5</th>
                                    <th class="p-2.5 sm:p-3 font-semibold rounded-tr-md">Phù Hợp</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200">
                                <tr class="hover:bg-larue-light/50">
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Xe tải 500kg</td>
                                    <td class="p-2.5 sm:p-3">2.0m × 1.3m × 1.3m</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">180.000đ</td>
                                    <td class="p-2.5 sm:p-3">12.000đ / km</td>
                                    <td class="p-2.5 sm:p-3">Phòng trọ sinh viên, đồ nhỏ gọn</td>
                                </tr>
                                <tr class="hover:bg-larue-light/50 bg-slate-50/50">
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Xe tải 1 tấn</td>
                                    <td class="p-2.5 sm:p-3">3.0m × 1.6m × 1.6m</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">250.000đ</td>
                                    <td class="p-2.5 sm:p-3">14.000đ / km</td>
                                    <td class="p-2.5 sm:p-3">Trọ 2-3 người, tủ lạnh, máy giặt</td>
                                </tr>
                                <tr class="hover:bg-larue-light/50">
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Xe tải 1.5 tấn</td>
                                    <td class="p-2.5 sm:p-3">3.5m × 1.7m × 1.7m</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">320.000đ</td>
                                    <td class="p-2.5 sm:p-3">16.000đ / km</td>
                                    <td class="p-2.5 sm:p-3">Căn hộ 1-2 PN, văn phòng nhỏ</td>
                                </tr>
                                <tr class="hover:bg-larue-light/50 bg-slate-50/50">
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Xe tải 2 tấn</td>
                                    <td class="p-2.5 sm:p-3">4.3m × 1.8m × 1.8m</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">420.000đ</td>
                                    <td class="p-2.5 sm:p-3">19.000đ / km</td>
                                    <td class="p-2.5 sm:p-3">Nhà nguyên căn, hàng hóa cồng kềnh</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
                <div id="tab-tron-goi" class="price-tab-content hidden p-3 sm:p-5">
                    <p class="text-xs text-slate-600 mb-3">
                        Gói chuyển trọ trọn gói đã bao gồm xe tải + nhân công bốc xếp 2 đầu + bọc lót cơ bản:
                    </p>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-3 sm:gap-4">
                        <div class="border border-slate-200 rounded-lg p-4 bg-slate-50/60 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm font-bold text-larue-navy">Gói Sinh Viên Giá Rẻ</h3>
                                <p class="text-xl font-extrabold text-larue-red mt-1">350.000đ <span class="text-xs font-normal text-slate-500">/ chuyến</span></p>
                                <ul class="mt-3 space-y-1.5 text-xs text-slate-700">
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>Xe tải 500kg (dưới 5km)</li>
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>1 nhân viên hỗ trợ bốc xếp cùng khách</li>
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>Tặng dây chằng, bạt che mưa nắng</li>
                                </ul>
                            </div>
                            <button type="button" onclick="selectQuoteService('Chuyển phòng trọ sinh viên (Giá rẻ)')"
                                class="mt-4 w-full py-2 rounded-md bg-larue-navy hover:bg-larue-blue text-white text-xs font-bold transition">
                                Đặt Gói Này
                            </button>
                        </div>

                        <div class="border-2 border-larue-navy rounded-lg p-4 bg-white flex flex-col justify-between shadow-sm">
                            <div>
                                <h3 class="text-sm font-bold text-larue-navy">Gói Chuyển Trọ Trọn Gói (A-Z)</h3>
                                <p class="text-xl font-extrabold text-larue-red mt-1">590.000đ <span class="text-xs font-normal text-slate-500">/ chuyến</span></p>
                                <ul class="mt-3 space-y-1.5 text-xs text-slate-700">
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>Xe tải 1 tấn (dưới 7km nội thành)</li>
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>2 nhân viên bốc xếp trọn gói 2 đầu</li>
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>Bọc màng PE bảo vệ tủ lạnh, máy giặt</li>
                                </ul>
                            </div>
                            <button type="button" onclick="selectQuoteService('Chuyển trọ trọn gói (A-Z)')"
                                class="mt-4 w-full py-2 rounded-md bg-larue-gold hover:bg-larue-goldHover text-larue-navy text-xs font-extrabold transition">
                                Đặt Gói A-Z
                            </button>
                        </div>

                        <div class="border border-slate-200 rounded-lg p-4 bg-slate-50/60 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm font-bold text-larue-navy">Gói Căn Hộ / Nhà Nguyên Căn</h3>
                                <p class="text-xl font-extrabold text-larue-red mt-1">1.150.000đ <span class="text-xs font-normal text-slate-500">/ chuyến</span></p>
                                <ul class="mt-3 space-y-1.5 text-xs text-slate-700">
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>Xe tải 1.5 – 2 tấn thùng rộng</li>
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>3 nhân viên bốc xếp & tháo lắp giường tủ</li>
                                    <li><i class="fa-solid fa-check text-larue-gold mr-1.5"></i>Đóng thùng carton, bọc chống sốc an toàn</li>
                                </ul>
                            </div>
                            <button type="button" onclick="selectQuoteService('Chuyển nhà / Căn hộ chung cư')"
                                class="mt-4 w-full py-2 rounded-md bg-larue-navy hover:bg-larue-blue text-white text-xs font-bold transition">
                                Nhận Tư Vấn
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TAB 3: Phụ phí minh bạch -->
                <div id="tab-phu-phi" class="price-tab-content hidden p-3 sm:p-5">
                    <p class="text-xs text-slate-600 mb-3">
                        Vận Tải Larue cam kết báo trước mọi phụ phí nếu có, tuyệt đối không thu thêm ngoài thỏa thuận:
                    </p>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-larue-navy text-white">
                                    <th class="p-2.5 sm:p-3 font-semibold">Loại Phụ Phí</th>
                                    <th class="p-2.5 sm:p-3 font-semibold">Mức Phí Tham Khảo</th>
                                    <th class="p-2.5 sm:p-3 font-semibold">Ghi Chú Áp Dụng</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200">
                                <tr>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Phí chờ xe</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">60.000đ – 80.000đ / giờ</td>
                                    <td class="p-2.5 sm:p-3">Miễn phí 30 phút chờ đầu tiên khi bốc hàng</td>
                                </tr>
                                <tr class="bg-slate-50/50">
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Phí đi tỉnh (Hội An, Tam Kỳ, Huế...)</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">Từ 11.000đ / km</td>
                                    <td class="p-2.5 sm:p-3">Giảm 30% chiều về khi đặt xe 2 chiều</td>
                                </tr>
                                <tr>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Phí bưng bê lên lầu (Thang bộ)</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">50.000đ – 100.000đ / tầng</td>
                                    <td class="p-2.5 sm:p-3">Miễn phí tầng trệt; tòa nhà có thang máy giảm 50%</td>
                                </tr>
                                <tr class="bg-slate-50/50">
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-navy">Hẻm nhỏ xe không vào được</td>
                                    <td class="p-2.5 sm:p-3 font-bold text-larue-red">50.000đ – 150.000đ</td>
                                    <td class="p-2.5 sm:p-3">Hỗ trợ xe đẩy tay chuyên dụng từ hẻm ra xe tải</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 5: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (4 BƯỚC ĐƠN GIẢN) -->
        <section id="quy-trinh" class="larue-container py-5 md:py-7 scroll-mt-24">
            <div class="flatsome-section-title">
                <span>Quy Trình Đặt Xe & Vận Chuyển</span>
            </div>

            <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
                <div class="bg-white rounded-lg border border-slate-200 p-4 text-center shadow-sm">
                    <div class="w-10 h-10 mx-auto rounded-full bg-larue-navy text-larue-gold font-extrabold text-sm flex items-center justify-center mb-2.5">
                        01
                    </div>
                    <h3 class="text-xs sm:text-sm font-bold text-larue-navy mb-1">Tiếp Nhận & Báo Giá</h3>
                    <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
                        Khách gọi 0775.685.648 hoặc gửi form. Tư vấn loại xe phù hợp và báo giá trọn gói trong 3 phút.
                    </p>
                </div>

                <div class="bg-white rounded-lg border border-slate-200 p-4 text-center shadow-sm">
                    <div class="w-10 h-10 mx-auto rounded-full bg-larue-navy text-larue-gold font-extrabold text-sm flex items-center justify-center mb-2.5">
                        02
                    </div>
                    <h3 class="text-xs sm:text-sm font-bold text-larue-navy mb-1">Xác Nhận Lịch Xe</h3>
                    <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
                        Chốt thời gian, địa chỉ bốc hàng và số lượng nhân công. Điều xe đúng giờ hẹn có mặt sau 15 phút.
                    </p>
                </div>

                <div class="bg-white rounded-lg border border-slate-200 p-4 text-center shadow-sm">
                    <div class="w-10 h-10 mx-auto rounded-full bg-larue-navy text-larue-gold font-extrabold text-sm flex items-center justify-center mb-2.5">
                        03
                    </div>
                    <h3 class="text-xs sm:text-sm font-bold text-larue-navy mb-1">Bọc Lót & Vận Chuyển</h3>
                    <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
                        Tháo lắp nội thất, bọc màng PE chống trầy, sắp xếp khoa học lên xe tải thùng kín an toàn tuyệt đối.
                    </p>
                </div>

                <div class="bg-white rounded-lg border border-slate-200 p-4 text-center shadow-sm">
                    <div class="w-10 h-10 mx-auto rounded-full bg-larue-navy text-larue-gold font-extrabold text-sm flex items-center justify-center mb-2.5">
                        04
                    </div>
                    <h3 class="text-xs sm:text-sm font-bold text-larue-navy mb-1">Nghiệm Thu & Thanh Toán</h3>
                    <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed">
                        Sắp đặt đồ đạc vào vị trí mới theo yêu cầu. Khách kiểm tra nguyên vẹn rồi mới thanh toán.
                    </p>
                </div>
            </div>
        </section>

        <!-- SECTION 6: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <section id="form-bao-gia" class="larue-container py-5 md:py-7 scroll-mt-24">
            <div class="bg-larue-navy rounded-xl p-4 sm:p-6 lg:p-8 text-white shadow-md">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <p class="text-xs font-bold uppercase tracking-wider text-larue-gold">Báo Giá Nhanh Trong 3 Phút</p>
                        <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">
                            Gửi Yêu Cầu Đặt Xe & Nhận Báo Giá Ưu Đãi
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                            Để lại thông tin quãng đường và loại đồ đạc, đội ngũ điều phối Vận Tải Larue tại Đà Nẵng sẽ gọi lại tư vấn phương án tiết kiệm chi phí nhất cho bạn.
                        </p>
                        <div class="pt-1 space-y-2 text-xs sm:text-sm text-slate-100">
                            <p><i class="fa-solid fa-location-dot text-larue-gold w-5"></i> Khu vực phục vụ: Toàn thành phố Đà Nẵng & đi tỉnh</p>
                            <p><i class="fa-solid fa-phone text-larue-gold w-5"></i> Hotline / Zalo: <a href="tel:0775685648" class="font-bold text-larue-gold hover:underline">0775.685.648</a></p>
                            <p><i class="fa-solid fa-clock text-larue-gold w-5"></i> Hoạt động: 06:00 – 22:00 (Hỗ trợ đặt trước 24/7)</p>
                        </div>
                    </div>

                    <form id="quote-form" class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-5 shadow-lg space-y-3">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                    class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-larue-navy">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="q-phone" type="tel" required placeholder="VD: 0775 685 648"
                                    class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-larue-navy">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần thuê</label>
                                <select id="q-service" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-larue-navy">
                                    <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                                </select>
                            </div>
                            <div>
                                <label for="q-truck" class="block text-xs font-semibold text-slate-700 mb-1">Tải trọng xe dự kiến</label>
                                <select id="q-truck" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-larue-navy">
                                    <option value="Chưa rõ (cần tư vấn)">Chưa rõ (cần tư vấn)</option>
                                    <option value="Xe tải 500kg">Xe tải 500kg</option>
                                    <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                                    <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                                    <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                                </select>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="q-from" class="block text-xs font-semibold text-slate-700 mb-1">Điểm đi (Đà Nẵng)</label>
                                <input id="q-from" type="text" placeholder="VD: Hải Châu, Liên Chiểu..."
                                    class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-larue-navy">
                            </div>
                            <div>
                                <label for="q-to" class="block text-xs font-semibold text-slate-700 mb-1">Điểm đến</label>
                                <input id="q-to" type="text" placeholder="VD: Sơn Trà, Ngũ Hành Sơn..."
                                    class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-larue-navy">
                            </div>
                        </div>

                        <div>
                            <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú đồ đạc & thời gian chuyển</label>
                            <textarea id="q-note" rows="2" placeholder="VD: Có 1 tủ lạnh, 1 máy giặt, 2 thùng đồ, cần chuyển sáng mai..."
                                class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-larue-navy"></textarea>
                        </div>

                        <div class="flex flex-col sm:flex-row gap-2 pt-1">
                            <button type="submit"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-larue-gold hover:bg-larue-goldHover text-larue-navy font-extrabold text-xs sm:text-sm transition shadow">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i> GỬI YÊU CẦU BÁO GIÁ
                            </button>
                            <a href="https://zalo.me/0775685648" target="_blank" rel="noopener noreferrer"
                                class="py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white font-bold text-xs sm:text-sm text-center transition">
                                Nhắn Zalo Nhanh
                            </a>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- SECTION 7: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ (3 ẢNH GOOGLE DRIVE) -->
        <section id="tin-tuc" class="larue-container py-5 md:py-7 scroll-mt-24">
            <div class="flatsome-section-title">
                <span>Tin Tức & Kinh Nghiệm Vận Chuyển</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <!-- Bài viết 1 -->
                <article class="bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76"
                            alt="Kinh nghiệm thuê xe tải chuyển trọ sinh viên Đà Nẵng tiết kiệm"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleImgError(this, '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76', 'TIN TUC 1')">
                    </div>
                    <div class="p-4 flex-1 flex flex-col">
                        <p class="text-[11px] text-slate-500 mb-1"><i class="fa-regular fa-calendar mr-1 text-larue-gold"></i> Kinh nghiệm chuyển trọ</p>
                        <h3 class="text-sm font-bold text-larue-navy leading-snug mb-2">
                            5 Mẹo Chuyển Phòng Trọ Sinh Viên Tại Đà Nẵng Nhanh Gọn, Tiết Kiệm Chi Phí
                        </h3>
                        <p class="text-xs text-slate-600 leading-relaxed flex-1">
                            Hướng dẫn phân loại đồ đạc, chọn xe tải 500kg – 1 tấn phù hợp và cách sắp xếp khung giờ tránh kẹt xe tại Đà Nẵng...
                        </p>
                        <button type="button" onclick="openArticleModal(0)"
                            class="mt-3 self-start text-xs font-bold text-larue-blue hover:text-larue-gold transition">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right ml-1 text-[10px]"></i>
                        </button>
                    </div>
                </article>

                <!-- Bài viết 2 -->
                <article class="bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0"
                            alt="Cách bọc lót đồ điện tử tủ lạnh máy giặt khi chuyển nhà"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleImgError(this, '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0', 'TIN TUC 2')">
                    </div>
                    <div class="p-4 flex-1 flex flex-col">
                        <p class="text-[11px] text-slate-500 mb-1"><i class="fa-regular fa-calendar mr-1 text-larue-gold"></i> Hướng dẫn đóng gói</p>
                        <h3 class="text-sm font-bold text-larue-navy leading-snug mb-2">
                            Cách Đóng Gói Tủ Lạnh, Máy Giặt Và Đồ Dễ Vỡ An Toàn Khi Chuyển Căn Hộ
                        </h3>
                        <p class="text-xs text-slate-600 leading-relaxed flex-1">
                            Quy chuẩn xả đông tủ lạnh trước 4 giờ, cố định lồng máy giặt và bọc màng PE chống trầy xước khi di chuyển lên xuống lầu...
                        </p>
                        <button type="button" onclick="openArticleModal(1)"
                            class="mt-3 self-start text-xs font-bold text-larue-blue hover:text-larue-gold transition">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right ml-1 text-[10px]"></i>
                        </button>
                    </div>
                </article>

                <!-- Bài viết 3 -->
                <article class="bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img src="https://lh3.googleusercontent.com/d/1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt"
                            alt="Lưu ý chọn kích thước xe tải chở hàng phù hợp"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleImgError(this, '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt', 'TIN TUC 3')">
                    </div>
                    <div class="p-4 flex-1 flex flex-col">
                        <p class="text-[11px] text-slate-500 mb-1"><i class="fa-regular fa-calendar mr-1 text-larue-gold"></i> Kiến thức vận tải</p>
                        <h3 class="text-sm font-bold text-larue-navy leading-snug mb-2">
                            Nên Thuê Xe Tải 500kg, 1 Tấn Hay 2 Tấn Khi Chuyển Nhà & Văn Phòng Nhỏ?
                        </h3>
                        <p class="text-xs text-slate-600 leading-relaxed flex-1">
                            So sánh kích thước thùng xe và khả năng di chuyển vào kiệt hẻm Đà Nẵng giúp bạn chọn đúng tải trọng không lãng phí...
                        </p>
                        <button type="button" onclick="openArticleModal(2)"
                            class="mt-3 self-start text-xs font-bold text-larue-blue hover:text-larue-gold transition">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right ml-1 text-[10px]"></i>
                        </button>
                    </div>
                </article>
            </div>
        </section>

        <!-- SECTION 8: ĐƯA GOOGLE MAP ĐÀ NẴNG & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="larue-container py-5 md:py-7 scroll-mt-24">
            <div class="flatsome-section-title">
                <span>Bản Đồ Đà Nẵng & Fanpage Chính Thức</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                <!-- Cột 1: Bản đồ Google Map Đà Nẵng -->
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                        <h3 class="text-xs sm:text-sm font-bold text-larue-navy">
                            <i class="fa-solid fa-map-location-dot text-larue-gold mr-1.5"></i> Vị Trí Vận Tải Larue - Đà Nẵng
                        </h3>
                        <a href="https://maps.google.com/?q=Da+Nang,Vietnam" target="_blank" rel="noopener noreferrer"
                            class="text-[11px] font-semibold text-larue-blue hover:underline">
                            Mở bản đồ lớn
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
                        <iframe
                            title="Bản đồ Vận Tải Larue Đà Nẵng"
                            src="https://www.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

                <!-- Cột 2: Fanpage Facebook Vận Tải Larue -->
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                        <h3 class="text-xs sm:text-sm font-bold text-larue-navy">
                            <i class="fa-brands fa-facebook text-[#1877F2] mr-1.5"></i> Fanpage Facebook Vận Tải Larue
                        </h3>
                        <a href="https://www.facebook.com/Tieunhi2009/" target="_blank" rel="noopener noreferrer"
                            class="text-[11px] font-semibold text-[#1877F2] hover:underline">
                            Theo dõi trang
                        </a>
                    </div>
                    <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between gap-3">
                        <!-- Nhúng Facebook Page Plugin chuẩn -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50 flex justify-center">
                            <iframe
                                title="Fanpage Vận Tải Larue"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FTieunhi2009%2F&tabs=timeline&width=500&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="500"
                                height="230"
                                style="border:none;overflow:hidden;max-width:100%;"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <!-- Khối hiển thị thông tin Fanpage trực quan (đảm bảo đẹp ngay cả khi trình duyệt chặn iframe Facebook) -->
                        <div class="flex flex-wrap items-center justify-between gap-3 p-3 rounded-lg bg-larue-light border border-blue-100">
                            <div class="flex items-center gap-2.5">
                                <img src="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg"
                                    alt="Fanpage Vận Tải Larue"
                                    class="w-10 h-10 rounded-full object-contain bg-white border border-slate-200 p-0.5"
                                    onerror="handleImgError(this, '1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg', 'FB')">
                                <div>
                                    <p class="text-xs sm:text-sm font-bold text-larue-navy">Vận Tải Larue - Đà Nẵng</p>
                                    <p class="text-[11px] text-slate-600">facebook.com/Tieunhi2009</p>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/Tieunhi2009/" target="_blank" rel="noopener noreferrer"
                                class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition">
                                <i class="fa-brands fa-facebook-f"></i> Vào Fanpage
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
         ========================================================= -->
    <footer class="bg-larue-navy text-slate-200 border-t-4 border-larue-gold">
        <div class="larue-container py-8 md:py-10">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8 text-xs sm:text-sm">
                <!-- Cột 1: Giới thiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg"
                            alt="Logo Vận Tải Larue"
                            class="h-10 w-auto bg-white rounded-md p-1"
                            onerror="handleImgError(this, '1nKaoYpyrO1KBGNtMDEXhU5YCZe3IpAQg', 'LARUE')">
                        <div>
                            <p class="font-extrabold text-white text-base">VẬN TẢI LARUE</p>
                            <p class="text-[11px] text-larue-gold">vantailarue.com</p>
                        </div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Đơn vị chuyên cho thuê xe tải chở đồ, chuyển phòng trọ sinh viên, chuyển nhà trọn gói A-Z và bốc xếp tháo lắp nội thất uy tín hàng đầu tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Liên kết nhanh -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">
                        Danh Mục Dịch Vụ
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#dich-vu" onclick="filterCategory('xe-tai')" class="hover:text-larue-gold transition">Thuê xe tải chở đồ Đà Nẵng</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('chuyen-tro-az')" class="hover:text-larue-gold transition">Chuyển trọ trọn gói (A-Z)</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('sinh-vien')" class="hover:text-larue-gold transition">Chuyển phòng trọ sinh viên giá rẻ</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('chung-cu')" class="hover:text-larue-gold transition">Chuyển nhà / Căn hộ chung cư</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('van-phong')" class="hover:text-larue-gold transition">Chuyển văn phòng nhỏ</a></li>
                        <li><a href="#dich-vu" onclick="filterCategory('boc-xep')" class="hover:text-larue-gold transition">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Thông tin liên hệ -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">
                        Thông Tin Liên Hệ
                    </h4>
                    <ul class="space-y-2.5 text-xs text-slate-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-larue-gold mt-0.5"></i>
                            <span>Địa chỉ: Thành phố Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-larue-gold"></i>
                            <span>Hotline / Zalo: <a href="tel:0775685648" class="font-bold text-white hover:text-larue-gold">0775.685.648</a></span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-larue-gold"></i>
                            <span>Website: vantailarue.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-larue-gold"></i>
                            <a href="https://www.facebook.com/Tieunhi2009/" target="_blank" rel="noopener noreferrer" class="hover:text-larue-gold underline">
                                Fanpage: facebook.com/Tieunhi2009
                            </a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="bg-[#001D3D] py-3 text-center text-[11px] text-slate-400">
            © 2026 Vận Tải Larue (vantailarue.com) - Đà Nẵng. Hotline: 0775.685.648.
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
         Tương thích hoàn hảo trên máy tính và điện thoại, không che nội dung
         ========================================================= -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/Tieunhi2009/" target="_blank" rel="noopener noreferrer" aria-label="Facebook Vận Tải Larue"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0775685648" target="_blank" rel="noopener noreferrer" aria-label="Nhắn Zalo 0775.685.648"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition">
            <span class="font-extrabold text-[11px] w-5 h-5 rounded-full bg-white text-[#0068FF] flex items-center justify-center leading-none">Z</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0775685648" aria-label="Gọi Hotline 0775.685.648"
            class="hotline-pulse flex items-center gap-2 bg-larue-red hover:bg-red-700 text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition">
            <i class="fa-solid fa-phone-volume text-base w-5 text-center"></i>
            <span class="hidden sm:inline text-xs font-extrabold">0775.685.648</span>
        </a>
    </div>

    <!-- =========================================================
         GIỎ HÀNG DRAWER (CHUẨN FLATSOME)
         ========================================================= -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[320px] max-w-[90vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-larue-navy text-white">
            <h3 class="font-bold text-sm flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping text-larue-gold"></i> Giỏ Dịch Vụ Đã Chọn
            </h3>
            <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>

        <div id="cart-items" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Render bằng JS -->
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cart-total" class="font-extrabold text-larue-red text-base">0đ</span>
            </div>
            <button type="button" onclick="checkoutFromCart()"
                class="w-full py-2.5 rounded-lg bg-larue-gold hover:bg-larue-goldHover text-larue-navy font-extrabold text-xs sm:text-sm transition">
                Gửi Yêu Cầu Đặt Lịch Ngay
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL ĐỌC BÀI VIẾT TIN TỨC
         ========================================================= -->
    <div id="article-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3">
        <div class="bg-white rounded-xl max-w-lg w-full max-h-[85vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-larue-navy text-white px-4 py-3 flex items-center justify-between">
                <span class="text-xs font-bold uppercase text-larue-gold">Tin Tức Vận Tải Larue</span>
                <button type="button" onclick="closeArticleModal()" class="w-7 h-7 rounded hover:bg-white/15 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="article-modal-body" class="p-4 sm:p-5 space-y-3"></div>
        </div>
    </div>

    <!-- TOAST THÔNG BÁO THÂN THIỆN (Không dùng alert) -->
    <div id="toast-box" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden bg-larue-navy text-white px-4 py-2.5 rounded-lg shadow-xl border border-larue-gold text-xs sm:text-sm font-semibold text-center max-w-[90vw]">
    </div>

    <!-- =========================================================
         JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ TƯƠNG TÁC
         ========================================================= -->
    <script>
        /* Hàm dự phòng tải ảnh Google Drive nếu bị giới hạn mạng */
        function handleImgError(img, fileId, label) {
            try {
                if (!img.dataset.retry) {
                    img.dataset.retry = "1";
                    img.src = "https://drive.google.com/thumbnail?id=" + fileId + "&sz=w1000";
                } else {
                    img.onerror = null;
                    img.src = "https://placehold.co/600x450/002B5B/F5A623?text=" + encodeURIComponent(label || "VAN TAI LARUE");
                }
            } catch (e) {
                img.onerror = null;
            }
        }

        /* Danh sách dịch vụ / sản phẩm chuẩn Flatsome với đúng ảnh thực tế từ Google Drive */
        const SERVICES = [
            {
                id: 1,
                category: "xe-tai",
                categoryLabel: "Thuê xe tải chở đồ",
                name: "Thuê Xe Tải 500kg Chở Đồ Nội Thành Đà Nẵng",
                oldPrice: 220000,
                price: 180000,
                discount: 18,
                unit: "/ chuyến",
                fileId: "1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
            },
            {
                id: 2,
                category: "chuyen-tro-az",
                categoryLabel: "Chuyển trọ trọn gói (A-Z)",
                name: "Gói Chuyển Trọ Trọn Gói (A-Z) Bao Bốc Xếp 2 Đầu",
                oldPrice: 700000,
                price: 590000,
                discount: 16,
                unit: "/ gói",
                fileId: "1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
            },
            {
                id: 3,
                category: "sinh-vien",
                categoryLabel: "Chuyển trọ sinh viên",
                name: "Chuyển Phòng Trọ Sinh Viên Giá Rẻ Đà Nẵng",
                oldPrice: 420000,
                price: 350000,
                discount: 17,
                unit: "/ gói",
                fileId: "1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt"
            },
            {
                id: 4,
                category: "chung-cu",
                categoryLabel: "Chuyển nhà / Chung cư",
                name: "Chuyển Nhà & Căn Hộ Chung Cư Trọn Gói An Toàn",
                oldPrice: 1350000,
                price: 1150000,
                discount: 15,
                unit: "/ gói",
                fileId: "1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
            },
            {
                id: 5,
                category: "van-phong",
                categoryLabel: "Chuyển văn phòng nhỏ",
                name: "Dịch Vụ Chuyển Văn Phòng Nhỏ, Cửa Hàng Nhanh Gọn",
                oldPrice: 1100000,
                price: 920000,
                discount: 16,
                unit: "/ gói",
                fileId: "14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN"
            },
            {
                id: 6,
                category: "boc-xep",
                categoryLabel: "Bốc xếp / Tháo lắp",
                name: "Dịch Vụ Bốc Xếp Hàng Hóa & Tháo Lắp Nội Thất",
                oldPrice: 350000,
                price: 280000,
                discount: 20,
                unit: "/ nhân công",
                fileId: "1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D"
            },
            {
                id: 7,
                category: "xe-tai",
                categoryLabel: "Thuê xe tải chở đồ",
                name: "Thuê Xe Tải 1 Tấn – 1.5 Tấn Thùng Kín Chở Hàng",
                oldPrice: 300000,
                price: 250000,
                discount: 17,
                unit: "/ chuyến",
                fileId: "1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
            },
            {
                id: 8,
                category: "xe-tai",
                categoryLabel: "Thuê xe tải chở đồ",
                name: "Thuê Xe Tải 2 Tấn Chở Đồ Đà Nẵng & Đi Tỉnh",
                oldPrice: 490000,
                price: 420000,
                discount: 14,
                unit: "/ chuyến",
                fileId: "1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
            }
        ];

        /* Nội dung chi tiết 3 bài viết tin tức */
        const ARTICLES = [
            {
                title: "5 Mẹo Chuyển Phòng Trọ Sinh Viên Tại Đà Nẵng Nhanh Gọn, Tiết Kiệm Chi Phí",
                fileId: "1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76",
                content: [
                    "1. Thanh lý trước đồ cũ không dùng đến giúp giảm số lượng thùng đồ và có thể chọn xe tải nhỏ 500kg tiết kiệm chi phí tối đa.",
                    "2. Đóng gói quần áo vào túi nilon lớn hoặc vali, sách vở xếp vào thùng carton vừa tay để dễ bưng bê lên xuống lầu.",
                    "3. Rủ bạn bè phụ bốc xếp hai đầu hoặc chọn gói Chuyển Phòng Trọ Sinh Viên của Vận Tải Larue chỉ từ 350.000đ.",
                    "4. Đặt xe trước 1 ngày và tránh khung giờ cao điểm (17h-18h30) để xe di chuyển nhanh nhất."
                ]
            },
            {
                title: "Cách Đóng Gói Tủ Lạnh, Máy Giặt Và Đồ Dễ Vỡ An Toàn Khi Chuyển Căn Hộ",
                fileId: "1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0",
                content: [
                    "• Với tủ lạnh: Ngắt điện xả đông và lau khô trước khi chuyển ít nhất 3-4 tiếng. Dùng băng keo cố định cửa tủ và bọc màng PE chống trầy.",
                    "• Với máy giặt: Xả sạch nước trong ống thoát, tháo dây cấp nước cất gọn vào trong lồng giặt.",
                    "• Với đồ thủy tinh, chén bát: Quấn giấy báo hoặc xốp nổ từng món và ghi chú 'HÀNG DỄ VỠ' ngoài thùng.",
                    "• Đội ngũ bốc xếp của Vận Tải Larue luôn mang theo màng PE và chăn dạ lót thùng xe để bảo vệ tài sản của bạn."
                ]
            },
            {
                title: "Nên Thuê Xe Tải 500kg, 1 Tấn Hay 2 Tấn Khi Chuyển Nhà & Văn Phòng Nhỏ?",
                fileId: "1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt",
                content: [
                    "• Xe tải 500kg (thùng 2m): Dễ luồn lách vào các kiệt nhỏ Đà Nẵng, phù hợp phòng trọ 1-2 người ít đồ nội thất lớn.",
                    "• Xe tải 1 tấn (thùng 3m): Phù hợp phòng trọ đầy đủ tiện nghi có tủ lạnh, máy giặt, nệm và bàn học.",
                    "• Xe tải 1.5 – 2 tấn (thùng 3.5m – 4.3m): Tối ưu cho căn hộ chung cư, nhà nguyên căn hoặc chuyển văn phòng nhỏ có nhiều bàn ghế.",
                    "• Gọi ngay 0775.685.648 để được tư vấn chọn đúng xe chỉ trong 1 chuyến duy nhất."
                ]
            }
        ];

        let currentFilter = "all";
        let currentSearch = "";
        let cart = [];

        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ".") + "đ";
        }

        /* =========================================================
           HIỂN THỊ LƯỚI SẢN PHẨM CHUẨN FLATSOME
           ========================================================= */
        function renderProducts() {
            const grid = document.getElementById("product-grid");
            const emptyMsg = document.getElementById("no-product-msg");

            const filtered = SERVICES.filter(item => {
                const matchCat = currentFilter === "all" || item.category === currentFilter;
                const q = currentSearch.trim().toLowerCase();
                const matchSearch = !q || item.name.toLowerCase().includes(q) || item.categoryLabel.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (filtered.length === 0) {
                grid.innerHTML = "";
                emptyMsg.classList.remove("hidden");
                return;
            }
            emptyMsg.classList.add("hidden");

            grid.innerHTML = filtered.map(item => `
                <div class="flatsome-card">
                    <div class="flatsome-img-wrap">
                        <!-- % giảm giá góc trái bên trên chuẩn Flatsome -->
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img src="https://lh3.googleusercontent.com/d/${item.fileId}"
                             alt="${item.name}"
                             loading="lazy"
                             onerror="handleImgError(this, '${item.fileId}', '${item.categoryLabel}')">
                    </div>

                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] uppercase tracking-wide text-slate-400 font-semibold mb-1">
                                ${item.categoryLabel}
                            </p>
                            <h3 class="flatsome-product-title mb-2">
                                ${item.name}
                            </h3>
                        </div>

                        <div>
                            <!-- Giá gốc gạch ngang và giá giảm chuẩn Flatsome -->
                            <div class="flex flex-wrap items-baseline gap-1.5 mb-2.5">
                                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-xs sm:text-sm font-extrabold text-larue-red">${formatVND(item.price)}</span>
                                <span class="text-[10px] text-slate-500">${item.unit}</span>
                            </div>

                            <button type="button" onclick="addToCart(${item.id})"
                                class="w-full py-1.5 sm:py-2 px-2 rounded-md bg-larue-navy hover:bg-larue-gold hover:text-larue-navy text-white text-[11px] sm:text-xs font-bold transition flex items-center justify-center gap-1.5">
                                <i class="fa-solid fa-cart-plus text-[11px]"></i> Đặt dịch vụ
                            </button>
                        </div>
                    </div>
                </div>
            `).join("");
        }

        function filterCategory(cat) {
            currentFilter = cat;
            document.querySelectorAll(".filter-btn").forEach(btn => {
                if (btn.dataset.filter === cat) {
                    btn.className = "filter-btn active-filter px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-larue-navy text-white transition";
                } else {
                    btn.className = "filter-btn px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-larue-navy transition";
                }
            });
            renderProducts();
            const sec = document.getElementById("dich-vu");
            if (sec) sec.scrollIntoView({ behavior: "smooth", block: "start" });
        }

        function resetSearch() {
            currentSearch = "";
            document.getElementById("header-search-input").value = "";
            filterCategory("all");
        }

        /* Tìm kiếm ở thanh header */
        document.getElementById("header-search-form").addEventListener("submit", function (e) {
            e.preventDefault();
            currentSearch = document.getElementById("header-search-input").value;
            currentFilter = "all";
            renderProducts();
            document.getElementById("dich-vu").scrollIntoView({ behavior: "smooth" });
        });

        /* =========================================================
           BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG
           ========================================================= */
        let bannerIndex = 0;
        const totalBanners = 2;
        let bannerTimer = null;

        function updateBannerUI() {
            const track = document.getElementById("banner-track");
            if (!track) return;
            track.style.transform = `translateX(-${bannerIndex * 100}%)`;

            for (let i = 0; i < totalBanners; i++) {
                const dot = document.getElementById(`banner-dot-${i}`);
                if (dot) {
                    dot.className = i === bannerIndex
                        ? "w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-larue-gold transition-all"
                        : "w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/50 hover:bg-white transition-all";
                }
            }
        }

        function nextBanner() {
            bannerIndex = (bannerIndex + 1) % totalBanners;
            updateBannerUI();
        }

        function prevBanner() {
            bannerIndex = (bannerIndex - 1 + totalBanners) % totalBanners;
            updateBannerUI();
        }

        function goToBanner(idx) {
            bannerIndex = idx;
            updateBannerUI();
            restartBannerAutoplay();
        }

        function restartBannerAutoplay() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(nextBanner, 3000); /* Tự trượt đúng 3 giây */
        }

        document.getElementById("banner-next").addEventListener("click", () => { nextBanner(); restartBannerAutoplay(); });
        document.getElementById("banner-prev").addEventListener("click", () => { prevBanner(); restartBannerAutoplay(); });

        /* Vuốt tay trên điện thoại cho banner */
        (function initBannerTouch() {
            const vp = document.getElementById("banner-viewport");
            let startX = 0;
            vp.addEventListener("touchstart", (e) => { startX = e.touches[0].clientX; }, { passive: true });
            vp.addEventListener("touchend", (e) => {
                const diff = e.changedTouches[0].clientX - startX;
                if (Math.abs(diff) > 40) {
                    if (diff < 0) nextBanner(); else prevBanner();
                    restartBannerAutoplay();
                }
            }, { passive: true });
        })();

        /* =========================================================
           MENU ĐIỆN THOẠI & DROPDOWN
           ========================================================= */
        const mobileDrawer = document.getElementById("mobile-drawer");
        const mobileOverlay = document.getElementById("mobile-drawer-overlay");

        function openMobileMenu(expandSubId) {
            mobileDrawer.classList.remove("-translate-x-full");
            mobileOverlay.classList.remove("hidden");
            if (expandSubId) {
                const sub = document.getElementById(expandSubId);
                if (sub) sub.classList.remove("hidden");
            }
        }
        function closeMobileDrawer() {
            mobileDrawer.classList.add("-translate-x-full");
            mobileOverlay.classList.add("hidden");
        }
        function toggleMobileSub(subId, iconId) {
            const el = document.getElementById(subId);
            const icon = document.getElementById(iconId);
            if (!el) return;
            const isHidden = el.classList.toggle("hidden");
            if (icon) icon.style.transform = isHidden ? "rotate(0deg)" : "rotate(180deg)";
        }

        document.getElementById("mobile-menu-btn").addEventListener("click", () => openMobileMenu());
        document.getElementById("mobile-drawer-close").addEventListener("click", closeMobileDrawer);
        mobileOverlay.addEventListener("click", closeMobileDrawer);

        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) el.scrollIntoView({ behavior: "smooth" });
        }

        /* =========================================================
           TAB BẢNG GIÁ
           ========================================================= */
        function switchPriceTab(tabId) {
            document.querySelectorAll(".price-tab-content").forEach(el => el.classList.add("hidden"));
            document.querySelectorAll(".price-tab-btn").forEach(btn => {
                btn.className = "price-tab-btn px-4 py-3 text-xs sm:text-sm font-bold text-slate-600 hover:text-larue-navy border-b-2 border-transparent transition text-center";
            });
            const target = document.getElementById(tabId);
            const activeBtn = document.getElementById("btn-" + tabId);
            if (target) target.classList.remove("hidden");
            if (activeBtn) {
                activeBtn.className = "price-tab-btn px-4 py-3 text-xs sm:text-sm font-bold text-larue-navy bg-white border-b-2 border-larue-navy transition text-center";
            }
        }

        function selectQuoteService(serviceName) {
            const selectEl = document.getElementById("q-service");
            if (selectEl) selectEl.value = serviceName;
            document.getElementById("form-bao-gia").scrollIntoView({ behavior: "smooth" });
            showToast("Đã chọn dịch vụ: " + serviceName);
        }

        /* =========================================================
           GIỎ HÀNG DỊCH VỤ (FLATSOME CART DRAWER)
           ========================================================= */
        const cartDrawer = document.getElementById("cart-drawer");
        const cartOverlay = document.getElementById("cart-overlay");

        function openCart() {
            cartDrawer.classList.remove("translate-x-full");
            cartOverlay.classList.remove("hidden");
        }
        function closeCart() {
            cartDrawer.classList.add("translate-x-full");
            cartOverlay.classList.add("hidden");
        }
        document.getElementById("cart-open-btn").addEventListener("click", openCart);
        document.getElementById("cart-close-btn").addEventListener("click", closeCart);
        cartOverlay.addEventListener("click", closeCart);

        function addToCart(serviceId) {
            const item = SERVICES.find(s => s.id === serviceId);
            if (!item) return;
            const existing = cart.find(c => c.id === serviceId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            renderCart();
            showToast("Đã thêm \"" + item.name + "\" vào giỏ dịch vụ!");
        }

        function updateCartQty(serviceId, delta) {
            const idx = cart.findIndex(c => c.id === serviceId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) cart.splice(idx, 1);
            renderCart();
        }

        function renderCart() {
            const container = document.getElementById("cart-items");
            const countEl = document.getElementById("cart-count");
            const totalEl = document.getElementById("cart-total");

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

            countEl.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400">
                        <i class="fa-solid fa-truck-fast text-3xl mb-2 opacity-50"></i>
                        <p class="text-xs">Chưa có dịch vụ nào trong giỏ.</p>
                    </div>`;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="https://lh3.googleusercontent.com/d/${item.fileId}" alt="${item.name}"
                        class="w-14 h-14 rounded object-cover shrink-0"
                        onerror="handleImgError(this, '${item.fileId}', 'LARUE')">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-slate-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-extrabold text-larue-red mt-0.5">${formatVND(item.price)}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty(${item.id}, -1)"
                                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty(${item.id}, 1)"
                                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join("");
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast("Vui lòng chọn ít nhất 1 dịch vụ trước khi đặt lịch.");
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join("; ");
            document.getElementById("q-note").value = "Đặt các dịch vụ đã chọn: " + summary;
            closeCart();
            document.getElementById("form-bao-gia").scrollIntoView({ behavior: "smooth" });
            showToast("Đã điền dịch vụ vào form báo giá. Vui lòng nhập SĐT để hoàn tất!");
        }

        /* =========================================================
           XỬ LÝ FORM YÊU CẦU BÁO GIÁ
           ========================================================= */
        document.getElementById("quote-form").addEventListener("submit", function (e) {
            e.preventDefault();
            const name = document.getElementById("q-name").value.trim();
            const phone = document.getElementById("q-phone").value.trim();
            if (!name || !phone) {
                showToast("Vui lòng nhập đầy đủ Họ tên và Số điện thoại!");
                return;
            }
            showToast("Cảm ơn " + name + "! Vận Tải Larue đã nhận yêu cầu và sẽ gọi lại số " + phone + " sau ít phút.");
            this.reset();
        });

        /* =========================================================
           MODAL ĐỌC BÀI VIẾT TIN TỨC
           ========================================================= */
        function openArticleModal(idx) {
            const art = ARTICLES[idx];
            if (!art) return;
            const body = document.getElementById("article-modal-body");
            body.innerHTML = `
                <img src="https://lh3.googleusercontent.com/d/${art.fileId}" alt="${art.title}"
                    class="w-full aspect-[16/10] object-cover rounded-lg"
                    onerror="handleImgError(this, '${art.fileId}', 'TIN TUC')">
                <h3 class="text-base font-extrabold text-larue-navy leading-snug">${art.title}</h3>
                <div class="space-y-2 text-xs sm:text-sm text-slate-700 leading-relaxed">
                    ${art.content.map(p => `<p>${p}</p>`).join("")}
                </div>
                <div class="pt-3 border-t border-slate-200 flex items-center justify-between">
                    <span class="text-xs font-semibold text-slate-600">Cần hỗ trợ nhanh: 0775.685.648</span>
                    <button type="button" onclick="closeArticleModal(); scrollToSection('form-bao-gia')"
                        class="px-4 py-2 rounded-lg bg-larue-gold text-larue-navy text-xs font-bold">
                        Nhận Báo Giá
                    </button>
                </div>
            `;
            const modal = document.getElementById("article-modal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeArticleModal() {
            const modal = document.getElementById("article-modal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        /* Toast thông báo tự ẩn */
        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById("toast-box");
            box.textContent = msg;
            box.classList.remove("hidden");
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => box.classList.add("hidden"), 3500);
        }

        /* Khởi chạy khi tải trang */
        window.addEventListener("load", function () {
            renderProducts();
            renderCart();
            updateBannerUI();
            restartBannerAutoplay();
        });
    </script>
</body>
</html>
