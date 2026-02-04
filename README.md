<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KageStream | Future Anime Media</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;700&family=Space+Grotesk:wght@300;500;700&display=swap" rel="stylesheet">
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* -----------------------------------------------------------
           1. CORE SYSTEM & VARIABLES
        ----------------------------------------------------------- */
        :root {
            /* Colors */
            --bg-deep: #050507;
            --bg-surface: #0f0f13;
            --primary: #8B5CF6; /* Electric Violet */
            --primary-glow: rgba(139, 92, 246, 0.4);
            --accent: #10B981; /* Emerald */
            --accent-glow: rgba(16, 185, 129, 0.4);
            --white: #ffffff;
            --gray-100: #e5e5e5;
            --gray-400: #a3a3a3;
            --gray-800: #262626;
            
            /* Typography */
            --font-display: 'Space Grotesk', sans-serif;
            --font-body: 'Manrope', sans-serif;
            
            /* Dimensions */
            --nav-height: 80px;
            --container-max: 1400px;
            --border-radius-lg: 24px;
            --border-radius-md: 16px;
            --border-radius-sm: 8px;
            
            /* Effects */
            --glass-border: 1px solid rgba(255, 255, 255, 0.08);
            --glass-bg: rgba(15, 15, 19, 0.6);
            --noise-url: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)' opacity='0.05'/%3E%3C/svg%3E");
        }

        /* Reset & Base */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            background-color: var(--bg-deep);
            color: var(--white);
            font-family: var(--font-body);
            line-height: 1.5;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        /* Global Noise Texture Overlay */
        .noise-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: var(--noise-url);
            pointer-events: none;
            z-index: 9999;
            opacity: 0.6;
        }

        /* Selection */
        ::selection { background: var(--primary); color: white; }

        /* Typography Utilities */
        h1, h2, h3, h4, .display-text {
            font-family: var(--font-display);
            letter-spacing: -0.02em;
        }

        .container {
            max-width: var(--container-max);
            margin: 0 auto;
            padding: 0 4vw;
        }

        /* Buttons (2026 Style: High precision, subtle glow) */
        .btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 14px 28px;
            border-radius: 100px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            position: relative;
            overflow: hidden;
            font-size: 0.95rem;
        }

        .btn-glow {
            background: rgba(255,255,255,0.05);
            border: var(--glass-border);
            color: white;
            backdrop-filter: blur(10px);
        }

        .btn-glow::before {
            content: '';
            position: absolute;
            top: 0; left: -100%; width: 100%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
            transition: 0.5s;
        }

        .btn-glow:hover {
            border-color: var(--primary);
            box-shadow: 0 0 20px var(--primary-glow);
            transform: translateY(-2px);
        }
        
        .btn-glow:hover::before { left: 100%; }

        .btn-primary {
            background: var(--white);
            color: var(--bg-deep);
            border: 1px solid white;
        }
        
        .btn-primary:hover {
            background: var(--primary);
            border-color: var(--primary);
            color: white;
            box-shadow: 0 0 30px var(--primary-glow);
        }

        /* -----------------------------------------------------------
           2. NAVIGATION (Floating Island)
        ----------------------------------------------------------- */
        .nav-wrapper {
            position: fixed;
            top: 20px;
            left: 0; 
            width: 100%;
            z-index: 100;
            display: flex;
            justify-content: center;
            padding: 0 20px;
        }

        .navbar {
            background: rgba(10, 10, 12, 0.7);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: var(--glass-border);
            padding: 12px 30px;
            border-radius: 100px;
            display: flex;
            align-items: center;
            gap: 40px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
            transition: transform 0.3s ease;
        }

        .nav-brand {
            font-family: var(--font-display);
            font-weight: 700;
            font-size: 1.25rem;
            color: white;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .nav-brand span { color: var(--primary); }

        .nav-links {
            display: flex;
            gap: 32px;
            list-style: none;
        }

        .nav-links a {
            color: var(--gray-400);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover, .nav-links a.active { color: white; }

        .nav-actions { display: flex; gap: 15px; align-items: center; }
        
        .nav-icon-btn {
            background: none; border: none; color: white;
            cursor: pointer; font-size: 1.1rem;
        }

        /* -----------------------------------------------------------
           3. HERO (Immersive Fullscreen)
        ----------------------------------------------------------- */
        .hero {
            position: relative;
            height: 100vh;
            width: 100%;
            display: flex;
            align-items: flex-end;
            padding-bottom: 8vh;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1;
        }
        
        .hero-bg img {
            width: 100%; height: 100%;
            object-fit: cover;
            /* Subtle zoom animation */
            animation: slowZoom 20s infinite alternate;
        }

        .hero-overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(to top, var(--bg-deep) 10%, rgba(5,5,7,0.4) 60%, rgba(5,5,7,0.2) 100%);
            z-index: 0;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            width: 100%;
        }

        .hero-tag {
            background: var(--accent);
            color: #000;
            padding: 6px 12px;
            border-radius: 4px;
            font-weight: 700;
            font-size: 0.8rem;
            text-transform: uppercase;
            display: inline-block;
            margin-bottom: 20px;
        }

        .hero h1 {
            font-size: clamp(3rem, 6vw, 6rem);
            line-height: 0.95;
            margin-bottom: 24px;
            max-width: 900px;
            text-transform: uppercase;
        }

        .hero p {
            font-size: 1.1rem;
            color: var(--gray-100);
            max-width: 500px;
            margin-bottom: 40px;
            opacity: 0.8;
        }

        @keyframes slowZoom {
            from { transform: scale(1); }
            to { transform: scale(1.1); }
        }

        /* -----------------------------------------------------------
           4. BENTO GRID (Trending)
        ----------------------------------------------------------- */
        section { padding: 100px 0; }
        
        .section-head {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            margin-bottom: 50px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            padding-bottom: 20px;
        }

        .section-head h2 { font-size: 2.5rem; }
        .section-head .link { color: var(--primary); text-decoration: none; font-weight: 600; }

        .bento-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            grid-template-rows: repeat(2, 350px);
            gap: 20px;
        }

        .bento-item {
            background: var(--bg-surface);
            border-radius: var(--border-radius-lg);
            overflow: hidden;
            position: relative;
            border: var(--glass-border);
            group: transition;
            cursor: pointer;
        }

        .bento-item img {
            width: 100%; height: 100%;
            object-fit: cover;
            transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .bento-item:hover img { transform: scale(1.05); }
        
        .bento-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            padding: 30px;
        }

        .bento-info h3 { font-size: 1.5rem; margin-bottom: 8px; line-height: 1.2; }
        .bento-info .meta { font-size: 0.9rem; color: var(--gray-400); display: flex; gap: 15px; }
        
        /* Grid Spans */
        .span-2-2 { grid-column: span 2; grid-row: span 2; }
        .span-1-2 { grid-column: span 1; grid-row: span 2; }
        .span-2-1 { grid-column: span 2; grid-row: span 1; }

        /* -----------------------------------------------------------
           5. INTERACTIVE NEWS LIST (Hover Reveal)
        ----------------------------------------------------------- */
        .news-list { display: flex; flex-direction: column; }

        .news-item {
            padding: 40px 0;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
            transition: 0.3s;
            text-decoration: none;
            color: inherit;
        }

        .news-item:hover { padding-left: 20px; border-bottom-color: var(--primary); }
        
        .news-content { width: 60%; position: relative; z-index: 2; }
        .news-cat { color: var(--primary); font-size: 0.8rem; font-weight: 700; text-transform: uppercase; margin-bottom: 10px; display: block; }
        .news-item h3 { font-size: 2rem; font-weight: 500; }
        .news-date { color: var(--gray-400); }

        /* The Reveal Image (Follows Cursor Logic simplified for CSS) */
        .hover-reveal {
            position: absolute;
            width: 300px;
            height: 200px;
            right: 100px;
            top: 50%;
            transform: translateY(-50%) scale(0.8);
            opacity: 0;
            border-radius: var(--border-radius-md);
            object-fit: cover;
            transition: all 0.4s ease;
            pointer-events: none;
            z-index: 1;
        }

        .news-item:hover .hover-reveal {
            opacity: 1;
            transform: translateY(-50%) scale(1) rotate(-2deg);
        }

        /* -----------------------------------------------------------
           6. HUD STYLE REVIEWS
        ----------------------------------------------------------- */
        .reviews-slider {
            display: flex;
            gap: 20px;
            overflow-x: auto;
            padding-bottom: 20px;
            scrollbar-width: none;
        }
        
        .review-card {
            min-width: 350px;
            background: #0f0f13;
            border: 1px solid #222;
            border-radius: var(--border-radius-md);
            padding: 30px;
            position: relative;
        }

        .score-circle {
            width: 60px; height: 60px;
            border-radius: 50%;
            border: 2px solid var(--gray-800);
            display: flex; align-items: center; justify-content: center;
            font-family: var(--font-display);
            font-weight: 700;
            font-size: 1.2rem;
            margin-bottom: 20px;
            position: relative;
        }
        
        /* Conic gradient trick for score */
        .score-10 { border-color: transparent; background: conic-gradient(var(--accent) 100%, transparent 0); border-radius: 50%; }
        .score-10::before { content: ''; position: absolute; inset: 4px; background: #0f0f13; border-radius: 50%; z-index: 0; }
        .score-val { position: relative; z-index: 1; }

        .review-card h3 { margin-bottom: 10px; }
        .review-card p { color: var(--gray-400); font-size: 0.9rem; }

        /* -----------------------------------------------------------
           7. FOOTER
        ----------------------------------------------------------- */
        .big-footer {
            padding-top: 100px;
            padding-bottom: 50px;
            border-top: 1px solid rgba(255,255,255,0.05);
        }

        .footer-cta {
            text-align: center;
            margin-bottom: 100px;
        }
        
        .footer-cta h2 { font-size: 4rem; margin-bottom: 30px; }

        .footer-bottom {
            display: flex;
            justify-content: space-between;
            color: var(--gray-400);
            font-size: 0.9rem;
        }

        /* -----------------------------------------------------------
           8. RESPONSIVE
        ----------------------------------------------------------- */
        @media (max-width: 1024px) {
            .bento-grid { grid-template-columns: repeat(2, 1fr); grid-template-rows: auto; }
            .span-2-2 { grid-column: span 2; height: 400px; }
            .span-1-2 { grid-column: span 1; height: 350px; }
            .news-item h3 { font-size: 1.5rem; }
            .hover-reveal { display: none; } /* Hide on tablet/mobile */
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 3rem; }
            .navbar { padding: 10px 20px; width: 90%; justify-content: space-between; }
            .nav-links { display: none; } /* Mobile menu simplified */
            .bento-grid { grid-template-columns: 1fr; }
            .span-2-2, .span-1-2, .span-2-1 { grid-column: span 1; height: 300px; }
            .footer-cta h2 { font-size: 2.5rem; }
            .news-content { width: 100%; }
        }
    </style>
</head>
<body>

    <div class="noise-overlay"></div>

    <div class="nav-wrapper">
        <nav class="navbar">
            <a href="#" class="nav-brand">
                <i class="fa-solid fa-bolt"></i> KAGE<span>STREAM</span>
            </a>
            <ul class="nav-links">
                <li><a href="#" class="active">Discover</a></li>
                <li><a href="#">News</a></li>
                <li><a href="#">Simulcasts</a></li>
                <li><a href="#">Reviews</a></li>
                <li><a href="#">Data</a></li>
            </ul>
            <div class="nav-actions">
                <button class="nav-icon-btn"><i class="fa-solid fa-magnifying-glass"></i></button>
                <button class="nav-icon-btn"><i class="fa-regular fa-user"></i></button>
            </div>
        </nav>
    </div>

    <header class="hero">
        <div class="hero-bg">
            <img src="https://images.unsplash.com/photo-1618336753974-aae8e04506aa?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=90" alt="Featured Anime">
        </div>
        <div class="hero-overlay"></div>
        
        <div class="container hero-content">
            <span class="hero-tag">Global Premiere</span>
            <h1>Cyberpunk: <br>Deep Dive</h1>
            <p>The highly anticipated sequel to Edgerunners explores the dark net of Night City. Exclusive interviews with Trigger studio leads.</p>
            
            <div style="display: flex; gap: 20px;">
                <a href="#" class="btn btn-primary">Watch Trailer <i class="fa-solid fa-play"></i></a>
                <a href="#" class="btn btn-glow">Read Feature</a>
            </div>
        </div>
    </header>

    <section>
        <div class="container">
            <div class="section-head">
                <h2>Trending Now</h2>
                <a href="#" class="link">View Full Chart <i class="fa-solid fa-arrow-right"></i></a>
            </div>

            <div class="bento-grid">
                <div class="bento-item span-2-2">
                    <img src="https://images.unsplash.com/photo-1578632767115-351597cf2477?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Trending">
                    <div class="bento-overlay">
                        <div class="bento-info">
                            <span style="color:var(--accent); font-weight:700; font-size:0.8rem; text-transform:uppercase;">#1 Ranking</span>
                            <h3>Demon Slayer: Infinity Arc</h3>
                            <div class="meta"><span>Action</span> <span>9.4 Rating</span></div>
                        </div>
                    </div>
                </div>

                <div class="bento-item span-1-2">
                    <img src="https://images.unsplash.com/photo-1560972550-aba3456b5564?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Trending">
                    <div class="bento-overlay">
                        <div class="bento-info">
                            <h3>Solo Leveling S2</h3>
                            <div class="meta"><span>Ep 12 Airing</span></div>
                        </div>
                    </div>
                </div>

                <div class="bento-item">
                    <img src="https://images.unsplash.com/photo-1541562232579-512a21360020?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Trending">
                    <div class="bento-overlay">
                        <div class="bento-info">
                            <h3>Blue Lock</h3>
                            <div class="meta"><span>Sports</span></div>
                        </div>
                    </div>
                </div>

                <div class="bento-item">
                    <img src="https://images.unsplash.com/photo-1620559635071-2921501b17d3?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Trending">
                    <div class="bento-overlay">
                        <div class="bento-info">
                            <h3>Kaiju No.8</h3>
                            <div class="meta"><span>Sci-Fi</span></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section>
        <div class="container">
            <div class="section-head">
                <h2>Latest Intelligence</h2>
            </div>
            
            <div class="news-list">
                <a href="#" class="news-item">
                    <div class="news-content">
                        <span class="news-cat">Industry</span>
                        <h3>MAPPA announces new "Chainsaw Man" theatrical movie adaptation</h3>
                    </div>
                    <div class="news-date">2 hrs ago</div>
                    <img src="https://images.unsplash.com/photo-1607604276583-eef5f0b7ac1d?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" class="hover-reveal" alt="News Image">
                </a>

                <a href="#" class="news-item">
                    <div class="news-content">
                        <span class="news-cat">Production</span>
                        <h3>Studio Ghibli's "The Boy and the Heron" wins Best Animated Feature</h3>
                    </div>
                    <div class="news-date">5 hrs ago</div>
                    <img src="https://images.unsplash.com/photo-1536440136628-849c177e76a1?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" class="hover-reveal" alt="News Image">
                </a>

                <a href="#" class="news-item">
                    <div class="news-content">
                        <span class="news-cat">Gaming</span>
                        <h3>Genshin Impact Anime: Ufotable reveals first character visuals</h3>
                    </div>
                    <div class="news-date">12 hrs ago</div>
                    <img src="https://images.unsplash.com/photo-1542751371-adc38448a05e?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" class="hover-reveal" alt="News Image">
                </a>
            </div>
        </div>
    </section>

    <section style="overflow: hidden;">
        <div class="container">
            <div class="section-head">
                <h2>Critical Reviews</h2>
            </div>
            <div class="reviews-slider">
                <div class="review-card">
                    <div class="score-circle score-10">
                        <span class="score-val">10</span>
                    </div>
                    <h3>Frieren: Beyond Journey's End</h3>
                    <p>A masterclass in storytelling that redefines what fantasy anime can be. Emotional, beautiful, and profound.</p>
                </div>
                <div class="review-card">
                    <div class="score-circle score-10" style="background: conic-gradient(var(--primary) 85%, transparent 0);">
                        <span class="score-val">8.5</span>
                    </div>
                    <h3>Dandadan</h3>
                    <p>Chaotic energy meets stunning animation. Science SARU delivers a visual feast that never slows down.</p>
                </div>
                <div class="review-card">
                    <div class="score-circle score-10" style="background: conic-gradient(#facc15 90%, transparent 0);">
                        <span class="score-val">9.0</span>
                    </div>
                    <h3>Vinland Saga S2</h3>
                    <p>A drastic shift in tone that pays off with one of the best redemption arcs in modern media history.</p>
                </div>
            </div>
        </div>
    </section>

    <footer class="big-footer">
        <div class="container">
            <div class="footer-cta">
                <h2>Ready for the next level?</h2>
                <a href="#" class="btn btn-primary" style="padding: 18px 40px; font-size: 1.1rem;">Get Premium Access</a>
            </div>
            
            <div class="footer-bottom">
                <div class="brand">KAGESTREAM © 2026</div>
                <div class="links">
                    <a href="#" style="color:white; margin-left:20px; text-decoration:none;">Privacy</a>
                    <a href="#" style="color:white; margin-left:20px; text-decoration:none;">Terms</a>
                    <a href="#" style="color:white; margin-left:20px; text-decoration:none;">Sitemap</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Simple Parallex & Reveal Script
        
        // 1. Text Reveal on Scroll
        const observerOptions = { threshold: 0.1 };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                    observer.unobserve(entry.target);
                }
            });
        }, observerOptions);

        // Apply fade-in logic to main elements
        const animateElements = document.querySelectorAll('.bento-item, .news-item, .review-card');
        animateElements.forEach((el, index) => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(30px)';
            el.style.transition = `all 0.6s cubic-bezier(0.16, 1, 0.3, 1) ${index * 0.1}s`;
            observer.observe(el);
        });

        // 2. Navbar hide/show on scroll
        let lastScroll = 0;
        const nav = document.querySelector('.navbar');
        
        window.addEventListener('scroll', () => {
            const currentScroll = window.pageYOffset;
            if (currentScroll > 50 && currentScroll > lastScroll) {
                nav.style.transform = 'translateY(-150%)'; // Hide up
            } else {
                nav.style.transform = 'translateY(0)'; // Show
            }
            lastScroll = currentScroll;
        });

        // 3. Magnetic Button Effect (Optional Polish)
        const btns = document.querySelectorAll('.btn-glow');
        btns.forEach(btn => {
            btn.addEventListener('mousemove', (e) => {
                const rect = btn.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                btn.style.setProperty('--x', x + 'px');
                btn.style.setProperty('--y', y + 'px');
            });
        });
    </script>
    <!DOCTYPE html>
<html>
<head>
  <title>KageStream | Anime Releases</title>
  <style>
    body {
      background:#0e0e12;
      color:white;
      font-family:Arial;
      padding:40px;
    }

    h1 {
      text-align:center;
      margin-bottom:40px;
    }

    .grid {
      display:grid;
      grid-template-columns:repeat(auto-fill,minmax(250px,1fr));
      gap:20px;
    }

    .card {
      background:#1a1a22;
      border-radius:12px;
      overflow:hidden;
      transition:0.3s;
    }

    .card:hover {
      transform:translateY(-5px);
    }

    .card img {
      width:100%;
      height:350px;
      object-fit:cover;
    }

    .card-content {
      padding:15px;
    }

    .card h3 {
      margin:0 0 10px 0;
      font-size:18px;
    }

    .release {
      color:#a78bfa;
      font-size:14px;
    }

  </style>
</head>

<body>

<h1>🔥 Latest Anime Releases</h1>

<div class="grid" id="animeContainer"></div>

<script>
async function loadAnime() {
  const response = await fetch("https://api.jikan.moe/v4/seasons/now");
  const data = await response.json();

  const container = document.getElementById("animeContainer");

  data.data.slice(0, 20).forEach(anime => {

    const card = document.createElement("div");
    card.classList.add("card");

    card.innerHTML = `
      <img src="${anime.images.jpg.large_image_url}" />
      <div class="card-content">
        <h3>${anime.title}</h3>
        <div class="release">Episodes: ${anime.episodes || "TBA"}</div>
        <div class="release">Score: ${anime.score || "N/A"}</div>
      </div>
    `;

    container.appendChild(card);
  });
}

loadAnime();
</script>

</body>
</html>

