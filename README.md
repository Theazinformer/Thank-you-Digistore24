<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Recommended Tools & Resources</title>
    <style>
        /* --- RESET & BASE --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            background: #f4f7fb;
            color: #1e293b;
            padding: 0;
            margin: 0;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }

        /* ===================== HEADER WITH MENU ===================== */
        .header {
            background: linear-gradient(135deg, #1a2a6c, #2a7de1);
            border-radius: 20px;
            padding: 20px 28px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            box-shadow: 0 12px 32px -10px rgba(26, 42, 108, 0.35);
            position: sticky;
            top: 10px;
            z-index: 1000;
        }

        .header .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            color: #fff;
            font-size: 20px;
            font-weight: 700;
            letter-spacing: -0.3px;
        }

        .header .logo span {
            font-size: 28px;
        }

        /* --- HAMBURGER MENU BUTTON --- */
        .menu-toggle {
            display: none;
            flex-direction: column;
            gap: 5px;
            background: none;
            border: none;
            cursor: pointer;
            padding: 6px 4px;
            border-radius: 8px;
            transition: background 0.2s;
        }

        .menu-toggle:hover {
            background: rgba(255, 255, 255, 0.1);
        }

        .menu-toggle .bar {
            width: 28px;
            height: 3px;
            background: #fff;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        .menu-toggle.active .bar:nth-child(1) {
            transform: translateY(8px) rotate(45deg);
        }

        .menu-toggle.active .bar:nth-child(2) {
            opacity: 0;
        }

        .menu-toggle.active .bar:nth-child(3) {
            transform: translateY(-8px) rotate(-45deg);
        }

        /* --- NAVIGATION MENU --- */
        .nav-menu {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            align-items: center;
        }

        .nav-menu a {
            color: rgba(255, 255, 255, 0.85);
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
            padding: 8px 16px;
            border-radius: 40px;
            transition: all 0.2s ease;
            white-space: nowrap;
        }

        .nav-menu a:hover {
            background: rgba(255, 255, 255, 0.15);
            color: #fff;
        }

        .nav-menu a.active {
            background: rgba(255, 255, 255, 0.2);
            color: #fff;
        }

        /* --- MOBILE MENU (hidden by default, shown via JS) --- */
        .nav-menu.mobile-open {
            display: flex;
            flex-direction: column;
            width: 100%;
            padding-top: 16px;
            border-top: 1px solid rgba(255, 255, 255, 0.15);
            margin-top: 14px;
        }

        .nav-menu.mobile-open a {
            width: 100%;
            text-align: center;
            padding: 12px 16px;
            font-size: 16px;
        }

        /* --- SECTION HEADINGS WITH ANCHOR LINKS --- */
        .section {
            scroll-margin-top: 90px;
        }

        .section-title {
            font-size: 28px;
            font-weight: 700;
            color: #0b1f35;
            margin: 48px 0 8px;
            padding-left: 18px;
            border-left: 5px solid #2a7de1;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-desc {
            color: #4a627a;
            font-size: 16px;
            margin-bottom: 24px;
            padding-left: 24px;
        }

        /* --- CARD GRID --- */
        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 24px;
            margin-bottom: 16px;
        }

        /* --- INDIVIDUAL CARD --- */
        .affiliate-card {
            background: #ffffff;
            border-radius: 20px;
            padding: 24px 20px 20px;
            box-shadow: 0 6px 20px -8px rgba(0, 0, 0, 0.07);
            border: 1px solid #eaf0f6;
            transition: all 0.25s ease;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .affiliate-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 16px 36px -12px rgba(0, 0, 0, 0.12);
            border-color: #c9d9ec;
        }

        .affiliate-card .card-badge {
            position: absolute;
            top: 14px;
            right: 14px;
            background: #eef7ff;
            color: #1a5fb0;
            font-size: 10px;
            font-weight: 700;
            text-transform: uppercase;
            padding: 3px 12px;
            border-radius: 40px;
            letter-spacing: 0.4px;
            border: 1px solid #d4e3f7;
        }

        .affiliate-card .card-icon {
            font-size: 34px;
            margin-bottom: 6px;
        }

        .affiliate-card h3 {
            font-size: 18px;
            font-weight: 700;
            color: #0b1f35;
            margin-bottom: 4px;
        }

        .affiliate-card .rating {
            font-size: 13px;
            color: #f59e0b;
            margin-bottom: 8px;
            letter-spacing: 1px;
        }

        .affiliate-card .description {
            font-size: 14px;
            line-height: 1.6;
            color: #3d5672;
            margin-bottom: 14px;
            flex-grow: 1;
        }

        .affiliate-card .features {
            list-style: none;
            padding: 0;
            margin: 0 0 16px 0;
        }

        .affiliate-card .features li {
            font-size: 13px;
            color: #2a4563;
            padding: 4px 0 4px 24px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="%232a7de1" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>') left center no-repeat;
            background-size: 14px;
        }

        .affiliate-card .btn-link {
            display: inline-block;
            background: #1a5fb0;
            color: #fff;
            font-weight: 600;
            font-size: 15px;
            padding: 12px 20px;
            border-radius: 60px;
            text-decoration: none;
            text-align: center;
            transition: all 0.2s ease;
            box-shadow: 0 6px 16px -6px rgba(26, 95, 176, 0.3);
            width: 100%;
        }

        .affiliate-card .btn-link:hover {
            background: #0f4a8f;
            transform: scale(1.02);
        }

        .affiliate-card .btn-link .small-note {
            display: block;
            font-weight: 400;
            font-size: 11px;
            opacity: 0.8;
            margin-top: 2px;
        }

        /* --- RECOMMENDED CARD --- */
        .affiliate-card.recommended {
            border: 2px solid #2a7de1;
            background: #f8fbff;
        }

        .affiliate-card.recommended .card-badge {
            background: #2a7de1;
            color: #fff;
            border-color: #2a7de1;
        }

        /* --- DISCLAIMER --- */
        .disclaimer {
            background: #f1f5f9;
            border-radius: 16px;
            padding: 20px 24px;
            margin: 40px 0 20px;
            border-left: 5px solid #94a3b8;
            color: #334155;
            font-size: 14px;
            line-height: 1.7;
        }

        .disclaimer strong {
            color: #0b1f35;
        }

        /* --- FOOTER --- */
        .footer {
            text-align: center;
            padding: 30px 0 16px;
            color: #94a3b8;
            font-size: 14px;
            border-top: 1px solid #e2e8f0;
            margin-top: 20px;
        }

        .footer a {
            color: #1a5fb0;
            text-decoration: none;
        }

        .footer a:hover {
            text-decoration: underline;
        }

        /* ===================== RESPONSIVE ===================== */
        @media (max-width: 820px) {
            .menu-toggle {
                display: flex;
            }

            .nav-menu {
                display: none;
            }

            .header {
                padding: 16px 20px;
                border-radius: 16px;
                top: 10px;
            }

            .header .logo {
                font-size: 17px;
            }

            .section-title {
                font-size: 22px;
                padding-left: 14px;
            }

            .card-grid {
                grid-template-columns: 1fr 1fr;
                gap: 16px;
            }
        }

        @media (max-width: 560px) {
            .container {
                padding: 12px;
            }

            .header {
                padding: 14px 16px;
                border-radius: 14px;
                top: 8px;
            }

            .header .logo {
                font-size: 15px;
            }
            .header .logo span {
                font-size: 22px;
            }

            .card-grid {
                grid-template-columns: 1fr;
                gap: 14px;
            }

            .affiliate-card {
                padding: 18px 16px 16px;
            }

            .section-title {
                font-size: 20px;
                margin-top: 32px;
            }

            .section-desc {
                font-size: 14px;
                padding-left: 16px;
            }

            .disclaimer {
                padding: 16px 18px;
                font-size: 13px;
            }

            .nav-menu.mobile-open a {
                font-size: 15px;
                padding: 10px;
            }
        }

        @media (max-width: 380px) {
            .header .logo {
                font-size: 13px;
            }
            .affiliate-card h3 {
                font-size: 16px;
            }
            .affiliate-card .btn-link {
                font-size: 14px;
                padding: 10px 16px;
            }
        }
    </style>
</head>
<body>

    <div class="container">

        <!-- ===================== HEADER WITH MENU ===================== -->
        <header class="header" id="top">
            <div class="logo">
                <span>🚀</span> My Recommendations
            </div>

            <!-- Hamburger Button -->
            <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu">
                <span class="bar"></span>
                <span class="bar"></span>
                <span class="bar"></span>
            </button>

            <!-- Navigation Menu -->
            <nav class="nav-menu" id="navMenu">
                <a href="#finance" class="active">💰 Finance & Crypto</a>
                <a href="#business">📈 Business & Marketing</a>
                <a href="#learning">📚 Learning & Growth</a>
                <a href="#hosting">🌐 Hosting & Domains</a>
            </nav>
        </header>

        <!-- ============================================================ -->
        <!--                   SECTION 1: FINANCE & CRYPTO                   -->
        <!-- ============================================================ -->
        <section class="section" id="finance">
            <h2 class="section-title">💰 Finance & Crypto</h2>
            <p class="section-desc">Secure platforms I use for trading, investing, and managing crypto.</p>

            <div class="card-grid">

                <!-- Bitget -->
                <div class="affiliate-card recommended">
                    <span class="card-badge">⭐ Top Pick</span>
                    <div class="card-icon">📊</div>
                    <h3>Bitget</h3>
                    <div class="rating">★★★★☆</div>
                    <p class="description">A leading crypto exchange with spot, futures, and copy trading features.</p>
                    <ul class="features">
                        <li>Low trading fees</li>
                        <li>Copy trading for beginners</li>
                        <li>Unified trading account</li>
                    </ul>
                    <a href="https://www.bitget.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Join Bitget
                        <span class="small-note">Sign up bonus available</span>
                    </a>
                </div>

                <!-- Binance -->
                <div class="affiliate-card">
                    <span class="card-badge">🪙 Popular</span>
                    <div class="card-icon">🪙</div>
                    <h3>Binance</h3>
                    <div class="rating">★★★★★</div>
                    <p class="description">The world's largest crypto exchange with hundreds of coins and advanced features.</p>
                    <ul class="features">
                        <li>500+ cryptocurrencies</li>
                        <li>Staking & earning</li>
                        <li>NFT marketplace</li>
                    </ul>
                    <a href="https://www.binance.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Explore Binance
                        <span class="small-note">Wide variety of coins</span>
                    </a>
                </div>

                <!-- MEXC -->
                <div class="affiliate-card">
                    <span class="card-badge">🚀 Low Fees</span>
                    <div class="card-icon">⚡</div>
                    <h3>MEXC</h3>
                    <div class="rating">★★★★☆</div>
                    <p class="description">Lowest trading fees with a wide range of altcoins and futures trading.</p>
                    <ul class="features">
                        <li>0% maker fees</li>
                        <li>1000+ trading pairs</li>
                        <li>High leverage options</li>
                    </ul>
                    <a href="https://www.mexc.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Trade on MEXC
                        <span class="small-note">Lowest fees available</span>
                    </a>
                </div>

                <!-- TradingView -->
                <div class="affiliate-card">
                    <span class="card-badge">📈 Charts</span>
                    <div class="card-icon">📈</div>
                    <h3>TradingView</h3>
                    <div class="rating">★★★★★</div>
                    <p class="description">Professional charting platform used by millions of traders worldwide.</p>
                    <ul class="features">
                        <li>Advanced charting tools</li>
                        <li>Real-time data</li>
                        <li>Social trading community</li>
                    </ul>
                    <a href="https://www.tradingview.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Start Charting
                        <span class="small-note">Free version available</span>
                    </a>
                </div>

                <!-- Pocket Option -->
                <div class="affiliate-card">
                    <span class="card-badge">📊 Binary</span>
                    <div class="card-icon">📊</div>
                    <h3>Pocket Option</h3>
                    <div class="rating">★★★☆☆</div>
                    <p class="description">Binary options trading platform with a user-friendly interface and demo account.</p>
                    <ul class="features">
                        <li>Low minimum deposit</li>
                        <li>Free demo account</li>
                        <li>Quick withdrawals</li>
                    </ul>
                    <a href="https://pocketoption.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Try Pocket Option
                        <span class="small-note">Demo account available</span>
                    </a>
                </div>

            </div>
        </section>

        <!-- ============================================================ -->
        <!--               SECTION 2: BUSINESS & MARKETING                  -->
        <!-- ============================================================ -->
        <section class="section" id="business">
            <h2 class="section-title">📈 Business & Marketing Tools</h2>
            <p class="section-desc">Essential tools I use to run and grow my online business.</p>

            <div class="card-grid">

                <!-- Google Workspace -->
                <div class="affiliate-card recommended">
                    <span class="card-badge">⭐ Essential</span>
                    <div class="card-icon">📧</div>
                    <h3>Google Workspace</h3>
                    <div class="rating">★★★★★</div>
                    <p class="description">Professional email, cloud storage, and collaboration tools for your business.</p>
                    <ul class="features">
                        <li>Custom business email</li>
                        <li>30GB+ cloud storage</li>
                        <li>Google Meet & Calendar</li>
                    </ul>
                    <a href="https://workspace.google.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Start Free Trial
                        <span class="small-note">14-day free trial</span>
                    </a>
                </div>

                <!-- Canva Pro -->
                <div class="affiliate-card">
                    <span class="card-badge">🎨 Design</span>
                    <div class="card-icon">🎨</div>
                    <h3>Canva Pro</h3>
                    <div class="rating">★★★★★</div>
                    <p class="description">Create stunning graphics, social media posts, and branding materials in minutes.</p>
                    <ul class="features">
                        <li>100M+ premium assets</li>
                        <li>Background remover</li>
                        <li>Brand kit & templates</li>
                    </ul>
                    <a href="https://www.canva.com/pro/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Try Canva Pro
                        <span class="small-note">Free version also available</span>
                    </a>
                </div>

                <!-- Bitly -->
                <div class="affiliate-card">
                    <span class="card-badge">🔗 Links</span>
                    <div class="card-icon">🔗</div>
                    <h3>Bitly</h3>
                    <div class="rating">★★★★☆</div>
                    <p class="description">Shorten, manage, and track your links with powerful analytics and branding features.</p>
                    <ul class="features">
                        <li>Custom branded links</li>
                        <li>Click analytics</li>
                        <li>QR codes included</li>
                    </ul>
                    <a href="https://bitly.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Start Using Bitly
                        <span class="small-note">Free plan available</span>
                    </a>
                </div>

            </div>
        </section>

        <!-- ============================================================ -->
        <!--                  SECTION 3: LEARNING & GROWTH                  -->
        <!-- ============================================================ -->
        <section class="section" id="learning">
            <h2 class="section-title">📚 Learning & Growth</h2>
            <p class="section-desc">Resources to help you level up your skills and knowledge.</p>

            <div class="card-grid">

                <!-- Udemy -->
                <div class="affiliate-card recommended">
                    <span class="card-badge">⭐ Best Value</span>
                    <div class="card-icon">📖</div>
                    <h3>Udemy</h3>
                    <div class="rating">★★★★☆</div>
                    <p class="description">Thousands of affordable courses on business, tech, marketing, and more.</p>
                    <ul class="features">
                        <li>200,000+ courses</li>
                        <li>Lifetime access</li>
                        <li>Frequent sales (70% off)</li>
                    </ul>
                    <a href="https://www.udemy.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Browse Courses
                        <span class="small-note">Start learning today</span>
                    </a>
                </div>

                <!-- Coursera -->
                <div class="affiliate-card">
                    <span class="card-badge">🎓 Certificates</span>
                    <div class="card-icon">🎓</div>
                    <h3>Coursera</h3>
                    <div class="rating">★★★★★</div>
                    <p class="description">Get accredited certificates from top universities and companies worldwide.</p>
                    <ul class="features">
                        <li>University-backed courses</li>
                        <li>Professional certificates</li>
                        <li>Financial aid available</li>
                    </ul>
                    <a href="https://www.coursera.org/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Join Coursera
                        <span class="small-note">7-day free trial</span>
                    </a>
                </div>

            </div>
        </section>

        <!-- ============================================================ -->
        <!--                 SECTION 4: WEB HOSTING & DOMAINS               -->
        <!-- ============================================================ -->
        <section class="section" id="hosting">
            <h2 class="section-title">🌐 Web Hosting & Domains</h2>
            <p class="section-desc">Reliable hosting providers I recommend for blogs and websites.</p>

            <div class="card-grid">

                <!-- Hostinger -->
                <div class="affiliate-card recommended">
                    <span class="card-badge">⭐ Best Value</span>
                    <div class="card-icon">🚀</div>
                    <h3>Hostinger</h3>
                    <div class="rating">★★★★★</div>
                    <p class="description">Fast, affordable hosting with excellent customer support and free domain.</p>
                    <ul class="features">
                        <li>Starting at $2.99/month</li>
                        <li>Free SSL & domain</li>
                        <li>24/7 support</li>
                    </ul>
                    <a href="https://www.hostinger.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Get Hostinger
                        <span class="small-note">Best value hosting</span>
                    </a>
                </div>

                <!-- Namecheap -->
                <div class="affiliate-card">
                    <span class="card-badge">📛 Domains</span>
                    <div class="card-icon">📌</div>
                    <h3>Namecheap</h3>
                    <div class="rating">★★★★☆</div>
                    <p class="description">Affordable domain registration with free privacy protection included.</p>
                    <ul class="features">
                        <li>Domains from $5.98/year</li>
                        <li>Free WhoisGuard privacy</li>
                        <li>Easy management</li>
                    </ul>
                    <a href="https://www.namecheap.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Search Domains
                        <span class="small-note">Free privacy included</span>
                    </a>
                </div>

                <!-- GoDaddy -->
                <div class="affiliate-card">
                    <span class="card-badge">🌍 Global</span>
                    <div class="card-icon">🌍</div>
                    <h3>GoDaddy</h3>
                    <div class="rating">★★★☆☆</div>
                    <p class="description">One of the world's largest domain registrars with hosting and website builder.</p>
                    <ul class="features">
                        <li>Domains & hosting</li>
                        <li>Website builder included</li>
                        <li>24/7 phone support</li>
                    </ul>
                    <a href="https://www.godaddy.com/" target="_blank" rel="noopener noreferrer" class="btn-link">
                        🔗 Get GoDaddy
                        <span class="small-note">Global provider</span>
                    </a>
                </div>

            </div>
        </section>

        <!-- ===================== DISCLAIMER ===================== -->
        <div class="disclaimer">
            <strong>💡 Disclaimer:</strong>
            Some of the links on this page are affiliate links. This means I may earn a small commission at <strong>no extra cost to you</strong> if you make a purchase. I only recommend products and tools that I personally use and trust.
        </div>

        <!-- ===================== FOOTER ===================== -->
        <div class="footer">
            <p>
                &copy; 2026 YourSiteName &bull; Built with ❤️ &bull;
                <a href="#">Privacy Policy</a> &bull;
                <a href="#">Contact</a>
            </p>
        </div>

    </div>

    <!-- ===================== JAVASCRIPT FOR MENU ===================== -->
    <script>
        const menuToggle = document.getElementById('menuToggle');
        const navMenu = document.getElementById('navMenu');

        menuToggle.addEventListener('click', function() {
            this.classList.toggle('active');
            navMenu.classList.toggle('mobile-open');
        });

        // Close menu when a link is clicked (for better UX on mobile)
        document.querySelectorAll('.nav-menu a').forEach(link => {
            link.addEventListener('click', () => {
                menuToggle.classList.remove('active');
                navMenu.classList.remove('mobile-open');
            });
        });

        // Highlight active section while scrolling
        const sections = document.querySelectorAll('.section');
        const navLinks = document.querySelectorAll('.nav-menu a');

        window.addEventListener('scroll', () => {
            let current = 'finance';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 120;
                if (window.scrollY >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });
    </script>

</body>
</html>
