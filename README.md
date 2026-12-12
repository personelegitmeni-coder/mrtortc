<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Murat ORTAÇ İtfaiye Portal-A</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --sidebar-bg: #111827;
            --sidebar-accent: #1f2937;
            --fire-red: #dc2626;
            --fire-red-dark: #991b1b;
            --fire-amber: #f59e0b;
            --bg-main: #f1f5f9;
            --topbar-bg: #ffffff;
            --text-dark: #0f172a;
            --text-muted: #64748b;
            --border-light: #e2e8f0;
            --sidebar-width: 260px;
            --sidebar-collapsed-width: 74px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }

        html, body {
            background-color: var(--bg-main);
            color: var(--text-dark);
            height: 100vh;
            width: 100vw;
            overflow: hidden;
        }

        .app-shell {
            display: flex;
            flex-direction: row;
            width: 100%;
            height: 100vh;
            overflow: hidden;
        }

        /* PORTAL GİRİŞ KİLİDİ EKRANI */
        #portal-lock-screen {
            position: fixed;
            inset: 0;
            background: radial-gradient(circle at top right, #7f1d1d 0%, #111827 65%);
            z-index: 9999;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .lock-box {
            background: #ffffff;
            border-top: 6px solid var(--fire-red);
            border-radius: 20px;
            padding: 36px 30px;
            width: 100%;
            max-width: 400px;
            text-align: center;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
        }

        .lock-icon {
            width: 68px;
            height: 68px;
            background: #fef2f2;
            color: var(--fire-red);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            margin: 0 auto 18px;
            border: 2px solid #fecaca;
        }

        /* SOL MENÜ */
        .sidebar {
            width: var(--sidebar-width);
            min-width: var(--sidebar-width);
            background-color: var(--sidebar-bg);
            color: #fff;
            display: flex;
            flex-direction: column;
            height: 100vh;
            transition: width 0.25s ease, min-width 0.25s ease, transform 0.3s ease;
            z-index: 1000;
            box-shadow: 4px 0 20px rgba(0, 0, 0, 0.15);
        }

        .sidebar.collapsed {
            width: var(--sidebar-collapsed-width);
            min-width: var(--sidebar-collapsed-width);
        }

        .sidebar.collapsed .brand-title,
        .sidebar.collapsed .nav-item span,
        .sidebar.collapsed .btn-text {
            display: none;
        }

        .sidebar.collapsed .brand-header {
            justify-content: center;
            padding: 18px 10px;
        }

        .sidebar.collapsed .nav-item {
            justify-content: center;
            padding: 14px 0;
        }

        .sidebar.collapsed .call-btn,
        .sidebar.collapsed .admin-btn {
            padding: 12px 0;
        }

        .brand-header {
            padding: 18px;
            background: linear-gradient(135deg, #b91c1c 0%, #7f1d1d 100%);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .brand-logo {
            width: 42px;
            height: 42px;
            background: #ffffff;
            color: var(--fire-red);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
        }

        .brand-title h1 {
            font-size: 15px;
            font-weight: 800;
            color: #ffffff;
            line-height: 1.2;
            white-space: nowrap;
        }

        .brand-title span {
            font-size: 11px;
            color: #fde047;
            font-weight: 700;
            letter-spacing: 0.8px;
            text-transform: uppercase;
            display: block;
            margin-top: 2px;
        }

        .nav-menu {
            flex: 1;
            overflow-y: auto;
            padding: 14px 10px;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .nav-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 14px;
            border-radius: 12px;
            color: #d1d5db;
            font-weight: 600;
            font-size: 13.5px;
            cursor: pointer;
            transition: all 0.2s ease;
            border: none;
            background: transparent;
            width: 100%;
            text-align: left;
            white-space: nowrap;
        }

        .nav-item i {
            width: 22px;
            text-align: center;
            font-size: 16px;
            color: var(--fire-amber);
            flex-shrink: 0;
        }

        .nav-item:hover {
            background-color: var(--sidebar-accent);
            color: #ffffff;
        }

        .nav-item.active {
            background: linear-gradient(90deg, var(--fire-red) 0%, #b91c1c 100%);
            color: #ffffff;
            box-shadow: 0 4px 14px rgba(220, 38, 38, 0.4);
        }

        .nav-item.active i {
            color: #ffffff;
        }

        .sidebar-footer {
            padding: 12px 10px;
            border-top: 1px solid #1f2937;
            display: flex;
            flex-direction: column;
            gap: 8px;
            background: #0b0f19;
        }

        .call-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
            color: white;
            text-decoration: none;
            padding: 11px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 13.5px;
        }

        .admin-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background-color: #1f2937;
            color: #fbbf24;
            border: 1px solid #374151;
            padding: 10px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 13px;
            cursor: pointer;
        }

        .admin-btn:hover, .admin-btn.active {
            background-color: #fbbf24;
            color: #111827;
        }

        /* ANA İÇERİK ALANI */
        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            height: 100vh;
            min-width: 0;
            background-color: var(--bg-main);
            position: relative;
        }

        .top-bar {
            height: 54px;
            min-height: 54px;
            background-color: var(--topbar-bg);
            border-bottom: 1px solid var(--border-light);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 16px;
            gap: 10px;
        }

        .top-left {
            display: flex;
            align-items: center;
            gap: 12px;
            min-width: 0;
        }

        .toggle-btn {
            background: #f1f5f9;
            color: var(--text-dark);
            border: 1px solid #cbd5e1;
            width: 36px;
            height: 36px;
            border-radius: 9px;
            font-size: 15px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .active-tab-badge {
            display: flex;
            align-items: center;
            gap: 8px;
            background: #fef2f2;
            border: 1px solid #fecaca;
            padding: 6px 14px;
            border-radius: 99px;
        }

        .pulse-dot {
            width: 9px;
            height: 9px;
            background-color: var(--fire-red);
            border-radius: 50%;
            flex-shrink: 0;
        }

        #current-page-title {
            font-size: 14px;
            font-weight: 800;
            color: var(--fire-red-dark);
            white-space: nowrap;
        }

        .top-actions {
            display: flex;
            gap: 8px;
            flex-shrink: 0;
        }

        .action-btn {
            background: #ffffff;
            color: var(--text-dark);
            border: 1px solid #cbd5e1;
            padding: 7px 12px;
            border-radius: 8px;
            font-size: 12.5px;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            text-decoration: none;
            white-space: nowrap;
        }

        .action-btn.primary-action {
            background: var(--fire-red);
            color: #ffffff;
            border-color: var(--fire-red);
        }

        /* IFRAME ALANI */
        .content-viewer {
            flex: 1;
            position: relative;
            width: 100%;
            height: calc(100vh - 54px);
            background: #ffffff;
            overflow: hidden;
        }

        iframe {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            border: none;
            display: block;
            background: #ffffff;
        }

        body.fullscreen-mode .sidebar,
        body.fullscreen-mode .top-bar {
            display: none !important;
        }

        body.fullscreen-mode .content-viewer {
            height: 100vh;
            width: 100vw;
        }

        #exit-fullscreen-btn {
            display: none;
            position: fixed;
            bottom: 18px;
            right: 18px;
            z-index: 2000;
            background: var(--sidebar-bg);
            color: #fff;
            border: 2px solid var(--fire-amber);
            padding: 10px 16px;
            border-radius: 99px;
            font-size: 13px;
            font-weight: 700;
            cursor: pointer;
            align-items: center;
            gap: 8px;
        }

        body.fullscreen-mode #exit-fullscreen-btn {
            display: flex;
        }

        /* ADMIN PANELİ */
        #admin-view {
            display: none;
            position: absolute;
            inset: 0;
            background-color: var(--bg-main);
            overflow-y: auto;
            padding: 28px 20px;
            z-index: 20;
        }

        .admin-container {
            max-width: 820px;
            margin: 0 auto;
        }

        .admin-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 4px solid var(--fire-red);
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 20px;
        }

        .admin-card h2 {
            font-size: 17px;
            color: var(--text-dark);
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid var(--border-light);
            padding-bottom: 12px;
        }

        .form-group {
            margin-bottom: 15px;
            text-align: left;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 700;
            color: #334155;
            margin-bottom: 6px;
        }

        .form-control {
            width: 100%;
            padding: 12px 14px;
            background: #f8fafc;
            border: 1px solid #cbd5e1;
            border-radius: 10px;
            color: var(--text-dark);
            font-size: 14px;
        }

        .btn-primary {
            background: var(--fire-red);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            width: 100%;
        }

        .switch-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #f8fafc;
            padding: 16px;
            border-radius: 12px;
            border: 1px solid var(--border-light);
            margin-bottom: 16px;
        }

        .switch {
            position: relative;
            display: inline-block;
            width: 52px;
            height: 28px;
        }

        .switch input { opacity: 0; width: 0; height: 0; }

        .slider {
            position: absolute;
            cursor: pointer;
            inset: 0;
            background-color: #cbd5e1;
            transition: .3s;
            border-radius: 34px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 20px;
            width: 20px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .3s;
            border-radius: 50%;
        }

        input:checked + .slider { background-color: #16a34a; }
        input:checked + .slider:before { transform: translateX(24px); }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 12px;
        }

        .info-box {
            background: #f8fafc;
            padding: 14px;
            border-radius: 10px;
            border: 1px solid var(--border-light);
            border-left: 4px solid var(--fire-red);
        }

        .info-box small {
            color: var(--text-muted);
            font-size: 11.5px;
            display: block;
            margin-bottom: 2px;
        }

        .overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.6);
            z-index: 999;
        }

        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                left: 0;
                top: 0;
                bottom: 0;
                width: var(--sidebar-width) !important;
                min-width: var(--sidebar-width) !important;
                transform: translateX(-100%);
            }
            .sidebar.open {
                transform: translateX(0);
            }
            .sidebar.collapsed .brand-title,
            .sidebar.collapsed .nav-item span,
            .sidebar.collapsed .btn-text {
                display: inline-block;
            }
            .overlay.open {
                display: block;
            }
            .action-btn span {
                display: none;
            }
        }
    </style>
</head>
<body>

    <div id="portal-lock-screen">
        <div class="lock-box">
            <div class="lock-icon">
                <i class="fa-solid fa-fire-extinguisher"></i>
            </div>
            <h2 style="font-size: 20px; font-weight: 800; color: #0f172a; margin-bottom: 6px;">Murat ORTAÇ İtfaiye Portal-A</h2>
            <p style="font-size: 13px; color: #64748b; margin-bottom: 20px;">Bu portal şifre korumalıdır. Devam etmek için giriş şifresini giriniz.</p>
            <div class="form-group">
                <input type="password" id="portal-pass-input" class="form-control" placeholder="Portal Giriş Şifresi..." onkeypress="if(event.key==='Enter') checkPortalPassword()">
            </div>
            <button class="btn-primary" onclick="checkPortalPassword()">
                <i class="fa-solid fa-unlock-keyhole"></i> SİSTEME GİRİŞ YAP
            </button>
            <p id="portal-lock-error" style="color: #dc2626; font-size: 13px; font-weight: 600; margin-top: 12px; display: none;">Hatalı şifre girdiniz!</p>
        </div>
    </div>

    <button id="exit-fullscreen-btn" onclick="toggleFullscreenMode()">
        <i class="fa-solid fa-compress"></i> Menüyü Göster
    </button>

    <div class="overlay" id="sidebar-overlay" onclick="handleMenuToggle()"></div>

    <div class="app-shell">
        <aside class="sidebar" id="sidebar">
            <div class="brand-header">
                <div class="brand-logo">
                    <i class="fa-solid fa-fire-flame-curved"></i>
                </div>
                <div class="brand-title">
                    <h1>Murat ORTAÇ</h1>
                    <span>İtfaiye Portal-A</span>
                </div>
            </div>

            <nav class="nav-menu" id="nav-menu"></nav>

            <div class="sidebar-footer">
                <a href="tel:05323943946" class="call-btn" title="Murat Amiri Ara">
                    <i class="fa-solid fa-phone-volume"></i> <span class="btn-text">Murat Amiri Ara</span>
                </a>
                <button class="admin-btn" id="admin-nav-btn" onclick="openAdminSection()" title="Admin Paneli">
                    <i class="fa-solid fa-shield-halved"></i> <span class="btn-text">ADMIN PANELİ</span>
                </button>
            </div>
        </aside>

        <main class="main-content">
            <header class="top-bar">
                <div class="top-left">
                    <button class="toggle-btn" onclick="handleMenuToggle()" title="Sol Menüyü Daralt / Aç">
                        <i class="fa-solid fa-bars-staggered"></i>
                    </button>
                    <div class="active-tab-badge">
                        <span class="pulse-dot"></span>
                        <span id="current-page-title">FİRMALAR</span>
                    </div>
                </div>
                <div class="top-actions" id="iframe-controls">
                    <button class="action-btn" onclick="reloadIframe()" title="Sayfayı Yenile">
                        <i class="fa-solid fa-rotate-right"></i> <span>Yenile</span>
                    </button>
                    <button class="action-btn primary-action" onclick="toggleFullscreenMode()" title="Formu Tüm Ekrana Yay">
                        <i class="fa-solid fa-expand"></i> <span>Geniş Ekran</span>
                    </button>
                    <a href="#" id="external-link-btn" target="_blank" rel="noopener noreferrer" class="action-btn" title="Ayrı Sekmede Aç">
                        <i class="fa-solid fa-up-right-from-square"></i> <span>Yeni Sekme</span>
                    </a>
                </div>
            </header>

            <div class="content-viewer">
                <iframe id="content-frame" src="" allowfullscreen loading="eager"></iframe>

                <div id="admin-view">
                    <div class="admin-container">
                        <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 30px auto;">
                            <h2><i class="fa-solid fa-user-shield"></i> Yönetici Girişi</h2>
                            <div class="form-group">
                                <label>Admin Kullanıcı Adı (TC)</label>
                                <input type="text" id="admin-user" class="form-control" placeholder="Kullanıcı adınız...">
                            </div>
                            <div class="form-group">
                                <label>Admin Şifresi</label>
                                <input type="password" id="admin-pass" class="form-control" placeholder="Şifreniz..." onkeypress="if(event.key==='Enter') loginAdmin()">
                            </div>
                            <button class="btn-primary" onclick="loginAdmin()">
                                <i class="fa-solid fa-right-to-bracket"></i> PANELİ AÇ
                            </button>
                            <p id="admin-login-error" style="color: #dc2626; font-size: 13px; font-weight: 600; margin-top: 10px; display: none;">Kullanıcı adı veya şifre hatalı!</p>
                        </div>

                        <div id="admin-dashboard" style="display: none;">
                            <div class="admin-card">
                                <div style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-light); padding-bottom: 12px; margin-bottom: 16px;">
                                    <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri</h2>
                                    <button onclick="logoutAdmin()" style="background: #111827; color: #fff; border: none; padding: 7px 14px; border-radius: 8px; cursor: pointer; font-size: 12px; font-weight: 600;">
                                        <i class="fa-solid fa-power-off"></i> Çıkış Yap
                                    </button>
                                </div>
                                <div class="info-grid">
                                    <div class="info-box">
                                        <small>Yönetici Adı / Ünvan</small>
                                        <strong>Murat ORTAÇ - Vardiya Amiri</strong>
                                    </div>
                                    <div class="info-box">
                                        <small>Admin Kullanıcı Kodu</small>
                                        <strong>12544424006</strong>
                                    </div>
                                    <div class="info-box">
                                        <small>İletişim Telefonu</small>
                                        <strong>0532 394 39 46</strong>
                                    </div>
                                    <div class="info-box">
                                        <small>E-Posta Adresi</small>
                                        <strong>personelegitmeni@gmail.com</strong>
                                    </div>
                                </div>
                            </div>

                            <div class="admin-card">
                                <h2><i class="fa-solid fa-lock"></i> Portal Şifre Koruma Ayarları</h2>
                                <p style="font-size: 13px; color: #64748b; margin-bottom: 16px;">
                                    Siteye giriş şifresini aktif ettiğinizde, portalı açan personelden şifre istenir. Kapatırsanız herkes doğrudan erişebilir.
                                </p>

                                <div class="switch-row">
                                    <div>
                                        <strong style="display: block; font-size: 14.5px; color: #0f172a;">Site Giriş Şifresi Koruması</strong>
                                        <span id="lock-status-text" style="font-size: 12.5px; color: #64748b;">Şu an: Kapalı (Herkese Açık)</span>
                                    </div>
                                    <label class="switch">
                                        <input type="checkbox" id="site-lock-toggle" onchange="toggleSiteLock()">
                                        <span class="slider"></span>
                                    </label>
                                </div>

                                <div class="form-group">
                                    <label>Portal Giriş Şifresi (Personel Girişi İçin)</label>
                                    <div style="display: flex; gap: 10px;">
                                        <input type="text" id="site-password-setting" class="form-control" placeholder="Örn: 394397">
                                        <button class="btn-primary" style="width: auto; white-space: nowrap;" onclick="saveSitePassword()">
                                            <i class="fa-solid fa-floppy-disk"></i> Şifreyi Kaydet
                                        </button>
                                    </div>
                                </div>
                                <p id="settings-saved-msg" style="color: #16a34a; font-size: 13px; font-weight: 600; display: none; margin-top: 8px;">
                                    <i class="fa-solid fa-circle-check"></i> Ayarlar başarıyla kaydedildi!
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <script>
        const ADMIN_USER = "12544424006";
        const ADMIN_PASS = "394397";

        const menuItems = [
            { title: "FİRMALAR", url: "https://personelegitmeni-coder.github.io/firmalar/", icon: "fa-building" },
            { title: "GÜNLÜK LOG", url: "https://personelegitmeni-coder.github.io/log/", icon: "fa-clipboard-list" },
            { title: "HİDRANT", url: "https://personelegitmeni-coder.github.io/hidrant/", icon: "fa-faucet-drip" },
            { title: "YSC", url: "https://personelegitmeni-coder.github.io/ysc/", icon: "fa-fire-extinguisher" },
            { title: "EĞİTİMLER", url: "https://personelegitmeni-coder.github.io/egitimpersonel/", icon: "fa-graduation-cap" },
            { title: "SUNUMLAR", url: "https://personelegitmeni-coder.github.io/sunumlar/", icon: "fa-person-chalkboard" },
            { title: "ARAÇ ARIZALARI", url: "https://personelegitmeni-coder.github.io/aracarizalari/", icon: "fa-truck-medical" }
        ];

        window.onload = function() {
            renderMenu();
            initSiteLock();
            loadTab(0);
        };

        function renderMenu() {
            const navMenu = document.getElementById("nav-menu");
            navMenu.innerHTML = "";

            menuItems.forEach((item, index) => {
                const btn = document.createElement("button");
                btn.type = "button";
                btn.className = "nav-item";
                btn.id = "nav-btn-" + index;
                btn.title = item.title;
                btn.innerHTML = `<i class="fa-solid ${item.icon}"></i> <span>${item.title}</span>`;
                btn.onclick = () => {
                    loadTab(index);
                    if (window.innerWidth <= 768) {
                        document.getElementById("sidebar").classList.remove("open");
                        document.getElementById("sidebar-overlay").classList.remove("open");
                    }
                };
                navMenu.appendChild(btn);
            });
        }

        function loadTab(index) {
            const selected = menuItems[index];
            document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));
            document.getElementById("admin-nav-btn").classList.remove("active");
            document.getElementById("nav-btn-" + index).classList.add("active");

            document.getElementById("admin-view").style.display = "none";
            document.getElementById("iframe-controls").style.display = "flex";

            document.getElementById("current-page-title").innerText = selected.title;
            document.getElementById("external-link-btn").href = selected.url;

            const frame = document.getElementById("content-frame");
            frame.removeAttribute("srcdoc");
            frame.src = selected.url;
        }

        function reloadIframe() {
            const iframe = document.getElementById("content-frame");
            iframe.src = iframe.src;
        }

        function handleMenuToggle() {
            const sidebar = document.getElementById("sidebar");
            const overlay = document.getElementById("sidebar-overlay");

            if (window.innerWidth <= 768) {
                sidebar.classList.toggle("open");
                overlay.classList.toggle("open");
            } else {
                sidebar.classList.toggle("collapsed");
            }
        }

        function toggleFullscreenMode() {
            document.body.classList.toggle("fullscreen-mode");
        }

        function openAdminSection() {
            document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));
            document.getElementById("admin-nav-btn").classList.add("active");

            document.getElementById("current-page-title").innerText = "ADMIN YÖNETİM PANELİ";
            document.getElementById("iframe-controls").style.display = "none";
            document.getElementById("admin-view").style.display = "block";

            if (window.innerWidth <= 768) {
                document.getElementById("sidebar").classList.remove("open");
                document.getElementById("sidebar-overlay").classList.remove("open");
            }
        }

        function loginAdmin() {
            const user = document.getElementById("admin-user").value.trim();
            const pass = document.getElementById("admin-pass").value.trim();
            const errorMsg = document.getElementById("admin-login-error");

            if (user === ADMIN_USER && pass === ADMIN_PASS) {
                errorMsg.style.display = "none";
                document.getElementById("admin-login-box").style.display = "none";
                document.getElementById("admin-dashboard").style.display = "block";
                loadAdminSettingsUI();
            } else {
                errorMsg.style.display = "block";
            }
        }

        function logoutAdmin() {
            document.getElementById("admin-user").value = "";
            document.getElementById("admin-pass").value = "";
            document.getElementById("admin-dashboard").style.display = "none";
            document.getElementById("admin-login-box").style.display = "block";
        }

        function initSiteLock() {
            const isLocked = localStorage.getItem("portal_lock_enabled") === "true";
            const isUnlockedSession = sessionStorage.getItem("portal_unlocked") === "true";

            if (!localStorage.getItem("portal_access_password")) {
                localStorage.setItem("portal_access_password", "394397");
            }

            if (isLocked && !isUnlockedSession) {
                document.getElementById("portal-lock-screen").style.display = "flex";
            } else {
                document.getElementById("portal-lock-screen").style.display = "none";
            }
        }

        function checkPortalPassword() {
            const entered = document.getElementById("portal-pass-input").value.trim();
            const correctPass = localStorage.getItem("portal_access_password") || "394397";

            if (entered === correctPass) {
                sessionStorage.setItem("portal_unlocked", "true");
                document.getElementById("portal-lock-screen").style.display = "none";
                document.getElementById("portal-lock-error").style.display = "none";
            } else {
                document.getElementById("portal-lock-error").style.display = "block";
            }
        }

        function loadAdminSettingsUI() {
            const isLocked = localStorage.getItem("portal_lock_enabled") === "true";
            const savedPass = localStorage.getItem("portal_access_password") || "394397";

            document.getElementById("site-lock-toggle").checked = isLocked;
            document.getElementById("site-password-setting").value = savedPass;
            updateLockStatusText(isLocked);
        }

        function toggleSiteLock() {
            const isChecked = document.getElementById("site-lock-toggle").checked;
            localStorage.setItem("portal_lock_enabled", isChecked);
            updateLockStatusText(isChecked);
            showSavedNotification();
        }

        function saveSitePassword() {
            const newPass = document.getElementById("site-password-setting").value.trim();
            if (newPass.length < 3) {
                alert("Lütfen en az 3 karakterli bir şifre belirleyin.");
                return;
            }
            localStorage.setItem("portal_access_password", newPass);
            showSavedNotification();
        }

        function updateLockStatusText(isLocked) {
            const statusText = document.getElementById("lock-status-text");
            if (isLocked) {
                statusText.innerText = "Şu an: AKTİF (Girişte Şifre İsteniyor)";
                statusText.style.color = "#16a34a";
            } else {
                statusText.innerText = "Şu an: KAPALI (Herkese Açık)";
                statusText.style.color = "#64748b";
            }
        }

        function showSavedNotification() {
            const msg = document.getElementById("settings-saved-msg");
            msg.style.display = "block";
            setTimeout(() => { msg.style.display = "none"; }, 3000);
        }
    </script>
</body>
</html>
