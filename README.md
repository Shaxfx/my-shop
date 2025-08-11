# my-shop
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>MyShop — HTML версия (демо)</title>
  <style>
    /* Минималистичные стили, вдохновлённые тёмной темой Tailwind */
    :root{--bg:#0f1720;--panel:#111827;--muted:#9ca3af;--accent:#f59e0b;--card:#1f2937;--glass:rgba(255,255,255,0.03)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,'Segoe UI',Roboto,'Helvetica Neue',Arial;background:linear-gradient(180deg,var(--bg),#0b1220);color:#e6edf3;min-height:100vh}
    a{color:inherit;text-decoration:none}
    .container{max-width:1100px;margin:0 auto;padding:20px}
    header{backdrop-filter:blur(6px);background:rgba(10,15,20,0.4);position:sticky;top:0;z-index:50}
    .topbar{display:flex;justify-content:space-between;align-items:center;padding:14px 20px}
    .brand{font-weight:700;font-size:20px}
    nav a{margin-right:14px;opacity:.9}
    .badge{background:var(--accent);color:#0b1220;padding:4px 8px;border-radius:999px;font-size:12px;margin-left:8px}
    .panel{background:var(--panel);padding:18px;border-radius:10px;margin-bottom:18px}
    .grid{display:grid;gap:16px}
    .grid.cols-3{grid-template-columns:repeat(3,1fr)}
    .product{padding:14px;background:linear-gradient(180deg,var(--card),#0f1720);border-radius:8px}
    .btn{background:var(--accent);color:#07111a;padding:8px 12px;border-radius:8px;border:none;cursor:pointer}
    .btn.secondary{background:#26303a;color:var(--muted)}
    footer{opacity:.9;padding:18px 0;color:var(--muted)}
    input,textarea,select{padding:8px;border-radius:6px;border:1px solid rgba(255,255,255,0.03);background:#fff0; color:inherit;width:100%}
    .admin-tabs button{padding:8px 10px;border-radius:8px;border:none;background:#18202a;color:var(--muted);cursor:pointer;margin-right:8px}
    .admin-tabs button.active{background:var(--accent);color:#07111a}
    .cookie-consent{position:fixed;right:18px;bottom:18px;background:rgba(12,17,20,0.95);padding:14px;border-radius:10px;max-width:320px;box-shadow:0 10px 30px rgba(0,0,0,0.6)}
    .muted{color:var(--muted)}
    .flex{display:flex;gap:12px;align-items:center}
    .space-between{display:flex;justify-content:space-between;align-items:center}
    .hidden{display:none}
    @media (max-width:800px){.grid.cols-3{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <header>
    <div class="topbar container">
      <div class="flex"><div class="brand">MyShop</div>
        <nav style="margin-left:16px"><a href="#/shop">Магазин</a><a href="#/admin">Админ</a><a href="#/privacy">Политика</a><a href="#/copyright">Авторские права</a></nav>
      </div>
      <div class="flex">
        <a href="#/cart">Корзина <span id="cart-badge" class="badge">0</span></a>
      </div>
    </div>
  </header>

  <main class="container" id="app">
    <!-- Контент рендерится сюда JS -->
  </main>

  <div id="cookie" class="cookie-consent hidden" role="dialog" aria-live="polite">
    <div style="font-weight:600">Мы используем cookies</div>
    <div class="muted" style="margin-top:8px;font-size:13px">Этот сайт использует cookies для улучшения работы и аналитики. Вы можете принять или отклонить.</div>
    <div style="margin-top:10px" class="flex">
      <button id="accept-cookies" class="btn">Принять все</button>
      <button id="reject-cookies" class="btn secondary">Отклонить</button>
      <a href="#/privacy" style="margin-left:auto;align-self:center;text-decoration:underline">Подробнее</a>
    </div>
  </div>

  <footer class="container">
    <div class="space-between"><div>© <span id="year"></span> MyShop — Все права защищены.</div>
      <div class="muted"><a href="#/privacy">Политика конфиденциальности</a> · <a href="#/copyright">Авторские права</a></div>
    </div>
  </footer>

  <script>
    /***** Простая SPA на чистом JS: роутинг по хешу, localStorage, корзина, админ-панель, cookie-consent *****/
    (function(){
      // --- State + persistence ---
      const STORAGE_KEY = 'shop_demo_v1_html';
      const defaultProducts = [
        { id:'p-1', title:'Кофейный набор', price:29.99, stock:12, description:'Натуральный кофе в стильной упаковке.' },
        { id:'p-2', title:'Керамическая кружка', price:12.5, stock:30, description:'Ручная работа, коричневое глазурование.' },
        { id:'p-3', title:'Шоколадный набор', price:19.0, stock:7, description:'Набор шоколада ручной работы.' }
      ];
      let state = loadState() || { products: defaultProducts, cart: [], orders: [], user: { id:null, name:null, consent:{cookies:false,privacy:false} } };

      function loadState(){
        try{ const raw = localStorage.getItem(STORAGE_KEY); return raw? JSON.parse(raw): null }catch(e){return null}
      }
      function saveState(){ localStorage.setItem(STORAGE_KEY, JSON.stringify(state)) }

      // --- Utils ---
      function $(sel, el=document){ return el.querySelector(sel) }
      function render(template){ document.getElementById('app').innerHTML = template }
      function formatPrice(n){ return '$'+Number(n).toFixed(2) }
      function findProduct(id){ return state.products.find(p=>p.id===id) }
      function cartCount(){ return state.cart.reduce((s,i)=>s+i.qty,0) }

      // --- Cart helpers ---
      function addToCart(id, qty=1){ const item = state.cart.find(i=>i.id===id); if(item) item.qty += qty; else state.cart.push({id,qty}); saveState(); updateCartBadge(); }
      function updateCart(id, qty){ state.cart = state.cart.map(i=> i.id===id? {...i, qty}: i).filter(i=>i.qty>0); saveState(); updateCartBadge(); }
      function clearCart(){ state.cart = []; saveState(); updateCartBadge(); }

      // --- Orders ---
      function placeOrder(billing){ const order = { id:'o-'+Date.now(), items: JSON.parse(JSON.stringify(state.cart)), billing, status:'processing', createdAt: new Date().toISOString() }; state.orders.unshift(order); clearCart(); saveState(); return order }

      // --- Admin helpers ---
      function createOrUpdateProduct(data){ const idx = state.products.findIndex(p=>p.id===data.id); if(idx===-1){ data.id = data.id || 'p-'+Date.now(); state.products.unshift(data) } else { state.products[idx] = Object.assign({}, state.products[idx], data) } saveState() }
      function removeProduct(id){ state.products = state.products.filter(p=>p.id!==id); saveState() }

      // --- Routing ---
      function getHash(){ return location.hash.split('?')[0] || '#/home' }
      function getQuery(){ const q = location.hash.split('?')[1]; return q? new URLSearchParams(q): new URLSearchParams() }
      function navigate(hash){ location.hash = hash }

      // --- Rendering pages ---
      function renderHome(){ render(`
        <div class="panel">
          <h1 style="font-size:28px;margin:0 0 8px">Добро пожаловать в MyShop</h1>
          <p class="muted">Небольшой демонстрационный магазин с панелью управления конфиденциальностью и авторскими правами.</p>
          <div style="margin-top:12px"><a href="#/shop" class="btn">Перейти в магазин</a></div>
        </div>
        <div class="grid cols-3">
          <div class="panel"><h3>Безопасные платежи</h3><div class="muted">Интеграция с провайдерами (Stripe/PayPal).</div></div>
          <div class="panel"><h3>Управление данными</h3><div class="muted">Панель конфиденциальности, управление cookies и доступ пользователю.</div></div>
          <div class="panel"><h3>Авторские права</h3><div class="muted">Шаблон страниц для DMCA/уведомлений об авторском праве.</div></div>
        </div>
      `) }

      function renderShop(){ render(`
        <h2 style="margin-top:4px">Магазин</h2>
        <div class="grid cols-3">${state.products.map(p=>`
          <div class="product">
            <div style="height:120px;background:linear-gradient(180deg,#0b1318,#142129);border-radius:6px;display:flex;align-items:center;justify-content:center;margin-bottom:10px">изображение</div>
            <div style="font-weight:600">${p.title}</div>
            <div class="muted" style="font-size:13px;margin:6px 0">${p.description}</div>
            <div class="space-between"><div style="font-weight:700">${formatPrice(p.price)}</div>
            <div><button class="btn" data-action="add" data-id="${p.id}">В корзину</button> <a href="#/product?id=${p.id}" class="muted" style="margin-left:8px">Подробнее</a></div></div>
          </div>`).join('')}</div>
      `) }

      function renderProduct(){ const id = getQuery().get('id') || (state.products[0] && state.products[0].id); const p = findProduct(id); if(!p){ render('<div class="panel">Товар не найден</div>'); return }
        render(`
          <a href="#/shop" class="muted">← Назад</a>
          <div class="grid" style="grid-template-columns:1fr 1fr;margin-top:12px;gap:18px">
            <div class="panel" style="height:260px;display:flex;align-items:center;justify-content:center">Крупное изображение</div>
            <div class="panel">
              <h2 style="margin:0 0 6px">${p.title}</h2>
              <div class="muted">${p.description}</div>
              <div style="font-weight:700;margin-top:12px">${formatPrice(p.price)}</div>
              <div style="margin-top:12px"><button class="btn" data-action="add" data-id="${p.id}">Добавить в корзину</button></div>
            </div>
          </div>
        `)
      }

      function renderCart(){ const items = state.cart.map(i=>({ ...findProduct(i.id), qty:i.qty })); const subtotal = items.reduce((s,it)=>s+(it?.price||0)*it.qty,0);
        render(`
          <h2>Корзина</h2>
          ${items.length===0? `<div class="panel">Корзина пуста</div>` : `
            <div class="grid" style="grid-template-columns:2fr 1fr;gap:18px">
              <div>
                ${items.map(it=>`
                  <div class="product" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
                    <div>
                      <div style="font-weight:600">${it.title}</div>
                      <div class="muted">${formatPrice(it.price)}</div>
                    </div>
                    <div style="display:flex;gap:8px;align-items:center">
                      <input type="number" min="1" value="${it.qty}" data-action="qty" data-id="${it.id}" style="width:64px;padding:6px;border-radius:6px;background:transparent;border:1px solid rgba(255,255,255,0.03)" />
                    </div>
                  </div>
                `).join('')}
              </div>
              <div class="panel">
                <div style="font-weight:700">Итого: ${formatPrice(subtotal)}</div>
                <div style="margin-top:12px"><a href="#/checkout" class="btn">Оформить заказ</a></div>
              </div>
            </div>
          `}
        `)
      }

      function renderCheckout(){ render(`
        <h2>Оформление заказа</h2>
        <form id="checkout-form" class="panel" style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
          <input name="name" placeholder="Имя" required />
          <input name="email" placeholder="Email" required />
          <input name="address" placeholder="Адрес" style="grid-column:1/3" required />
          <div style="grid-column:1/3;margin-top:8px"><button class="btn">Подтвердить заказ (демо)</button></div>
        </form>
      `) }

      function renderCheckoutSuccess(order){ render(`
        <div class="panel">
          <h2>Спасибо за заказ!</h2>
          <p class="muted">Номер заказа: <strong>${order.id}</strong></p>
          <a href="#/home" class="btn" style="margin-top:12px;display:inline-block">Вернуться домой</a>
        </div>
      `) }

      function renderAdmin(){ render(`
        <h2>Админ-панель</h2>
        <div class="panel">
          <div class="admin-tabs" style="margin-bottom:12px">
            <button class="tab-btn active" data-tab="products">products</button>
            <button class="tab-btn" data-tab="orders">orders</button>
            <button class="tab-btn" data-tab="privacy">privacy</button>
            <button class="tab-btn" data-tab="copyright">copyright</button>
          </div>
          <div id="admin-area"></div>
        </div>
      `); renderAdminProducts() }

      function renderAdminProducts(){ const html = `
        <div style="display:grid;grid-template-columns:2fr 1fr;gap:12px">
          <div>
            ${state.products.map(p=>`
              <div class="product" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
                <div>
                  <div style="font-weight:600">${p.title}</div>
                  <div class="muted">${formatPrice(p.price)} · Остаток: ${p.stock}</div>
                </div>
                <div style="display:flex;gap:6px">
                  <button class="btn secondary" data-action="edit-product" data-id="${p.id}">Изменить</button>
                  <button class="btn" data-action="remove-product" data-id="${p.id}">Удалить</button>
                </div>
              </div>
            `).join('')}
          </div>
          <div style="padding:12px;background:rgba(255,255,255,0.02);border-radius:8px">
            <h4 id="product-form-title">Новый товар</h4>
            <input id="prod-id" placeholder="(id auto)" style="display:none" />
            <input id="prod-title" placeholder="Название" />
            <input id="prod-price" type="number" placeholder="Цена" />
            <input id="prod-stock" type="number" placeholder="Остаток" />
            <textarea id="prod-desc" placeholder="Описание" style="height:80px"></textarea>
            <div style="margin-top:8px;display:flex;gap:8px"><button id="save-prod" class="btn">Сохранить</button><button id="new-prod" class="btn secondary">Новый</button></div>
          </div>
        </div>
      `; document.getElementById('admin-area').innerHTML = html }

      function renderAdminOrders(){ const html = state.orders.length===0? '<div class="muted">Нет заказов</div>' : state.orders.map(o=>`
        <div class="product" style="margin-bottom:8px">
          <div style="display:flex;justify-content:space-between"><div><div style="font-weight:600">Заказ ${o.id}</div><div class="muted">${o.createdAt}</div></div><div style="font-weight:700">${o.items.reduce((s,i)=>s+(i.qty||0),0)} шт</div></div>
        </div>
      `).join(''); document.getElementById('admin-area').innerHTML = html }

      function renderAdminPrivacy(){ const stored = localStorage.getItem('privacy_policy_text') || 'Политика конфиденциальности — пример. Обновите содержимое.'; document.getElementById('admin-area').innerHTML = `
        <div>
          <h4>Текст политики конфиденциальности</h4>
          <textarea id="privacy-text" style="width:100%;height:160px">${stored}</textarea>
          <div style="margin-top:8px"><button id="save-privacy" class="btn">Сохранить</button></div>
          <div style="margin-top:12px"><h4>Согласия пользователей</h4><div class="panel">Cookies: ${state.user.consent.cookies? 'Да':'Нет'}<br/>Privacy: ${state.user.consent.privacy? 'Да':'Нет'}</div></div>
        </div>
      ` }

      function renderAdminCopyright(){ const stored = localStorage.getItem('copyright_text') || `© ${new Date().getFullYear()} MyShop. Все права защищены.`; document.getElementById('admin-area').innerHTML = `
        <div>
          <h4>Настройки авторских прав и DMCA</h4>
          <textarea id="copyright-text" style="width:100%;height:120px">${stored}</textarea>
          <div style="margin-top:8px"><button id="save-copyright" class="btn">Сохранить</button></div>
          <div class="muted" style="margin-top:8px">Рекомендуется указать контактный email для DMCA-уведомлений, процедуру ответа на жалобы и порядок удаления контента.</div>
        </div>
      ` }

      function renderPrivacy(){ const stored = localStorage.getItem('privacy_policy_text'); render(`
        <h2>Политика конфиденциальности</h2>
        <div class="panel">${stored || 'Политика конфиденциальности отсутствует. Админ может добавить текст.'}</div>
      `) }

      function renderCopyright(){ const stored = localStorage.getItem('copyright_text') || `© ${new Date().getFullYear()} MyShop. Все права защищены.`; render(`
        <h2>Авторские права</h2>
        <div class="panel">${stored}</div>
      `) }

      // --- Event delegation for clicks and inputs ---
      document.body.addEventListener('click', function(e){
        const target = e.target;
        const action = target.dataset && target.dataset.action;
        if(action === 'add'){ addToCart(target.dataset.id); alert('Добавлено в корзину'); }
        if(action === 'remove-product'){ if(confirm('Удалить товар?')){ removeProduct(target.dataset.id); renderCurrent(); }}
        if(action === 'edit-product'){ const p = findProduct(target.dataset.id); if(p){ document.getElementById('prod-id').value = p.id; document.getElementById('prod-title').value = p.title; document.getElementById('prod-price').value = p.price; document.getElementById('prod-stock').value = p.stock; document.getElementById('prod-desc').value = p.description; document.getElementById('product-form-title').textContent = 'Редактировать товар' } }
      });

      document.body.addEventListener('input', function(e){ const t = e.target; if(t.dataset && t.dataset.action === 'qty'){ const id = t.dataset.id; const val = Number(t.value) || 1; updateCart(id, val); } });

      document.body.addEventListener('submit', function(e){ if(e.target && e.target.id === 'checkout-form'){ e.preventDefault(); const fd = new FormData(e.target); const billing = { name: fd.get('name'), email: fd.get('email'), address: fd.get('address') }; const order = placeOrder(billing); renderCheckoutSuccess(order); } });

      // Admin area interactions (buttons inside admin-area are created dynamically)
      document.addEventListener('click', function(e){ const t = e.target; if(!t) return; if(t.classList && t.classList.contains('tab-btn')){ document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active')); t.classList.add('active'); const tab = t.dataset.tab; if(tab==='products') renderAdminProducts(); if(tab==='orders') renderAdminOrders(); if(tab==='privacy') renderAdminPrivacy(); if(tab==='copyright') renderAdminCopyright(); }

        if(t.id === 'save-prod'){ const id = document.getElementById('prod-id').value || null; const title = document.getElementById('prod-title').value; const price = Number(document.getElementById('prod-price').value)||0; const stock = Number(document.getElementById('prod-stock').value)||0; const desc = document.getElementById('prod-desc').value; if(!title){ alert('Введите название'); return } createOrUpdateProduct({ id, title, price, stock, description:desc }); renderAdminProducts(); }
        if(t.id === 'new-prod'){ document.getElementById('prod-id').value=''; document.getElementById('prod-title').value=''; document.getElementById('prod-price').value=''; document.getElementById('prod-stock').value=''; document.getElementById('prod-desc').value=''; document.getElementById('product-form-title').textContent='Новый товар' }
        if(t.id === 'save-privacy'){ const val = document.getElementById('privacy-text').value; localStorage.setItem('privacy_policy_text', val); alert('Сохранено (локально)'); }
        if(t.id === 'save-copyright'){ const val = document.getElementById('copyright-text').value; localStorage.setItem('copyright_text', val); alert('Сохранено (локально)'); }
      });

      // Cookie consent
      function updateCookieUI(){ const consent = state.user.consent; const el = document.getElementById('cookie'); if(!consent.cookies){ el.classList.remove('hidden') } else { el.classList.add('hidden') } }
      document.getElementById('accept-cookies').addEventListener('click', ()=>{ state.user.consent.cookies = true; state.user.consent.privacy = true; saveState(); updateCookieUI(); alert('Спасибо — cookies включены') });
      document.getElementById('reject-cookies').addEventListener('click', ()=>{ state.user.consent.cookies = false; saveState(); updateCookieUI(); alert('Cookies отключены') });

      // Cart badge
      function updateCartBadge(){ document.getElementById('cart-badge').textContent = cartCount(); }

      // Router handler
      function renderCurrent(){ const hash = getHash(); if(hash==='#/home' || hash==='#/' ) renderHome(); else if(hash==='#/shop') renderShop(); else if(hash==='#/product') renderProduct(); else if(hash==='#/cart') renderCart(); else if(hash==='#/checkout') renderCheckout(); else if(hash==='#/admin') renderAdmin(); else if(hash==='#/privacy') renderPrivacy(); else if(hash==='#/copyright') renderCopyright(); else renderHome(); }

      window.addEventListener('hashchange', renderCurrent);

      // Init
      document.getElementById('year').textContent = new Date().getFullYear(); updateCartBadge(); updateCookieUI(); if(!location.hash) location.hash = '#/home'; renderCurrent();

    })();
  </script>
</body>
</html>
