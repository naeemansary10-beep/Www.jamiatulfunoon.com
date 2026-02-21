# Www.jamiatulfunoon.com
<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>جامعۃ الفنون الاسلامیہ - Mewat</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Aref+Ruqaa:wght@400;700&family=Noto+Nastaliq+Urdu:wght@400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- رنگوں کا خزانہ --- */
        :root {
            --c-blue: #1e3a8a;       /* گہرا نیلا */
            --c-sky: #0ea5e9;        /* آسمانی */
            --c-red: #e11d48;        /* لال */
            --c-yellow: #f59e0b;     /* پیلا */
            --c-green: #16a34a;      /* ہرا */
            --c-black: #0f172a;      /* کالا / ڈارک */
            --c-white: #ffffff;      /* سفید */
            --c-light-bg: #f8fafc;   /* ہلکا پس منظر */
            
            --font-urdu: 'Noto Nastaliq Urdu', serif;
            --font-deewani: 'Aref Ruqaa', serif;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--c-light-bg);
            color: var(--c-black);
            font-family: var(--font-urdu);
            line-height: 2.4;
            overflow-x: hidden;
        }

        h1, h2, h3, .deewani-text {
            font-family: var(--font-deewani);
            font-weight: 700;
        }

        /* --- ٹاپ بار (آسمانی اور کالا مکس) --- */
        .top-bar {
            background-color: var(--c-black);
            color: var(--c-white);
            padding: 10px 5%;
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 14px;
            border-bottom: 3px solid var(--c-sky);
        }

        .social-icons a {
            color: var(--c-white);
            margin-left: 15px;
            font-size: 18px;
            transition: 0.3s;
        }
        
        .social-icons a:hover { color: var(--c-yellow); transform: scale(1.2); }

        /* --- نیویگیشن اور بڑا لوگو --- */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
            background: var(--c-white);
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 5px solid var(--c-green);
        }

        /* مدرسے کا نام بطور لوگو (خط دیوانی میں بہت بڑا اور رنگین) */
        .logo-container {
            text-align: center;
            line-height: 1.1;
        }
        .logo-main {
            font-family: var(--font-deewani);
            font-size: 55px; /* بہت بڑا سائز */
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        .logo-main .w1 { color: var(--c-blue); }
        .logo-main .w2 { color: var(--c-red); }
        .logo-main .w3 { color: var(--c-green); }
        .logo-sub {
            font-family: var(--font-urdu);
            font-size: 16px;
            color: var(--c-yellow);
            background: var(--c-black);
            padding: 0 15px;
            border-radius: 20px;
            display: inline-block;
            margin-top: -10px;
        }

        .nav-links a {
            color: var(--c-black);
            text-decoration: none;
            margin-left: 20px;
            font-size: 18px;
            font-weight: bold;
            transition: 0.3s;
            padding: 5px 10px;
            border-radius: 5px;
        }

        .nav-links a:hover {
            background-color: var(--c-yellow);
            color: var(--c-black);
        }

        /* --- ہیرو سیکشن --- */
        .hero {
            background: linear-gradient(135deg, var(--c-blue), var(--c-sky));
            color: var(--c-white);
            padding: 80px 5%;
            text-align: center;
            position: relative;
            border-bottom: 10px solid var(--c-yellow);
        }

        .hero h1 {
            font-size: 4.5rem;
            margin-bottom: 20px;
            text-shadow: 3px 3px 5px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.4rem;
            max-width: 800px;
            margin: 0 auto 30px;
        }

        .btn-main {
            background-color: var(--c-red);
            color: var(--c-white);
            font-family: var(--font-urdu);
            font-size: 20px;
            padding: 12px 40px;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(225, 29, 72, 0.5);
            transition: 0.3s;
            text-decoration: none;
        }

        .btn-main:hover {
            background-color: var(--c-yellow);
            color: var(--c-black);
            transform: scale(1.05);
        }

        /* --- سیکشنز کی عمومی سیٹنگ --- */
        .section-padding { padding: 80px 5%; }
        .sec-title {
            text-align: center;
            font-size: 3.5rem;
            color: var(--c-blue);
            margin-bottom: 40px;
        }

        /* --- مستقبل اور ویژن (آسمانی اور سفید) --- */
        .vision-sec { background-color: var(--c-white); text-align: center; }
        .vision-box {
            border: 3px dashed var(--c-sky);
            padding: 40px;
            border-radius: 20px;
            background: #f0f9ff;
            font-size: 1.2rem;
        }

        /* --- اساتذہ سیکشن (کالا اور پیلا) --- */
        .teachers-sec { background-color: var(--c-black); color: var(--c-white); }
        .teachers-sec .sec-title { color: var(--c-yellow); }
        .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .t-card {
            background: #1e293b;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            border-bottom: 5px solid var(--c-green);
        }
        .t-card h3 { color: var(--c-sky); font-size: 2rem; margin-bottom: 10px;}

        /* --- نتائج تلاش کریں (ہرا اور سفید) --- */
        .results-sec { background-color: var(--c-green); color: white; text-align: center;}
        .results-sec .sec-title { color: var(--c-white); text-shadow: 2px 2px var(--c-black);}
        .search-form {
            background: white; padding: 20px; border-radius: 50px; display: inline-flex; width: 100%; max-width: 600px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        .search-form input {
            flex: 1; border: none; outline: none; font-family: var(--font-urdu); font-size: 18px; padding: 10px 20px;
        }
        .search-form button {
            background: var(--c-black); color: var(--c-yellow); border: none; padding: 10px 30px; border-radius: 40px; font-family: var(--font-urdu); font-size: 18px; cursor: pointer;
        }

        /* --- داخلہ فارم کیسے پُر کریں؟ --- */
        .admission-sec { background-color: var(--c-light-bg); }
        .step-box {
            background: var(--c-white); border-right: 8px solid var(--c-red); padding: 25px; margin-bottom: 20px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        .step-box h3 { font-family: var(--font-urdu); color: var(--c-red); font-size: 1.5rem; }

        /* --- شاہکار فوٹر --- */
        .footer { background-color: var(--c-black); color: var(--c-white); padding: 60px 5% 20px; border-top: 8px solid var(--c-blue); }
        .footer-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 40px; margin-bottom: 40px; }
        .footer-col h3 { color: var(--c-yellow); font-size: 2rem; margin-bottom: 20px; }
        .footer-col p, .footer-col li { font-size: 1.1rem; color: #cbd5e1; list-style: none;}
        .footer-col i { color: var(--c-sky); margin-left: 10px; }
        .copy-right { text-align: center; border-top: 1px solid #334155; padding-top: 20px; color: #94a3b8; }

        @media (max-width: 900px) {
            .nav-links { display: none; }
            .logo-main { font-size: 40px; }
            .hero h1 { font-size: 3rem; }
            .search-form { flex-direction: column; border-radius: 20px; }
            .search-form button { margin-top: 10px; }
        }
    </style>
</head>
<body>

    <div class="top-bar">
        <div class="social-icons">
            <a href="#"><i class="fab fa-facebook"></i></a>
            <a href="#"><i class="fab fa-youtube"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-whatsapp"></i></a>
        </div>
        <div dir="ltr">
            <i class="fas fa-envelope" style="color: var(--c-yellow);"></i> naeemansary10@gmail.com &nbsp; | &nbsp;
            <i class="fas fa-phone-alt" style="color: var(--c-sky);"></i> +91 98135 60731
        </div>
    </div>

    <nav class="navbar">
        <div class="logo-container">
            <div class="logo-main">
                <span class="w1">جامعۃ</span> <span class="w2">الفنون</span> <span class="w3">الاسلامیہ</span>
            </div>
            <div class="logo-sub">میوات الھند کا عظیم تعلیمی مرکز</div>
        </div>
        <div class="nav-links">
            <a href="#">ہوم</a>
            <a href="#mustaqbil">مستقبل کے عزائم</a>
            <a href="#asatiza">اساتذہ کرام</a>
            <a href="#nataij">نتائج</a>
            <a href="#dakhla">داخلہ فارم</a>
        </div>
    </nav>

    <section class="hero">
        <h1>علمِ دین اور جدید ٹیکنالوجی کا سنگم</h1>
        <p>ادبر، نوح کی سرزمین پر ایک ایسا ادارہ جہاں روایتی اسلامی تعلیمات کے ساتھ ساتھ گرافک ڈیزائننگ اور آئی ٹی سکلز کی بہترین تربیت فراہم کی جاتی ہے۔</p>
        <a href="#dakhla" class="btn-main"><i class="fas fa-user-graduate"></i> آن لائن داخلہ لیں</a>
    </section>

    <section id="mustaqbil" class="section-padding vision-sec">
        <h2 class="sec-title">مدرسے کا شاندار مستقبل</h2>
        <div class="vision-box">
            <p>یہ مدرسہ <strong>60x60 فٹ</strong> کے ایک انتہائی شاندار اور ہوادار رقبے پر تعمیر کیا جا رہا ہے۔ ہمارا ویژن یہ ہے کہ مستقبل میں یہ ادارہ نہ صرف حفاظ اور علماء پیدا کرے، بلکہ یہاں سے فارغ ہونے والے طلباء بہترین ویڈیو ایڈیٹرز، گرافک ڈیزائنرز اور آئی ٹی ایکسپرٹس بھی ہوں۔ ہم ایک ایسی لیب تیار کر رہے ہیں جہاں ہر طالب علم کو جدید کمپیوٹرز پر پریکٹیکل کام سکھایا جائے گا تاکہ وہ دنیا میں باوقار روزگار کما سکیں۔</p>
        </div>
    </section>

    <section id="asatiza" class="section-padding teachers-sec">
        <h2 class="sec-title">ہمارے قابلِ فخر اساتذہ</h2>
        <div class="grid-3">
            <div class="t-card">
                <h3>استادِ حدیث و تفسیر</h3>
                <p>مستند اور اعلیٰ تعلیم یافتہ علماء کرام جو طلباء کو قرآن و حدیث کی گہرائیوں سے روشناس کرواتے ہیں۔</p>
            </div>
            <div class="t-card" style="border-bottom-color: var(--c-sky);">
                <h3>ماہرِ تجوید و قراءت</h3>
                <p>عرب ممالک سے سند یافتہ قراء جو مخارج کی درستگی اور لحنِ قرآنی کی بہترین مشق کرواتے ہیں۔</p>
            </div>
            <div class="t-card" style="border-bottom-color: var(--c-red);">
                <h3>آئی ٹی اور گرافکس انسٹرکٹر</h3>
                <p>جدید دور کے پروفیشنلز جو طلباء کو عملی طور پر کمپیوٹر اور ڈیجیٹل سکلز کی ٹریننگ دیتے ہیں۔</p>
            </div>
        </div>
    </section>

    <section id="nataij" class="section-padding results-sec">
        <h2 class="sec-title">سالانہ نتائج تلاش کریں</h2>
        <p style="font-size: 1.3rem; margin-bottom: 20px;">اپنے بچے کا رول نمبر یا نام درج کر کے اس کی تعلیمی کارکردگی اور رزلٹ کارڈ دیکھیں۔</p>
        <div class="search-form">
            <input type="text" placeholder="طالب علم کا رول نمبر درج کریں...">
            <button>تلاش کریں <i class="fas fa-search"></i></button>
        </div>
    </section>

    <section id="dakhla" class="section-padding admission-sec">
        <h2 class="sec-title" style="color: var(--c-red);">داخلہ فارم پُر کرنے کا طریقہ</h2>
        <div style="max-width: 800px; margin: 0 auto;">
            <div class="step-box">
                <h3>مرحلہ 1: بنیادی معلومات</h3>
                <p>سب سے پہلے طالب علم کا مکمل نام، ولدیت اور تاریخ پیدائش بالکل درست درج کریں جیسے آدھار کارڈ پر لکھی ہو۔</p>
            </div>
            <div class="step-box" style="border-right-color: var(--c-blue);">
                <h3>مرحلہ 2: کورس کا انتخاب</h3>
                <p>اس بات کا انتخاب کریں کہ آپ حفظ، درسِ نظامی، یا جدید فنون (آئی ٹی کورس) میں داخلہ لینا چاہتے ہیں۔</p>
            </div>
            <div class="step-box" style="border-right-color: var(--c-green);">
                <h3>مرحلہ 3: رابطہ نمبر اور فیس</h3>
                <p>اپنا وہ واٹس ایپ نمبر درج کریں جو ہر وقت آن رہتا ہو، تاکہ مدرسے کی طرف سے تمام اطلاعات آپ کو بروقت مل سکیں۔</p>
            </div>
            <div style="text-align: center; margin-top: 30px;">
                <button class="btn-main" style="background-color: var(--c-blue);">فارم ڈاؤن لوڈ کریں</button>
            </div>
        </div>
    </section>

    <footer class="footer">
        <div class="footer-grid">
            <div class="footer-col">
                <h3 style="font-family: var(--font-deewani); font-size: 2.5rem;">جامعۃ الفنون الاسلامیہ</h3>
                <p>علم کی روشنی اور ہنر کی طاقت۔ ایک ادارہ جو آپ کے بچوں کے مستقبل کا ضامن ہے۔</p>
            </div>
            <div class="footer-col">
                <h3>روابط (سوشل میڈیا)</h3>
                <ul>
                    <li><i class="fab fa-facebook-square"></i> فیس بک پیج سے جڑیں</li>
                    <li><i class="fab fa-youtube"></i> یوٹیوب چینل سبسکرائب کریں</li>
                    <li><i class="fab fa-instagram"></i> انسٹاگرام پر فالو کریں</li>
                    <li><i class="fab fa-whatsapp"></i> واٹس ایپ چینل میں شامل ہوں</li>
                </ul>
            </div>
            <div class="footer-col">
                <h3>رابطہ کی تفصیلات</h3>
                <p><i class="fas fa-map-marker-alt"></i> <strong>پتہ:</strong> ادبر، نوح، میوات، ہریانہ، انڈیا</p>
                <p><i class="fas fa-phone"></i> <strong>فون:</strong> <span dir="ltr">98135 60731</span></p>
                <p><i class="fas fa-envelope"></i> <strong>ای میل:</strong> naeemansary10@gmail.com</p>
            </div>
        </div>
        <div class="copy-right">
            <p>تمام حقوق محفوظ ہیں © 2026 | جامعۃ الفنون الاسلامیہ میوات الھند</p>
        </div>
    </footer>

</body>
</html>
