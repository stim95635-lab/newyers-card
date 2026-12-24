<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>С Новым годом, любимая ❄️</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  html, body {
    height: 100%;
    font-family: 'Georgia', serif;
    background: linear-gradient(135deg, #0f2027, #203a43, #2c5364, #6b46c1);
    background-size: 400% 400%;
    animation: bgMove 18s ease infinite;
    color: #fff;
    overflow: hidden;
    touch-action: pan-y;
    -webkit-font-smoothing: antialiased;
  }
  @keyframes bgMove {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }
  .snowflake {
    position: fixed; top: -10px; color: #fff; opacity: .8;
    font-size: 1.2em; pointer-events: none; z-index: 1;
    animation: fall linear infinite;
    will-change: transform;
  }
  @keyframes fall { to { transform: translateY(105vh) rotate(360deg); } }

  #lock {
    position: fixed; inset: 0; z-index: 10;
    display: flex; justify-content: center; align-items: center;
    text-align: center; padding: 30px;
  }
  #lock .box {
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.25);
    border-radius: 24px; padding: 40px 34px; width: 380px; max-width: 92vw;
    backdrop-filter: blur(10px);
    box-shadow: 0 20px 60px rgba(0,0,0,.45);
    animation: fadeIn 1s ease;
  }
  #lock h2 { font-size: 22px; margin-bottom: 6px; color: #ffd700; }
  #lock p { font-size: 14px; opacity: .85; margin-bottom: 22px; }
  #lock input {
    width: 100%; padding: 14px; font-size: 20px; text-align: center;
    border-radius: 12px; border: 1px solid rgba(255,255,255,.35);
    background: rgba(0,0,0,.25); color: #fff; letter-spacing: 3px;
    outline: none;
  }
  #lock input:focus { border-color: #ffd700; }
  #lock button {
    margin-top: 16px; width: 100%; padding: 13px; font-size: 17px;
    border: none; border-radius: 12px; cursor: pointer;
    background: linear-gradient(90deg, #ffd700, #ff9ecf);
    color: #1a1a2e; font-weight: bold; letter-spacing: 1px;
    transition: transform .2s;
  }
  #lock button:hover { transform: scale(1.04); }
  #err { color: #ff6b6b; font-size: 14px; margin-top: 12px; min-height: 18px; }
  .shake { animation: shake .4s; }
  @keyframes shake {
    0%,100% { transform: translateX(0); }
    25% { transform: translateX(-8px); }
    75% { transform: translateX(8px); }
  }
  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

  #slider {
    position: fixed; inset: 0; z-index: 5;
    display: none;
    width: 100vw; height: 100vh;
    transition: transform .4s cubic-bezier(.22,.9,.3,1);
    will-change: transform;
  }
  #slider.dragging { transition: none; }

  .slide {
    position: absolute; top: 0;
    width: 100vw; height: 100vh;
    display: flex; justify-content: center; align-items: center;
    padding: 30px 24px;
    overflow-y: auto;
  }
  .slide-inner {
    width: 100%; max-width: 480px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.25);
    border-radius: 26px; padding: 34px 28px;
    backdrop-filter: blur(10px);
    box-shadow: 0 20px 70px rgba(0,0,0,.5);
    text-align: center;
  }

  .slide-inner > * {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity .6s ease, transform .6s ease;
  }
  .slide.active .slide-inner > * {
    opacity: 1;
    transform: translateY(0);
  }
  .slide.active .slide-inner > *:nth-child(1) { transition-delay: .05s; }
  .slide.active .slide-inner > *:nth-child(2) { transition-delay: .15s; }
  .slide.active .slide-inner > *:nth-child(3) { transition-delay: .25s; }
  .slide.active .slide-inner > *:nth-child(4) { transition-delay: .35s; }
  .slide.active .slide-inner > *:nth-child(5) { transition-delay: .45s; }
  .slide.active .slide-inner > *:nth-child(6) { transition-delay: .55s; }

  .snow-line { font-size: 22px; letter-spacing: 8px; animation: twinkle 2.5s infinite alternate; }
  @keyframes twinkle { from { opacity: .5; } to { opacity: 1; text-shadow: 0 0 18px #ffd700; } }

  h1 {
    font-size: 28px; color: #ffd700; margin: 10px 0 6px;
    text-shadow: 0 0 20px rgba(255,215,0,.5);
    animation: glow 2.5s ease-in-out infinite alternate;
  }
  @keyframes glow {
    from { text-shadow: 0 0 10px rgba(255,215,0,.4); }
    to { text-shadow: 0 0 28px rgba(255,215,0,.9); }
  }
  .sub { font-style: italic; opacity: .85; margin-bottom: 10px; font-size: 15px; }

  .label { font-size: 14px; letter-spacing: 2px; color: #ff9ecf; margin-top: 18px; }
  .date { font-size: 30px; font-weight: bold; margin: 8px 0 6px; color: #fff;
          animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100% { transform: scale(1); } 50% { transform: scale(1.08); } }
  .note { font-size: 14px; opacity: .85; }

  .wish {
    font-size: 15px; line-height: 1.8; margin: 10px 0 6px;
    padding: 18px 20px; border-radius: 16px;
    background: rgba(255,255,255,.07);
    border-left: 3px solid #ffd700;
    text-align: left;
    white-space: pre-line;
    font-style: italic;
  }
  .sign { font-size: 16px; margin-top: 16px; }
  .heart { display: inline-block; animation: beat 1.2s infinite; }
  @keyframes beat { 0%,100% { transform: scale(1); } 50% { transform: scale(1.25); } }

  .love-text {
    font-size: 16px; line-height: 1.85; margin-top: 14px;
    padding: 18px 20px; border-radius: 16px;
    background: rgba(255,255,255,.07);
    border-left: 3px solid #ff9ecf;
    text-align: left;
  }
  .love-text b { color: #ffd700; }

  .photo-slide { padding: 22px 16px; }
  .photo-slide .slide-inner { padding: 22px 16px; }
  #photoCarousel {
    position: relative; width: 100%; height: 60vh;
    min-height: 320px; max-height: 520px;
    overflow: hidden; border-radius: 18px;
    border: 1px solid rgba(255,255,255,0.25);
    background: rgba(0,0,0,.25);
    touch-action: pan-y;
  }
  #photoTrack {
    display: flex; height: 100%; width: 100%;
    transition: transform .45s cubic-bezier(.22,.9,.3,1);
    will-change: transform;
  }
  .photo-item {
    flex: 0 0 100%; width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center;
  }
  .photo-item img {
    max-width: 100%; max-height: 100%;
    object-fit: contain; border-radius: 14px;
    box-shadow: 0 10px 30px rgba(0,0,0,.5);
    display: block;
  }
  .photo-caption {
    margin-top: 12px; font-size: 14px; line-height: 1.6;
    font-style: italic; color: #fff; opacity: .95;
    padding: 0 6px; min-height: 44px;
  }
  #photoDots { display: flex; justify-content: center; gap: 8px; margin-top: 10px; }
  #photoDots .pdot {
    width: 8px; height: 8px; border-radius: 50%;
    background: rgba(255,255,255,.35); transition: all .3s;
  }
  #photoDots .pdot.active {
    background: #ffd700; transform: scale(1.3);
    box-shadow: 0 0 10px #ffd700;
  }

  audio { width: 100%; margin-top: 16px; }

  #dots {
    position: fixed; bottom: 22px; left: 0; right: 0; z-index: 6;
    display: none; justify-content: center; gap: 10px;
  }
  .dot {
    width: 10px; height: 10px; border-radius: 50%;
    background: rgba(255,255,255,.35); transition: all .3s;
  }
  .dot.active { background: #ffd700; transform: scale(1.3); box-shadow: 0 0 12px #ffd700; }

  #hint {
    position: fixed; bottom: 50px; left: 0; right: 0; z-index: 6;
    text-align: center; font-size: 13px; opacity: .7;
    display: none; pointer-events: none;
    animation: hintPulse 2s infinite;
  }
  @keyframes hintPulse { 0%,100% { opacity: .4; } 50% { opacity: .9; } }
</style>
</head>
<body>

<div id="lock">
  <div class="box">
    <h2>❄️ Открытка заперта ❄️</h2>
    <p>Введи дату, когда мы познакомились 💌</p>
    <input id="pwd" type="text" placeholder="ДДММГГГГ" maxlength="10" autocomplete="off" inputmode="numeric">
    <button onclick="unlock()">Открыть 💝</button>
    <div id="err"></div>
  </div>
</div>

<div id="slider">
  <div class="slide">
    <div class="slide-inner">
      <div class="snow-line">❄️ 🎄 ❄️</div>
      <h1>С Новым годом, моя любимая!</h1>
      <p class="sub">Пусть этот год будет таким же волшебным, как ты</p>
    </div>
  </div>

  <div class="slide">
    <div class="slide-inner">
      <div class="label">🌟 ДЕНЬ, КОГДА МЫ ПОЗНАКОМИЛИСЬ 🌟</div>
      <div class="date">11.12.2026</div>
      <div class="note">С этого дня моя жизнь стала ярче</div>
    </div>
  </div>

  <div class="slide">
    <div class="slide-inner">
      <div class="label">💖 ДЕНЬ, КОГДА Я ТЕБЯ ПОЛЮБИЛ 💖</div>
      <div class="date">26.11.2026</div>
      <div class="note">С этого момента моё сердце принадлежит только тебе</div>
    </div>
  </div>

  <div class="slide">
    <div class="slide-inner">
      <div class="label">🎁 МОЁ ПОЖЕЛАНИЕ 🎁</div>
      <p class="wish">Ты дарованный Богом мне ангел
И знай — я люблю без остатка
Сквозь занудные будни и мрачные тени
Ты всегда светишь ярко
Май, согревай наши души
В гармонии — чистая сила
Ты подарила мне два мира На закате, сквозь туман
Давай бежать от суеты
Ты излучаешь красоту</p>
      <audio id="bgm" loop controls>
        <source src="10.mp3" type="audio/mpeg">
        Ваш браузер не поддерживает аудио.
      </audio>
    </div>
  </div>

  <div class="slide">
    <div class="slide-inner">
      <div class="label">💗 МОЯ ЛЮБОВЬ К ТЕБЕ 💗</div>
      <p class="love-text">
        Моя любовь к тебе <b>безгранична</b> — она не помещается ни в слова, ни в сердце, ни в этот мир.
        <br><br>
        Ты <b>очень красивая</b> — не только лицом, но и душой. Ты <b>милая</b> до дрожи в сердце,
        и <b>добрая</b> до самой глубины. Рядом с тобой хочется стать лучше, а каждый день —
        это подарок судьбы.
      </p>
    </div>
  </div>

  <div class="slide photo-slide">
    <div class="slide-inner">
      <div class="label">📸 МЫ 💞</div>
      <div id="photoCarousel">
        <div id="photoTrack">
          <div class="photo-item"><img src="photo1.jpg" alt="Фото 1"></div>
          <div class="photo-item"><img src="photo2.jpg" alt="Фото 2"></div>
          <div class="photo-item"><img src="photo3.jpg" alt="Фото 3"></div>
          <div class="photo-item"><img src="photo4.jpg" alt="Фото 4"></div>
        </div>
      </div>
      <div class="photo-caption" id="photoCaption">Ты — самое дорогое, что у меня есть 💖</div>
      <div id="photoDots"></div>
    </div>
  </div>

  <div class="slide">
    <div class="slide-inner">
      <div class="snow-line">❄️ 🎄 ❄️</div>
      <div class="sign">От любимого дебила <span class="heart">💖</span></div>
    </div>
  </div>
</div>

<div id="dots"></div>
<div id="hint">→ Свайп вправо, чтобы листать →</div>

<script>
  const PASSWORD = "26.11.2026";
  const slider = document.getElementById("slider");
  const dotsWrap = document.getElementById("dots");
  const hint = document.getElementById("hint");
  const slides = Array.from(slider.querySelectorAll(".slide"));
  const total = slides.length;
  const bgm = document.getElementById("bgm");
  const pwdInput = document.getElementById("pwd");
  let index = 0;

  slides.forEach((s, i) => { s.style.left = (i * 100) + "vw"; });
  slides.forEach((_, i) => {
    const d = document.createElement("div");
    d.className = "dot" + (i === 0 ? " active" : "");
    dotsWrap.appendChild(d);
  });
  const dots = dotsWrap.querySelectorAll(".dot");

  const captions = [
    "Ты — самое дорогое, что у меня есть. Смешная, яркая, родная 💖",
    "Каждый момент с тобой — как кадр из лучшего фильма. Ты мне очень дорога 💕",
    "Ты прекрасна даже в мелочах. Люблю тебя всю, без остатка 💗",
    "Наши моменты — моё счастье. Ты любима и незаменима 💞"
  ];

  const photoTrack = document.getElementById("photoTrack");
  const photoCaption = document.getElementById("photoCaption");
  const photoDotsWrap = document.getElementById("photoDots");
  const photoCarousel = document.getElementById("photoCarousel");
  let photoIndex = 0;
  const photoTotal = captions.length;

  captions.forEach((_, i) => {
    const d = document.createElement("div");
    d.className = "pdot" + (i === 0 ? " active" : "");
    photoDotsWrap.appendChild(d);
  });
  const pdots = photoDotsWrap.querySelectorAll(".pdot");

  function goToPhoto(i) {
    photoIndex = (i + photoTotal) % photoTotal;
    photoTrack.style.transform = `translate3d(${-photoIndex * 100}%,0,0)`;
    pdots.forEach((d, k) => d.classList.toggle("active", k === photoIndex));
    photoCaption.textContent = captions[photoIndex];
  }
  goToPhoto(0);

  let pStartX = 0, pStartY = 0, pCurX = 0, pDrag = false, pAxis = null;
  function pStart(x, y) {
    pStartX = x; pStartY = y; pCurX = 0; pDrag = true; pAxis = null;
    photoTrack.style.transition = "none";
  }
  function pMove(x, y, e) {
    if (!pDrag) return;
    const dx = x - pStartX, dy = y - pStartY;
    if (!pAxis && (Math.abs(dx) > 8 || Math.abs(dy) > 8)) {
      pAxis = Math.abs(dx) > Math.abs(dy) ? "x" : "y";
    }
    if (pAxis === "x") {
      if (e && e.cancelable) e.preventDefault();
      pCurX = dx;
      photoTrack.style.transform = `translate3d(calc(${-photoIndex * 100}% + ${dx}px),0,0)`;
    }
  }
  function pEnd() {
    if (!pDrag) return;
    pDrag = false;
    photoTrack.style.transition = "";
    if (pAxis === "x") {
      const threshold = photoCarousel.clientWidth * 0.18;
      if (pCurX > threshold) goToPhoto(photoIndex - 1);
      else if (pCurX < -threshold) goToPhoto(photoIndex + 1);
      else goToPhoto(photoIndex);
    }
    pAxis = null;
  }

  photoCarousel.addEventListener("touchstart", e => {
    const t = e.touches[0]; pStart(t.clientX, t.clientY);
  }, { passive: true });
  photoCarousel.addEventListener("touchmove", e => {
    const t = e.touches[0]; pMove(t.clientX, t.clientY, e);
  }, { passive: false });
  photoCarousel.addEventListener("touchend", pEnd);
  photoCarousel.addEventListener("mousedown", e => pStart(e.clientX, e.clientY));
  window.addEventListener("mousemove", e => pMove(e.clientX, e.clientY, e));
  window.addEventListener("mouseup", pEnd);

  function goTo(i) {
    index = Math.max(0, Math.min(total - 1, i));
    slider.style.transform = `translate3d(${-index * 100}vw,0,0)`;
    dots.forEach((d, k) => d.classList.toggle("active", k === index));
    slides.forEach((s, k) => s.classList.toggle("active", k === index));
    hint.style.display = index === 0 ? "block" : "none";
    if (index === 3) { bgm.play().catch(() => {}); } else { bgm.pause(); }
    if (index === 5) { goToPhoto(0); }
  }

  let startX = 0, startY = 0, curX = 0, dragging = false, lockedAxis = null;
  function onStart(x, y) {
    startX = x; startY = y; curX = 0; dragging = true; lockedAxis = null;
    slider.classList.add("dragging");
  }
  function onMove(x, y, e) {
    if (!dragging) return;
    const dx = x - startX, dy = y - startY;
    if (!lockedAxis && (Math.abs(dx) > 8 || Math.abs(dy) > 8)) {
      lockedAxis = Math.abs(dx) > Math.abs(dy) ? "x" : "y";
    }
    if (lockedAxis === "x") {
      if (e && e.cancelable) e.preventDefault();
      curX = dx;
      const base = -index * window.innerWidth;
      slider.style.transform = `translate3d(${base + dx}px,0,0)`;
    }
  }
  function onEnd() {
    if (!dragging) return;
    dragging = false;
    slider.classList.remove("dragging");
    if (lockedAxis === "x") {
      const threshold = window.innerWidth * 0.18;
      if (curX > threshold) goTo(index - 1);
      else if (curX < -threshold) goTo(index + 1);
      else goTo(index);
    }
    lockedAxis = null;
  }

  slider.addEventListener("touchstart", e => {
    if (e.target.closest("#photoCarousel")) return;
    const t = e.touches[0]; onStart(t.clientX, t.clientY);
  }, { passive: true });
  slider.addEventListener("touchmove", e => {
    if (e.target.closest("#photoCarousel")) return;
    const t = e.touches[0]; onMove(t.clientX, t.clientY, e);
  }, { passive: false });
  slider.addEventListener("touchend", onEnd);
  slider.addEventListener("mousedown", e => {
    if (e.target.closest("#photoCarousel")) return;
    onStart(e.clientX, e.clientY);
  });
  window.addEventListener("mousemove", e => {
    if (e.target.closest && e.target.closest("#photoCarousel")) return;
    onMove(e.clientX, e.clientY, e);
  });
  window.addEventListener("mouseup", onEnd);

  window.addEventListener("keydown", e => {
    if (slider.style.display !== "block") return;
    if (e.key === "ArrowRight") goTo(index + 1);
    if (e.key === "ArrowLeft") goTo(index - 1);
  });

  pwdInput.addEventListener("input", () => {
    let digits = pwdInput.value.replace(/\D/g, "").slice(0, 8);
    let formatted = digits;
    if (digits.length > 4) {
      formatted = digits.slice(0, 2) + "." + digits.slice(2, 4) + "." + digits.slice(4);
    } else if (digits.length > 2) {
      formatted = digits.slice(0, 2) + "." + digits.slice(2);
    }
    pwdInput.value = formatted;
  });
  pwdInput.addEventListener("keypress", e => {
    if (e.key === "." || e.key === ",") e.preventDefault();
  });

  function unlock() {
    const input = pwdInput.value.trim();
    const err = document.getElementById("err");
    const lock = document.getElementById("lock");
    if (input === PASSWORD) {
      err.textContent = "";
      lock.style.display = "none";
      slider.style.display = "block";
      dotsWrap.style.display = "flex";
      hint.style.display = "block";
      goTo(0);
    } else {
      err.textContent = "Неверная дата 🙈 Попробуй ещё раз";
      lock.querySelector(".box").classList.remove("shake");
      void lock.offsetWidth;
      lock.querySelector(".box").classList.add("shake");
    }
  }

  pwdInput.addEventListener("keydown", e => {
    if (e.key === "Enter") unlock();
  });

  function createSnow() {
    const flake = document.createElement("div");
    flake.className = "snowflake";
    flake.textContent = "❄";
    flake.style.left = Math.random() * 100 + "vw";
    flake.style.fontSize = (Math.random() * 16 + 10) + "px";
    flake.style.animationDuration = (Math.random() * 5 + 6) + "s";
    flake.style.opacity = Math.random() * 0.6 + 0.3;
    document.body.appendChild(flake);
    setTimeout(() => flake.remove(), 12000);
  }
  setInterval(createSnow, 300);
</script>
</body>
</html>
