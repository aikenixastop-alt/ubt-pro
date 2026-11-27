# ubt-pro.
<!DOCTYPE html>

<html lang="kk">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ҰБТ PRO — Болашағыңды бүгін баста</title>

<link rel="preconnect" href="https://fonts.googleapis.com">

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>

:root {

  --green: #174c3b;

  --green-light: #eaf2ed;

  --text: #17231e;

  --muted: #89938d;

  --bg: #f7f9f7;

  --white: #ffffff;

  --border: #e8ede9;

}

* {

  margin: 0;

  padding: 0;

  box-sizing: border-box;

}

body {

  font-family: 'Inter', sans-serif;

  background: var(--bg);

  color: var(--text);

}

button {

  font-family: inherit;

  cursor: pointer;

  border: none;

}

.container {

  max-width: 1180px;

  margin: auto;

  padding: 0 28px;

}

/* NAVIGATION */

header {

  background: rgba(255,255,255,0.9);

  border-bottom: 1px solid var(--border);

  position: sticky;

  top: 0;

  z-index: 10;

  backdrop-filter: blur(15px);

}

.nav {

  height: 76px;

  display: flex;

  align-items: center;

  justify-content: space-between;

}

.logo {

  font-size: 23px;

  font-weight: 800;

  color: var(--green);

  letter-spacing: -1px;

}

.logo span {

  color: #a2b7a9;

}

.nav-links {

  display: flex;

  gap: 32px;

}

.nav-links a {

  color: #65716a;

  text-decoration: none;

  font-size: 13px;

  font-weight: 600;

}

.nav-links a:hover {

  color: var(--green);

}

.profile {

  background: var(--green-light);

  color: var(--green);

  padding: 11px 17px;

  border-radius: 12px;

  font-size: 13px;

  font-weight: 700;

}

/* HERO */

.hero {

  padding: 75px 0 55px;

  display: grid;

  grid-template-columns: 1.2fr 0.8fr;

  gap: 50px;

  align-items: center;

}

.tag {

  display: inline-block;

  background: var(--green-light);

  color: var(--green);

  padding: 9px 14px;

  border-radius: 30px;

  font-size: 11px;

  font-weight: 700;

  letter-spacing: 1px;

  margin-bottom: 23px;

}

.hero h1 {

  font-size: clamp(36px, 5vw, 57px);

  line-height: 1.12;

  letter-spacing: -2.8px;

  max-width: 620px;

}

.hero h1 span {

  color: var(--green);

}

.hero p {

  color: var(--muted);

  font-size: 15px;

  line-height: 1.8;

  max-width: 480px;

  margin-top: 22px;

}

.primary-btn {

  background: var(--green);

  color: white;

  padding: 16px 25px;

  border-radius: 12px;

  font-size: 14px;

  font-weight: 700;

  margin-top: 28px;

  transition: 0.2s;

}

.primary-btn:hover {

  background: #0d382b;

  transform: translateY(-2px);

}

.hero-card {

  background: var(--green);

  color: white;

  padding: 35px;

  border-radius: 25px;

  min-height: 280px;

  position: relative;

  overflow: hidden;

}

.hero-card::after {

  content: "";

  position: absolute;

  width: 230px;

  height: 230px;

  border: 1px solid rgba(255,255,255,0.15);

  border-radius: 50%;

  right: -55px;

  bottom: -90px;

}

.hero-card small {

  color: #b9d1c3;

  font-size: 12px;

}

.hero-card h2 {

  font-size: 43px;

  margin-top: 24px;

  letter-spacing: -2px;

}

.hero-card p {

  color: #c3d5cb;

  font-size: 13px;

  margin-top: 8px;

}

/* SECTION */

.section {

  padding: 45px 0;

}

.section-heading {

  display: flex;

  justify-content: space-between;

  align-items: end;

  margin-bottom: 25px;

}

.section-heading h2 {

  font-size: 25px;

  letter-spacing: -1px;

}

.section-heading p {

  color: var(--muted);

  font-size: 13px;

  margin-top: 8px;

}

/* SUBJECTS */

.subject-grid {

  display: grid;

  grid-template-columns: repeat(3, 1fr);

  gap: 16px;

}

.subject {

  background: white;

  border: 1px solid var(--border);

  border-radius: 18px;

  padding: 23px;

  transition: 0.2s;

}

.subject:hover {

  transform: translateY(-4px);

  border-color: #a9c2b2;

  box-shadow: 0 12px 30px rgba(25,60,40,0.06);

}

.subject-icon {

  width: 43px;

  height: 43px;

  background: var(--green-light);

  border-radius: 13px;

  display: grid;

  place-items: center;

  font-size: 20px;

  margin-bottom: 18px;

}

.subject h3 {

  font-size: 16px;

  margin-bottom: 8px;

}

.subject p {

  font-size: 12px;

  color: var(--muted);

}

.subject-bottom {

  display: flex;

  justify-content: space-between;

  align-items: center;

  margin-top: 24px;

}

.subject-bottom span {

  font-size: 12px;

  color: var(--muted);

}

.subject-bottom button {

  background: var(--green-light);

  color: var(--green);

  padding: 9px 13px;

  border-radius: 9px;

  font-size: 11px;

  font-weight: 700;

}

/* PROGRESS */

.progress-card {

  background: white;

  border: 1px solid var(--border);

  border-radius: 20px;

  padding: 28px;

  display: grid;

  grid-template-columns: 1fr 1fr;

  gap: 30px;

}

.progress-number {

  font-size: 38px;

  font-weight: 800;

  color: var(--green);

  margin: 12px 0;

}

.progress-label {

  font-size: 12px;

  color: var(--muted);

}

.progress-track {

  height: 8px;

  background: #edf1ed;

  border-radius: 10px;

  overflow: hidden;

  margin-top: 17px;

}

.progress-fill {

  height: 100%;

  width: 37%;

  background: var(--green);

  border-radius: 10px;

}

.stats {

  display: grid;

  grid-template-columns: repeat(2, 1fr);

  gap: 12px;

}

.stat {

  background: #f7f9f7;

  padding: 17px;

  border-radius: 13px;

}

.stat strong {

  display: block;

  font-size: 23px;

  color: var(--green);

}

.stat span {

  font-size: 11px;

  color: var(--muted);

}

/* FOOTER */

footer {

  border-top: 1px solid var(--border);

  margin-top: 60px;

  padding: 30px 0;

  color: var(--muted);

  font-size: 12px;

  text-align: center;

}

@media (max-width: 750px) {

  .container {

    padding: 0 18px;

  }

  .nav-links {

    display: none;

  }

  .hero {

    grid-template-columns: 1fr;

    padding-top: 45px;

    gap: 30px;

  }

  .hero h1 {

    font-size: 39px;

  }

  .subject-grid {

    grid-template-columns: 1fr;

  }

  .progress-card {

    grid-template-columns: 1fr;

  }

  .section-heading h2 {

    font-size: 21px;

  }

}

</style>

</head>

<body>

<header>

  <div class="container nav">

    <div class="logo">ҰБТ <span>PRO.</span></div>

    <nav class="nav-links">

      <a href="#home">Басты бет</a>

      <a href="#subjects">Пәндер</a>

      <a href="#progress">Менің нәтижем</a>

    </nav>

    <div class="profile">Менің профилім</div>

  </div>

</header>

<main class="container">

<section class="hero" id="home">

  <div>

    <div class="tag">2027 ҰБТ · ДАЙЫНДЫҚ ПЛАТФОРМАСЫ</div>

    <h1>

      Үлкен мақсатқа

      <span>күн сайын</span>

      бір қадам.

    </h1>

    <p>

      ҰБТ-ға жүйелі дайындал. Біліміңді тексер,

      әлсіз тақырыптарыңды анықта және нәтижелеріңді бақыла.

    </p>

    <button class="primary-btn" onclick="document.getElementById('subjects').scrollIntoView({behavior:'smooth'})">

      Дайындықты бастау →

    </button>

  </div>

  <div class="hero-card">

    <small>СЕНІҢ МАҚСАТЫҢ</small>

    <h2>140 / 140</h2>

    <p>Әрбір дұрыс жауап — мақсатыңа жақындай түсу.</p>

  </div>

</section>

<section class="section" id="subjects">

  <div class="section-heading">

    <div>

      <h2>Пәндер бойынша дайындық</h2>

      <p>Өзіңе қажетті пәнді таңдап, тестті баста.</p>

    </div>

  </div>

  <div class="subject-grid">

    <div class="subject">

      <div class="subject-icon">📜</div>

      <h3>Қазақстан тарихы</h3>

      <p>Негізгі даталар, тұлғалар және тарихи оқиғалар.</p>

      <div class="subject-bottom">

        <span>20 сұрақ</span>

        <button onclick="startSubject('Қазақстан тарихы')">Бастау →</button>

      </div>

    </div>

    <div class="subject">

      <div class="subject-icon">📖</div>

      <h3>Оқу сауаттылығы</h3>

      <p>Мәтінді талдау және ақпаратты түсіну.</p>

      <div class="subject-bottom">

        <span>10 сұрақ</span>

        <button onclick="startSubject('Оқу сауаттылығы')">Бастау →</button>

      </div>

    </div>

    <div class="subject">

      <div class="subject-icon">🧠</div>

      <h3>Математикалық сауаттылық</h3>

      <p>Логика, пайыз, ықтималдық және есептер.</p>

      <div class="subject-bottom">

        <span>10 сұрақ</span>

        <button onclick="startSubject('Математикалық сауаттылық')">Бастау →</button>

      </div>

    </div>

    <div class="subject">

      <div class="subject-icon">🌍</div>

      <h3>География</h3>

      <p>Физикалық, экономикалық және дүниежүзі географиясы.</p>

      <div class="subject-bottom">

        <span>40 сұрақ</span>

        <button onclick="startSubject('География')">Бастау →</button>

      </div>

    </div>

    <div class="subject">

      <div class="subject-icon">➗</div>

      <h3>Математика</h3>

      <p>Алгебра, геометрия және күрделі есептер.</p>

      <div class="subject-bottom">

        <span>40 сұрақ</span>

        <button onclick="startSubject('Математика')">Бастау →</button>

      </div>

    </div>

  </div>

</section>

<section class="section" id="progress">

  <div class="section-heading">

    <div>

      <h2>Менің прогресім</h2>

      <p>Дайындық барысындағы жеке көрсеткіштерің.</p>

    </div>

  </div>

  <div class="progress-card">

    <div>

      <span class="progress-label">Соңғы нәтиже</span>

      <div class="progress-number">— / 140</div>

      <span class="progress-label">Алғашқы тестті тапсырғаннан кейін нәтижең осында шығады.</span>

      <div class="progress-track">

        <div class="progress-fill"></div>

      </div>

    </div>

    <div class="stats">

      <div class="stat">

        <strong>0</strong>

        <span>Тапсырылған тест</span>

      </div>

      <div class="stat">

        <strong>0%</strong>

        <span>Орташа нәтиже</span>

      </div>

      <div class="stat">

        <strong>—</strong>

        <span>Күшті тақырып</span>

      </div>

      <div class="stat">

        <strong>—</strong>

        <span>Әлсіз тақырып</span>

      </div>

    </div>

  </div>

</section>

</main>

<footer>

  ҰБТ PRO © 2026 · Біліміңе инвестиция жаса.

</footer>

<script>

function startSubject(subject) {

  alert(subject + ' пәні бойынша тест бөлімі әзірленуде.');
}

</script>

</body>

</html>