<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Unigram</title>

<!-- Fonte moderna -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #f5f6fa;
  --card: #ffffff;
  --primary: #6366f1;
  --text: #1f2937;
  --muted: #6b7280;
}

* {
  box-sizing: border-box;
  font-family: 'Inter', sans-serif;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
}

/* HEADER */
header {
  position: fixed;
  top: 0;
  width: 100%;
  background: var(--card);
  border-bottom: 1px solid #e5e7eb;
  padding: 14px;
  text-align: center;
  font-weight: 700;
  font-size: 18px;
  z-index: 10;
}

/* TELAS */
.screen {
  display: none;
  padding: 80px 12px 90px;
}

.active {
  display: block;
}

/* LOGIN */
.login-box {
  max-width: 320px;
  margin: 120px auto;
  background: var(--card);
  padding: 25px;
  border-radius: 18px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.06);
  text-align: center;
}

.login-box h2 {
  margin-bottom: 10px;
}

.login-box p {
  color: var(--muted);
  font-size: 14px;
  margin-bottom: 20px;
}

input, textarea {
  width: 100%;
  padding: 12px;
  border-radius: 12px;
  border: 1px solid #e5e7eb;
  margin-bottom: 12px;
  font-size: 14px;
}

button {
  width: 100%;
  padding: 12px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 12px;
  font-size: 15px;
  cursor: pointer;
}

/* POSTS */
.post {
  background: var(--card);
  margin-bottom: 16px;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 6px 20px rgba(0,0,0,0.05);
}

.post-header {
  padding: 12px;
  font-weight: 600;
}

.post img {
  width: 100%;
  display: block;
}

.post p {
  padding: 12px;
  margin: 0;
  color: var(--muted);
}

/* PERFIL */
.profile {
  background: var(--card);
  padding: 24px;
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 6px 20px rgba(0,0,0,0.05);
}

.profile img {
  width: 110px;
  height: 110px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 10px;
}

/* MENU */
nav {
  position: fixed;
  bottom: 0;
  width: 100%;
  background: var(--card);
  border-top: 1px solid #e5e7eb;
  display: flex;
  justify-content: space-around;
  padding: 10px 0;
}

nav button {
  background: none;
  border: none;
  font-size: 22px;
  cursor: pointer;
}
</style>
</head>

<body>

<header>Unigram</header>

<!-- LOGIN -->
<div id="login" class="screen active">
  <div class="login-box">
    <h2>Unigram</h2>
    <p>Conectando o mundo 🌍</p>
    <input id="user" placeholder="Nome de usuário">
    <button onclick="login()">Entrar</button>
  </div>
</div>

<!-- FEED -->
<div id="feed" class="screen">
  <div id="posts"></div>
</div>

<!-- NOVO POST -->
<div id="newPost" class="screen">
  <div class="login-box">
    <h3>Novo Post</h3>
    <textarea id="caption" placeholder="O que você quer compartilhar?"></textarea>
    <button onclick="addPost()">Publicar</button>
  </div>
</div>

<!-- PERFIL -->
<div id="profile" class="screen">
  <div class="profile">
    <img src="https://picsum.photos/200">
    <h2 id="profileName">@usuario</h2>
    <p style="color:var(--muted)">Criador Unigram 🌍</p>
  </div>
</div>

<!-- MENU -->
<nav>
  <button onclick="showScreen('feed')">🏠</button>
  <button onclick="showScreen('newPost')">➕</button>
  <button onclick="showScreen('profile')">👤</button>
</nav>

<script>
let currentUser = "";
let posts = [
  { user: "@brasil 🇧🇷", img: "https://picsum.photos/500", text: "Bem-vindo ao Unigram 🚀" },
  { user: "@usa 🇺🇸", img: "https://picsum.photos/501", text: "Hello Unigram 🌎" }
];

function login() {
  currentUser = document.getElementById("user").value;
  if (!currentUser) return alert("Digite um nome");
  document.getElementById("profileName").innerText = "@" + currentUser;
  showScreen("feed");
  renderPosts();
}

function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}

function renderPosts() {
  const feed = document.getElementById("posts");
  feed.innerHTML = "";
  posts.forEach(p => {
    feed.innerHTML += `
      <div class="post">
        <div class="post-header">${p.user}</div>
        <img src="${p.img}">
        <p>${p.text}</p>
      </div>
    `;
  });
}

function addPost() {
  const text = document.getElementById("caption").value;
  if (!text) return;
  posts.unshift({
    user: "@" + currentUser,
    img: "https://picsum.photos/50" + Math.floor(Math.random()*10),
    text
  });
  document.getElementById("caption").value = "";
  showScreen("feed");
  renderPosts();
}
</script>

</body>
</html>
