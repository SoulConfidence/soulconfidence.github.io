# soulconfidence.github.io
Интернет-магазин


<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
  <title>Зелёный Росток · интернет-магазин рассады</title>
  <style>
    :root {
      --primary: #2e7d32;
      --primary-dark: #1b5e20;
      --primary-light: #e8f5e9;
      --accent: #ffb74d;
      --bg: #fafafa;
      --surface: #ffffff;
      --text: #212121;
      --text-secondary: #616161;
      --border: #e0e0e0;
      --danger: #d32f2f;
      --radius: 16px;
      --shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
      --transition: 0.25s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: "Segoe UI", system-ui, -apple-system, "Helvetica Neue", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Header */
    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 1rem 2rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 0.75rem;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--primary-dark);
      text-decoration: none;
      letter-spacing: -0.5px;
    }

    .logo-emoji {
      font-size: 1.8rem;
      line-height: 1;
    }

    .cart-button {
      position: relative;
      background: var(--primary-light);
      border: none;
      border-radius: 50%;
      width: 48px;
      height: 48px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 1.4rem;
      transition: background var(--transition), transform var(--transition);
      color: var(--primary-dark);
    }

    .cart-button:hover {
      background: #c8e6c9;
      transform: scale(1.05);
    }

    .cart-badge {
      position: absolute;
      top: -4px;
      right: -6px;
      background: var(--accent);
      color: #212121;
      font-size: 0.75rem;
      font-weight: 700;
      min-width: 20px;
      height: 20px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 0 4px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
    }

    /* Main layout */
    main {
      flex: 1;
      width: 100%;
      max-width: 1400px;
      margin: 0 auto;
      padding: 2rem 1.5rem;
      display: flex;
      flex-direction: column;
      gap: 2rem;
    }

    /* Filters */
    .filters {
      background: var(--surface);
      border-radius: var(--radius);
      padding: 1.5rem;
      box-shadow: var(--shadow);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 1.25rem;
    }

    .filter-group {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
    }

    .filter-group label {
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--text-secondary);
    }

    .search-box {
      flex: 1 1 220px;
      min-width: 180px;
    }

    .search-box input {
      width: 100%;
      padding: 0.7rem 1rem;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 1rem;
      transition: border-color var(--transition);
      outline: none;
    }

    .search-box input:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.15);
    }

    .categories {
      display: flex;
      gap: 0.8rem;
      flex-wrap: wrap;
      align-items: center;
    }

    .categories label {
      display: flex;
      align-items: center;
      gap: 0.35rem;
      font-size: 0.9rem;
      cursor: pointer;
      padding: 0.4rem 0.7rem;
      border-radius: 20px;
      background: var(--bg);
      transition: background var(--transition);
    }

    .categories label:hover {
      background: var(--primary-light);
    }

    .price-range {
      display: flex;
      align-items: center;
      gap: 0.6rem;
    }

    .price-range input[type="range"] {
      width: 140px;
      accent-color: var(--primary);
    }

    .price-value {
      font-weight: 700;
      color: var(--primary-dark);
      min-width: 90px;
      text-align: right;
    }

    /* Catalog grid */
    .catalog {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: var(--surface);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .card:hover {
      transform: translateY(-4px);
      box-shadow: 0 16px 36px rgba(0, 0, 0, 0.1);
    }

    .card-img {
      width: 100%;
      height: 190px;
      object-fit: cover;
      background: #f0f4f0;
      display: block;
    }

    .card-body {
      padding: 1.2rem 1.2rem 1.5rem;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
      flex: 1;
    }

    .card-category {
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--primary);
      background: var(--primary-light);
      align-self: flex-start;
      padding: 0.25rem 0.7rem;
      border-radius: 12px;
    }

    .card-title {
      font-size: 1.2rem;
      font-weight: 700;
      line-height: 1.3;
    }

    .card-desc {
      color: var(--text-secondary);
      font-size: 0.9rem;
      flex: 1;
    }

    .card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 0.5rem;
    }

    .price {
      font-size: 1.35rem;
      font-weight: 800;
      color: var(--primary-dark);
    }

    .price .currency {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .btn-add {
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 10px;
      padding: 0.6rem 1.2rem;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: background var(--transition), transform var(--transition);
      display: flex;
      align-items: center;
      gap: 0.4rem;
    }

    .btn-add:hover {
      background: var(--primary-dark);
      transform: scale(1.03);
    }

    .empty-catalog {
      grid-column: 1 / -1;
      text-align: center;
      padding: 4rem 2rem;
      color: var(--text-secondary);
      font-size: 1.2rem;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    /* Cart overlay / side panel */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(33, 33, 33, 0.45);
      backdrop-filter: blur(3px);
      z-index: 200;
      display: none;
      align-items: flex-end;
      justify-content: flex-end;
    }

    .overlay.active {
      display: flex;
    }

    .cart-panel {
      background: var(--surface);
      width: 100%;
      max-width: 480px;
      height: 100vh;
      border-radius: 24px 0 0 24px;
      box-shadow: -24px 0 64px rgba(0, 0, 0, 0.2);
      display: flex;
      flex-direction: column;
      animation: slideIn 0.35s ease;
      overflow-y: auto;
    }

    @keyframes slideIn {
      from {
        transform: translateX(100%);
        opacity: 0.5;
      }
      to {
        transform: translateX(0);
        opacity: 1;
      }
    }

    .cart-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 1.5rem 1.8rem;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      background: var(--surface);
      z-index: 5;
    }

    .cart-header h2 {
      font-size: 1.5rem;
      font-weight: 700;
    }

    .cart-close {
      background: none;
      border: none;
      font-size: 1.8rem;
      cursor: pointer;
      color: var(--text-secondary);
      line-height: 1;
      padding: 0.2rem;
    }

    .cart-items {
      flex: 1;
      padding: 1rem 1.8rem;
      display: flex;
      flex-direction: column;
      gap: 1rem;
      overflow-y: auto;
    }

    .cart-item {
      display: flex;
      gap: 1rem;
      align-items: center;
      background: var(--bg);
      border-radius: 14px;
      padding: 0.8rem;
    }

    .cart-item img {
      width: 64px;
      height: 64px;
      object-fit: cover;
      border-radius: 10px;
      background: #f0f4f0;
    }

    .cart-item-info {
      flex: 1;
      min-width: 0;
    }

    .cart-item-name {
      font-weight: 600;
      font-size: 0.95rem;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .cart-item-price {
      color: var(--text-secondary);
      font-size: 0.85rem;
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin-top: 0.3rem;
    }

    .qty-btn {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      border: 1px solid var(--border);
      background: white;
      font-size: 1.2rem;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background var(--transition);
      color: var(--text);
      line-height: 1;
    }

    .qty-btn:hover {
      background: var(--primary-light);
    }

    .qty-value {
      min-width: 24px;
      text-align: center;
      font-weight: 700;
    }

    .btn-remove {
      background: none;
      border: none;
      color: var(--danger);
      font-size: 0.85rem;
      cursor: pointer;
      text-decoration: underline;
      padding: 0.2rem 0.4rem;
    }

    .cart-summary {
      padding: 1.2rem 1.8rem;
      border-top: 1px solid var(--border);
      background: var(--surface);
      position: sticky;
      bottom: 0;
    }

    .cart-total {
      display: flex;
      justify-content: space-between;
      font-size: 1.3rem;
      font-weight: 800;
      margin-bottom: 1.2rem;
    }

    .btn-checkout {
      width: 100%;
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 12px;
      padding: 1rem;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      transition: background var(--transition);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
    }

    .btn-checkout:hover {
      background: var(--primary-dark);
    }

    .btn-checkout:disabled {
      background: #bdbdbd;
      cursor: not-allowed;
    }

    /* Modal (order form & info) */
    .modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      z-index: 300;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
      backdrop-filter: blur(2px);
    }

    .modal.active {
      display: flex;
    }

    .modal-content {
      background: var(--surface);
      border-radius: 24px;
      max-width: 520px;
      width: 100%;
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: 0 32px 64px rgba(0, 0, 0, 0.25);
      padding: 2rem;
      animation: fadeUp 0.3s ease;
    }

    @keyframes fadeUp {
      from {
        transform: translateY(24px);
        opacity: 0;
      }
      to {
        transform: translateY(0);
        opacity: 1;
      }
    }

    .modal-close {
      float: right;
      background: none;
      border: none;
      font-size: 1.8rem;
      cursor: pointer;
      color: var(--text-secondary);
      line-height: 1;
    }

    .modal h2 {
      margin-bottom: 1.5rem;
      font-size: 1.6rem;
      color: var(--primary-dark);
    }

    .form-group {
      margin-bottom: 1.2rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .form-group label {
      font-weight: 600;
      font-size: 0.9rem;
      color: var(--text-secondary);
    }

    .form-group input,
    .form-group textarea {
      padding: 0.8rem 1rem;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 1rem;
      font-family: inherit;
      transition: border-color var(--transition);
      outline: none;
      resize: vertical;
    }

    .form-group input:focus,
    .form-group textarea:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.12);
    }

    .btn-submit {
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 12px;
      padding: 0.9rem 1.5rem;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      width: 100%;
      transition: background var(--transition);
      margin-top: 0.5rem;
    }

    .btn-submit:hover {
      background: var(--primary-dark);
    }

    /* Order info (после оформления) */
    .order-info {
      display: none;
      flex-direction: column;
      gap: 1.2rem;
    }

    .order-info.active {
      display: flex;
    }

    .order-details {
      background: var(--primary-light);
      border-radius: 16px;
      padding: 1.2rem 1.5rem;
    }

    .order-details h3 {
      margin-bottom: 0.8rem;
      color: var(--primary-dark);
    }

    .order-details p {
      margin-bottom: 0.4rem;
      font-size: 0.95rem;
    }

    .order-items-list {
      list-style: none;
      margin: 0.8rem 0;
    }

    .order-items-list li {
      display: flex;
      justify-content: space-between;
      padding: 0.35rem 0;
      border-bottom: 1px dashed #c8e6c9;
      font-size: 0.9rem;
    }

    .order-total {
      font-weight: 800;
      font-size: 1.2rem;
      margin-top: 0.8rem;
      color: var(--primary-dark);
    }

    .btn-new-order {
      background: var(--accent);
      color: #212121;
      border: none;
      border-radius: 12px;
      padding: 0.8rem 1.5rem;
      font-weight: 700;
      cursor: pointer;
      font-size: 1rem;
      transition: transform var(--transition);
      margin-top: 0.5rem;
    }

    .btn-new-order:hover {
      transform: scale(1.02);
    }

    /* Footer */
    footer {
      background: var(--surface);
      border-top: 1px solid var(--border);
      padding: 1.5rem 2rem;
      text-align: center;
      color: var(--text-secondary);
      font-size: 0.9rem;
    }

    /* Responsive */
    @media (max-width: 768px) {
      header {
        padding: 1rem;
      }
      main {
        padding: 1.2rem 1rem;
      }
      .filters {
        flex-direction: column;
        align-items: stretch;
      }
      .price-range {
        justify-content: space-between;
      }
      .price-range input[type="range"] {
        width: 100px;
      }
      .cart-panel {
        max-width: 100%;
        border-radius: 0;
      }
      .overlay {
        align-items: flex-end;
      }
      .catalog {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <header>
    <a href="#" class="logo" onclick="event.preventDefault(); closeAllModals();">
      <span class="logo-emoji">🌱</span> Зелёный Росток
    </a>
    <button class="cart-button" id="cartButton" aria-label="Открыть корзину">
      🛒
      <span class="cart-badge" id="cartBadge">0</span>
    </button>
  </header>

  <main>
    <!-- Фильтры -->
    <section class="filters">
      <div class="search-box filter-group">
        <label for="searchInput">Поиск</label>
        <input type="text" id="searchInput" placeholder="Название рассады...">
      </div>
      <div class="filter-group categories" id="categoryFilters">
        <label><input type="checkbox" value="Овощи"> 🥕 Овощи</label>
        <label><input type="checkbox" value="Цветы"> 🌸 Цветы</label>
        <label><input type="checkbox" value="Пряные травы"> 🌿 Пряные травы</label>
      </div>
      <div class="filter-group price-range">
        <label>Цена до</label>
        <div style="display:flex; align-items:center; gap:0.6rem;">
          <input type="range" id="priceSlider" min="0" max="1500" step="50" value="1500">
          <span class="price-value" id="priceDisplay">≤ 1500 ₽</span>
        </div>
      </div>
    </section>

    <!-- Каталог -->
    <section class="catalog" id="catalog"></section>
  </main>

  <!-- Корзина (панель) -->
  <div class="overlay" id="cartOverlay">
    <div class="cart-panel">
      <div class="cart-header">
        <h2>🛒 Корзина</h2>
        <button class="cart-close" id="cartClose">✕</button>
      </div>
      <div class="cart-items" id="cartItems"></div>
      <div class="cart-summary">
        <div class="cart-total">
          <span>Итого</span>
          <span id="cartTotal">0 ₽</span>
        </div>
        <button class="btn-checkout" id="checkoutBtn">Оформить заказ →</button>
      </div>
    </div>
  </div>

  <!-- Модальное окно оформления / информации о заказе -->
  <div class="modal" id="orderModal">
    <div class="modal-content">
      <button class="modal-close" id="orderModalClose">✕</button>

      <!-- Форма заказа -->
      <div id="orderForm">
        <h2>Оформление заказа</h2>
        <form id="checkoutForm">
          <div class="form-group">
            <label for="name">Ваше имя *</label>
            <input type="text" id="name" required placeholder="Иван">
          </div>
          <div class="form-group">
            <label for="phone">Телефон *</label>
            <input type="tel" id="phone" required placeholder="+7 900 123-45-67">
          </div>
          <div class="form-group">
            <label for="address">Адрес доставки *</label>
            <input type="text" id="address" required placeholder="ул. Садовая, д. 5, кв. 12">
          </div>
          <div class="form-group">
            <label for="comment">Комментарий</label>
            <textarea id="comment" rows="2" placeholder="Желаемое время доставки, примечания..."></textarea>
          </div>
          <button type="submit" class="btn-submit">Подтвердить заказ</button>
        </form>
      </div>

      <!-- Информация о заказе (после отправки) -->
      <div class="order-info" id="orderInfo">
        <h2>✅ Заказ оформлен!</h2>
        <p style="font-size:1.1rem;">Спасибо, <strong id="infoName"></strong>! Ваш заказ принят.</p>
        <div class="order-details">
          <h3>📋 Детали заказа</h3>
          <p><strong>Номер заказа:</strong> <span id="infoOrderId"></span></p>
          <p><strong>Дата:</strong> <span id="infoDate"></span></p>
          <p><strong>Телефон:</strong> <span id="infoPhone"></span></p>
          <p><strong>Адрес:</strong> <span id="infoAddress"></span></p>
          <ul class="order-items-list" id="infoItems"></ul>
          <div class="order-total" id="infoTotal"></div>
        </div>
        <p style="color:var(--text-secondary); font-size:0.9rem;">Менеджер свяжется с вами в течение 30 минут для подтверждения.</p>
        <button class="btn-new-order" id="newOrderBtn">🌿 Сделать новый заказ</button>
      </div>
    </div>
  </div>

  <footer>
    © 2025 «Зелёный Росток» — рассада с любовью. Все растения выращены в Подмосковье.
  </footer>

  <script>
    (function() {
      // ---------- ДАННЫЕ ----------
      const PRODUCTS = [
        { id: 1, name: "Томат «Бычье сердце»", category: "Овощи", price: 420, desc: "Крупноплодный, мясистый, для теплиц и открытого грунта.", imgSeed: "tomato" },
        { id: 2, name: "Перец «Калифорнийское чудо»", category: "Овощи", price: 380, desc: "Толстостенный сладкий перец, урожайный.", imgSeed: "pepper" },
        { id: 3, name: "Огурец «Зозуля»", category: "Овощи", price: 310, desc: "Партенокарпический гибрид, без горечи.", imgSeed: "cucumber" },
        { id: 4, name: "Петуния «Многоцветковая»", category: "Цветы", price: 290, desc: "Яркая каскадная, для кашпо и клумб.", imgSeed: "petunia" },
        { id: 5, name: "Бархатцы «Кармен»", category: "Цветы", price: 180, desc: "Неприхотливые, отпугивают вредителей.", imgSeed: "tagetes" },
        { id: 6, name: "Лаванда узколистная", category: "Цветы", price: 550, desc: "Ароматная, для альпийских горок и бордюров.", imgSeed: "lavender" },
        { id: 7, name: "Базилик фиолетовый", category: "Пряные травы", price: 240, desc: "Пряный аромат, для салатов и чая.", imgSeed: "basil" },
        { id: 8, name: "Мята перечная", category: "Пряные травы", price: 220, desc: "Освежающая, быстро разрастается.", imgSeed: "mint" },
        { id: 9, name: "Розмарин «Ароматный»", category: "Пряные травы", price: 390, desc: "Вечнозелёный кустик, любит солнце.", imgSeed: "rosemary" },
        { id: 10, name: "Кабачок «Цуккини»", category: "Овощи", price: 270, desc: "Раннеспелый, компактный куст.", imgSeed: "zucchini" },
        { id: 11, name: "Сальвия «Красная»", category: "Цветы", price: 330, desc: "Яркие свечи, цветёт всё лето.", imgSeed: "salvia" },
        { id: 12, name: "Тимьян лимонный", category: "Пряные травы", price: 260, desc: "Цитрусовый аромат, для чая и мяса.", imgSeed: "thyme" }
      ];

      // ---------- СОСТОЯНИЕ ----------
      let cart = {}; // { productId: quantity }
      let currentOrder = null; // сохранённый заказ для отображения

      // DOM элементы
      const catalogEl = document.getElementById('catalog');
      const cartBadge = document.getElementById('cartBadge');
      const cartOverlay = document.getElementById('cartOverlay');
      const cartItemsEl = document.getElementById('cartItems');
      const cartTotalEl = document.getElementById('cartTotal');
      const checkoutBtn = document.getElementById('checkoutBtn');
      const orderModal = document.getElementById('orderModal');
      const orderFormDiv = document.getElementById('orderForm');
      const orderInfoDiv = document.getElementById('orderInfo');
      const checkoutForm = document.getElementById('checkoutForm');

      // ---------- LOCAL STORAGE ----------
      function loadCart() {
        try {
          const saved = localStorage.getItem('rassada_cart');
          if (saved) cart = JSON.parse(saved);
        } catch (e) { cart = {}; }
      }
      function saveCart() {
        try { localStorage.setItem('rassada_cart', JSON.stringify(cart)); } catch (e) {}
      }

      // ---------- УТИЛИТЫ ----------
      function getImageUrl(seed) {
        // Стабильные картинки через picsum с seed
        return `https://picsum.photos/seed/${seed}/300/200`;
      }

      function formatPrice(val) {
        return val.toLocaleString('ru-RU') + ' ₽';
      }

      function getTotalItems() {
        return Object.values(cart).reduce((sum, q) => sum + q, 0);
      }

      function getTotalPrice() {
        return Object.entries(cart).reduce((sum, [id, qty]) => {
          const p = PRODUCTS.find(pr => pr.id === Number(id));
          return sum + (p ? p.price * qty : 0);
        }, 0);
      }

      // ---------- РЕНДЕР КАТАЛОГА С ФИЛЬТРАМИ ----------
      function getFilteredProducts() {
        const search = document.getElementById('searchInput').value.trim().toLowerCase();
        const checkedCats = [...document.querySelectorAll('#categoryFilters input[type=checkbox]:checked')]
          .map(cb => cb.value);
        const maxPrice = Number(document.getElementById('priceSlider').value);

        return PRODUCTS.filter(p => {
          const matchSearch = p.name.toLowerCase().includes(search) || p.desc.toLowerCase().includes(search);
          const matchCat = checkedCats.length === 0 || checkedCats.includes(p.category);
          const matchPrice = p.price <= maxPrice;
          return matchSearch && matchCat && matchPrice;
        });
      }

      function renderCatalog() {
        const filtered = getFilteredProducts();
        if (filtered.length === 0) {
          catalogEl.innerHTML = `<div class="empty-catalog">😔 Ничего не найдено. Попробуйте изменить фильтры.</div>`;
          return;
        }
        catalogEl.innerHTML = filtered.map(p => `
          <div class="card" data-id="${p.id}">
            <img class="card-img" src="${getImageUrl(p.imgSeed)}" alt="${p.name}" loading="lazy">
            <div class="card-body">
              <span class="card-category">${p.category}</span>
              <h3 class="card-title">${p.name}</h3>
              <p class="card-desc">${p.desc}</p>
              <div class="card-footer">
                <span class="price">${formatPrice(p.price)} <span class="currency">/ шт.</span></span>
                <button class="btn-add" data-action="add" data-id="${p.id}">➕ В корзину</button>
              </div>
            </div>
          </div>
        `).join('');
      }

      // ---------- КОРЗИНА (рендер панели) ----------
      function renderCartPanel() {
        const entries = Object.entries(cart);
        if (entries.length === 0) {
          cartItemsEl.innerHTML = `<div style="padding:2rem; text-align:center; color:var(--text-secondary);">🛒 Корзина пуста. Добавьте рассаду!</div>`;
          cartTotalEl.textContent = '0 ₽';
          checkoutBtn.disabled = true;
          return;
        }

        checkoutBtn.disabled = false;
        let html = '';
        entries.forEach(([id, qty]) => {
          const p = PRODUCTS.find(pr => pr.id === Number(id));
          if (!p) return;
          const subtotal = p.price * qty;
          html += `
            <div class="cart-item" data-id="${id}">
              <img src="${getImageUrl(p.imgSeed)}" alt="${p.name}">
              <div class="cart-item-info">
                <div class="cart-item-name">${p.name}</div>
                <div class="cart-item-price">${formatPrice(p.price)} шт.</div>
                <div class="qty-controls">
                  <button class="qty-btn" data-action="decrease" data-id="${id}" aria-label="Уменьшить">−</button>
                  <span class="qty-value">${qty}</span>
                  <button class="qty-btn" data-action="increase" data-id="${id}" aria-label="Увеличить">+</button>
                </div>
                <button class="btn-remove" data-action="remove" data-id="${id}">Удалить</button>
              </div>
              <div style="font-weight:700; color:var(--primary-dark);">${formatPrice(subtotal)}</div>
            </div>
          `;
        });
        cartItemsEl.innerHTML = html;
        cartTotalEl.textContent = formatPrice(getTotalPrice());
      }

      function updateCartBadge() {
        const count = getTotalItems();
        cartBadge.textContent = count > 99 ? '99+' : count;
        if (count === 0) cartBadge.textContent = '0';
      }

      // ---------- ДЕЙСТВИЯ С КОРЗИНОЙ ----------
      function addToCart(id) {
        const p = PRODUCTS.find(pr => pr.id === id);
        if (!p) return;
        cart[id] = (cart[id] || 0) + 1;
        saveCart();
        updateCartBadge();
        renderCartPanel();
      }

      function removeFromCart(id) {
        delete cart[id];
        saveCart();
        updateCartBadge();
        renderCartPanel();
      }

      function changeQty(id, delta) {
        if (!cart[id]) return;
        cart[id] += delta;
        if (cart[id] <= 0) {
          delete cart[id];
        }
        saveCart();
        updateCartBadge();
        renderCartPanel();
      }

      // ---------- ОТКРЫТИЕ / ЗАКРЫТИЕ ----------
      function openCart() {
        renderCartPanel();
        cartOverlay.classList.add('active');
      }

      function closeCart() {
        cartOverlay.classList.remove('active');
      }

      function closeAllModals() {
        closeCart();
        closeOrderModal();
      }

      function openOrderModal() {
        // Показываем форму (если нет сохранённого заказа) или информацию
        if (currentOrder) {
          showOrderInfo(currentOrder);
        } else {
          orderFormDiv.style.display = 'block';
          orderInfoDiv.classList.remove('active');
        }
        orderModal.classList.add('active');
      }

      function closeOrderModal() {
        orderModal.classList.remove('active');
      }

      function resetOrderForm() {
        checkoutForm.reset();
        orderFormDiv.style.display = 'block';
        orderInfoDiv.classList.remove('active');
        currentOrder = null;
      }

      // ---------- ОТОБРАЖЕНИЕ ИНФОРМАЦИИ О ЗАКАЗЕ ----------
      function showOrderInfo(order) {
        orderFormDiv.style.display = 'none';
        orderInfoDiv.classList.add('active');

        document.getElementById('infoName').textContent = order.name;
        document.getElementById('infoOrderId').textContent = order.id;
        document.getElementById('infoDate').textContent = order.date;
        document.getElementById('infoPhone').textContent = order.phone;
        document.getElementById('infoAddress').textContent = order.address;

        const itemsList = document.getElementById('infoItems');
        itemsList.innerHTML = order.items.map(item => `
          <li>
            <span>${item.name} × ${item.qty}</span>
            <span>${formatPrice(item.price * item.qty)}</span>
          </li>
        `).join('');
        document.getElementById('infoTotal').textContent = `Итого: ${formatPrice(order.total)}`;
      }

      function generateOrderId() {
        return 'ЗР-' + Date.now().toString().slice(-6) + '-' + Math.floor(Math.random() * 1000).toString().padStart(3, '0');
      }

      function formatDateRU() {
        return new Date().toLocaleString('ru-RU', {
          day: '2-digit', month: 'long', year: 'numeric',
          hour: '2-digit', minute: '2-digit'
        });
      }

      // ---------- ОБРАБОТКА ФОРМЫ ЗАКАЗА ----------
      checkoutForm.addEventListener('submit', function(e) {
        e.preventDefault();
        const name = document.getElementById('name').value.trim();
        const phone = document.getElementById('phone').value.trim();
        const address = document.getElementById('address').value.trim();
        const comment = document.getElementById('comment').value.trim();

        if (!name || !phone || !address) {
          alert('Пожалуйста, заполните обязательные поля: имя, телефон и адрес.');
          return;
        }

        // Собираем состав заказа из корзины
        const items = Object.entries(cart).map(([id, qty]) => {
          const p = PRODUCTS.find(pr => pr.id === Number(id));
          return p ? { name: p.name, price: p.price, qty } : null;
        }).filter(Boolean);

        if (items.length === 0) {
          alert('Корзина пуста. Добавьте товары перед оформлением.');
          closeOrderModal();
          return;
        }

        const order = {
          id: generateOrderId(),
          date: formatDateRU(),
          name,
          phone,
          address,
          comment,
          items,
          total: getTotalPrice()
        };

        currentOrder = order;
        // Очищаем корзину после успешного заказа
        cart = {};
        saveCart();
        updateCartBadge();
        renderCartPanel();

        showOrderInfo(order);
        // Закрываем панель корзины, если открыта
        closeCart();
      });

      // ---------- СОБЫТИЯ (делегирование) ----------
      // Каталог: добавить в корзину
      catalogEl.addEventListener('click', function(e) {
        const btn = e.target.closest('[data-action="add"]');
        if (btn) {
          const id = Number(btn.dataset.id);
          addToCart(id);
          // Небольшая анимация: можно просто обновить бейдж
        }
      });

      // Панель корзины: +/- / удалить
      cartItemsEl.addEventListener('click', function(e) {
        const actionBtn = e.target.closest('[data-action]');
        if (!actionBtn) return;
        const id = Number(actionBtn.dataset.id);
        const action = actionBtn.dataset.action;

        if (action === 'increase') changeQty(id, 1);
        else if (action === 'decrease') changeQty(id, -1);
        else if (action === 'remove') removeFromCart(id);
      });

      // Открытие/закрытие корзины
      document.getElementById('cartButton').addEventListener('click', function() {
        if (cartOverlay.classList.contains('active')) closeCart();
        else openCart();
      });

      document.getElementById('cartClose').addEventListener('click', closeCart);
      cartOverlay.addEventListener('click', function(e) {
        if (e.target === cartOverlay) closeCart();
      });

      // Модальное окно заказа
      document.getElementById('checkoutBtn').addEventListener('click', function() {
        if (getTotalItems() === 0) {
          alert('Корзина пуста.');
          return;
        }
        openOrderModal();
      });

      document.getElementById('orderModalClose').addEventListener('click', closeOrderModal);
      orderModal.addEventListener('click', function(e) {
        if (e.target === orderModal) closeOrderModal();
      });

      // Кнопка "Сделать новый заказ" — сбрасывает всё
      document.getElementById('newOrderBtn').addEventListener('click', function() {
        resetOrderForm();
        closeOrderModal();
        // Корзина уже пуста после заказа, но на всякий случай
        cart = {};
        saveCart();
        updateCartBadge();
        renderCartPanel();
      });

      // ---------- ФИЛЬТРЫ (события) ----------
      document.getElementById('searchInput').addEventListener('input', renderCatalog);
      document.getElementById('priceSlider').addEventListener('input', function() {
        document.getElementById('priceDisplay').textContent = '≤ ' + formatPrice(Number(this.value));
        renderCatalog();
      });
      document.querySelectorAll('#categoryFilters input[type=checkbox]').forEach(cb => {
        cb.addEventListener('change', renderCatalog);
      });

      // Клавиша Esc
      document.addEventListener('keydown', function(e) {
        if (e.key === 'Escape') {
          closeCart();
          closeOrderModal();
        }
      });

      // ---------- ИНИЦИАЛИЗАЦИЯ ----------
      loadCart();
      updateCartBadge();
      renderCatalog();
      // Первичный рендер корзины (скрыт)
      renderCartPanel();

      // Небольшой хелпер: если корзина пуста, кнопка checkout неактивна (уже в renderCartPanel)
      console.log('🌱 Магазин «Зелёный Росток» готов. Корзина в localStorage.');
    })();
  </script>
</body>
</html>
