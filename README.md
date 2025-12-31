<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>For You 💖</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ffd6e8, #cdb4db);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Segoe UI', sans-serif;
    }

    .box {
      background: white;
      padding: 30px 25px;
      border-radius: 20px;
      text-align: center;
      width: 90%;
      max-width: 320px;
      box-shadow: 0 15px 40px rgba(0,0,0,0.2);
      animation: fadeIn 1s ease;
    }

    h1 {
      color: #ff4d6d;
      margin-bottom: 10px;
    }

    p {
      font-size: 15px;
      line-height: 1.6;
      margin-bottom: 20px;
    }

    button {
      padding: 10px 18px;
      border-radius: 20px;
      border: none;
      font-size: 14px;
      cursor: pointer;
      margin: 5px;
    }

    .yes {
      background: #ff4d6d;
      color: white;
    }

    .no {
      background: #ddd;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: scale(0.9); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>

<body>

  <div class="box">
    <h1>Hai kamu 🌸</h1>
    <p>
      Aku nggak jago kata-kata,<br>
      tapi satu hal yang aku tau:<br><br>
      Setiap hari rasanya lebih seru<br>
      kalau ada kamu di pikiranku 🤍
    </p>

    <p><b>Mau nggak jadi orang spesial buat aku?</b></p>

    <button class="yes" onclick="yesClick()">Mau 💕</button>
    <button class="no" onclick="noClick()">Enggak 😔</button>
  </div>

  <script>
    function yesClick() {
      document.body.innerHTML = `
        <div class="box">
          <h1>Yay! 💖</h1>
          <p>
            Makasih ya udah nerima.<br>
            Aku janji bakal jaga perasaan kamu<br>
            semampu aku 🤍
          </p>
        </div>
      `;
    }

    function noClick() {
      alert("Gapapa kok 🙂 Makasih udah jujur ya.");
    }
  </script>

</body>
</html>