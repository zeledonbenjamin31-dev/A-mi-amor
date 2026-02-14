# A-mi-amor 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mi Amor Infinito</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: "Segoe UI", sans-serif;
      background: radial-gradient(circle at center, #1a002b, #000010);
      color: white;
      text-align: center;
    }

    .stars {
      position: fixed;
      width: 100%;
      height: 100%;
      background: url("https://i.imgur.com/YKY28eT.png") repeat;
      animation: moveStars 60s linear infinite;
      z-index: -1;
    }

    @keyframes moveStars {
      from { background-position: 0 0; }
      to { background-position: 1000px 1000px; }
    }

    .center {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      max-width: 600px;
      padding: 20px;
    }

    h1 {
      font-size: 2.5em;
      color: #ffd6ff;
      text-shadow: 0 0 20px #ff9cf5;
    }

    p {
      font-size: 1.2em;
      line-height: 1.6;
      color: #f3e8ff;
    }

    .bears {
      font-size: 2em;
      margin-top: 20px;
      animation: float 3s ease-in-out infinite;
    }

    @keyframes float {
      0%,100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
  </style>
</head>
<body>

<div class="stars"></div>

<div class="center">
  <h1>Mi amor infinito por ti 💙</h1>

  <p>
    En esta pequeña galaxia viven ositos que repiten lo que mi corazón  
    no se cansa de decir… que eres mi lugar favorito, mi calma bonita  
    y el sueño que nunca quiero despertar.
  </p>

  <p>
    <b>
    Mi amor infinito por ti es más pesado que la misma existencia,  
    más profundo que el silencio de las estrellas,  
    y tan eterno… como el tiempo que quiero pasar a tu lado.
    </b>
  </p>

  <p>Gracias por existir, mi amor.  
  Te amo hoy, mañana y en cada rincón del universo. 🌙✨</p>

  <div class="bears">🧸✨🧸✨🧸</div>
</div>

</body>
</html>
