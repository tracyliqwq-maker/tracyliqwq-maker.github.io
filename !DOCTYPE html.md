  
<!DOCTYPE html>  
<html lang="zh-HK">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Little Cat Page</title>  
<style>  
  * { margin: 0; padding: 0; box-sizing: border-box; }  
  
  body {  
    font-family: "Comic Sans MS", "PingFang SC", sans-serif;  
    background: #f6f1e7;  
    color: #2b2b2b;  
    text-align: center;  
    padding: 18px;  
    overflow-x: hidden;  
  }  
  
  .section {  
    min-height: 92vh;  
    display: flex;  
    flex-direction: column;  
    align-items: center;  
    justify-content: center;  
    gap: 26px;  
    padding: 40px 14px;  
  }  
  
  h1 {  
    font-size: 30px;  
    background: #ffd1e3;  
    padding: 8px 16px;  
    border: 3px solid #2b2b2b;  
    border-radius: 8px;  
    box-shadow: 4px 4px 0 #2b2b2b;  
    transform: rotate(-1deg);  
  }  
  
  h2 {  
    font-size: 24px;  
    background: #fff;  
    padding: 6px 14px;  
    border: 2px solid #2b2b2b;  
    border-radius: 8px;  
  }  
  
  button {  
    padding: 12px 22px;  
    border: 3px solid #2b2b2b;  
    border-radius: 14px;  
    background: #ff8fbd;  
    color: #fff;  
    font-size: 17px;  
    cursor: pointer;  
    box-shadow: 4px 4px 0 #2b2b2b;  
  }  
  
  button:active {  
    transform: translate(3px, 3px);  
    box-shadow: 1px 1px 0 #2b2b2b;  
  }  
  
  /* 賀卡 */  
  .card {  
    width: min(92%, 430px);  
    background: #fff;  
    border: 3px solid #2b2b2b;  
    border-radius: 10px;  
    padding: 32px 26px;  
    box-shadow: 7px 7px 0 #d8d2c4;  
    position: relative;  
  }  
  
  .card::before {  
    content: "STICKER";  
    position: absolute;  
    top: -14px;  
    left: 18px;  
    background: #ffe066;  
    border: 2px solid #2b2b2b;  
    padding: 3px 8px;  
    font-size: 13px;  
    transform: rotate(-4deg);  
  }  
  
  /* 貓 */  
  .cat-box {  
    width: 240px;  
    height: 240px;  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    background: #fff;  
    border: 3px solid #2b2b2b;  
    border-radius: 16px;  
    box-shadow: 5px 5px 0 #c9c2b2;  
  }  
  
  .cat {  
    font-size: 110px;  
    cursor: pointer;  
    transition: transform 0.15s;  
  }  
  
  .cat:active {  
    transform: scale(0.92) rotate(-6deg);  
  }  
  
  #catMsg {  
    background: #fff;  
    border: 2px solid #2b2b2b;  
    padding: 6px 12px;  
    border-radius: 10px;  
  }  
  
  /* 照片牆 */  
  .photo-wall {  
    display: grid;  
    grid-template-columns: repeat(2, 1fr);  
    gap: 16px;  
    width: min(96%, 520px);  
  }  
  
  .photo {  
    aspect-ratio: 1;  
    background: #e9e2d2;  
    border: 3px solid #2b2b2b;  
    border-radius: 8px;  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    overflow: hidden;  
    box-shadow: 4px 4px 0 #c9c2b2;  
  }  
  
  .photo img {  
    width: 100%;  
    height: 100%;  
    object-fit: cover;  
  }  
  
  /* 煙花 */  
  #fireworks {  
    position: fixed;  
    inset: 0;  
    pointer-events: none;  
    z-index: 20;  
  }  
</style>  
</head>  
<body>  
  
<!-- 賀卡 -->  
<section class="section" id="start">  
  <h1>Little Cat Page</h1>  
  <div class="card">  
    <p id="cardText">  
      呢度係一個小小嘅貓貓空間。<br>  
      入面有可愛貓貓、回憶同閃閃煙花。  
    </p>  
  </div>  
  <button onclick="goCat()">繼續 ▶</button>  
</section>  
  
<!-- 貓 -->  
<section class="section" id="catSection" style="display:none">  
  <h2>撥下隻貓貓</h2>  
  <div class="cat-box">  
    <div class="cat" id="cat">🐱</div>  
  </div>  
  <p id="catMsg">喵～</p>  
  <button onclick="goPhotos()">下一步 ▶</button>  
</section>  
  
<!-- 照片牆 -->  
<section class="section" id="photoSection" style="display:none">  
  <h2>照片牆</h2>  
  <div class="photo-wall">  
    <div class="photo">換成照片 1</div>  
    <div class="photo">換成照片 2</div>  
    <div class="photo">換成照片 3</div>  
    <div class="photo">換成照片 4</div>  
  </div>  
  <button onclick="goFireworks()">最後驚喜 ✨</button>  
</section>  
  
<!-- 煙花 -->  
<section class="section" id="fireworkSection" style="display:none">  
  <h2>願你一直閃閃發光</h2>  
  <button onclick="launchFireworks()">放電子煙花</button>  
  <p>點擊畫面都可以放煙花</p>  
</section>  
  
<canvas id="fireworks"></canvas>  
  
<script>  
  function goCat() {  
    document.getElementById('start').style.display = 'none';  
    document.getElementById('catSection').style.display = 'flex';  
  }  
  
  function goPhotos() {  
    document.getElementById('catSection').style.display = 'none';  
    document.getElementById('photoSection').style.display = 'flex';  
  }  
  
  function goFireworks() {  
    document.getElementById('photoSection').style.display = 'none';  
    document.getElementById('fireworkSection').style.display = 'flex';  
  }  
  
  // 貓互動  
  const cat = document.getElementById('cat');  
  const messages = ['喵～', '撥我做咩？', '要食魚魚！', '今日都要開心呀'];  
  
  cat.addEventListener('click', () => {  
    document.getElementById('catMsg').innerText =  
      messages[Math.floor(Math.random() * messages.length)];  
  });  
  
  // 煙花  
  const canvas = document.getElementById('fireworks');  
  const ctx = canvas.getContext('2d');  
  canvas.width = window.innerWidth;  
  canvas.height = window.innerHeight;  
  
  let particles = [];  
  
  class Particle {  
    constructor(x, y) {  
      this.x = x;  
      this.y = y;  
      this.vx = (Math.random() - 0.5) * 6;  
      this.vy = (Math.random() - 0.5) * 6;  
      this.life = 60;  
      this.color = `hsl(${Math.random() * 360}, 100%, 60%)`;  
    }  
  
    update() {  
      this.x += this.vx;  
      this.y += this.vy;  
      this.vy += 0.05;  
      this.life--;  
    }  
  
    draw() {  
      ctx.fillStyle = this.color;  
      ctx.beginPath();  
      ctx.arc(this.x, this.y, 3, 0, Math.PI * 2);  
      ctx.fill();  
    }  
  }  
  
  function launchFireworks() {  
    for (let i = 0; i < 80; i++) {  
      particles.push(new Particle(  
        window.innerWidth / 2,  
        window.innerHeight / 2  
      ));  
    }  
  }  
  
  window.addEventListener('click', (e) => {  
    if (document.getElementById('fireworkSection').style.display === 'flex') {  
      for (let i = 0; i < 40; i++) {  
        particles.push(new Particle(e.clientX, e.clientY));  
      }  
    }  
  });  
  
  function animate() {  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
    particles = particles.filter(p => p.life > 0);  
    particles.forEach(p => {  
      p.update();  
      p.draw();  
    });  
    requestAnimationFrame(animate);  
  }  
  
  animate();  
</script>  
</body>  
</html>  
