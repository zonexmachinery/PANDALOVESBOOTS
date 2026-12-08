<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Exclusive Video Store</title>
  <style>
    :root {
      --bg: #f3f4f6;
      --header-bg: #111827;
      --primary: #2b547e;
      --primary-hover: #1e3c5a;
      --accent: #e11d48;
      --card-bg: #ffffff;
      --text-main: #1f2937;
      --text-muted: #6b7280;
      --border: #e5e7eb;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text-main);
      line-height: 1.5;
    }

    /* 18+ Age Gate Modal */
    .age-gate {
      position: fixed;
      inset: 0;
      background: rgba(17, 24, 39, 0.96);
      z-index: 9999;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .age-gate.hidden { display: none; }
    .age-box {
      background: #1f2937;
      color: #fff;
      max-width: 440px;
      width: 100%;
      padding: 32px;
      border-radius: 10px;
      text-align: center;
      border: 1px solid #374151;
    }
    .age-box h2 { font-size: 24px; margin-bottom: 12px; color: #f9fafb; }
    .age-box p { font-size: 14px; color: #d1d5db; margin-bottom: 24px; }
    .age-actions { display: flex; gap: 12px; justify-content: center; }
    .btn-enter {
      background: var(--accent);
      color: #fff;
      border: none;
      padding: 12px 24px;
      border-radius: 6px;
      font-weight: 600;
      cursor: pointer;
      flex: 1;
    }
    .btn-leave {
      background: #374151;
      color: #d1d5db;
      border: none;
      padding: 12px 24px;
      border-radius: 6px;
      cursor: pointer;
    }

    /* Top Header */
    header {
      background: var(--header-bg);
      color: #fff;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
    }
    .nav-container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    .logo {
      font-size: 22px;
      font-weight: 800;
      letter-spacing: 1px;
      color: #fff;
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .logo span { color: var(--accent); }
    .search-bar {
      flex: 1;
      max-width: 420px;
      display: flex;
    }
    .search-bar input {
      width: 100%;
      padding: 8px 14px;
      border-radius: 6px;
      border: 1px solid #374151;
      background: #1f2937;
      color: #fff;
      font-size: 14px;
      outline: none;
    }
    .nav-icons {
      display: flex;
      align-items: center;
      gap: 16px;
    }
    .cart-btn {
      position: relative;
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 8px 16px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .cart-badge {
      background: var(--accent);
      color: #fff;
      font-size: 12px;
      padding: 1px 6px;
      border-radius: 999px;
    }

    /* Filter & Stats Bar */
    .toolbar {
      max-width: 1280px;
      margin: 20px auto 12px;
      padding: 0 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    .categories { display: flex; flex-wrap: wrap; gap: 8px; }
    .cat-btn {
      background: #fff;
      border: 1px solid var(--border);
      padding: 6px 14px;
      border-radius: 6px;
      font-size: 13px;
      cursor: pointer;
      color: var(--text-main);
    }
    .cat-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .stats { font-size: 13px; color: var(--text-muted); }

    /* Product Grid */
    .grid {
      max-width: 1280px;
      margin: 0 auto 60px;
      padding: 0 20px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 20px;
    }
    .card {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 1px 3px rgba(0,0,0,0.06);
      transition: transform 0.15s ease;
    }
    .card:hover { transform: translateY(-2px); }
    .thumb-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      background: #000;
      overflow: hidden;
      cursor: pointer;
    }
    .thumb-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: filter 0.2s ease;
    }
    .thumb-wrap img.blurred { filter: blur(8px) brightness(0.85); }
    .duration-tag {
      position: absolute;
      bottom: 8px;
      right: 8px;
      background: rgba(0,0,0,0.78);
      color: #fff;
      font-size: 11px;
      padding: 2px 6px;
      border-radius: 4px;
    }
    .blur-toggle {
      position: absolute;
      top: 8px;
      left: 8px;
      background: rgba(0,0,0,0.65);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.25);
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 4px;
      cursor: pointer;
    }
    .card-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      flex: 1;
      text-align: center;
    }
    .card-title {
      font-size: 15px;
      font-weight: 700;
      color: #111827;
      margin-bottom: 4px;
      text-transform: uppercase;
    }
    .card-cat {
      font-size: 12px;
      color: var(--primary);
      margin-bottom: 12px;
    }
    .card-footer {
      margin-top: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding-top: 10px;
      border-top: 1px solid var(--border);
    }
    .btn-detail, .btn-add {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 8px 10px;
      border-radius: 5px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      flex: 1;
    }
    .btn-detail:hover, .btn-add:hover { background: var(--primary-hover); }
    .price-box {
      min-width: 72px;
      text-align: center;
    }
    .price-val {
      font-size: 16px;
      font-weight: 800;
      color: #111827;
      display: block;
    }
    .discount-badge {
      font-size: 11px;
      color: var(--accent);
      font-weight: 600;
    }

    /* Detail Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.7);
      z-index: 500;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal-card {
      background: #fff;
      max-width: 640px;
      width: 100%;
      border-radius: 10px;
      overflow: hidden;
      max-height: 90vh;
      display: flex;
      flex-direction: column;
    }
    .modal-header {
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .close-btn {
      background: none;
      border: none;
      font-size: 22px;
      cursor: pointer;
      color: var(--text-muted);
    }
    .modal-content { padding: 18px; overflow-y: auto; }
    .modal-img {
      width: 100%;
      aspect-ratio: 16/9;
      object-fit: cover;
      border-radius: 6px;
      margin-bottom: 14px;
    }
    .meta-tags {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 12px;
      font-size: 12px;
    }
    .meta-tags span {
      background: #f3f4f6;
      padding: 4px 10px;
      border-radius: 4px;
    }

    /* Cart Drawer */
    .drawer-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.5);
      z-index: 600;
      display: none;
      justify-content: flex-end;
    }
    .drawer-backdrop.open { display: flex; }
    .drawer {
      background: #fff;
      width: 100%;
      max-width: 400px;
      height: 100%;
      display: flex;
      flex-direction: column;
    }
    .drawer-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 700;
    }
    .cart-items {
      flex: 1;
      overflow-y: auto;
      padding: 16px 20px;
    }
    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
      gap: 10px;
    }
    .cart-item-info { flex: 1; }
    .cart-item-title { font-size: 13px; font-weight: 600; }
    .cart-item-price { font-size: 13px; color: var(--primary); font-weight: 700; }
    .remove-btn {
      background: #fee2e2;
      color: #b91c1c;
      border: none;
      padding: 4px 8px;
      border-radius: 4px;
      font-size: 12px;
      cursor: pointer;
    }
    .drawer-footer {
      padding: 16px 20px;
      border-top: 1px solid var(--border);
      background: #f9fafb;
    }
    .total-row {
      display: flex;
      justify-content: space-between;
      font-size: 16px;
      font-weight: 800;
      margin-bottom: 14px;
    }
    .checkout-btn {
      width: 100%;
      padding: 12px;
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 6px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      margin-bottom: 8px;
    }
    .crypto-box {
      background: #fff;
      border: 1px dashed #9ca3af;
      padding: 10px;
      border-radius: 6px;
      font-size: 12px;
      margin-top: 10px;
      display: none;
    }
    .crypto-box.show { display: block; }
    .wallet-addr {
      word-break: break-all;
      background: #f3f4f6;
      padding: 6px;
      border-radius: 4px;
      font-family: monospace;
      margin: 6px 0;
    }
  </style>
</head>
<body>

  <!-- 18+ Age Verification Gate -->
  <div class="age-gate" id="ageGate">
    <div class="age-box">
      <h2>18+ Adult Content Warning</h2>
      <p>This website contains mature visual content intended strictly for adults aged 18 years or older. By entering, you confirm that you meet the legal age requirement in your jurisdiction.</p>
      <div class="age-actions">
        <button class="btn-enter" onclick="enterSite()">I am 18 or older — Enter</button>
        <button class="btn-leave" onclick="window.location.href='https://www.google.com'">Exit</button>
      </div>
    </div>
  </div>

  <!-- Top Navigation -->
  <header>
    <div class="nav-container">
      <a href="#" class="logo">DARK<span>SHOP</span></a>
      <div class="search-bar">
        <input type="text" id="searchInput" placeholder="Search videos by title or keyword..." oninput="renderProducts()" />
      </div>
      <div class="nav-icons">
        <button class="cart-btn" onclick="toggleCart(true)">
          Cart <span class="cart-badge" id="cartCount">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Category Filter & Item Count -->
  <div class="toolbar">
    <div class="categories" id="categoryBar"></div>
    <div class="stats" id="itemStats">Showing 0 items</div>
  </div>

  <!-- Product Grid -->
  <main class="grid" id="productGrid"></main>

  <!-- Product Detail Modal -->
  <div class="modal-backdrop" id="detailModal" onclick="closeDetailOnBackdrop(event)">
    <div class="modal-card">
      <div class="modal-header">
        <strong id="modalTitle">Video Details</strong>
        <button class="close-btn" onclick="closeDetail()">&times;</button>
      </div>
      <div class="modal-content">
        <img id="modalImg" class="modal-img" src="" alt="Preview" />
        <div class="meta-tags" id="modalMeta"></div>
        <p id="modalDesc" style="font-size: 14px; color: #374151; margin-bottom: 18px;"></p>
        <div style="display: flex; gap: 10px;">
          <button class="btn-add" id="modalAddBtn" style="padding: 12px; font-size: 14px;">Add to Cart</button>
          <a id="modalDirectLink" href="#" target="_blank" rel="noopener" style="flex:1; text-align:center; background:#e11d48; color:#fff; text-decoration:none; padding:12px; border-radius:5px; font-weight:700; font-size:14px;">Instant Buy (External)</a>
        </div>
      </div>
    </div>
  </div>

  <!-- Shopping Cart Drawer -->
  <div class="drawer-backdrop" id="cartDrawer" onclick="closeCartOnBackdrop(event)">
    <div class="drawer">
      <div class="drawer-header">
        <span>Your Cart</span>
        <button class="close-btn" onclick="toggleCart(false)">&times;</button>
      </div>
      <div class="cart-items" id="cartItemsContainer"></div>
      <div class="drawer-footer">
        <div class="total-row">
          <span>Total:</span>
          <span id="cartTotal">$0.00</span>
        </div>
        <button class="checkout-btn" onclick="showCryptoCheckout()">Pay via USDT (TRC20) / Crypto</button>
        <button class="btn-detail" style="width:100%; padding:10px;" onclick="copyOrderSummary()">Copy Order List for Telegram / Email</button>

        <!-- Crypto Payment Box -->
        <div class="crypto-box" id="cryptoBox">
          <strong>Send exact USDT (TRC20) amount to:</strong>
          <div class="wallet-addr" id="usdtAddress">YOUR_TRC20_WALLET_ADDRESS_HERE</div>
          <p style="color:#4b5563;">After payment, click "Copy Order List" above and send the order + TXID to <strong>@YourTelegramHandle</strong> for instant download link delivery.</p>
        </div>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. 商品数据库（在这里增删改你的视频条目）
    // ==========================================
    const PRODUCTS = [
      {
        id: "VID-101",
        title: "REVENGE OF THE BOSS 2",
        category: "Action & Drama",
        price: 14.40,
        discount: "Sale",
        duration: "38:20",
        resolution: "1080p MP4",
        size: "1.2 GB",
        cover: "https://images.unsplash.com/photo-1536440136628-849c177e76a1?auto=format&fit=crop&w=800&q=80",
        desc: "Full HD uncut edition. Instant digital download link sent immediately upon payment confirmation.",
        buyUrl: "https://manyvids.com" // 替换为你的外部平台/加密支付单链接
      },
      {
        id: "VID-102",
        title: "MIDNIGHT STUDIO SESSION",
        category: "Exclusive Clips",
        price: 17.99,
        discount: "Hot",
        duration: "25:15",
        resolution: "4K 60fps",
        size: "2.4 GB",
        cover: "https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=800&q=80",
        desc: "Behind-the-scenes private studio shoot with multiple camera angles and high-bitrate audio.",
        buyUrl: "https://fansly.com"
      },
      {
        id: "VID-103",
        title: "FIVE STORIES COLLECTION",
        category: "Bundle Pack",
        price: 31.50,
        discount: "-30%",
        duration: "45:00",
        resolution: "1080p MP4",
        size: "1.8 GB",
        cover: "https://images.unsplash.com/photo-1485846234645-a62644f84728?auto=format&fit=crop&w=800&q=80",
        desc: "Complete 5-part anthology bundle in one downloadable archive.",
        buyUrl: "https://manyvids.com"
      },
      {
        id: "VID-104",
        title: "VELVET ROOM VOL. 4",
        category: "Exclusive Clips",
        price: 13.50,
        discount: "Sale",
        duration: "19:40",
        resolution: "1080p MP4",
        size: "850 MB",
        cover: "https://images.unsplash.com/photo-1509198397868-475647b2a1e5?auto=format&fit=crop&w=800&q=80",
        desc: "Solo showcase in high definition. No watermarks on the purchased download file.",
        buyUrl: "https://fansly.com"
      }
    ];

    // 状态变量
    let activeCategory = "All";
    let cart = JSON.parse(localStorage.getItem("video_store_cart") || "[]");

    // 18+ 验证逻辑
    if (localStorage.getItem("age_verified") === "true") {
      document.getElementById("ageGate").classList.add("hidden");
    }
    function enterSite() {
      localStorage.setItem("age_verified", "true");
      document.getElementById("ageGate").classList.add("hidden");
    }

    // 渲染分类按钮
    function renderCategories() {
      const cats = ["All", ...new Set(PRODUCTS.map(p => p.category))];
      const bar = document.getElementById("categoryBar");
      bar.innerHTML = cats.map(c => `
        <button class="cat-btn ${c === activeCategory ? 'active' : ''}" onclick="setCategory('${c}')">${c}</button>
      `).join("");
    }

    function setCategory(cat) {
      activeCategory = cat;
      renderCategories();
      renderProducts();
    }

    // 渲染商品网格
    function renderProducts() {
      const kw = document.getElementById("searchInput").value.trim().toLowerCase();
      const filtered = PRODUCTS.filter(p => {
        const matchCat = activeCategory === "All" || p.category === activeCategory;
        const matchKw = p.title.toLowerCase().includes(kw) || p.category.toLowerCase().includes(kw);
        return matchCat && matchKw;
      });

      document.getElementById("itemStats").textContent = `Showing ${filtered.length} items`;
      const grid = document.getElementById("productGrid");

      grid.innerHTML = filtered.map(p => `
        <div class="card">
          <div class="thumb-wrap" onclick="openDetail('${p.id}')">
            <img src="${p.cover}" alt="${p.title}" id="img-${p.id}" loading="lazy" />
            <button class="blur-toggle" onclick="toggleBlur(event, '${p.id}')">Blur / Unblur</button>
            <span class="duration-tag">${p.duration}</span>
          </div>
          <div class="card-body">
            <div class="card-title">${p.title}</div>
            <div class="card-cat">${p.category}</div>
            <div class="card-footer">
              <button class="btn-detail" onclick="openDetail('${p.id}')">Details</button>
              <div class="price-box">
                <span class="price-val">$${p.price.toFixed(2)}</span>
                <span class="discount-badge">${p.discount || ""}</span>
              </div>
              <button class="btn-add" onclick="addToCart('${p.id}')">Add to Cart</button>
            </div>
          </div>
        </div>
      `).join("");
    }

    // 封面模糊切换（方便用户公开浏览时防社死）
    function toggleBlur(e, id) {
      e.stopPropagation();
      const img = document.getElementById(`img-${id}`);
      img.classList.toggle("blurred");
    }

    // 详情弹窗
    function openDetail(id) {
      const p = PRODUCTS.find(item => item.id === id);
      if (!p) return;
      document.getElementById("modalTitle").textContent = p.title;
      document.getElementById("modalImg").src = p.cover;
      document.getElementById("modalMeta").innerHTML = `
        <span>ID: ${p.id}</span>
        <span>Duration: ${p.duration}</span>
        <span>Quality: ${p.resolution}</span>
        <span>Size: ${p.size}</span>
      `;
      document.getElementById("modalDesc").textContent = p.desc;
      document.getElementById("modalAddBtn").onclick = () => { addToCart(p.id); closeDetail(); toggleCart(true); };
      document.getElementById("modalDirectLink").href = p.buyUrl;
      document.getElementById("detailModal").classList.add("open");
    }

    function closeDetail() {
      document.getElementById("detailModal").classList.remove("open");
    }
    function closeDetailOnBackdrop(e) {
      if (e.target.id === "detailModal") closeDetail();
    }

    // 购物车逻辑
    function saveCart() {
      localStorage.setItem("video_store_cart", JSON.stringify(cart));
      updateCartUI();
    }

    function addToCart(id) {
      if (!cart.includes(id)) {
        cart.push(id);
        saveCart();
      }
      toggleCart(true);
    }

    function removeFromCart(id) {
      cart = cart.filter(item => item !== id);
      saveCart();
    }

    function updateCartUI() {
      document.getElementById("cartCount").textContent = cart.length;
      const container = document.getElementById("cartItemsContainer");
      let total = 0;

      if (cart.length === 0) {
        container.innerHTML = `<p style="color:#6b7280; text-align:center; margin-top:40px;">Your cart is empty.</p>`;
        document.getElementById("cartTotal").textContent = "$0.00";
        return;
      }

      container.innerHTML = cart.map(id => {
        const p = PRODUCTS.find(item => item.id === id);
        if (!p) return "";
        total += p.price;
        return `
          <div class="cart-item">
            <div class="cart-item-info">
              <div class="cart-item-title">${p.title}</div>
              <div class="cart-item-price">$${p.price.toFixed(2)}</div>
            </div>
            <button class="remove-btn" onclick="removeFromCart('${p.id}')">Remove</button>
          </div>
        `;
      }).join("");

      document.getElementById("cartTotal").textContent = `$${total.toFixed(2)}`;
    }

    function toggleCart(show) {
      const drawer = document.getElementById("cartDrawer");
      if (show) drawer.classList.add("open");
      else drawer.classList.remove("open");
    }
    function closeCartOnBackdrop(e) {
      if (e.target.id === "cartDrawer") toggleCart(false);
    }

    function showCryptoCheckout() {
      if (cart.length === 0) return alert("Please add at least one video first.");
      document.getElementById("cryptoBox").classList.add("show");
    }

    function copyOrderSummary() {
      if (cart.length === 0) return alert("Cart is empty.");
      let total = 0;
      const lines = cart.map(id => {
        const p = PRODUCTS.find(item => item.id === id);
        total += p.price;
        return `- [${p.id}] ${p.title} ($${p.price.toFixed(2)})`;
      });
      const text = `New Video Order:\n${lines.join("\n")}\nTotal: $${total.toFixed(2)} USDT\nTXID: `;
      navigator.clipboard.writeText(text).then(() => {
        alert("Order summary copied! Paste it to Telegram/Email along with your payment screenshot/TXID.");
      });
    }

    // 初始化页面
    renderCategories();
    renderProducts();
    updateCartUI();
  </script>
</body>
</html>
