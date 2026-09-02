Welcome to the mi-juego wiki! !DOCTYPE html>
<html>
<head>
  <title>Mi juego</title>
</head>
<body>
  <h1>🎮 Mi juego</h1>
  <p>Puntos: <span id="puntos">0</span></p>

  <button onclick="sumar()">¡Haz clic!</button>

  <script>
    let puntos = 0;

    function sumar() {
      puntos++;
      document.getElementById("puntos").textContent = puntos;
    }
  </script>
</body>
</html>
