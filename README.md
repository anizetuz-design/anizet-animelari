# anizet-animelari  # 🎬 ANIZET KINO

Email + Parol login  
Premium kino tizimi  
Admin panel orqali kino qo‘shish  
Frontend HTML/CSS/JS

## Ishga tushirish
1. GitHub’ga yuklang
2. Vercel bilan deploy qiling
3. `login.html` → foydalanuvchi kiradi
4. `admin.html` → admin panel <!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>ANIZET KINO</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<h1>🎬 ANIZET KINO</h1>

<a href="login.html">🔐 Kirish</a>
<a href="admin.html">🛠️ Admin</a>

<div id="kinoList"></div>

<script src="script.js"></script>
</body>
</html> <!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Kirish</title>
</head>
<body>

<h2>Kirish / Ro‘yxatdan o‘tish</h2>

<input id="email" type="email" placeholder="Email">
<input id="parol" type="password" placeholder="Parol">

<button onclick="register()">Ro‘yxatdan o‘tish</button>
<button onclick="login()">Kirish</button>

<p id="xabar"></p>

<script type="module" src="auth.js"></script>
</body>
</html>![IMG_20251223_220119_585](https://github.com/user-attachments/assets/99fca3ce-25ce-4e57-a4a0-3840c2e1ae86)
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Admin Panel</title>
</head>
<body>

<h2>Admin Panel</h2>

<input id="nomi" placeholder="Kino nomi">
<input id="janr" placeholder="Janr">
<input id="link" placeholder="Kino link">

<label>
  <input type="checkbox" id="premium"> Premium
</label>

<button onclick="qo‘sh()">Qo‘shish</button>

<script src="admin.js"></script>
</body>
</html> body {
  background: #000;
  color: #fff;
  font-family: Arial, sans-serif;
  text-align: center;
}

a {
  display: inline-block;
  margin: 10px;
  color: #0af;
  text-decoration: none;
  font-size: 18px;
}

#kinoList .kino {
  border: 1px solid #444;
  padding: 10px;
  margin: 10px;
  background: #111;
} let kinolar = JSON.parse(localStorage.getItem("kinolar")) || [];

const kinoList = document.getElementById("kinoList");

function chizish() {
  kinoList.innerHTML = "";
  kinolar.forEach(k => {
    kinoList.innerHTML += `
      <div class="kino">
        <h3>${k.nomi}</h3>
        <p>Janr: ${k.janr}</p>
        ${
          k.premium 
          ? `<button onclick="alert('Bu premium kino. Login qiling!')">🔒 Premium</button>`
          : `<a href="${k.link}" target="_blank">▶ Tomosha</a>`
        }
      </div>
    `;
  });
}

chizish(); let kinolar = JSON.parse(localStorage.getItem("kinolar")) || [];

function qo‘sh() {
  kinolar.push({
    nomi: nomi.value,
    janr: janr.value,
    link: link.value,
    premium: premium.checked
  });

  localStorage.setItem("kinolar", JSON.stringify(kinolar));
  alert("Kino qo‘shildi!");
} function register(){
  alert("Ro‘yxatdan o‘tish - bu joy server talab qiladi.");
}

function login(){
  alert("Login - bu joy server talab qiladi.");
}
