<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á - Asianwindow Huế | asianwindowhue.com</title>
    <meta name="description" content="CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á (Asianwindow Huế) - Chuyên sản xuất, thi công cửa nhôm Xingfa nhập khẩu, cửa nhựa lõi thép, cửa kính cường lực, cầu thang kính, phòng tắm kính tại Huế & Miền Trung. Hotline: 0932.462.277.">

    <!-- Ảnh Thumbnail (Open Graph & Twitter Card) dùng chính Logo công ty khi chia sẻ link trang web -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://asianwindowhue.com/">
    <meta property="og:title" content="CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á - Asianwindow Huế">
    <meta property="og:description" content="Chuyên cửa nhôm Xingfa chính hãng, cửa nhựa lõi thép, cửa kính cường lực, cầu thang kính, kính ốp bếp, phòng tắm kính tại 488 Lý Nhân Tông, Phường Hương Trà, TP Huế. Hotline: 0932.462.277.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO">
    <meta property="og:image:alt" content="Logo Công ty Cửa Sổ Châu Á - Asianwindow Huế">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á - Asianwindow Huế">
    <meta name="twitter:description" content="Giải pháp cửa nhôm Xingfa & kính cường lực cao cấp tại Huế. Hotline: 0932.462.277.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO">

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        /* Bảng màu đồng bộ theo sắc nhận diện Logo Asianwindow (Xanh Dương Đậm + Đỏ Nhấn) */
                        brand: {
                            primary: '#004A8F',     /* Xanh dương đậm chủ đạo của logo */
                            dark: '#003366',        /* Xanh navy đậm cho hover & footer */
                            light: '#EBF4FC',       /* Xanh nhạt nền nhẹ */
                            accent: '#D91E2A',      /* Đỏ nổi bật cho giảm giá & CTA */
                            accentDark: '#B3151F',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Cấu hình cơ bản chống tràn viền ngang và lệch trang trên mọi thiết bị */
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
            color: #1e293b;
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 95% kích thước màn hình (chuẩn Flatsome gọn gàng) */
        .ux-container {
            width: 100%;
            padding-left: 12px;
            padding-right: 12px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .ux-container {
                width: 95%;
                max-width: 95vw;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Hiệu ứng Dropdown menu mượt kiểu Flatsome */
        .nav-dropdown-group {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
        }
        .nav-dropdown-group:hover .nav-dropdown-menu,
        .nav-dropdown-group:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Slider 2 banner tự trượt - đảm bảo 2 slide kích thước tuyệt đối bằng nhau */
        .hero-slider-track {
            display: flex;
            transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
            width: 100%;
        }
        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            min-width: 100%;
        }

        /* Tiêu đề Section phong cách Flatsome (gạch chân giữa) */
        .ux-section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .ux-section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 64px;
            height: 3px;
            background-color: #004A8F;
            border-radius: 999px;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi Hotline */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(217, 30, 42, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(217, 30, 42, 0); }
            100% { box-shadow: 0 0 0 0 rgba(217, 30, 42, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER FLATSOME 2 HÀNG ==================== -->
    <!-- Hàng trên: Logo gọn + Thanh tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Thanh danh mục viết liền trên 1 hàng gọn đẹp -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">

        <!-- TOP BAR THÔNG TIN GỌN NHẸ (Ẩn bớt trên màn nhỏ để sạch sẽ) -->
        <div class="bg-brand-dark text-white text-[11px] sm:text-xs py-1.5">
            <div class="ux-container flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2 truncate">
                    <i class="fa-solid fa-location-dot text-sky-300 shrink-0"></i>
                    <span class="truncate">488 Lý Nhân Tông, Phường Hương Trà, TP Huế</span>
                </div>
                <div class="hidden sm:flex items-center gap-4 shrink-0">
                    <span><i class="fa-regular fa-clock text-sky-300 mr-1"></i>Làm việc: 07:30 - 18:00 (T2 - CN)</span>
                    <span class="font-semibold text-sky-200">asianwindowhue.com</span>
                </div>
            </div>
        </div>

        <!-- HÀNG TRÊN HEADER: Logo nhỏ gọn + Tìm kiếm + Giỏ hàng -->
        <div class="bg-white py-2.5 lg:py-3">
            <div class="ux-container flex items-center justify-between gap-2 sm:gap-4">

                <!-- Nút mở Menu Mobile -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo Công Ty (chỉnh gọn nhỏ lại) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO"
                        data-drive-id="1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO"
                        alt="Logo Công Ty TNHH MTV Sản Xuất Thương Mại Cửa Sổ Châu Á"
                        class="drive-img h-9 sm:h-11 lg:h-12 w-auto max-w-[130px] sm:max-w-[165px] object-contain"
                    >
                    <div class="hidden xl:flex flex-col leading-tight">
                        <span class="text-xs font-extrabold text-brand-primary uppercase tracking-tight">CỬA SỔ CHÂU Á</span>
                        <span class="text-[10px] font-semibold text-slate-500 uppercase">ASIANWINDOW HUẾ</span>
                    </div>
                </a>

                <!-- Ô Tìm Kiếm (Giữa) -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3">
                    <div class="flex items-center w-full bg-slate-50 border border-slate-300 rounded-lg overflow-hidden focus-within:border-brand-primary focus-within:ring-1 focus-within:ring-brand-primary">
                        <select id="searchCategorySelect" aria-label="Chọn danh mục tìm kiếm"
                            class="hidden md:block bg-slate-100 text-slate-700 text-xs font-medium px-2.5 py-2.5 border-r border-slate-200 focus:outline-none cursor-pointer">
                            <option value="all">Tất cả</option>
                            <option value="xingfa">Cửa nhôm Xingfa</option>
                            <option value="nhua">Cửa nhựa lõi thép</option>
                            <option value="cuakinh">Cửa kính tự động</option>
                            <option value="cauthang">Cầu thang kính</option>
                            <option value="kinhbep">Kính ốp bếp</option>
                            <option value="phongtam">Phòng tắm kính</option>
                        </select>
                        <input id="headerSearchInput" type="text" placeholder="Tìm cửa nhôm Xingfa, kính cường lực..."
                            class="w-full bg-transparent px-3 py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none min-w-0">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="bg-brand-primary hover:bg-brand-dark text-white px-3 sm:px-4 py-2 text-xs sm:text-sm font-semibold transition-colors shrink-0">
                            <i class="fa-solid fa-magnifying-glass"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ Hàng (Bên phải) -->
                <button id="openCartBtn" type="button"
                    class="relative flex items-center gap-2 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary border border-brand-primary/20 px-3 py-2 rounded-lg transition-colors shrink-0">
                    <i class="fa-solid fa-cart-shopping text-base sm:text-lg"></i>
                    <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Giỏ hàng</span>
                    <span id="cartCountBadge"
                        class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold text-white bg-brand-accent rounded-full">
                        0
                    </span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI HEADER: THANH DANH MỤC (Viết liền trên 1 hàng trên máy tính, chữ nhỏ gọn, không xuống dòng từng tên mục) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/20">
            <div class="ux-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-2 py-0.5">
                    <li>
                        <a href="#trang-chu"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Trang chủ
                        </a>
                    </li>
                    <li>
                        <a href="#gioi-thieu"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Giới thiệu
                        </a>
                    </li>

                    <!-- Dropdown: Cửa nhôm xingfa -->
                    <li class="nav-dropdown-group">
                        <a href="#san-pham" onclick="filterProducts('xingfa')"
                            class="flex items-center gap-1 whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            <span>Cửa nhôm xingfa</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-56 bg-white text-slate-800 shadow-lg rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <li><a href="#san-pham" onclick="filterProducts('1-canh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhôm xingfa 1 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('2-canh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhôm xingfa 2 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('3-canh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhôm xingfa 3 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('4-canh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhôm xingfa 4 cánh</a></li>
                            <li><a href="#san-pham" onclick="filterProducts('5-canh')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhôm xingfa 5 cánh</a></li>
                        </ul>
                    </li>

                    <li>
                        <a href="#danh-muc-san-pham"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Cửa kính cường lực
                        </a>
                    </li>

                    <!-- Dropdown: Sản phẩm -->
                    <li class="nav-dropdown-group">
                        <a href="#danh-muc-san-pham"
                            class="flex items-center gap-1 whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            <span>Sản phẩm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-52 bg-white text-slate-800 shadow-lg rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <li><a href="#san-pham" onclick="filterProducts('all')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhôm xingfa</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa nhựa lõi thép</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cửa kính tự động</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Cầu thang kính</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Kính ốp bếp</a></li>
                            <li><a href="#danh-muc-san-pham" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Phòng tắm kính</a></li>
                        </ul>
                    </li>

                    <li>
                        <a href="#cong-trinh"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Công trình
                        </a>
                    </li>
                    <li>
                        <a href="#bao-gia"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Báo giá
                        </a>
                    </li>
                    <li>
                        <a href="#tin-tuc"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Tin tức
                        </a>
                    </li>
                    <li>
                        <a href="#lien-he"
                            class="block whitespace-nowrap px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight hover:bg-brand-dark rounded transition-colors">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>
    </header>

    <!-- ==================== MENU MOBILE OFF-CANVAS (Đẹp, dễ bấm trên điện thoại) ==================== -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-primary text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục sản phẩm</span>
            <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-brand-dark">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Giới thiệu</a>

            <!-- Accordion Cửa nhôm Xingfa -->
            <div class="border-y border-slate-100 py-1">
                <button type="button" onclick="toggleMobileSubmenu('sub-xingfa', this)"
                    class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">
                    <span>Cửa nhôm xingfa</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="sub-xingfa" class="hidden pl-5 pr-2 py-1 space-y-1 text-xs text-slate-600">
                    <a href="#san-pham" onclick="filterProducts('1-canh')" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhôm xingfa 1 cánh</a>
                    <a href="#san-pham" onclick="filterProducts('2-canh')" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhôm xingfa 2 cánh</a>
                    <a href="#san-pham" onclick="filterProducts('3-canh')" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhôm xingfa 3 cánh</a>
                    <a href="#san-pham" onclick="filterProducts('4-canh')" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhôm xingfa 4 cánh</a>
                    <a href="#san-pham" onclick="filterProducts('5-canh')" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhôm xingfa 5 cánh</a>
                </div>
            </div>

            <a href="#danh-muc-san-pham" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Cửa kính cường lực</a>

            <!-- Accordion Sản phẩm -->
            <div class="border-y border-slate-100 py-1">
                <button type="button" onclick="toggleMobileSubmenu('sub-sanpham', this)"
                    class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">
                    <span>Sản phẩm</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="sub-sanpham" class="hidden pl-5 pr-2 py-1 space-y-1 text-xs text-slate-600">
                    <a href="#san-pham" onclick="filterProducts('all')" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhôm xingfa</a>
                    <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa nhựa lõi thép</a>
                    <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cửa kính tự động</a>
                    <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 hover:text-brand-primary">• Cầu thang kính</a>
                    <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 hover:text-brand-primary">• Kính ốp bếp</a>
                    <a href="#danh-muc-san-pham" class="mobile-nav-link block py-2 hover:text-brand-primary">• Phòng tắm kính</a>
                </div>
            </div>

            <a href="#cong-trinh" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Công trình</a>
            <a href="#bao-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Báo giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand-primary">Liên hệ</a>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary">ASIANWINDOW HUẾ</p>
            <p>488 Lý Nhân Tông, P. Hương Trà, TP Huế</p>
            <p>Hotline: <a href="tel:0932462277" class="font-bold text-brand-accent">0932.462.277</a></p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- ========== UX SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (KÍCH THƯỚC BẰNG NHAU, CHỮ NẰM TRỌN BÊN TRONG, CÁCH XA VIỀN) ========== -->
        <section class="py-3 sm:py-4 bg-slate-50">
            <div class="ux-container">
                <div id="heroSlider" class="relative overflow-hidden rounded-xl shadow-md bg-brand-dark">
                    <div id="heroSliderTrack" class="hero-slider-track">

                        <!-- BANNER 1 -->
                        <div class="hero-slide bg-gradient-to-br from-[#002B55] via-[#004A8F] to-[#0066B3] text-white">
                            <!-- Padding rộng cách xa viền ảnh banner & nút điều hướng để không bao giờ bị thiếu chữ trên điện thoại & máy tính -->
                            <div class="w-full h-full min-h-[360px] sm:min-h-[380px] md:min-h-[420px] lg:min-h-[450px] px-10 py-8 sm:px-14 sm:py-10 md:px-16 md:py-12 flex flex-col md:flex-row items-center justify-between gap-6">
                                <!-- Nội dung chữ bên trái -->
                                <div class="w-full md:w-[56%] text-center md:text-left space-y-3 sm:space-y-4">
                                    <p class="text-[11px] sm:text-xs font-bold uppercase tracking-widest text-sky-200">
                                        ASIANWINDOW HUẾ • UY TÍN TẠO THƯƠNG HIỆU
                                    </p>
                                    <h1 class="text-lg sm:text-2xl md:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                                        CỬA NHÔM XINGFA NHẬP KHẨU CHÍNH HÃNG TẠI HUẾ
                                    </h1>
                                    <p class="text-xs sm:text-sm md:text-base text-sky-100 leading-relaxed max-w-xl mx-auto md:mx-0">
                                        Sản xuất trực tiếp tại xưởng 488 Lý Nhân Tông, Hương Trà. Phụ kiện Kinlong đồng bộ, kính cường lực an toàn, cách âm vượt trội và bảo hành chính hãng dài hạn.
                                    </p>
                                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2.5 pt-1">
                                        <a href="#bao-gia"
                                            class="bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold px-4 sm:px-6 py-2.5 rounded-lg shadow transition-colors">
                                            Nhận Báo Giá Ngay
                                        </a>
                                        <a href="#san-pham"
                                            class="bg-white/15 hover:bg-white/25 border border-white/40 text-white text-xs sm:text-sm font-semibold px-4 sm:px-6 py-2.5 rounded-lg transition-colors">
                                            Xem Mẫu Cửa
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh sản phẩm nằm gọn bên trong banner -->
                                <div class="w-full md:w-[40%] flex justify-center">
                                    <div class="w-full max-w-[260px] sm:max-w-[320px] md:max-w-[380px] aspect-[16/10] bg-white/10 p-2 rounded-xl border border-white/25 shadow-xl">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-"
                                            data-drive-id="1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-"
                                            alt="Cửa nhôm Xingfa nhập khẩu Asianwindow Huế"
                                            class="drive-img w-full h-full object-cover rounded-lg bg-white"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 (Cấu trúc & kích thước đồng bộ 100% với Banner 1) -->
                        <div class="hero-slide bg-gradient-to-br from-[#0B2239] via-[#003F7D] to-[#125E99] text-white">
                            <div class="w-full h-full min-h-[360px] sm:min-h-[380px] md:min-h-[420px] lg:min-h-[450px] px-10 py-8 sm:px-14 sm:py-10 md:px-16 md:py-12 flex flex-col md:flex-row items-center justify-between gap-6">
                                <!-- Nội dung chữ bên trái -->
                                <div class="w-full md:w-[56%] text-center md:text-left space-y-3 sm:space-y-4">
                                    <p class="text-[11px] sm:text-xs font-bold uppercase tracking-widest text-amber-300">
                                        THI CÔNG TRỌN GÓI NHÀ PHỐ • BIỆT THỰ • KHÁCH SẠN
                                    </p>
                                    <h2 class="text-lg sm:text-2xl md:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                                        CỬA KÍNH CƯỜNG LỰC & NHÔM KÍNH CAO CẤP MIỀN TRUNG
                                    </h2>
                                    <p class="text-xs sm:text-sm md:text-base text-sky-100 leading-relaxed max-w-xl mx-auto md:mx-0">
                                        Tư vấn & khảo sát đo đạc miễn phí tận công trình. Đảm bảo tiến độ chuẩn xác, thẩm mỹ sắc nét cho cửa kính tự động, cầu thang kính, phòng tắm kính và kính ốp bếp.
                                    </p>
                                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2.5 pt-1">
                                        <a href="#cong-trinh"
                                            class="bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold px-4 sm:px-6 py-2.5 rounded-lg shadow transition-colors">
                                            Xem Công Trình Thực Tế
                                        </a>
                                        <a href="tel:0932462277"
                                            class="bg-white/15 hover:bg-white/25 border border-white/40 text-white text-xs sm:text-sm font-semibold px-4 sm:px-6 py-2.5 rounded-lg transition-colors">
                                            Tư Vấn: 0932.462.277
                                        </a>
                                    </div>
                                </div>

                                <!-- Khung ảnh dự án nằm gọn bên trong banner -->
                                <div class="w-full md:w-[40%] flex justify-center">
                                    <div class="w-full max-w-[260px] sm:max-w-[320px] md:max-w-[380px] aspect-[16/10] bg-white/10 p-2 rounded-xl border border-white/25 shadow-xl">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ"
                                            data-drive-id="1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ"
                                            alt="Thi công dự án nhôm kính khách sạn resort Asianwindow"
                                            class="drive-img w-full h-full object-cover rounded-lg bg-white"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút trượt Trái / Phải gọn sát mép (Chữ đã cách xa viền nhờ padding px-10/px-16) -->
                    <button id="prevSlideBtn" type="button" aria-label="Banner trước"
                        class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition-colors z-10">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo"
                        class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition-colors z-10">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Slide -->
                    <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
                        <button type="button" data-slide="0" aria-label="Slide 1" class="slider-dot w-6 h-2 rounded-full bg-white transition-all"></button>
                        <button type="button" data-slide="1" aria-label="Slide 2" class="slider-dot w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 2: GIỚI THIỆU CÔNG TY & CAM KẾT DỊCH VỤ (Phong cách Flatsome giống web mẫu) ========== -->
        <section id="gioi-thieu" class="py-8 sm:py-12 bg-white">
            <div class="ux-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-start">

                    <!-- Cột giới thiệu công ty -->
                    <div class="lg:col-span-7 space-y-4">
                        <h2 class="text-lg sm:text-2xl font-extrabold text-brand-primary uppercase leading-snug">
                            CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á – ASIANWINDOW HUẾ
                        </h2>
                        <p class="text-sm text-slate-700 leading-relaxed">
                            <strong>Asianwindow Huế</strong> (website chính thức <strong class="text-brand-primary">asianwindowhue.com</strong>) là đơn vị chuyên sâu trong lĩnh vực thiết kế, gia công sản xuất trực tiếp và thi công lắp đặt các hạng mục nhôm kính cao cấp tại Thành phố Huế, Đà Nẵng và khu vực Miền Trung.
                        </p>
                        <p class="text-sm text-slate-700 leading-relaxed">
                            Các dòng sản phẩm chủ lực bao gồm: <strong>Cửa nhôm Xingfa nhập khẩu chính hãng</strong>, <strong>Cửa nhựa lõi thép uPVC</strong>, <strong>Cửa kính cường lực</strong>, <strong>Cửa kính tự động</strong>, <strong>Cầu thang kính</strong>, <strong>Kính ốp bếp</strong> và <strong>Phòng tắm kính</strong>. Với phương châm <em>“Uy tín – Chất lượng – Tiến độ – Chuyên nghiệp”</em>, chúng tôi mang đến những không gian sống hiện đại, bền bỉ trước khí hậu miền Trung.
                        </p>

                        <!-- 4 Chỉ số nổi bật giống web mẫu -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                            <div class="bg-brand-light rounded-xl p-3 text-center border border-brand-primary/10">
                                <div class="text-xl sm:text-2xl font-extrabold text-brand-primary">150+</div>
                                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Dự án hoàn thành</div>
                            </div>
                            <div class="bg-brand-light rounded-xl p-3 text-center border border-brand-primary/10">
                                <div class="text-xl sm:text-2xl font-extrabold text-brand-primary">50+</div>
                                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Kỹ thuật kinh nghiệm</div>
                            </div>
                            <div class="bg-brand-light rounded-xl p-3 text-center border border-brand-primary/10">
                                <div class="text-xl sm:text-2xl font-extrabold text-brand-primary">100+</div>
                                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Mẫu cửa chất lượng</div>
                            </div>
                            <div class="bg-brand-light rounded-xl p-3 text-center border border-brand-primary/10">
                                <div class="text-xl sm:text-2xl font-extrabold text-brand-accent">100%</div>
                                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Khách hàng hài lòng</div>
                            </div>
                        </div>
                    </div>

                    <!-- Bảng cam kết dịch vụ (tương tự bảng ưu đãi trên ngochanwindow.com) -->
                    <div class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-xl p-5 shadow-sm">
                        <h3 class="text-base font-bold text-brand-primary uppercase mb-3 flex items-center gap-2">
                            <i class="fa-solid fa-shield-halved text-brand-accent"></i>
                            Cam Kết Từ Asianwindow Huế
                        </h3>
                        <div class="divide-y divide-slate-200 text-xs sm:text-sm">
                            <div class="py-2.5 flex items-center justify-between gap-2">
                                <span class="font-semibold text-slate-700"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hotline tư vấn:</span>
                                <a href="tel:0932462277" class="font-bold text-brand-accent">0932.462.277</a>
                            </div>
                            <div class="py-2.5 flex items-center justify-between gap-2">
                                <span class="font-semibold text-slate-700"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Khảo sát & lắp đặt:</span>
                                <span class="text-slate-700 text-right">Đo đạc miễn phí tận nơi</span>
                            </div>
                            <div class="py-2.5 flex items-center justify-between gap-2">
                                <span class="font-semibold text-slate-700"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Ưu đãi trực tiếp:</span>
                                <span class="text-slate-700 text-right">Giá xưởng, chiết khấu cao</span>
                            </div>
                            <div class="py-2.5 flex items-center justify-between gap-2">
                                <span class="font-semibold text-slate-700"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Chính sách bảo hành:</span>
                                <span class="text-slate-700 text-right">Bảo hành dài hạn 2 - 5 năm</span>
                            </div>
                            <div class="py-2.5 flex items-center justify-between gap-2">
                                <span class="font-semibold text-slate-700"><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Vật tư chính hãng:</span>
                                <span class="text-slate-700 text-right">Nhôm Xingfa, phụ kiện Kinlong</span>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 3: DANH MỤC SẢN PHẨM NỔI BẬT (6 danh mục web mẫu + ảnh Google Drive, chữ nhỏ gọn) ========== -->
        <section id="danh-muc-san-pham" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200">
            <div class="ux-container">
                <div class="text-center mb-6 sm:mb-8">
                    <h2 class="ux-section-title text-lg sm:text-2xl font-extrabold text-brand-primary uppercase">
                        DANH MỤC SẢN PHẨM NỔI BẬT
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Giải pháp cửa nhôm kính và nội thất kính đồng bộ cho mọi công trình
                    </p>
                </div>

                <!-- 2 cột trên điện thoại, 3 cột trên tablet, 6 cột trên máy tính -->
                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4">
                    <!-- Danh mục 1 -->
                    <a href="#san-pham" onclick="filterProducts('all')"
                        class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md hover:border-brand-primary transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX"
                                data-drive-id="1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX"
                                alt="Cửa nhôm xingfa"
                                class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-2.5 text-center flex-1 flex items-center justify-center">
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 group-hover:text-brand-primary uppercase leading-tight">
                                Cửa nhôm xingfa
                            </h3>
                        </div>
                    </a>

                    <!-- Danh mục 2 -->
                    <a href="#bao-gia" onclick="selectQuoteProduct('Cửa nhựa lõi thép')"
                        class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md hover:border-brand-primary transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA"
                                data-drive-id="1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA"
                                alt="Cửa nhựa lõi thép"
                                class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-2.5 text-center flex-1 flex items-center justify-center">
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 group-hover:text-brand-primary uppercase leading-tight">
                                Cửa nhựa lõi thép
                            </h3>
                        </div>
                    </a>

                    <!-- Danh mục 3 -->
                    <a href="#bao-gia" onclick="selectQuoteProduct('Cửa kính tự động')"
                        class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md hover:border-brand-primary transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ"
                                data-drive-id="1PIFP1UCQs_FIaKCgGwcJWt-5wTnST9iJ"
                                alt="Cửa tự động"
                                class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-2.5 text-center flex-1 flex items-center justify-center">
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 group-hover:text-brand-primary uppercase leading-tight">
                                Cửa tự động
                            </h3>
                        </div>
                    </a>

                    <!-- Danh mục 4 -->
                    <a href="#bao-gia" onclick="selectQuoteProduct('Cầu thang kính')"
                        class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md hover:border-brand-primary transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul"
                                data-drive-id="1FnuITlKMjk-xTxkIV96ABv43S1PG--Ul"
                                alt="Cầu thang kính"
                                class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-2.5 text-center flex-1 flex items-center justify-center">
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 group-hover:text-brand-primary uppercase leading-tight">
                                Cầu thang kính
                            </h3>
                        </div>
                    </a>

                    <!-- Danh mục 5 -->
                    <a href="#bao-gia" onclick="selectQuoteProduct('Kính ốp bếp')"
                        class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md hover:border-brand-primary transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb"
                                data-drive-id="1ilanOshTrs9llnMXWl5iZ8DtgptJ0hCb"
                                alt="Kính ốp bếp"
                                class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-2.5 text-center flex-1 flex items-center justify-center">
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 group-hover:text-brand-primary uppercase leading-tight">
                                Kính ốp bếp
                            </h3>
                        </div>
                    </a>

                    <!-- Danh mục 6 -->
                    <a href="#bao-gia" onclick="selectQuoteProduct('Phòng tắm kính')"
                        class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md hover:border-brand-primary transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img src="https://lh3.googleusercontent.com/d/1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH"
                                data-drive-id="1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH"
                                alt="Phòng tắm kính"
                                class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-2.5 text-center flex-1 flex items-center justify-center">
                            <h3 class="text-[12px] sm:text-[13px] font-bold text-slate-800 group-hover:text-brand-primary uppercase leading-tight">
                                Phòng tắm kính
                            </h3>
                        </div>
                    </a>
                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 4: SẢN PHẨM CỬA NHÔM XINGFA (2 cột trên điện thoại, giá + giảm giá % góc trên bên trái, tên không tràn/thiếu chữ) ========== -->
        <section id="san-pham" class="py-8 sm:py-12 bg-white">
            <div class="ux-container">
                <div class="text-center mb-6">
                    <h2 class="ux-section-title text-lg sm:text-2xl font-extrabold text-brand-primary uppercase">
                        BÁO GIÁ CỬA NHÔM XINGFA CHÍNH HÃNG
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Giá tính theo m² đã bao gồm kính cường lực & phụ kiện đồng bộ • Khảo sát miễn phí tại Huế
                    </p>
                </div>

                <!-- Bộ lọc nhanh sản phẩm gọn gàng -->
                <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6" id="productFilterTabs">
                    <button type="button" onclick="filterProducts('all')" data-filter="all"
                        class="filter-tab active bg-brand-primary text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition-colors">
                        Tất cả (6)
                    </button>
                    <button type="button" onclick="filterProducts('1-canh')" data-filter="1-canh"
                        class="filter-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3 py-1.5 rounded-lg transition-colors">
                        1 cánh
                    </button>
                    <button type="button" onclick="filterProducts('2-canh')" data-filter="2-canh"
                        class="filter-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3 py-1.5 rounded-lg transition-colors">
                        2 cánh
                    </button>
                    <button type="button" onclick="filterProducts('3-canh')" data-filter="3-canh"
                        class="filter-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3 py-1.5 rounded-lg transition-colors">
                        3 cánh
                    </button>
                    <button type="button" onclick="filterProducts('4-canh')" data-filter="4-canh"
                        class="filter-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3 py-1.5 rounded-lg transition-colors">
                        4 cánh
                    </button>
                    <button type="button" onclick="filterProducts('xep-truot')" data-filter="xep-truot"
                        class="filter-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3 py-1.5 rounded-lg transition-colors">
                        Xếp trượt / Cửa sổ
                    </button>
                </div>

                <!-- Lưới sản phẩm: 2 CỘT trên điện thoại, 3 CỘT trên máy tính -->
                <div id="productGrid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5">
                    <!-- Sản phẩm được render tự động bằng JS từ danh sách chuẩn -->
                </div>

                <div id="noProductMsg" class="hidden text-center py-8 text-sm text-slate-500">
                    Không tìm thấy sản phẩm phù hợp với từ khóa của bạn.
                    <button type="button" onclick="resetSearchAndFilter()" class="text-brand-primary font-bold underline ml-1">Xem tất cả sản phẩm</button>
                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 5: CÁC DỰ ÁN NỔI BẬT (6 dự án Đà Nẵng / Miền Trung theo link Drive) ========== -->
        <section id="cong-trinh" class="py-8 sm:py-12 bg-slate-50 border-y border-slate-200">
            <div class="ux-container">
                <div class="text-center mb-6 sm:mb-8">
                    <h2 class="ux-section-title text-lg sm:text-2xl font-extrabold text-brand-primary uppercase">
                        CÁC DỰ ÁN TIÊU BIỂU ĐÃ THI CÔNG
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Năng lực thi công thực tế tại các khách sạn, resort và công trình lớn khu vực Đà Nẵng – Miền Trung
                    </p>
                </div>

                <!-- Lưới 6 dự án: 2 cột mobile, 3 cột desktop -->
                <div id="projectGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5">
                    <!-- Render bởi JS -->
                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 6: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ ========== -->
        <section id="tin-tuc" class="py-8 sm:py-12 bg-white">
            <div class="ux-container">
                <div class="text-center mb-6">
                    <h2 class="ux-section-title text-lg sm:text-2xl font-extrabold text-brand-primary uppercase">
                        TIN TỨC & KINH NGHIỆM CHỌN CỬA
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Cập nhật kiến thức kỹ thuật, bảng giá và mẹo bảo dưỡng cửa nhôm kính
                    </p>
                </div>

                <!-- Danh mục bài viết trang chủ -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-6" id="articleCategoryTabs">
                    <button type="button" onclick="filterArticles('all')" data-cat="all"
                        class="article-tab active bg-brand-primary text-white text-xs font-semibold px-3.5 py-1.5 rounded-lg transition-colors">
                        Tất cả bài viết
                    </button>
                    <button type="button" onclick="filterArticles('tu-van')" data-cat="tu-van"
                        class="article-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3.5 py-1.5 rounded-lg transition-colors">
                        Tư vấn chọn cửa
                    </button>
                    <button type="button" onclick="filterArticles('bao-gia')" data-cat="bao-gia"
                        class="article-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3.5 py-1.5 rounded-lg transition-colors">
                        Báo giá & Kỹ thuật
                    </button>
                    <button type="button" onclick="filterArticles('bao-duong')" data-cat="bao-duong"
                        class="article-tab bg-slate-100 text-slate-700 hover:bg-brand-light hover:text-brand-primary text-xs font-semibold px-3.5 py-1.5 rounded-lg transition-colors">
                        Kinh nghiệm bảo dưỡng
                    </button>
                </div>

                <!-- Danh sách bài viết -->
                <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
                    <!-- Render bởi JS -->
                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 7: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK TRANG CHỦ ========== -->
        <section id="bao-gia" class="py-8 sm:py-12 bg-brand-light/70 border-y border-slate-200">
            <div class="ux-container">
                <div class="text-center mb-6 sm:mb-8">
                    <h2 class="ux-section-title text-lg sm:text-2xl font-extrabold text-brand-primary uppercase">
                        ĐĂNG KÝ NHẬN BÁO GIÁ & KẾT NỐI TRỰC TIẾP
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Để lại thông tin để nhận bảng báo giá chi tiết miễn phí trong 15 phút • Hotline: <strong class="text-brand-accent">0932.462.277</strong>
                    </p>
                </div>

                <!-- Bố cục 3 khối rõ ràng, dễ dựng lại bằng Row 3 Columns hoặc 2 Rows trên UXBuilder Flatsome -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

                    <!-- KHỐI 1: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
                    <div class="lg:col-span-4 bg-white rounded-xl shadow-sm border border-slate-200 p-5 flex flex-col justify-between">
                        <div>
                            <h3 class="text-base font-extrabold text-brand-primary uppercase mb-1 flex items-center gap-2">
                                <i class="fa-solid fa-file-signature text-brand-accent"></i>
                                Form Yêu Cầu Báo Giá
                            </h3>
                            <p class="text-xs text-slate-500 mb-4">Kỹ thuật viên Asianwindow Huế sẽ liên hệ khảo sát tận nơi.</p>

                            <form id="quoteRequestForm" class="space-y-3">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-1 focus:ring-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0932.462.277"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-1 focus:ring-brand-primary">
                                </div>
                                <div>
                                    <label for="qProduct" class="block text-xs font-semibold text-slate-700 mb-1">Hạng mục cần báo giá</label>
                                    <select id="qProduct"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Cửa nhôm Xingfa nhập khẩu">Cửa nhôm Xingfa nhập khẩu</option>
                                        <option value="Cửa nhựa lõi thép">Cửa nhựa lõi thép</option>
                                        <option value="Cửa kính cường lực">Cửa kính cường lực</option>
                                        <option value="Cửa kính tự động">Cửa kính tự động</option>
                                        <option value="Cầu thang kính">Cầu thang kính</option>
                                        <option value="Kính ốp bếp">Kính ốp bếp</option>
                                        <option value="Phòng tắm kính">Phòng tắm kính</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Ghi chú</label>
                                    <textarea id="qNote" rows="2" placeholder="Nhập địa chỉ công trình, số lượng bộ cửa..."
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                                </div>
                                <button type="submit"
                                    class="w-full bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-xs sm:text-sm py-2.5 px-4 rounded-lg shadow transition-colors uppercase">
                                    Gửi Yêu Cầu Báo Giá Ngay
                                </button>
                                <div id="quoteSuccessBox" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs leading-relaxed">
                                    <i class="fa-solid fa-circle-check mr-1 text-emerald-600"></i>
                                    Cảm ơn bạn! Yêu cầu báo giá đã được ghi nhận. Asianwindow Huế sẽ gọi lại qua số điện thoại bạn cung cấp sớm nhất.
                                </div>
                            </form>
                        </div>
                    </div>

                    <!-- KHỐI 2: BẢN ĐỒ GOOGLE MAP ĐƯA RA NGOÀI TRANG CHỦ -->
                    <div class="lg:col-span-4 bg-white rounded-xl shadow-sm border border-slate-200 p-5 flex flex-col">
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <h3 class="text-base font-extrabold text-brand-primary uppercase flex items-center gap-2">
                                <i class="fa-solid fa-map-location-dot text-brand-accent"></i>
                                Bản Đồ Xưởng & Showroom
                            </h3>
                            <a href="https://maps.google.com/?q=488+Lý+Nhân+Tông,+Phường+Hương+Trà,+TP+Huế" target="_blank" rel="noopener"
                                class="text-[11px] font-bold text-brand-primary hover:underline whitespace-nowrap">
                                Mở Maps <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
                            </a>
                        </div>
                        <p class="text-xs text-slate-600 mb-3">
                            <strong>Địa chỉ:</strong> 488 Lý Nhân Tông, Phường Hương Trà, TP Huế
                        </p>
                        <div class="w-full flex-1 min-h-[260px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
                            <iframe
                                title="Bản đồ Công ty Cửa Sổ Châu Á - 488 Lý Nhân Tông, Phường Hương Trà, TP Huế"
                                src="https://maps.google.com/maps?q=488%20L%C3%BD%20Nh%C3%A2n%20T%C3%B4ng,%20H%C6%B0%C6%A1ng%20Tr%C3%A0,%20Hu%E1%BA%BF&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[260px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                    </div>

                    <!-- KHỐI 3: FANPAGE FACEBOOK ĐƯA RA NGOÀI TRANG CHỦ -->
                    <div class="lg:col-span-4 bg-white rounded-xl shadow-sm border border-slate-200 p-5 flex flex-col">
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <h3 class="text-base font-extrabold text-brand-primary uppercase flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                                Fanpage Facebook
                            </h3>
                            <a href="https://www.facebook.com/cuanhuacuanhomhue" target="_blank" rel="noopener"
                                class="text-[11px] font-bold text-[#1877F2] hover:underline whitespace-nowrap">
                                Theo dõi trang <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
                            </a>
                        </div>

                        <!-- Thẻ giới thiệu Fanpage luôn hiển thị đẹp kể cả khi trình duyệt chặn iframe Facebook -->
                        <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200 mb-3">
                            <img src="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO"
                                data-drive-id="1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO"
                                alt="Fanpage Asianwindow Huế"
                                class="drive-img w-11 h-11 rounded-full object-contain bg-white border border-slate-200 p-0.5 shrink-0">
                            <div class="min-w-0 flex-1">
                                <a href="https://www.facebook.com/cuanhuacuanhomhue" target="_blank" rel="noopener"
                                    class="block text-xs sm:text-sm font-bold text-slate-800 hover:text-[#1877F2] truncate">
                                    Asianwindow - Cửa Nhôm, Cửa Nhựa Huế
                                </a>
                                <p class="text-[11px] text-slate-500 truncate">fb.com/cuanhuacuanhomhue</p>
                            </div>
                            <a href="https://www.facebook.com/cuanhuacuanhomhue" target="_blank" rel="noopener"
                                class="bg-[#1877F2] hover:bg-blue-700 text-white text-[11px] font-bold px-3 py-1.5 rounded-lg shrink-0 transition-colors">
                                Thích Trang
                            </a>
                        </div>

                        <!-- Facebook Page Plugin Iframe -->
                        <div class="w-full flex-1 min-h-[210px] rounded-lg overflow-hidden border border-slate-200 bg-slate-50 flex items-center justify-center">
                            <iframe
                                title="Fanpage Asianwindow Huế"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fcuanhuacuanhomhue&tabs=timeline&width=380&height=230&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[230px] border-0 overflow-hidden"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                loading="lazy">
                            </iframe>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ========== UX SECTION 8: ĐỐI TÁC CỦA CHÚNG TÔI (6 ảnh đối tác từ Google Drive) ========== -->
        <section class="py-8 sm:py-10 bg-white">
            <div class="ux-container">
                <div class="text-center mb-6">
                    <h2 class="ux-section-title text-base sm:text-xl font-extrabold text-brand-primary uppercase">
                        ĐỐI TÁC CỦA CHÚNG TÔI
                    </h2>
                </div>
                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4 items-center">
                    <div class="bg-white border border-slate-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-sm transition-shadow">
                        <img src="https://lh3.googleusercontent.com/d/13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk" data-drive-id="13il4TeS8ZnrK0CD4VDPMdNX3EKxY8AFk" alt="Đối tác cung cấp nhôm kính 1" class="drive-img max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-sm transition-shadow">
                        <img src="https://lh3.googleusercontent.com/d/1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq" data-drive-id="1QRcPtjWfg5PEQXw6UMg6ZylQhg8BpzUq" alt="Đối tác cung cấp nhôm kính 2" class="drive-img max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-sm transition-shadow">
                        <img src="https://lh3.googleusercontent.com/d/1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn" data-drive-id="1-Ka-zScPzx653Tg2oWE9-qmFtTdn3Svn" alt="Đối tác cung cấp nhôm kính 3" class="drive-img max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-sm transition-shadow">
                        <img src="https://lh3.googleusercontent.com/d/1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT" data-drive-id="1Oy52Wdfy5x6DKF1lyfYxpZTD5fvGH5vT" alt="Đối tác cung cấp nhôm kính 4" class="drive-img max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-sm transition-shadow">
                        <img src="https://lh3.googleusercontent.com/d/1SDcarhnX0yypmqdbawICjYBRtFnKngn-" data-drive-id="1SDcarhnX0yypmqdbawICjYBRtFnKngn-" alt="Đối tác cung cấp nhôm kính 5" class="drive-img max-h-full max-w-full object-contain">
                    </div>
                    <div class="bg-white border border-slate-200 rounded-xl p-3 h-20 sm:h-24 flex items-center justify-center hover:shadow-sm transition-shadow">
                        <img src="https://lh3.googleusercontent.com/d/1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg" data-drive-id="1Ua4C1iiZqrjkWx-3h2quvqM0w_Xj33fg" alt="Đối tác cung cấp nhôm kính 6" class="drive-img max-h-full max-w-full object-contain">
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER FLATSOME 4 CỘT ==================== -->
    <footer id="lien-he" class="bg-brand-dark text-slate-200 pt-10 pb-6 text-xs sm:text-sm">
        <div class="ux-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/15">

                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5 bg-white/95 p-2 rounded-lg w-fit">
                        <img src="https://lh3.googleusercontent.com/d/1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO"
                            data-drive-id="1KzaXI0Ti2uZkCydJ2Byca70k1zGUdvkO"
                            alt="Logo Cửa Sổ Châu Á"
                            class="drive-img h-9 w-auto object-contain">
                    </div>
                    <h4 class="font-bold text-white uppercase text-xs sm:text-sm leading-snug">
                        CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-sky-300 mt-0.5 shrink-0"></i>
                            <span>488 Lý Nhân Tông, Phường Hương Trà, TP Huế</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-sky-300 shrink-0"></i>
                            <a href="tel:0932462277" class="font-bold text-white hover:text-sky-300">0932.462.277</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-envelope text-sky-300 shrink-0"></i>
                            <span>asianwindowhue@gmail.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-sky-300 shrink-0"></i>
                            <span>asianwindowhue.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-building text-sky-300 shrink-0"></i>
                            <span>MST: 3301626607</span>
                        </li>
                    </ul>
                </div>

                <!-- Cột 2: Cửa nhôm Xingfa -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">
                        Cửa Nhôm Xingfa
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#san-pham" onclick="filterProducts('1-canh')" class="hover:text-white transition-colors">Cửa nhôm Xingfa 1 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('2-canh')" class="hover:text-white transition-colors">Cửa nhôm Xingfa 2 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('3-canh')" class="hover:text-white transition-colors">Cửa nhôm Xingfa 3 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('4-canh')" class="hover:text-white transition-colors">Cửa nhôm Xingfa 4 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('5-canh')" class="hover:text-white transition-colors">Cửa nhôm Xingfa 5 cánh</a></li>
                        <li><a href="#san-pham" onclick="filterProducts('xep-truot')" class="hover:text-white transition-colors">Cửa đi xếp trượt & Cửa sổ mở hất</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục sản phẩm & dịch vụ -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">
                        Danh Mục Sản Phẩm
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition-colors">Cửa nhôm Xingfa chính hãng</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition-colors">Cửa nhựa lõi thép uPVC</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition-colors">Cửa kính cường lực</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition-colors">Cửa kính tự động</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition-colors">Cầu thang kính cường lực</a></li>
                        <li><a href="#danh-muc-san-pham" class="hover:text-white transition-colors">Kính ốp bếp & Phòng tắm kính</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối & Hỗ trợ -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">
                        Hỗ Trợ Khách Hàng
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300 mb-4">
                        <li><a href="#bao-gia" class="hover:text-white transition-colors">Nhận báo giá trọn gói</a></li>
                        <li><a href="#cong-trinh" class="hover:text-white transition-colors">Công trình đã thực hiện</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition-colors">Tin tức & Tư vấn kỹ thuật</a></li>
                        <li><span>Khảo sát & bảo hành tận nơi tại Huế</span></li>
                    </ul>
                    <div class="flex items-center gap-2.5">
                        <a href="https://www.facebook.com/cuanhuacuanhomhue" target="_blank" rel="noopener"
                            class="w-9 h-9 rounded-lg bg-[#1877F2] hover:opacity-90 flex items-center justify-center text-white" aria-label="Facebook">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="https://zalo.me/0932462277" target="_blank" rel="noopener"
                            class="w-9 h-9 rounded-lg bg-[#0068FF] hover:opacity-90 flex items-center justify-center text-white font-extrabold text-[11px]" aria-label="Zalo">
                            Zalo
                        </a>
                        <a href="tel:0932462277"
                            class="w-9 h-9 rounded-lg bg-brand-accent hover:opacity-90 flex items-center justify-center text-white" aria-label="Gọi điện">
                            <i class="fa-solid fa-phone"></i>
                        </a>
                    </div>
                </div>

            </div>

            <!-- Copyright -->
            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400">
                <p>Copyright © 2026 <strong>CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á</strong> (asianwindowhue.com).</p>
                <p>Thiết kế chuẩn giao diện Flatsome UXBuilder.</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (Tương thích Desktop & Mobile) ==================== -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0932462277" target="_blank" rel="noopener" aria-label="Chat Zalo 0932.462.277"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all">
            <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] sm:text-[11px] flex items-center justify-center shrink-0">
                Zalo
            </span>
            <span class="hidden sm:inline text-xs font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/cuanhuacuanhomhue" target="_blank" rel="noopener" aria-label="Fanpage Facebook"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all">
            <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-xs sm:text-sm"></i>
            </span>
            <span class="hidden sm:inline text-xs font-bold pr-1 whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline nổi bật -->
        <a href="tel:0932462277" aria-label="Gọi Hotline 0932.462.277"
            class="pulse-hotline group flex items-center gap-2 bg-brand-accent hover:bg-brand-accentDark text-white rounded-full shadow-xl p-2.5 sm:px-4 sm:py-2.5 transition-all">
            <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-brand-accent flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-xs sm:text-sm"></i>
            </span>
            <span class="hidden sm:inline text-xs font-extrabold pr-1 whitespace-nowrap">0932.462.277</span>
        </a>
    </div>

    <!-- ==================== MODAL GIỎ HÀNG (Tương tác thực tế) ==================== -->
    <div id="cartModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 p-3">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-md overflow-hidden flex flex-col max-h-[85vh]">
            <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
                <h3 class="font-bold text-sm uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ Hàng Dự Toán</h3>
                <button type="button" onclick="closeCartModal()" class="w-8 h-8 rounded-lg hover:bg-brand-dark flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="cartItemsContainer" class="p-4 overflow-y-auto flex-1 space-y-3 text-sm">
                <!-- Danh sách sản phẩm trong giỏ -->
            </div>
            <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
                <div class="flex items-center justify-between text-sm font-bold">
                    <span>Tạm tính (theo m²):</span>
                    <span id="cartTotalPrice" class="text-brand-accent text-base">0 ₫</span>
                </div>
                <div class="flex gap-2">
                    <button type="button" onclick="closeCartModal()"
                        class="flex-1 py-2.5 rounded-lg border border-slate-300 text-xs font-bold text-slate-700 hover:bg-slate-100">
                        Xem thêm
                    </button>
                    <a href="#bao-gia" onclick="proceedToQuoteFromCart()"
                        class="flex-1 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold text-center">
                        Gửi Yêu Cầu Báo Giá
                    </a>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT / DỰ ÁN ==================== -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 p-3">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-2xl overflow-hidden flex flex-col max-h-[88vh]">
            <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
                <h3 id="detailModalTitle" class="font-bold text-sm sm:text-base pr-2 truncate">Chi tiết</h3>
                <button type="button" onclick="closeDetailModal()" class="w-8 h-8 rounded-lg hover:bg-brand-dark flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="detailModalBody" class="p-4 sm:p-5 overflow-y-auto flex-1 text-sm text-slate-700">
                <!-- Nội dung động -->
            </div>
        </div>
    </div>

    <!-- Toast Thông báo thêm giỏ hàng (Không dùng alert) -->
    <div id="toastNotice" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-lg">
        Đã thêm vào giỏ hàng dự toán!
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /* -------------------------------------------------------------------------- */
        /* 1. HỖ TRỢ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH VỚI FALLBACK TỰ ĐỘNG                 */
        /* -------------------------------------------------------------------------- */
        function setupDriveImages() {
            const imgs = document.querySelectorAll('img.drive-img');
            imgs.forEach((img) => {
                if (img.dataset.boundError) return;
                img.dataset.boundError = 'true';
                img.addEventListener('error', function () {
                    const id = this.dataset.driveId;
                    const step = Number(this.dataset.fallbackStep || '0');
                    if (id && step === 0) {
                        this.dataset.fallbackStep = '1';
                        this.src = 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
                    } else if (step <= 1) {
                        this.dataset.fallbackStep = '2';
                        const label = encodeURIComponent(this.alt || 'Asianwindow Hue');
                        this.src = 'https://placehold.co/600x420/004A8F/FFFFFF?text=' + label;
                    }
                });
            });
        }

        /* -------------------------------------------------------------------------- */
        /* 2. DỮ LIỆU SẢN PHẨM (Đúng 6 ảnh Google Drive + giá + giảm giá %)           */
        /* -------------------------------------------------------------------------- */
        const productsData = [
            {
                id: 'sp-1',
                name: 'Cửa đi quay mở 1 cánh nhôm xingfa',
                category: '1-canh',
                tags: ['xingfa', '1-canh'],
                driveId: '1-0eBWGjPwzQ-C9c1Wjws9wt0gbsulkPm',
                oldPrice: 2350000,
                price: 1990000,
                discount: 15,
                specs: 'Nhôm Xingfa hệ 55 dày 2.0mm, kính cường lực 8mm, phụ kiện Kinlong chính hãng, gioăng EPDM kín khít.'
            },
            {
                id: 'sp-2',
                name: 'Cửa đi quay mở 2 cánh nhôm xingfa',
                category: '2-canh',
                tags: ['xingfa', '2-canh'],
                driveId: '1h2r2rbPrEL7dgLE-MiE5lBBuE8gFNehb',
                oldPrice: 2450000,
                price: 2100000,
                discount: 14,
                specs: 'Nhôm Xingfa tem đỏ Quảng Đông hệ 55 dày 2.0mm, khóa đa điểm Kinlong an toàn, chống thấm nước tuyệt đối.'
            },
            {
                id: 'sp-3',
                name: 'Cửa đi quay mở 3 cánh nhôm xingfa',
                category: '3-canh',
                tags: ['xingfa', '3-canh'],
                driveId: '17Qi2D8ntACnVrTeRPZ2V7rC0FmI8ecaR',
                oldPrice: 2500000,
                price: 2150000,
                discount: 14,
                specs: 'Thiết kế mở quay 3 cánh sang trọng cho mặt tiền nhà phố, sơn tĩnh điện bền màu nâu sần/ghi xám/đen/trắng sứ.'
            },
            {
                id: 'sp-4',
                name: 'Cửa đi quay mở 4 cánh nhôm xingfa',
                category: '4-canh',
                tags: ['xingfa', '4-canh', '5-canh'],
                driveId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
                oldPrice: 2600000,
                price: 2200000,
                discount: 15,
                specs: 'Mẫu cửa chính 4 cánh rộng mở đón nắng gió tối đa, chịu lực bão miền Trung, bảo hành thanh nhôm 5 năm.'
            },
            {
                id: 'sp-5',
                name: 'Cửa Nhôm Xingfa Cửa Đi Xếp Trượt',
                category: 'xep-truot',
                tags: ['xingfa', 'xep-truot', '5-canh'],
                driveId: '1lJpUJBpR_cJp8mIaZ4FnRTynQ_-paNwZ',
                oldPrice: 2750000,
                price: 2290000,
                discount: 17,
                specs: 'Nhôm Xingfa hệ 63 xếp gấp gọn (từ 3 đến 6 cánh), tối ưu 100% không gian mở cho biệt thự, quán cafe, khách sạn.'
            },
            {
                id: 'sp-6',
                name: 'Cửa sổ mở hất 2 cánh nhôm Xingfa',
                category: 'xep-truot',
                tags: ['xingfa', '2-canh', 'xep-truot'],
                driveId: '11fS_oEeJtnDICQZ77fJlYl6GhHf-GOhA',
                oldPrice: 2150000,
                price: 1850000,
                discount: 14,
                specs: 'Nhôm Xingfa hệ 55 dày 1.4mm, thanh chống gió định vị góc 45°, ngăn mưa hắt vào phòng hiệu quả tại Huế.'
            }
        ];

        /* -------------------------------------------------------------------------- */
        /* 3. DỮ LIỆU 6 DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG - MIỀN TRUNG                      */
        /* -------------------------------------------------------------------------- */
        const projectsData = [
            {
                title: 'DỰ ÁN RESORT MỸ SƠN 4 SAO “MY SON HERITAGE RESORT & SPA”',
                location: 'Quảng Nam - Đà Nẵng',
                driveId: '1MmAfsyp3s3YCaEMymrkk8TZbD38jCsAQ',
                desc: 'Thi công trọn gói hạng mục cửa nhôm Xingfa cao cấp, vách kính mặt dựng và phòng tắm kính cho khu nghỉ dưỡng tiêu chuẩn 4 sao.'
            },
            {
                title: 'THI CÔNG DỰ ÁN KHÁCH SẠN GODEN LINE',
                location: 'TP Đà Nẵng',
                driveId: '1YeuDLiSXUK_Epupq9QiGzM90_EGW3Kfy',
                desc: 'Cung cấp và lắp đặt hệ cửa đi ban công, cửa sổ nhôm kính cách âm chống ồn ven biển đạt chuẩn kỹ thuật cao.'
            },
            {
                title: 'DỰ ÁN KHÁCH SẠN RUBY LIGHT',
                location: 'TP Đà Nẵng',
                driveId: '1wH-JJ2rOYRmDGsNapl3bIBjfiG3Qm6zZ',
                desc: 'Thi công hệ thống cửa kính cường lực sảnh chính, vách ngăn kính và cửa nhôm Xingfa đồng bộ phụ kiện Kinlong.'
            },
            {
                title: 'THI CÔNG DỰ ÁN RAON ĐÀ NẴNG BEACH HOTEL',
                location: 'Biển Mỹ Khê, Đà Nẵng',
                driveId: '1za_IJpAm850uulT6IuhBsk1THb3LuPuc',
                desc: 'Lắp đặt hệ nhôm kính chịu gió biển, gioăng kép chống thấm nước mưa và kính an toàn cách nhiệt toàn bộ tầng phòng.'
            },
            {
                title: 'THI CÔNG DỰ ÁN KHÁCH SẠN JOLIA',
                location: 'TP Đà Nẵng',
                driveId: '1WRgx-EUIrn8IKFZdpmdv6Z2Xyb7L8_64',
                desc: 'Hoàn thiện cửa nhôm Xingfa, lan can kính cường lực và cabin phòng tắm kính sang trọng theo đúng tiến độ bàn giao.'
            },
            {
                title: 'THI CÔNG DỰ ÁN KHÁCH SẠN SOHO',
                location: 'TP Đà Nẵng',
                driveId: '1-C5bdt4K-PpLX_KqSN6QAR5ULo1WnNzt',
                desc: 'Hạng mục cửa nhôm kính nghệ thuật, cửa kính tự động sảnh lễ tân mang lại không gian tinh tế và hiện đại.'
            }
        ];

        /* -------------------------------------------------------------------------- */
        /* 4. DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ                                       */
        /* -------------------------------------------------------------------------- */
        const articlesData = [
            {
                id: 'bv-1',
                category: 'tu-van',
                categoryLabel: 'Tư vấn chọn cửa',
                title: 'Cửa nhôm Xingfa có phù hợp với khí hậu mưa nắng miền Trung - Huế không?',
                date: '20/11/2026',
                driveId: '1zRlHJBAneXS7EQ1jdT__hVRCTf2mzOiX',
                excerpt: 'Tìm hiểu khả năng chống thấm nước, chống oxy hóa và chịu bão của cửa nhôm Xingfa nhập khẩu tại Huế.',
                content: 'Khí hậu tại TP Huế nổi tiếng với mùa hè nắng gắt và mùa mưa kéo dài. Cửa nhôm Xingfa nhập khẩu chính hãng với cấu trúc khoang trống có gân gia cường, lớp sơn tĩnh điện cao cấp cùng hệ gioăng EPDM kín khít giúp ngăn nước tuyệt đối, không cong vênh mối mọt như cửa gỗ và giữ màu bền bỉ hàng chục năm.'
            },
            {
                id: 'bv-2',
                category: 'bao-gia',
                categoryLabel: 'Báo giá & Kỹ thuật',
                title: 'Báo giá cửa nhôm Xingfa & cửa kính cường lực tại Huế mới nhất',
                date: '15/11/2026',
                driveId: '1lxzMKWX3e_HJn7UELFZDOURuxh-NYZg-',
                excerpt: 'Tổng hợp đơn giá chi tiết theo từng hệ nhôm 55, hệ 63, hệ 93 kèm phụ kiện Kinlong chính hãng.',
                content: 'Đơn giá cửa nhôm Xingfa tại Asianwindow Huế dao động từ 1.850.000 ₫ đến 2.290.000 ₫/m² tùy kiểu mở (mở quay 1-4 cánh, xếp trượt, mở hất) và độ dày kính cường lực. Khách hàng được khảo sát đo đạc và lập dự toán chi tiết hoàn toàn miễn phí trước khi sản xuất.'
            },
            {
                id: 'bv-3',
                category: 'tu-van',
                categoryLabel: 'Tư vấn chọn cửa',
                title: 'So sánh cửa nhôm Xingfa và cửa nhựa lõi thép: Nên chọn loại nào?',
                date: '08/11/2026',
                driveId: '1jiHBW-2MoWUHjQUicSe-rO6NlmfNuZNA',
                excerpt: 'Đánh giá ưu nhược điểm về độ bền, khả năng cách âm và chi phí đầu tư cho nhà phố hiện đại.',
                content: 'Cửa nhôm Xingfa nổi trội về độ cứng vững, khung thanh mảnh sang trọng và đa dạng màu sắc (ghi xám, đen, nâu cà phê, vân gỗ). Trong khi đó cửa nhựa lõi thép uPVC có thế mạnh về cách âm, cách nhiệt tốt với chi phí tiết kiệm cho phòng ngủ và nhà vệ sinh.'
            },
            {
                id: 'bv-4',
                category: 'bao-duong',
                categoryLabel: 'Kinh nghiệm bảo dưỡng',
                title: 'Hướng dẫn vệ sinh và bảo dưỡng cửa nhôm kính luôn bền đẹp như mới',
                date: '02/11/2026',
                driveId: '1MhCILHQ5goD1cAPTt1hZsY_ajeOMs-qH',
                excerpt: 'Những lưu ý đơn giản giúp phụ kiện bản lề, ray trượt và mặt kính cường lực vận hành êm ái dài lâu.',
                content: 'Nên định kỳ 6 tháng vệ sinh bụi bẩn tại rãnh thoát nước, ray trượt cửa lùa và tra dầu chuyên dụng vào ổ khóa, bản lề 3D. Tránh sử dụng hóa chất tẩy rửa có tính axit mạnh lên bề mặt sơn tĩnh điện để giữ cửa luôn sáng bóng.'
            }
        ];

        /* -------------------------------------------------------------------------- */
        /* 5. ĐỊNH DẠNG TIỀN TỆ & RENDER SẢN PHẨM / DỰ ÁN / BÀI VIẾT                   */
        /* -------------------------------------------------------------------------- */
        function formatVND(amount) {
            return amount.toLocaleString('vi-VN') + ' ₫';
        }

        function renderProducts(list) {
            const grid = document.getElementById('productGrid');
            const emptyMsg = document.getElementById('noProductMsg');

            if (!list.length) {
                grid.innerHTML = '';
                emptyMsg.classList.remove('hidden');
                return;
            }
            emptyMsg.classList.add('hidden');

            grid.innerHTML = list.map((p) => `
                <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-all flex flex-col overflow-hidden">
                    <!-- Ảnh sản phẩm + Nhãn giảm giá % góc trên bên trái -->
                    <div class="relative aspect-[4/3] w-full bg-slate-100 overflow-hidden group">
                        <span class="absolute top-2 left-2 z-10 bg-brand-accent text-white text-[11px] sm:text-xs font-extrabold px-2 py-0.5 rounded-md shadow">
                            -${p.discount}%
                        </span>
                        <img
                            src="https://lh3.googleusercontent.com/d/${p.driveId}"
                            data-drive-id="${p.driveId}"
                            alt="${p.name}"
                            class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 cursor-pointer"
                            onclick="openProductModal('${p.id}')"
                        >
                        <button type="button" onclick="openProductModal('${p.id}')"
                            class="hidden sm:block absolute bottom-2 left-1/2 -translate-x-1/2 bg-brand-primary/90 hover:bg-brand-dark text-white text-[11px] font-semibold px-3 py-1 rounded-md opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap">
                            Xem nhanh
                        </button>
                    </div>

                    <!-- Nội dung thẻ sản phẩm (Tên hiển thị đầy đủ, không cắt chữ, không tràn viền trên 2 cột mobile) -->
                    <div class="p-2.5 sm:p-4 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <h3 onclick="openProductModal('${p.id}')"
                                class="text-[12.5px] sm:text-sm font-bold text-slate-800 hover:text-brand-primary cursor-pointer leading-snug break-words">
                                ${p.name}
                            </h3>
                        </div>

                        <div class="space-y-2 pt-1">
                            <!-- Giá cũ gạch ngang + Giá khuyến mãi -->
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                                <span class="text-[13px] sm:text-base font-extrabold text-brand-accent">
                                    ${formatVND(p.price)}
                                </span>
                                <span class="text-[11px] sm:text-xs text-slate-400 line-through">
                                    ${formatVND(p.oldPrice)}
                                </span>
                            </div>

                            <!-- Nút hành động -->
                            <div class="flex gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')"
                                    class="flex-1 bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs font-bold py-2 px-2 rounded-lg transition-colors flex items-center justify-center gap-1">
                                    <i class="fa-solid fa-cart-plus"></i>
                                    <span>Mua hàng</span>
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')" aria-label="Chi tiết sản phẩm"
                                    class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] sm:text-xs font-semibold px-2.5 py-2 rounded-lg transition-colors">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `).join('');

            setupDriveImages();
        }

        function renderProjects() {
            const grid = document.getElementById('projectGrid');
            grid.innerHTML = projectsData.map((proj, index) => `
                <article onclick="openProjectModal(${index})"
                    class="group bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md overflow-hidden cursor-pointer flex flex-col transition-all">
                    <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/${proj.driveId}"
                            data-drive-id="${proj.driveId}"
                            alt="${proj.title}"
                            class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3.5 sm:p-4 flex-1 flex flex-col justify-between gap-2">
                        <h3 class="text-xs sm:text-sm font-bold text-slate-800 group-hover:text-brand-primary leading-snug">
                            ${proj.title}
                        </h3>
                        <div class="flex items-center justify-between text-[11px] text-slate-500 pt-1 border-t border-slate-100">
                            <span><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>${proj.location}</span>
                            <span class="font-semibold text-brand-primary">Chi tiết →</span>
                        </div>
                    </div>
                </article>
            `).join('');
            setupDriveImages();
        }

        function renderArticles(cat = 'all') {
            const grid = document.getElementById('articlesGrid');
            const filtered = cat === 'all' ? articlesData : articlesData.filter((a) => a.category === cat);
            grid.innerHTML = filtered.map((art) => `
                <article onclick="openArticleModal('${art.id}')"
                    class="group bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md overflow-hidden cursor-pointer flex flex-col transition-all">
                    <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/${art.driveId}"
                            data-drive-id="${art.driveId}"
                            alt="${art.title}"
                            class="drive-img w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between text-[11px] text-slate-500">
                                <span class="font-semibold text-brand-primary">${art.categoryLabel}</span>
                                <span>${art.date}</span>
                            </div>
                            <h3 class="text-xs sm:text-sm font-bold text-slate-800 group-hover:text-brand-primary leading-snug">
                                ${art.title}
                            </h3>
                            <p class="text-xs text-slate-600 leading-relaxed">
                                ${art.excerpt}
                            </p>
                        </div>
                        <span class="text-xs font-bold text-brand-primary pt-1">Đọc tiếp →</span>
                    </div>
                </article>
            `).join('');
            setupDriveImages();
        }

        /* -------------------------------------------------------------------------- */
        /* 6. LỌC SẢN PHẨM, TÌM KIẾM VÀ LỌC BÀI VIẾT                                  */
        /* -------------------------------------------------------------------------- */
        function filterProducts(filterKey) {
            document.querySelectorAll('#productFilterTabs .filter-tab').forEach((btn) => {
                const isMatch = btn.dataset.filter === filterKey;
                btn.classList.toggle('bg-brand-primary', isMatch);
                btn.classList.toggle('text-white', isMatch);
                btn.classList.toggle('bg-slate-100', !isMatch);
                btn.classList.toggle('text-slate-700', !isMatch);
            });

            if (filterKey === 'all' || filterKey === 'xingfa') {
                renderProducts(productsData);
            } else {
                const filtered = productsData.filter((p) => p.tags.includes(filterKey));
                renderProducts(filtered.length ? filtered : productsData);
            }
        }

        function filterArticles(cat) {
            document.querySelectorAll('#articleCategoryTabs .article-tab').forEach((btn) => {
                const isMatch = btn.dataset.cat === cat;
                btn.classList.toggle('bg-brand-primary', isMatch);
                btn.classList.toggle('text-white', isMatch);
                btn.classList.toggle('bg-slate-100', !isMatch);
                btn.classList.toggle('text-slate-700', !isMatch);
            });
            renderArticles(cat);
        }

        function resetSearchAndFilter() {
            document.getElementById('headerSearchInput').value = '';
            filterProducts('all');
        }

        document.getElementById('headerSearchForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const keyword = document.getElementById('headerSearchInput').value.trim().toLowerCase();
            const filtered = productsData.filter((p) =>
                p.name.toLowerCase().includes(keyword) || p.specs.toLowerCase().includes(keyword)
            );
            renderProducts(filtered);
            document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
        });

        /* -------------------------------------------------------------------------- */
        /* 7. SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT CẢM ỨNG MOBILE                   */
        /* -------------------------------------------------------------------------- */
        let currentSlide = 0;
        const totalSlides = 2;
        let autoSlideTimer = null;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroSliderTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;

            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.add('w-6', 'bg-white');
                    dot.classList.remove('w-2.5', 'bg-white/50');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2.5', 'bg-white/50');
                }
            });
        }

        function startAutoSlide() {
            clearInterval(autoSlideTimer);
            autoSlideTimer = setInterval(() => goToSlide(currentSlide + 1), 5000);
        }

        document.getElementById('prevSlideBtn').addEventListener('click', () => {
            goToSlide(currentSlide - 1);
            startAutoSlide();
        });
        document.getElementById('nextSlideBtn').addEventListener('click', () => {
            goToSlide(currentSlide + 1);
            startAutoSlide();
        });
        document.querySelectorAll('.slider-dot').forEach((dot) => {
            dot.addEventListener('click', () => {
                goToSlide(Number(dot.dataset.slide));
                startAutoSlide();
            });
        });

        // Vuốt trái/phải trên điện thoại
        let touchStartX = 0;
        const heroSlider = document.getElementById('heroSlider');
        heroSlider.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSlider.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                startAutoSlide();
            }
        }, { passive: true });

        /* -------------------------------------------------------------------------- */
        /* 8. GIỎ HÀNG DỰ TOÁN TƯƠNG TÁC                                               */
        /* -------------------------------------------------------------------------- */
        let cart = [];

        function showToast(message) {
            const toast = document.getElementById('toastNotice');
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(toast.hideTimer);
            toast.hideTimer = setTimeout(() => toast.classList.add('hidden'), 2400);
        }

        function addToCart(productId) {
            const product = productsData.find((p) => p.id === productId);
            if (!product) return;
            const existing = cart.find((item) => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast('Đã thêm "' + product.name + '" vào giỏ hàng!');
        }

        function updateCartQty(productId, delta) {
            const item = cart.find((c) => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter((c) => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((sum, item) => sum + item.qty, 0);
            const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
            document.getElementById('cartCountBadge').textContent = count;
            document.getElementById('cartTotalPrice').textContent = formatVND(total);

            const container = document.getElementById('cartItemsContainer');
            if (!cart.length) {
                container.innerHTML = '<p class="text-center text-slate-500 py-8 text-xs sm:text-sm">Chưa có sản phẩm nào trong giỏ hàng dự toán.</p>';
                return;
            }

            container.innerHTML = cart.map((item) => `
                <div class="flex items-center gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="https://lh3.googleusercontent.com/d/${item.driveId}" data-drive-id="${item.driveId}" alt="${item.name}"
                        class="drive-img w-14 h-14 rounded-lg object-cover bg-slate-100 shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-slate-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-extrabold text-brand-accent mt-0.5">${formatVND(item.price)} / m²</p>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 font-bold text-xs">-</button>
                        <span class="text-xs font-bold w-5 text-center">${item.qty}</span>
                        <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 font-bold text-xs">+</button>
                    </div>
                </div>
            `).join('');
            setupDriveImages();
        }

        function openCartModal() {
            updateCartUI();
            const modal = document.getElementById('cartModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }
        function closeCartModal() {
            const modal = document.getElementById('cartModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }
        document.getElementById('openCartBtn').addEventListener('click', openCartModal);

        function proceedToQuoteFromCart() {
            closeCartModal();
            if (cart.length) {
                const summary = cart.map((i) => `${i.name} (SL: ${i.qty})`).join(', ');
                document.getElementById('qNote').value = 'Cần báo giá: ' + summary;
            }
        }

        /* -------------------------------------------------------------------------- */
        /* 9. MODAL CHI TIẾT SẢN PHẨM, DỰ ÁN & BÀI VIẾT                               */
        /* -------------------------------------------------------------------------- */
        function openDetailModal(title, htmlContent) {
            document.getElementById('detailModalTitle').textContent = title;
            document.getElementById('detailModalBody').innerHTML = htmlContent;
            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            setupDriveImages();
        }
        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(productId) {
            const p = productsData.find((item) => item.id === productId);
            if (!p) return;
            openDetailModal(p.name, `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
                        <span class="absolute top-2 left-2 bg-brand-accent text-white text-xs font-extrabold px-2.5 py-0.5 rounded-md">-${p.discount}%</span>
                        <img src="https://lh3.googleusercontent.com/d/${p.driveId}" data-drive-id="${p.driveId}" alt="${p.name}" class="drive-img w-full aspect-[4/3] object-cover">
                    </div>
                    <div class="space-y-3">
                        <h4 class="text-base font-extrabold text-brand-primary leading-snug">${p.name}</h4>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-xl font-extrabold text-brand-accent">${formatVND(p.price)}</span>
                            <span class="text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-xs text-slate-500">/ m²</span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${p.specs}</p>
                        <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
                            <li>• Màu nhôm: Nâu sần, Ghi xám, Đen, Trắng sứ, Vân gỗ</li>
                            <li>• Khảo sát, tư vấn & vận chuyển tận công trình tại Huế</li>
                            <li>• Bảo hành chính hãng thanh nhôm và phụ kiện</li>
                        </ul>
                        <div class="flex gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                                class="flex-1 bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold py-2.5 rounded-lg">
                                Thêm Vào Giỏ
                            </button>
                            <a href="tel:0932462277"
                                class="flex-1 bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold py-2.5 rounded-lg text-center">
                                Gọi 0932.462.277
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(index) {
            const proj = projectsData[index];
            if (!proj) return;
            openDetailModal(proj.title, `
                <div class="space-y-4">
                    <img src="https://lh3.googleusercontent.com/d/${proj.driveId}" data-drive-id="${proj.driveId}" alt="${proj.title}" class="drive-img w-full max-h-[360px] object-cover rounded-xl border border-slate-200">
                    <div class="space-y-2">
                        <p class="text-xs font-bold text-brand-primary uppercase"><i class="fa-solid fa-location-dot mr-1"></i>${proj.location}</p>
                        <h4 class="text-base font-extrabold text-slate-800">${proj.title}</h4>
                        <p class="text-sm text-slate-600 leading-relaxed">${proj.desc}</p>
                        <div class="pt-2">
                            <a href="#bao-gia" onclick="closeDetailModal()" class="inline-block bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold px-5 py-2.5 rounded-lg">
                                Yêu Cầu Báo Giá Công Trình Tương Tự
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openArticleModal(articleId) {
            const art = articlesData.find((a) => a.id === articleId);
            if (!art) return;
            openDetailModal(art.categoryLabel, `
                <div class="space-y-4">
                    <img src="https://lh3.googleusercontent.com/d/${art.driveId}" data-drive-id="${art.driveId}" alt="${art.title}" class="drive-img w-full max-h-[300px] object-cover rounded-xl border border-slate-200">
                    <div class="text-xs text-slate-500">Đăng ngày: ${art.date} • Asianwindow Huế</div>
                    <h4 class="text-base sm:text-lg font-extrabold text-brand-primary leading-snug">${art.title}</h4>
                    <p class="text-sm text-slate-700 leading-relaxed">${art.content}</p>
                    <div class="p-3 rounded-lg bg-brand-light text-xs text-slate-700">
                        Cần tư vấn trực tiếp tại TP Huế? Liên hệ <strong>CÔNG TY TNHH MTV SẢN XUẤT THƯƠNG MẠI CỬA SỔ CHÂU Á</strong> qua Hotline <a href="tel:0932462277" class="font-bold text-brand-accent">0932.462.277</a>.
                    </div>
                </div>
            `);
        }

        /* -------------------------------------------------------------------------- */
        /* 10. FORM YÊU CẦU BÁO GIÁ & MENU MOBILE                                      */
        /* -------------------------------------------------------------------------- */
        function selectQuoteProduct(productName) {
            const select = document.getElementById('qProduct');
            for (let i = 0; i < select.options.length; i++) {
                if (select.options[i].value.toLowerCase().includes(productName.toLowerCase())) {
                    select.selectedIndex = i;
                    break;
                }
            }
        }

        document.getElementById('quoteRequestForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const successBox = document.getElementById('quoteSuccessBox');
            successBox.classList.remove('hidden');
            this.reset();
            setTimeout(() => successBox.classList.add('hidden'), 8000);
        });

        // Điều khiển Menu Mobile
        const mobileDrawer = document.getElementById('mobileDrawer');
        const mobileOverlay = document.getElementById('mobileDrawerOverlay');

        function openMobileMenu() {
            mobileDrawer.classList.remove('-translate-x-full');
            mobileOverlay.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }
        function closeMobileMenu() {
            mobileDrawer.classList.add('-translate-x-full');
            mobileOverlay.classList.add('hidden');
            document.body.style.overflow = '';
        }

        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
        mobileOverlay.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach((link) => {
            link.addEventListener('click', closeMobileMenu);
        });

        function toggleMobileSubmenu(id, btn) {
            const el = document.getElementById(id);
            const icon = btn.querySelector('i');
            el.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        // Đóng modal khi bấm nền mờ ngoài hộp thoại
        document.getElementById('cartModal').addEventListener('click', function (e) {
            if (e.target === this) closeCartModal();
        });
        document.getElementById('detailModal').addEventListener('click', function (e) {
            if (e.target === this) closeDetailModal();
        });

        /* -------------------------------------------------------------------------- */
        /* 11. KHỞI CHẠY KHI TẢI TRANG                                                 */
        /* -------------------------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', function () {
            renderProducts(productsData);
            renderProjects();
            renderArticles('all');
            setupDriveImages();
            startAutoSlide();
        });
    </script>
</body>
</html>
