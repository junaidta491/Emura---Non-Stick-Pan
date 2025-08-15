<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Emura - Non-Stick Pan</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
    * { margin:0; padding:0; box-sizing:border-box; }
    body { font-family:'Poppins',sans-serif; background:#fff; color:#333; line-height:1.6; }
    .container { width:90%; max-width:1200px; margin:auto; }
    header { background:#fff; padding:15px 0; border-bottom:1px solid #eee; }
    .header-flex { display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:10px; }
    header h1 { font-size:1.8rem; font-weight:700; color:#111; }
    nav a { text-decoration:none; margin-left:20px; color:#555; font-weight:500; transition:color 0.3s ease; }
    nav a:hover { color:#ff5722; }
    .order-link { background:#ff5722; color:#fff!important; padding:8px 15px; border-radius:5px; font-weight:600; }
    .flag { margin-left:10px; font-size:1.2rem; }
    .hero { position:relative; background:url('https://via.placeholder.com/1600x600/ff5722/ffffff?text=Emura+Non-Stick+Pan') center/cover no-repeat; color:#fff; padding:80px 0; text-align:center; }
    .hero-overlay { position:absolute; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.5); }
    .hero-content { position:relative; z-index:2; }
    .hero h2 { font-size:2.5rem; margin-bottom:20px; }
    .discount { background:rgba(255,87,34,0.9); padding:20px; border-radius:10px; display:inline-block; }
    .discount-label { font-size:1rem; text-transform:uppercase; }
    .discount-value { font-size:2.5rem; font-weight:bold; }
    .last-chance { font-size:1rem; font-weight:600; }
    .promo-desc { font-size:0.9rem; margin-bottom:10px; }
    .cta-btn { display:inline-block; background:#111; color:#fff; padding:10px 20px; border-radius:5px; font-weight:bold; text-decoration:none; margin-top:10px; transition:background 0.3s ease; }
    .cta-btn:hover { background:#333; }
    .offer-details { list-style:none; margin-top:10px; font-size:0.9rem; text-align:left; }
    .features { padding:50px 0; text-align:center; }
    .features h3 { font-size:2rem; margin-bottom:30px; }
    .problems { display:flex; flex-wrap:wrap; gap:20px; justify-content:center; }
    .problems div { flex:1 1 300px; background:#f9f9f9; padding:20px; border-radius:8px; }
    .problems img { max-width:100%; border-radius:8px; }
    .order { background:#ff5722; color:#fff; padding:50px 0; text-align:center; }
    .order h3 { font-size:2rem; margin-bottom:20px; }
    .order form input, .order form button { width:90%; max-width:400px; padding:12px; margin:10px 0; border:none; border-radius:5px; font-size:1rem; }
    .order form input { background:#fff; color:#333; }
    .order form button { background:#111; color:#fff; cursor:pointer; transition:background 0.3s ease; }
    .order form button:hover { background:#333; }
    footer { background:#111; color:#fff; text-align:center; padding:15px 0; font-size:0.9rem; }
    @media(max-width:768px){ .hero h2{ font-size:2rem; } .problems{ flex-direction:column; } }
    /* Sticky CTA */
    .emura-sticky { position:fixed; left:50%; transform:translateX(-50%); bottom:16px; width:min(92%,800px); display:flex; justify-content:space-between; align-items:center; gap:12px; padding:12px 16px; border-radius:12px; backdrop-filter:blur(6px); background:rgba(17,17,17,0.9); color:#fff; box-shadow:0 10px 30px rgba(0,0,0,0.25); z-index:9999; opacity:0; pointer-events:none; transition:opacity .25s ease; font-family:inherit; }
    .emura-sticky.show { opacity:1; pointer-events:auto; }
    .emura-sticky-btn { text-decoration:none; padding:10px 14px; border-radius:10px; background:#ff5722; color:#fff; font-weight:700; }
    @media(max-width:480px){ .emura-sticky-btn{ padding:9px 12px; font-size:0.85rem; } }
    .input-error{ font-size:0.85rem; margin-top:6px; color:#ffe1e1; }
  </style>
</head>
<body>
<header>
  <div class="container header-flex">
    <h1>EMURA</h1>
    <nav>
      <a href="#">TRACK ORDER</a>
      <a href="#">CONTACT</a>
      <a href="#order" class="order-link">ORDER NOW!</a>
      <span class="flag">&#127479;&#127482;</span>
    </nav>
  </div>
</header>

<section class="hero">
  <div class="hero-overlay"></div>
  <div class="container hero-content">
    <h2>Emura Life-Changing<br>Non-Stick Pan</h2>
    <div class="discount">
      <div class="discount-label">Discount</div>
      <div class="discount-value">-50%</div>
      <div class="last-chance">Last Chance</div>
      <p class="promo-desc">Last day to Grab this BIG Promo</p>
      <a href="#order" class="cta-btn">GET -50% DISCOUNT</a>
      <ul class="offer-details">
        <li>- Only 4 524,00 руб vs. 9 048,00 руб (retail)</li>
        <li>- Available Online Only</li>
        <li>- While supplies last</li>
      </ul>
    </div>
  </div>
</section>

<section class="features">
  <div class="container">
    <h3>Emura Eliminates Common Problems</h3>
    <div class="problems">
      <div>
        <h4>No Flaky Coating</h4>
        <p>Emura's tough coating is built to last, so you can stop worrying about coating flakes in your food.</p>
      </div>
      <div>
        <img src="https://via.placeholder.com/500x300?text=Emura+vs+Regular+Pan" alt="Emura vs Regular Pan">
      </div>
      <div>
        <h4>No Stuck Food</h4>
        <p>Emura's innovative non-stick coating delivers superior nonstick performance. Forget about food sticking to your pan!</p>
      </div>
    </div>
  </div>
</section>

<section id="order" class="order">
  <div class="container">
    <h3>Order Your Emura Pan Today</h3>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Email Address" required>
      <button type="submit">Buy Now</button>
    </form>
  </div>
</section>

<footer>
  <div class="container">
    <p>&copy; 2025 Emura. All rights reserved.</p>
  </div>
</footer>

<div class="emura-sticky">
  <span>🔥 -50% OFF • Last Chance</span>
  <a href="#order" class="emura-sticky-btn">GET DEAL</a>
</div>

<script>
document.addEventListener("DOMContentLoaded",()=>{
  // Smooth scroll
  document.querySelectorAll('a[href^="#"]').forEach(link=>{
    link.addEventListener("click",e=>{
      const targetId = link.getAttribute("href");
      if(targetId.length>1){
        e.preventDefault();
        document.querySelector(targetId)?.scrollIntoView({behavior:"smooth"});
      }
    });
  });
  // Form validation
  const form=document.querySelector(".order form");
  const showError=(input,msg)=>{
    let err=input.parentElement.querySelector(".input-error");
    if(!err){err=document.createElement("div");err.className="input-error";}
    err.textContent=msg;input.parentElement.appendChild(err);
    input.style.outline="2px solid rgba(255,255,255,0.35)";
  };
  const clearError=input=>{
    const err=input.parentElement.querySelector(".input-error"); if(err) err.remove();
    input.style.outline="";
  };
  form.addEventListener("submit",e=>{
    e.preventDefault();
    let ok=true;
    const nameInput=form.querySelector('input[type="text"]');
    const emailInput=form.querySelector('input[type="email"]');
    clearError(nameInput); clearError(emailInput);
    if(nameInput.value.trim().length<3){showError(nameInput,"Enter at least 3 characters."); ok=false;}
    const emailOk=/^[^\\s@]+@[^\\s@]+\\.[^\\s@]{2,}$/.test(emailInput.value.trim());
    if(!emailOk){showError(emailInput,"Enter a valid email."); ok=false;}
    if(ok){alert("Thank you! We will contact you soon."); form.reset();}
  });
  // Sticky bar show/hide
  const sticky=document.querySelector(".emura-sticky");
  const hero=document.querySelector(".hero");
  const order=document.querySelector("#order");
  const toggleSticky=()=>{
    const scrolledPastHero=window.scrollY>(hero?.offsetHeight||300)*0.6;
    const nearOrder=order.getBoundingClientRect().top<250;
    if(scrolledPastHero && !nearOrder) sticky.classList.add("show");
    else sticky.classList.remove("show");
  };
  window.addEventListener("scroll",toggleSticky,{passive:true});
  toggleSticky();
});
</script>
</body>
</html>
