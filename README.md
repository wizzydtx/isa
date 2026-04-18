# isa
bom jogo 
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <title>Star Shopping Vibe 🌌</title>

  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: Arial, sans-serif;
      color: white;
      text-align: center;
      background: linear-gradient(-45deg, #050510, #0b0b2a, #1a1a40, #050510);
      background-size: 400% 400%;
      animation: bg 10s ease infinite;
    }

    @keyframes bg {
      0% {background-position: 0% 50%;}
      50% {background-position: 100% 50%;}
      100% {background-position: 0% 50%;}
    }

    h1 {
      margin-top: 90px;
      font-size: 42px;
      text-shadow: 0 0 10px white;
    }

    p {
      font-size: 18px;
      max-width: 500px;
      margin: auto;
      opacity: 0.9;
    }

    .card {
      position: relative;
      z-index: 2;
      margin-top: 20px;
    }

    button {
      margin-top: 20px;
      padding: 12px 22px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      background: white;
      color: black;
      font-weight: bold;
      box-shadow: 0 0 10px white;
    }

    button:hover {
      transform: scale(1.05);
    }

    /* ✨ estrelas */
    .star {
      position: absolute;
      top: -10px;
      font-size: 18px;
      color: white;
      animation: fall linear forwards;
      text-shadow: 0 0 8px white;
    }

    @keyframes fall {
      to {
        transform: translateY(110vh);
      }
    }

    /* 💫 partículas leves */
    .particle {
      position: absolute;
      width: 4px;
      height: 4px;
      background: white;
      border-radius: 50%;
      opacity: 0.4;
      animation: float 6s infinite ease-in-out;
    }

    @keyframes float {
      0%,100% {transform: translateY(0);}
      50% {transform: translateY(-20px);}
    }
  </style>
</head>

<body>

  <div class="card">
    <h1>🌌 Star Shopping Vibe</h1>

    <p>
      No silêncio da noite, tudo fica mais leve...  
      como se as estrelas entendessem o que você sente 💫
    </p>

    <p>
      O jogo é domingo ⚽, mas hoje é só calma e pensamento bom.
    </p>

    <button onclick="document.getElementById('music').play()">
      Tocar música 🎵
    </button>
  </div>

  <!-- 🎵 Música (coloque seu arquivo aqui) -->
  <audio id="music" loop>
    <source src="starshopping.mp3" type="audio/mpeg">
  </audio>

  <script>
    // ✨ estrelas caindo
    function createStar() {
      const star = document.createElement("div");
      star.classList.add("star");
      star.innerHTML = "✨";

      star.style.left = Math.random() * window.innerWidth + "px";
      star.style.animationDuration = (2 + Math.random() * 3) + "s";

      document.body.appendChild(star);

      setTimeout(() => star.remove(), 5000);
    }

    setInterval(createStar, 150);

    // 💫 partículas no fundo
    function createParticle() {
      const p = document.createElement("div");
      p.classList.add("particle");

      p.style.left = Math.random() * window.innerWidth + "px";
      p.style.top = Math.random() * window.innerHeight + "px";

      document.body.appendChild(p);

      setTimeout(() => p.remove(), 8000);
    }

    setInterval(createParticle, 500);
  </script>

</body>
</html>starshopping.mp3
