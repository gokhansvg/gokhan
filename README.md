<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fırın-ı Masal | Taze Ekmek & Tatlı Hikayeleri</title>
    <meta name="description" content="Günlük taze ekmekler, el yapımı pastalar ve lezzet hikayeleri.">
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --ana: #d35400;
            --acik: #f8b195;
            --koyu: #6d2100;
        }
        * { margin:0; padding:0; box-sizing:border-box; }
        body {
            font-family: 'Poppins', sans-serif;
            background: #fdfbfb;
            color: #333;
            line-height: 1.7;
        }
        header {
            background: linear-gradient(rgba(0,0,0,0.4),rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1556909114-f6e7ad2d3139?ixlib=rb-4.0.3&auto=format&fit=crop&q=80') center/cover;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            position: relative;
        }
        .logo {
            font-family: 'Dancing Script', cursive;
            font-size: 4.5rem;
            text-shadow: 3px 3px 10px rgba(0,0,0,0.6);
        }
        .hero h1 { font-size: 2.8rem; margin:20px 0; }
        .hero p { font-size: 1.3rem; max-width: 600px; margin: auto; }
        .btn {
            display: inline-block;
            margin-top: 30px;
            padding: 14px 36px;
            background: var(--ana);
            color: white;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            box-shadow: 0 5px 15px rgba(211,84,0,0.4);
            transition: 0.3s;
        }
        .btn:hover { transform: translateY(-3px); background: var(--koyu); }

        nav {
            position: fixed;
            top: 0; left: 0; right: 0;
            background: rgba(255,255,255,0.95);
            padding: 15px 5%;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .nav-links { display: flex; gap: 30px; }
        .nav-links a {
            color: var(--koyu);
            text-decoration: none;
            font-weight: 600;
            transition: 0.3s;
        }
        .nav-links a:hover { color: var(--ana); }
        .hamburger { display: none; font-size: 1.8rem; cursor: pointer; }

        section { padding: 80px 5%; }
        h2 {
            font-family: 'Dancing Script', cursive;
            font-size: 3rem;
            text-align: center;
            color: var(--ana);
            margin-bottom: 50px;
        }
        .urunler {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px,1fr));
            gap: 30px;
        }
        .kart {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: 0.3s;
        }
        .kart:hover { transform: translateY(-10px); }
        .kart img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }
        .kart h3 { padding: 20px 20px 10px; font-size: 1.5rem; }
        .kart p { padding: 0 20px 20px; color: #666; }

        .blog {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px,1fr));
            gap: 40px;
        }
        .post {
            background: #fff;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }
        .post img { width:100%; height:180px; object-fit:cover; }
        .post .icerik { padding:20px; }
        .post h3 { color: var(--ana); margin-bottom:10px; }

        footer {
            background: var(--koyu);
            color: #fff;
            text-align: center;
            padding: 50px 20px;
        }
        .social { margin: 20px 0; }
        .social a { color: #fff; font-size: 1.8rem; margin: 0 15px; }

        @media (max-width: 768px) {
            .hamburger { display: block; }
            .nav-links {
                position: fixed;
                top: 70px; left: -100%;
                width: 100%;
                background: white;
                flex-direction: column;
                padding: 20px 0;
                transition: 0.4s;
            }
            .nav-links.active { left: 0; }
            .logo { font-size: 2.8rem; }
            .hero h1 { font-size: 2.2rem; }
        }
    </style>
</head>
<body>

    <!-- NAV -->
    <nav>
        <div class="logo">Fırın-ı Masal</div>
        <div class="hamburger" onclick="toggleMenu()">☰</div>
        <div class="nav-links" id="navLinks">
            <a href="#anasayfa">Ana Sayfa</a>
            <a href="#urunler">Ürünler</a>
            <a href="#blog">Blog</a>
            <a href="#iletisim">İletişim</a>
        </div>
    </nav>

    <!-- HERO -->
    <header id="anasayfa">
        <div class="hero">
            <h1>Günlük Taze, El Yapımı Lezzetler</h1>
            <p>Her lokmada bir masal… Ekşi maya ekmeklerden çikolatalı pastalara, sizin için fırından yeni çıktı!</p>
            <a href="#urunler" class="btn">Menüyü Gör</a>
        </div>
    </header>

    <!-- ÜRÜNLER -->
    <section id="urunler">
        <h2>En Sevilenler</h2>
        <div class="urunler">
            <div class="kart">
                <img src="https://images.unsplash.com/photo-1599599810736-8dc6af7d9a31?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" alt="Ekşi Maya">
                <h3>Ekşi Maya Ekmek</h3>
                <p>48 saat mayalanır, çıtır kabuk, yumuşacık iç.</p>
            </div>
            <div class="kart">
                <img src="https://images.unsplash.com/photo-1622621719525-5b64b2a03ed9?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" alt="Profiterol">
                <h3>Çikolatalı Profiterol</h3>
                <p>Belçika çikolatası, taze krema.</p>
            </div>
            <div class="kart">
                <img src="https://images.unsplash.com/photo-1563729784474-d77dbb933a9e?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" alt="Kruvasan">
                <h3>Tereyağlı Kruvasan</h3>
                <p>Fransız usulü, kat kat lezzet.</p>
            </div>
        </div>
    </section>

    <!-- BLOG -->
    <section id="blog" style="background:#f9f9f9;">
        <h2>Fırından Hikayeler</h2>
        <div class="blog">
            <div class="post">
                <img src="https://images.unsplash.com/photo-1509440159596-0249088772ff?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" alt="Maya">
                <div class="icerik">
                    <h3>Ekşi Maya Maceram</h3>
                    <p>7 yıl önce başladığım maya şimdi 3. nesil! Nasıl mı?</p>
                    <small>2 Kasım 2025</small>
                </div>
            </div>
            <div class="post">
                <img src="https://images.unsplash.com/photo-1556911224-94f51cbe03b1?ixlib=rb-4.0.3&auto=format&fit=crop&q=80" alt="Tarif">
                <div class="icerik">
                    <h3>Evde Çikolatalı Kek Tarifi</h3>
                    <p>20 dakikada hazır, çocuklar bayılıyor!</p>
                    <small>30 Ekim 2025</small>
                </div>
            </div>
        </div>
        <center style="margin-top:40px;">
            <a href="#" class="btn">Tüm Yazılar →</a>
        </center>
    </section>

    <!-- İLETİŞİM -->
    <section id="iletisim">
        <h2>Bize Ulaş</h2>
        <p style="text-align:center;font-size:1.2rem;max-width:700px;margin:auto;">
            Sipariş, özel pasta talebi ya da sadece “Nasılsın?” demek için<br>
            <b>📞 0555 123 45 67</b> | <b>✉️ firinimasal@gmail.com</b>
        </p>
        <center style="margin-top:40px;">
            <div class="social">
                <a href="#">📸</a> <a href="#">🐦</a> <a href="#">💙</a>
            </div>
        </center>
    </section>

    <footer>
        <p>© 2025 Fırın-ı Masal. Tüm hakları saklıdır.</p>
        <p>Kod & tasarım: Senin 1 dakikan ❤️</p>
    </footer>

    <script>
        function toggleMenu() {
            document.getElementById("navLinks").classList.toggle("active");
        }
    </script>
</body>
</html>
