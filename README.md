[index.html](https://github.com/user-attachments/files/26347600/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🐾 StickerPaws — Stickers de Animales</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;600;800&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
<!--
  ⚠️  NOTA PARA PRODUCCIÓN:
  Descomenta la línea de abajo y elimina el bloque "Stripe Mock" del JS.
  <script src="https://js.stripe.com/v3/"></script>
-->
<style>
  :root {
    --bg: #FFF8F0;
    --card: #FFFFFF;
    --primary: #FF6B35;
    --secondary: #FFD166;
    --accent: #06D6A0;
    --purple: #A855F7;
    --dark: #1A1A2E;
    --text: #2D2D2D;
    --muted: #888;
    --radius: 20px;
    --shadow: 0 8px 32px rgba(0,0,0,0.10);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Nunito', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; }

  /* ── HEADER ── */
  header {
    background: var(--dark); padding: 0 24px;
    display: flex; align-items: center; justify-content: space-between;
    height: 64px; position: sticky; top: 0; z-index: 100;
    box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  }
  .logo { font-family: 'Baloo 2', cursive; font-size: 1.6rem; font-weight: 800; color: var(--secondary); }
  .logo span { color: var(--primary); }
  .cart-btn {
    background: var(--primary); color: white; border: none; border-radius: 50px;
    padding: 8px 20px; font-family: 'Nunito', sans-serif; font-weight: 700; font-size: 0.95rem;
    cursor: pointer; display: flex; align-items: center; gap: 8px; transition: transform 0.15s, background 0.15s;
  }
  .cart-btn:hover { transform: scale(1.05); background: #e85a28; }
  .cart-count {
    background: var(--secondary); color: var(--dark); border-radius: 50%;
    width: 22px; height: 22px; display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; font-weight: 800;
  }

  /* ── HERO ── */
  .hero {
    text-align: center; padding: 56px 24px 40px;
    background: linear-gradient(135deg, var(--dark) 0%, #2D2055 100%);
    color: white; position: relative; overflow: hidden;
  }
  .hero::before { content:'🐾'; position:absolute; font-size:300px; opacity:0.04; top:-60px; left:-60px; pointer-events:none; }
  .hero h1 { font-family:'Baloo 2',cursive; font-size:clamp(2rem,6vw,3.5rem); font-weight:800; line-height:1.1; margin-bottom:12px; }
  .hero h1 em { color:var(--secondary); font-style:normal; }
  .hero p { font-size:1.1rem; opacity:0.8; max-width:480px; margin:0 auto 28px; }
  .badges { display:flex; gap:10px; justify-content:center; flex-wrap:wrap; }
  .badge { background:rgba(255,255,255,0.12); border:1px solid rgba(255,255,255,0.2); color:white; border-radius:50px; padding:6px 16px; font-size:0.85rem; font-weight:600; }

  /* ── FILTERS ── */
  .filters { display:flex; gap:10px; overflow-x:auto; padding:24px 24px 8px; scrollbar-width:none; }
  .filters::-webkit-scrollbar { display:none; }
  .filter-btn {
    background:white; border:2px solid #E8E8E8; border-radius:50px; padding:8px 20px;
    font-family:'Nunito',sans-serif; font-weight:700; font-size:0.9rem; cursor:pointer;
    white-space:nowrap; transition:all 0.2s; color:var(--text);
  }
  .filter-btn.active, .filter-btn:hover { background:var(--primary); border-color:var(--primary); color:white; transform:translateY(-1px); }

  /* ── GRID ── */
  .section-title { font-family:'Baloo 2',cursive; font-size:1.5rem; font-weight:800; padding:8px 24px 16px; color:var(--dark); }
  .grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(160px,1fr)); gap:16px; padding:0 24px 32px; }

  .card {
    background:var(--card); border-radius:var(--radius); box-shadow:var(--shadow);
    overflow:hidden; cursor:pointer; transition:transform 0.2s, box-shadow 0.2s;
    position:relative; animation:fadeIn 0.4s ease both;
  }
  .card:hover { transform:translateY(-6px) rotate(-1deg); box-shadow:0 16px 48px rgba(0,0,0,0.15); }
  @keyframes fadeIn { from{opacity:0;transform:translateY(20px) scale(0.95)} to{opacity:1;transform:translateY(0) scale(1)} }
  .card-emoji { font-size:4.5rem; text-align:center; padding:24px 16px 12px; background:linear-gradient(135deg,#FFF3E0,#FFE0CC); display:block; line-height:1; transition:transform 0.3s; }
  .card:hover .card-emoji { transform:scale(1.15) rotate(5deg); }
  .card-body { padding:12px 14px 16px; }
  .card-name { font-family:'Baloo 2',cursive; font-size:1rem; font-weight:700; color:var(--dark); margin-bottom:4px; }
  .card-cat { font-size:0.75rem; color:var(--muted); font-weight:600; text-transform:uppercase; letter-spacing:0.5px; margin-bottom:10px; }
  .card-footer { display:flex; align-items:center; justify-content:space-between; }
  .card-price { font-family:'Baloo 2',cursive; font-size:1.2rem; font-weight:800; color:var(--primary); }
  .add-btn {
    background:var(--accent); color:white; border:none; border-radius:50%; width:34px; height:34px;
    font-size:1.3rem; cursor:pointer; display:flex; align-items:center; justify-content:center;
    transition:transform 0.15s, background 0.15s; font-weight:700;
  }
  .add-btn:hover { transform:scale(1.2); background:#04c48e; }
  .add-btn.added { background:var(--purple); animation:pop 0.3s; }
  @keyframes pop { 0%,100%{transform:scale(1)} 50%{transform:scale(1.4)} }

  /* ── PACKS ── */
  .packs { padding:0 24px 32px; display:grid; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); gap:16px; }
  .pack-card {
    background:linear-gradient(135deg,var(--dark),#2D2055); border-radius:var(--radius);
    padding:24px; color:white; position:relative; overflow:hidden; cursor:pointer; transition:transform 0.2s;
  }
  .pack-card:hover { transform:translateY(-4px); }
  .pack-emoji-row { font-size:2.5rem; margin-bottom:12px; letter-spacing:4px; }
  .pack-name { font-family:'Baloo 2',cursive; font-size:1.3rem; font-weight:800; margin-bottom:4px; }
  .pack-desc { opacity:0.7; font-size:0.9rem; margin-bottom:16px; }
  .pack-footer { display:flex; align-items:center; justify-content:space-between; }
  .pack-price { font-family:'Baloo 2',cursive; font-size:1.5rem; font-weight:800; color:var(--secondary); }
  .pack-old-price { text-decoration:line-through; opacity:0.5; font-size:0.9rem; margin-left:8px; }
  .pack-buy-btn { background:var(--primary); color:white; border:none; border-radius:50px; padding:10px 22px; font-family:'Nunito',sans-serif; font-weight:700; cursor:pointer; transition:background 0.15s; }
  .pack-buy-btn:hover { background:#e85a28; }
  .pack-badge { position:absolute; top:16px; right:16px; background:var(--secondary); color:var(--dark); font-size:0.75rem; font-weight:800; border-radius:50px; padding:4px 12px; }

  /* ── MODALS ── */
  .overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.5); z-index:200; backdrop-filter:blur(4px); }
  .overlay.open { display:flex; align-items:flex-end; justify-content:center; }
  .modal {
    background:white; border-radius:28px 28px 0 0; width:100%; max-width:480px;
    max-height:85vh; overflow-y:auto; padding:28px 24px 40px; animation:slideUp 0.3s ease;
  }
  @keyframes slideUp { from{transform:translateY(100%)} to{transform:translateY(0)} }
  .modal-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:24px; }
  .modal-title { font-family:'Baloo 2',cursive; font-size:1.4rem; font-weight:800; color:var(--dark); }
  .close-btn { background:#F0F0F0; border:none; border-radius:50%; width:36px; height:36px; font-size:1.1rem; cursor:pointer; display:flex; align-items:center; justify-content:center; }

  /* ── CART ── */
  .cart-item { display:flex; align-items:center; gap:14px; padding:12px 0; border-bottom:1px solid #F0F0F0; }
  .cart-item-emoji { font-size:2.5rem; }
  .cart-item-info { flex:1; }
  .cart-item-name { font-weight:700; font-size:0.95rem; color:var(--dark); }
  .cart-item-price { font-size:0.85rem; color:var(--primary); font-weight:700; }
  .remove-btn { background:#FFE0E0; color:#E53935; border:none; border-radius:50%; width:30px; height:30px; cursor:pointer; font-size:1rem; display:flex; align-items:center; justify-content:center; }
  .cart-empty { text-align:center; padding:40px 0; color:var(--muted); font-size:1rem; }
  .cart-empty span { font-size:3rem; display:block; margin-bottom:12px; }
  .cart-total { display:flex; justify-content:space-between; align-items:center; margin-top:24px; padding-top:16px; border-top:2px solid #F0F0F0; }
  .cart-total-label { font-weight:700; font-size:1rem; color:var(--muted); }
  .cart-total-price { font-family:'Baloo 2',cursive; font-size:1.6rem; font-weight:800; color:var(--primary); }
  .checkout-btn {
    width:100%; background:linear-gradient(135deg,var(--primary),#E84A1A); color:white; border:none;
    border-radius:16px; padding:16px; font-family:'Baloo 2',cursive; font-size:1.1rem; font-weight:700;
    cursor:pointer; margin-top:16px; transition:transform 0.15s, opacity 0.15s;
  }
  .checkout-btn:hover { transform:scale(1.02); opacity:0.95; }
  .checkout-btn:disabled { opacity:0.4; cursor:not-allowed; transform:none; }

  /* ── CHECKOUT FORM ── */
  .checkout-form { display:flex; flex-direction:column; gap:14px; }
  .form-row { display:grid; grid-template-columns:1fr 1fr; gap:12px; }
  .form-group label { display:block; font-weight:700; font-size:0.82rem; margin-bottom:6px; color:var(--muted); text-transform:uppercase; letter-spacing:0.5px; }
  .form-group input {
    width:100%; border:2px solid #E8E8E8; border-radius:12px; padding:12px 16px;
    font-family:'Nunito',sans-serif; font-size:1rem; outline:none; transition:border-color 0.2s; color:var(--text);
  }
  .form-group input:focus { border-color:var(--primary); }
  .form-group input.error { border-color:#E53935; }

  /* ── STRIPE ELEMENT ── */
  .stripe-section { margin-top:4px; }
  .stripe-section label { display:block; font-weight:700; font-size:0.82rem; margin-bottom:10px; color:var(--muted); text-transform:uppercase; letter-spacing:0.5px; }
  #stripe-card-element {
    border:2px solid #E8E8E8; border-radius:12px; padding:14px 16px;
    background:white; transition:border-color 0.2s;
  }
  #stripe-card-element.StripeElement--focus { border-color:var(--primary); }
  #stripe-card-element.StripeElement--invalid { border-color:#E53935; }
  #stripe-card-errors { color:#E53935; font-size:0.85rem; margin-top:6px; min-height:20px; font-weight:600; }

  .secure-badge {
    display:flex; align-items:center; justify-content:center; gap:8px;
    color:var(--muted); font-size:0.82rem; margin-top:8px;
  }
  .secure-badge svg { width:14px; height:14px; }

  /* ── ORDER SUMMARY (inside checkout) ── */
  .order-summary {
    background:#F9F9F9; border-radius:14px; padding:16px; margin-bottom:16px;
  }
  .order-summary-title { font-weight:800; font-size:0.85rem; color:var(--muted); text-transform:uppercase; letter-spacing:0.5px; margin-bottom:10px; }
  .order-line { display:flex; justify-content:space-between; font-size:0.9rem; padding:3px 0; }
  .order-line.total { font-weight:800; font-size:1rem; color:var(--dark); border-top:1px solid #E8E8E8; margin-top:8px; padding-top:8px; }

  /* ── SUCCESS ── */
  .success-screen { text-align:center; padding:32px 0; }
  .success-screen .big-emoji { font-size:5rem; margin-bottom:16px; }
  .success-screen h2 { font-family:'Baloo 2',cursive; font-size:1.6rem; font-weight:800; color:var(--dark); margin-bottom:8px; }
  .success-screen p { color:var(--muted); }

  /* ── SPINNER ── */
  .spinner {
    display:inline-block; width:18px; height:18px; border:3px solid rgba(255,255,255,0.4);
    border-top-color:white; border-radius:50%; animation:spin 0.7s linear infinite; vertical-align:middle; margin-right:8px;
  }
  @keyframes spin { to{transform:rotate(360deg)} }

  /* ── TOAST ── */
  .toast {
    position:fixed; bottom:24px; left:50%; transform:translateX(-50%) translateY(100px);
    background:var(--dark); color:white; padding:12px 24px; border-radius:50px;
    font-weight:700; font-size:0.95rem; z-index:300; transition:transform 0.3s; white-space:nowrap;
  }
  .toast.show { transform:translateX(-50%) translateY(0); }

  /* ── FOOTER ── */
  footer { text-align:center; padding:32px 24px; background:var(--dark); color:rgba(255,255,255,0.4); font-size:0.85rem; }
  footer strong { color:var(--secondary); }

  @media(max-width:480px) {
    .grid { grid-template-columns:repeat(2,1fr); gap:12px; padding:0 16px 24px; }
    .packs { padding:0 16px 24px; }
    .hero { padding:40px 16px 28px; }
    .filters,.section-title { padding-left:16px; padding-right:16px; }
    .form-row { grid-template-columns:1fr; }
  }
</style>
</head>
<body>

<header>
  <div class="logo">🐾 Sticker<span>Paws</span></div>
  <button class="cart-btn" onclick="openCart()">
    🛒 Carrito <span class="cart-count" id="cart-count">0</span>
  </button>
</header>

<div class="hero">
  <h1>Stickers de<br><em>Animales</em> 🐾</h1>
  <p>Más de 30 stickers adorables para WhatsApp, Telegram, iMessage y más. ¡Descárgatelos al instante!</p>
  <div class="badges">
    <span class="badge">📱 Para móvil y PC</span>
    <span class="badge">⚡ Descarga instantánea</span>
    <span class="badge">🔐 Pago seguro con Stripe</span>
    <span class="badge">💰 Desde 0.99€</span>
  </div>
</div>

<div class="filters">
  <button class="filter-btn active" onclick="filterStickers('all',this)">🐾 Todos</button>
  <button class="filter-btn" onclick="filterStickers('mascotas',this)">🐶 Mascotas</button>
  <button class="filter-btn" onclick="filterStickers('safari',this)">🦁 Safari</button>
  <button class="filter-btn" onclick="filterStickers('mar',this)">🐠 Mar</button>
  <button class="filter-btn" onclick="filterStickers('bosque',this)">🦊 Bosque</button>
  <button class="filter-btn" onclick="filterStickers('granja',this)">🐄 Granja</button>
</div>

<div class="section-title">✨ Stickers Individuales</div>
<div class="grid" id="sticker-grid"></div>

<div class="section-title">🎁 Packs con Descuento</div>
<div class="packs" id="packs-grid"></div>

<footer>
  <p>© 2025 <strong>StickerPaws</strong> · Pagos procesados de forma segura por <strong>Stripe</strong></p>
  <p style="margin-top:6px">Todos los stickers son originales · Descarga inmediata tras el pago</p>
</footer>

<!-- CARRITO -->
<div class="overlay" id="cart-overlay" onclick="closeCartIfOutside(event)">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">🛒 Mi Carrito</div>
      <button class="close-btn" onclick="closeCart()">✕</button>
    </div>
    <div id="cart-items-list"></div>
    <div id="cart-total-row" class="cart-total" style="display:none">
      <span class="cart-total-label">Total</span>
      <span class="cart-total-price" id="cart-total-price"></span>
    </div>
    <button class="checkout-btn" id="checkout-main-btn" onclick="goToCheckout()" disabled>Pagar con Stripe →</button>
  </div>
</div>

<!-- CHECKOUT -->
<div class="overlay" id="checkout-overlay" onclick="closeCheckoutIfOutside(event)">
  <div class="modal" id="checkout-modal">
    <div class="modal-header">
      <div class="modal-title" id="checkout-title">💳 Pago seguro</div>
      <button class="close-btn" onclick="closeCheckout()">✕</button>
    </div>
    <div id="checkout-content"></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ══════════════════════════════════════════════
//  CONFIGURACIÓN — cambia estos valores
// ══════════════════════════════════════════════
const STRIPE_PUBLISHABLE_KEY = 'pk_test_XXXXXXXXXXXXXXXXXXXXXXXX'; // ← Tu clave pública de Stripe
const API_BASE = 'http://localhost:4242';                           // ← URL de tu servidor backend

// ══════════════════════════════════════════════
//  STRIPE MOCK (solo para previsualización)
//  En producción: borra este bloque y carga
//  https://js.stripe.com/v3/ en el <head>
// ══════════════════════════════════════════════
const Stripe = (key) => ({
  elements: () => ({
    create: (type, opts) => {
      let mounted = false;
      const handlers = {};
      return {
        mount(selector) {
          if (mounted) return;
          mounted = true;
          const container = document.querySelector(selector);
          if (!container) return;
          container.style.cssText = '';
          container.innerHTML = `
            <div style="display:grid;gap:10px">
              <input id="mock-card-num" type="text" maxlength="19"
                placeholder="1234 5678 9012 3456"
                style="border:none;outline:none;font-family:inherit;font-size:16px;width:100%;color:#2D2D2D;background:transparent"
                oninput="let v=this.value.replace(/\\D/g,'').slice(0,16);this.value=v.replace(/(.{4})/g,'$1 ').trim()">
              <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px">
                <input id="mock-exp" type="text" maxlength="5" placeholder="MM/AA"
                  style="border:none;outline:none;font-family:inherit;font-size:16px;color:#2D2D2D;background:transparent"
                  oninput="let v=this.value.replace(/\\D/g,'').slice(0,4);this.value=v.length>=2?v.slice(0,2)+'/'+v.slice(2):v">
                <input id="mock-cvv" type="text" maxlength="3" placeholder="CVV"
                  style="border:none;outline:none;font-family:inherit;font-size:16px;color:#2D2D2D;background:transparent">
              </div>
            </div>`;
        },
        on(event, fn) { handlers[event] = fn; },
        _validate() {
          const num = (document.getElementById('mock-card-num')?.value || '').replace(/\s/g,'');
          const exp = document.getElementById('mock-exp')?.value || '';
          const cvv = document.getElementById('mock-cvv')?.value || '';
          if (num.length < 16) return 'Número de tarjeta incompleto.';
          if (exp.length < 5)  return 'Fecha de caducidad incompleta.';
          if (cvv.length < 3)  return 'CVV incompleto.';
          if (num === '4000000000009995') return 'Tu tarjeta fue rechazada.';
          return null;
        }
      };
    }
  }),
  confirmCardPayment: async (clientSecret, opts) => {
    await new Promise(r => setTimeout(r, 1400)); // simula latencia
    return {
      error: null,
      paymentIntent: { status: 'succeeded', id: 'pi_preview_' + Math.random().toString(36).slice(2,10) }
    };
  }
});

// ══════════════════════════════════════════════
//  DATOS — Stickers & Packs
//  price_id: ID del Price en Stripe Dashboard
// ══════════════════════════════════════════════
const stickers = [
  { id:1,  name:'Perro Feliz',      emoji:'🐶', cat:'mascotas', price:0.99, price_id:'price_XXXXX01' },
  { id:2,  name:'Gato Travieso',    emoji:'🐱', cat:'mascotas', price:0.99, price_id:'price_XXXXX02' },
  { id:3,  name:'León Rey',         emoji:'🦁', cat:'safari',   price:1.29, price_id:'price_XXXXX03' },
  { id:4,  name:'Elefante Sabio',   emoji:'🐘', cat:'safari',   price:1.29, price_id:'price_XXXXX04' },
  { id:5,  name:'Pez Tropical',     emoji:'🐠', cat:'mar',      price:0.99, price_id:'price_XXXXX05' },
  { id:6,  name:'Pulpo Bailarín',   emoji:'🐙', cat:'mar',      price:1.49, price_id:'price_XXXXX06' },
  { id:7,  name:'Zorro Astuto',     emoji:'🦊', cat:'bosque',   price:0.99, price_id:'price_XXXXX07' },
  { id:8,  name:'Oso Curioso',      emoji:'🐻', cat:'bosque',   price:0.99, price_id:'price_XXXXX08' },
  { id:9,  name:'Vaca Contenta',    emoji:'🐄', cat:'granja',   price:0.99, price_id:'price_XXXXX09' },
  { id:10, name:'Cerdo Rosa',       emoji:'🐷', cat:'granja',   price:0.99, price_id:'price_XXXXX10' },
  { id:11, name:'Pingüino Cool',    emoji:'🐧', cat:'mar',      price:1.29, price_id:'price_XXXXX11' },
  { id:12, name:'Tigre Feroz',      emoji:'🐯', cat:'safari',   price:1.29, price_id:'price_XXXXX12' },
  { id:13, name:'Conejo Veloz',     emoji:'🐰', cat:'mascotas', price:0.99, price_id:'price_XXXXX13' },
  { id:14, name:'Loro Parlanchín',  emoji:'🦜', cat:'granja',   price:1.49, price_id:'price_XXXXX14' },
  { id:15, name:'Rana Saltarina',   emoji:'🐸', cat:'bosque',   price:0.99, price_id:'price_XXXXX15' },
  { id:16, name:'Unicornio Mágico', emoji:'🦄', cat:'mascotas', price:1.99, price_id:'price_XXXXX16' },
  { id:17, name:'Ballena Amiga',    emoji:'🐋', cat:'mar',      price:1.49, price_id:'price_XXXXX17' },
  { id:18, name:'Búho Nocturno',    emoji:'🦉', cat:'bosque',   price:1.29, price_id:'price_XXXXX18' },
  { id:19, name:'Jirafa Alta',      emoji:'🦒', cat:'safari',   price:1.29, price_id:'price_XXXXX19' },
  { id:20, name:'Pollo Loco',       emoji:'🐔', cat:'granja',   price:0.99, price_id:'price_XXXXX20' },
  { id:21, name:'Koala Soñoliento', emoji:'🐨', cat:'bosque',   price:1.29, price_id:'price_XXXXX21' },
  { id:22, name:'Mono Travieso',    emoji:'🐒', cat:'safari',   price:0.99, price_id:'price_XXXXX22' },
  { id:23, name:'Delfín Saltarín',  emoji:'🐬', cat:'mar',      price:1.49, price_id:'price_XXXXX23' },
  { id:24, name:'Tortuga Sabia',    emoji:'🐢', cat:'mar',      price:0.99, price_id:'price_XXXXX24' },
  { id:25, name:'Panda Adorable',   emoji:'🐼', cat:'bosque',   price:1.99, price_id:'price_XXXXX25' },
  { id:26, name:'Caballo Veloz',    emoji:'🐴', cat:'granja',   price:0.99, price_id:'price_XXXXX26' },
  { id:27, name:'Búfalo Fuerte',    emoji:'🦬', cat:'safari',   price:1.29, price_id:'price_XXXXX27' },
  { id:28, name:'Mariposa Bella',   emoji:'🦋', cat:'bosque',   price:1.49, price_id:'price_XXXXX28' },
  { id:29, name:'Cangrejo Rojo',    emoji:'🦀', cat:'mar',      price:1.29, price_id:'price_XXXXX29' },
  { id:30, name:'Oveja Esponjosa',  emoji:'🐑', cat:'granja',   price:0.99, price_id:'price_XXXXX30' },
];

const packs = [
  { id:'p1', name:'Pack Mascotas', emojis:'🐶🐱🐰🦄', items:4, price:2.99, old:3.96, desc:'Los 4 stickers de mascotas favoritas', badge:'25% OFF', price_id:'price_PACK01' },
  { id:'p2', name:'Pack Safari',   emojis:'🦁🐘🐯🦒', items:6, price:4.99, old:7.74, desc:'6 animales salvajes del safari',        badge:'35% OFF', price_id:'price_PACK02' },
  { id:'p3', name:'Pack Océano',   emojis:'🐠🐙🐧🐋', items:6, price:5.49, old:8.24, desc:'6 criaturas del fondo del mar',         badge:'33% OFF', price_id:'price_PACK03' },
  { id:'p4', name:'Pack Bosque',   emojis:'🦊🐻🐼🦉', items:6, price:4.99, old:7.54, desc:'6 animales del bosque encantado',       badge:'34% OFF', price_id:'price_PACK04' },
  { id:'p5', name:'Pack Granja',   emojis:'🐄🐷🐔🐑', items:6, price:3.99, old:5.94, desc:'6 amigos de la granja',                 badge:'33% OFF', price_id:'price_PACK05' },
  { id:'p6', name:'Pack Completo', emojis:'🐾🌟✨🎉', items:30, price:14.99, old:36.00, desc:'¡TODOS los 30 stickers disponibles!', badge:'🔥 MEJOR OFERTA', price_id:'price_PACK06' },
];

// ══════════════════════════════════════════════
//  STRIPE INIT
// ══════════════════════════════════════════════
const stripe = Stripe(STRIPE_PUBLISHABLE_KEY);
let stripeElements = null;
let stripeCardElement = null;

// ══════════════════════════════════════════════
//  ESTADO
// ══════════════════════════════════════════════
let cart = [];
let currentFilter = 'all';

// ══════════════════════════════════════════════
//  RENDER
// ══════════════════════════════════════════════
function renderStickers(filter = 'all') {
  const grid = document.getElementById('sticker-grid');
  const filtered = filter === 'all' ? stickers : stickers.filter(s => s.cat === filter);
  grid.innerHTML = '';
  filtered.forEach((s, i) => {
    const inCart = cart.some(c => c.id === s.id);
    const card = document.createElement('div');
    card.className = 'card';
    card.style.animationDelay = `${i * 0.04}s`;
    card.innerHTML = `
      <span class="card-emoji">${s.emoji}</span>
      <div class="card-body">
        <div class="card-name">${s.name}</div>
        <div class="card-cat">${s.cat}</div>
        <div class="card-footer">
          <span class="card-price">${s.price.toFixed(2)}€</span>
          <button class="add-btn ${inCart?'added':''}" onclick="addToCart(${s.id}, event)">${inCart?'✓':'+'}</button>
        </div>
      </div>`;
    grid.appendChild(card);
  });
}

function renderPacks() {
  const grid = document.getElementById('packs-grid');
  grid.innerHTML = '';
  packs.forEach(p => {
    const card = document.createElement('div');
    card.className = 'pack-card';
    card.innerHTML = `
      <div class="pack-badge">${p.badge}</div>
      <div class="pack-emoji-row">${p.emojis}</div>
      <div class="pack-name">${p.name}</div>
      <div class="pack-desc">${p.desc} · ${p.items} stickers</div>
      <div class="pack-footer">
        <div>
          <span class="pack-price">${p.price.toFixed(2)}€</span>
          <span class="pack-old-price">${p.old.toFixed(2)}€</span>
        </div>
        <button class="pack-buy-btn" onclick="addPackToCart('${p.id}')">Añadir 🛒</button>
      </div>`;
    grid.appendChild(card);
  });
}

function filterStickers(cat, btn) {
  currentFilter = cat;
  document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderStickers(cat);
}

// ══════════════════════════════════════════════
//  CARRITO
// ══════════════════════════════════════════════
function addToCart(id, e) {
  e.stopPropagation();
  const s = stickers.find(x => x.id === id);
  if (!s) return;
  if (cart.some(c => c.id === id)) { showToast(`${s.emoji} Ya está en el carrito`); return; }
  cart.push({ ...s, type: 'sticker' });
  updateCartCount();
  renderStickers(currentFilter);
  showToast(`${s.emoji} ¡Añadido!`);
}

function addPackToCart(pid) {
  const p = packs.find(x => x.id === pid);
  if (!p) return;
  if (cart.some(c => c.id === pid)) { showToast('📦 Este pack ya está en el carrito'); return; }
  cart.push({ id: pid, name: p.name, emoji: '📦', price: p.price, price_id: p.price_id, type: 'pack' });
  updateCartCount();
  showToast(`📦 ${p.name} añadido!`);
}

function removeFromCart(id) {
  cart = cart.filter(c => String(c.id) !== String(id));
  updateCartCount();
  renderCartItems();
  renderStickers(currentFilter);
}

function updateCartCount() {
  document.getElementById('cart-count').textContent = cart.length;
}

function getTotal() {
  return cart.reduce((s, i) => s + i.price, 0);
}

// ══════════════════════════════════════════════
//  MODAL CARRITO
// ══════════════════════════════════════════════
function openCart() {
  renderCartItems();
  document.getElementById('cart-overlay').classList.add('open');
}
function closeCart() { document.getElementById('cart-overlay').classList.remove('open'); }
function closeCartIfOutside(e) { if (e.target.id === 'cart-overlay') closeCart(); }

function renderCartItems() {
  const list = document.getElementById('cart-items-list');
  const totalRow = document.getElementById('cart-total-row');
  const btn = document.getElementById('checkout-main-btn');

  if (cart.length === 0) {
    list.innerHTML = `<div class="cart-empty"><span>🛒</span>Tu carrito está vacío.<br>¡Añade algunos stickers!</div>`;
    totalRow.style.display = 'none';
    btn.disabled = true;
    return;
  }

  list.innerHTML = cart.map(item => `
    <div class="cart-item">
      <span class="cart-item-emoji">${item.emoji}</span>
      <div class="cart-item-info">
        <div class="cart-item-name">${item.name}</div>
        <div class="cart-item-price">${item.price.toFixed(2)}€</div>
      </div>
      <button class="remove-btn" onclick="removeFromCart('${item.id}')">🗑</button>
    </div>`).join('');

  document.getElementById('cart-total-price').textContent = getTotal().toFixed(2) + '€';
  totalRow.style.display = 'flex';
  btn.disabled = false;
}

// ══════════════════════════════════════════════
//  MODAL CHECKOUT + STRIPE
// ══════════════════════════════════════════════
function goToCheckout() {
  closeCart();
  openCheckout();
}

function openCheckout() {
  const total = getTotal();
  document.getElementById('checkout-title').textContent = `💳 Pagar ${total.toFixed(2)}€`;

  const summaryLines = cart.map(i =>
    `<div class="order-line"><span>${i.emoji} ${i.name}</span><span>${i.price.toFixed(2)}€</span></div>`
  ).join('');

  document.getElementById('checkout-content').innerHTML = `
    <div class="order-summary">
      <div class="order-summary-title">Resumen del pedido</div>
      ${summaryLines}
      <div class="order-line total"><span>Total</span><span>${total.toFixed(2)}€</span></div>
    </div>
    <div class="checkout-form">
      <div class="form-group">
        <label>Nombre completo</label>
        <input type="text" id="f-name" placeholder="Ana García" autocomplete="name" />
      </div>
      <div class="form-group">
        <label>Email (para recibir tus stickers)</label>
        <input type="email" id="f-email" placeholder="ana@email.com" autocomplete="email" />
      </div>
      <div class="stripe-section">
        <label>Datos de tarjeta</label>
        <div id="stripe-card-element"></div>
        <div id="stripe-card-errors"></div>
      </div>
      <div class="secure-badge">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg>
        Pago 100% seguro con <strong style="margin-left:4px">Stripe</strong>
      </div>
      <button class="checkout-btn" id="pay-btn" onclick="submitPayment()">
        🔐 Pagar ${total.toFixed(2)}€
      </button>
    </div>`;

  document.getElementById('checkout-overlay').classList.add('open');
  initStripeElement();
}

function initStripeElement() {
  stripeElements = stripe.elements();
  stripeCardElement = stripeElements.create('card', {
    style: {
      base: {
        fontFamily: "'Nunito', sans-serif",
        fontSize: '16px',
        color: '#2D2D2D',
        '::placeholder': { color: '#AAAAAA' },
      },
      invalid: { color: '#E53935' }
    },
    hidePostalCode: true
  });
  stripeCardElement.mount('#stripe-card-element');
  stripeCardElement.on('change', e => {
    document.getElementById('stripe-card-errors').textContent = e.error ? e.error.message : '';
  });
}

async function submitPayment() {
  const name  = document.getElementById('f-name').value.trim();
  const email = document.getElementById('f-email').value.trim();
  const btn   = document.getElementById('pay-btn');

  if (!name)  { document.getElementById('f-name').classList.add('error');  showToast('⚠️ Escribe tu nombre'); return; }
  if (!email || !email.includes('@')) { document.getElementById('f-email').classList.add('error'); showToast('⚠️ Email inválido'); return; }

  // Validar tarjeta (mock)
  const cardError = stripeCardElement._validate ? stripeCardElement._validate() : null;
  if (cardError) {
    document.getElementById('stripe-card-errors').textContent = cardError;
    return;
  }

  btn.disabled = true;
  btn.innerHTML = `<span class="spinner"></span> Procesando...`;

  try {
    /*
     * ── PRODUCCIÓN ──────────────────────────────────────────────────
     * Descomenta este bloque y elimina el "clientSecret" de mock:
     *
     * const lineItems = cart.map(i => ({ price_id: i.price_id, name: i.name, amount: Math.round(i.price * 100) }));
     * const res = await fetch(`${API_BASE}/create-payment-intent`, {
     *   method: 'POST',
     *   headers: { 'Content-Type': 'application/json' },
     *   body: JSON.stringify({ items: lineItems, email, name })
     * });
     * if (!res.ok) throw new Error('Error del servidor');
     * const { clientSecret } = await res.json();
     * ────────────────────────────────────────────────────────────────
     */
    const clientSecret = 'pi_preview_secret'; // mock

    const { error, paymentIntent } = await stripe.confirmCardPayment(clientSecret, {
      payment_method: { card: stripeCardElement, billing_details: { name, email } },
      receipt_email: email
    });

    if (error) {
      document.getElementById('stripe-card-errors').textContent = error.message;
      btn.disabled = false;
      btn.innerHTML = `🔐 Reintentar`;
      return;
    }

    if (paymentIntent.status === 'succeeded') showSuccess(email, paymentIntent.id);

  } catch (err) {
    console.error(err);
    showToast('❌ Error de conexión. Inténtalo de nuevo.');
    btn.disabled = false;
    btn.innerHTML = `🔐 Reintentar`;
  }
}

function showSuccess(email, paymentId) {
  cart = [];
  updateCartCount();
  renderStickers(currentFilter);

  document.getElementById('checkout-content').innerHTML = `
    <div class="success-screen">
      <div class="big-emoji">🎉</div>
      <h2>¡Pago completado!</h2>
      <p>Tus stickers han sido enviados a<br><strong>${email}</strong></p>
      <p style="margin-top:12px;font-size:0.82rem;color:#AAA">ID: ${paymentId}</p>
      <p style="margin-top:16px;font-size:0.9rem">Revisa tu bandeja de entrada (y spam) 🐾</p>
      <button class="checkout-btn" style="margin-top:24px" onclick="closeCheckout()">¡Seguir comprando! →</button>
    </div>`;
}

function closeCheckout() { document.getElementById('checkout-overlay').classList.remove('open'); }
function closeCheckoutIfOutside(e) { if (e.target.id === 'checkout-overlay') closeCheckout(); }

// ══════════════════════════════════════════════
//  TOAST
// ══════════════════════════════════════════════
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(t._timer);
  t._timer = setTimeout(() => t.classList.remove('show'), 2500);
}

// ══════════════════════════════════════════════
//  INIT
// ══════════════════════════════════════════════
renderStickers();
renderPacks();
</script>
</body>
</html>
