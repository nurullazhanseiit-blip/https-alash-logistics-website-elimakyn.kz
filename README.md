# https-alash-logistics-website-elimakyn.kz
<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alash Logistics — Халықаралық жүк тасымалы</title>
    <style>
        :root {
            --primary: #1b4332;
            --secondary: #2d6a4f;
            --accent: #d4a373;
            --bg-light: #f4f6f4;
            --text-dark: #1f2937;
            --white: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Header */
        header {
            background-color: var(--primary);
            color: var(--white);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--accent);
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: var(--white);
            padding: 4rem 5%;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.1rem;
            max-width: 700px;
            margin: 0 auto 2rem;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            background-color: var(--accent);
            color: var(--text-dark);
            padding: 12px 28px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;
            transition: transform 0.2s, background 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background-color: #e0b386;
            transform: translateY(-2px);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 3rem 5%;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 2rem;
        }

        /* Calculator & Map Grid */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            align-items: start;
        }

        @media (max-width: 900px) {
            .main-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Card Style */
        .card {
            background: var(--white);
            padding: 2rem;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.06);
        }

        /* Map Box */
        .map-container img {
            width: 100%;
            height: auto;
            border-radius: 8px;
            border: 1px solid #ddd;
        }

        .map-caption {
            margin-top: 10px;
            font-size: 0.9rem;
            color: #666;
            text-align: center;
        }

        /* Form Elements */
        .form-group {
            margin-bottom: 1.2rem;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--primary);
        }

        select, input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 1rem;
        }

        /* Result Box */
        .result-box {
            margin-top: 1.5rem;
            padding: 1.5rem;
            background-color: #eef5f0;
            border-left: 5px solid var(--secondary);
            border-radius: 6px;
            display: none;
        }

        .result-box h3 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .price-tag {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--secondary);
            margin: 10px 0;
        }

        /* Routes Table */
        .routes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .route-item {
            background: var(--white);
            padding: 1.5rem;
            border-radius: 10px;
            border-top: 4px solid var(--secondary);
            box-shadow: 0 2px 10px rgba(0,0,0,0.04);
        }

        .route-item h4 {
            color: var(--primary);
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }

        .route-item p {
            font-size: 0.9rem;
            color: #555;
        }

        /* Contact Section */
        .contact-section {
            background-color: var(--white);
            padding: 3rem 5%;
            margin-top: 3rem;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .contact-card {
            background: var(--bg-light);
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
        }

        .contact-card h4 {
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .contact-card a {
            color: var(--secondary);
            text-decoration: none;
            font-weight: bold;
            word-break: break-all;
        }

        .contact-card a:hover {
            text-decoration: underline;
        }

        /* Footer */
        footer {
            background-color: var(--primary);
            color: var(--white);
            text-align: center;
            padding: 2rem 5%;
            margin-top: 2rem;
        }

        footer p {
            font-size: 0.9rem;
            opacity: 0.85;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">ALASH <span>LOGISTICS</span></div>
        <nav>
            <a href="#calculator">Калькулятор</a>
            <a href="#routes">Бағыттар</a>
            <a href="#contacts">Байланыс</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Қазақстаннан әлемнің 11 қаласына тиімді жүк тасымалы</h1>
        <p>Бағытты, көлік түрін және жүк параметрін бір жерден таңдап, тасымалдау құны мен мерзімін алдын ала есептеңіз.</p>
        <a href="#calculator" class="btn">Шығынды есептеу</a>
    </section>

    <div class="container" id="calculator">
        <h2 class="section-title">Бағыт картасы және Шығын калькуляторы</h2>
        
        <div class="main-grid">
            <!-- Карта бөлімі -->
            <div class="card map-container">
                <h3 style="margin-bottom: 1rem; color: var(--primary);">Тасымалдау географиясы</h3>
                <!-- Суретті осы папкаға map.png деген атпен сақтаңыз -->
                <img src="map.png" alt="Alash Logistics бағыттар картасы">
                <p class="map-caption">Қазақстан (3 жүк хабы) → Орталық Азия, Қытай, Таяу Шығыс және Азия бағыттары</p>
            </div>

            <!-- Калькулятор бөлімі -->
            <div class="card">
                <h3 style="margin-bottom: 1rem; color: var(--primary);">Алдын ала құнды есептеу</h3>
                
                <div class="form-group">
                    <label for="destination">Баратын қала (Қазақстаннан):</label>
                    <select id="destination">
                        <option value="tashkent">Ташкент (Өзбекстан)</option>
                        <option value="bishkek">Бішкек (Қырғызстан)</option>
                        <option value="dushanbe">Душанбе (Тәжікстан)</option>
                        <option value="urumqi">Үрімші (Қытай)</option>
                        <option value="beijing">Бейжің (Қытай)</option>
                        <option value="shanghai">Шанхай (Қытай)</option>
                        <option value="istanbul">Ыстамбұл (Түркия)</option>
                        <option value="dubai">Дубай (БАӘ)</option>
                        <option value="delhi">Дели (Үндістан)</option>
                        <option value="bangkok">Бангкок (Таиланд)</option>
                        <option value="seoul">Сеул (Оңтүстік Корея)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="transport">Көлік түрі:</label>
                    <select id="transport">
                        <option value="auto">Автокөлік (Фура / Газель)</option>
                        <option value="rail">Теміржол (Контейнер / Вагон)</option>
                        <option value="air">Әуе тасымалы (Экспресс)</option>
                        <option value="multimodal">Мультимодальды (Аралас)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="cargoType">Жүк түрі:</label>
                    <select id="cargoType">
                        <option value="standard">Стандартты жүк (Қораптар, паллеттер)</option>
                        <option value="fragile">Сынғыш / Бағалы тауар</option>
                        <option value="temp">Температуралық режим (Рефрижератор)</option>
                        <option value="oversized">Ірі габаритті жүк</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="weight">Жүк салмағы (кг):</label>
                    <input type="number" id="weight" placeholder="Мысалы: 500" min="1" value="100">
                </div>

                <button class="btn" style="width: 100%;" onclick="calculateCost()">Есептеу</button>

                <div class="result-box" id="resultBox">
                    <h3 id="resRoute">Бағыт нәтижесі</h3>
                    <p id="resDetails"></p>
                    <div class="price-tag" id="resPrice">$0</div>
                    <p style="font-size: 0.85rem; color: #555;">* Бұл шамамен алынған алдын ала баға. Нақты есептеу үшін менеджерге хабарласыңыз.</p>
                    <a id="waOrderBtn" href="#" target="_blank" class="btn" style="margin-top: 10px; background: #25D366; color: white;">WhatsApp арқылы тапсырыс беру</a>
                </div>
            </div>
        </div>
    </div>

    <!-- Бағыттар тізімі -->
    <div class="container" id="routes">
        <h2 class="section-title">Негізгі халықаралық бағыттар</h2>
        <div class="routes-grid">
            <div class="route-item">
                <h4>Орталық Азия</h4>
                <p><strong>Қалалар:</strong> Ташкент, Бішкек, Душанбе</p>
                <p><strong>Көлік:</strong> Авто, Теміржол</p>
                <p><strong>Мерзімі:</strong> 2–5 күн</p>
            </div>
            <div class="route-item">
                <h4>Қытай Халық Республикасы</h4>
                <p><strong>Қалалар:</strong> Үрімші, Бейжің, Шанхай</p>
                <p><strong>Көлік:</strong> Авто, Теміржол, Әуе</p>
                <p><strong>Мерзімі:</strong> 4–14 күн</p>
            </div>
            <div class="route-item">
                <h4>Түркия және Таяу Шығыс</h4>
                <p><strong>Қалалар:</strong> Ыстамбұл, Дубай</p>
                <p><strong>Көлік:</strong> Әуе, Авто, Мультимодальды</p>
                <p><strong>Мерзімі:</strong> 3–15 күн</p>
            </div>
            <div class="route-item">
                <h4>Оңтүстік және Шығыс Азия</h4>
                <p><strong>Қалалар:</strong> Дели, Бангкок, Сеул</p>
                <p><strong>Көлік:</strong> Әуе, Мультимодальды</p>
                <p><strong>Мерзімі:</strong> 3–18 күн</p>
            </div>
        </div>
    </div>

    <!-- Байланыс бөлімі -->
    <section class="contact-section" id="contacts">
        <h2 class="section-title">Бізбен байланысыңыз</h2>
        <div class="contact-grid">
            <div class="contact-card">
                <h4>📞 Қоңырау шалу</h4>
                <a href="tel:+77081894847">+7 708 189 48 47</a>
            </div>
            <div class="contact-card">
                <h4>💬 WhatsApp</h4>
                <a href="https://wa.me/77081894847" target="_blank">+7 708 189 48 47</a>
            </div>
            <div class="contact-card">
                <h4>✈️ Telegram</h4>
                <a href="https://t.me/xn0tb" target="_blank">@xn0tb (+7 708 189 48 47)</a>
            </div>
            <div class="contact-card">
                <h4>✉️ Электрондық пошта</h4>
                <a href="mailto:nurullazhanseiit@gmail.com">nurullazhanseiit@gmail.com</a>
            </div>
        </div>
    </section>

    <footer>
        <p>© 2026 Alash Logistics. Барлық құқықтар қорғалған. Авторлық құқық заңмен қорғалады.</p>
    </footer>

    <script>
        const cityRates = {
            bishkek: { name: "Бішкек", base: 0.4, days: "1-2 күн" },
            tashkent: { name: "Ташкент", base: 0.5, days: "2-4 күн" },
            dushanbe: { name: "Душанбе", base: 0.7, days: "3-5 күн" },
            urumqi: { name: "Үрімші", base: 0.8, days: "3-6 күн" },
            beijing: { name: "Бейжің", base: 1.4, days: "7-12 күн" },
            shanghai: { name: "Шанхай", base: 1.6, days: "8-14 күн" },
            istanbul: { name: "Ыстамбұл", base: 1.8, days: "7-14 күн" },
            dubai: { name: "Дубай", base: 2.1, days: "5-12 күн" },
            delhi: { name: "Дели", base: 2.2, days: "6-14 күн" },
            bangkok: { name: "Бангкок", base: 2.5, days: "7-16 күн" },
            seoul: { name: "Сеул", base: 2.4, days: "5-14 күн" }
        };

        const transportMultiplier = {
            auto: { name: "Автокөлік", mult: 1.0 },
            rail: { name: "Теміржол", mult: 0.85 },
            air: { name: "Әуе тасымалы", mult: 2.8 },
            multimodal: { name: "Мультимодальды", mult: 1.2 }
        };

        const cargoMultiplier = {
            standard: 1.0,
            fragile: 1.25,
            temp: 1.4,
            oversized: 1.5
        };

        function calculateCost() {
            const destKey = document.getElementById('destination').value;
            const transKey = document.getElementById('transport').value;
            const cargoKey = document.getElementById('cargoType').value;
            const weight = parseFloat(document.getElementById('weight').value);

            if (!weight || weight <= 0) {
                alert("Жүк салмағын дұрыс енгізіңіз!");
                return;
            }

            const city = cityRates[destKey];
            const trans = transportMultiplier[transKey];
            const cargoMult = cargoMultiplier[cargoKey];

            // Есептеу формуласы: (Базалық тариф * салмақ * көлік * жүк түрі) + минималды рәсімдеу құны
            let total = (city.base * weight * trans.mult * cargoMult) + 35;
            total = Math.round(total);

            document.getElementById('resRoute').innerText = `Қазақстан → ${city.name}`;
            document.getElementById('resDetails').innerText = `Көлік: ${trans.name} | Салмағы: ${weight} кг | Болжамды мерзімі: ${city.days}`;
            document.getElementById('resPrice').innerText = `~$${total} USD`;

            const message = encodeURIComponent(`Сәлеметсіз бе! Alash Logistics сайтынан есептедім:\nБағыт: Қазақстан - ${city.name}\nКөлік: ${trans.name}\nСалмағы: ${weight} кг\nБолжамды баға: $${total}`);
            document.getElementById('waOrderBtn').href = `https://wa.me/77081894847?text=${message}`;

            document.getElementById('resultBox').style.display = 'block';
        }
    </script>
</body>
</html>
