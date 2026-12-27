
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SENSHI ONE</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090909;color:#fff;font-family:Tahoma,Arial,sans-serif}
header{padding:30px 22px;background:linear-gradient(135deg,#350707,#090909)}
.logo{font-size:30px;font-weight:900;color:#ff3030;letter-spacing:2px}
.tag{color:#aaa;font-size:11px;margin-top:8px;direction:ltr;text-align:right}
.container{padding:20px}
.hero{padding:24px;background:linear-gradient(135deg,#390909,#171010);border:1px solid #651717;border-radius:18px;margin-bottom:28px}
.hero h1{font-size:25px;line-height:1.9}
.hero p{font-size:13px;color:#ccc;line-height:2}
.red{color:#ff3434}
h2{font-size:19px;margin:25px 0 16px}
.categories{display:flex;gap:9px;overflow-x:auto;padding-bottom:8px}
.category{white-space:nowrap;background:#1c1c1c;border:1px solid #333;border-radius:20px;padding:11px 15px;font-size:12px;color:#ddd}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:13px}
.card{background:#171717;border:1px solid #303030;border-radius:15px;overflow:hidden}
.cover{height:110px;background:linear-gradient(135deg,#4c0909,#170909);display:flex;align-items:center;justify-content:center;font-size:39px}
.info{padding:12px}
.info h3{font-size:14px;line-height:1.8}
.info p{font-size:11px;color:#aaa;line-height:1.8}
.price{color:#ff4545;font-size:13px;font-weight:bold;margin:13px 0}
button{background:#d91e2b;color:white;border:0;border-radius:9px;padding:12px;width:100%;font-weight:bold;font-size:12px}
button:active{opacity:.7}
footer{text-align:center;padding:35px 15px;color:#777;font-size:11px;line-height:2}
</style>
</head>
<body>
<header>
<div class="logo">SENSHI ONE</div>
<div class="tag">MASTER YOUR MIND. MASTER YOUR LIFE.</div>
</header>

<main class="container">
<section class="hero">
<div class="red">WELCOME TO SENSHI ONE</div>
<h1>قدرت واقعی از <span class="red">ذهن تو</span> شروع می‌شود.</h1>
<p>یاد بگیر، رشد کن و نسخه قدرتمندتری از خودت بساز.</p>
</section>

<h2>دسته‌بندی آموزش‌ها</h2>
<div class="categories">
<div class="category">همه دوره‌ها</div>
<div class="category">ذهنیت</div>
<div class="category">تمرکز</div>
<div class="category">اعتمادبه‌نفس</div>
<div class="category">انضباط فردی</div>
</div>

<h2>دوره‌های آموزشی</h2>
<div class="cards">

<div class="card">
<div class="cover">🧠</div>
<div class="info">
<h3>قدرت ذهن و ذهنیت برنده</h3>
<p>ساخت طرز فکر قدرتمند</p>
<div class="price">100 Stars</div>
<button onclick="buy('قدرت ذهن و ذهنیت برنده')">مشاهده دوره</button>
</div>
</div>

<div class="card">
<div class="cover">🎯</div>
<div class="info">
<h3>تمرکز و انضباط فردی</h3>
<p>مدیریت زمان و عادت‌ها</p>
<div class="price">150 Stars</div>
<button onclick="buy('تمرکز و انضباط فردی')">مشاهده دوره</button>
</div>
</div>

<div class="card">
<div class="cover">🔥</div>
<div class="info">
<h3>اعتمادبه‌نفس</h3>
<p>ساخت شخصیت قدرتمند</p>
<div class="price">120 Stars</div>
<button onclick="buy('اعتمادبه‌نفس')">مشاهده دوره</button>
</div>
</div>

<div class="card">
<div class="cover">👑</div>
<div class="info">
<h3>رشد و توسعه فردی</h3>
<p>مسیر پیشرفت شخصی</p>
<div class="price">200 Stars</div>
<button onclick="buy('رشد و توسعه فردی')">مشاهده دوره</button>
</div>
</div>

</div>
</main>

<footer>
SENSHI ONE © 2026<br>
DISCIPLINE • POWER • MINDSET
</footer>

<script>
const tg=window.Telegram?.WebApp;
if(tg){
tg.ready();
tg.expand();
}

function buy(course){
const msg='دوره انتخابی: '+course+
'\nسیستم پرداخت به‌زودی فعال می‌شود.';
if(tg) tg.showAlert(msg);
else alert(msg);
}
</script>
</body>
</html>
