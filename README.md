<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Piyush ❤️ Mahi</title>

<style>
body {
  margin: 0;
  height: 100vh;
  background: #ffe6eb;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Comic Sans MS', cursive;
  overflow: hidden;
}

.container {
  text-align: center;
}

h1 {
  color: #ff4d6d;
  font-size: 2.3rem;
}

img {
  width: 220px;
  margin-bottom: 20px;
}

.buttons {
  margin-top: 20px;
}

button {
  padding: 12px 25px;
  font-size: 18px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: 0.2s;
}

#yes {
  background: #ff4d6d;
  color: white;
}

#no {
  background: white;
  margin-left: 10px;
  position: relative;
}
</style>
</head>

<body>

<div class="container" id="main">
  <img src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif">
  <h1>Mahi, will you be mine? ❤️</h1>

  <div class="buttons">
    <button id="yes">Yes 💖</button>
    <button id="no">No 😢</button>
  </div>
</div>

<script>
let yesBtn = document.getElementById("yes");
let noBtn = document.getElementById("no");

let size = 1;
let noTexts = [
  "Mahi please 😢",
  "Don't say no 🥺",
  "Think again 💔",
  "I really like you 😭",
  "Please Mahi ❤️",
  "Last chance 😢",
  "Say yes please 💖"
];

let index = 0;

noBtn.addEventListener("click", () => {

  if (index < noTexts.length) {
    noBtn.innerText = noTexts[index];
    index++;
  }

  size += 0.25;
  yesBtn.style.transform = `scale(${size})`;

  let x = Math.random() * (window.innerWidth - 100);
  let y = Math.random() * (window.innerHeight - 50);

  noBtn.style.position = "absolute";
  noBtn.style.left = x + "px";
  noBtn.style.top = y + "px";
});

yesBtn.addEventListener("click", () => {
  document.body.innerHTML = `
    <div style="text-align:center">
      <h1 style="color:#ff4d6d;">YAYYY Mahi ❤️</h1>
      <h2>Piyush loves you 💖</h2>
      <img src="https://media.giphy.com/media/111ebonMs90YLu/giphy.gif">
    </div>
  `;

  // Confetti
  for (let i = 0; i < 120; i++) {
    let confetti = document.createElement("div");
    confetti.style.position = "absolute";
    confetti.style.width = "10px";
    confetti.style.height = "10px";
    confetti.style.background = "red";
    confetti.style.top = Math.random() * window.innerHeight + "px";
    confetti.style.left = Math.random() * window.innerWidth + "px";
    confetti.style.opacity = Math.random();
    document.body.appendChild(confetti);
  }
});
</script>

</body>
</html>
