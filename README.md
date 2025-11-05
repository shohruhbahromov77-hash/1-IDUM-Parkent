<!DOCTYPE html><html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Maktab Sayti</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f4f6f9;
    }
    header {
      background: #0057ff;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      background: #003ba3;
      padding: 10px;
      text-align: center;
    }
    nav a {
      color: #fff;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    .hero {
      background: url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c') no-repeat center/cover;
      height: 300px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 32px;
      font-weight: bold;
      text-shadow: 2px 2px 5px black;
    }
    .container {
      padding: 30px;
      max-width: 1200px;
      margin: auto;
    }
    .card {
      background: white;
      padding: 20px;
      border-radius: 10px;
      margin-bottom: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    footer {
      background: #002b70;
      color: white;
      padding: 15px;
      text-align: center;
      margin-top: 30px;
    }
  </style>
</head>
<body>
  <header>
    <h1>🏫 1-IDUM RASMIY SAYTI</h1>
    <p>Parkent — ilm maskani!</p>
  </header>  <nav>
    <a href="#">Bosh sahifa</a>
    <a href="#">Maktab haqida</a>
    <a href="#">O'qituvchilar</a>
    <a href="#">O'quvchilar</a>
    <a href="#">Olimpiada natijalari</a>
    <a href="#">Yangiliklar</a>
    <a href="#">Foto Galereya</a>
    <a href="#">Bog'lanish</a>
  </nav>  <div class="hero">Sifatli ta'lim — bizning maqsad!</div>  <div class="container">
    <div class="card">
      <h2>🏆 Maktab yutuqlari</h2>
      <p>1-IDUM o'quvchilari Respublika va Xalqaro olimpiadalarda yuqori natijalarga erishmoqda.</p>
      <canvas id="statsChart" width="400" height="200"></canvas>
    </div><div class="card">
  <h2>🎞 Foto / Video Galereya</h2>
  <div class="slider">(Bu yerga rasm va video slider qo'yasiz)</div>
</div>

<div class="card">
  <h2>📜 101 yillik tarix</h2>
  <p>1-IDUM — 101 yillik tarixga ega bo'lgan bilim maskani.</p>
</div>

<div class="card">
  <h2>🗺 3D Maktab Xarita</h2>
  <p>Tez orada bu yerda maktabning 3D ko'rinishi bo'ladi.</p>
</div>

  </div>  <footer>
    <p>📞 Tel: +998 94 059 19 90 | 📍 Manzil: Toshkent viloyati, Parkent tumani</p>
    <p>© 2025 1-son maktab. Barcha huquqlar himoyalangan.</p>
  </footer>
  <script>
    // Animatsiya
    document.querySelector('.hero').style.transition = '0.8s';
    window.onload = () => {
      document.querySelector('.hero').style.opacity = '1';
      document.querySelector('.hero').style.transform = 'scale(1)';
    };// Fake slider auto text change
const slider = document.querySelector('.slider');
const slides = ['Maktab hayoti', 'Tadbirlar', 'Olimpiada g‘oliblari'];
let index = 0;
setInterval(() => {
  slider.innerHTML = `<h3>${slides[index]}</h3>`;
  index = (index + 1) % slides.length;
}, 2000);

// Statistik grafik (demo raqamlar)
const canvas = document.getElementById('statsChart');
const ctx = canvas.getContext('2d');
const values = [80, 95, 120, 140, 180];
ctx.beginPath();
values.forEach((v, i) => {
  ctx.lineTo(i * 80, 200 - v);
});
ctx.stroke();

  </script>
</body>
</html>
