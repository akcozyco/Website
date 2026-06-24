<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AK Cozy Co. — Handmade Crochet Pouchette</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..700;1,9..144,400..600&family=Outfit:wght@300;400;500;600;700&family=Caveat:wght@500;600&display=swap" rel="stylesheet">
<style>

/* ============ TOKENS ============ */
:root{
  --lavender-bg:#F4EEF8;
  --cream:#FBF8F3;
  --paper:#FFFDFA;
  --lilac-pale:#EAD9F0;
  --lilac-mid:#C7A0DA;
  --lilac-line:#D9C2E6;
  --plum-ink:#43294F;
  --plum-soft:#6B4E7A;
  --purple-btn:#5C3A73;
  --purple-btn-hover:#482C5C;
  --beige-swatch:#E4D3B8;
  --beige-swatch-dark:#B79C72;
  --khaki-swatch:#8C7A52;
  --khaki-swatch-dark:#5E5036;
  --cord:#CBB994;
  --line-soft:rgba(67,41,79,0.14);
  --shadow-soft:rgba(91,58,102,0.16);
  --font-display:'Fraunces', serif;
  --font-body:'Outfit', sans-serif;
  --font-script:'Caveat', cursive;
  --radius-lg:28px;
  --radius-md:18px;
  --radius-sm:12px;
}

*{box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  margin:0;
  background-color:var(--lavender-bg);
  background-image:radial-gradient(circle, rgba(92,58,115,0.06) 1px, transparent 1.6px);
  background-size:16px 16px;
  font-family:var(--font-body);
  color:var(--plum-ink);
  line-height:1.6;
  -webkit-font-smoothing:antialiased;
}
img,svg{max-width:100%;display:block;}
a{color:inherit;text-decoration:none;}
button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit;}
h1,h2,h3{font-family:var(--font-display);color:var(--plum-ink);margin:0;}
p{margin:0;}
.hidden{display:none !important;}

@media (prefers-reduced-motion: reduce){
  *{animation:none !important; transition:none !important; scroll-behavior:auto !important;}
}

:focus-visible{outline:2px solid var(--purple-btn); outline-offset:3px; border-radius:6px;}

/* ============ LAYOUT HELPERS ============ */
.wrap{max-width:1120px; margin:0 auto; padding:0 28px;}
.section-pad{padding:96px 0;}
.eyebrow{
  font-size:13px; letter-spacing:.16em; text-transform:uppercase;
  color:var(--purple-btn); font-weight:600; margin-bottom:14px; display:block;
}
.center{text-align:center;}
.btn{
  display:inline-flex; align-items:center; gap:8px;
  padding:15px 30px; border-radius:999px; font-weight:600; font-size:15px;
  background:var(--purple-btn); color:#fff; transition:background .25s ease, transform .2s ease;
}
.btn:hover{background:var(--purple-btn-hover); transform:translateY(-1px);}
.btn:active{transform:translateY(0);}
.btn.btn-ghost{
  background:transparent; color:var(--purple-btn); border:1.5px solid var(--lilac-mid);
}
.btn.btn-ghost:hover{background:var(--lilac-pale);}
.btn.btn-block{width:100%; justify-content:center;}
.btn:disabled{opacity:.5; cursor:not-allowed; transform:none;}

/* scalloped divider — crochet shell-stitch edge motif */
.scallop{
  height:22px; width:100%;
  background-image:radial-gradient(circle at 11px 0, transparent 10.5px, var(--lilac-pale) 11px);
  background-size:22px 22px; background-repeat:repeat-x;
}
.scallop.flip{transform:scaleY(-1);}
.scallop.on-cream{background-image:radial-gradient(circle at 11px 0, transparent 10.5px, var(--cream) 11px);}
.scallop.on-lavender{background-image:radial-gradient(circle at 11px 0, transparent 10.5px, var(--lavender-bg) 11px);}

.fade-in{animation:fadeSlideUp .55s ease both;}
@keyframes fadeSlideUp{
  from{opacity:0; transform:translateY(14px);}
  to{opacity:1; transform:translateY(0);}
}

/* ============ NAV ============ */
.nav{
  position:sticky; top:0; z-index:50;
  background:rgba(244,238,248,0.86); backdrop-filter:blur(8px);
  border-bottom:1px solid var(--line-soft);
}
.nav-inner{
  max-width:1120px; margin:0 auto; padding:16px 28px;
  display:flex; align-items:center; justify-content:space-between;
}
.logo{display:flex; align-items:center; gap:9px; font-family:var(--font-display); font-style:italic; font-weight:600; font-size:21px; color:var(--plum-ink);}
.nav-links{display:flex; align-items:center; gap:30px;}
.nav-links a{font-size:15px; font-weight:500; color:var(--plum-soft); transition:color .2s;}
.nav-links a:hover{color:var(--purple-btn);}
.nav-cta{font-size:14px !important; padding:11px 22px !important;}
.nav-toggle{display:none; background:none; padding:6px;}
.nav-toggle svg{width:24px; height:24px;}

@media (max-width:760px){
  .nav-links{
    position:absolute; top:100%; left:0; right:0;
    background:var(--cream); flex-direction:column; align-items:stretch;
    gap:0; padding:8px 0; border-bottom:1px solid var(--line-soft);
    display:none;
  }
  .nav-links.open{display:flex;}
  .nav-links a{padding:14px 28px; border-top:1px solid var(--line-soft);}
  .nav-links .nav-cta{margin:14px 28px;}
  .nav-toggle{display:block;}
}

/* ============ HERO ============ */
.hero{padding:72px 0 0;}
.hero-grid{
  display:grid; grid-template-columns:1.05fr 0.95fr; gap:50px; align-items:center;
}
.hero h1{font-size:clamp(38px,5vw,58px); line-height:1.08; font-weight:600;}
.hero h1 em{font-style:italic; color:var(--purple-btn);}
.hero-sub{margin-top:20px; font-size:18px; color:var(--plum-soft); max-width:460px;}
.hero-actions{margin-top:32px; display:flex; align-items:center; gap:18px; flex-wrap:wrap;}
.hero-caption{font-size:13.5px; color:var(--plum-soft); letter-spacing:.03em;}
.hero-visual{position:relative; display:flex; justify-content:center;}

@media (max-width:880px){
  .hero-grid{grid-template-columns:1fr; text-align:center;}
  .hero-sub{margin-left:auto; margin-right:auto;}
  .hero-actions{justify-content:center;}
  .hero-visual{order:-1; margin-bottom:10px;}
}

/* ============ POUCH ILLUSTRATION ============ */
.pouch-wrap{transition:transform .45s ease;}
.pouch-wrap.size-small{transform:scale(.82);}
.pouch-wrap.size-medium{transform:scale(1);}
.pouch-wrap.size-large{transform:scale(1.16);}
.pouch-body, .pouch-texture{transition:fill .35s ease;}
.pouch.color-beige .pouch-body{fill:var(--beige-swatch);}
.pouch.color-beige .pouch-texture{fill:url(#stitchBeige);}
.pouch.color-khaki .pouch-body{fill:var(--khaki-swatch);}
.pouch.color-khaki .pouch-texture{fill:url(#stitchKhaki);}

/* ============ SHOP / PRODUCT ============ */
.shop{background:var(--cream);}
.product-teaser{
  max-width:560px; margin:0 auto; background:var(--paper); border-radius:var(--radius-lg);
  padding:30px; display:flex; gap:24px; align-items:center;
  box-shadow:0 16px 40px var(--shadow-soft); border:1px solid var(--lilac-line);
}
.teaser-thumb{width:96px; flex:none;}
.teaser-info{flex:1;}
.teaser-info h3{font-size:22px; margin-bottom:4px;}
.teaser-price{color:var(--purple-btn); font-weight:600; margin:4px 0 10px;}
.teaser-line{font-size:14px; color:var(--plum-soft); margin-bottom:14px;}

@media (max-width:560px){
  .product-teaser{flex-direction:column; text-align:center;}
}

.product-detail{margin-top:64px;}
.detail-grid{display:grid; grid-template-columns:0.9fr 1.1fr; gap:56px; align-items:start;}
.detail-visual{
  background:var(--lavender-bg); border-radius:var(--radius-lg);
  padding:40px; display:flex; flex-direction:column; align-items:center; gap:16px;
  position:sticky; top:100px;
}
.fun-fact{
  background:var(--paper); border:1px solid var(--lilac-line); border-radius:999px;
  padding:9px 18px; font-size:13.5px; color:var(--plum-soft); text-align:center;
}
.shown-as{font-size:13px; color:var(--plum-soft); font-style:italic;}

.detail-info h2{font-size:32px;}
.detail-price{font-size:26px; color:var(--purple-btn); font-weight:600; margin-top:6px;}
.desc-box{
  margin-top:22px; background:var(--lilac-pale); border-radius:var(--radius-md);
  padding:20px 22px; font-size:15px; color:var(--plum-ink); border:1px solid var(--lilac-line);
}
.option-group{margin-top:26px;}
.option-label{font-weight:600; font-size:14.5px; margin-bottom:10px; display:block;}
.swatch-row, .size-row{display:flex; gap:12px; flex-wrap:wrap;}

.swatch-btn{
  display:flex; align-items:center; gap:9px; padding:9px 16px 9px 9px;
  border-radius:999px; border:1.5px solid var(--lilac-line); background:var(--paper);
  font-size:14.5px; font-weight:500; transition:border-color .2s, background .2s;
}
.swatch-dot{width:22px; height:22px; border-radius:50%; flex:none; border:1px solid rgba(0,0,0,.08);}
.swatch-btn.active{border-color:var(--purple-btn); background:var(--lilac-pale); box-shadow:0 0 0 2px rgba(92,58,115,.12);}

.size-btn{
  text-align:left; padding:12px 16px; border-radius:var(--radius-sm);
  border:1.5px solid var(--lilac-line); background:var(--paper); min-width:118px;
  transition:border-color .2s, background .2s;
}
.size-btn .size-name{display:block; font-weight:600; font-size:15px;}
.size-btn .size-dim{display:block; font-size:12.5px; color:var(--plum-soft); margin-top:2px;}
.size-btn.active{border-color:var(--purple-btn); background:var(--lilac-pale); box-shadow:0 0 0 2px rgba(92,58,115,.12);}

.qty-row{display:flex; align-items:center; gap:16px; margin-top:26px;}
.qty-stepper{display:flex; align-items:center; border:1.5px solid var(--lilac-line); border-radius:999px; background:var(--paper);}
.qty-stepper button{width:40px; height:40px; font-size:18px; color:var(--purple-btn); font-weight:600;}
.qty-stepper span{min-width:30px; text-align:center; font-weight:600;}
.total-line{font-size:15px; color:var(--plum-soft);}
.total-line strong{color:var(--plum-ink); font-size:17px;}

.detail-cta{margin-top:30px;}
.batch-note{margin-top:14px; font-size:13px; color:var(--plum-soft);}

@media (max-width:860px){
  .detail-grid{grid-template-columns:1fr;}
  .detail-visual{position:static;}
}

/* ============ BUNDLE ============ */
.bundle{background:var(--lavender-bg);}
.bundle-intro{max-width:560px; margin:0 auto 48px;}
.bundle-grid{display:grid; grid-template-columns:1fr; gap:28px; max-width:560px; margin:0 auto;}
.bundle-card{
  background:var(--paper); border-radius:var(--radius-lg); padding:30px;
  border:1px solid var(--lilac-line); box-shadow:0 14px 34px var(--shadow-soft);
  display:flex; flex-direction:column;
}
.bundle-head{display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:6px;}
.bundle-head h3{font-size:22px;}
.save-badge{
  background:var(--purple-btn); color:#fff; font-size:12px; font-weight:600;
  padding:5px 12px; border-radius:999px; white-space:nowrap;
}
.bundle-desc{font-size:14.5px; color:var(--plum-soft); margin-bottom:20px;}
.bundle-slot{
  display:grid; grid-template-columns:auto 1fr 1fr; gap:10px; align-items:center;
  padding:10px 0; border-top:1px solid var(--line-soft);
}
.bundle-slot:first-of-type{border-top:none;}
.bundle-slot label.slot-tag{font-size:13px; font-weight:600; color:var(--plum-soft);}
.bundle-select{
  width:100%; padding:9px 10px; border-radius:var(--radius-sm); border:1.5px solid var(--lilac-line);
  background:var(--cream); font-family:inherit; font-size:13.5px; color:var(--plum-ink);
}
.bundle-price-row{
  display:flex; align-items:baseline; gap:10px; margin:20px 0 18px; padding-top:16px; border-top:1px dashed var(--lilac-line);
}
.bundle-strike{font-size:14px; color:var(--plum-soft); text-decoration:line-through; opacity:.7;}
.bundle-total{font-size:24px; font-weight:600; color:var(--purple-btn);}
.bundle-save{font-size:13px; color:var(--plum-soft);}

@media (max-width:760px){
  .bundle-grid{grid-template-columns:1fr;}
  .bundle-slot{grid-template-columns:1fr 1fr; row-gap:6px;}
  .bundle-slot label.slot-tag{grid-column:1 / -1;}
}

/* ============ HOW IT WORKS ============ */
.how{background:var(--cream);}
.how-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:24px; margin-top:48px;}
.how-step{padding:24px; background:var(--lavender-bg); border-radius:var(--radius-md); border:1px solid var(--lilac-line);}
.how-num{
  font-family:var(--font-display); font-style:italic; font-size:26px; color:var(--lilac-mid);
  display:block; margin-bottom:10px;
}
.how-step h4{font-size:16px; font-weight:600; margin-bottom:6px; font-family:var(--font-body);}
.how-step p{font-size:14px; color:var(--plum-soft);}
.batch-callout{
  margin-top:40px; background:var(--lilac-pale); border:1px solid var(--lilac-line);
  border-radius:var(--radius-md); padding:20px 26px; display:flex; align-items:center;
  justify-content:space-between; gap:20px; flex-wrap:wrap;
}
.batch-callout strong{display:block; font-size:15.5px;}
.batch-callout span{font-size:13.5px; color:var(--plum-soft);}

@media (max-width:880px){
  .how-grid{grid-template-columns:1fr 1fr;}
}
@media (max-width:560px){
  .how-grid{grid-template-columns:1fr;}
}

/* ============ FOOTER ============ */
footer{background:var(--plum-ink); color:#EFE3F2; padding:56px 0 28px;}
.footer-grid{display:flex; justify-content:space-between; gap:40px; flex-wrap:wrap;}
.footer-brand{max-width:340px;}
.footer-brand .logo{color:#fff;}
.footer-brand p{margin-top:14px; font-size:14px; color:#D8C3DD; line-height:1.7;}
.footer-links{display:flex; gap:48px; flex-wrap:wrap;}
.footer-col h5{font-size:13px; text-transform:uppercase; letter-spacing:.12em; color:#C7A0DA; margin-bottom:14px; font-weight:600;}
.footer-col a, .footer-col span{display:block; font-size:14.5px; color:#EFE3F2; margin-bottom:9px;}
.footer-bottom{
  margin-top:46px; padding-top:22px; border-top:1px solid rgba(255,255,255,0.12);
  display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px;
  font-size:13px; color:#B9A0C0;
}
.signature{font-family:var(--font-script); font-size:18px; color:#EFE3F2;}

/* ============ MODAL ============ */
.modal-overlay{
  position:fixed; inset:0; background:rgba(67,41,79,0.45); backdrop-filter:blur(3px);
  display:flex; align-items:center; justify-content:center; padding:20px; z-index:100;
}
.modal{
  background:var(--paper); border-radius:var(--radius-lg); padding:34px; max-width:480px; width:100%;
  max-height:88vh; overflow-y:auto; position:relative; box-shadow:0 30px 60px rgba(67,41,79,0.35);
}
.modal-close{position:absolute; top:18px; right:18px; width:34px; height:34px; border-radius:50%; background:var(--lavender-bg); display:flex; align-items:center; justify-content:center;}
.modal h3{font-size:24px; margin-bottom:18px;}
.order-summary{
  background:var(--lilac-pale); border-radius:var(--radius-sm); padding:14px 16px; font-size:14px;
  color:var(--plum-ink); margin-bottom:22px; white-space:pre-line; line-height:1.7;
}
.field{margin-bottom:16px;}
.field label{display:block; font-size:13.5px; font-weight:600; margin-bottom:6px;}
.field input, .field textarea{
  width:100%; padding:11px 13px; border-radius:var(--radius-sm); border:1.5px solid var(--lilac-line);
  font-family:inherit; font-size:14.5px; background:var(--cream); color:var(--plum-ink); resize:vertical;
}
.field input:focus, .field textarea:focus{border-color:var(--purple-btn);}
.form-disclaimer{font-size:12.5px; color:var(--plum-soft); margin-top:14px; text-align:center;}

.success-state{text-align:center; padding:10px 0;}
.success-check{margin:0 auto 18px;}
.success-state h3{margin-bottom:10px;}
.success-state p{color:var(--plum-soft); font-size:15px; margin-bottom:6px;}
.success-recap{
  margin:18px 0; background:var(--lilac-pale); border-radius:var(--radius-sm); padding:14px 16px;
  font-size:14px; white-space:pre-line; line-height:1.7; text-align:left;
}

</style>
</head>
<body>

<!-- ============ NAV ============ -->
<header class="nav">
  <div class="nav-inner">
    <a href="#home" class="logo" aria-label="AK Cozy Co. home">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none">
        <circle cx="12" cy="12" r="9" stroke="#C7A0DA" stroke-width="2"/>
        <path d="M5 9c4 2 10 2 14 0M5 15c4-2 10-2 14 0" stroke="#5C3A73" stroke-width="1.4" fill="none"/>
      </svg>
      AK Cozy Co.
    </a>
    <button class="nav-toggle" id="navToggle" aria-label="Toggle menu" aria-expanded="false">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 6h18M3 12h18M3 18h18"/></svg>
    </button>
    <nav class="nav-links" id="navLinks">
      <a href="#shop" data-nav="shop">Pouchette</a>
      <a href="#bundle" data-nav="bundle">Bundle Offer</a>
      <a href="#how" data-nav="how">How It Works</a>
      <a href="#shop" data-nav="shop" class="btn nav-cta">Pre-order →</a>
    </nav>
  </div>
</header>

<!-- ============ HERO ============ -->
<section class="hero" id="home">
  <div class="wrap">
    <div class="hero-grid">
      <div>
        <span class="eyebrow">Handmade · Made to order</span>
        <h1>Meet the<br><em>Pouchette.</em></h1>
        <p class="hero-sub">A little crocheted pouch from AK Cozy Co. — soft on the outside, sturdy on the inside, stitched by hand after you order.</p>
        <div class="hero-actions">
          <button class="btn" data-nav="shop" onclick="ensureOpenThenScroll('shop')">Shop the Pouchette</button>
        </div>
        <p class="hero-caption" style="margin-top:16px;">Beige &amp; Khaki · small, medium &amp; large · pre-order now</p>
      </div>
      <div class="hero-visual">
        <div id="heroPouch"></div>
      </div>
    </div>
  </div>
  <div class="scallop on-cream" style="margin-top:64px;"></div>
</section>

<!-- ============ SHOP / PRODUCT ============ -->
<section class="shop section-pad" id="shop">
  <div class="wrap">
    <div class="center" style="margin-bottom:44px;">
      <span class="eyebrow">Our only product — by design</span>
      <h2 style="font-size:34px;">The Pouchette</h2>
    </div>

    <!-- teaser card -->
    <div class="product-teaser" id="teaserCard">
      <div class="teaser-thumb" id="teaserPouch"></div>
      <div class="teaser-info">
        <h3>Pouchette</h3>
        <p class="teaser-price">From RM 4</p>
        <p class="teaser-line">One pouch, three sizes, made just for you.</p>
        <button class="btn" id="viewDetailsBtn" onclick="openProduct(true)">View colors &amp; sizes</button>
      </div>
    </div>

    <!-- full detail (revealed on click) -->
    <div class="product-detail hidden" id="productDetail">
      <div class="detail-grid">
        <div class="detail-visual">
          <div id="detailPouch"></div>
          <p class="shown-as" id="shownAs">Shown in Beige, Medium</p>
          <div class="fun-fact">🧶 About 2,400 single crochet stitches go into every Medium Pouchette</div>
        </div>
        <div class="detail-info">
          <h2>Pouchette</h2>
          <p class="detail-price" id="detailPrice">$24</p>

          <div class="desc-box">
            Pouchette is our one and only design — a hand-crocheted pouch made stitch by stitch in three sizes (small, medium, and large) so it can hold whatever you carry close, from lip balm to your everyday essentials.
          </div>

          <div class="option-group">
            <span class="option-label">Colour</span>
            <div class="swatch-row">
              <button class="swatch-btn active" data-color="beige" onclick="selectColor('beige')" style="pointer-events:none; opacity:0.85;">
                <span class="swatch-dot" style="background:linear-gradient(135deg,#E4D3B8 50%,#8C7A52 50%);"></span> Beige &amp; Khaki
              </button>
            </div>
          </div>

          <div class="option-group">
            <span class="option-label">Size</span>
            <div class="size-row">
              <button class="size-btn" data-size="small" onclick="selectSize('small')">
                <span class="size-name">Small</span><span class="size-dim">4 × 5 in</span>
              </button>
              <button class="size-btn active" data-size="medium" onclick="selectSize('medium')">
                <span class="size-name">Medium</span><span class="size-dim">6 × 7 in</span>
              </button>
              <button class="size-btn" data-size="large" onclick="selectSize('large')">
                <span class="size-name">Large</span><span class="size-dim">8 × 9 in</span>
              </button>
            </div>
          </div>

          <div class="qty-row">
            <span class="option-label" style="margin:0;">Quantity</span>
            <div class="qty-stepper">
              <button onclick="changeQty(-1)" aria-label="Decrease quantity">−</button>
              <span id="qtyDisplay">1</span>
              <button onclick="changeQty(1)" aria-label="Increase quantity">+</button>
            </div>
            <span class="total-line">Total: <strong id="totalPrice">$24</strong></span>
          </div>

          <div class="detail-cta">
            <button class="btn btn-block" onclick="openMainOrderModal()">Pre-order the Pouchette →</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ BUNDLE OFFER (revealed with product) ============ -->
<section class="bundle section-pad hidden" id="bundleSection">
  <div class="scallop on-lavender flip" style="margin-top:-1px;"></div>
  <div class="wrap" style="padding-top:64px;">
    <div class="center bundle-intro">
      <span class="eyebrow">Save when you bundle</span>
      <h2 style="font-size:34px;" id="bundle">Bundle Offer</h2>
      <p style="margin-top:14px; color:var(--plum-soft); font-size:15.5px;">Mix colors and sizes, or grab one of each — bundles ship together and save you a little extra.</p>
    </div>

    <div class="bundle-grid">
      <!-- TRIO -->
      <div class="bundle-card">
        <div class="bundle-head">
          <h3>The Trio</h3>
          <span class="save-badge">Best Value</span>
        </div>
        <p class="bundle-desc">One of each size — small, medium &amp; large. The easiest way to try them all, or gift all three.</p>

        <div class="bundle-slot" style="display:flex; gap:10px; padding:10px 0; border-top:none;">
          <span class="slot-tag">Small · Medium · Large</span>
          <span style="font-size:13.5px; color:var(--plum-soft);">Beige &amp; Khaki</span>
        </div>

        <div class="bundle-price-row">
          <span class="bundle-total" id="trioTotal">RM 20</span>
        </div>
        <div style="margin-top:18px;">
          <button class="btn btn-block btn-ghost" onclick="openBundleModal('trio')">Pre-order the Trio</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ HOW IT WORKS ============ -->
<section class="how section-pad" id="how">
  <div class="wrap">
    <div class="center">
      <span class="eyebrow">How pre-order works</span>
      <h2 style="font-size:34px;">From order to your doorstep</h2>
    </div>
    <div class="how-grid">
      <div class="how-step"><span class="how-num">01</span><h4>Place your pre-order</h4><p>Choose your color, size (or bundle) and reserve your spot in the current batch.</p></div>
      <div class="how-step"><span class="how-num">02</span><h4>We crochet it for you</h4><p>Every Pouchette is made by hand after you order — usually within 5–7 days.</p></div>
      <div class="how-step"><span class="how-num">03</span><h4>Quality check &amp; wrap</h4><p>Each piece is checked stitch by stitch, then wrapped with care.</p></div>
      <div class="how-step"><span class="how-num">04</span><h4>Shipped to you</h4><p>You'll get a tracking number by email as soon as it's on its way.</p></div>
    </div>
    <div class="batch-callout">
      <div>
        <strong>Current batch</strong>
        <span>Orders close June 30 · ships within 2 weeks of close</span>
      </div>
      <button class="btn" onclick="ensureOpenThenScroll('shop')">Join this batch</button>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer>
  <div class="wrap">
    <div class="footer-grid">
      <div class="footer-brand">
        <span class="logo">AK Cozy Co.</span>
      </div>
      <div class="footer-links">
        <div class="footer-col">
          <h5>Shop</h5>
          <a href="#shop">Pouchette</a>
          <a href="#bundle">Bundle Offer</a>
          <a href="#how">How it works</a>
        </div>
        <div class="footer-col">
          <h5>Say hello</h5>
          <span>hello@akcozyco.com</span>
          <span>@akcozyco</span>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 AK Cozy Co. All rights reserved.</span>
      <span class="signature">made with love — AK 🤍</span>
    </div>
  </div>
</footer>

<!-- ============ MODAL ============ -->
<div class="modal-overlay hidden" id="modalOverlay" role="dialog" aria-modal="true">
  <div class="modal">
    <button class="modal-close" id="modalCloseBtn" aria-label="Close">✕</button>

    <div id="modalFormState">
      <h3>Confirm your pre-order</h3>
      <div class="order-summary" id="orderSummary"></div>
      <form id="preorderForm">
        <div class="field"><label for="fName">Full name</label><input type="text" id="fName" required></div>
        <div class="field"><label for="fEmail">Email</label><input type="email" id="fEmail" required></div>
        <div class="field"><label for="fNotes">Notes (optional)</label><textarea id="fNotes" rows="2"></textarea></div>
        <button type="submit" class="btn btn-block">Confirm Pre-order</button>
        <p class="form-disclaimer">We'll follow up by email within 1–2 days to confirm details and arrange payment.</p>
      </form>
    </div>

    <div id="modalSuccessState" class="success-state hidden">
      <svg class="success-check" width="56" height="56" viewBox="0 0 56 56" fill="none">
        <circle cx="28" cy="28" r="26" stroke="#5C3A73" stroke-width="2.5"/>
        <path d="M17 29l7 7 15-16" stroke="#5C3A73" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
      <h3>You're in! 🤍</h3>
      <p>Your pre-order has been received. We'll email you within 1–2 days to confirm payment and details.</p>
      <div class="success-recap" id="successRecap"></div>
      <button class="btn btn-block" onclick="closeModal()">Close</button>
    </div>
  </div>
</div>

<!-- ============ SVG DEFS (stitch textures, reused by all pouch instances) ============ -->
<svg width="0" height="0" style="position:absolute;">
  <defs>
    <pattern id="stitchBeige" width="13" height="9" patternUnits="userSpaceOnUse">
      <path d="M0,9 L6.5,0 L13,9" fill="none" stroke="#B79C72" stroke-width="1.3" opacity="0.55"/>
    </pattern>
    <pattern id="stitchKhaki" width="13" height="9" patternUnits="userSpaceOnUse">
      <path d="M0,9 L6.5,0 L13,9" fill="none" stroke="#5E5036" stroke-width="1.3" opacity="0.55"/>
    </pattern>
  </defs>
</svg>

<script>
/* ============ POUCH SVG TEMPLATE ============ */
function pouchSVG(size){
  return `
  <div class="pouch-wrap size-${size}">
    <svg class="pouch color-beige" id="POUCHID" width="200" height="220" viewBox="0 0 200 220">
      <circle cx="100" cy="118" r="92" fill="var(--lilac-pale)" opacity="0.55"/>
      <path d="M80,46 Q60,26 65,13" stroke="#CBB994" stroke-width="4" fill="none" stroke-linecap="round"/>
      <path d="M120,46 Q140,26 135,13" stroke="#CBB994" stroke-width="4" fill="none" stroke-linecap="round"/>
      <circle cx="65" cy="13" r="4" fill="#CBB994"/>
      <circle cx="135" cy="13" r="4" fill="#CBB994"/>
      <ellipse cx="100" cy="56" rx="34" ry="15" class="pouch-body"/>
      <rect x="40" y="56" width="120" height="118" rx="38" ry="42" class="pouch-body"/>
      <rect x="40" y="56" width="120" height="118" rx="38" ry="42" class="pouch-texture"/>
      <ellipse cx="100" cy="56" rx="34" ry="15" class="pouch-texture"/>
    </svg>
  </div>`;
}
document.getElementById('heroPouch').innerHTML = pouchSVG('large').replace('POUCHID','heroSvg');
document.getElementById('teaserPouch').innerHTML = pouchSVG('small').replace('POUCHID','teaserSvg');
document.getElementById('detailPouch').innerHTML = pouchSVG('medium').replace('POUCHID','detailSvg');

/* ============ STATE ============ */
const PRICING = { small:4, medium:8, large:12 };
const SIZE_LABEL = { small:'Small', medium:'Medium', large:'Large' };
const COLOR_LABEL = { beige:'Beige & Khaki', khaki:'Beige & Khaki' };
const FUN_FACTS = {
  small:'🧶 About 1,500 single crochet stitches go into every Small Pouchette',
  medium:'🧶 About 2,400 single crochet stitches go into every Medium Pouchette',
  large:'🧶 About 3,300 single crochet stitches go into every Large Pouchette'
};
let selection = { color:'beige', size:'medium', qty:1 };
let productOpened = false;
let pendingOrder = null; // built right before opening modal

function fmt(n){ return 'RM ' + Math.round(n); }

function applyPouchVisual(rootEl, color, size){
  const wrap = rootEl.querySelector('.pouch-wrap');
  const svg = rootEl.querySelector('.pouch');
  wrap.setAttribute('class', 'pouch-wrap size-' + size);
  svg.setAttribute('class', 'pouch color-' + color);
}

function refreshHeroHero(){
  applyPouchVisual(document.getElementById('heroPouch'), 'beige', 'large');
}
refreshHeroHero();
applyPouchVisual(document.getElementById('teaserPouch'), 'beige', 'small');

function refreshDetailVisual(){
  applyPouchVisual(document.getElementById('detailPouch'), selection.color, selection.size);
  document.getElementById('shownAs').textContent = 'Shown in ' + COLOR_LABEL[selection.color] + ', ' + SIZE_LABEL[selection.size];
  document.querySelector('.fun-fact').textContent = FUN_FACTS[selection.size];
}
refreshDetailVisual();

/* ============ NAV ============ */
const navToggle = document.getElementById('navToggle');
const navLinks = document.getElementById('navLinks');
navToggle.addEventListener('click', ()=>{
  const open = navLinks.classList.toggle('open');
  navToggle.setAttribute('aria-expanded', open);
});
navLinks.querySelectorAll('a').forEach(a=>{
  a.addEventListener('click', (e)=>{
    navLinks.classList.remove('open');
    const target = a.dataset.nav;
    if(target){ e.preventDefault(); ensureOpenThenScroll(target); }
  });
});

/* ============ PRODUCT REVEAL ============ */
function openProduct(animate){
  if(productOpened) return;
  productOpened = true;
  const detail = document.getElementById('productDetail');
  const bundle = document.getElementById('bundleSection');
  detail.classList.remove('hidden');
  bundle.classList.remove('hidden');
  if(animate){
    detail.classList.add('fade-in');
    bundle.classList.add('fade-in');
  }
  document.getElementById('viewDetailsBtn').textContent = 'Viewing colors & sizes ↓';
}

function ensureOpenThenScroll(id){
  const wasOpen = productOpened;
  if(!wasOpen) openProduct(true);
  setTimeout(()=>{
    const el = document.getElementById(id);
    if(el) el.scrollIntoView({behavior:'smooth', block:'start'});
  }, wasOpen ? 0 : 200);
}

/* ============ MAIN PRODUCT OPTIONS ============ */
function selectColor(color){
  selection.color = color;
  document.querySelectorAll('#productDetail .swatch-btn').forEach(b=>{
    b.classList.toggle('active', b.dataset.color === color);
  });
  refreshDetailVisual();
}

function selectSize(size){
  selection.size = size;
  document.querySelectorAll('#productDetail .size-btn').forEach(b=>{
    b.classList.toggle('active', b.dataset.size === size);
  });
  refreshDetailVisual();
  updateMainPrice();
}

function changeQty(delta){
  selection.qty = Math.min(10, Math.max(1, selection.qty + delta));
  document.getElementById('qtyDisplay').textContent = selection.qty;
  updateMainPrice();
}

function updateMainPrice(){
  const unit = PRICING[selection.size];
  document.getElementById('detailPrice').textContent = fmt(unit);
  document.getElementById('totalPrice').textContent = fmt(unit * selection.qty);
}
updateMainPrice();

/* ============ BUNDLES ============ */
function updateDuo(){
  const s1 = document.getElementById('duoSize1').value;
  const c1 = document.getElementById('duoColor1').value;
  const s2 = document.getElementById('duoSize2').value;
  const c2 = document.getElementById('duoColor2').value;
  const subtotal = PRICING[s1] + PRICING[s2];
  const total = subtotal * 0.9;
  document.getElementById('duoStrike').textContent = fmt(subtotal);
  document.getElementById('duoTotal').textContent = fmt(total);
  document.getElementById('duoSave').textContent = 'You save ' + fmt(subtotal - total);
}
function updateTrio(){
  const subtotal = PRICING.small + PRICING.medium + PRICING.large;
  const total = subtotal * 0.85;
  document.getElementById('trioStrike').textContent = fmt(subtotal);
  document.getElementById('trioTotal').textContent = fmt(total);
  document.getElementById('trioSave').textContent = 'You save ' + fmt(subtotal - total);
}
/* Duo removed; Trio price is fixed at RM 20 */

/* ============ MODAL ============ */
const modalOverlay = document.getElementById('modalOverlay');
const modalFormState = document.getElementById('modalFormState');
const modalSuccessState = document.getElementById('modalSuccessState');
const orderSummaryEl = document.getElementById('orderSummary');
const preorderForm = document.getElementById('preorderForm');

function openMainOrderModal(){
  const unit = PRICING[selection.size];
  pendingOrder = {
    lines:[`${selection.qty} × Pouchette — ${COLOR_LABEL[selection.color]}, ${SIZE_LABEL[selection.size]}`],
    total: unit * selection.qty
  };
  showOrderModal();
}

function openBundleModal(kind){
  if(kind === 'duo'){
    const s1 = document.getElementById('duoSize1').value;
    const c1 = document.getElementById('duoColor1').value;
    const s2 = document.getElementById('duoSize2').value;
    const c2 = document.getElementById('duoColor2').value;
    const subtotal = PRICING[s1] + PRICING[s2];
    pendingOrder = {
      lines:[
        'The Duo Bundle (10% off)',
        `1 × Pouchette — ${COLOR_LABEL[c1]}, ${SIZE_LABEL[s1]}`,
        `1 × Pouchette — ${COLOR_LABEL[c2]}, ${SIZE_LABEL[s2]}`
      ],
      total: subtotal * 0.9
    };
  } else {
    pendingOrder = {
      lines:[
        'The Trio Bundle',
        '1 × Pouchette — Beige & Khaki, Small',
        '1 × Pouchette — Beige & Khaki, Medium',
        '1 × Pouchette — Beige & Khaki, Large'
      ],
      total: 20
    };
  }
  showOrderModal();
}

function showOrderModal(){
  modalFormState.classList.remove('hidden');
  modalSuccessState.classList.add('hidden');
  orderSummaryEl.textContent = pendingOrder.lines.join('\n') + `\n\nTotal: ${fmt(pendingOrder.total)}`;
  preorderForm.reset();
  modalOverlay.classList.remove('hidden');
  document.getElementById('fName').focus();
}

function closeModal(){
  modalOverlay.classList.add('hidden');
}
document.getElementById('modalCloseBtn').addEventListener('click', closeModal);
modalOverlay.addEventListener('click', (e)=>{ if(e.target === modalOverlay) closeModal(); });
document.addEventListener('keydown', (e)=>{ if(e.key === 'Escape' && !modalOverlay.classList.contains('hidden')) closeModal(); });

preorderForm.addEventListener('submit', async function(e){
  e.preventDefault();
  const submitBtn = preorderForm.querySelector('button[type="submit"]');
  submitBtn.disabled = true;
  submitBtn.textContent = 'Sending…';

  const name = document.getElementById('fName').value.trim();
  const email = document.getElementById('fEmail').value.trim();
  const notes = document.getElementById('fNotes').value.trim();
  const orderDetails = pendingOrder.lines.join('\n') + `\n\nTotal: ${fmt(pendingOrder.total)}`;

  try {
    const res = await fetch('https://formspree.io/f/xzdldzza', {
      method: 'POST',
      headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
      body: JSON.stringify({
        name,
        email,
        order: orderDetails,
        notes: notes || '—'
      })
    });

    if(res.ok){
      const recap = `Name: ${name}\n` + pendingOrder.lines.join('\n') + `\n\nTotal: ${fmt(pendingOrder.total)}`;
      document.getElementById('successRecap').textContent = recap;
      modalFormState.classList.add('hidden');
      modalSuccessState.classList.remove('hidden');
    } else {
      alert('Something went wrong. Please try again or contact us directly.');
    }
  } catch(err) {
    alert('Could not send your order — please check your connection and try again.');
  } finally {
    submitBtn.disabled = false;
    submitBtn.textContent = 'Confirm Pre-order';
  }
});
</script>
</body>
</html>
