# knotty-pine-sites<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Knotty Pine Restaurant &amp; Lounge | Republic, WA</title>
<style>
  :root{
    --pine-dark:#2b2117;
    --pine-brown:#4a3527;
    --pine-tan:#e8dcc8;
    --pine-cream:#faf6ee;
    --pine-red:#8c2f2f;
    --pine-gold:#c99a3c;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{
    font-family:'Georgia', 'Times New Roman', serif;
    background:var(--pine-cream);
    color:var(--pine-dark);
    line-height:1.6;
  }
  header{
    background:linear-gradient(rgba(20,15,10,0.65),rgba(20,15,10,0.65)),
      repeating-linear-gradient(135deg,#3a2b20,#3a2b20 12px,#332419 12px,#332419 24px);
    color:var(--pine-cream);
    text-align:center;
    padding:70px 20px 60px;
    border-bottom:6px solid var(--pine-gold);
  }
  header .tag{
    letter-spacing:3px;
    text-transform:uppercase;
    font-size:13px;
    color:var(--pine-gold);
    margin-bottom:14px;
  }
  header h1{
    font-size:52px;
    font-weight:normal;
    letter-spacing:1px;
  }
  header h2{
    font-weight:normal;
    font-style:italic;
    font-size:20px;
    color:var(--pine-tan);
    margin-top:6px;
  }
  .stars{
    margin-top:18px;
    font-size:18px;
    color:var(--pine-gold);
  }
  .stars span{
    color:var(--pine-tan);
    font-size:14px;
    margin-left:6px;
  }
  nav{
    background:var(--pine-brown);
    display:flex;
    justify-content:center;
    gap:36px;
    padding:14px;
    flex-wrap:wrap;
  }
  nav a{
    color:var(--pine-tan);
    text-decoration:none;
    font-size:14px;
    letter-spacing:1px;
    text-transform:uppercase;
  }
  nav a:hover{ color:var(--pine-gold); }
  section{
    max-width:900px;
    margin:0 auto;
    padding:60px 24px;
  }
  section h3{
    font-size:30px;
    color:var(--pine-brown);
    border-bottom:3px solid var(--pine-gold);
    display:inline-block;
    padding-bottom:6px;
    margin-bottom:24px;
  }
  .about-text{
    font-size:17px;
    max-width:700px;
  }
  .badges{
    display:flex;
    gap:14px;
    flex-wrap:wrap;
    margin-top:24px;
  }
  .badge{
    background:var(--pine-tan);
    padding:8px 16px;
    border-radius:20px;
    font-size:13px;
    color:var(--pine-brown);
    border:1px solid var(--pine-gold);
  }
  .menu-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(240px,1fr));
    gap:22px;
    margin-top:10px;
  }
  .menu-card{
    background:white;
    border:1px solid #ddd0b8;
    border-left:5px solid var(--pine-red);
    padding:20px;
    border-radius:4px;
  }
  .menu-card h4{
    color:var(--pine-brown);
    font-size:19px;
    margin-bottom:6px;
  }
  .menu-card p{
    font-size:14px;
    color:#555;
  }
  .price{
    color:var(--pine-red);
    font-weight:bold;
  }
  .reviews{
    background:var(--pine-tan);
  }
  .review-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(260px,1fr));
    gap:20px;
  }
  .review-card{
    background:var(--pine-cream);
    padding:22px;
    border-radius:6px;
    box-shadow:0 2px 6px rgba(0,0,0,0.08);
  }
  .review-card .stars{ color:var(--pine-gold); font-size:15px; margin-bottom:8px; }
  .review-card p{ font-size:14.5px; color:#3a2f24; }
  .review-card .name{ margin-top:10px; font-size:13px; font-style:italic; color:#7a6a55; }
  .info-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:30px;
  }
  .info-card{
    background:var(--pine-brown);
    color:var(--pine-tan);
    padding:26px;
    border-radius:6px;
  }
  .info-card h4{
    color:var(--pine-gold);
    margin-bottom:12px;
    font-size:18px;
    text-transform:uppercase;
    letter-spacing:1px;
  }
  .info-card p{ font-size:15px; margin-bottom:6px; }
  footer{
    text-align:center;
    padding:30px;
    background:var(--pine-dark);
    color:var(--pine-tan);
    font-size:13px;
  }
  @media(max-width:600px){
    header h1{ font-size:36px; }
    .info-grid{ grid-template-columns:1fr; }
  }
</style>
</head>
<body>

<header>
  <div class="tag">Republic, Washington &middot; Est. Local Favorite</div>
  <h1>The Knotty Pine</h1>
  <h2>Restaurant &amp; Lounge</h2>
  <div class="stars">★★★★☆ <span>4.5 out of 5 &middot; 428 reviews</span></div>
</header>

<nav>
  <a href="#about">About</a>
  <a href="#menu">Menu Highlights</a>
  <a href="#reviews">Reviews</a>
  <a href="#visit">Visit Us</a>
</nav>

<section id="about">
  <h3>A Small-Town Classic</h3>
  <p class="about-text">
    Tucked into the heart of Republic, The Knotty Pine has been serving up hearty comfort food
    and small-town hospitality for locals and travelers alike. The front dining room is warm
    and family-friendly, while the back opens up into a full lounge with a bar and pool table —
    something for everyone, any night of the week.
  </p>
  <div class="badges">
    <div class="badge">$10–20 per person</div>
    <div class="badge">Wheelchair Accessible</div>
    <div class="badge">Family Friendly</div>
    <div class="badge">Full Bar &amp; Lounge</div>
  </div>
</section>

<section id="menu">
  <h3>Menu Highlights</h3>
  <div class="menu-grid">
    <div class="menu-card">
      <h4>Chicken Fried Steak</h4>
      <p>A house favorite — a generous cut smothered in rich white gravy, served with all the fixings.</p>
    </div>
    <div class="menu-card">
      <h4>All-Day Breakfast Scrambles</h4>
      <p>Hearty enough to share, served any time of day for the breakfast-for-dinner crowd.</p>
    </div>
    <div class="menu-card">
      <h4>Cheese Curds &amp; Hashbrowns</h4>
      <p>Classic comfort-food sides that regulars keep coming back for.</p>
    </div>
    <div class="menu-card">
      <h4>Knotty Pine Burgers</h4>
      <p>Made-to-order burgers with generous portions at a small-town price.</p>
    </div>
  </div>
</section>

<section id="reviews" class="reviews">
  <h3>What Guests Are Saying</h3>
  <div class="review-grid">
    <div class="review-card">
      <div class="stars">★★★★★</div>
      <p>Guests often mention the welcoming, small-town atmosphere and how efficient and friendly the staff are.</p>
      <div class="name">— Local Guide</div>
    </div>
    <div class="review-card">
      <div class="stars">★★★★★</div>
      <p>Reviewers frequently call out the generous portion sizes and creative daily specials as standouts.</p>
      <div class="name">— Regular Diner</div>
    </div>
    <div class="review-card">
      <div class="stars">★★★★☆</div>
      <p>Many diners point to the reasonable prices paired with genuinely delicious comfort food.</p>
      <div class="name">— Traveler Passing Through</div>
    </div>
  </div>
</section>

<section id="visit">
  <h3>Visit Us</h3>
  <div class="info-grid">
    <div class="info-card">
      <h4>Location</h4>
      <p>645 S Clark Ave</p>
      <p>Republic, WA 99166</p>
    </div>
    <div class="info-card">
      <h4>Hours &amp; Contact</h4>
      <p>Open Daily &middot; Closes 9 PM</p>
      <p>(509) 775-0926</p>
    </div>
  </div>
</section>

<footer>
  The Knotty Pine Restaurant &amp; Lounge &middot; Republic, WA &middot; Sample site built as a portfolio demo
</footer>

</body>
</html>
