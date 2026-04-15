<!DOCTYPE html><html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Senin İçin ❤️</title>
  <style>
    body {
      margin: 0;
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ffb6c1, #ffc0cb);
      color: #fff;
      text-align: center;
    }.container {
  padding: 40px 20px;
}

h1 {
  font-size: 2.5em;
  margin-bottom: 20px;
}

p {
  font-size: 1.2em;
  line-height: 1.6;
  max-width: 600px;
  margin: 10px auto;
}

.heart {
  font-size: 50px;
  animation: beat 1s infinite;
}

@keyframes beat {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

button {
  margin-top: 30px;
  padding: 12px 25px;
  font-size: 1em;
  border: none;
  border-radius: 25px;
  background-color: #ff69b4;
  color: white;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background-color: #ff1493;
}

.hidden-message {
  display: none;
  margin-top: 20px;
  font-size: 1.2em;
}

  </style>
</head>
<body>  <div class="container">
    <div class="heart">💖</div>
    <h1>Canım Aşkım 💕</h1><p>
  Bazen farkında olmadan seni kırabiliyorum... 😔
  Ama bil ki kalbimde sana karşı olan sevgim her şeyden daha büyük 💗
</p>

<p>
  Sen benim en güzel tesadüfümsün ✨
  Gülüşün, bakışın, varlığın… Her şeyinle iyi ki hayatımdasın 💞
</p>

<p>
  Eğer seni üzdüysem gerçekten özür dilerim… 🙏
  Seni üzmek isteyecek son insan benim ❤️
</p>

<button onclick="showMessage()">Bana Tıkla 💌</button>

<div class="hidden-message" id="message">
  Seni çok seviyorum 😍💖
  Ve her zaman yanında olmak istiyorum 🫶
</div>

  </div>  <script>
    function showMessage() {
      document.getElementById('message').style.display = 'block';
    }
  </script></body>
</html>
