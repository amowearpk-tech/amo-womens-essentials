# amo-womens-essentials
Official website of AMO Women's Essentials - Online Shopping for Women
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AMO Women's Essentials | Elegance & Comfort</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #fff7fa;
      color: #222;
      padding-bottom: 40px;
    }
    header {
      background: #c2185b;
      color: #fff;
      padding: 18px;
      text-align: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    header h2 {
      margin: 0;
      font-size: 24px;
      letter-spacing: 1px;
    }
    .hero {
      padding: 40px 18px;
      text-align: center;
      background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%);
    }
    .hero h1 {
      margin: 0 0 10px;
      font-size: 26px;
      color: #880e4f;
    }
    .hero p {
      margin: 0;
      font-size: 15px;
      color: #4a148c;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
      padding: 20px;
      max-width: 1100px;
      margin: auto;
    }
    .card {
      background: #fff;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 3px 12px rgba(0,0,0,0.08);
      text-align: center;
      transition: transform 0.2s;
    }
    .card:hover {
      transform: translateY(-4px);
    }
    .card-img {
      width: 100%;
      height: 240px;
      object-fit: cover;
      background: #f0f0f0;
    }
    .card-content {
      padding: 18px;
    }
    .card h3 {
      margin: 0 0 8px;
      font-size: 18px;
      color: #222;
    }
    .price {
      color: #c2185b;
      font-weight: bold;
      font-size: 18px;
      margin: 10px 0 15px;
    }
    .btn {
      display: inline-block;
      background: #25d366;
      color: #fff;
      text-decoration: none;
      padding: 12px 20px;
      border-radius: 25px;
      font-weight: bold;
      width: 85%;
      box-sizing: border-box;
      box-shadow: 0 2px 6px rgba(37, 211, 102, 0.3);
    }
    .btn:hover {
      background: #1ebe57;
    }
    .features {
      background: #f8bbd0;
      padding: 25px 15px;
      text-align: center;
      margin: 25px 15px;
      border-radius: 12px;
    }
    .features p {
      margin: 8px 0;
      font-weight: bold;
      color: #880e4f;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #222;
      color: #fff;
      margin-top: 30px;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <header>
    <h2>AMO Women's Essentials</h2>
  </header>

  <section class="hero">
    <h1>Elegance &amp; Everyday Comfort</h1>
    <p>Stylish Essentials for Women Across Pakistan</p>
  </section>

  <section class="products">
    <!-- Product 1 -->
    <div class="card">
      <img class="card-img" src="https://images.unsplash.com/photo-1610030469983-98e550d6193c?auto=format&fit=crop&w=600&q=80" alt="Casual Wear">
      <div class="card-content">
        <h3>Casual Wear Collection</h3>
        <div class="price">Rs. 2,499</div>
        <a class="btn" href="https://wa.me/923000000000?text=I%20want%20to%20order%20Casual%20Wear%20Collection" target="_blank">Order on WhatsApp</a>
      </div>
    </div>

    <!-- Product 2 -->
    <div class="card">
      <img class="card-img" src="https://images.unsplash.com/photo-1584917865442-de89df76afd3?auto=format&fit=crop&w=600&q=80" alt="Tote Handbag">
      <div class="card-content">
        <h3>Classic Tote Handbag</h3>
        <div class="price">Rs. 1,899</div>
        <a class="btn" href="https://wa.me/923000000000?text=I%20want%20to%20order%20Classic%20Tote%20Handbag" target="_blank">Order on WhatsApp</a>
      </div>
    </div>

    <!-- Product 3 -->
    <div class="card">
      <img class="card-img" src="https://images.unsplash.com/photo-1601924994987-69e26d50dc26?auto=format&fit=crop&w=600&q=80" alt="Chiffon Scarf">
      <div class="card-content">
        <h3>Premium Chiffon Scarf</h3>
        <div class="price">Rs. 850</div>
        <a class="btn" href="https://wa.me/923000000000?text=I%20want%20to%20order%20Premium%20Chiffon%20Scarf" target="_blank">Order on WhatsApp</a>
      </div>
    </div>
  </section>

  <section class="features">
    <p>🚚 Fast Cash on Delivery All Over Pakistan</p>
    <p>⭐ 100% Quality Guaranteed</p>
  </section>

  <footer>
    AMO Women's Essentials © 2026 • Order directly via WhatsApp
  </footer>
</body>
</html>
