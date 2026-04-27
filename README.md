<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Prosper Brand</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0b0f1a;
      color: #fff;
    }header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background: #11182a;
}

.logo {
  font-size: 22px;
  font-weight: bold;
  color: gold;
  letter-spacing: 2px;
}

nav a {
  color: #fff;
  margin-left: 20px;
  text-decoration: none;
  font-size: 14px;
}

.hero {
  height: 90vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)),
    url('https://images.unsplash.com/photo-1508098682722-e99c43a406b2') center/cover;
}

.hero h1 {
  font-size: 48px;
  margin-bottom: 10px;
  color: gold;
}

.hero p {
  font-size: 18px;
  max-width: 600px;
}

.btn {
  margin-top: 20px;
  padding: 12px 25px;
  background: gold;
  color: black;
  border: none;
  cursor: pointer;
  font-weight: bold;
  border-radius: 5px;
}

.section {
  padding: 60px 40px;
  text-align: center;
}

.cards {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.card {
  background: #11182a;
  padding: 20px;
  border-radius: 10px;
  width: 250px;
}

footer {
  background: #11182a;
  text-align: center;
  padding: 20px;
  font-size: 14px;
}

  </style>
</head>
<body>  <header>
    <div class="logo">🦁 PROSPER BRAND</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>  <section class="hero" id="home">
    <h1>Prosper Brand</h1>
    <p>Football Analysis • Forex Trading • Smart Winning Strategies</p>
    <button class="btn">Get Started</button>
  </section>  <section class="section" id="about">
    <h2>About Us</h2>
    <p>We are a powerful brand focused on football predictions, trading insights, and helping people grow financially with smart analysis.</p>
  </section>  <section class="section" id="services">
    <h2>Our Services</h2>
    <div class="cards">
      <div class="card">
        <h3>Football Analysis</h3>
        <p>Daily match predictions with low-risk odds.</p>
      </div>
      <div class="card">
        <h3>Forex Trading</h3>
        <p>Learn and trade with smart market strategies.</p>
      </div>
      <div class="card">
        <h3>Signals</h3>
        <p>Accurate betting and trading signals.</p>
      </div>
    </div>
  </section>  <section class="section" id="contact">
    <h2>Contact</h2>
    <p>Follow Prosper Brand for daily updates and winning insights.</p>
  </section>  <footer>
    &copy; 2026 Prosper Brand. All Rights Reserved.
  </footer></body>
</html>
