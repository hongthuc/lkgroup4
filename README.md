<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>LK GROUP - Tư Vấn Nông Học, Farm Bền Vững & Chuỗi Giá Trị Trầm Hương Việt Nam</title>
    <meta name="description" content="LK GROUP (lkgroup.com) chuyên tư vấn nông học, trồng cây ngắn ngày & dài ngày, đầu tư farm nông lâm nghiệp bền vững và phát triển chuỗi giá trị trầm hương Việt Nam.">

    <!-- Meta Thumbnail khi chia sẻ link trang web (sử dụng Logo LK GROUP) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="LK GROUP">
    <meta property="og:url" content="https://lkgroup.com">
    <meta property="og:title" content="LK GROUP - Tư Vấn Nông Học, Đầu Tư Farm & Chuỗi Giá Trị Trầm Hương Việt Nam">
    <meta property="og:description" content="Chuyên tư vấn nông học, trồng cây ngắn & dài ngày, đầu tư farm nông lâm nghiệp bền vững, phát triển chuỗi giá trị trầm hương Việt Nam. Hotline: 0984.113.366">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w1000">
    <meta property="og:image:alt" content="Logo LK GROUP">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="LK GROUP - Nông Lâm Nghiệp Bền Vững & Trầm Hương Việt Nam">
    <meta name="twitter:description" content="Tư vấn nông học, phát triển farm bền vững và chuỗi giá trị trầm hương Việt Nam.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w1000">

    <!-- Favicon từ Logo LK GROUP -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w200">

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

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
                        // Bảng màu thương hiệu theo tông Logo Nông Lâm & Trầm Hương LK Group
                        lk: {
                            green: '#14532D',       // Xanh rừng sâu chủ đạo
                            greenLight: '#1E6F42',  // Xanh lá nông học sáng hơn cho hover
                            greenSoft: '#F2F7F3',   // Nền xanh nhạt Flatsome
                            gold: '#B6812E',        // Vàng nâu trầm hương điểm nhấn
                            goldLight: '#D4A14B',   // Vàng sáng tinh tế
                            dark: '#1C2420',        // Chữ tiêu đề đậm dễ đọc
                            muted: '#526058',       // Chữ nội dung phụ
                            border: '#E2E9E4'       // Viền mảnh kiểu Flatsome
                        }
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh cho bố cục Flatsome chuẩn 95% trên desktop & chống tràn viền tuyệt đối -->
    <style>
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
            color: #1C2420;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện: 94% trên điện thoại, đúng 95% trên máy tính */
        .lk-container {
            width: 94%;
            max-width: 94%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .lk-container {
                width: 95%;
                max-width: 95%;
            }
        }

        /* Đường gạch chân tiêu đề đặc trưng Flatsome UX Builder */
        .flatsome-heading {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .flatsome-heading::after {
            content: '';
            position: absolute;
            left: 50%;
            bottom: 0;
            transform: translateX(-50%);
            width: 64px;
            height: 3px;
            background: linear-gradient(90deg, #14532D, #B6812E);
            border-radius: 999px;
        }
        .flatsome-heading-left::after {
            left: 0;
            transform: none;
        }

        /* Dropdown menu Flatsome mượt trên máy tính */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item:hover > .nav-dropdown,
        .nav-item:focus-within > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner 2 slide đồng nhất tuyệt đối kích thước bằng CSS Grid chồng lớp */
        .banner-stack {
            display: grid;
            grid-template-columns: 1fr;
            width: 100%;
            position: relative;
            overflow: hidden;
        }
        .banner-slide {
            grid-area: 1 / 1;
            width: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
            position: relative;
        }
        .banner-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Hiệu ứng thẻ Flatsome nhẹ nhàng */
        .flatsome-card {
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }
        .flatsome-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 24px -8px rgba(20, 83, 45, 0.14);
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.45); }
            70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }
        .hotline-pulse {
            animation: softPulse 2s infinite;
        }

        /* Đảm bảo ảnh và iframe không bao giờ vượt khung */
        img, iframe {
            max-width: 100%;
        }
    </style>
</head>
<body class="bg-white text-lk-dark antialiased">

    <!-- ===================================================================== -->
    <!-- HEADER 2 HÀNG FLATSOME: HÀNG TRÊN (LOGO - TÌM KIẾM - GIỎ HÀNG)        -->
    <!-- HÀNG DƯỚI: 8 DANH MỤC NẰM GỌN TRÊN 1 HÀNG NGANG CHUẨN 95% DESKTOP     -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-lk-border shadow-sm w-full">
        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng & Nút Menu Mobile -->
        <div class="lk-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">
            <!-- Logo LK GROUP chỉnh gọn nhỏ lại -->
            <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none">
                <img
                    src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w400"
                    data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                    alt="Logo LK GROUP"
                    class="h-8 sm:h-9 lg:h-10 w-auto object-contain rounded"
                    onerror="handleImgError(this, 'LK+GROUP')"
                >
                <div class="leading-tight">
                    <div class="text-xs sm:text-sm font-extrabold tracking-tight text-lk-green group-hover:text-lk-gold transition-colors whitespace-nowrap">LK GROUP</div>
                    <div class="text-[10px] font-medium text-lk-muted whitespace-nowrap">lkgroup.com</div>
                </div>
            </a>

            <!-- Ô & Nút Tìm kiếm trên Desktop/Tablet -->
            <form id="header-search-form" onsubmit="handleHeaderSearch(event, 'desktop-search-input')" class="hidden md:flex items-center flex-1 max-w-lg mx-auto">
                <div class="flex w-full rounded-lg border border-lk-border bg-lk-greenSoft/50 focus-within:border-lk-green focus-within:bg-white overflow-hidden transition-colors">
                    <input
                        id="desktop-search-input"
                        type="search"
                        placeholder="Tìm cây giống, trầm hương, kiến thức nông lâm..."
                        class="w-full px-3.5 py-2 text-xs sm:text-sm bg-transparent text-lk-dark placeholder-lk-muted focus:outline-none"
                    >
                    <button
                        type="submit"
                        aria-label="Tìm kiếm"
                        class="inline-flex items-center gap-1.5 px-4 py-2 bg-lk-green hover:bg-lk-greenLight text-white text-xs sm:text-sm font-semibold transition-colors shrink-0"
                    >
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
                        <span>Tìm kiếm</span>
                    </button>
                </div>
            </form>

            <!-- Nhóm nút phải hàng trên: Nút Tìm kiếm (Mobile), Giỏ hàng, Nút Menu Mobile -->
            <div class="flex items-center gap-1.5 sm:gap-2.5 shrink-0">
                <!-- Nút bật tìm kiếm nhanh trên điện thoại -->
                <button
                    id="mobile-search-toggle"
                    type="button"
                    onclick="toggleMobileSearch()"
                    aria-label="Mở tìm kiếm"
                    class="md:hidden inline-flex items-center justify-center p-2 rounded-lg border border-lk-border text-lk-green hover:bg-lk-greenSoft focus:outline-none"
                >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
                </button>

                <!-- Nút Giỏ hàng -->
                <button
                    id="header-cart-btn"
                    type="button"
                    onclick="openCartModal()"
                    aria-label="Xem giỏ hàng"
                    class="relative inline-flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-lg border border-lk-green/25 bg-lk-greenSoft hover:bg-lk-green text-lk-green hover:text-white text-xs sm:text-sm font-semibold transition-colors focus:outline-none"
                >
                    <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
                    <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
                    <span id="cart-count" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-lk-gold text-white text-[11px] font-bold">0</span>
                </button>

                <!-- Nút Mở Menu Mobile (Chỉ hiển thị dưới 1024px) -->
                <button
                    id="mobile-menu-btn"
                    type="button"
                    aria-label="Mở danh mục"
                    class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg border border-lk-border text-lk-green hover:bg-lk-greenSoft focus:outline-none"
                >
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Thanh tìm kiếm xổ xuống cho điện thoại -->
        <div id="mobile-search-bar" class="hidden md:hidden border-t border-lk-border bg-lk-greenSoft/70 py-2">
            <div class="lk-container">
                <form onsubmit="handleHeaderSearch(event, 'mobile-search-input')" class="flex w-full rounded-lg border border-lk-border bg-white overflow-hidden">
                    <input
                        id="mobile-search-input"
                        type="search"
                        placeholder="Tìm giống Dó Bầu, trầm hương, bài viết..."
                        class="w-full px-3 py-2 text-xs text-lk-dark focus:outline-none"
                    >
                    <button type="submit" class="px-3.5 py-2 bg-lk-green text-white text-xs font-semibold shrink-0">
                        Tìm
                    </button>
                </form>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Toàn bộ 8 danh mục nằm trên cùng 1 hàng ngang chuẩn Flatsome -->
        <div class="hidden lg:block bg-lk-green border-t border-lk-greenLight/40 w-full">
            <nav aria-label="Danh mục chính" class="lk-container flex items-center justify-between gap-1 py-1">
                <!-- 1. Trang chủ -->
                <div class="nav-item">
                    <a href="#trang-chu" class="inline-block px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-lk-goldLight hover:text-white transition-colors whitespace-nowrap rounded-md">
                        Trang chủ
                    </a>
                </div>

                <!-- 2. Về LK Group -->
                <div class="nav-item">
                    <a href="#ve-lk-group" class="inline-flex items-center gap-0.5 px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        <span>Về LK Group</span>
                        <svg class="w-3 h-3 opacity-80 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#ve-lk-group" onclick="switchAboutTab('overview')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tổng quan & Lịch sử hình thành</a>
                            <a href="#ve-lk-group" onclick="switchAboutTab('vision')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tầm nhìn – Sứ mệnh – Giá trị cốt lõi</a>
                            <a href="#ve-lk-group" onclick="switchAboutTab('team')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Ban lãnh đạo & Đội ngũ chuyên gia nông học</a>
                            <a href="#ve-lk-group" onclick="switchAboutTab('certs')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Năng lực & Chứng nhận</a>
                        </div>
                    </div>
                </div>

                <!-- 3. Lĩnh vực hoạt động -->
                <div class="nav-item">
                    <a href="#linh-vuc" class="inline-flex items-center gap-0.5 px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        <span>Lĩnh vực hoạt động</span>
                        <svg class="w-3 h-3 opacity-80 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-72 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tư vấn nông học chuyên sâu</a>
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Phát triển cây trồng ngắn ngày</a>
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Phát triển cây trồng dài ngày & Lâm nghiệp</a>
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Đầu tư & Quản lý Farm bền vững</a>
                        </div>
                    </div>
                </div>

                <!-- 4. Chuỗi giá trị Trầm hương Việt Nam -->
                <div class="nav-item">
                    <a href="#tram-huong" class="inline-flex items-center gap-0.5 px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        <span>Chuỗi giá trị Trầm hương Việt Nam</span>
                        <svg class="w-3 h-3 opacity-80 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Quy hoạch & Phát triển vùng nguyên liệu Dó Bầu</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Công nghệ tạo trầm sinh học</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Thu hoạch & Chế biến sâu</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Thương mại hóa & Xuất khẩu</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Hợp tác đầu tư & Bao tiêu sản phẩm</a>
                        </div>
                    </div>
                </div>

                <!-- 5. Hệ thống Farm & Chi nhánh -->
                <div class="nav-item">
                    <a href="#he-thong-farm" class="inline-flex items-center gap-0.5 px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        <span>Hệ thống Farm & Chi nhánh</span>
                        <svg class="w-3 h-3 opacity-80 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-56 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Đắk Lắk</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Khánh Hòa</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Đà Nẵng</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Quảng Trị</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Hà Tĩnh</a>
                        </div>
                    </div>
                </div>

                <!-- 6. Dự án & Cơ hội đầu tư -->
                <div class="nav-item">
                    <a href="#du-an-dau-tu" class="inline-flex items-center gap-0.5 px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        <span>Dự án & Cơ hội đầu tư</span>
                        <svg class="w-3 h-3 opacity-80 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute right-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#san-pham" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Sản phẩm & Gói đầu tư ưu đãi</a>
                            <a href="#du-an-dau-tu" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Danh mục dự án đang triển khai</a>
                            <a href="#du-an-dau-tu" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Mô hình hợp tác đầu tư Farm</a>
                            <a href="#du-an-dau-tu" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Chính sách & Cam kết</a>
                        </div>
                    </div>
                </div>

                <!-- 7. Tin tức & Kiến thức nông lâm -->
                <div class="nav-item">
                    <a href="#tin-tuc" class="inline-flex items-center gap-0.5 px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        <span>Tin tức & Kiến thức nông lâm</span>
                        <svg class="w-3 h-3 opacity-80 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute right-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#tin-tuc" onclick="filterPosts('lk-news')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tin tức LK Group</a>
                            <a href="#tin-tuc" onclick="filterPosts('agronomy')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Cẩm nang nông học</a>
                            <a href="#tin-tuc" onclick="filterPosts('agarwood')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Văn hóa & Thị trường Trầm hương</a>
                        </div>
                    </div>
                </div>

                <!-- 8. Liên hệ -->
                <div class="nav-item">
                    <a href="#lien-he" class="inline-block px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] 2xl:text-[13.5px] font-semibold text-white hover:text-lk-goldLight transition-colors whitespace-nowrap rounded-md">
                        Liên hệ
                    </a>
                </div>
            </nav>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- DRAWER MENU MOBILE: ĐẸP, GỌN, DỄ CHẠM, CÓ DANH MỤC CON XỔ XUỐNG       -->
    <!-- ===================================================================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden lg:hidden"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-80 max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 lg:hidden flex flex-col">
        <div class="px-4 py-3.5 border-b border-lk-border flex items-center justify-between bg-lk-green text-white">
            <div class="flex items-center gap-2">
                <img
                    src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w200"
                    data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                    alt="Logo LK GROUP"
                    class="h-8 w-auto object-contain rounded bg-white p-0.5"
                    onerror="handleImgError(this, 'LK')"
                >
                <div>
                    <div class="text-sm font-extrabold">LK GROUP</div>
                    <div class="text-[10px] text-white/80">lkgroup.com</div>
                </div>
            </div>
            <button id="close-mobile-menu" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>

        <nav class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-lk-green bg-lk-greenSoft">1. Trang chủ</a>

            <!-- Mobile 2. Về LK Group -->
            <div>
                <button type="button" onclick="toggleMobileSub('m-sub-about')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">
                    <span>2. Về LK Group</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="m-sub-about" class="hidden pl-4 pr-2 py-1 space-y-1 text-xs text-lk-muted">
                    <a href="#ve-lk-group" onclick="switchAboutTab('overview'); closeMobileMenu();" class="block py-1.5 hover:text-lk-green">• Tổng quan & Lịch sử hình thành</a>
                    <a href="#ve-lk-group" onclick="switchAboutTab('vision'); closeMobileMenu();" class="block py-1.5 hover:text-lk-green">• Tầm nhìn – Sứ mệnh – Giá trị cốt lõi</a>
                    <a href="#ve-lk-group" onclick="switchAboutTab('team'); closeMobileMenu();" class="block py-1.5 hover:text-lk-green">• Ban lãnh đạo & Đội ngũ chuyên gia</a>
                    <a href="#ve-lk-group" onclick="switchAboutTab('certs'); closeMobileMenu();" class="block py-1.5 hover:text-lk-green">• Năng lực & Chứng nhận</a>
                </div>
            </div>

            <!-- Mobile 3. Lĩnh vực hoạt động -->
            <div>
                <button type="button" onclick="toggleMobileSub('m-sub-fields')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">
                    <span>3. Lĩnh vực hoạt động</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="m-sub-fields" class="hidden pl-4 pr-2 py-1 space-y-1 text-xs text-lk-muted">
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• Tư vấn nông học chuyên sâu</a>
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• Phát triển cây trồng ngắn ngày</a>
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• Phát triển cây trồng dài ngày & Lâm nghiệp</a>
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• Đầu tư & Quản lý Farm bền vững</a>
                </div>
            </div>

            <!-- Mobile 4. Chuỗi giá trị Trầm hương -->
            <a href="#tram-huong" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">4. Chuỗi giá trị Trầm hương Việt Nam</a>

            <!-- Mobile 5. Hệ thống Farm -->
            <div>
                <button type="button" onclick="toggleMobileSub('m-sub-farms')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">
                    <span>5. Hệ thống Farm & Chi nhánh</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="m-sub-farms" class="hidden pl-4 pr-2 py-1 space-y-1 text-xs text-lk-muted">
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• LK Đắk Lắk</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• LK Khánh Hòa</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• LK Đà Nẵng</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• LK Quảng Trị</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1.5 hover:text-lk-green">• LK Hà Tĩnh</a>
                </div>
            </div>

            <!-- Mobile 6. Dự án & Sản phẩm -->
            <a href="#san-pham" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">6. Dự án, Sản phẩm & Cơ hội đầu tư</a>

            <!-- Mobile 7. Tin tức -->
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">7. Tin tức & Kiến thức nông lâm</a>

            <!-- Mobile 8. Liên hệ -->
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg font-semibold text-lk-dark hover:bg-lk-greenSoft">8. Liên hệ & Báo giá</a>
        </nav>

        <div class="p-4 border-t border-lk-border bg-lk-greenSoft text-xs text-lk-muted space-y-1">
            <div class="font-bold text-lk-green">Hotline: 0984.113.366</div>
            <div>668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng</div>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MAIN CONTENT                                                          -->
    <!-- ===================================================================== -->
    <main id="trang-chu" class="w-full">

        <!-- ================================================================= -->
        <!-- 1. BANNER SLIDER: 2 ẢNH TỰ TRƯỢT KÍCH THƯỚC BẰNG NHAU             -->
        <!-- HÌNH ẢNH VÀ CHỮ NẰM TRỌN TRONG BANNER, CÁCH XA VIỀN ẢNH           -->
        <!-- ================================================================= -->
        <section class="w-full py-3 sm:py-5 bg-white">
            <div class="lk-container">
                <div id="hero-slider" class="relative rounded-2xl overflow-hidden shadow-md border border-lk-border bg-lk-green">
                    <div class="banner-stack">
                        <!-- BANNER 1: Nông Lâm Nghiệp Bền Vững & Tư Vấn Nông Học -->
                        <div class="banner-slide active">
                            <img
                                src="https://drive.google.com/thumbnail?id=1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH&sz=w1600"
                                data-fallback="https://lh3.googleusercontent.com/d/1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH"
                                alt="LK GROUP - Tư vấn nông học và đầu tư Farm bền vững"
                                class="absolute inset-0 w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+GROUP+FARM+BEN+VUNG')"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-[#0C351D]/90 via-[#14532D]/78 to-[#14532D]/45"></div>
                            <!-- Vùng chữ cách xa viền ảnh banner trên cả mobile và desktop -->
                            <div class="relative z-10 min-h-[290px] sm:min-h-[380px] lg:min-h-[470px] flex items-center px-10 sm:px-16 lg:px-24 py-10 sm:py-14 lg:py-16">
                                <div class="max-w-2xl space-y-3 sm:space-y-4">
                                    <div class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-lk-goldLight">
                                        LK GROUP • NÔNG LÂM NGHIỆP BỀN VỮNG
                                    </div>
                                    <h1 class="text-xl sm:text-3xl lg:text-4xl font-extrabold text-white leading-tight">
                                        Tư Vấn Nông Học Chuyên Sâu & Đầu Tư Farm Nông Lâm Bền Vững
                                    </h1>
                                    <p class="text-xs sm:text-sm lg:text-base text-white/90 leading-relaxed">
                                        Quy hoạch vùng trồng ngắn – dài ngày theo mô hình lấy ngắn nuôi dài, tối ưu hệ sinh thái nông lâm kết hợp và giá trị tín chỉ carbon.
                                    </p>
                                    <div class="pt-2 flex flex-wrap items-center gap-2.5 sm:gap-3">
                                        <a href="#lien-he" class="px-4 sm:px-6 py-2.5 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white text-xs sm:text-sm font-bold transition-colors shadow">
                                            Đăng ký tư vấn ngay
                                        </a>
                                        <a href="#linh-vuc" class="px-4 sm:px-6 py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-xs sm:text-sm font-semibold transition-colors">
                                            Xem lĩnh vực hoạt động
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2: Chuỗi Giá Trị Trầm Hương Việt Nam -->
                        <div class="banner-slide">
                            <img
                                src="https://drive.google.com/thumbnail?id=1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19&sz=w1600"
                                data-fallback="https://lh3.googleusercontent.com/d/1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19"
                                alt="LK GROUP - Chuỗi giá trị Trầm hương Việt Nam"
                                class="absolute inset-0 w-full h-full object-cover"
                                onerror="handleImgError(this, 'CHUOI+GIA+TRI+TRAM+HUONG')"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-[#23180A]/90 via-[#14532D]/78 to-[#14532D]/45"></div>
                            <!-- Vùng chữ cách xa viền ảnh banner, cấu trúc đồng nhất với Banner 1 -->
                            <div class="relative z-10 min-h-[290px] sm:min-h-[380px] lg:min-h-[470px] flex items-center px-10 sm:px-16 lg:px-24 py-10 sm:py-14 lg:py-16">
                                <div class="max-w-2xl space-y-3 sm:space-y-4">
                                    <div class="text-xs sm:text-sm font-semibold uppercase tracking-widest text-lk-goldLight">
                                        CHUỖI GIÁ TRỊ KHÉP KÍN • TRẦM HƯƠNG VIỆT NAM
                                    </div>
                                    <h2 class="text-xl sm:text-3xl lg:text-4xl font-extrabold text-white leading-tight">
                                        Phát Triển Vùng Nguyên Liệu Dó Bầu & Công Nghệ Tạo Trầm Sinh Học
                                    </h2>
                                    <p class="text-xs sm:text-sm lg:text-base text-white/90 leading-relaxed">
                                        Đồng hành từ tuyển chọn giống Dó Bầu chuẩn, cấy tạo trầm sinh học sạch, chế biến sâu đến thương mại hóa xuất khẩu và cam kết bao tiêu đầu ra.
                                    </p>
                                    <div class="pt-2 flex flex-wrap items-center gap-2.5 sm:gap-3">
                                        <a href="#tram-huong" class="px-4 sm:px-6 py-2.5 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white text-xs sm:text-sm font-bold transition-colors shadow">
                                            Khám phá chuỗi trầm hương
                                        </a>
                                        <a href="#san-pham" class="px-4 sm:px-6 py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-xs sm:text-sm font-semibold transition-colors">
                                            Xem gói đầu tư & sản phẩm
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút chuyển slide Trái / Phải nằm gọn sát lề an toàn -->
                    <button
                        id="banner-prev"
                        type="button"
                        aria-label="Banner trước"
                        class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-lk-green text-white flex items-center justify-center transition-colors focus:outline-none"
                    >
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg>
                    </button>
                    <button
                        id="banner-next"
                        type="button"
                        aria-label="Banner tiếp theo"
                        class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-lk-green text-white flex items-center justify-center transition-colors focus:outline-none"
                    >
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
                    </button>

                    <!-- Chấm chỉ báo 2 banner -->
                    <div class="absolute bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" aria-label="Banner 1" class="banner-dot h-2.5 w-7 rounded-full bg-lk-gold transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" aria-label="Banner 2" class="banner-dot h-2.5 w-2.5 rounded-full bg-white/60 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 2. VỀ LK GROUP (TỔNG QUAN, TẦM NHÌN, ĐỘI NGŨ, CHỨNG NHẬN & 3 ẢNH) -->
        <!-- ================================================================= -->
        <section id="ve-lk-group" class="py-12 sm:py-16 bg-lk-greenSoft/60 border-y border-lk-border">
            <div class="lk-container">
                <div class="text-center mb-8 sm:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Về LK Group
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Đơn vị tiên phong tư vấn nông học bài bản, kiến tạo các mô hình trang trại nông lâm nghiệp bền vững và nâng tầm giá trị trầm hương Việt Nam.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-start">
                    <!-- Cột trái: Bộ Tab thông tin 4 mục -->
                    <div class="lg:col-span-7 bg-white rounded-2xl border border-lk-border p-5 sm:p-6 shadow-xs">
                        <div class="flex flex-wrap gap-2 mb-5">
                            <button id="tab-btn-overview" type="button" onclick="switchAboutTab('overview')" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-green text-white transition-colors">
                                Tổng quan & Lịch sử
                            </button>
                            <button id="tab-btn-vision" type="button" onclick="switchAboutTab('vision')" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-green hover:text-white transition-colors">
                                Tầm nhìn – Sứ mệnh
                            </button>
                            <button id="tab-btn-team" type="button" onclick="switchAboutTab('team')" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-green hover:text-white transition-colors">
                                Lãnh đạo & Chuyên gia
                            </button>
                            <button id="tab-btn-certs" type="button" onclick="switchAboutTab('certs')" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-green hover:text-white transition-colors">
                                Năng lực & Chứng nhận
                            </button>
                        </div>

                        <!-- Tab 1: Tổng quan & Lịch sử hình thành -->
                        <div id="about-panel-overview" class="about-panel space-y-3 text-sm text-lk-muted leading-relaxed">
                            <h3 class="text-base sm:text-lg font-bold text-lk-dark">Tổng quan & Hành trình phát triển của LK Group</h3>
                            <p>
                                <strong class="text-lk-green">LK GROUP (lkgroup.com)</strong> được hình thành với khát vọng chuẩn hóa nông nghiệp công nghệ cao kết hợp bảo tồn tài nguyên rừng Việt Nam. Từ nền tảng đội ngũ kỹ sư nông học giàu kinh nghiệm thực địa tại miền Trung – Tây Nguyên, LK Group đã từng bước mở rộng hệ sinh thái gồm 5 vùng trọng điểm: Đắk Lắk, Khánh Hòa, Đà Nẵng, Quảng Trị và Hà Tĩnh.
                            </p>
                            <p>
                                Chúng tôi đồng hành cùng nông dân, chủ trang trại và nhà đầu tư từ khâu khảo sát thổ nhưỡng, quy hoạch cây ngắn ngày – dài ngày đến xây dựng chuỗi giá trị khép kín cho cây Dó Bầu và trầm hương sạch đạt tiêu chuẩn quốc tế.
                            </p>
                            <div class="grid grid-cols-3 gap-3 pt-2">
                                <div class="p-3 rounded-xl bg-lk-greenSoft text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-green">5+</div>
                                    <div class="text-[11px] sm:text-xs text-lk-muted">Chi nhánh & Farm</div>
                                </div>
                                <div class="p-3 rounded-xl bg-lk-greenSoft text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-green">1.200+</div>
                                    <div class="text-[11px] sm:text-xs text-lk-muted">Ha quy hoạch xanh</div>
                                </div>
                                <div class="p-3 rounded-xl bg-lk-greenSoft text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-gold">100%</div>
                                    <div class="text-[11px] sm:text-xs text-lk-muted">Canh tác sinh học</div>
                                </div>
                            </div>
                        </div>

                        <!-- Tab 2: Tầm nhìn - Sứ mệnh - Giá trị cốt lõi -->
                        <div id="about-panel-vision" class="about-panel hidden space-y-3.5 text-sm text-lk-muted leading-relaxed">
                            <div class="p-3.5 rounded-xl bg-lk-greenSoft border-l-4 border-lk-green">
                                <div class="font-bold text-lk-green mb-1">Tầm nhìn</div>
                                <p>Trở thành tập đoàn hàng đầu tại Việt Nam và khu vực Đông Nam Á trong lĩnh vực tư vấn nông học, quản lý farm nông lâm nghiệp bền vững và xuất khẩu chuỗi giá trị trầm hương sinh học.</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-lk-greenSoft border-l-4 border-lk-gold">
                                <div class="font-bold text-lk-gold mb-1">Sứ mệnh</div>
                                <p>Phủ xanh đất trống bằng các mô hình kinh tế rừng thông minh, giúp nhà đầu tư tối ưu hóa dòng tiền bền vững song hành cùng bảo vệ đa dạng sinh học và hấp thụ carbon.</p>
                            </div>
                            <div class="p-3.5 rounded-xl bg-white border border-lk-border">
                                <div class="font-bold text-lk-dark mb-1">Giá trị cốt lõi</div>
                                <p><strong>Khoa học thực tiễn – Minh bạch đồng hành – Bền vững dài lâu – Tận tâm nâng tầm nông sản Việt.</strong></p>
                            </div>
                        </div>

                        <!-- Tab 3: Ban lãnh đạo & Đội ngũ chuyên gia -->
                        <div id="about-panel-team" class="about-panel hidden space-y-3 text-sm text-lk-muted leading-relaxed">
                            <h3 class="text-base sm:text-lg font-bold text-lk-dark">Ban lãnh đạo & Đội ngũ chuyên gia nông học</h3>
                            <p>LK Group quy tụ đội ngũ cố vấn khoa học, thạc sĩ – kỹ sư nông lâm nghiệp và chuyên gia công nghệ vi sinh tạo trầm giàu kinh nghiệm thực chiến tại thực địa.</p>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                                <div class="p-3.5 rounded-xl border border-lk-border bg-lk-greenSoft/50">
                                    <div class="font-bold text-lk-green">Hội đồng Cố vấn Nông học</div>
                                    <p class="text-xs mt-1">Chuyên sâu thổ nhưỡng, dinh dưỡng cây trồng, quy hoạch nông lâm kết hợp và phòng trừ dịch hại sinh học.</p>
                                </div>
                                <div class="p-3.5 rounded-xl border border-lk-border bg-lk-greenSoft/50">
                                    <div class="font-bold text-lk-green">Đội ngũ Nghiên cứu Dó Bầu & Trầm</div>
                                    <p class="text-xs mt-1">Trực tiếp tuyển chọn nguồn giống tại Khánh Hòa, cải tiến chế phẩm vi sinh tạo trầm sạch không hóa chất.</p>
                                </div>
                            </div>
                        </div>

                        <!-- Tab 4: Năng lực & Chứng nhận -->
                        <div id="about-panel-certs" class="about-panel hidden space-y-3 text-sm text-lk-muted leading-relaxed">
                            <h3 class="text-base sm:text-lg font-bold text-lk-dark">Năng lực triển khai & Chứng nhận tiêu chuẩn</h3>
                            <p>Mọi dự án nông lâm nghiệp do LK Group quy hoạch và vận hành đều tuân thủ nghiêm ngặt các bộ tiêu chuẩn canh tác sạch, truy xuất nguồn gốc minh bạch:</p>
                            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs sm:text-sm pt-1">
                                <li class="p-3 rounded-xl bg-lk-greenSoft font-semibold text-lk-green">• Tiêu chuẩn VietGAP trong trồng trọt</li>
                                <li class="p-3 rounded-xl bg-lk-greenSoft font-semibold text-lk-green">• Định hướng chuẩn xuất khẩu GlobalGAP</li>
                                <li class="p-3 rounded-xl bg-lk-greenSoft font-semibold text-lk-green">• Chứng chỉ quản lý rừng bền vững FSC</li>
                                <li class="p-3 rounded-xl bg-lk-greenSoft font-semibold text-lk-green">• Truy xuất nguồn gốc Dó Bầu CITES</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Cột phải: Thư viện 3 ảnh công ty thực tế từ Google Drive -->
                    <div class="lg:col-span-5 space-y-3">
                        <div class="rounded-2xl overflow-hidden border border-lk-border bg-white shadow-xs aspect-[16/10]">
                            <img
                                id="company-main-img"
                                src="https://drive.google.com/thumbnail?id=1PZIS1thylloRZXuw_vI3wgoicuttKtHo&sz=w1000"
                                data-fallback="https://lh3.googleusercontent.com/d/1PZIS1thylloRZXuw_vI3wgoicuttKtHo"
                                alt="Hình ảnh hoạt động công ty LK GROUP"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+GROUP+CONG+TY')"
                            >
                        </div>
                        <div class="grid grid-cols-3 gap-2.5">
                            <button type="button" onclick="setCompanyPhoto('1PZIS1thylloRZXuw_vI3wgoicuttKtHo')" class="rounded-xl overflow-hidden border-2 border-lk-green aspect-[16/10] focus:outline-none">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1PZIS1thylloRZXuw_vI3wgoicuttKtHo&sz=w400"
                                    data-fallback="https://lh3.googleusercontent.com/d/1PZIS1thylloRZXuw_vI3wgoicuttKtHo"
                                    alt="Ảnh công ty LK Group 1"
                                    class="w-full h-full object-cover hover:scale-105 transition-transform"
                                    onerror="handleImgError(this, 'ANH+1')"
                                >
                            </button>
                            <button type="button" onclick="setCompanyPhoto('18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM')" class="rounded-xl overflow-hidden border border-lk-border hover:border-lk-green aspect-[16/10] focus:outline-none">
                                <img
                                    src="https://drive.google.com/thumbnail?id=18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM&sz=w400"
                                    data-fallback="https://lh3.googleusercontent.com/d/18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM"
                                    alt="Ảnh công ty LK Group 2"
                                    class="w-full h-full object-cover hover:scale-105 transition-transform"
                                    onerror="handleImgError(this, 'ANH+2')"
                                >
                            </button>
                            <button type="button" onclick="setCompanyPhoto('192rWSvPTv5k1ROkd13KuMQZVqg58KAXL')" class="rounded-xl overflow-hidden border border-lk-border hover:border-lk-green aspect-[16/10] focus:outline-none">
                                <img
                                    src="https://drive.google.com/thumbnail?id=192rWSvPTv5k1ROkd13KuMQZVqg58KAXL&sz=w400"
                                    data-fallback="https://lh3.googleusercontent.com/d/192rWSvPTv5k1ROkd13KuMQZVqg58KAXL"
                                    alt="Ảnh công ty LK Group 3"
                                    class="w-full h-full object-cover hover:scale-105 transition-transform"
                                    onerror="handleImgError(this, 'ANH+3')"
                                >
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 3. LĨNH VỰC HOẠT ĐỘNG (4 TRỤ CỘT CHÍNH KÈM ẢNH GOOGLE DRIVE)      -->
        <!-- ================================================================= -->
        <section id="linh-vuc" class="py-12 sm:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 sm:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Lĩnh Vực Hoạt Động
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Giải pháp tổng thể từ khoa học đất, quy hoạch cây trồng ngắn – dài ngày đến đầu tư và quản trị farm nông lâm kết hợp hiệu quả.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                    <!-- Lĩnh vực 1 -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1iC83extHc_IR24Do2eDgPNQv2z32qYo2&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1iC83extHc_IR24Do2eDgPNQv2z32qYo2"
                                alt="Tư vấn nông học chuyên sâu"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'TU+VAN+NONG+HOC')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green mb-2 leading-snug">Tư vấn nông học chuyên sâu</h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Quy hoạch vùng trồng bài bản, phân tích và cải tạo đất, chuyển giao kỹ thuật canh tác hữu cơ và phòng trừ sâu bệnh tổng hợp.
                            </p>
                        </div>
                    </article>

                    <!-- Lĩnh vực 2 -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ"
                                alt="Phát triển cây trồng ngắn ngày"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'CAY+NGAN+NGAY')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green mb-2 leading-snug">Phát triển cây trồng ngắn ngày</h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Triển khai các mô hình cây công nghiệp ngắn ngày, dược liệu và hoa màu năng suất cao giúp thu hồi vốn nhanh theo chiến lược lấy ngắn nuôi dài.
                            </p>
                        </div>
                    </article>

                    <!-- Lĩnh vực 3 -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1RguUlqcSVj_HWwj-21GAShXU7FH8TL2D&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1RguUlqcSVj_HWwj-21GAShXU7FH8TL2D"
                                alt="Phát triển cây trồng dài ngày & Lâm nghiệp"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'CAY+DAI+NGAY')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green mb-2 leading-snug">Phát triển cây trồng dài ngày & Lâm nghiệp</h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Quy hoạch rừng kinh tế bền vững, vùng chuyên canh cây ăn quả lâu năm và hệ sinh thái cây gỗ quý có giá trị tích lũy cao.
                            </p>
                        </div>
                    </article>

                    <!-- Lĩnh vực 4 -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH"
                                alt="Đầu tư & Quản lý Farm nông lâm nghiệp bền vững"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'QUAN+LY+FARM')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green mb-2 leading-snug">Đầu tư & Quản lý Farm bền vững</h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Thiết kế và vận hành mô hình nông lâm kết hợp (Agroforestry), tối ưu hóa hệ sinh thái đa tầng tán và gia tăng giá trị tín chỉ carbon.
                            </p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 4. CHUỖI GIÁ TRỊ TRẦM HƯƠNG VIỆT NAM (5 KHÂU KHÉP KÍN)            -->
        <!-- ================================================================= -->
        <section id="tram-huong" class="py-12 sm:py-16 bg-lk-green text-white">
            <div class="lk-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-2xl overflow-hidden border-2 border-lk-gold/50 shadow-xl aspect-[4/3]">
                            <img
                                src="https://drive.google.com/thumbnail?id=1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19&sz=w1000"
                                data-fallback="https://lh3.googleusercontent.com/d/1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19"
                                alt="Chuỗi giá trị Trầm hương Việt Nam - LK GROUP"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'TRAM+HUONG+VIET+NAM')"
                            >
                        </div>
                    </div>

                    <div class="lg:col-span-7 space-y-5">
                        <div>
                            <h2 class="flatsome-heading flatsome-heading-left text-xl sm:text-2xl lg:text-3xl font-extrabold text-white uppercase tracking-tight">
                                Chuỗi Giá Trị Trầm Hương Việt Nam
                            </h2>
                            <p class="mt-3 text-xs sm:text-sm text-white/85 leading-relaxed">
                                LK Group xây dựng hệ sinh thái khép kín 5 mắt xích chuẩn hóa nhằm bảo tồn nguồn gen Dó Bầu bản địa và đưa trầm hương sạch Việt Nam vươn tầm quốc tế.
                            </p>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 text-sm">
                            <div class="p-4 rounded-xl bg-white/10 border border-white/15">
                                <div class="text-lk-goldLight font-bold text-xs uppercase mb-1">Bước 01</div>
                                <h3 class="font-bold text-white mb-1">Quy hoạch & Phát triển vùng nguyên liệu Dó Bầu</h3>
                                <p class="text-xs text-white/80 leading-relaxed">Tuyển chọn giống Dó Bầu F1 chuẩn nguồn gốc, trồng rừng tập trung gắn với truy xuất vùng trồng hợp pháp.</p>
                            </div>

                            <div class="p-4 rounded-xl bg-white/10 border border-white/15">
                                <div class="text-lk-goldLight font-bold text-xs uppercase mb-1">Bước 02</div>
                                <h3 class="font-bold text-white mb-1">Công nghệ tạo trầm sinh học</h3>
                                <p class="text-xs text-white/80 leading-relaxed">Ứng dụng chế phẩm vi sinh sạch kích thích tạo trầm tự nhiên, không hóa chất độc hại, hương thơm ngọt sâu.</p>
                            </div>

                            <div class="p-4 rounded-xl bg-white/10 border border-white/15">
                                <div class="text-lk-goldLight font-bold text-xs uppercase mb-1">Bước 03</div>
                                <h3 class="font-bold text-white mb-1">Thu hoạch & Chế biến sâu</h3>
                                <p class="text-xs text-white/80 leading-relaxed">Khai thác đúng độ tuổi tụ dầu, chưng cất tinh dầu trầm nguyên chất, trầm thưởng trà, trầm mỹ nghệ cao cấp.</p>
                            </div>

                            <div class="p-4 rounded-xl bg-white/10 border border-white/15">
                                <div class="text-lk-goldLight font-bold text-xs uppercase mb-1">Bước 04</div>
                                <h3 class="font-bold text-white mb-1">Thương mại hóa & Xuất khẩu</h3>
                                <p class="text-xs text-white/80 leading-relaxed">Phát triển kênh phân phối trong nước và kết nối xuất khẩu chính ngạch tới thị trường Trung Đông, Nhật Bản, Châu Âu.</p>
                            </div>

                            <div class="sm:col-span-2 p-4 rounded-xl bg-lk-gold/25 border border-lk-gold/60 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                                <div>
                                    <div class="text-lk-goldLight font-bold text-xs uppercase mb-1">Bước 05</div>
                                    <h3 class="font-bold text-white">Hợp tác đầu tư & Bao tiêu sản phẩm</h3>
                                    <p class="text-xs text-white/85 mt-1">Chính sách đồng hành minh bạch, hỗ trợ kỹ thuật trọn chu kỳ và cam kết thu mua đầu ra bằng hợp đồng.</p>
                                </div>
                                <a href="#lien-he" class="shrink-0 px-4 py-2.5 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white text-xs sm:text-sm font-bold text-center transition-colors">
                                    Nhận hồ sơ hợp tác
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 5. HỆ THỐNG FARM & CHI NHÁNH (5 VÙNG TRỌNG ĐIỂM KÈM ẢNH DRIVE)    -->
        <!-- ================================================================= -->
        <section id="he-thong-farm" class="py-12 sm:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 sm:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Hệ Thống Farm & Chi Nhánh
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Mạng lưới 5 vùng nông lâm và trung tâm điều phối chiến lược trải dài từ Bắc Trung Bộ đến Tây Nguyên và Duyên hải Nam Trung Bộ.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4">
                    <!-- LK Đắk Lắk -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1BiCYeKK2XCxWcFRtfmKCwL67TMOkWEvq&sz=w700"
                                data-fallback="https://lh3.googleusercontent.com/d/1BiCYeKK2XCxWcFRtfmKCwL67TMOkWEvq"
                                alt="LK Đắk Lắk"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+DAK+LAK')"
                            >
                        </div>
                        <div class="p-4 flex-1">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Đắk Lắk</h3>
                            <p class="text-xs text-lk-muted leading-relaxed">Trọng điểm cây công nghiệp dài ngày, cây ăn quả và nông lâm kết hợp Tây Nguyên.</p>
                        </div>
                    </article>

                    <!-- LK Khánh Hòa -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT&sz=w700"
                                data-fallback="https://lh3.googleusercontent.com/d/1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT"
                                alt="LK Khánh Hòa"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+KHANH+HOA')"
                            >
                        </div>
                        <div class="p-4 flex-1">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Khánh Hòa</h3>
                            <p class="text-xs text-lk-muted leading-relaxed">Thủ phủ trầm hương, nghiên cứu giống Dó Bầu và chế biến sâu.</p>
                        </div>
                    </article>

                    <!-- LK Đà Nẵng -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=119BaZz8bifYzDw_A4g-FRmTA8DrHvbHP&sz=w700"
                                data-fallback="https://lh3.googleusercontent.com/d/119BaZz8bifYzDw_A4g-FRmTA8DrHvbHP"
                                alt="LK Đà Nẵng"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+DA+NANG')"
                            >
                        </div>
                        <div class="p-4 flex-1">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Đà Nẵng</h3>
                            <p class="text-xs text-lk-muted leading-relaxed">Trung tâm điều phối miền Trung, xúc tiến thương mại và kết nối đầu tư.</p>
                        </div>
                    </article>

                    <!-- LK Quảng Trị -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1n03aWrUqUfqwjKOsub9uUeTzgUIpnh4b&sz=w700"
                                data-fallback="https://lh3.googleusercontent.com/d/1n03aWrUqUfqwjKOsub9uUeTzgUIpnh4b"
                                alt="LK Quảng Trị"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+QUANG+TRI')"
                            >
                        </div>
                        <div class="p-4 flex-1">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Quảng Trị</h3>
                            <p class="text-xs text-lk-muted leading-relaxed">Vùng nguyên liệu rừng bền vững, cây dược liệu và Dó Bầu.</p>
                        </div>
                    </article>

                    <!-- LK Hà Tĩnh -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1zk13sCqSjmmb1Tb6qcbtz5RnENkdCb-W&sz=w700"
                                data-fallback="https://lh3.googleusercontent.com/d/1zk13sCqSjmmb1Tb6qcbtz5RnENkdCb-W"
                                alt="LK Hà Tĩnh"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+HA+TINH')"
                            >
                        </div>
                        <div class="p-4 flex-1">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Hà Tĩnh</h3>
                            <p class="text-xs text-lk-muted leading-relaxed">Vùng phát triển trang trại tổng hợp, cây ăn quả và trầm hương Bắc Trung Bộ.</p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 6A. SẢN PHẨM & GÓI DỊCH VỤ NỔI BẬT (2 CỘT TRÊN MOBILE)            -->
        <!-- CÓ GIÁ VÀ GIẢM GIÁ % GÓC TRÊN BÊN TRÁI KIỂU FLATSOME              -->
        <!-- ================================================================= -->
        <section id="san-pham" class="py-12 sm:py-16 bg-lk-greenSoft/60 border-y border-lk-border">
            <div class="lk-container">
                <div class="text-center mb-8 sm:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Sản Phẩm, Giống Cây & Gói Đầu Tư Ưu Đãi
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Cung cấp cây giống Dó Bầu chuẩn nguồn gốc, chế phẩm tạo trầm sinh học, tinh dầu trầm hương và các gói tư vấn quy hoạch farm ưu đãi.
                    </p>
                </div>

                <!-- Lưới sản phẩm: 2 cột gọn gàng trên điện thoại, 4 cột trên máy tính -->
                <div id="product-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 6B. DỰ ÁN & CƠ HỘI ĐẦU TƯ                                         -->
        <!-- ================================================================= -->
        <section id="du-an-dau-tu" class="py-12 sm:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 sm:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Dự Án & Cơ Hội Đầu Tư
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Cơ chế hợp tác minh bạch, cập nhật tiến độ thực địa định kỳ và cam kết đồng hành trọn chu kỳ sinh trưởng cùng nhà đầu tư.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <!-- Danh mục dự án đang triển khai -->
                    <div class="flatsome-card p-5 sm:p-6 rounded-2xl border border-lk-border bg-white flex flex-col">
                        <div class="w-11 h-11 rounded-xl bg-lk-greenSoft text-lk-green flex items-center justify-center font-extrabold text-base mb-4">01</div>
                        <h3 class="text-base sm:text-lg font-bold text-lk-green mb-2">Danh mục dự án đang triển khai</h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed mb-4 flex-1">
                            Cập nhật tiến độ thực tế, quy mô diện tích và nhật ký chăm sóc định kỳ tại các cụm farm Đắk Lắk (450 ha), Khánh Hòa (280 ha), Quảng Trị & Hà Tĩnh (470 ha).
                        </p>
                        <ul class="space-y-1.5 text-xs text-lk-dark border-t border-lk-border pt-3">
                            <li>• Khu rừng Dó Bầu sinh học Khánh Hòa – Giai đoạn 2</li>
                            <li>• Farm nông lâm kết hợp & cây ăn quả Đắk Lắk</li>
                            <li>• Vùng dược liệu xen canh rừng Quảng Trị – Hà Tĩnh</li>
                        </ul>
                    </div>

                    <!-- Mô hình hợp tác đầu tư Farm -->
                    <div class="flatsome-card p-5 sm:p-6 rounded-2xl border border-lk-border bg-white flex flex-col">
                        <div class="w-11 h-11 rounded-xl bg-lk-greenSoft text-lk-gold flex items-center justify-center font-extrabold text-base mb-4">02</div>
                        <h3 class="text-base sm:text-lg font-bold text-lk-green mb-2">Mô hình hợp tác đầu tư Farm</h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed mb-4 flex-1">
                            Đa dạng gói đồng hành phù hợp cho cả nhà đầu tư cá nhân và doanh nghiệp muốn sở hữu tài sản xanh sinh lời dài hạn.
                        </p>
                        <ul class="space-y-1.5 text-xs text-lk-dark border-t border-lk-border pt-3">
                            <li>• Gói hợp tác vườn Dó Bầu tạo trầm từ 100 – 1.000 cây</li>
                            <li>• Gói đầu tư đồng sở hữu Farm Agroforestry 1 – 10 ha</li>
                            <li>• Gói ủy thác quy hoạch & vận hành trọn gói trên đất sẵn có</li>
                        </ul>
                    </div>

                    <!-- Chính sách & Cam kết -->
                    <div class="flatsome-card p-5 sm:p-6 rounded-2xl border border-lk-border bg-white flex flex-col">
                        <div class="w-11 h-11 rounded-xl bg-lk-greenSoft text-lk-green flex items-center justify-center font-extrabold text-base mb-4">03</div>
                        <h3 class="text-base sm:text-lg font-bold text-lk-green mb-2">Chính sách & Cam kết</h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed mb-4 flex-1">
                            Bảo vệ quyền lợi nhà đầu tư bằng hợp đồng pháp lý chặt chẽ, quy trình kỹ thuật chuẩn hóa và quản trị rủi ro đa tầng.
                        </p>
                        <ul class="space-y-1.5 text-xs text-lk-dark border-t border-lk-border pt-3">
                            <li>• Phân chia lợi nhuận minh bạch theo từng mùa vụ & chu kỳ</li>
                            <li>• Cam kết bảo hành tỷ lệ sống & cấy trầm đúng kỹ thuật</li>
                            <li>• Hợp đồng bao tiêu đầu ra sản phẩm trầm & nông sản sạch</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 7. TIN TỨC & KIẾN THỨC NÔNG LÂM (CÓ LỌC DANH MỤC NGAY TRANG CHỦ)  -->
        <!-- ================================================================= -->
        <section id="tin-tuc" class="py-12 sm:py-16 bg-lk-greenSoft/60 border-y border-lk-border">
            <div class="lk-container">
                <div class="text-center mb-6 sm:mb-8">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Tin Tức & Kiến Thức Nông Lâm
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Cập nhật hoạt động LK Group, cẩm nang kỹ thuật canh tác ngắn – dài ngày và kiến thức chuyên sâu về văn hóa, thị trường trầm hương.
                    </p>
                </div>

                <!-- Danh mục bài viết ngay trên trang chủ -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-7">
                    <button type="button" data-cat="all" onclick="filterPosts('all')" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-green text-white transition-colors">
                        Tất cả bài viết
                    </button>
                    <button type="button" data-cat="lk-news" onclick="filterPosts('lk-news')" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-white border border-lk-border text-lk-dark hover:bg-lk-green hover:text-white transition-colors">
                        Tin tức LK Group
                    </button>
                    <button type="button" data-cat="agronomy" onclick="filterPosts('agronomy')" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-white border border-lk-border text-lk-dark hover:bg-lk-green hover:text-white transition-colors">
                        Cẩm nang nông học
                    </button>
                    <button type="button" data-cat="agarwood" onclick="filterPosts('agarwood')" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-white border border-lk-border text-lk-dark hover:bg-lk-green hover:text-white transition-colors">
                        Văn hóa & Thị trường Trầm hương
                    </button>
                </div>

                <!-- Lưới bài viết -->
                <div id="posts-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- 8. LIÊN HỆ: FORM BÁO GIÁ, FANPAGE & BẢN ĐỒ GOOGLE MAP TRANG CHỦ   -->
        <!-- ================================================================= -->
        <section id="lien-he" class="py-12 sm:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 sm:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Liên Hệ & Yêu Cầu Báo Giá
                    </h2>
                    <p class="mt-3 text-xs sm:text-sm text-lk-muted max-w-2xl mx-auto">
                        Để lại thông tin để đội ngũ chuyên gia nông học và cố vấn đầu tư LK Group liên hệ tư vấn chi tiết và gửi báo giá tốt nhất.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <!-- Form yêu cầu & báo giá ngay trang chủ -->
                    <div class="lg:col-span-6 bg-white rounded-2xl border border-lk-border p-5 sm:p-7 shadow-xs">
                        <h3 class="text-base sm:text-lg font-bold text-lk-green mb-1">Gửi yêu cầu tư vấn & báo giá</h3>
                        <p class="text-xs sm:text-sm text-lk-muted mb-5">Phản hồi nhanh qua điện thoại hoặc Zalo trong vòng 30 phút làm việc.</p>

                        <form id="quote-form" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-lk-dark mb-1.5">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:border-lk-green focus:outline-none">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-lk-dark mb-1.5">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="Ví dụ: 0984.113.366" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:border-lk-green focus:outline-none">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-email" class="block text-xs font-semibold text-lk-dark mb-1.5">Email (nếu có)</label>
                                    <input id="q-email" type="email" placeholder="example@lkgroup.com" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:border-lk-green focus:outline-none">
                                </div>
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-lk-dark mb-1.5">Nhu cầu quan tâm</label>
                                    <select id="q-service" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm bg-white focus:border-lk-green focus:outline-none">
                                        <option value="Tư vấn nông học & Quy hoạch vùng trồng">Tư vấn nông học & Quy hoạch vùng trồng</option>
                                        <option value="Mua cây giống Dó Bầu & Chế phẩm tạo trầm">Mua cây giống Dó Bầu & Chế phẩm tạo trầm</option>
                                        <option value="Hợp tác đầu tư Farm nông lâm bền vững">Hợp tác đầu tư Farm nông lâm bền vững</option>
                                        <option value="Đặt mua sản phẩm Trầm hương Việt Nam">Đặt mua sản phẩm Trầm hương Việt Nam</option>
                                        <option value="Tư vấn trồng cây ngắn ngày & dài ngày">Tư vấn trồng cây ngắn ngày & dài ngày</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-lk-dark mb-1.5">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="4" placeholder="Nhập diện tích đất dự kiến, số lượng cây giống hoặc gói đầu tư bạn quan tâm..." class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:border-lk-green focus:outline-none"></textarea>
                            </div>

                            <div id="quote-feedback" class="hidden"></div>

                            <button type="submit" class="w-full py-3 px-6 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-bold text-sm transition-colors shadow">
                                Gửi yêu cầu báo giá ngay
                            </button>
                        </form>
                    </div>

                    <!-- Cột phải: Thông tin liên hệ, Fanpage Facebook & Google Map -->
                    <div class="lg:col-span-6 space-y-5">
                        <!-- Thông tin trụ sở & Fanpage ra ngoài trang chủ -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="p-5 rounded-2xl bg-lk-greenSoft border border-lk-border space-y-2.5 text-xs sm:text-sm">
                                <h3 class="text-base font-bold text-lk-green">Trụ sở chính LK GROUP</h3>
                                <p class="text-lk-dark leading-relaxed">
                                    <strong>Địa chỉ:</strong> 668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng
                                </p>
                                <p class="text-lk-dark">
                                    <strong>Hotline / Zalo:</strong> <a href="tel:0984113366" class="font-bold text-lk-green hover:text-lk-gold">0984.113.366</a>
                                </p>
                                <p class="text-lk-dark">
                                    <strong>Website:</strong> <a href="https://lkgroup.com" class="font-semibold text-lk-green hover:underline">lkgroup.com</a>
                                </p>
                                <a href="https://maps.app.goo.gl/jNtB9KZxqHjbW5iG7" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-lk-gold hover:underline pt-1">
                                    <span>Mở chỉ đường trên Google Maps →</span>
                                </a>
                            </div>

                            <!-- Khung Fanpage Facebook ngay trên trang chủ -->
                            <div class="p-4 rounded-2xl bg-white border border-lk-border flex flex-col justify-between shadow-xs">
                                <div>
                                    <div class="flex items-center gap-2.5 mb-3">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w200"
                                            data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                                            alt="Fanpage LK GROUP"
                                            class="w-11 h-11 rounded-full object-contain border border-lk-border p-0.5 bg-white shrink-0"
                                            onerror="handleImgError(this, 'LK')"
                                        >
                                        <div class="min-w-0">
                                            <div class="text-sm font-bold text-lk-dark truncate">LK GROUP - Nông Lâm & Trầm Hương</div>
                                            <div class="text-[11px] text-lk-muted">Fanpage chính thức • Đà Nẵng</div>
                                        </div>
                                    </div>
                                    <p class="text-xs text-lk-muted leading-relaxed mb-3">
                                        Theo dõi Fanpage LK Group để cập nhật hình ảnh thực tế tại các Farm, kỹ thuật chăm sóc Dó Bầu và ưu đãi giống cây mới nhất.
                                    </p>
                                </div>
                                <div class="flex items-center gap-2">
                                    <a href="https://www.facebook.com/search/top?q=LK%20GROUP%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1464CC] text-white text-xs font-bold transition-colors">
                                        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                                        <span>Theo dõi Fanpage</span>
                                    </a>
                                    <a href="https://zalo.me/0984113366" target="_blank" rel="noopener noreferrer" class="py-2 px-3 rounded-lg bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs font-bold transition-colors">
                                        Nhắn Zalo
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Bản đồ Google Map hiển thị trực tiếp ngoài trang chủ -->
                        <div class="rounded-2xl overflow-hidden border border-lk-border shadow-xs bg-lk-greenSoft">
                            <div class="px-4 py-2.5 bg-lk-green text-white flex items-center justify-between gap-2 text-xs">
                                <span class="font-semibold truncate">Bản đồ trụ sở: 668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng</span>
                                <a href="https://maps.app.goo.gl/jNtB9KZxqHjbW5iG7" target="_blank" rel="noopener noreferrer" class="text-lk-goldLight hover:underline shrink-0 font-semibold">
                                    Xem bản đồ lớn
                                </a>
                            </div>
                            <iframe
                                title="Bản đồ Google Map LK GROUP Đà Nẵng"
                                src="https://maps.google.com/maps?q=668%20%C4%90%C6%B0%E1%BB%9Dng%20Tr%C6%B0%E1%BB%9Dng%20S%C6%A1n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-64 sm:h-72 border-0 block"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- FOOTER CHUẨN FLATSOME                                                 -->
    <!-- ===================================================================== -->
    <footer class="bg-[#0F3F22] text-white/90 pt-10 pb-24 sm:pb-10 border-t-4 border-lk-gold">
        <div class="lk-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/15">
                <!-- Cột 1: Giới thiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w200"
                            data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                            alt="Logo LK GROUP"
                            class="h-10 w-auto object-contain rounded bg-white p-1"
                            onerror="handleImgError(this, 'LK')"
                        >
                        <div>
                            <div class="text-base font-extrabold text-white">LK GROUP</div>
                            <div class="text-xs text-lk-goldLight">lkgroup.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-white/80 leading-relaxed">
                        Chuyên tư vấn nông học, trồng cây ngắn & dài ngày, đầu tư farm nông lâm nghiệp bền vững và phát triển chuỗi giá trị trầm hương Việt Nam.
                    </p>
                </div>

                <!-- Cột 2: Danh mục nhanh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Danh mục chính</h4>
                    <ul class="space-y-2 text-xs text-white/80">
                        <li><a href="#ve-lk-group" class="hover:text-lk-goldLight transition-colors">• Về LK Group</a></li>
                        <li><a href="#linh-vuc" class="hover:text-lk-goldLight transition-colors">• Lĩnh vực hoạt động</a></li>
                        <li><a href="#tram-huong" class="hover:text-lk-goldLight transition-colors">• Chuỗi giá trị Trầm hương Việt Nam</a></li>
                        <li><a href="#he-thong-farm" class="hover:text-lk-goldLight transition-colors">• Hệ thống Farm & Chi nhánh</a></li>
                        <li><a href="#du-an-dau-tu" class="hover:text-lk-goldLight transition-colors">• Dự án & Cơ hội đầu tư</a></li>
                        <li><a href="#tin-tuc" class="hover:text-lk-goldLight transition-colors">• Tin tức & Kiến thức nông lâm</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hệ thống 5 chi nhánh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Hệ thống Farm & Chi nhánh</h4>
                    <ul class="space-y-2 text-xs text-white/80">
                        <li>• LK Đắk Lắk – Tây Nguyên</li>
                        <li>• LK Khánh Hòa – Thủ phủ Trầm hương</li>
                        <li>• LK Đà Nẵng – Trung tâm điều phối</li>
                        <li>• LK Quảng Trị – Vùng Dó Bầu & Dược liệu</li>
                        <li>• LK Hà Tĩnh – Farm tổng hợp Bắc Trung Bộ</li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-xs text-white/80 leading-relaxed">
                        <li><strong>Địa chỉ:</strong> 668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng</li>
                        <li><strong>Hotline:</strong> <a href="tel:0984113366" class="text-lk-goldLight font-bold hover:underline">0984.113.366</a></li>
                        <li><strong>Zalo:</strong> <a href="https://zalo.me/0984113366" target="_blank" rel="noopener noreferrer" class="hover:text-lk-goldLight">zalo.me/0984113366</a></li>
                        <li><strong>Google Map:</strong> <a href="https://maps.app.goo.gl/jNtB9KZxqHjbW5iG7" target="_blank" rel="noopener noreferrer" class="hover:text-lk-goldLight underline">Xem vị trí LK Group</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-white/70">
                © 2026 LK GROUP (lkgroup.com). Bảo lưu mọi quyền. Phát triển Nông Lâm Nghiệp Bền Vững & Chuỗi Giá Trị Trầm Hương Việt Nam.
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: HIỂN THỊ ĐẦY ĐỦ THÔNG TIN (DESKTOP & MOBILE) -->
    <!-- ===================================================================== -->
    <div class="fixed bottom-3 right-2.5 sm:bottom-5 sm:right-5 z-40 flex flex-col items-end gap-2">
        <!-- Nút Zalo nổi hiển thị đầy đủ thông tin -->
        <a
            href="https://zalo.me/0984113366"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo LK GROUP 0984.113.366"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg pl-2 pr-3 sm:pl-2.5 sm:pr-4 py-1.5 sm:py-2 transition-all border border-white/25"
        >
            <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="flex flex-col leading-tight text-left">
                <span class="text-[9px] sm:text-[10px] text-white/90 font-medium whitespace-nowrap">Chat Zalo tư vấn</span>
                <span class="text-[11px] sm:text-xs font-bold whitespace-nowrap">0984.113.366</span>
            </span>
        </a>

        <!-- Nút Facebook nổi hiển thị đầy đủ thông tin -->
        <a
            href="https://www.facebook.com/search/top?q=LK%20GROUP%20%C4%90%C3%A0%20N%E1%BA%B5ng"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Fanpage Facebook LK GROUP Đà Nẵng"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg pl-2 pr-3 sm:pl-2.5 sm:pr-4 py-1.5 sm:py-2 transition-all border border-white/25"
        >
            <svg class="w-6 h-6 sm:w-7 sm:h-7 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            <span class="flex flex-col leading-tight text-left">
                <span class="text-[9px] sm:text-[10px] text-white/90 font-medium whitespace-nowrap">Fanpage Facebook</span>
                <span class="text-[11px] sm:text-xs font-bold whitespace-nowrap">LK GROUP</span>
            </span>
        </a>

        <!-- Nút Hotline nổi hiển thị đầy đủ thông tin -->
        <a
            href="tel:0984113366"
            aria-label="Gọi Hotline 0984.113.366"
            class="hotline-pulse group flex items-center gap-2 bg-[#DC2626] hover:bg-[#B91C1C] text-white rounded-full shadow-lg pl-2 pr-3 sm:pl-2.5 sm:pr-4 py-1.5 sm:py-2 transition-all border border-white/25"
        >
            <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0">
                <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            </span>
            <span class="flex flex-col leading-tight text-left">
                <span class="text-[9px] sm:text-[10px] text-white/90 font-medium whitespace-nowrap">Hotline 24/7</span>
                <span class="text-[11px] sm:text-xs font-bold whitespace-nowrap">0984.113.366</span>
            </span>
        </a>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT / GIỎ HÀNG (KHÔNG DÙNG ALERT)  -->
    <!-- ===================================================================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs">
        <div class="bg-white rounded-2xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-lk-border">
            <div class="sticky top-0 bg-white px-5 py-3.5 border-b border-lk-border flex items-center justify-between gap-3">
                <h3 id="modal-title" class="text-base sm:text-lg font-bold text-lk-green leading-snug">Chi tiết</h3>
                <button type="button" onclick="closeModal()" aria-label="Đóng" class="p-1.5 rounded-lg text-lk-muted hover:bg-lk-greenSoft">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="modal-body" class="p-5 space-y-4 text-sm text-lk-muted"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT: BANNER SLIDER, DỮ LIỆU SẢN PHẨM, BÀI VIẾT & TƯƠNG TÁC     -->
    <!-- ===================================================================== -->
    <script>
        /**
         * Xử lý dự phòng tải ảnh Google Drive:
         * Thử link lh3.googleusercontent.com trước, nếu vẫn lỗi thì dùng placeholder theo màu LK Group.
         */
        function handleImgError(img, label) {
            if (!img) return;
            if (!img.dataset.triedFallback && img.dataset.fallback) {
                img.dataset.triedFallback = 'true';
                img.src = img.dataset.fallback;
                return;
            }
            img.onerror = null;
            img.src = 'https://placehold.co/800x520/14532D/FFFFFF?text=' + encodeURIComponent(label || 'LK GROUP');
        }

        /* -------------------------------------------------------------------
         * 1. MENU MOBILE DRAWER (KIỂM TRA NULL AN TOÀN)
         * ------------------------------------------------------------------- */
        function openMobileMenu() {
            const mobileDrawer = document.getElementById('mobile-drawer');
            const mobileOverlay = document.getElementById('mobile-drawer-overlay');
            if (mobileDrawer) mobileDrawer.classList.remove('-translate-x-full');
            if (mobileOverlay) mobileOverlay.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeMobileMenu() {
            const mobileDrawer = document.getElementById('mobile-drawer');
            const mobileOverlay = document.getElementById('mobile-drawer-overlay');
            if (mobileDrawer) mobileDrawer.classList.add('-translate-x-full');
            if (mobileOverlay) mobileOverlay.classList.add('hidden');
            document.body.style.overflow = '';
        }

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        /* -------------------------------------------------------------------
         * 2. BANNER SLIDER 2 ẢNH TỰ TRƯỢT CHUYÊN NGHIỆP + HỖ TRỢ VUỐT MOBILE
         * ------------------------------------------------------------------- */
        let currentSlide = 0;
        let slideTimer = null;

        function updateBannerUI() {
            const slides = document.querySelectorAll('.banner-slide');
            const dots = document.querySelectorAll('.banner-dot');
            if (!slides.length) return;

            slides.forEach((slide, idx) => {
                slide.classList.toggle('active', idx === currentSlide);
            });
            dots.forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.add('w-7', 'bg-lk-gold');
                    dot.classList.remove('w-2.5', 'bg-white/60');
                } else {
                    dot.classList.remove('w-7', 'bg-lk-gold');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function goToSlide(index) {
            const slides = document.querySelectorAll('.banner-slide');
            if (!slides.length) return;
            currentSlide = (index + slides.length) % slides.length;
            updateBannerUI();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            const slides = document.querySelectorAll('.banner-slide');
            if (!slides.length) return;
            if (slideTimer) clearInterval(slideTimer);
            slideTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % slides.length;
                updateBannerUI();
            }, 5500);
        }

        /* -------------------------------------------------------------------
         * 3. TAB VỀ LK GROUP & THƯ VIỆN ẢNH CÔNG TY
         * ------------------------------------------------------------------- */
        function switchAboutTab(tabKey) {
            document.querySelectorAll('.about-panel').forEach(p => p.classList.add('hidden'));
            const activePanel = document.getElementById('about-panel-' + tabKey);
            if (activePanel) activePanel.classList.remove('hidden');

            document.querySelectorAll('.about-tab-btn').forEach(btn => {
                btn.classList.remove('bg-lk-green', 'text-white');
                btn.classList.add('bg-lk-greenSoft', 'text-lk-dark');
            });
            const activeBtn = document.getElementById('tab-btn-' + tabKey);
            if (activeBtn) {
                activeBtn.classList.add('bg-lk-green', 'text-white');
                activeBtn.classList.remove('bg-lk-greenSoft', 'text-lk-dark');
            }
        }

        function setCompanyPhoto(fileId) {
            const mainImg = document.getElementById('company-main-img');
            if (!mainImg) return;
            mainImg.dataset.triedFallback = '';
            mainImg.dataset.fallback = 'https://lh3.googleusercontent.com/d/' + fileId;
            mainImg.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
        }

        /* -------------------------------------------------------------------
         * 4. DANH SÁCH SẢN PHẨM (2 CỘT MOBILE, GIÁ & GIẢM GIÁ % GÓC TRÊN TRÁI)
         * ------------------------------------------------------------------- */
        const products = [
            {
                id: 1,
                name: 'Cây Giống Dó Bầu F1 Chuẩn Tạo Trầm (Bầu Lớn)',
                originalPrice: '65.000đ',
                salePrice: '52.000đ',
                discount: '-20%',
                imgId: '1-uvkL0Lh-70OkiLF1hpiyVXFe5DAoz3Q',
                desc: 'Giống Dó Bầu tuyển chọn tại vườn ươm LK Khánh Hòa, tỷ lệ sống cao, sinh trưởng khỏe, phù hợp trồng rừng nguyên liệu tạo trầm sinh học.'
            },
            {
                id: 2,
                name: 'Chế Phẩm Vi Sinh Tạo Trầm Sinh Học LK-Bio (1 Lít)',
                originalPrice: '1.850.000đ',
                salePrice: '1.570.000đ',
                discount: '-15%',
                imgId: '1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19',
                desc: 'Công nghệ vi sinh tạo trầm sạch không hóa chất độc hại, kích thích Dó Bầu tụ dầu tự nhiên đều thân và thơm ngọt sâu.'
            },
            {
                id: 3,
                name: 'Gói Tư Vấn Quy Hoạch & Cải Tạo Đất Nông Học (1 Ha)',
                originalPrice: '15.000.000đ',
                salePrice: '12.000.000đ',
                discount: '-20%',
                imgId: '1iC83extHc_IR24Do2eDgPNQv2z32qYo2',
                desc: 'Bao gồm phân tích mẫu đất, bản vẽ quy hoạch vùng trồng ngắn – dài ngày, hệ thống tưới và phác đồ cải tạo hữu cơ sinh học.'
            },
            {
                id: 4,
                name: 'Bộ Giống Cây Dược Liệu Ngắn Ngày Thu Hồi Vốn Nhanh',
                originalPrice: '4.200.000đ',
                salePrice: '3.650.000đ',
                discount: '-13%',
                imgId: '13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ',
                desc: 'Gói giống cây dược liệu xen canh dưới tán rừng và vườn cây ăn quả, cho thu hoạch chỉ sau 6 – 9 tháng canh tác.'
            },
            {
                id: 5,
                name: 'Gói Giống Cây Ăn Quả & Gỗ Quý Lâm Nghiệp Bền Vững',
                originalPrice: '8.500.000đ',
                salePrice: '7.480.000đ',
                discount: '-12%',
                imgId: '1RguUlqcSVj_HWwj-21GAShXU7FH8TL2D',
                desc: 'Cung cấp giống chuẩn nguồn gốc kèm hướng dẫn kỹ thuật chăm sóc định kỳ từ đội ngũ kỹ sư nông học LK Group.'
            },
            {
                id: 6,
                name: 'Tinh Dầu Trầm Hương Nguyên Chất Khánh Hòa (5ml)',
                originalPrice: '4.500.000đ',
                salePrice: '3.825.000đ',
                discount: '-15%',
                imgId: '1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19',
                desc: 'Chưng cất hoàn toàn từ trầm hương vùng nguyên liệu sạch LK Khánh Hòa, hương ấm sâu bền lâu, đạt tiêu chuẩn xuất khẩu.'
            },
            {
                id: 7,
                name: 'Gói Thiết Kế Mô Hình Farm Nông Lâm Kết Hợp (Agroforestry)',
                originalPrice: '28.000.000đ',
                salePrice: '23.800.000đ',
                discount: '-15%',
                imgId: '1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH',
                desc: 'Quy hoạch tổng thể trang trại đa tầng tán kết hợp tối ưu dòng tiền ngắn hạn và giá trị tín chỉ carbon dài hạn.'
            },
            {
                id: 8,
                name: 'Gói Hợp Tác Trồng & Chăm Sóc 100 Cây Dó Bầu Tạo Trầm',
                originalPrice: '60.000.000đ',
                salePrice: '54.000.000đ',
                discount: '-10%',
                imgId: '1dpr9KyB3V1DARxqC5i7og5_kdT_nOCbV',
                desc: 'Bao gồm cây giống, chăm sóc kỹ thuật, cấy tạo trầm sinh học và hợp đồng cam kết bao tiêu đầu ra từ LK Group.'
            }
        ];

        function renderProducts() {
            const container = document.getElementById('product-grid');
            if (!container) return;

            container.innerHTML = products.map(p => `
                <article class="flatsome-card bg-white rounded-xl sm:rounded-2xl border border-lk-border overflow-hidden flex flex-col min-w-0">
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                        <!-- Giảm giá % ở góc trên bên trái sản phẩm kiểu Flatsome -->
                        <span class="absolute top-2 left-2 z-10 px-2 py-0.5 sm:px-2.5 sm:py-1 rounded-md bg-[#DC2626] text-white text-[11px] sm:text-xs font-bold shadow">
                            ${p.discount}
                        </span>
                        <img
                            src="https://drive.google.com/thumbnail?id=${p.imgId}&sz=w700"
                            data-fallback="https://lh3.googleusercontent.com/d/${p.imgId}"
                            alt="${p.name}"
                            class="w-full h-full object-cover"
                            onerror="handleImgError(this, 'SAN+PHAM+LK')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 flex-1 flex flex-col min-w-0">
                        <!-- Tên sản phẩm đầy đủ, tự xuống dòng gọn gàng không bị thiếu chữ hay tràn viền -->
                        <h3 class="text-[13px] sm:text-sm md:text-[15px] font-bold text-lk-dark leading-snug break-words mb-2">
                            ${p.name}
                        </h3>
                        <div class="mt-auto pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5 mb-3">
                                <span class="text-sm sm:text-base font-extrabold text-lk-green">${p.salePrice}</span>
                                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${p.originalPrice}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button
                                    type="button"
                                    onclick="openProductModal(${p.id})"
                                    class="flex-1 py-2 px-2 rounded-lg bg-lk-greenSoft hover:bg-lk-green text-lk-green hover:text-white border border-lk-green/20 text-[11px] sm:text-xs font-semibold transition-colors"
                                >
                                    Xem & Báo giá
                                </button>
                                <button
                                    type="button"
                                    onclick="addToCart(${p.id})"
                                    aria-label="Thêm vào giỏ hàng"
                                    title="Thêm vào giỏ hàng"
                                    class="p-2 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white transition-colors shrink-0"
                                >
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function openProductModal(id) {
            const p = products.find(item => item.id === id);
            const titleEl = document.getElementById('modal-title');
            const bodyEl = document.getElementById('modal-body');
            if (!p || !titleEl || !bodyEl) return;

            titleEl.textContent = p.name;
            bodyEl.innerHTML = `
                <div class="relative rounded-xl overflow-hidden aspect-[16/10] bg-lk-greenSoft border border-lk-border">
                    <span class="absolute top-3 left-3 px-2.5 py-1 rounded-md bg-[#DC2626] text-white text-xs font-bold">${p.discount}</span>
                    <img src="https://drive.google.com/thumbnail?id=${p.imgId}&sz=w900" data-fallback="https://lh3.googleusercontent.com/d/${p.imgId}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+GROUP')">
                </div>
                <div class="flex items-baseline gap-3">
                    <span class="text-xl font-extrabold text-lk-green">${p.salePrice}</span>
                    <span class="text-sm text-gray-400 line-through">${p.originalPrice}</span>
                </div>
                <p class="leading-relaxed text-lk-dark">${p.desc}</p>
                <div class="pt-2 flex flex-wrap gap-2.5">
                    <button type="button" onclick="addToCart(${p.id}); openCartModal();" class="flex-1 text-center py-2.5 px-4 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white font-semibold text-sm transition-colors">
                        Thêm vào giỏ hàng
                    </button>
                    <a href="#lien-he" onclick="selectProductForQuote('${p.name.replace(/'/g, "\\'")}')" class="flex-1 text-center py-2.5 px-4 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-semibold text-sm transition-colors">
                        Yêu cầu báo giá
                    </a>
                </div>
            `;
            openModal();
        }

        function selectProductForQuote(productName) {
            closeModal();
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = 'Tôi muốn nhận báo giá chi tiết cho: ' + productName;
                noteEl.focus();
            }
        }

        /* -------------------------------------------------------------------
         * 5. DANH MỤC BÀI VIẾT TRANG CHỦ & MODAL ĐỌC BÀI
         * ------------------------------------------------------------------- */
        const posts = [
            {
                id: 1,
                category: 'lk-news',
                categoryLabel: 'Tin tức LK Group',
                date: '18/11/2026',
                title: 'LK Group ký kết mở rộng 300 ha vùng nguyên liệu Dó Bầu bền vững tại Miền Trung',
                excerpt: 'Hợp tác chiến lược giữa LK Group và các hợp tác xã địa phương nhằm chuẩn hóa vùng trồng Dó Bầu gắn với cam kết bao tiêu lâu dài.',
                imgId: '119BaZz8bifYzDw_A4g-FRmTA8DrHvbHP',
                content: 'Tại trung tâm điều phối LK Đà Nẵng, LK Group đã chính thức ký kết thỏa thuận hợp tác phát triển thêm 300 ha vùng nguyên liệu Dó Bầu tại Quảng Trị và Hà Tĩnh. Toàn bộ diện tích được đội ngũ kỹ sư nông học LK Group trực tiếp quy hoạch theo mô hình nông lâm kết hợp, giúp người trồng và nhà đầu tư có nguồn thu ngắn hạn trong khi chờ cây Dó Bầu đạt tuổi cấy tạo trầm sinh học.'
            },
            {
                id: 2,
                category: 'agronomy',
                categoryLabel: 'Cẩm nang nông học',
                date: '12/11/2026',
                title: 'Kỹ thuật lấy ngắn nuôi dài: Xen canh cây dược liệu dưới tán rừng Dó Bầu',
                excerpt: 'Hướng dẫn bố trí mật độ trồng, cải tạo độ tơi xốp của đất và tận dụng ánh sáng tán lá giúp tối ưu hiệu quả kinh tế trên mỗi hecta.',
                imgId: '13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ',
                content: 'Trong 3 đến 5 năm đầu khi cây Dó Bầu và cây gỗ quý chưa khép tán, việc trồng xen canh các loại cây dược liệu, hoa màu và cây công nghiệp ngắn ngày giúp giữ ẩm bề mặt đất, hạn chế cỏ dại và mang lại dòng tiền xoay vòng nhanh. Đội ngũ nông học LK Group khuyến nghị bổ sung phân hữu cơ vi sinh định kỳ 2 lần/năm để bảo vệ hệ vi sinh vật đất.'
            },
            {
                id: 3,
                category: 'agarwood',
                categoryLabel: 'Văn hóa & Thị trường Trầm hương',
                date: '05/11/2026',
                title: 'Xu hướng thị trường Trầm hương sạch Việt Nam trên bản đồ xuất khẩu toàn cầu',
                excerpt: 'Nhu cầu tinh dầu trầm và trầm hương tạo bằng công nghệ sinh học an toàn đang tăng mạnh tại Trung Đông, Nhật Bản và Châu Âu.',
                imgId: '1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19',
                content: 'Trầm hương Việt Nam từ lâu được đánh giá cao về tầng hương ngọt sâu và hàm lượng tinh dầu quý. Tuy nhiên, thị trường quốc tế ngày càng yêu cầu nghiêm ngặt về truy xuất nguồn gốc rừng trồng hợp pháp (CITES/FSC) và quy trình tạo trầm không hóa chất. Đây chính là lợi thế cạnh tranh cốt lõi trong chuỗi giá trị khép kín mà LK Group đang xây dựng.'
            },
            {
                id: 4,
                category: 'agronomy',
                categoryLabel: 'Cẩm nang nông học',
                date: '29/10/2026',
                title: 'Quy trình cải tạo đất bạc màu bằng hệ vi sinh và mô hình Agroforestry',
                excerpt: 'Giải pháp phục hồi độ pH, tăng hàm lượng mùn tự nhiên và nâng cao sức chống chịu sâu bệnh cho vườn cây ăn quả lâu năm.',
                imgId: '1BiCYeKK2XCxWcFRtfmKCwL67TMOkWEvq',
                content: 'Áp dụng tại LK Đắk Lắk và nhiều trang trại Tây Nguyên, mô hình nông lâm kết hợp kết hợp thảm thực vật che phủ giúp giảm xói mòn mùa mưa, hạ nhiệt độ đất mùa khô và gia tăng khả năng hấp thụ dinh dưỡng tự nhiên cho cây dài ngày.'
            },
            {
                id: 5,
                category: 'lk-news',
                categoryLabel: 'Tin tức LK Group',
                date: '20/10/2026',
                title: 'Hội thảo đầu tư Farm nông lâm nghiệp bền vững & Tín chỉ Carbon tại Đà Nẵng',
                excerpt: 'Sự kiện quy tụ các chuyên gia nông học và nhà đầu tư thảo luận cơ chế minh bạch, quản trị rủi ro khi đồng hành phát triển trang trại xanh.',
                imgId: '192rWSvPTv5k1ROkd13KuMQZVqg58KAXL',
                content: 'Hội thảo đã giới thiệu chi tiết các gói đầu tư farm bài bản của LK Group, từ khảo sát thực địa, chuẩn hóa quy trình VietGAP/FSC đến tiềm năng gia tăng giá trị từ tín chỉ carbon trong giai đoạn 2026 – 2035.'
            },
            {
                id: 6,
                category: 'agarwood',
                categoryLabel: 'Văn hóa & Thị trường Trầm hương',
                date: '11/10/2026',
                title: 'Cách phân biệt trầm hương sinh học sạch và trầm ép dầu hóa chất trên thị trường',
                excerpt: 'Những dấu hiệu nhận biết qua vân dầu tự nhiên, mùi hương khi đốt và chứng từ truy xuất nguồn gốc từ nhà sản xuất uy tín.',
                imgId: '1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT',
                content: 'Trầm hương tạo bằng phương pháp sinh học tự nhiên có đường vân dầu xen kẽ thớ gỗ hài hòa, hương thơm dịu nhẹ thanh khiết khi chưa đốt và tỏa khói thơm ấm dễ chịu khi thưởng trầm, không gây cay mắt hay mùi hắc nồng như hàng tẩm ướp hóa chất.'
            }
        ];

        function filterPosts(cat) {
            document.querySelectorAll('.post-cat-btn').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.classList.add('bg-lk-green', 'text-white');
                    btn.classList.remove('bg-white', 'text-lk-dark', 'border', 'border-lk-border');
                } else {
                    btn.classList.remove('bg-lk-green', 'text-white');
                    btn.classList.add('bg-white', 'text-lk-dark', 'border', 'border-lk-border');
                }
            });

            const filtered = cat === 'all' ? posts : posts.filter(p => p.category === cat);
            const grid = document.getElementById('posts-grid');
            if (!grid) return;

            grid.innerHTML = filtered.map(post => `
                <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-lk-greenSoft">
                        <img
                            src="https://drive.google.com/thumbnail?id=${post.imgId}&sz=w800"
                            data-fallback="https://lh3.googleusercontent.com/d/${post.imgId}"
                            alt="${post.title}"
                            class="w-full h-full object-cover"
                            onerror="handleImgError(this, 'TIN+TUC+LK')"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <div class="flex items-center justify-between gap-2 text-[11px] font-semibold text-lk-gold mb-2">
                            <span>${post.categoryLabel}</span>
                            <span class="text-lk-muted font-normal">${post.date}</span>
                        </div>
                        <h3 class="text-sm sm:text-base font-bold text-lk-dark leading-snug mb-2">
                            ${post.title}
                        </h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                            ${post.excerpt}
                        </p>
                        <button type="button" onclick="openPostModal(${post.id})" class="mt-4 inline-flex items-center text-xs sm:text-sm font-semibold text-lk-green hover:text-lk-gold transition-colors text-left">
                            Đọc chi tiết →
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function openPostModal(id) {
            const post = posts.find(item => item.id === id);
            const titleEl = document.getElementById('modal-title');
            const bodyEl = document.getElementById('modal-body');
            if (!post || !titleEl || !bodyEl) return;

            titleEl.textContent = post.title;
            bodyEl.innerHTML = `
                <div class="text-xs font-semibold text-lk-gold">${post.categoryLabel} • ${post.date}</div>
                <div class="rounded-xl overflow-hidden aspect-[16/10] bg-lk-greenSoft border border-lk-border">
                    <img src="https://drive.google.com/thumbnail?id=${post.imgId}&sz=w900" data-fallback="https://lh3.googleusercontent.com/d/${post.imgId}" alt="${post.title}" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+GROUP')">
                </div>
                <p class="text-sm font-medium text-lk-dark leading-relaxed">${post.excerpt}</p>
                <p class="text-sm text-lk-muted leading-relaxed">${post.content}</p>
                <div class="pt-2 border-t border-lk-border flex justify-end">
                    <a href="#lien-he" onclick="closeModal()" class="px-4 py-2 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white text-xs font-semibold transition-colors">
                        Liên hệ chuyên gia LK Group
                    </a>
                </div>
            `;
            openModal();
        }

        /* -------------------------------------------------------------------
         * 6. MODAL CHUNG (KHÔNG DÙNG ALERT)
         * ------------------------------------------------------------------- */
        function openModal() {
            const modal = document.getElementById('detail-modal');
            if (!modal) return;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            const modal = document.getElementById('detail-modal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        /* -------------------------------------------------------------------
         * 7. TÌM KIẾM NHANH & GIỎ HÀNG TRÊN HÀNG TRÊN CỦA HEADER
         * ------------------------------------------------------------------- */
        let cartItems = [];

        function toggleMobileSearch() {
            const bar = document.getElementById('mobile-search-bar');
            if (!bar) return;
            bar.classList.toggle('hidden');
            if (!bar.classList.contains('hidden')) {
                const input = document.getElementById('mobile-search-input');
                if (input) input.focus();
            }
        }

        function handleHeaderSearch(event, inputId) {
            if (event) event.preventDefault();
            const input = document.getElementById(inputId);
            const titleEl = document.getElementById('modal-title');
            const bodyEl = document.getElementById('modal-body');
            if (!titleEl || !bodyEl) return;

            const keyword = (input ? input.value : '').trim().toLowerCase();

            const matchedProducts = products.filter(p =>
                !keyword || p.name.toLowerCase().includes(keyword) || p.desc.toLowerCase().includes(keyword)
            );
            const matchedPosts = posts.filter(post =>
                !keyword || post.title.toLowerCase().includes(keyword) || post.excerpt.toLowerCase().includes(keyword)
            );

            titleEl.textContent = keyword
                ? 'Kết quả tìm kiếm: "' + input.value.trim() + '"'
                : 'Danh mục Sản phẩm & Bài viết nổi bật';

            let html = '';
            if (matchedProducts.length > 0) {
                html += '<div><div class="text-xs font-bold uppercase text-lk-gold mb-2">Sản phẩm & Gói dịch vụ (' + matchedProducts.length + ')</div><div class="space-y-2">';
                html += matchedProducts.map(p => `
                    <div class="flex items-center justify-between gap-3 p-2.5 rounded-xl bg-lk-greenSoft/70 border border-lk-border">
                        <div class="min-w-0">
                            <div class="text-xs sm:text-sm font-bold text-lk-dark">${p.name}</div>
                            <div class="text-xs font-bold text-lk-green mt-0.5">${p.salePrice} <span class="text-gray-400 font-normal line-through ml-1">${p.originalPrice}</span></div>
                        </div>
                        <button type="button" onclick="openProductModal(${p.id})" class="px-3 py-1.5 rounded-lg bg-lk-green text-white text-xs font-semibold shrink-0">Xem</button>
                    </div>
                `).join('');
                html += '</div></div>';
            }

            if (matchedPosts.length > 0) {
                html += '<div><div class="text-xs font-bold uppercase text-lk-gold mb-2">Bài viết & Kiến thức nông lâm (' + matchedPosts.length + ')</div><div class="space-y-2">';
                html += matchedPosts.map(post => `
                    <div class="flex items-center justify-between gap-3 p-2.5 rounded-xl bg-white border border-lk-border">
                        <div class="min-w-0">
                            <div class="text-xs sm:text-sm font-bold text-lk-dark">${post.title}</div>
                            <div class="text-[11px] text-lk-muted mt-0.5">${post.categoryLabel} • ${post.date}</div>
                        </div>
                        <button type="button" onclick="openPostModal(${post.id})" class="px-3 py-1.5 rounded-lg bg-lk-greenSoft text-lk-green text-xs font-semibold shrink-0">Đọc</button>
                    </div>
                `).join('');
                html += '</div></div>';
            }

            if (!html) {
                html = '<p class="text-center py-4 text-lk-muted">Không tìm thấy sản phẩm hoặc bài viết phù hợp. Vui lòng thử từ khóa khác như <strong>Dó Bầu</strong>, <strong>Trầm hương</strong> hoặc <strong>Farm</strong>.</p>';
            }

            bodyEl.innerHTML = html;
            openModal();
        }

        function updateCartBadge() {
            const badge = document.getElementById('cart-count');
            if (!badge) return;
            const totalQty = cartItems.reduce((sum, item) => sum + item.qty, 0);
            badge.textContent = totalQty;
        }

        function parsePriceNumber(priceText) {
            return parseInt((priceText || '0').replace(/[^\d]/g, ''), 10) || 0;
        }

        function formatVnd(amount) {
            return amount.toLocaleString('vi-VN') + 'đ';
        }

        function addToCart(productId) {
            const prod = products.find(p => p.id === productId);
            if (!prod) return;
            const existing = cartItems.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cartItems.push({ id: prod.id, name: prod.name, salePrice: prod.salePrice, qty: 1 });
            }
            updateCartBadge();
        }

        function changeCartQty(productId, delta) {
            const idx = cartItems.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cartItems[idx].qty += delta;
            if (cartItems[idx].qty <= 0) {
                cartItems.splice(idx, 1);
            }
            updateCartBadge();
            openCartModal();
        }

        function openCartModal() {
            const titleEl = document.getElementById('modal-title');
            const bodyEl = document.getElementById('modal-body');
            if (!titleEl || !bodyEl) return;

            titleEl.textContent = 'Giỏ hàng của bạn';
            if (cartItems.length === 0) {
                bodyEl.innerHTML = `
                    <div class="text-center py-6 space-y-3">
                        <p class="text-lk-muted">Giỏ hàng hiện đang trống. Hãy chọn giống cây, sản phẩm trầm hương hoặc gói tư vấn để thêm vào giỏ.</p>
                        <a href="#san-pham" onclick="closeModal()" class="inline-block px-5 py-2.5 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white text-xs sm:text-sm font-semibold transition-colors">
                            Xem danh sách sản phẩm
                        </a>
                    </div>
                `;
                openModal();
                return;
            }

            const total = cartItems.reduce((sum, item) => sum + parsePriceNumber(item.salePrice) * item.qty, 0);
            const rows = cartItems.map(item => `
                <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-lk-greenSoft/70 border border-lk-border">
                    <div class="min-w-0">
                        <div class="text-xs sm:text-sm font-bold text-lk-dark">${item.name}</div>
                        <div class="text-xs font-semibold text-lk-green mt-0.5">${item.salePrice}</div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button type="button" onclick="changeCartQty(${item.id}, -1)" class="w-7 h-7 rounded-md bg-white border border-lk-border font-bold text-lk-dark hover:bg-lk-border">-</button>
                        <span class="w-6 text-center text-xs font-bold text-lk-dark">${item.qty}</span>
                        <button type="button" onclick="changeCartQty(${item.id}, 1)" class="w-7 h-7 rounded-md bg-white border border-lk-border font-bold text-lk-dark hover:bg-lk-border">+</button>
                    </div>
                </div>
            `).join('');

            bodyEl.innerHTML = `
                <div class="space-y-2.5">${rows}</div>
                <div class="pt-3 border-t border-lk-border flex items-center justify-between text-sm sm:text-base font-bold">
                    <span class="text-lk-dark">Tổng tạm tính:</span>
                    <span class="text-lk-green">${formatVnd(total)}</span>
                </div>
                <div class="flex flex-wrap gap-2.5 pt-1">
                    <a href="#lien-he" onclick="sendCartToQuote()" class="flex-1 text-center py-2.5 px-4 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-semibold text-sm transition-colors">
                        Gửi đơn báo giá & đặt hàng
                    </a>
                    <a href="tel:0984113366" class="py-2.5 px-4 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white font-semibold text-sm transition-colors">
                        Gọi 0984.113.366
                    </a>
                </div>
            `;
            openModal();
        }

        function sendCartToQuote() {
            const summary = cartItems.map(i => '- ' + i.name + ' (SL: ' + i.qty + ', Giá: ' + i.salePrice + ')').join('\n');
            closeModal();
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = 'Tôi muốn đặt hàng / nhận báo giá cho giỏ hàng:\n' + summary;
                noteEl.focus();
            }
        }

        /* -------------------------------------------------------------------
         * 8. KHỞI TẠO TOÀN BỘ SỰ KIỆN AN TOÀN SAU KHI DOM SẴN SÀNG
         * ------------------------------------------------------------------- */
        function initLKGroupApp() {
            try {
                // Sự kiện Menu Mobile
                const mobileBtn = document.getElementById('mobile-menu-btn');
                const closeMobileBtn = document.getElementById('close-mobile-menu');
                const mobileOverlay = document.getElementById('mobile-drawer-overlay');

                if (mobileBtn) mobileBtn.addEventListener('click', openMobileMenu);
                if (closeMobileBtn) closeMobileBtn.addEventListener('click', closeMobileMenu);
                if (mobileOverlay) mobileOverlay.addEventListener('click', closeMobileMenu);

                // Sự kiện Banner Slider (nút trái/phải + vuốt cảm ứng)
                const bannerPrev = document.getElementById('banner-prev');
                const bannerNext = document.getElementById('banner-next');
                const heroSlider = document.getElementById('hero-slider');

                if (bannerPrev) bannerPrev.addEventListener('click', () => goToSlide(currentSlide - 1));
                if (bannerNext) bannerNext.addEventListener('click', () => goToSlide(currentSlide + 1));

                if (heroSlider) {
                    let touchStartX = 0;
                    heroSlider.addEventListener('touchstart', (e) => {
                        if (e.changedTouches && e.changedTouches[0]) {
                            touchStartX = e.changedTouches[0].screenX;
                        }
                    }, { passive: true });
                    heroSlider.addEventListener('touchend', (e) => {
                        if (e.changedTouches && e.changedTouches[0]) {
                            const diff = e.changedTouches[0].screenX - touchStartX;
                            if (Math.abs(diff) > 45) {
                                goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                            }
                        }
                    }, { passive: true });
                }

                // Sự kiện Modal
                const modal = document.getElementById('detail-modal');
                if (modal) {
                    modal.addEventListener('click', (e) => {
                        if (e.target === modal) closeModal();
                    });
                }

                document.addEventListener('keydown', (e) => {
                    if (e.key === 'Escape') {
                        closeModal();
                        closeMobileMenu();
                    }
                });

                // Sự kiện Form Báo giá
                const quoteForm = document.getElementById('quote-form');
                const quoteFeedback = document.getElementById('quote-feedback');

                if (quoteForm) {
                    quoteForm.addEventListener('submit', function (e) {
                        e.preventDefault();
                        const nameEl = document.getElementById('q-name');
                        const phoneEl = document.getElementById('q-phone');
                        const serviceEl = document.getElementById('q-service');

                        const name = nameEl ? nameEl.value.trim() : '';
                        const phone = phoneEl ? phoneEl.value.trim() : '';
                        const service = serviceEl ? serviceEl.value : 'Tư vấn LK Group';

                        if (!name || !phone) {
                            if (quoteFeedback) {
                                quoteFeedback.className = 'p-4 rounded-xl bg-red-50 border border-red-200 text-sm text-red-700 font-medium';
                                quoteFeedback.textContent = 'Vui lòng nhập đầy đủ Họ tên và Số điện thoại để LK Group liên hệ báo giá.';
                            }
                            return;
                        }

                        if (quoteFeedback) {
                            quoteFeedback.className = 'p-4 rounded-xl bg-lk-greenSoft border border-lk-green/30 text-sm text-lk-green font-medium';
                            quoteFeedback.innerHTML = 'Cảm ơn <strong>' + name + '</strong>! LK GROUP đã tiếp nhận yêu cầu <em>"' + service + '"</em> qua số <strong>' + phone + '</strong>. Chuyên viên tư vấn sẽ liên hệ lại sớm nhất (Hotline hỗ trợ: 0984.113.366).';
                        }
                        quoteForm.reset();
                    });
                }

                // Khởi chạy dữ liệu giao diện
                renderProducts();
                filterPosts('all');
                updateBannerUI();
                restartAutoSlide();
                updateCartBadge();
            } catch (err) {
                console.error('Lỗi khởi tạo giao diện LK Group:', err);
            }
        }

        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', initLKGroupApp);
        } else {
            initLKGroupApp();
        }
    </script>
</body>
</html>
