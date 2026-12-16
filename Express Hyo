<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tienda Express Hyo - Todo por menos de S/ 50</title>
  <style>
    :root {
      --primary: #ff4757;
      --dark: #2f3542;
      --light: #f1f2f6;
      --whatsapp: #25D366;
    }
    * {
      box-sizing: border-box;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      margin: 0;
      background-color: var(--light);
      color: var(--dark);
    }
    header {
      background: #fff;
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.05);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .logo {
      font-weight: bold;
      font-size: 1.5rem;
      color: var(--primary);
    }
    .cart-btn {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 10px 18px;
      border-radius: 20px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.95rem;
      transition: transform 0.15s ease, background 0.2s;
    }
    .cart-btn:hover {
      background: #ff2e42;
      transform: scale(1.03);
    }
    .hero {
      text-align: center;
      padding: 3rem 1rem;
      background: linear-gradient(135deg, #ff6b81, #ff4757);
      color: white;
    }
    .hero h1 { margin: 0 0 10px; }
    .hero p { margin: 0; opacity: 0.9; }
    
    .catalogo {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 40px 5%;
      max-width: 1200px;
      margin: auto;
    }
    .producto {
      background: white;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
      text-align: center;
      padding-bottom: 20px;
      transition: transform 0.2s;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .producto:hover {
      transform: translateY(-5px);
    }
    .producto img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      background: #ccc;
    }
    .producto h3 {
      margin: 15px 15px 5px;
      font-size: 1.1rem;
    }
    .precio {
      font-size: 1.2rem;
      font-weight: bold;
      color: var(--primary);
      margin-bottom: 15px;
    }
    .btn-comprar {
      background: var(--dark);
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 5px;
      cursor: pointer;
      font-weight: 600;
      margin: 0 20px;
      transition: background 0.2s, transform 0.1s;
    }
    .btn-comprar:hover {
      background: #1e222b;
    }
    .btn-comprar:active {
      transform: scale(0.97);
    }
    footer {
      text-align: center;
      padding: 25px 20px;
      background: white;
      margin-top: 40px;
      font-size: 0.9rem;
      color: #747d8c;
      border-top: 1px solid #eaeaea;
    }
    .contacto-footer {
      font-weight: 600;
      color: var(--dark);
      margin-bottom: 8px;
      font-size: 1rem;
    }

    /* Estilos del Modal / Panel Lateral del Carrito */
    .cart-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      display: none;
      justify-content: flex-end;
      z-index: 1000;
    }
    .cart-overlay.open {
      display: flex;
    }
    .cart-drawer {
      background: #fff;
      width: 100%;
      max-width: 400px;
      height: 100%;
      display: flex;
      flex-direction: column;
      box-shadow: -4px 0 15px rgba(0,0,0,0.15);
      animation: slideIn 0.25s ease-out;
    }
    @keyframes slideIn {
      from { transform: translateX(100%); }
      to { transform: translateX(0); }
    }
    .cart-header {
      padding: 20px;
      border-bottom: 1px solid #eee;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .cart-header h2 {
      margin: 0;
      font-size: 1.25rem;
      color: var(--dark);
    }
    .close-cart {
      background: none;
      border: none;
      font-size: 1.5rem;
      cursor: pointer;
      color: #747d8c;
      padding: 4px 10px;
    }
    .cart-items {
      flex: 1;
      overflow-y: auto;
      padding: 20px;
    }
    .empty-cart {
      text-align: center;
      color: #747d8c;
      margin-top: 40px;
    }
    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 0;
      border-bottom: 1px solid #f1f2f6;
      gap: 10px;
    }
    .cart-item-info {
      flex: 1;
    }
    .cart-item-title {
      font-weight: 600;
      margin: 0 0 4px;
      font-size: 0.95rem;
    }
    .cart-item-price {
      color: var(--primary);
      font-weight: 600;
      font-size: 0.9rem;
    }
    .cart-item-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .qty-btn {
      background: var(--light);
      border: none;
      width: 28px;
      height: 28px;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
      color: var(--dark);
    }
    .remove-btn {
      background: none;
      border: none;
      color: #ff4757;
      cursor: pointer;
      font-size: 1.1rem;
      padding: 4px;
      margin-left: 4px;
    }
    .cart-footer {
      padding: 20px;
      border-top: 1px solid #eee;
      background: #fafafa;
    }
    .cart-total {
      display: flex;
      justify-content: space-between;
      font-size: 1.2rem;
      font-weight: bold;
      margin-bottom: 15px;
    }
    .btn-whatsapp {
      width: 100%;
      background: var(--whatsapp);
      color: white;
      border: none;
      padding: 14px;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: bold;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      text-decoration: none;
      transition: background 0.2s;
    }
    .btn-whatsapp:hover {
      background: #1ebe5d;
    }
    .btn-whatsapp.disabled {
      background: #ccc;
      pointer-events: none;
    }

    /* Notificación flotante (Toast) */
    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(100px);
      background: var(--dark);
      color: white;
      padding: 12px 24px;
      border-radius: 30px;
      font-size: 0.9rem;
      font-weight: 500;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      transition: transform 0.3s ease;
      z-index: 2000;
    }
    .toast.show {
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">TiendaExpress</div>
    <button class="cart-btn" id="open-cart-btn">Carrito (0)</button>
  </header>

  <section class="hero">
    <h1>Calidad al Mejor Precio</h1>
    <p>Todos nuestros productos seleccionados por menos de S/ 50</p>
  </section>

  <main class="catalogo">
    <!-- Producto 1 -->
    <article class="producto">
      <div>
        <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500" alt="Reloj Minimalista" onerror="this.src='https://placehold.co/500x300/f1f2f6/2f3542?text=Reloj+Minimalista'">
        <h3>Reloj Minimalista</h3>
        <p class="precio">S/ 38.00</p>
      </div>
      <button class="btn-comprar" onclick="agregarAlCarrito('Reloj Minimalista', 38.00)">Agregar al carrito</button>
    </article>

    <!-- Producto 2 -->
    <article class="producto">
      <div>
        <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500" alt="Auriculares Inalámbricos" onerror="this.src='https://placehold.co/500x300/f1f2f6/2f3542?text=Auriculares+Basicos'">
        <h3>Auriculares Básicos</h3>
        <p class="precio">S/ 32.50</p>
      </div>
      <button class="btn-comprar" onclick="agregarAlCarrito('Auriculares Básicos', 32.50)">Agregar al carrito</button>
    </article>

    <!-- Producto 3 -->
    <article class="producto">
      <div>
        <img src="https://images.unsplash.com/photo-1583394838336-acd977736f90?w=500" alt="Funda de Silicona" onerror="this.src='https://placehold.co/500x300/f1f2f6/2f3542?text=Funda+Protectora'">
        <h3>Funda Protectora</h3>
        <p class="precio">S/ 18.00</p>
      </div>
      <button class="btn-comprar" onclick="agregarAlCarrito('Funda Protectora', 18.00)">Agregar al carrito</button>
    </article>

    <!-- Producto 4 -->
    <article class="producto">
      <div>
        <img src="https://images.unsplash.com/photo-1546868871-7041f2a55e12?w=500" alt="Lámpara LED USB" onerror="this.src='https://placehold.co/500x300/f1f2f6/2f3542?text=Lampara+LED+USB'">
        <h3>Lámpara LED USB</h3>
        <p class="precio">S/ 27.50</p>
      </div>
      <button class="btn-comprar" onclick="agregarAlCarrito('Lámpara LED USB', 27.50)">Agregar al carrito</button>
    </article>
  </main>

  <footer>
    <p class="contacto-footer">Contacto 📞: +51 949216211</p>
    <p>&copy; 2026 TiendaExpress. Todos los derechos reservados.</p>
  </footer>

  <!-- Panel lateral del carrito -->
  <div class="cart-overlay" id="cart-overlay">
    <div class="cart-drawer">
      <div class="cart-header">
        <h2>Tu Carrito 🍓</h2>
        <button class="close-cart" id="close-cart-btn" aria-label="Cerrar carrito">&times;</button>
      </div>
      <div class="cart-items" id="cart-items-container">
        <p class="empty-cart">Tu carrito está vacío.<br>¡Agrega productos por menos de S/ 50!</p>
      </div>
      <div class="cart-footer">
        <div class="cart-total">
          <span>Total:</span>
          <span id="cart-total-amount">S/ 0.00</span>
        </div>
        <a href="#" id="whatsapp-order-btn" target="_blank" rel="noopener noreferrer" class="btn-whatsapp disabled">
          Finalizar compra por WhatsApp
        </a>
      </div>
    </div>
  </div>

  <!-- Notificación rápida -->
  <div class="toast" id="toast">Producto agregado al carrito</div>

  <script>
    // Estado del carrito de compras
    let carrito = [];

    const openCartBtn = document.getElementById('open-cart-btn');
    const closeCartBtn = document.getElementById('close-cart-btn');
    const cartOverlay = document.getElementById('cart-overlay');
    const cartItemsContainer = document.getElementById('cart-items-container');
    const cartTotalAmount = document.getElementById('cart-total-amount');
    const whatsappOrderBtn = document.getElementById('whatsapp-order-btn');
    const toast = document.getElementById('toast');

    let toastTimeout;

    // Mostrar notificación al agregar producto
    function mostrarToast(mensaje) {
      toast.textContent = mensaje;
      toast.classList.add('show');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.remove('show');
      }, 2000);
    }

    // Agregar producto al carrito
    function agregarAlCarrito(nombre, precio) {
      const itemExistente = carrito.find(item => item.nombre === nombre);
      if (itemExistente) {
        itemExistente.cantidad += 1;
      } else {
        carrito.push({ nombre, precio, cantidad: 1 });
      }
      actualizarInterfazCarrito();
      mostrarToast(`✅ ${nombre} agregado`);
    }

    // Cambiar cantidad (+1 o -1)
    function cambiarCantidad(index, delta) {
      carrito[index].cantidad += delta;
      if (carrito[index].cantidad <= 0) {
        carrito.splice(index, 1);
      }
      actualizarInterfazCarrito();
    }

    // Eliminar producto del carrito
    function eliminarDelCarrito(index) {
      carrito.splice(index, 1);
      actualizarInterfazCarrito();
    }

    // Actualizar contador, lista de productos, total y enlace de WhatsApp
    function actualizarInterfazCarrito() {
      const totalItems = carrito.reduce((acc, item) => acc + item.cantidad, 0);
      openCartBtn.textContent = `Carrito (${totalItems})`;

      if (carrito.length === 0) {
        cartItemsContainer.innerHTML = '<p class="empty-cart">Tu carrito está vacío.<br>¡Agrega productos por menos de S/ 50!</p>';
        cartTotalAmount.textContent = 'S/ 0.00';
        whatsappOrderBtn.classList.add('disabled');
        whatsappOrderBtn.href = '#';
        return;
      }

      let htmlItems = '';
      let totalPrecio = 0;
      let mensajeWhatsApp = '¡Hola Tienda Express Hyo! Quisiera realizar el siguiente pedido:\n\n';

      carrito.forEach((item, index) => {
        const subtotal = item.precio * item.cantidad;
        totalPrecio += subtotal;

        htmlItems += `
          <div class="cart-item">
            <div class="cart-item-info">
              <p class="cart-item-title">${item.nombre}</p>
              <span class="cart-item-price">S/ ${item.precio.toFixed(2)} c/u</span>
            </div>
            <div class="cart-item-controls">
              <button class="qty-btn" onclick="cambiarCantidad(${index}, -1)">-</button>
              <span>${item.cantidad}</span>
              <button class="qty-btn" onclick="cambiarCantidad(${index}, 1)">+</button>
              <button class="remove-btn" onclick="eliminarDelCarrito(${index})" title="Eliminar">🗑️</button>
            </div>
          </div>
        `;

        mensajeWhatsApp += `• ${item.cantidad}x ${item.nombre} - S/ ${subtotal.toFixed(2)}\n`;
      });

      mensajeWhatsApp += `\n*Total a pagar: S/ ${totalPrecio.toFixed(2)}*`;

      cartItemsContainer.innerHTML = htmlItems;
      cartTotalAmount.textContent = `S/ ${totalPrecio.toFixed(2)}`;

      // Configurar enlace directo a WhatsApp personal (+51 949216211)
      const numeroWhatsApp = '51949216211';
      whatsappOrderBtn.href = `https://wa.me/${numeroWhatsApp}?text=${encodeURIComponent(mensajeWhatsApp)}`;
      whatsappOrderBtn.classList.remove('disabled');
    }

    // Abrir y cerrar el panel del carrito
    openCartBtn.addEventListener('click', () => {
      cartOverlay.classList.add('open');
    });

    closeCartBtn.addEventListener('click', () => {
      cartOverlay.classList.remove('open');
    });

    cartOverlay.addEventListener('click', (e) => {
      if (e.target === cartOverlay) {
        cartOverlay.classList.remove('open');
      }
    });
  </script>

</body>
</html>
