<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Murat ORTAÇ İtfaiye Portal-A</title>
    <!-- İkonlar için FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Modern Yazı Tipi -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #0f172a;
            --sidebar-bg: #1e293b;
            --sidebar-hover: #334155;
            --fire-red: #dc2626;
            --fire-red-hover: #b91c1c;
            --fire-amber: #f59e0b;
            --text-light: #f8fafc;
            --text-muted: #94a3b8;
            --border-color: #334155;
            --card-bg: #1e293b;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-light);
            height: 100vh;
            overflow: hidden;
            display: flex;
        }

        /* PORTAL GİRİŞ KİLİDİ EKRANI */
        #portal-lock-screen {
            position: fixed;
            inset: 0;
            background: linear-gradient(135deg, #090d16 0%, #1e293b 100%);
            z-index: 9999;
            display: none; /* JS ile kontrol edilecek */
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .lock-box {
            background: var(--sidebar-bg);
            border: 2px solid var(--fire-red);
            border-radius: 16px;
            padding: 35px 30px;
            width: 100%;
            max-width: 400px;
            text-align: center;
            box-shadow: 0 20px 50px rgba(220, 38, 38, 0.25);
        }

        .lock-icon {
            width: 70px;
            height: 70px;
            background: rgba(220, 38, 38, 0.15);
            color: var(--fire-red);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            margin: 0 auto 20px;
            border: 2px solid var(--fire-red);
        }

        /* SOL MENÜ (SIDEBAR) */
        .sidebar {
            width: 280px;
            background-color: var(--sidebar-bg);
            border-right: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            height: 100vh;
            transition: transform 0.3s ease;
            z-index: 1000;
        }

        .brand-header {
            padding: 20px;
            background: linear-gradient(180deg, rgba(220, 38, 38, 0.2) 0%, rgba(30, 41, 59, 0) 100%);
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .brand-logo {
            width: 45px;
            height: 45px;
            background: var(--fire-red);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            color: white;
            flex-shrink: 0;
            box-shadow: 0 4px 12px rgba(220, 38, 38, 0.4);
        }

        .brand-title h1 {
            font-size: 15px;
            font-weight: 800;
            letter-spacing: 0.5px;
            color: #fff;
            line-height: 1.2;
        }

        .brand-title span {
            font-size: 11px;
            color: var(--fire-amber);
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .nav-menu {
            flex: 1;
            overflow-y: auto;
            padding: 15px 12px;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .nav-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 13px 15px;
            border-radius: 10px;
            color: #cbd5e1;
            text-decoration: none;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            transition: all 0.2s ease;
            border: 1px solid transparent;
            background: transparent;
            width: 100%;
            text-align: left;
        }

        .nav-item i {
            width: 22px;
            text-align: center;
            font-size: 16px;
            color: var(--fire-amber);
            transition: color 0.2s;
        }

        .nav-item:hover {
            background-color: var(--sidebar-hover);
            color: #fff;
        }

        .nav-item.active {
            background: linear-gradient(90deg, var(--fire-red) 0%, #991b1b 100%);
            color: #fff;
            border-color: #ef4444;
            box-shadow: 0 4px 12px rgba(220, 38, 38, 0.3);
        }

        .nav-item.active i {
            color: #fff;
        }

        .sidebar-footer {
            padding: 15px 12px;
            border-top: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            gap: 8px;
            background: rgba(15, 23, 42, 0.4);
        }

        .call-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            background-color: #16a34a;
            color: white;
            text-decoration: none;
            padding: 12px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 14px;
            transition: background 0.2s;
            box-shadow: 0 4px 10px rgba(22, 163, 74, 0.3);
        }

        .call-btn:hover {
            background-color: #15803d;
        }

        .admin-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            background-color: #334155;
            color: var(--fire-amber);
            border: 1px solid #475569;
            padding: 11px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 13px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .admin-btn:hover, .admin-btn.active {
            background-color: var(--fire-amber);
            color: #0f172a;
        }

        /* ANA İÇERİK ALANI */
        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            height: 100vh;
            background-color: #0b1120;
            position: relative;
        }

        .top-bar {
            height: 60px;
            background-color: var(--sidebar-bg);
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 20px;
        }

        .top-left {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .mobile-menu-btn {
            display: none;
            background: var(--fire-red);
            color: white;
            border: none;
            width: 38px;
            height: 38px;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
        }

        .active-tab-title {
            font-size: 16px;
            font-weight: 700;
            color: #fff;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            background-color: #22c55e;
            border-radius: 50%;
            box-shadow: 0 0 8px #22c55e;
        }

        .top-actions {
            display: flex;
            gap: 10px;
        }

        .action-btn {
            background: var(--sidebar-hover);
            color: #e2e8f0;
            border: 1px solid #475569;
            padding: 7px 12px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
            text-decoration: none;
            transition: 0.2s;
        }

        .action-btn:hover {
            background: var(--fire-red);
            border-color: var(--fire-red);
            color: white;
        }

        /* IFRAME VE ADMIN CONTAINER */
        .content-viewer {
            flex: 1;
            position: relative;
            width: 100%;
            height: calc(100vh - 60px);
        }

        iframe {
            width: 100%;
            height: 100%;
            border: none;
            background: #fff;
        }

        /* ADMIN PANELİ GÖRÜNÜMÜ */
        #admin-view {
            display: none;
            position: absolute;
            inset: 0;
            background-color: var(--bg-dark);
            overflow-y: auto;
            padding: 30px 20px;
        }

        .admin-container {
            max-width: 750px;
            margin: 0 auto;
        }

        .admin-card {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.3);
        }

        .admin-card h2 {
            font-size: 18px;
            color: var(--fire-amber);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 12px;
        }

        .form-group {
            margin-bottom: 16px;
            text-align: left;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: #cbd5e1;
            margin-bottom: 6px;
        }

        .form-control {
            width: 100%;
            padding: 12px 14px;
            background: #0f172a;
            border: 1px solid #475569;
            border-radius: 8px;
            color: #fff;
            font-size: 14px;
            outline: none;
        }

        .form-control:focus {
            border-color: var(--fire-amber);
        }

        .btn-primary {
            background: var(--fire-red);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 8px;
            font-weight: 700;
            font-size: 14px;
            cursor: pointer;
            width: 100%;
            transition: 0.2s;
        }

        .btn-primary:hover {
            background: var(--fire-red-hover);
        }

        /* SWITCH (AÇ/KAPA ANAHTARI) */
        .switch-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #0f172a;
            padding: 15px;
            border-radius: 10px;
            border: 1px solid #334155;
            margin-bottom: 15px;
        }

        .switch {
            position: relative;
            display: inline-block;
            width: 54px;
            height: 28px;
        }

        .switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            inset: 0;
            background-color: #475569;
            transition: .4s;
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
            transition: .4s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background-color: #22c55e;
        }

        input:checked + .slider:before {
            transform: translateX(26px);
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
        }

        .info-box {
            background: #0f172a;
            padding: 12px 15px;
            border-radius: 8px;
            border-left: 3px solid var(--fire-red);
        }

        .info-box small {
            color: var(--text-muted);
            font-size: 11px;
            display: block;
        }

        .info-box strong {
            font-size: 14px;
            color: #fff;
        }

        /* MOBİL UYUMLULUK */
        .overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.6);
            z-index: 999;
        }

        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                left: 0;
                top: 0;
                bottom: 0;
                transform: translateX(-100%);
            }
            .sidebar.open {
                transform: translateX(0);
            }
            .overlay.open {
                display: block;
            }
            .mobile-menu-btn {
                display: flex;
                align-items: center;
                justify-content: center;
            }
            .action-btn span {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- SİTE GENEL ŞİFRE KİLİT EKRANI -->
    <div id="portal-lock-screen">
        <div class="lock-box">
            <div class="lock-icon">
                <i class="fa-solid fa-fire-extinguisher"></i>
            </div>
            <h2 style="font-size: 20px; margin-bottom: 6px;">Murat ORTAÇ İtfaiye Portal-A</h2>
            <p style="font-size: 13px; color: #94a3b8; margin-bottom: 20px;">Bu portal şifre korumalıdır. Devam etmek için giriş şifresini giriniz.</p>
            <div class="form-group">
                <input type="password" id="portal-pass-input" class="form-control" placeholder="Portal Giriş Şifresi..." onkeypress="if(event.key==='Enter') checkPortalPassword()">
            </div>
            <button class="btn-primary" onclick="checkPortalPassword()">
                <i class="fa-solid fa-unlock-keyhole"></i> SİSTEME GİRİŞ YAP
            </button>
            <p id="portal-lock-error" style="color: #ef4444; font-size: 13px; margin-top: 12px; display: none;">Hatalı şifre girdiniz!</p>
        </div>
    </div>

    <!-- MOBİL ARKA PLAN KARARTMA -->
    <div class="overlay" id="sidebar-overlay" onclick="toggleSidebar()"></div>

    <!-- SOL MENÜ -->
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

        <nav class="nav-menu" id="nav-menu">
            <!-- Sekmeler JS ile buraya eklenecek -->
        </nav>

        <div class="sidebar-footer">
            <a href="tel:05323943946" class="call-btn">
                <i class="fa-solid fa-phone-volume"></i> Murat Amiri Ara
            </a>
            <button class="admin-btn" id="admin-nav-btn" onclick="openAdminSection()">
                <i class="fa-solid fa-shield-halved"></i> ADMIN PANELİ
            </button>
        </div>
    </aside>

    <!-- ANA İÇERİK ALANI -->
    <main class="main-content">
        <header class="top-bar">
            <div class="top-left">
                <button class="mobile-menu-btn" onclick="toggleSidebar()">
                    <i class="fa-solid fa-bars"></i>
                </button>
                <div class="active-tab-title">
                    <span class="status-dot"></span>
                    <span id="current-page-title">FİRMALAR</span>
                </div>
            </div>
            <div class="top-actions" id="iframe-controls">
                <button class="action-btn" onclick="reloadIframe()" title="Sayfayı Yenile">
                    <i class="fa-solid fa-rotate-right"></i> <span>Yenile</span>
                </button>
                <a href="#" id="external-link-btn" target="_blank" class="action-btn" title="Yeni Sekmede Aç">
                    <i class="fa-solid fa-up-right-from-square"></i> <span>Tam Ekran / Dış Bağlantı</span>
                </a>
            </div>
        </header>

        <div class="content-viewer">
            <!-- LİNKLERİN AÇILACAĞI ALAN -->
            <iframe id="content-frame" src=""></iframe>

            <!-- ADMIN PANELİ ALANI -->
            <div id="admin-view">
                <div class="admin-container">
                    
                    <!-- ADMIN GİRİŞ FORMU -->
                    <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 40px auto;">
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
                        <p id="admin-login-error" style="color: #ef4444; font-size: 13px; margin-top: 10px; display: none;">Kullanıcı adı veya şifre hatalı!</p>
                    </div>

                    <!-- ADMIN KONTROL PANELİ (GİRİŞ YAPILINCA AÇILIR) -->
                    <div id="admin-dashboard" style="display: none;">
                        
                        <div class="admin-card">
                            <div style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-color); padding-bottom: 12px; margin-bottom: 15px;">
                                <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri</h2>
                                <button onclick="logoutAdmin()" style="background: #334155; color: #fff; border: none; padding: 6px 12px; border-radius: 6px; cursor: pointer; font-size: 12px;">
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
                            <p style="font-size: 13px; color: #94a3b8; margin-bottom: 15px;">
                                Siteye giriş şifresini aktif ettiğinizde, portalı açan personelden şifre istenir. Kapatırsanız herkes doğrudan erişebilir.
                            </p>

                            <div class="switch-row">
                                <div>
                                    <strong style="display: block; font-size: 15px;">Site Giriş Şifresi Koruması</strong>
                                    <span id="lock-status-text" style="font-size: 12px; color: #94a3b8;">Şu an: Kapalı (Herkese Açık)</span>
                                </div>
                                <label class="switch">
                                    <input type="checkbox" id="site-lock-toggle" onchange="toggleSiteLock()">
                                    <span class="slider"></span>
                                </label>
                            </div>

                            <div class="form-group">
                                <label>Portal Giriş Şifresi (Personel Girişi İçin)</label>
                                <div style="display: flex; gap: 10px;">
                                    <input type="text" id="site-password-setting" class="form-control" placeholder="Örn: 112112 veya 394397">
                                    <button class="btn-primary" style="width: auto; white-space: nowrap;" onclick="saveSitePassword()">
                                        <i class="fa-solid fa-floppy-disk"></i> Şifreyi Kaydet
                                    </button>
                                </div>
                            </div>
                            <p id="settings-saved-msg" style="color: #22c55e; font-size: 13px; display: none; margin-top: 8px;">
                                <i class="fa-solid fa-circle-check"></i> Ayarlar başarıyla kaydedildi!
                            </p>
                        </div>

                    </div>

                </div>
            </div>
        </div>
    </main>

    <script>
        // ADMIN SABİT BİLGİLERİ
        const ADMIN_USER = "12544424006";
        const ADMIN_PASS = "394397";

        // SEKMELER VE LİNKLER
        const menuItems = [
            { title: "FİRMALAR", url: "https://personelegitmeni-coder.github.io/firmalar/", icon: "fa-building" },
            { title: "GÜNLÜK LOG", url: "https://personelegitmeni-coder.github.io/log/", icon: "fa-clipboard-list" },
            { title: "HİDRANT", url: "https://personelegitmeni-coder.github.io/hidrant/", icon: "fa-faucet-drip" },
            { title: "YSC", url: "https://personelegitmeni-coder.github.io/ysc/", icon: "fa-fire-extinguisher" },
            { title: "EĞİTİMLER", url: "https://personelegitmeni-coder.github.io/egitimpersonel/", icon: "fa-graduation-cap" },
            { title: "SUNUMLAR", url: "https://personelegitmeni-coder.github.io/sunumlar/", icon: "fa-person-chalkboard" },
            { title: "ARAÇ ARIZALARI", url: "https://personelegitmeni-coder.github.io/aracarizalari/", icon: "fa-truck-medical" }
        ];

        let isAdminLoggedIn = false;

        // SAYFA YÜKLENDİĞİNDE ÇALIŞACAK BAŞLANGIÇ AYARLARI
        window.onload = function() {
            renderMenu();
            initSiteLock();
            loadTab(0); // İlk sekme olan FİRMALAR otomatik açılsın
        };

        // SOL MENÜYÜ OLUŞTURMA
        function renderMenu() {
            const navMenu = document.getElementById("nav-menu");
            navMenu.innerHTML = "";

            menuItems.forEach((item, index) => {
                const btn = document.createElement("button");
                btn.className = "nav-item";
                btn.id = "nav-btn-" + index;
                btn.innerHTML = `<i class="fa-solid ${item.icon}"></i> <span>${item.title}</span>`;
                btn.onclick = () => {
                    loadTab(index);
                    if (window.innerWidth <= 768) toggleSidebar();
                };
                navMenu.appendChild(btn);
            });
        }

        // SEKMELER ARASI GEÇİŞ
        function loadTab(index) {
            const selected = menuItems[index];
            
            // Aktif buton stilini güncelle
            document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));
            document.getElementById("admin-nav-btn").classList.remove("active");
            document.getElementById("nav-btn-" + index).classList.add("active");

            // Admin ekranını gizle, iframe'i göster
            document.getElementById("admin-view").style.display = "none";
            document.getElementById("iframe-controls").style.display = "flex";

            // Başlık ve linkleri güncelle
            document.getElementById("current-page-title").innerText = selected.title;
            document.getElementById("content-frame").src = selected.url;
            document.getElementById("external-link-btn").href = selected.url;
        }

        // IFRAME YENİLEME
        function reloadIframe() {
            const iframe = document.getElementById("content-frame");
            iframe.src = iframe.src;
        }

        // MOBİL MENÜ AÇ/KAPA
        function toggleSidebar() {
            document.getElementById("sidebar").classList.toggle("open");
            document.getElementById("sidebar-overlay").classList.toggle("open");
        }

        // ADMIN PANELİ SEKMESİNİ AÇMA
        function openAdminSection() {
            document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));
            document.getElementById("admin-nav-btn").classList.add("active");

            document.getElementById("current-page-title").innerText = "ADMIN YÖNETİM PANELİ";
            document.getElementById("iframe-controls").style.display = "none";
            document.getElementById("admin-view").style.display = "block";

            if (window.innerWidth <= 768) toggleSidebar();
        }

        // ADMIN GİRİŞ KONTROLÜ
        function loginAdmin() {
            const user = document.getElementById("admin-user").value.trim();
            const pass = document.getElementById("admin-pass").value.trim();
            const errorMsg = document.getElementById("admin-login-error");

            if (user === ADMIN_USER && pass === ADMIN_PASS) {
                isAdminLoggedIn = true;
                errorMsg.style.display = "none";
                document.getElementById("admin-login-box").style.display = "none";
                document.getElementById("admin-dashboard").style.display = "block";
                loadAdminSettingsUI();
            } else {
                errorMsg.style.display = "block";
            }
        }

        function logoutAdmin() {
            isAdminLoggedIn = false;
            document.getElementById("admin-user").value = "";
            document.getElementById("admin-pass").value = "";
            document.getElementById("admin-dashboard").style.display = "none";
            document.getElementById("admin-login-box").style.display = "block";
        }

        // SİTE ŞİFRE KORUMA SİSTEMİ
        function initSiteLock() {
            const isLocked = localStorage.getItem("portal_lock_enabled") === "true";
            const isUnlockedSession = sessionStorage.getItem("portal_unlocked") === "true";

            // Varsayılan portal şifresi yoksa admin şifresini ata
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
                statusText.style.color = "#22c55e";
            } else {
                statusText.innerText = "Şu an: KAPALI (Herkese Açık)";
                statusText.style.color = "#94a3b8";
            }
        }

        function showSavedNotification() {
            const msg = document.getElementById("settings-saved-msg");
            msg.style.display = "block";
            setTimeout(() => {
                msg.style.display = "none";
            }, 3000);
        }
    </script>
</body>
</html>
