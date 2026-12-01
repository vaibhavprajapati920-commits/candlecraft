
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CandleCraft | Light The Luxury</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#090909;color:#f5f0e7;font-family:Georgia,serif}
header{padding:22px 7%;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #302719}
.logo{font-size:25px;letter-spacing:3px;color:#d6b36a}
nav a{color:#eee;text-decoration:none;margin-left:20px;font-size:13px}
.hero{text-align:center;padding:100px 20px 110px;background:linear-gradient(90deg,#090909dd,#09090977),url('https://images.unsplash.com/photo-1602874801007-bd458bb1b8b6?w=1400') center/cover}
.hero p{color:#d6b36a;letter-spacing:5px;font-size:12px}
h1{font-size:clamp(42px,8vw,75px);margin:25px 0}
.hero h2{font-size:17px;font-weight:normal;color:#ddd}
.btn{display:inline-block;margin-top:30px;padding:14px 30px;background:#c9a45c;color:#111;text-decoration:none;letter-spacing:2px;font-size:12px}
section{padding:75px 7%;text-align:center}
.tag{color:#c9a45c;letter-spacing:4px;font-size:12px}
h2{font-size:34px;margin:16px 0 35px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:28px}
.product{background:#151310;padding:15px;border:1px solid #382e1d}
.product img{width:100%;height:260px;object-fit:cover}
.product h3{margin:17px 0 8px}
.price{color:#d6b36a}
.product button{margin:15px 0 8px;padding:12px 20px;background:#c9a45c;border:0;cursor:pointer}
.about{background:#151310}
.about p{max-width:600px;margin:auto;line-height:1.9;color:#ccc}
footer{padding:35px;text-align:center;border-top:1px solid #302719;color:#c9a45c}
#count{color:#d6b36a}
</style>
</head>
<body>
<header>
<div class="logo">CANDLECRAFT.</div>
<nav>
<a href="#home">HOME</a>
<a href="#collection">COLLECTION</a>
<a href="#about">ABOUT</a>
<a href="#contact">CONTACT</a>
</nav>
</header>

<div class="hero" id="home">
<p>THE ART OF LUXURY</p>
<h1>Light The Luxury.</h1>
<h2>Discover fragrances that define elegance.</h2>
<a href="#collection" class="btn">EXPLORE COLLECTION</a>
</div>

<section id="collection">
<div class="tag">OUR SIGNATURE</div>
<h2>Premium Collection</h2>
<div class="products">
<div class="product">
<img src="https://images.unsplash.com/photo-1603006905003-be475563bc59?w=600" alt="Luxury candle">
<h3>Golden Vanilla</h3>
<p class="price">₹499</p>
<button onclick="add('Golden Vanilla')">ADD TO BAG</button>
</div>
<div class="product">
<img src="https://images.unsplash.com/photo-1603905179139-6f2c4a2a3d1c?w=600" alt="Scented candle">
<h3>Midnight Oud</h3>
<p class="price">₹699</p>
<button onclick="add('Midnight Oud')">ADD TO BAG</button>
</div>
<div class="product">
<img src="https://images.unsplash.com/photo-1602523961358-f9f03dd557db?w=600" alt="Premium candle">
<h3>Velvet Rose</h3>
<p class="price">₹599</p>
<button onclick="add('Velvet Rose')">ADD TO BAG</button>
</div>
</div>
<p style="margin-top:30px">Your Bag: <span id="count">0</span> items</p>
</section>

<section class="about" id="about">
<div class="tag">OUR STORY</div>
<h2>More Than A Candle.</h2>
<p>CandleCraft brings together beautiful fragrances and timeless elegance. Every moment deserves a little luxury. Discover a world of warmth, beauty and sophistication.</p>
</section>

<section id="contact">
<div class="tag">GET IN TOUCH</div>
<h2>Experience The Luxury.</h2>
<p>For product enquiries and collaborations, contact us.</p>
</section>

<footer>
<p>CANDLECRAFT.</p>
<p style="margin-top:12px">LIGHT THE LUXURY.</p>
<p style="margin-top:20px;font-size:11px">© 2026 CandleCraft. All Rights Reserved.</p>
</footer>

<script>
let bag=0;
function add(name){
bag++;
document.getElementById('count').textContent=bag;
alert(name+' added to your bag!');
}
</script>
</body>
</html>
