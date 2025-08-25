<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>💖 Mensaje para mi amor 💖</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body {
    margin: 0;
    padding: 0;
    font-family: 'Arial', sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    overflow: hidden;
    background: linear-gradient(120deg, #ff9a9e, #fad0c4, #ffecd2);
    background-size: 600% 600%;
    animation: gradient 20s ease infinite;
    cursor: pointer;
  }
  @keyframes gradient {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }
  .tarjeta {
    position: relative;
    background: rgba(255, 255, 255, 0.95);
    padding: 50px 40px;
    border-radius: 25px;
    box-shadow: 0 15px 30px rgba(0,0,0,0.3);
    max-width: 550px;
    text-align: center;
    z-index: 1;
  }
  h1 {
    color: #ff4c70;
    margin-bottom: 20px;
    font-size: 28px;
    text-shadow: 1px 1px 5px rgba(255,255,255,0.5);
    animation: brillar 1.5s infinite alternate;
  }
  @keyframes brillar {
    0% { color: #ff4c70; text-shadow: 0 0 5px #ff4c70; }
    50% { color: #ff9a9e; text-shadow: 0 0 15px #ff9a9e; }
    100% { color: #ff6f91; text-shadow: 0 0 25px #ff6f91; }
  }
  p {
    color: #333;
    font-size: 18px;
    min-height: 150px;
  }
  .boton {
    margin-top: 25px;
    padding: 12px 25px;
    border: none;
    border-radius: 12px;
    background-color: #ff6f91;
    color: white;
    cursor: pointer;
    font-size: 16px;
    transition: transform 0.2s;
  }
  .boton:hover {
    background-color: #ff2d55;
    transform: scale(1.1);
  }
  .corazon, .estrella {
    position: absolute;
    animation: flotar 5s linear forwards;
    opacity: 0.7;
  }
  @keyframes flotar {
    0% { transform: translateY(100vh) rotate(0deg); opacity: 0.7; }
    50% { opacity: 1; }
    100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
  }
  .destello {
    position: absolute;
    font-size: 15px;
    opacity: 1;
    animation: explotar 0.6s forwards;
    pointer-events: none;
  }
  @keyframes explotar {
    0% { transform: scale(1); opacity: 1; }
    50% { transform: scale(1.5); opacity: 0.8; }
    100% { transform: scale(0); opacity: 0; }
  }
</style>
</head>
<body>

<div class="tarjeta">
  <h1>💌 Mensaje para vos 💌</h1>
  <p id="texto"></p>
  <button class="boton" onclick="sorpresa()">✨ Ver sorpresa ✨</button>
</div>

<audio id="musica" src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" autoplay loop></audio>
<audio id="corazonSonido" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio>

<script>
const mensaje = "Recuerdas el primer día que nos conocimos? 😍.... Cuando cruzamos miradas por primera vez 👀, Recuerdo que ese día estábamos un poco nerviosos 😅, de pasar de ser unos completos desconocidos. La verdad, quien hubiera imaginado que ese instante marcaría el inicio de tantas aventuras y el comienzo de una hermosa historia juntos 💖. Te has convertido en mi refugio, en mi lugar seguro, mi calma 😌, eres todo lo que necesitaba para ser feliz... te amo un montón ❤️. ¡Feliz buen día mi amor ☀️!";
let i = 0;

function escribir() {
  if (i < mensaje.length) {
    const textoElem = document.getElementById("texto");
    const char = mensaje.charAt(i);
    textoElem.innerHTML += char;
    if (char === '❤️' || char === '💖' || char === '💌') {
      document.getElementById("corazonSonido").play();
      crearCorazon(); 
      explotarCorazon();
    }
    i++;
    setTimeout(escribir, 50);
  }
}

function sorpresa() {
  alert("🌹 Solo quería recordarte lo especial que sos para mí 💛✨");
}

// Corazones flotando
function crearCorazon(x = null, y = null) {
  const corazon = document.createElement('div');
  corazon.className = 'corazon';
  corazon.innerHTML = '❤️';
  corazon.style.left = (x !== null ? x : Math.random() * window.innerWidth) + 'px';
  corazon.style.top = (y !== null ? y : window.innerHeight) + 'px';
  corazon.style.fontSize = (Math.random() * 25 + 15) + 'px';
  document.body.appendChild(corazon);
  setTimeout(() => {
    explotarCorazon(corazon);
    corazon.remove();
  }, 4000);
}

// Explosión de destellos
function explotarCorazon(corazon=null) {
  for(let j=0; j<3; j++){
    const destello = document.createElement('div');
    destello.className = 'destello';
    destello.innerHTML = '✨';
    const rect = corazon ? corazon.getBoundingClientRect() : {left: Math.random()*window.innerWidth, top: Math.random()*window.innerHeight};
    destello.style.left = (rect.left + Math.random()*20 - 10) + 'px';
    destello.style.top = (rect.top + Math.random()*20 - 10) + 'px';
    destello.style.color = ['#ff4c70','#ff9a9e','#ffd1dc'][Math.floor(Math.random()*3)];
    document.body.appendChild(destello);
    setTimeout(()=>destello.remove(), 600);
  }
}

// Corazones automáticos
setInterval(() => crearCorazon(), 400);

// Corazones y destellos al tocar/click
document.body.addEventListener('click', (e) => {
  crearCorazon(e.clientX, e.clientY);
  explotarCorazon();
  const musica = document.getElementById('musica');
  musica.play();
});

window.onload = escribir;
</script>

</body>
</html>
