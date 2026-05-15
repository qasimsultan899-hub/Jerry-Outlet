<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SOLEX Shoe Outlet</title>
  <style>
    /* Global Styles & Resets */
    * { 
      box-sizing: border-box; 
      margin: 0; 
      padding: 0; 
    }
    body {
      font-family: 'Helvetica Neue', Arial, sans-serif; 
      background: #FAFAF8; 
      min-height: 100vh; 
      overflow-x: hidden;
    }
    button {
      font-family: inherit;
    }

    /* Scrollbar Styling */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #f1f1f1; }
    ::-webkit-scrollbar-thumb { background: #1A1A2E; border-radius: 3px; }

    /* CSS Animations */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateX(-40px); }
      to { opacity: 1; transform: translateX(0); }
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px) rotate(-5deg); }
      50% { transform: translateY(-15px) rotate(-2deg); }
    }

    /* Layout Classes */
    .nav-container {
      position: fixed; top: 0; left: 0; right: 0; zIndex: 1000;
      background: transparent;
      backdrop-filter: none;
      transition: all 0.4s ease;
      padding: 18px 40px;
      display: flex; align-items: center; justify-content: space-between;
      z-index: 1000;
    }
    .nav-container.scrolled {
      background: rgba(26,26,46,0.97);
      backdrop-filter: blur(12px);
    }

    .nav-logo {
      font-family: 'Georgia', serif; fontSize: 24px; font-weight: 900; color: #fff; letter-spacing: -1px;
    }
    .nav-links {
      display: flex; gap: 32px;
    }
    .nav-btn {
      background: none; border: none; cursor: pointer;
      color: rgba(255,255,255,0.75);
      font-size: 13px; font-weight: 700; letter-spacing: 1.5px;
      text-transform: uppercase; transition: color 0.2s;
      border-bottom: 2px solid transparent;
      padding-bottom: 2px;
    }
    .nav-btn.active {
      color: #F5A623;
      border-bottom: 2px solid #F5A623;
    }
    .cart-btn {
      background: none; border: 2px solid rgba(255,255,255,0.3); border-radius: 50px; 
      padding: 8px 18px; color: #fff; cursor: pointer; display: flex; align-items: center; 
      gap: 8px; font-size: 13px; font-weight: 700; transition: all 0.2s;
    }
    .cart-count-badge {
      background: #F5A623; color: #1A1A2E; border-radius: 50%; width: 20px; height: 20px; 
      display: flex; align-items: center; justify-content: center; font-size: 11px;
    }

    /* Hero Section */
    .hero-section {
      min-height: 100vh;
      background: linear-gradient(135deg, #1A1A2E 0%, #16213E 50%, #0F3460 100%);
      display: flex; align-items: center;
      position: relative; overflow: hidden;
      padding: 0 40px;
    }
    .hero-circle {
      position: absolute;
      border-radius: 50%;
      pointer-events: none;
    }
    .hero-grid {
      max-width: 1200px; margin: 0 auto; width: 100%; display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
    }
    .hero-left {
      animation: slideIn 0.8s ease both;
    }
    .hero-tag {
      display: inline-block; background: rgba(245,166,35,0.15); color: #F5A623; font-size: 11px; font-weight: 800; letter-spacing: 3px; text-transform: uppercase; padding: 6px 16px; border-radius: 20px; margin-bottom: 24px; border: 1px solid rgba(245,166,35,0.3);
    }
    .hero-title {
      font-size: clamp(48px, 6vw, 82px); font-weight: 900; color: #fff; line-height: 1.0; font-family: 'Georgia', serif; letter-spacing: -2px; margin-bottom: 24px;
    }
    .hero-desc {
      font-size: 18px; color: rgba(255,255,255,0.6); line-height: 1.7; margin-bottom: 40px; max-width: 420px;
    }
    .btn-primary {
      background: #F5A623; color: #1A1A2E;
      border: none; padding: 16px 36px; border-radius: 50px;
      font-size: 15px; font-weight: 900; letter-spacing: 0.5px;
      cursor: pointer; animation: pulse 2.5s ease infinite;
      box-shadow: 0 8px 30px rgba(245,166,35,0.4);
    }
    .btn-secondary {
      background: transparent; color: #fff;
      border: 2px solid rgba(255,255,255,0.3); padding: 16px 36px; border-radius: 50px;
      font-size: 15px; font-weight: 700; cursor: pointer;
    }
    .hero-stats {
      display: flex; gap: 36px; margin-top: 48px;
    }
    .stat-num {
      font-size: 28px; font-weight: 900; color: #F5A623; font-family: 'Georgia', serif;
    }
    .stat-label {
      font-size: 12px; color: rgba(255,255,255,0.5); text-transform: uppercase; letter-spacing: 1px;
    }
    .hero-right-visual {
      display: flex; justify-content: center; align-items: center;
    }
    .floating-shoe-wrapper {
      position: relative; animation: float 4s ease-in-out infinite;    
    }
    .shoe-bg-glow {
      width: 380px; height: 380px; border-radius: 50%;
      background: radial-gradient(circle, rgba(245,166,35,0.15) 0%, rgba(245,166,35,0) 70%);
      display: flex; align-items: center; justify-content: center;
      position: relative;    
    }

    /* Categories Section */
    .section-padding {
      padding: 80px 40px; max-width: 1200px; margin: 0 auto;
    }
    .section-header {
      text-align: center; margin-bottom: 48px; animation: fadeUp 0.5s ease both;
    }
    .section-tag {
      font-size: 11px; color: #F5A623; font-weight: 800; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 12px;
    }
    .section-title {
      font-size: 42px; font-weight: 900; color: #1A1A2E; font-family: 'Georgia', serif; letter-spacing: -1px;
    }
    .category-grid {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px;
    }
    .category-card {
      border-radius: 20px; padding: 40px 30px; cursor: pointer;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .category-card:hover {
      transform: scale(1.03);
      box-shadow: 0 20px 50px rgba(0,0,0,0.2);
    }
    .cat-shop-badge {
      margin-top: 20px; display: inline-block; padding: 8px 18px; border-radius: 20px; font-size: 12px; font-weight: 700;
    }

    /* Product Section */
    .product-header-flex {
      display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 40px;
    }
    .btn-outline {
      background: none; border: 2px solid #1A1A2E; padding: 10px 24px; border-radius: 50px; font-size: 13px; font-weight: 700; cursor: pointer; color: #1A1A2E;
    }
    .product-grid {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px;
    }

    /* Shoe Card Component Styles */
    .shoe-card {
      background: #fff; border-radius: 20px; overflow: hidden;
      box-shadow: 0 4px 20px rgba(0,0,0,0.06);
      transform: translateY(0);
      transition: all 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
      animation: fadeUp 0.5s ease both;
    }
    .shoe-card:hover {
      box-shadow: 0 24px 60px rgba(0,0,0,0.14);
      transform: translateY(-8px);
    }
    .shoe-card-image-area {
      height: 200px; display: flex; align-items: center; justify-content: center; position: relative; overflow: hidden;
    }
    .badge-new {
      position: absolute; top: 14px; left: 14px; background: #1A1A2E; color: #fff; font-size: 10px; font-weight: 700; letter-spacing: 1.5px; padding: 4px 10px; border-radius: 20px; text-transform: uppercase;
    }
    .badge-sale {
      position: absolute; top: 14px; right: 14px; background: #FF4545; color: #fff; font-size: 11px; font-weight: 700; padding: 4px 10px; border-radius: 20px;
    }
    .shoe-svg-silhouette {
      filter: drop-shadow(0 8px 20px rgba(0,0,0,0.2)); transform: scale(1) rotate(0deg); transition: transform 0.4s ease;
    }
    .shoe-card:hover .shoe-svg-silhouette {
      transform: scale(1.08) rotate(-3deg);
    }
    .shoe-card-info {
      padding: 20px;
    }
    .card-category {
      margin: 0 0 4px; font-size: 11px; color: #999; text-transform: uppercase; letter-spacing: 1px; font-family: 'Courier New', monospace;
    }
    .card-title {
      margin: 0 0 8px; font-size: 17px; font-weight: 800; color: #1A1A2E; font-family: 'Georgia', serif; letter-spacing: -0.3px;
    }
    .card-reviews {
      margin: 4px 0 0; font-size: 11px; color: #bbb;
    }
    .card-price-row {
      display: flex; align-items: center; gap: 10px; margin: 14px 0;
    }
    .price-sale {
      font-size: 22px; font-weight: 900; color: #1A1A2E;
    }
    .price-original {
      font-size: 15px; color: #bbb; text-decoration: line-through;
    }
    .btn-add-cart {
      width: 100%; padding: 12px; background: #1A1A2E; color: #fff; border: none; border-radius: 12px; font-size: 13px; font-weight: 700; letter-spacing: 0.5px; cursor: pointer; transition: all 0.3s ease; display: flex; align-items: center; justify-content: center; gap: 8px;
    }
    .btn-add-cart.added {
      background: #22C55E !important;
    }

    /* About Section */
    .about-section {
      background: #1A1A2E; padding: 80px 40px;
    }
    .about-grid {
      max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center;
    }
    .about-title {
      font-size: 46px; font-weight: 900; color: #fff; font-family: 'Georgia', serif; letter-spacing: -1.5px; line-height: 1.1; margin-bottom: 24px;
    }
    .about-desc {
      color: rgba(255,255,255,0.6); line-height: 1.8; font-size: 16px; margin-bottom: 32px;
    }
    .perks-grid {
      display: grid; grid-template-columns: 1fr 1fr; gap: 20px;
    }
    .perk-box {
      background: rgba(255,255,255,0.05); padding: 20px; border-radius: 14px; border: 1px solid rgba(255,255,255,0.08);
    }
    .newsletter-box {
      background: rgba(245,166,35,0.08); border: 1px solid rgba(245,166,35,0.2); border-radius: 24px; padding: 48px;
    }
    .input-field {
      width: 100%; padding: 14px 18px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.15); background: rgba(255,255,255,0.07); color: #fff; font-size: 15px; margin-bottom: 12px; outline: none;
    }
    .btn-subscribe {
      width: 100%; padding: 14px; background: #F5A623; color: #1A1A2E; border: none; border-radius: 12px; font-size: 15px; font-weight: 900; cursor: pointer;
    }

    /* Footer Section */
    .footer-section {
      background: #0D0D1A; padding: 40px; color: rgba(255,255,255,0.4); font-size: 13px;
    }
    .footer-flex {
      max-width: 1200px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 16px;
    }
    .footer-links span {
      cursor: pointer; transition: color 0.2s; margin-right: 24px;
    }
    .footer-links span:hover { color: #F5A623; }
    .footer-socials span { cursor: pointer; font-size: 16px; margin-left: 16px; }
    .footer-bottom {
      max-width: 1200px; margin: 20px auto 0; border-top: 1px solid rgba(255,255,255,0.06); padding-top: 20px; text-align: center;
    }
  </style>
</head>
<body>

  <!-- NAVBAR -->
  <nav class="nav-container" id="navbar">
    <div class="nav-logo">SOLE<span style="color: #F5A623;">X</span></div>
    <div class="nav-links">
      <button class="nav-btn active" onclick="setActiveNav(this, 'Home')">Home</button>
      <button class="nav-btn" onclick="setActiveNav(this, 'Men')">Men</button>
      <button class="nav-btn" onclick="setActiveNav(this, 'Women')">Women</button>
      <button class="nav-btn" onclick="setActiveNav(this, 'Sale')">Sale</button>
    </div>
    <button class="cart-btn" onclick="incrementCart()">
      🛒 <span id="cart-badge-container"></span> Cart
    </button>
  </nav>

  <!-- HERO SECTION -->
  <section class="hero-section">
    <!-- Circle decorations generated on load -->
    <div id="hero-circles-container"></div>

    <div class="hero-grid">
      <div class="hero-left">
        <span class="hero-tag">Up to 45% Off — Limited Time</span>
        <h1 class="hero-title">Step Into<br><span style="color: #F5A623;">Style.</span></h1>
        <p class="hero-desc">Premium sneakers at outlet prices. Fresh drops, classic silhouettes — built for the streets, priced for everyone.</p>
        <div style="display: flex; gap: 16px; flex-wrap: wrap;">
          <button class="btn-primary">Shop the Sale →</button>
          <button class="btn-secondary">New Arrivals</button>
        </div>
        <div class="hero-stats">
          <div>
            <div class="stat-num">10K+</div>
            <div class="stat-label">Happy Customers</div>
          </div>
          <div>
            <div class="stat-num">500+</div>
            <div class="stat-label">Shoe Styles</div>
          </div>
          <div>
            <div class="stat-num">48hr</div>
            <div class="stat-label">Fast Shipping</div>
          </div>
        </div>
      </div>

      <div class="hero-right-visual">
        <div class="floating-shoe-wrapper">
          <div class="shoe-bg-glow">
            <svg width="340" height="220" viewBox="0 0 340 220" fill="none">
              <ellipse cx="170" cy="185" rx="130" ry="22" fill="rgba(0,0,0,0.3)" />
              <path d="M50 155 Q60 70 120 58 Q165 48 210 68 L280 96 Q310 108 305 132 Q300 150 272 155 L75 162 Q50 162 50 155Z" fill="url(#shoeGrad)" />
              <path d="M50 155 Q50 165 75 166 L272 158 Q300 153 305 132" fill="url(#soleGrad)" />
              <path d="M120 58 Q130 42 155 40 Q180 38 195 55" fill="none" stroke="rgba(255,255,255,0.5)" stroke-width="2.5" stroke-linecap="round"/>
              <circle cx="110" cy="82" r="5" fill="rgba(255,255,255,0.3)" stroke="rgba(255,255,255,0.5)" stroke-width="1"/>
              <circle cx="130" cy="79" r="5" fill="rgba(255,255,255,0.3)" stroke="rgba(255,255,255,0.5)" stroke-width="1"/>
              <circle cx="150" cy="76" r="5" fill="rgba(255,255,255,0.3)" stroke="rgba(255,255,255,0.5)" stroke-width="1"/>
              <circle cx="170" cy="73" r="5" fill="rgba(255,255,255,0.3)" stroke="rgba(255,255,255,0.5)" stroke-width="1"/>
              <circle cx="190" cy="70" r="5" fill="rgba(255,255,255,0.3)" stroke="rgba(255,255,255,0.5)" stroke-width="1"/>
              <path d="M110 82 Q140 78 150 82 Q160 86 190 79" fill="none" stroke="rgba(255,255,255,0.7)" stroke-width="2" stroke-linecap="round"/>
              <path d="M115 95 Q145 90 155 95 Q165 99 190 92" fill="none" stroke="rgba(255,255,255,0.5)" stroke-width="1.5" stroke-linecap="round"/>
              <path d="M200 72 Q240 90 268 110" fill="none" stroke="rgba(245,166,35,0.7)" stroke-width="8" stroke-linecap="round"/>
              <defs>
                <linearGradient id="shoeGrad" x1="50" y1="58" x2="310" y2="160" gradientUnits="userSpaceOnUse">
                  <stop offset="0%" stop-color="#E0E0E0"/>
                  <stop offset="50%" stop-color="#FFFFFF"/>
                  <stop offset="100%" stop-color="#C8C8C8"/>
                </linearGradient>
                <linearGradient id="soleGrad" x1="50" y1="155" x2="310" y2="170" gradientUnits="userSpaceOnUse">
                  <stop offset="0%" stop-color="#1A1A2E"/>
                  <stop offset="100%" stop-color="#0F3460"/>
                </linearGradient>
              </defs>
            </svg>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CATEGORIES SECTION -->
  <section class="section-padding">
    <div class="section-header">
      <p class="section-tag">Browse by Category</p>
      <h2 class="section-title">Featured Collections</h2>
    </div>
    <div class="category-grid" id="category-container"></div>
  </section>

  <!-- PRODUCT GRID SECTION -->
  <section class="section-padding" style="padding-top: 20px; padding-bottom: 80px;">
    <div class="product-header-flex">
      <div>
        <p class="section-tag">Don't Miss Out</p>
        <h2 class="section-title">Best Sellers</h2>
      </div>
      <button class="btn-outline">View All →</button>
    </div>
    <div class="product-grid" id="product-container"></div>
  </section>

  <!-- ABOUT SECTION -->
  <section class="about-section">
    <div class="about-grid">
      <div>
        <p class="section-tag" style="margin-bottom: 16px;">Our Story</p>
        <h2 class="about-title">Premium Shoes.<br>Honest Prices.</h2>
        <p class="about-desc">SOLEX was founded on a simple belief: exceptional footwear shouldn't break the bank. We partner directly with top manufacturers to bring you premium shoes — no middlemen, no markups, just quality at the right price.</p>
        
        <div class="perks-grid">
          <div class="perk-box">
            <div style="font-size: 24px; margin-bottom: 8px;">🏆</div>
            <div style="color: #fff; font-weight: 700; font-size: 14px; margin-bottom: 4px;">Premium Quality</div>
            <div style="color: rgba(255,255,255,0.4); font-size: 12px;">Only top-tier materials</div>
          </div>
          <div class="perk-box">
            <div style="font-size: 24px; margin-bottom: 8px;">🚀</div>
            <div style="color: #fff; font-weight: 700; font-size: 14px; margin-bottom: 4px;">Fast Shipping</div>
            <div style="color: rgba(255,255,255,0.4); font-size: 12px;">48-hour delivery</div>
          </div>
          <div class="perk-box">
            <div style="font-size: 24px; margin-bottom: 8px;">↩️</div>
            <div style="color: #fff; font-weight: 700; font-size: 14px; margin-bottom: 4px;">Easy Returns</div>
            <div style="color: rgba(255,255,255,0.4); font-size: 12px;">30-day policy</div>
          </div>
          <div class="perk-box">
            <div style="font-size: 24px; margin-bottom: 8px;">💬</div>
            <div style="color: #fff; font-weight: 700; font-size: 14px; margin-bottom: 4px;">24/7 Support</div>
            <div style="color: rgba(255,255,255,0.4); font-size: 12px;">Always here to help</div>
          </div>
        </div>
      </div>

      <!-- Newsletter Box Area -->
      <div class="newsletter-box" id="newsletter-area">
        <h3 style="color: #fff; font-size: 28px; font-weight: 900; font-family: 'Georgia', serif; margin-bottom: 12px;">Get Early Access</h3>
        <p style="color: rgba(255,255,255,0.5); font-size: 15px; margin-bottom: 28px; line-height: 1.6;">Join our newsletter and be the first to know about new drops, flash sales, and exclusive member discounts.</p>
        <div id="subscription-form-wrapper">
          <input type="email" id="newsletter-email" placeholder="Enter your email" class="input-field" required />
          <button onclick="handleSubscribe()" class="btn-subscribe">Subscribe & Save 10%</button>
        </div>
        <p style="color: rgba(255,255,255,0.3); font-size: 11px; margin-top: 16px; text-align: center;">No spam. Unsubscribe anytime. 🔒</p>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="footer-section">
    <div class="footer-flex">
      <div style="font-family: 'Georgia', serif; font-size: 20px; font-weight: 900; color: #fff;">
        SOLE<span style="color: #F5A623;">X</span>
      </div>
      <div class="footer-links">
        <span>Privacy Policy</span>
        <span>Terms of Service</span>
        <span>Contact Us</span>
        <span>FAQ</span>
      </div>
      <div class="footer-socials">
        <span>𝕏</span>
        <span>📘</span>
        <span>📸</span>
        <span>▶️</span>
      </div>
    </div>
    <div class="footer-bottom">
      © 2026 SOLEX Shoe Outlet. All rights reserved.
    </div>
  </footer>

  <!-- JAVASCRIPT LOGIC ENGINE -->
  <script>
    // --- Data Store ---
    const products = [
      { id: 1, name: "Apex Racer Pro", category: "Men's Running", price: 189, sale: 119, rating: 4.8, reviews: 312, color: "#E8D5B7", accent: "#C4A882" },
      { id: 2, name: "Luna Drift", category: "Women's Casual", price: 145, sale: 89, rating: 4.6, reviews: 204, color: "#D4C5E2", accent: "#B8A3D0" },
      { id: 3, name: "Street Icon OG", category: "New Arrivals", price: 220, sale: 159, rating: 4.9, reviews: 87, color: "#C5D8C5", accent: "#9BBE9B" },
      { id: 4, name: "Velox Elite", category: "Men's Running", price: 210, sale: 139, rating: 4.7, reviews: 156, color: "#D5C5C5", accent: "#C4A3A3" },
      { id: 5, name: "Aura Slip-On", category: "Women's Casual", price: 120, sale: 79, rating: 4.5, reviews: 298, color: "#C5D5E2", accent: "#A3C4D4" },
      { id: 6, name: "Phantom X", category: "New Arrivals", price: 259, sale: 179, rating: 5.0, reviews: 43, color: "#E2E2C5", accent: "#CECE9B" },
    ];

    const categories = [
      { name: "Men's Running", icon: "🏃‍♂️", bg: "linear-gradient(135deg, #1A1A2E, #0F3460)", count: "128 styles" },
      { name: "Women's Casual", icon: "👟", bg: "linear-gradient(135deg, #6B3FA0, #9B6FD0)", count: "96 styles" },
      { name: "New Arrivals", icon: "✨", bg: "linear-gradient(135deg, #F5A623, #F5C323)", count: "32 styles" },
    ];

    // --- State Management Variables ---
    let cartCount = 0;

    // --- Lifecycle Window Listeners (Equivalent to useEffect) ---
    window.addEventListener("scroll", () => {
      const nav = document.getElementById("navbar");
      if (window.scrollY > 50) {
        nav.classList.add("scrolled");
      } else {
        nav.classList.remove("scrolled");
      }
    });

    // --- Active Navigation Management ---
    function setActiveNav(element, linkName) {
      document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
      element.classList.add('active');
    }

    // --- Interactive Logic Elements ---
    function incrementCart() {
      cartCount++;
      renderCartBadge();
    }

    function renderCartBadge() {
      const container = document.getElementById("cart-badge-container");
      if (cartCount > 0) {
        container.innerHTML = `<span class="cart-count-badge">${cartCount}</span>`;
      } else {
        container.innerHTML = "";
      }
    }

    function triggerCardAddToCart(btn) {
      // Direct local visual manipulation mimicking React local functional states
      btn.classList.add('added');
      btn.innerText = "✓ Added!";
      incrementCart();
      
      setTimeout(() => {
        btn.classList.remove('added');
        btn.innerText = "Add to Cart";
      }, 2000);
    }

    function handleSubscribe() {
      const emailVal = document.getElementById("newsletter-email").value;
      if (emailVal) {
        const formWrapper = document.getElementById("subscription-form-wrapper");
        formWrapper.innerHTML = `
          <div style="background: rgba(34,197,94,0.15); border: 1px solid rgba(34,197,94,0.3); border-radius: 12px; padding: 16px; text-align: center; color: #22C55E; font-weight: 700;">
            🎉 You're on the list! Check your inbox.
          </div>`;
      }
    }

    // --- Component HTML String Generation Methods ---
    function generateStarRatingHtml(rating) {
      const rounded = Math.round(rating);
      let starsSvg = '<div style="display: flex; gap: 2px; align-items: center;">';
      for (let s = 1; s <= 5; s++) {
        const fillColor = s <= rounded ? "#F5A623" : "#ddd";
        starsSvg += `
          <svg width="12" height="12" viewBox="0 0 12 12" fill="${fillColor}">
            <polygon points="6,1 7.8,4.2 11.4,4.7 8.7,7.3 9.4,10.9 6,9 2.6,10.9 3.3,7.3 0.6,4.7 4.2,4.2" />
          </svg>`;
      }
      starsSvg += `<span style="font-size: 11px; color: #888; margin-left: 4px;">${rating}</span></div>`;
      return starsSvg;
    }

    function renderBackgroundCircles() {
      const container = document.getElementById("hero-circles-container");
      const sizes = [400, 250, 180, 120, 80];
      const opacities = [0.05, 0.08, 0.06, 0.1, 0.12];
      const tops = ["-10%", "20%", "60%", "10%", "75%"];
      const rights = ["5%", "15%", "2%", "30%", "20%"];
      
      let html = "";
      for (let i = 0; i < 5; i++) {
        html += `<div class="hero-circle" style="
          width: ${sizes[i]}px; height: ${sizes[i]}px; 
          border: 1px solid rgba(245,166,35,${opacities[i]}); 
          top: ${tops[i]}; right: ${rights[i]};"></div>`;
      }
      container.innerHTML = html;
    }

    function renderCategoryGrid() {
      const container = document.getElementById("category-container");
      container.innerHTML = categories.map((cat, i) => {
        const themeDark = i !== 2; // Index 2 is light themed visual arrangement
        return `
          <div class="category-card" style="background: ${cat.bg}; animation-delay: ${i * 0.1}s;">
            <div style="font-size: 40px; margin-bottom: 16px;">${cat.icon}</div>
            <h3 style="color: ${themeDark ? '#fff' : '#1A1A2E'}; font-size: 22px; font-weight: 800; font-family: 'Georgia', serif; margin-bottom: 6px;">${cat.name}</h3>
            <p style="color: ${themeDark ? 'rgba(255,255,255,0.6)' : 'rgba(26,26,46,0.6)'}; font-size: 13px;">${cat.count}</p>
            <div class="cat-shop-badge" style="background: ${themeDark ? 'rgba(255,255,255,0.15)' : 'rgba(26,26,46,0.15)'}; color: ${themeDark ? '#fff' : '#1A1A2E'};">
              Shop Now →
            </div>
          </div>`;
      }).join('');
    }

    function renderProductGrid() {
      const container = document.getElementById("product-container");
      container.innerHTML = products.map((product, index) => {
        const discountPercent = Math.round((1 - product.sale / product.price) * 100);
        const isNew = product.category === "New Arrivals";
        
        return `
          <div class="shoe-card" style="animation-delay: ${index * 0.08}s;">
            <!-- Product Image Area -->
            <div class="shoe-card-image-area" style="background: linear-gradient(135deg, ${product.color} 0%, ${product.accent} 100%);">
              ${isNew ? `<span class="badge-new">New</span>` : ''}
              <span class="badge-sale">-${discountPercent}%</span>
              
              <!-- Silhouette Vector Asset Structure -->
              <svg class="shoe-svg-silhouette" width="140" height="90" viewBox="0 0 140 90">
                <ellipse cx="70" cy="72" rx="55" ry="10" fill="rgba(0,0,0,0.12)" />
                <path d="M20 60 Q25 30 50 25 Q70 20 90 28 L115 38 Q125 42 122 52 Q120 60 108 62 L30 65 Q20 65 20 60Z" fill="rgba(255,255,255,0.5)" stroke="rgba(255,255,255,0.8)" stroke-width="1.5"/>
                <path d="M20 60 Q20 65 30 65 L108 62 Q120 60 122 52" fill="none" stroke="rgba(255,255,255,0.6)" stroke-width="1"/>
                <path d="M50 25 Q55 18 65 18 Q75 18 80 24" fill="none" stroke="rgba(255,255,255,0.6)" stroke-width="1.5"/>
                <circle cx="45" cy="40" r="3" fill="rgba(255,255,255,0.4)"/>
                <circle cx="55" cy="36" r="3" fill="rgba(255,255,255,0.4)"/>
                <circle cx="65" cy="33" r="3" fill="rgba(255,255,255,0.4)"/>
                <circle cx="75" cy="31" r="3" fill="rgba(255,255,255,0.4)"/>
              </svg>
            </div>

            <!-- Card Information Content Area -->
            <div class="shoe-card-info">
              <p class="card-category">${product.category}</p>
              <h3 class="card-title">${product.name}</h3>
              ${generateStarRatingHtml(product.rating)}
              <p class="card-reviews">${product.reviews} reviews</p>
              
              <div class="card-price-row">
                <span class="price-sale">$${product.sale}</span>
                <span class="price-original">$${product.price}</span>
              </div>
              
              <button class="btn-add-cart" onclick="triggerCardAddToCart(this)">
                Add to Cart
              </button>
            </div>
          </div>`;
      }).join('');
    }

    // --- On Application Startup (DOMContentLoaded Execution Init) ---
    document.addEventListener("DOMContentLoaded", () => {
      renderBackgroundCircles();
      renderCategoryGrid();
      renderProductGrid();
    });
  </script>
</body>
</html>
