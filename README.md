<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine Proposal 💖</title>
  <style>
    body {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Arial', sans-serif;
      overflow: hidden;
    }

    .container {
      text-align: center;
      background: white;
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    }

    h1 {
      color: #e91e63;
      margin-bottom: 30px;
    }

    button {
      font-size: 18px;
      padding: 12px 25px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      position: absolute;
    }

    #yes {
      background-color: #e91e63;
      color: white;
      position: static;
      margin-right: 20px;
    }

    #no {
      background-color: #ccc;
      color: #333;
    }

    .buttons {
      margin-top: 20px;
      position: relative;
      height: 60px;
    }

    .love {
      font-size: 26px;
      color: #e91e63;
      margin-top: 20px;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>Will you be my Valentine, Mansi? 💘</h1>

    <div class="buttons">
      <button id="yes" onclick="yesClicked()">Yes 💖</button>
      <button id="no" onmouseover="moveNo()">No 🙃</button>
    </div>

    <div id="message" class="love"></div>
  </div>

  <script>
    function yesClicked() {
      document.getElementById("message").innerHTML =
        "YAYYY! 💕 I knew it! Happy Valentine’s Day ❤️";
    }

    function moveNo() {
      const noBtn = document.getElementById("no");
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);

      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }
  </script>

</body>
</html>
