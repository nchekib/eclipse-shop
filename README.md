[index.html](https://github.com/user-attachments/files/36974088/index.html)
# eclipse-shop<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ECLIPSE — The Collection</title>
<meta name="description" content="ECLIPSE necklaces. Take one down from the rail, zoom to the pendant, cash on delivery in Algeria.">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%23b3121d'/%3E%3Ccircle cx='16' cy='16' r='7' fill='none' stroke='%23fff' stroke-width='4'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:ital,wdth,wght@0,62..125,100..900;1,62..125,100..900&display=swap" rel="stylesheet">
<style>
:root{--stage:#ece8e6;--ink:#12161c;--accent:#b3121d;--u:min(100vw/1440,100svh/900);--m:calc(45*var(--u))}
*{box-sizing:border-box;margin:0;padding:0}
html{background:var(--stage);-webkit-text-size-adjust:100%}
body{font-family:Archivo,Arial,sans-serif;color:var(--ink);background:var(--stage);overflow-x:hidden;-webkit-font-smoothing:antialiased}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
.cap{font-stretch:125%;font-weight:600;font-size:max(11px,calc(11.5*var(--u)));letter-spacing:.11em;line-height:1.65;text-transform:uppercase}
nav{position:fixed;z-index:50;inset:0 0 auto 0;height:calc(74*var(--u));padding:0 var(--m);display:flex;align-items:center;justify-content:space-between;background:var(--stage)}
.logo{font-stretch:62%;font-weight:800;font-size:calc(34*var(--u));letter-spacing:-.025em;text-decoration:none;color:inherit;line-height:1}
.nr{display:flex;align-items:center;gap:calc(34*var(--u))}
.count{display:flex;align-items:center;gap:.8em;text-decoration:none;color:inherit}
.count b{display:grid;place-items:center;min-width:2.1em;height:2.1em;background:var(--accent);color:#fff;letter-spacing:0;font-weight:700;border-radius:8px}
#menuBtn{width:calc(34*var(--u));min-width:28px;height:calc(34*var(--u));min-height:28px;display:grid;align-content:center;gap:max(6px,calc(8*var(--u)))}
#menuBtn i{display:block;height:1.5px;background:var(--ink);transition:transform .35s}
#menuBtn[aria-expanded=true] i:first-child{transform:translateY(calc((max(6px,8*var(--u)) + 1.5px)/2)) rotate(45deg)}
#menuBtn[aria-expanded=true] i:last-child{transform:translateY(calc((max(6px,8*var(--u)) + 1.5px)/-2)) rotate(-45deg)}
#menu{position:absolute;top:100%;right:var(--m);background:var(--ink);color:#fff;padding:.7em 0;visibility:hidden;opacity:0;transform:translateY(-8px);transition:opacity .25s,transform .35s,visibility .25s;border-radius:14px}
#menu.on{visibility:visible;opacity:1;transform:none}
#menu a{display:block;color:inherit;text-decoration:none;font-stretch:62%;font-weight:700;font-size:max(24px,calc(30*var(--u)));padding:.25em 1em;letter-spacing:-.01em;text-transform:none}
#menu a:hover{color:#ff9a94}
main{padding-top:0}
#view-products #productsSection{padding-top:calc(110*var(--u))}
section{position:relative;user-select:none;-webkit-user-select:none}
/* ---------- rail ---------- */
#rail{height:100svh;overflow:hidden}
#bar{position:absolute;left:0;right:0;height:max(3px,calc(4*var(--u)));background:linear-gradient(#b9b6b5,#77787a 45%,#4e5154)}
#rail h1{position:absolute;left:50%;bottom:calc(40*var(--u));transform:translateX(-50%);font-stretch:62%;font-weight:700;font-size:calc(126*var(--u));line-height:.9;letter-spacing:-.015em;white-space:nowrap;pointer-events:none;text-transform:uppercase}
.season{position:absolute;left:var(--m);bottom:calc(46*var(--u))}
.note{position:absolute;right:var(--m);bottom:calc(46*var(--u));text-align:right}
.slot{position:absolute;transform-origin:50% 0;will-change:transform;touch-action:pan-y;display:block;padding:0}
.slot svg{display:block;width:100%;height:100%;overflow:visible}
.zoomWrap{position:absolute;inset:0;transform-origin:50% 72%;transition:transform .55s cubic-bezier(.36,0,.1,1);will-change:transform}
.slot.zoomed .zoomWrap{transform:scale(1.8)}
#piece{position:absolute;right:var(--m);top:calc(174*var(--u));width:calc(404*var(--u));visibility:hidden;opacity:0;cursor:default;z-index:6}
#piece h2{font-stretch:62%;font-weight:700;font-size:calc(50*var(--u));letter-spacing:-.025em;line-height:1;margin:calc(12*var(--u)) 0 calc(18*var(--u));white-space:nowrap}
.price{font-weight:700;font-size:max(14px,calc(20*var(--u)))}
#piece .price{margin:calc(20*var(--u)) 0}
.copy{font-size:max(12px,calc(16*var(--u)));line-height:1.5}
#piece .comp{border-bottom:1px solid rgba(18,22,28,.5);padding:calc(18*var(--u)) 0 calc(8*var(--u));margin-bottom:calc(16*var(--u))}
.sizes{display:flex;gap:calc(9*var(--u));flex-wrap:wrap}
.sizes button{font-stretch:115%;font-weight:600;font-size:max(11px,calc(11.5*var(--u)));min-width:max(24px,calc(33*var(--u)));height:max(24px,calc(33*var(--u)));border:1px solid rgba(18,22,28,.7);transition:background .2s,color .2s;padding:0 .4em;border-radius:9px}
.sizes button:hover{background:rgba(18,22,28,.1)}
.sizes button[aria-pressed=true]{background:var(--ink);color:#fff}
#piece .sizes{margin-top:calc(9*var(--u))}#piece .sizes button{min-width:calc(52*var(--u));height:max(26px,calc(36*var(--u)))}
.btn{font-stretch:125%;font-weight:700;font-size:max(11px,calc(12.5*var(--u)));letter-spacing:.1em;background:var(--ink);color:#fff;height:max(32px,calc(50*var(--u)));padding:0 .6em;white-space:nowrap;transition:background .25s,color .25s;border-radius:14px}
.btn:hover{background:#343a44}
.btn.on{background:var(--accent)}
.btn.line{background:none;color:var(--ink);border:1px solid var(--ink)}.btn.line:hover{background:var(--ink);color:#fff}
.acts{display:grid;grid-template-columns:1fr 1fr;gap:calc(13*var(--u));margin:calc(30*var(--u)) 0 calc(12*var(--u))}
#zoomBtn{width:100%}
#back{position:absolute;right:var(--m);top:calc(88*var(--u));visibility:hidden;opacity:0;padding:.6em 0 .3em;min-height:27px;border-bottom:1.5px solid var(--ink);z-index:7}
#back:hover{color:var(--accent);border-color:var(--accent)}
/* ---------- slideshow ---------- */
#looks{height:100svh;overflow:hidden}
#stage{position:absolute;left:0;top:0;touch-action:pan-y;width:100%}
.model{position:absolute;transform-origin:50% 38%;will-change:transform,opacity;display:block}
.model svg{display:block;width:100%;height:100%;overflow:visible}
.model::before{content:"";position:absolute;left:8%;right:8%;bottom:-1.2%;height:3.4%;border-radius:50%;background:radial-gradient(closest-side,rgba(40,28,24,.36),rgba(40,28,24,0))}
#lookCap{position:absolute;left:var(--m);bottom:calc(46*var(--u));z-index:12}
#lookCap h2{font-stretch:62%;font-weight:700;font-size:calc(54*var(--u));letter-spacing:-.025em;line-height:.95;margin:.12em 0 .25em}
.arrow{position:absolute;top:calc(300*var(--u));width:calc(44*var(--u));height:calc(44*var(--u));min-width:36px;min-height:36px;display:grid;place-items:center;border:1px solid rgba(18,22,28,.7);background:var(--stage);z-index:13;font-size:20px;line-height:1;border-radius:50%}
.arrow:hover{background:var(--ink);color:#fff}
#prevBtn{left:var(--m)}#nextBtn{right:var(--m)}
.fly{position:absolute;inset:0;pointer-events:none;z-index:20;overflow:hidden}
/* jewelry box fly animation */
#jewelBox{position:fixed;z-index:80;width:120px;height:96px;pointer-events:none;visibility:hidden;transform-origin:50% 100%}
#jewelBox .base{position:absolute;left:0;right:0;bottom:0;height:62px;background:#12161c;border:1px solid #12161c;display:grid;place-items:center;color:#ece8e6;font-stretch:62%;font-weight:800;letter-spacing:.18em;font-size:13px;border-radius:0 0 12px 12px}
#jewelBox .lid{position:absolute;left:0;right:0;top:0;height:38px;background:#ece8e6;border:1px solid #12161c;transform-origin:50% 0%;transition:transform .45s cubic-bezier(.36,0,.1,1);border-radius:12px 12px 0 0}
#jewelBox.open .lid{transform:rotateX(62deg)}
#jewelBox .mini{position:absolute;left:50%;top:26px;width:52px;height:68px;margin-left:-26px;transition:transform .45s cubic-bezier(.36,0,.1,1),opacity .45s}
#jewelBox.closed .mini{transform:translateY(34px) scale(.7);opacity:0}
#cur{position:fixed;left:0;top:0;z-index:60;width:68px;height:68px;margin:-34px 0 0 -34px;border-radius:50%;display:grid;place-items:center;color:#fff;background:var(--ink);font-stretch:125%;font-weight:700;font-size:11px;letter-spacing:.09em;pointer-events:none;opacity:0;transition:opacity .25s,background-color .25s}
#hint{position:absolute;left:50%;translate:-50% 0;display:none;align-items:center;gap:.7em;background:var(--ink);color:#fff;padding:.65em 1.1em;white-space:nowrap;transition:opacity .5s;pointer-events:none;z-index:5;border-radius:999px}
.pre .slot,.pre h1,.pre .season,.pre .note{opacity:0}
/* ---------- products ---------- */
#productsSection{padding:calc(30*var(--u)) var(--m) calc(70*var(--u))}
#productsSection .secHead{display:flex;justify-content:space-between;align-items:flex-end;gap:20px;margin-bottom:calc(26*var(--u))}
#productsSection h2.big{font-stretch:62%;font-weight:700;font-size:calc(84*var(--u));letter-spacing:-.03em;line-height:.9}
#grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:calc(34*var(--u)) calc(26*var(--u))}
.card{opacity:0;transform:translateY(-14px)}
.card.in{animation:dropIn .7s cubic-bezier(.34,.08,.22,1) forwards}
@keyframes dropIn{to{opacity:1;transform:translateY(0)}}
.miniRail{position:relative;height:calc(215*var(--u));border-bottom:1px solid rgba(18,22,28,.25)}
.miniRail .rbar{position:absolute;left:0;right:0;top:12px;height:max(2px,calc(3*var(--u)));background:linear-gradient(#b9b6b5,#5e6164)}
.miniSlot{position:absolute;left:50%;top:10px;width:calc(128*var(--u));height:calc(190*var(--u));margin-left:calc(-64*var(--u));transform-origin:50% 0}
.miniSlot svg{width:100%;height:100%;overflow:visible;display:block}
.card:hover .miniSlot,.card:focus-within .miniSlot{animation:sway 1.6s cubic-bezier(.36,0,.1,1) infinite alternate}
@keyframes sway{from{transform:rotate(-3.2deg)}to{transform:rotate(3.2deg)}}
.card h3{font-stretch:62%;font-weight:700;font-size:max(19px,calc(27*var(--u)));letter-spacing:-.015em;line-height:1.05;margin:calc(14*var(--u)) 0 calc(7*var(--u))}
.card .copy{font-size:max(12px,calc(13.5*var(--u)));line-height:1.45;min-height:2.9em}
.card .price{font-size:max(14px,calc(18*var(--u)));margin:calc(10*var(--u)) 0}
.card .sizes{margin-bottom:calc(14*var(--u))}
.card .sizes button{flex:1}
.card .acts{margin:0}
.card .btn{height:max(32px,calc(44*var(--u)));font-size:max(10px,calc(11.5*var(--u)));padding:0 .4em}
.card h3.hot{color:var(--accent)}
/* ---------- cart / checkout ---------- */
.page{padding:calc(104*var(--u)) var(--m) calc(80*var(--u));max-width:1180px;margin:0 auto}
.page h2.big{font-stretch:62%;font-weight:700;font-size:calc(84*var(--u));letter-spacing:-.03em;line-height:.9;margin-bottom:calc(24*var(--u))}
.cartRow{display:grid;grid-template-columns:96px 1fr auto;gap:18px;align-items:center;border-top:1px solid rgba(18,22,28,.45);padding:18px 0}
.cartRow .thumb{width:82px;height:104px}
.cartRow .thumb svg{width:100%;height:100%;overflow:visible}
.cartRow h3{font-stretch:62%;font-weight:700;font-size:24px;letter-spacing:-.015em}
.qty{display:inline-flex;align-items:center;gap:10px;margin-top:8px;flex-wrap:wrap}
.qty button:not(.removeBtn){width:30px;height:30px;border:1px solid rgba(18,22,28,.7);display:grid;place-items:center;font-weight:700;border-radius:9px;flex:none}
.qty button:not(.removeBtn):hover{background:var(--ink);color:#fff}
.removeBtn{width:auto;height:auto;border:0;border-bottom:1.5px solid var(--ink);padding:.3em .1em;display:inline-block;border-radius:0}
.removeBtn:hover{color:var(--accent);border-color:var(--accent);background:none}
.totalRow{display:flex;justify-content:space-between;align-items:center;border-top:2px solid var(--ink);padding:18px 0;font-weight:700;font-size:20px}
.emptyCart{border-top:1px solid rgba(18,22,28,.45);padding:34px 0}
form.checkout{display:grid;grid-template-columns:1fr 1fr;gap:16px 22px;margin-top:10px}
form.checkout .full{grid-column:1/-1}
.field label{display:block;font-stretch:125%;font-weight:600;font-size:11.5px;letter-spacing:.11em;text-transform:uppercase;margin-bottom:7px}
.field input,.field textarea,.field select{width:100%;font:inherit;font-size:16px;color:var(--ink);background:transparent;border:1px solid rgba(18,22,28,.7);padding:12px 12px;border-radius:12px}
.delivOpts{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.delivOpt{border:1px solid rgba(18,22,28,.7);border-radius:14px;padding:12px 14px;display:flex;gap:10px;align-items:flex-start;cursor:pointer;transition:background .2s,color .2s}
.delivOpt input{width:auto!important;margin-top:3px;accent-color:var(--accent)}
.delivOpt b{display:block;font-stretch:62%;font-weight:700;font-size:19px;letter-spacing:-.01em}
.delivOpt span{font-size:13px;opacity:.75}
.delivOpt:has(input:checked){background:var(--ink);color:#fff}
.delivOpt:has(input:checked) span{opacity:.85}
.field.bad .delivOpt{border-color:var(--accent)}
#coSummary{line-height:1.9;white-space:pre-line}
.field input:focus,.field textarea:focus,.field select:focus{outline:2px solid var(--accent);outline-offset:1px}
.field.bad input,.field.bad textarea,.field.bad select{border-color:var(--accent);background:rgba(179,18,29,.06)}
.err{display:none;color:var(--accent);font-size:12px;margin-top:5px;font-weight:600}
.field.bad .err{display:block}
#demoNote{display:none;border:1px solid var(--ink);padding:20px;margin-top:22px;background:#fff;border-radius:16px}
#demoNote.on{display:block}
#demoNote h3{font-stretch:62%;font-weight:700;font-size:28px;margin-bottom:8px}
.hidden{display:none!important}
footer{padding:26px var(--m);border-top:1px solid rgba(18,22,28,.35);display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap}
/* compact: phones */
.compact{--u:max(.86px,min(100vw/390,100svh/780));--m:calc(18*var(--u))}
.compact .cap{font-size:max(11px,calc(10.5*var(--u)));letter-spacing:.08em}
.compact nav{height:calc(58*var(--u))}
.compact main{padding-top:0}
.compact .page{padding-top:calc(84*var(--u))}
.compact .logo{font-size:calc(30*var(--u))}
.compact #rail{height:auto;min-height:max(100svh,calc(700*var(--u)))}
.compact #rail h1{font-size:calc(52*var(--u));bottom:calc(104*var(--u))}
.compact .season{bottom:calc(20*var(--u));line-height:1.5}
.compact .note{bottom:calc(20*var(--u));line-height:1.5}
.compact .season,.compact .note{font-size:max(11px,calc(8.6*var(--u)));letter-spacing:.02em;font-stretch:105%}
.compact .season{max-width:36%}
.compact .note{max-width:54%}
.compact #hint{display:flex}
.compact #back{top:calc(64*var(--u))}
.compact #piece{left:var(--m);right:var(--m);width:auto;max-width:calc(420*var(--u));margin:0 auto;top:calc(442*var(--u))}
.compact #piece h2{font-size:calc(38*var(--u));margin:calc(4*var(--u)) 0 calc(6*var(--u))}
.compact #piece .price{margin:calc(8*var(--u)) 0}
.compact #piece .copy{font-size:max(12px,calc(13*var(--u)));line-height:1.4}
.compact #piece .comp{padding:calc(8*var(--u)) 0 calc(5*var(--u));margin-bottom:calc(8*var(--u))}
.compact #piece .acts{margin:calc(12*var(--u)) 0 calc(8*var(--u))}
.compact .btn{height:max(36px,calc(44*var(--u)))}
.compact #looks{height:auto;min-height:740px;overflow:clip}
.compact #lookCap{left:var(--m);bottom:16px;max-width:72%}
.compact #lookCap h2{font-size:calc(40*var(--u))}
.compact .arrow{top:calc(420*var(--u));bottom:auto}
.compact #grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:26px 14px}
.compact #productsSection h2.big,.compact .page h2.big{font-size:calc(52*var(--u))}
.compact .card .btn{letter-spacing:.04em}
.compact form.checkout{grid-template-columns:1fr}
.compact .cartRow{grid-template-columns:72px 1fr auto}
@media (max-width:374px){.compact .season{max-width:76px}.compact .season span{display:none}}
@media (max-width:350px){.compact .card h3{font-size:17px}.compact .card .btn{padding:0 .2em}}
@media (prefers-reduced-motion:reduce){*{transition-duration:.01s!important;animation-duration:.01s!important}}
</style>
</head>
<body class="pre">
<nav>
  <a class="logo" href="#" data-view="home">ECLIPSE</a>
  <div class="nr">
    <a class="count cap" href="#" data-view="cart" aria-live="polite">CART <b id="n">0</b></a>
    <button id="menuBtn" aria-label="Menu" aria-expanded="false" aria-controls="menu"><i></i><i></i></button>
  </div>
  <div id="menu"><a href="#" data-view="home">Home</a><a href="#" data-view="products">Products</a><a href="#" data-view="cart">Cart</a></div>
</nav>

<main>
<!-- ============ HOME VIEW ============ -->
<div id="view-home">
<section id="rail" aria-label="The Collection rail">
  <div id="bar"></div>
  <div id="rackBig"></div>
  <h1 class="home">THE COLLECTION</h1>
  <p class="season cap home">Fine necklaces, 2026<span><br>Cash on delivery · Algeria</span></p>
  <p class="note cap home">Take a necklace down.<br>Click it to zoom.<br>Drag the rail.</p>
  <div id="hint" class="cap home"><span>&larr;</span>Drag to see the full rail<span>&rarr;</span></div>
  <button id="back" class="cap">Hang it back</button>
  <div id="piece">
    <p class="cap" id="pCat"></p><h2 id="pName"></h2><p class="cap" id="pMat"></p>
    <p class="price" id="pPrice"></p><p class="copy" id="pCopy"></p>
    <p class="cap comp" id="pComp"></p><p class="cap">Chain length</p><div class="sizes" id="pSizes"></div>
    <div class="acts"><button class="btn line" id="pAdd">ADD TO CART</button><button class="btn" id="pBuy">BUY NOW</button></div>
    <button class="btn line" id="zoomBtn">ZOOM IN</button>
    <p class="cap" id="pHint">Click the necklace to zoom to the pendant.<br>Esc hangs it back.</p>
  </div>
  <div id="heroBox"></div>
  <div class="fly" id="flyRail"></div>
</section>

<section id="looks" aria-label="Worn necklaces slideshow">
  <div id="stage"></div>
  <button class="arrow" id="prevBtn" aria-label="Previous photo">&#8592;</button>
  <button class="arrow" id="nextBtn" aria-label="Next photo">&#8594;</button>
  <div id="lookCap"><p class="cap" id="lcap"></p><h2 id="lname"></h2><p class="price" id="lprice"></p><button class="btn line" id="lShop" style="margin-top:12px">SHOP THIS NECKLACE</button></div>
  <div class="fly" id="flyLooks"></div>
</section>

<div id="homeProducts"><section id="productsSection" aria-label="All products">
  <div class="secHead"><div><p class="cap">ECLIPSE · All necklaces</p><h2 class="big">All Products</h2></div><p class="cap">40 · 45 · 50 cm<br>Prices in DA · COD</p></div>
  <div id="grid"></div>
</section></div>
</div>

<!-- ============ PRODUCTS VIEW ============ -->
<div id="view-products" class="hidden"><div id="productsSlot"></div></div>

<!-- ============ CART VIEW ============ -->
<div id="view-cart" class="hidden"><div class="page">
  <p class="cap">ECLIPSE · Your selection</p><h2 class="big">Cart</h2>
  <div id="cartList"></div>
  <div id="cartFoot">
    <div class="totalRow"><span class="cap">Total (cash on delivery)</span><span id="cartTotal">0 DA</span></div>
    <button class="btn" id="goCheckout" style="width:100%">CHECKOUT — CASH ON DELIVERY</button>
  </div>

  <form class="checkout hidden" id="checkoutForm" novalidate>
    <div class="full"><p class="cap" style="margin-top:26px">Checkout · Cash on delivery (Algeria)</p>
    <h3 style="font-stretch:62%;font-weight:700;font-size:36px;letter-spacing:-.02em;margin:.15em 0 .4em">Your details</h3></div>
    <div class="field full"><label for="fName">Full name *</label><input id="fName" name="name" autocomplete="name"><p class="err">Please enter your full name.</p></div>
    <div class="field"><label for="fPhone">Phone *</label><input id="fPhone" name="phone" inputmode="tel" autocomplete="tel" placeholder="05 / 06 / 07 …"><p class="err">Please enter a valid Algerian phone number.</p></div>
    <div class="field"><label for="fWilaya">Wilaya *</label><select id="fWilaya" name="wilaya"><option value="">Choose your wilaya…</option></select><p class="err">Please choose your wilaya.</p></div>
    <div class="field"><label for="fCommune">Commune *</label><input id="fCommune" name="commune" placeholder="e.g. Bab Ezzouar"><p class="err">Please enter your commune.</p></div>
    <div class="field full"><label>Delivery option *</label>
      <div class="delivOpts">
        <label class="delivOpt"><input type="radio" name="delivery" value="home" checked><span><b>À domicile</b><span id="feeHome">Choose a wilaya to see the price</span></span></label>
        <label class="delivOpt"><input type="radio" name="delivery" value="desk"><span><b>Stop Desk</b><span id="feeDesk">Choose a wilaya to see the price</span></span></label>
      </div>
      <p class="err" id="delivErr">Please choose a delivery option.</p>
    </div>
    <div class="field full"><label for="fAddress">Address (optional)</label><input id="fAddress" name="address" autocomplete="street-address" placeholder="Street, building, landmark… (optional)"></div>
    <div class="field full"><label for="fNote">Note (optional)</label><textarea id="fNote" name="note" rows="2"></textarea></div>
    <p class="cap full" id="coSummary"></p>
    <button class="btn full" id="placeOrder" type="submit" style="width:100%">PLACE ORDER — CASH ON DELIVERY</button>
    <div id="demoNote" class="full" role="status">
      <h3>This is a demo order.</h3>
      <p class="copy">Thank you — this preview does not send your order anywhere yet. No payment was taken; cash on delivery will be collected when your parcel arrives, once the real shop is connected.</p>
      <p class="copy" id="demoRef" style="margin-top:8px"></p>
    </div>
  </form>
</div></div>
</main>
<footer><span class="cap">ECLIPSE © 2026</span><span class="cap">Cash on delivery · Algeria · Prices in DA</span></footer>
<div id="jewelBox" aria-hidden="true"><div class="lid"></div><div class="mini" id="jewelMini"></div><div class="base">ECLIPSE</div></div>
<div id="cur" aria-hidden="true"></div>

<script>
(() => {
"use strict";
const $ = s => document.querySelector(s), D = document, B = D.body;
const RM = matchMedia('(prefers-reduced-motion:reduce)').matches;

/* ================================================================
   ECLIPSE — PRODUCT DATA  (edit this ONE list to swap in your
   own photos: set `img` / `wornImg` to your file paths, e.g.
   "images/necklace-1.jpg". Leave "" to keep the drawn placeholder.)
   photo: front view, straight hanging chain, transparent bg
   worn:  adult head-to-waist, wearing the necklace, transparent bg
   ================================================================ */
const PRODUCTS = [
 {id:'eclipse-disc',  name:'Eclipse Disc',   price:4500, pendant:'eclipse',  metal:'#c9a227', chain:'Gold-tone fine chain', desc:'A dark eclipse disc on a fine gold-tone chain. Quiet, precise, made to sit at the collarbone.', img:'', wornImg:'', look:0},
 {id:'lune-pendant',  name:'Lune Pendant',   price:5200, pendant:'crescent', metal:'#b08d4f', chain:'Brushed gold-tone chain', desc:'A slender crescent pendant with a brushed finish that catches the light as you move.', img:'', wornImg:'', look:1},
 {id:'goutte-rouge',  name:'Goutte Rouge',   price:5800, pendant:'teardrop', metal:'#c9a227', chain:'Gold-tone fine chain', desc:'A deep red teardrop stone, hand-set in gold tone. The single red note in the collection.', img:'', wornImg:'', look:2},
 {id:'barre-fine',    name:'Barre Fine',     price:3900, pendant:'bar',      metal:'#9aa0a6', chain:'Silver-tone fine chain', desc:'A clean vertical bar in brushed silver tone. Understated, architectural, everyday.', img:'', wornImg:'', look:3},
 {id:'perle-or',      name:'Perle d\u2019Or', price:6400, pendant:'pearl',    metal:'#c9a227', chain:'Gold-tone fine chain', desc:'One luminous pearl suspended from a fine gold-tone chain. Soft light, perfect roundness.', img:'', wornImg:'', look:4},
 {id:'medaille',      name:'M\u00e9daille',    price:4900, pendant:'coin',     metal:'#b08d4f', chain:'Brushed gold-tone chain', desc:'A softly hammered medallion, engraved with a fine eclipse ring on its face.', img:'', wornImg:'', look:5},
 {id:'oval-noir',     name:'Ovale Noir',     price:4700, pendant:'oval',     metal:'#8f959c', chain:'Silver-tone fine chain', desc:'A black oval cabochon in a slim silver-tone frame. Graphic, calm, unmistakably ECLIPSE.', img:'', wornImg:'', look:1},
 {id:'etoile',        name:'\u00c9toile',      price:4300, pendant:'star',     metal:'#c9a227', chain:'Gold-tone fine chain', desc:'A small four-point star pendant on a fine chain. A single point of light at the throat.', img:'', wornImg:'', look:3},
];
const SIZES = [40, 45, 50]; /* chain lengths in cm */
const PHONE_RE = /^(\+213|0)(5|6|7)[0-9]{8}$/;
/* Delivery tariffs from Mostaganem (DA): [code, wilaya, à domicile, stop desk].
   Weight surcharge in the tariff sheet: +50 DA per additional kg from 5 kg —
   a single necklace is far under that, so no weight fee is applied here. */
const DELIVERY = [
 ['01','Adrar',1400,700],['02','Chlef',700,450],['03','Laghouat',950,500],['04','Oum El Bouaghi',850,450],
 ['05','Batna',850,450],['06','Béjaïa',850,450],['07','Biskra',950,450],['08','Béchar',1100,600],
 ['09','Blida',750,450],['10','Bouira',750,450],['11','Tamanrasset',2000,1000],['12','Tébessa',850,450],
 ['13','Tlemcen',800,450],['14','Tiaret',800,450],['15','Tizi Ouzou',800,450],['16','Alger',600,400],
 ['17','Djelfa',950,500],['18','Jijel',850,450],['19','Sétif',850,450],['20','Saïda',750,450],
 ['21','Skikda',850,450],['22','Sidi Bel Abbès',800,450],['23','Annaba',850,450],['24','Guelma',850,450],
 ['25','Constantine',850,450],['26','Médéa',800,450],['27','Mostaganem',450,250],['28',"M'Sila",800,450],
 ['29','Mascara',700,450],['30','Ouargla',950,500],['31','Oran',700,450],['32','El Bayadh',1100,600],
 ['33','Illizi',2000,1000],['34','Bordj Bou Arreridj',850,450],['35','Boumerdès',750,450],['36','El Tarf',850,450],
 ['37','Tindouf',1600,800],['38','Tissemsilt',850,450],['39','El Oued',950,500],['40','Khenchela',850,450],
 ['41','Souk Ahras',850,450],['42','Tipaza',800,450],['43','Mila',850,450],['44','Aïn Defla',700,450],
 ['45','Naâma',1100,600],['46','Aïn Témouchent',750,450],['47','Ghardaïa',950,500],['48','Relizane',700,450],
 ['49','Timimoun',1600,800],['50','Bordj Badji Mokhtar',2000,1200],['51','Ouled Djellal',950,500],['52','Béni Abbès',1100,500],
 ['53','In Salah',2000,1200],['54','In Guezzam',2000,1200],['55','Touggourt',1600,800],['56','Djanet',2000,1200],
 ['57',"El M'Ghair",950,500],['58','El Meniaa',950,500],
];
const wilayaOf = code => DELIVERY.find(w => w[0] === code);
const deliveryMode = () => { const r = document.querySelector('input[name="delivery"]:checked'); return r ? r.value : null; };
const deliveryFee = () => { const w = wilayaOf($('#fWilaya').value), m = deliveryMode(); if(!w || !m) return 0; return m === 'home' ? w[2] : w[3]; };
/* >>> CONNECT REAL ORDER RECEIVING HERE <<<
   On submit, POST the order JSON to your backend / WhatsApp / sheet:
   fetch('https://your-server.example/orders', {method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify(order)})
   Until then the form below only shows the demo confirmation. */
/* ================================================================ */

const fmt = n => n.toLocaleString('fr-DZ').replace(/,/g,' ') + ' DA';
const prodById = id => PRODUCTS.find(p => p.id === id);
const lerp=(a,b,t)=>a+(b-a)*t, clamp=(v,a,b)=>v<a?a:v>b?b:v, seg=(t,a,b)=>clamp((t-a)/(b-a),0,1);
const bez=(x1,y1,x2,y2)=>x=>{if(x<=0)return 0;if(x>=1)return 1;let a=0,b=1,t=x;for(let i=0;i<24;i++){const v=3*(1-t)*(1-t)*t*x1+3*(1-t)*t*t*x2+t*t*t;if(Math.abs(v-x)<1e-5)break;v<x?a=t:b=t;t=(a+b)/2}return 3*(1-t)*(1-t)*t*y1+3*(1-t)*t*t*y2+t*t*t};
const eMove=bez(.36,0,.1,1), eOut=bez(.2,.6,.2,1), eIn=bez(.5,0,.9,.6), eIO=bez(.45,0,.3,1), eDrop=bez(.34,.08,.22,1);
const TW=new Set(), PH=new Set(); let raf=0,last=0;
function tick(now){raf=0;const dt=Math.min(.034,(now-last)/1000||.016);last=now;
  for(const w of [...TW]){w.t+=dt;const k=clamp((w.t-w.d)/w.s,0,1);if(w.t>=w.d)w.f(k);if(k>=1){TW.delete(w);w.e&&w.e()}}
  let live=false;for(const p of PH)live=p(dt)||live;
  if(TW.size||live)wake()}
function wake(){if(!raf){raf=requestAnimationFrame(tick);if(performance.now()-last>100)last=performance.now()}}
function tw(s,f,o={}){const w={t:0,d:RM?0:(o.d||0),s:RM?.001:Math.max(s,.001),f,e:o.e};TW.add(w);wake();return w}
const kill=w=>{w&&TW.delete(w)};
let U,C,W,H;

/* ---------- drawn necklace / worn placeholders (transparent) ---------- */
function pendantSVG(p,cx,cy,s){
  const m=p.metal;
  switch(p.pendant){
    case 'crescent': { let pts=''; for(let i=0;i<=40;i++){ const a=(55+i*(250/40))*Math.PI/180; pts+=`${(cx+Math.cos(a)*s).toFixed(1)},${(cy+Math.sin(a)*s).toFixed(1)} `; } for(let i=40;i>=0;i--){ const a=(55+i*(250/40))*Math.PI/180; pts+=`${(cx+s*.45+Math.cos(a)*s*.82).toFixed(1)},${(cy+Math.sin(a)*s*.82).toFixed(1)} `; } return `<polygon points="${pts}" fill="${m}"/>`; }
    case 'teardrop': return `<path d="M${cx} ${cy-s*1.5} C ${cx+s*1.1} ${cy-s*.2} ${cx+s*.9} ${cy+s} ${cx} ${cy+s*1.15} C ${cx-s*.9} ${cy+s} ${cx-s*1.1} ${cy-s*.2} ${cx} ${cy-s*1.5} Z" fill="#b3121d" stroke="${m}" stroke-width="${s*.16}"/>`;
    case 'bar': return `<rect x="${cx-s*.28}" y="${cy-s*1.3}" width="${s*.56}" height="${s*2.6}" rx="${s*.2}" fill="${m}"/>`;
    case 'pearl': return `<circle cx="${cx}" cy="${cy}" r="${s}" fill="#f4efe8" stroke="${m}" stroke-width="${s*.18}"/><circle cx="${cx-s*.35}" cy="${cy-s*.35}" r="${s*.28}" fill="#fff" opacity=".85"/>`;
    case 'coin': return `<circle cx="${cx}" cy="${cy}" r="${s}" fill="${m}"/><circle cx="${cx}" cy="${cy}" r="${s*.62}" fill="none" stroke="#ece8e6" stroke-width="${s*.14}"/><circle cx="${cx}" cy="${cy}" r="${s*.2}" fill="#ece8e6"/>`;
    case 'oval': return `<ellipse cx="${cx}" cy="${cy}" rx="${s*.72}" ry="${s*1.15}" fill="#12161c" stroke="${m}" stroke-width="${s*.16}"/>`;
    case 'star': return `<path d="M${cx} ${cy-s*1.4} L${cx+s*.3} ${cy-s*.3} L${cx+s*1.4} ${cy} L${cx+s*.3} ${cy+s*.3} L${cx} ${cy+s*1.4} L${cx-s*.3} ${cy+s*.3} L${cx-s*1.4} ${cy} L${cx-s*.3} ${cy-s*.3} Z" fill="${m}"/>`;
    default: return `<circle cx="${cx}" cy="${cy}" r="${s}" fill="#12161c" stroke="${m}" stroke-width="${s*.22}"/><circle cx="${cx+s*.45}" cy="${cy-s*.2}" r="${s*.55}" fill="${m}"/>`;
  }
}
function necklaceSVG(p, big){
  const ps = big?30:26;
  return `<svg viewBox="0 0 160 330" role="img" aria-label="${p.name} necklace">
    <circle cx="80" cy="8" r="6" fill="none" stroke="#4e5154" stroke-width="4"/>
    <path d="M80 10 C 42 112, 34 182, 80 246 C 126 182, 118 112, 80 10" fill="none" stroke="${p.metal}" stroke-width="3.4" stroke-dasharray="1 7" stroke-linecap="round"/>
    <path d="M80 10 C 42 112, 34 182, 80 246 C 126 182, 118 112, 80 10" fill="none" stroke="${p.metal}" stroke-width="1.2" opacity=".55"/>
    <rect x="74" y="238" width="12" height="18" rx="5" fill="none" stroke="${p.metal}" stroke-width="3"/>
    ${pendantSVG(p,80,286,ps)}
  </svg>`;
}
function mediaFor(p, worn){
  const src = worn? p.wornImg : p.img;
  if(src){ const alt = worn? p.name+' worn' : p.name; return `<img src="${src}" alt="${alt}">`; }
  return worn? wornSVG(p) : necklaceSVG(p);
}
/* head-to-waist figure wearing the necklace, transparent background */
function wornSVG(p){
  const looks=[
    {skin:'#c98d64',hair:'#2b211b',top:'#ece8e6',style:'long'},
    {skin:'#8a5a3b',hair:'#171310',top:'#12161c',style:'bun'},
    {skin:'#e3b08a',hair:'#4a3421',top:'#b3121d',style:'long'},
    {skin:'#6f4530',hair:'#100d0b',top:'#343a44',style:'short'},
    {skin:'#d9a06f',hair:'#241a12',top:'#12161c',style:'bun'},
    {skin:'#a06a42',hair:'#1c1510',top:'#ece8e6',style:'short'},
  ];
  const L=looks[p.look%looks.length], isMan = p.look===3||p.look===5;
  const hairBack = L.style==='long'? `<rect x="104" y="20" width="92" height="166" rx="42" fill="${L.hair}"/>` : '';
  const bun = L.style==='bun'? `<circle cx="150" cy="16" r="13" fill="${L.hair}"/>`:'';
  const strands = L.style==='long'? `<path d="M118 52 C112 100 112 140 120 176 L134 176 C128 138 128 96 130 58 Z M182 52 C188 100 188 140 180 176 L166 176 C172 138 172 96 170 58 Z" fill="${L.hair}"/>`:'';
  const beard = isMan? `<path d="M122 70 C126 98 138 110 150 110 C162 110 174 98 178 70 C170 92 130 92 122 70Z" fill="${L.hair}"/>`:'';
  return `<svg viewBox="0 0 300 420" role="img" aria-label="Model wearing ${p.name}">
    ${hairBack}${bun}
    <rect x="136" y="88" width="28" height="52" fill="${L.skin}"/>
    <path d="M150 134 C104 134 60 154 46 202 L42 420 L258 420 L254 202 C240 154 196 134 150 134Z" fill="${L.top}"/>
    <polygon points="134,136 166,136 150,186" fill="${L.skin}"/>
    <circle cx="150" cy="62" r="35" fill="${L.skin}"/>
    <path d="M115 62 A35 35 0 0 1 185 62 C172 47 128 47 115 62 Z" fill="${L.hair}"/>
    ${strands}${beard}
    <circle cx="138" cy="66" r="3" fill="#12161c"/><circle cx="162" cy="66" r="3" fill="#12161c"/>
    <path d="M141 82 Q150 89 159 82" fill="none" stroke="#12161c" stroke-width="2.4" stroke-linecap="round"/>
    <path d="M134 140 C112 196 118 234 150 266 C182 234 188 196 166 140" fill="none" stroke="${p.metal}" stroke-width="4" stroke-dasharray="1 8" stroke-linecap="round"/>
    <path d="M134 140 C112 196 118 234 150 266 C182 234 188 196 166 140" fill="none" stroke="${p.metal}" stroke-width="1.4" opacity=".6"/>
    <rect x="145" y="262" width="10" height="14" rx="4" fill="none" stroke="${p.metal}" stroke-width="2.6"/>
    ${pendantSVG(p,150,298,24)}
  </svg>`;
}

/* ---------- cart state (persisted) ---------- */
const KEY='eclipse-cart-v1';
let cart=[]; try{ cart=JSON.parse(localStorage.getItem(KEY))||[] }catch(e){ cart=[] }
const saveCart=()=>{ try{localStorage.setItem(KEY,JSON.stringify(cart))}catch(e){} };
const cartCount=()=>cart.reduce((a,i)=>a+i.qty,0);
const cartTotal=()=>cart.reduce((a,i)=>a+i.qty*(prodById(i.id)?prodById(i.id).price:0),0);
function renderCount(pulse){ const n=$('#n'); n.textContent=cartCount(); if(pulse&&!RM)n.animate([{transform:'scale(1.4)'},{transform:'none'}],{duration:350,easing:'ease-out'}); }
function addToCart(id,size,qty=1){ const f=cart.find(i=>i.id===id&&i.size===size); f?f.qty+=qty:cart.push({id,size,qty}); saveCart(); renderCount(true); renderCart(); }

/* ---------- jewelry-box fly-to-cart animation ---------- */
let flying=false;
function flyBox(fromEl, product, done){
  const box=$('#jewelBox'), mini=$('#jewelMini');
  mini.innerHTML=necklaceSVG(product); box.className='open'; box.style.visibility='visible';
  const tgt=$('#n').getBoundingClientRect(), r0=fromEl?fromEl.getBoundingClientRect():{left:innerWidth/2,top:innerHeight/2,width:0,height:0};
  const sx=r0.left+r0.width/2-60, sy=r0.top+r0.height/2-48;
  box.style.left=sx+'px'; box.style.top=sy+'px'; box.style.transform='none'; box.style.opacity=1;
  const dx=tgt.left+tgt.width/2-(sx+60), dy=tgt.top+tgt.height/2-(sy+96);
  const finish=()=>{ box.style.visibility='hidden'; flying=false; done&&done(); };
  if(RM){ box.style.left=(sx+dx)+'px'; box.style.top=(sy+dy)+'px'; setTimeout(finish,60); return; }
  flying=true;
  tw(.45,k=>{ const e=eIn(k); mini.style.transform=`translateY(${lerp(0,10,e)}px)`; },{d:.05});
  tw(.5,k=>{ if(k>.45&&box.classList.contains('open')){ box.classList.remove('open'); box.classList.add('closed'); } },{d:.35});
  tw(.85,k=>{ const e=eIO(k); box.style.transform=`translate(${lerp(0,dx,e)}px,${lerp(0,dy,e)-Math.sin(Math.PI*k)*40}px) rotate(${Math.sin(Math.PI*k)*10}deg) scale(${lerp(1,.16,e)})`; box.style.opacity=1-seg(k,.75,1); },{d:1.0,e:()=>{ box.classList.remove('closed'); finish(); }});
}

/* ---------- sizes ---------- */
const pick={}; PRODUCTS.forEach(p=>pick[p.id]=1);
function sizes(el,p,onPick){
  el.textContent='';
  p.sizes=SIZES;
  SIZES.forEach((z,k)=>{ const b=D.createElement('button'); b.type='button'; b.textContent=z; b.setAttribute('aria-pressed',pick[p.id]===k); b.setAttribute('aria-label','Chain length '+z+' centimetres');
    b.onclick=()=>{ pick[p.id]=k; [...el.children].forEach((c,j)=>c.setAttribute('aria-pressed',j===k)); onPick&&onPick(SIZES[k]); };
    el.append(b); });
}

/* ---------- rail ---------- */
const railS=$('#rail'), rackBig=$('#rackBig'), heroBox=$('#heroBox'), bar=$('#bar'), piece=$('#piece'), back=$('#back');
let slots=[], rx=0, rxT=0, rmin=0, railY=0, open=null, hero=null, heroP=null, busy=false, vx=0, drag=null, skip=false, kb=false;
const swing=(e,push,dt)=>{ e.v+=(-68*e.a-7.2*e.v+push)*dt; e.a=clamp(e.a+e.v*dt,-11,11); return Math.abs(e.a)>.02||Math.abs(e.v)>.1 };
const put=e=>{ const t=`translate(${e.x}px,${e.y}px) rotate(${e.a}deg)`; if(t!==e._t)e.style.transform=e._t=t };
function makeSlot(p,h){
  const e=D.createElement('button'); e.type='button'; e.className='slot'; e.setAttribute('aria-label',p.name+' — take down');
  const w=h*160/330;
  e.innerHTML=`<div class="zoomWrap">${mediaFor(p,false)}</div>`;
  e.style.width=w+'px'; e.style.height=h+'px';
  Object.assign(e,{i:PRODUCTS.indexOf(p),w,h,a:0,v:0,x:0,y:0,x0:0,zoomPan:{x:0,y:0}});
  return e;
}
const HB=i=> C? {h:335*U,x:W/2,y:88*U} : {h:PRODUCTS[i].name.length>10?640*U:600*U, x:W*.292, y:104*U};
function makeHero(i){ const g=HB(i), e=makeSlot(PRODUCTS[i],g.h); e.x=g.x-e.w/2; e.y=g.y; e.querySelector('.zoomWrap').style.transition='transform .55s cubic-bezier(.36,0,.1,1)'; heroBox.append(e); e.style.zIndex=5; return e; }
const dim=(e,j)=> open===null?1 : j===open?1 : !C&&e.x0+rx+e.w>W-460*U?.07 : C?.1:.2;
function drawRail(){ for(const e of slots){ e.x=e.x0+rx; put(e); } }
function layoutRail(){
  const S=C?U*.78:U, m=(C?18:45)*U;
  railY=C?(96+clamp((Math.max(H/U,700)-700)*.28,0,60))*U:152*U;
  bar.style.top=railY+'px';
  const old=slots; rackBig.textContent=''; heroBox.textContent=''; hero=null; if(open!==null){ /* hero recreated below */ }
  const hRail=(C?300:610)*S* (1/S) * S; /* base height scaled below */
  slots=PRODUCTS.map((p,i)=>{ const h=(C?300:470)*U*(C?.78:1)*(p.id==='goutte-rouge'?1.06:1); const e=makeSlot(p,h); return e; });
  const total=slots.reduce((a,e)=>a+e.w,0), gap=C?14*U:Math.max(14*U,(W-m*2-total)/Math.max(1,PRODUCTS.length-1));
  let x=m; slots.forEach(e=>{ e.x0=x; e.y=railY-4*U; x+=e.w+gap; rackBig.append(e); });
  rmin=Math.min(0,W-(x-gap+m)); rxT=rx=clamp(rxT,rmin,0);
  $('#hint').style.top=C?railY+322*U+'px':'';
  drawRail();
  if(open!==null){ const i=open; hero=makeHero(i); hero.style.transform=`translate(${hero.x}px,${hero.y}px)`; slots[i].style.visibility='hidden'; slots.forEach((e,j)=>e.style.opacity=dim(e,j)); grow(); }
}
const st=o=>({visibility:o>.001?'visible':'hidden',opacity:o});
function grow(){ railS.style.minHeight=C?Math.max(H,piece.offsetTop+piece.offsetHeight+24*U)+'px':''; }
function fill(p){
  $('#pCat').textContent='Necklaces · '+p.chain;
  $('#pName').textContent=p.name;
  $('#pMat').innerHTML=p.chain+'<br>Hand-finished pendant';
  $('#pPrice').textContent=fmt(p.price);
  $('#pCopy').innerHTML=p.desc;
  $('#pComp').textContent='Cash on delivery · Algeria';
  sizes($('#pSizes'),p);
}
function setZoom(on){
  if(!hero)return;
  hero.classList.toggle('zoomed',on); hero.zoomed=on;
  const zw=hero.querySelector('.zoomWrap');
  zw.style.transform=on?`scale(1.8) translate(${hero.zoomPan.x}px,${hero.zoomPan.y}px)`:'scale(1) translate(0px,0px)';
  $('#zoomBtn').textContent=on?'ZOOM OUT':'ZOOM IN'; $('#zoomBtn').classList.toggle('on',on);
}
function heroPose(e,x0,y0,a0,k0){ hero.style.transform=`translate(${lerp(x0,hero.x,e)}px,${lerp(y0,hero.y,e)}px) rotate(${lerp(a0,0,e)+5*Math.sin(Math.PI*e)*Math.sign(x0-hero.x||1)}deg) scale(${lerp(k0,1,e)})`; }
function takeDown(i){
  if(busy||open!==null)return; busy=true; vx=0; rxT=rx; open=i; setC(''); heroP=PRODUCTS[i];
  fill(heroP); setZoomBtnReset();
  const s=slots[i]; hero=makeHero(i); hero.mov=1; grow();
  if(C&&railS.getBoundingClientRect().top<0)scrollTo({top:railS.offsetTop,behavior:RM?'auto':'smooth'});
  const k0=s.h/hero.h, x0=s.x+s.w/2-hero.w/2, y0=s.y, a0=s.a;
  const homes=[...D.querySelectorAll('#rail .home')];
  tw(.34,k=>homes.forEach(h=>Object.assign(h.style,st(1-eIO(k)))),{d:.02});
  tw(.38,k=>{const e=eIO(k); slots.forEach((q,j)=>q.style.opacity=lerp(1,dim(q,j),e)); bar.style.opacity=lerp(1,.35,e);});
  tw(.32,k=>{Object.assign(piece.style,st(eIO(k)));Object.assign(back.style,st(eIO(k)));},{d:.1});
  tw(.72,k=>heroPose(eMove(k),x0,y0,a0,k0),{d:.3,e:()=>{hero.mov=0;hero.v=14;busy=false;wake();}});
}
function setZoomBtnReset(){ $('#zoomBtn').textContent='ZOOM IN'; $('#zoomBtn').classList.remove('on'); }
function hangBack(){
  if(busy||!hero)return; busy=true; const i=open, s=slots[i], hr=hero;
  setZoom(false); hr.mov=1; const k1=s.h/hr.h;
  tw(.4,k=>{const e=eIO(k); Object.assign(piece.style,st(1-e)); Object.assign(back.style,st(1-e)); slots.forEach((q,j)=>q.style.opacity=lerp(dim(q,j),1,e)); bar.style.opacity=lerp(.35,1,e);});
  tw(.6,k=>{const e=eMove(k),x1=s.x+s.w/2-hr.w/2; hr.style.transform=`translate(${lerp(hr.x,x1,e)}px,${lerp(hr.y,s.y,e)}px) rotate(${-5*Math.sin(Math.PI*e)*Math.sign(x1-hr.x||1)}deg) scale(${lerp(1,k1,e)})`;},{d:.34,e:()=>{ s.style.visibility=''; hr.remove(); hero=null; heroP=null; open=null; railS.style.minHeight=''; s.v=26; busy=false; wake(); s.focus({preventScroll:true}); if(!kb)s.blur(); }});
  tw(.3,k=>{const homes=[...D.querySelectorAll('#rail .home')]; homes.forEach(h=>Object.assign(h.style,st(eIO(k))));},{d:1.02});
}
$('#pAdd').onclick=e=>{ if(!hero||busy)return; addWithFly(heroP, SIZES[pick[heroP.id]], e.currentTarget); };
$('#pBuy').onclick=()=>{ if(!heroP)return; buyNow(heroP,SIZES[pick[heroP.id]]); };
$('#zoomBtn').onclick=()=>{ if(hero&&!busy) setZoom(!hero.zoomed); };
back.onclick=hangBack;

/* rail physics + drag */
PH.add(dt=>{ let live=false; const o=rx;
  if(drag&&drag.on&&!drag.hero) rx+=(rxT-rx)*(1-Math.exp(-dt*26));
  else{ if(Math.abs(vx)>4){ rxT=clamp(rxT+vx*dt,rmin,0); vx*=Math.exp(-dt*3.4); } rx+=(rxT-rx)*(1-Math.exp(-dt*14)); }
  if(Math.abs(rxT-rx)<.05)rx=rxT; const v=(rx-o)/dt/U; if(v)live=true;
  if(!RM){ for(const e of slots) live=swing(e,clamp(v*.62,-520,520),dt)||live;
    if(hero&&!hero.mov){ live=swing(hero,0,dt)||live; hero.style.transform=`translate(${hero.x}px,${hero.y}px) rotate(${hero.a}deg)`; } }
  drawRail(); return live||(drag&&drag.on)||Math.abs(vx)>4; });
railS.addEventListener('pointerdown',e=>{
  if(e.button||e.target.closest('#piece,#back'))return;
  const onHero = hero&&e.target.closest('#heroBox .slot');
  drag={x:e.clientX,y:e.clientY,r:rxT,t:e.timeStamp,lx:e.clientX,on:false,hero:!!onHero,zoomPan:hero?{...hero.zoomPan}:null};
  vx=0;
});
addEventListener('pointermove',e=>{
  if(!drag)return;
  if(drag.hero&&hero&&hero.zoomed){ /* pan while zoomed */
    if(!drag.on&&Math.hypot(e.clientX-drag.x,e.clientY-drag.y)>5)drag.on=true;
    if(drag.on){
      if(drag.px0===undefined){ drag.px0=hero.zoomPan.x; drag.py0=hero.zoomPan.y; }
      hero.zoomPan.x=clamp(drag.px0+(e.clientX-drag.x)/14,-46,46);
      hero.zoomPan.y=clamp(drag.py0+(e.clientY-drag.y)/14,-40,30);
      const zw=hero.querySelector('.zoomWrap'); zw.style.transform=`scale(1.8) translate(${hero.zoomPan.x}px,${hero.zoomPan.y}px)`; }
    return;
  }
  const dx=e.clientX-drag.x;
  if(!drag.on&&Math.abs(dx)>6){ drag.on=true;
    if(drag.hero||open!==null){ drag=null; skip=true; return; }
    railS.setPointerCapture?.(e.pointerId); const hint=$('#hint'); hint.style.opacity=0; hint.classList.remove('home'); }
  if(drag.on&&!drag.hero){ rxT=clamp(drag.r+dx*1.15,rmin,0); const d=Math.max(1,e.timeStamp-drag.t); vx=lerp(vx,(e.clientX-drag.lx)/d*1000,.5); drag.t=e.timeStamp; drag.lx=e.clientX; wake(); }
});
let heroClickT=0;
const endDrag=e=>{ if(!drag)return; const wasHeroZoomPan=drag.hero&&drag.on; if(drag.on&&!drag.hero){ skip=true; if(e.timeStamp-drag.t>90)vx=0; setTimeout(()=>skip=false,30); } drag=null; wake(); };
addEventListener('pointerup',endDrag); addEventListener('pointercancel',endDrag);
railS.addEventListener('click',e=>{
  if(skip){skip=false;return;}
  if(hero&&e.target.closest('#heroBox .slot')){ if(!busy){ const now=Date.now(); if(now-heroClickT<350)return; heroClickT=now; setZoom(!hero.zoomed); } return; }
  const s=e.target.closest('#rackBig .slot');
  if(s&&open===null)takeDown(s.i);
  else if(open!==null&&!e.target.closest('#piece,#back,#heroBox'))hangBack();
});
railS.addEventListener('focusin',e=>{ const s=e.target.closest('#rackBig .slot'); if(s&&kb&&open===null){ rxT=clamp(W/2-s.x0-s.w/2,rmin,0); wake(); } });
railS.addEventListener('wheel',e=>{ if(open===null&&Math.abs(e.deltaX)>Math.abs(e.deltaY)){ e.preventDefault(); vx=0; rxT=clamp(rxT-e.deltaX,rmin,0); wake(); } },{passive:false});

/* ---------- slideshow (worn) ---------- */
const stage=$('#stage'); let M=[], P=0, geo={}, mv=null, queued=0, auto=true, timer=0, seen=false, over=false, sd=null, skipL=false, zoomOn=false, zoomK=1, zoomTw=null;
function animateZoom(to){ const from=zoomK; kill(zoomTw); zoomTw=tw(.85,k=>{ zoomK=lerp(from,to,eIO(k)); drawLooks(); },{e:()=>{ zoomTw=null; }}); }
const N=PRODUCTS.length, mod=i=>((i%N)+N)%N, cur=()=>mod(Math.round(P));
function layoutLooks(){
  const sw=W, sh=C?540*U:H;
  stage.style.width=sw+'px'; stage.style.height=sh+'px';
  geo=C?{fx:W/2,dx:Math.min(W*.34,150*U),fl:510*U,h:400*U,s:.58} : {fx:W*.60,dx:W*.30,fl:H-52*U,h:Math.min(740*U,H*.84),s:.56};
  M.forEach(e=>e.remove());
  M=PRODUCTS.map((p,i)=>{
    const e=D.createElement('button'); e.type='button'; e.className='model'; e.setAttribute('aria-label','Wearing '+p.name);
    const bw=geo.h*300/420; e.style.width=bw+'px'; e.style.height=geo.h+'px';
    e.innerHTML=mediaFor(p,true); stage.append(e);
    return Object.assign(e,{i,bw,d:0});
  });
  drawLooks(); fillLookCap(cur());
}
function drawLooks(){
  for(const e of M){ let d=mod(e.i-P); if(d>N/2)d-=N; const a=Math.abs(d); let x,s,o=1,bl=0;
    if(a<=1){ x=geo.fx+d*geo.dx*(d>0?.98:1.02); s=lerp(1,geo.s,a); } else { x=geo.fx+Math.sign(d)*geo.dx*(d>0?.98:1.02); s=geo.s; o=d<0?1-seg(a,1,1.42):1-seg(a,1,1.55); }
    if(a>.001&&a<1)bl=Math.sin(Math.PI*a)*(d>0?7:2.4); else if(a>1&&o>0)bl=(1-o)*6;
    e.style.visibility=o>.002?'visible':'hidden'; e.style.opacity=o;
    const isCenter=Math.abs(d)<.5;
    const zoomT=isCenter?zoomK:1;
    e.style.transform=`translate(${x-e.bw/2}px,${geo.fl-geo.h}px) scale(${s*zoomT})`;
    e.style.transformOrigin='50% 68%';
    const f=bl>.15?`blur(${bl*U}px)`:''; if(e._f!==f)e.style.filter=e._f=f;
    e.style.zIndex=10-Math.round(a*4); e.d=d; e.tabIndex=a<1.2?0:-1;
  }
}
function fillLookCap(i){ const p=PRODUCTS[i]; $('#lcap').innerHTML='Worn by our models<br>'+p.chain; $('#lname').textContent=p.name; $('#lprice').textContent=fmt(p.price); }
function step(n){
  if(mv){ queued=n; return; }
  const f=P, t=Math.round(P)+n; if(zoomOn||zoomK!==1){ zoomOn=false; animateZoom(1); }
  mv=tw(.8,k=>{ P=lerp(f,t,eMove(k)*.6+eIO(k)*.4); drawLooks(); },{e:()=>{ P=mod(t); mv=null; drawLooks(); fillLookCap(cur());
    if(queued){ const q=queued; queued=0; step(q); } else rest(auto?3600:4200); }});
}
function rest(ms){ clearTimeout(timer); if(RM)return; timer=setTimeout(()=>{ if(!seen||over||D.hidden||flying)return rest(700); auto=true; if(!$('#view-home').classList.contains('hidden'))step(1); },ms); }
function touch(){ auto=false; rest(4000); }
new IntersectionObserver(en=>{ seen=en[0].isIntersecting; seen?rest(1200):clearTimeout(timer); },{threshold:.35}).observe($('#looks'));
$('#looks').addEventListener('pointerenter',e=>over=e.pointerType==='mouse'); $('#looks').addEventListener('pointerleave',()=>{over=false;touch();});
stage.addEventListener('pointerdown',e=>{ if(e.button)return; sd={x:e.clientX,p:P,on:false,dx:0}; });
addEventListener('pointermove',e=>{ if(!sd)return; const dx=sd.dx=e.clientX-sd.x;
  if(!sd.on&&Math.abs(dx)>7){ sd.on=true; if(zoomOn||zoomK!==1){ zoomOn=false; animateZoom(1); } try{stage.setPointerCapture?.(e.pointerId)}catch(err){} }
  if(sd.on){ P=sd.p-clamp(dx/(geo.dx*1.15),-1,1); drawLooks(); }});
const endS=ev=>{ if(!sd)return; const s=sd; sd=null; if(!s.on)return; skipL=true; setTimeout(()=>skipL=false,30); touch();
  const f=P,dlt=P-s.p,n=Math.abs(dlt)>.16?Math.sign(dlt):0,t=s.p+n;
  mv=tw(.55,k=>{P=lerp(f,t,eOut(k));drawLooks();},{e:()=>{P=mod(t);mv=null;drawLooks();fillLookCap(cur());rest(auto?3600:4200);}}); };
addEventListener('pointerup',endS); addEventListener('pointercancel',endS);
stage.addEventListener('click',e=>{ if(skipL)return; const m=e.target.closest('.model'); touch(); if(!m)return;
  const d=Math.round(m.d); if(!d){ zoomOn=!zoomOn; animateZoom(zoomOn?1.55:1); }
  else step(Math.sign(d)); });
$('#prevBtn').onclick=()=>{touch();step(-1);};
$('#nextBtn').onclick=()=>{touch();step(1);};
$('#lShop').onclick=()=>{ const p=PRODUCTS[cur()]; showView('home'); setTimeout(()=>{ const el=$('#card-'+p.id); el&&el.scrollIntoView({behavior:RM?'auto':'smooth',block:'center'}); },60); };
stage.addEventListener('wheel',e=>{ if(Math.abs(e.deltaX)<=Math.abs(e.deltaY))return; e.preventDefault(); touch(); step(Math.sign(e.deltaX)); },{passive:false});

/* ---------- products grid ---------- */
function buildGrid(){
  const g=$('#grid'); g.textContent='';
  PRODUCTS.forEach(p=>{
    const c=D.createElement('article'); c.className='card'; c.id='card-'+p.id; c.tabIndex=0;
    c.innerHTML=`<div class="miniRail"><div class="rbar"></div><div class="miniSlot">${mediaFor(p,false)}</div></div>
      <h3>${p.name}</h3><p class="copy">${p.desc}</p><p class="price">${fmt(p.price)}</p>
      <div class="sizes"></div>
      <div class="acts"><button class="btn line addBtn">ADD TO CART</button><button class="btn buyBtn">BUY NOW</button></div>`;
    sizes(c.querySelector('.sizes'),p);
    const h=c.querySelector('h3');
    c.addEventListener('pointerenter',()=>h.classList.add('hot')); c.addEventListener('pointerleave',()=>h.classList.remove('hot'));
    c.querySelector('.addBtn').onclick=e=>addWithFly(p,SIZES[pick[p.id]],e.currentTarget,wearingSrc(p));
    c.querySelector('.buyBtn').onclick=()=>buyNow(p,SIZES[pick[p.id]]);
    c.querySelector('.miniSlot').parentElement.addEventListener('click',()=>{ showView('home'); railS.scrollIntoView({behavior:RM?'auto':'smooth'}); setTimeout(()=>takeDown(PRODUCTS.indexOf(p)),450); });
    g.append(c);
  });
  const io=new IntersectionObserver(en=>{ en.forEach((x,i)=>{ if(x.isIntersecting){ x.target.style.animationDelay=(i*0.07)+'s'; x.target.classList.add('in'); io.unobserve(x.target);} }); },{threshold:.15});
  g.querySelectorAll('.card').forEach(c=>io.observe(c));
}
function wearingSrc(){ return null; }
function addWithFly(p,size,btnEl){
  const label=btnEl?btnEl.textContent:'';
  if(btnEl){ btnEl.classList.add('on'); btnEl.textContent='ADDING'; }
  flyBox(btnEl,p,()=>{ addToCart(p.id,size,1); if(btnEl){btnEl.classList.remove('on'); btnEl.textContent=label||btnEl.textContent;} });
}

/* ---------- cart & checkout ---------- */
let checkoutItems=[];
function buyNow(p,size){
  checkoutItems=[{id:p.id,size,qty:1}];
  showView('cart');
  $('#checkoutForm').classList.remove('hidden');
  $('#demoNote').classList.remove('on');
  updateCoSummary();
  setTimeout(()=>$('#fName').focus(),80);
}
function totalsFor(items){ return items.reduce((a,i)=>a+i.qty*(prodById(i.id)?prodById(i.id).price:0),0); }
function updateCoSummary(){
  const sub=totalsFor(checkoutItems.length?checkoutItems:cart), fee=deliveryFee(), w=wilayaOf($('#fWilaya').value), m=deliveryMode();
  $('#feeHome').textContent=w?fmt(w[2])+' · à domicile':'Choose a wilaya to see the price';
  $('#feeDesk').textContent=w?fmt(w[3])+' · stop desk':'Choose a wilaya to see the price';
  $('#coSummary').textContent='Subtotal: '+fmt(sub)+'\nDelivery'+(w?(' — '+w[0]+' '+w[1]+' · '+(m==='desk'?'Stop Desk':'À domicile')):'')+': '+(w?fmt(fee):'—')+'\nTotal to pay on delivery: '+fmt(sub+fee);
}
function renderCart(){
  const list=$('#cartList'); list.textContent='';
  if(!cart.length){
    list.innerHTML='<div class="emptyCart"><p class="cap">Your cart is empty</p><p class="copy" style="margin:10px 0 18px">Take a necklace down from the rail to begin.</p></div>';
  } else {
    cart.forEach((it,idx)=>{
      const p=prodById(it.id); if(!p)return;
      const row=D.createElement('div'); row.className='cartRow';
      row.innerHTML=`<div class="thumb">${mediaFor(p,false)}</div>
        <div><h3>${p.name}</h3><p class="cap">${it.size} cm · ${p.chain}</p>
        <div class="qty"><button aria-label="Decrease quantity">−</button><b>${it.qty}</b><button aria-label="Increase quantity">+</button>
        <button class="removeBtn cap" style="margin-left:12px">Remove</button></div></div>
        <p class="price">${fmt(p.price*it.qty)}</p>`;
      const qbtns=row.querySelectorAll('.qty button:not(.removeBtn)'), dec=qbtns[0], inc=qbtns[1];
      dec.onclick=()=>{ it.qty--; if(it.qty<1)cart.splice(idx,1); saveCart(); renderCount(); renderCart(); };
      inc.onclick=()=>{ it.qty++; saveCart(); renderCount(); renderCart(); };
      row.querySelector('.removeBtn').onclick=()=>{ cart.splice(idx,1); saveCart(); renderCount(); renderCart(); };
      list.append(row);
    });
  }
  $('#cartTotal').textContent=fmt(cartTotal());
  $('#cartFoot').classList.toggle('hidden',!cart.length);
  updateCoSummary();
}
$('#goCheckout').onclick=()=>{
  checkoutItems=cart.map(i=>({...i}));
  $('#checkoutForm').classList.remove('hidden');
  $('#demoNote').classList.remove('on');
  updateCoSummary();
  $('#fName').scrollIntoView({behavior:RM?'auto':'smooth',block:'center'});
  setTimeout(()=>$('#fName').focus(),350);
};
const fieldBad=(id,bad)=>{ const f=$('#'+id).closest('.field'); f.classList.toggle('bad',bad); return !bad; };
$('#checkoutForm').addEventListener('submit',e=>{
  e.preventDefault();
  const name=$('#fName').value.trim(), phone=$('#fPhone').value.replace(/[\s-]/g,''), wcode=$('#fWilaya').value, w=wilayaOf(wcode), commune=$('#fCommune').value.trim(), address=$('#fAddress').value.trim(), note=$('#fNote').value.trim(), mode=deliveryMode();
  let ok=true;
  ok=fieldBad('fName',name.length<3)&&ok;
  ok=fieldBad('fPhone',!PHONE_RE.test(phone))&&ok;
  ok=fieldBad('fWilaya',!w)&&ok;
  ok=fieldBad('fCommune',commune.length<2)&&ok;
  /* address is optional */
  const delivField=$('#feeHome').closest('.field'); const modeOk=!!mode; delivField.classList.toggle('bad',!modeOk); ok=modeOk&&ok;
  if(!ok){ ($('#checkoutForm .field.bad select')||$('#checkoutForm .field.bad input'))?.focus(); return; }
  const subtotal=totalsFor(checkoutItems.length?checkoutItems:cart), fee=deliveryFee();
  const items=(checkoutItems.length?checkoutItems:cart).map(i=>({name:prodById(i.id).name,size:i.size+' cm',qty:i.qty,price:prodById(i.id).price}));
  const order={ref:'ECLIPSE-'+Date.now().toString(36).toUpperCase(),items,subtotal,delivery:{wilayaCode:w[0],wilaya:w[1],mode,fee},total:subtotal+fee,name,phone,wilaya:w[1],wilayaCode:w[0],commune,address,note,payment:'cash_on_delivery',currency:'DZD'};
  /* >>> CONNECT REAL ORDER RECEIVING HERE (see note by PRODUCTS) <<< */
  console.log('[ECLIPSE demo order]',order);
  $('#demoRef').textContent='Order '+order.ref+' · '+items.map(i=>i.name+' ('+i.size+') × '+i.qty).join(', ')+' · Delivery '+fmt(order.delivery.fee)+' ('+order.delivery.wilaya+' · '+(mode==='desk'?'Stop Desk':'À domicile')+') · Total '+fmt(order.total);
  $('#demoNote').classList.add('on');
  $('#demoNote').scrollIntoView({behavior:RM?'auto':'smooth',block:'center'});
  cart=cart.filter(i=>!(checkoutItems.length&&checkoutItems.some(c=>c.id===i.id&&c.size===i.size)));
  checkoutItems=[]; saveCart(); renderCount(); renderCart();
});
DELIVERY.forEach(w=>{ const o=D.createElement('option'); o.value=w[0]; o.textContent=w[0]+' — '+w[1]+' (domicile '+fmt(w[2]).replace(' DA','')+' DA · stop desk '+fmt(w[3])+')'; $('#fWilaya').append(o); });
$('#fWilaya').addEventListener('change',e=>{ e.target.closest('.field').classList.remove('bad'); updateCoSummary(); });
document.querySelectorAll('input[name="delivery"]').forEach(r=>r.addEventListener('change',()=>{ $('#feeHome').closest('.field').classList.remove('bad'); updateCoSummary(); }));
['fName','fPhone','fCommune','fAddress'].forEach(id=>$('#'+id).addEventListener('input',e=>e.target.closest('.field').classList.remove('bad')));

/* ---------- views & menu ---------- */
const prodSection=$('#productsSection');
function showView(v){
  ['home','products','cart'].forEach(x=>$('#view-'+x).classList.toggle('hidden',x!==v));
  if(v==='products'){ $('#productsSlot').append(prodSection); }
  else { $('#homeProducts').append(prodSection); }
  if(v==='cart')renderCart();
  scrollTo({top:0,behavior:'auto'});
  menu(false);
  if(v==='home'){ rest(1200); }
}
const mb=$('#menuBtn');
function menu(o){ $('#menu').classList.toggle('on',o); mb.setAttribute('aria-expanded',o); }
mb.onclick=e=>{ e.stopPropagation(); menu(!$('#menu').classList.contains('on')); };
D.addEventListener('click',e=>{ if(!e.target.closest('#menu'))menu(false); });
D.querySelectorAll('[data-view]').forEach(a=>a.addEventListener('click',e=>{ e.preventDefault(); showView(a.dataset.view); }));

/* ---------- cursor label + sway on hover ---------- */
const curEl=$('#cur'); let cx=0,cy=0,mx=0,my=0,con=false,lab='';
const setC=(t,red)=>{ if(t===lab)return; lab=t; con=!!t; if(t){curEl.textContent=t; curEl.style.backgroundColor=red?'var(--accent)':'var(--ink)';} curEl.style.opacity=t?.94:0; wake(); };
if(matchMedia('(hover:hover)').matches){
  PH.add(dt=>{ if(!con&&Math.hypot(mx-cx,my-cy)<.3)return false; const k=1-Math.exp(-dt*13); cx+=(mx-cx)*k; cy+=(my-cy)*k; curEl.style.transform=`translate(${cx}px,${cy}px)`; return Math.hypot(mx-cx,my-cy)>.3; });
  const read=t=>{ if(!t||!t.closest)return setC('');
    if(t.closest('nav,#piece,#back'))return setC('');
    if(t.closest('#heroBox .slot'))return setC('ZOOM');
    if(t.closest('#rackBig .slot')&&open===null)return setC('VIEW',1);
    const m=t.closest('.model'); if(m)return Math.abs(m.d)<.5?setC('ZOOM'):setC('VIEW',1);
    if(t.closest('.card .miniSlot'))return setC('VIEW',1);
    if(t.closest('#stage')||(t.closest('#rail')&&open===null))return setC('DRAG');
    setC(''); };
  addEventListener('pointermove',e=>{ if(e.pointerType!=='mouse')return; const dx=e.clientX-mx; if(!lab){cx=e.clientX;cy=e.clientY;} mx=e.clientX; my=e.clientY; read(e.target);
    const s=e.target.closest&&e.target.closest('#rackBig .slot'); if(s&&open===null&&!drag)s.v+=clamp(-dx,-26,26)*1.5; wake(); });
  addEventListener('scroll',()=>read(D.elementFromPoint(mx,my)),{passive:true}); D.addEventListener('pointerleave',()=>setC(''));
}

/* ---------- keyboard ---------- */
addEventListener('pointerdown',()=>kb=false,true);
addEventListener('keydown',e=>{
  kb=true;
  if(e.key==='Escape'){ if($('#menu').classList.contains('on'))menu(false); else hangBack(); }
  if(e.key!=='ArrowRight'&&e.key!=='ArrowLeft')return;
  const d=e.key==='ArrowRight'?1:-1;
  if(seen&&!$('#view-home').classList.contains('hidden')){ touch(); step(d); }
  else if(open===null){ rxT=clamp(rxT-d*260*U,rmin,0); wake(); }
});

/* ---------- layout / start ---------- */
function layout(){
  W=D.documentElement.clientWidth; H=innerHeight;
  C=W<820||W/H<1||H<520; B.classList.toggle('compact',C);
  U=C?Math.max(.86,Math.min(W/390,H/780)):Math.min(W/1440,H/900);
  layoutRail(); layoutLooks();
}
function enter(){
  B.classList.remove('pre'); if(RM)return;
  const y1=slots[0]?slots[0].y:railY;
  slots.forEach((e,k)=>{ const y0=-e.h-20*U; e.y=y0; const f=q=>{e.y=lerp(y0,y1,eDrop(q));}; f(0); tw(.9,f,{d:.1+Math.min(k,8)*.075,e:()=>{e.v=18;wake();}}); });
  drawRail();
  const homes=[...D.querySelectorAll('#rail .home')]; homes.forEach(h=>h.style.opacity=0);
  tw(.6,k=>homes.forEach(h=>h.style.opacity=eIO(k)),{d:.75});
}
buildGrid(); renderCount(); renderCart();
let rs=0,lw=0,lh=0;
addEventListener('resize',()=>{ clearTimeout(rs); rs=setTimeout(()=>{ if(innerWidth===lw&&Math.abs(innerHeight-lh)<(C?120:1))return; lw=innerWidth; lh=innerHeight; if(busy||flying||mv)return; layout(); },160); });
layout(); lw=innerWidth; lh=innerHeight;
const go=(()=>{let d=false;return()=>{if(!d){d=true;enter();}};})();
Promise.allSettled([D.fonts.load('700 40px Archivo'),D.fonts.load('800 40px Archivo')]).then(go);
setTimeout(go,2500);
})();
</script>
</body>
</html>
