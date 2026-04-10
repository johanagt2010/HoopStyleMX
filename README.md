!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tienda de Básquetbol</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🏀 BasketManía Online 🏀</h1>
    <nav>
      <a href="#">Inicio</a>
      <a href="#">Productos</a>
      <a href="#">Carrito</a>
    </nav>
  </header>

  <main>
    <section id="productos">
      <!-- Los productos se generan con JS -->
    </section>

    <section id="carrito">
      <h2>🛒 Carrito de Compras</h2>
      <ul id="lista-carrito"></ul>
      <p>Total: $<span id="total">0</span></p>
    </section>
  </main>

  <footer>
    <p>© 2026 BasketManíaMX - Tu tienda de básquetbol</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
