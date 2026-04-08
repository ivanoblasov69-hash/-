<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Центр Решений</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Inter',sans-serif;}
body{background:#f4f7fb;}
header{background:linear-gradient(135deg,#4f46e5,#06b6d4);color:white;padding:20px;position:relative;}
header h1{text-align:center;font-size:28px;}
header p{text-align:center;font-weight:400;}
.login{position:absolute;top:20px;right:20px;}
.login button{margin-left:10px;padding:8px 15px;border-radius:20px;border:none;cursor:pointer;font-weight:600;transition:0.3s;color:white;background:rgba(255,255,255,0.2);}
.login button:hover{background:white;color:#4f46e5;}
nav{background:white;box-shadow:0 3px 10px rgba(0,0,0,0.05);padding:15px;text-align:center;}
nav button{background:none;border:none;margin:0 15px;font-size:16px;cursor:pointer;color:#555;font-weight:600;}
nav button:hover{color:#4f46e5;}
.section{display:none;padding:40px 20px;max-width:1000px;margin:auto;}
.active{display:block;}
.card{background:white;padding:25px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,0.05);margin-bottom:25px;transition:0.3s;}
.card:hover{transform:translateY(-5px);}
button.main{background:linear-gradient(135deg,#4f46e5,#06b6d4);color:white;border:none;padding:12px 25px;border-radius:25px;cursor:pointer;font-size:15px;}
button.main:hover{opacity:0.9;}
input,textarea{width:100%;padding:12px;margin:10px 0;border-radius:8px;border:1px solid #ddd;}
footer{text-align:center;padding:20px;color:#777;}
ul{list-style:none;padding-left:0;}
li{padding:5px 0;font-weight:500;}
</style>
</head>
<body>

<header>
<div class="login">
<button onclick="show('owner_login')">Вход владельца</button>
<button onclick="show('master_login')">Вход мастера</button>
</div>
<h1>Центр Решений</h1>
<p>Профессиональная помощь и решения</p>
</header>

<nav>
<button onclick="show('home')">Главная</button>
<button onclick="show('services')">Услуги</button>
<button onclick="show('contacts')">Контакты</button>
</nav>

<!-- Главные секции -->
<div id="home" class="section active">
<div class="card">
<h2>Добро пожаловать</h2>
<p>Центр Решений — помощь в решении задач, ремонте и консультациях</p>
</div>
<div class="card">
<h2>Почему выбирают нас</h2>
<ul>
<li>✔ Быстро</li>
<li>✔ Надежно</li>
<li>✔ Доступно</li>
</ul>
</div>
</div>

<div id="services" class="section">
<div class="card">
<h2>Наши услуги</h2>
<ul>
<li>Ремонт техники</li>
<li>Консультации</li>
<li>Помощь онлайн</li>
</ul>
<br>
<button class="main" onclick="show('request')">Оставить заявку</button>
</div>
</div>

<div id="contacts" class="section">
<div class="card">
<h2>Контакты</h2>
<p>📞 Телефон: +79686872673</p>
<p>📍 Онлайн поддержка 24/7</p>
</div>
</div>

<div id="request" class="section">
<div class="card">
<h2>Оставить заявку</h2>
<input id="request_name" placeholder="Ваше имя">
<input id="request_phone" placeholder="Телефон">
<textarea id="request_desc" placeholder="Опишите проблему"></textarea>
<button class="main" onclick="addRequest()">Отправить</button>
</div>
</div>

<!-- Вход владельца -->
<div id="owner_login" class="section">
<div class="card">
<h2>Вход владельца</h2>
<input id="owner_pass" type="password" placeholder="Пароль">
<button class="main" onclick="loginOwner()">Войти</button>
</div>
</div>

<!-- Кабинет владельца -->
<div id="owner_dashboard" class="section">
<h1 style="text-align:center;color:#4f46e5;">Личный кабинет владельца</h1>
<div class="card">
<h2>Добавить мастера</h2>
<input id="master_name" placeholder="Имя мастера">
<button class="main" onclick="addMaster()">Добавить</button>
</div>
<div class="card">
<h2>Список мастеров</h2>
<ul id="master_list"></ul>
</div>
<div class="card">
<h2>Заявки</h2>
<ul id="requests_owner"></ul>
</div>
</div>

<!-- Вход мастера -->
<div id="master_login" class="section">
<div class="card">
<h2>Вход мастера</h2>

<!DOCTYPE html>
<html>
<head>
<title>Вход Владелец</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body{font-family:'Inter',sans-serif;background:#f4f7fb;padding:50px;}
.card{max-width:400px;margin:auto;background:white;padding:25px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,0.05);}
h2{text-align:center;color:#4f46e5;margin-bottom:20px;}
input{width:100%;padding:12px;margin:10px 0;border-radius:8px;border:1px solid #ddd;}
button.main{width:100%;background:linear-gradient(135deg,#4f46e5,#06b6d4);color:white;border:none;padding:12px;border-radius:25px;cursor:pointer;font-size:15px;}
button.main:hover{opacity:0.9;}
</style>
</head>
<body>
<div class="card">
<h2>Вход Владелец</h2>
<input id="owner_pass" type="password" placeholder="Пароль">
<button class="main" onclick="login()">Войти</button>
</div>

<script>
function login(){
let pass=document.getElementById('owner_pass').value;
if(pass==='owner123'){ // пароль владельца
window.location.href='owner.html';
}else{
alert('Неверный пароль');
}
</script>
</body>
</html>
 
<!DOCTYPE html>
<html>
<head>
<title>Вход Мастер</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body{font-family:'Inter',sans-serif;background:#f4f7fb;padding:50px;}
.card{max-width:400px;margin:auto;background:white;padding:25px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,0.05);}
h2{text-align:center;color:#06b6d4;margin-bottom:20px;}
input{width:100%;padding:12px;margin:10px 0;border-radius:8px;border:1px solid #ddd;}
button.main{width:100%;background:linear-gradient(135deg,#4f46e5,#06b6d4);color:white;border:none;padding:12px;border-radius:25px;cursor:pointer;font-size:15px;}
button.main:hover{opacity:0.9;}
</style>
</head>
<body>
<div class="card">
<h2>Вход Мастер</h2>
<input id="master_pass" type="password" placeholder="Пароль">
<button class="main" onclick="login()">Войти</button>
</div>

<script>
function login(){
let pass=document.getElementById('master_pass').value;
if(pass==='master123'){ // пароль мастера
window.location.href='master.html';
}else{
alert('Неверный пароль');
}
</script>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Личный кабинет владельца</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body{font-family:'Inter',sans-serif;padding:20px;background:#f4f7fb;}
h1{text-align:center;color:#4f46e5;}
.card{background:white;padding:25px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,0.05);margin-bottom:25px;transition:0.3s;}
.card:hover{transform:translateY(-5px);}
input{width:100%;padding:12px;margin:10px 0;border-radius:8px;border:1px solid #ddd;}
button.main{background:linear-gradient(135deg,#4f46e5,#06b6d4);color:white;border:none;padding:12px 25px;border-radius:25px;cursor:pointer;font-size:15px;}
button.main:hover{opacity:0.9;}
ul{list-style:none;padding-left:0;}
li{padding:5px 0;font-weight:500;}
</style>
</head>
<body>
<h1>Личный кабинет владельца</h1>

<div class="card">
<h2>Добавить мастера</h2>
<input id="name" placeholder="Имя мастера">
<button class="main" onclick="add()">Добавить</button>
</div>

<div class="card">
<h2>Список мастеров</h2>
<ul id="list"></ul>
</div>

<div class="card">
<h2>Заявки</h2>
<ul id="requests"></ul>
</div>

<script>
function add(){
let name=document.getElementById('name').value;
if(name.trim()===''){alert('Введите имя мастера');return;}
let li=document.createElement('li');
li.textContent=name;
document.getElementById('list').appendChild(li);
document.getElementById('name').value='';
}

// Загрузка заявок из localStorage
let requests=JSON.parse(localStorage.getItem('requests')||"[]");
let reqList=document.getElementById('requests');
requests.forEach(r=>{
let li=document.createElement('li');
li.textContent=`${r.name} | ${r.phone} | ${r.desc}`;
reqList.appendChild(li);
});
</script>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Личный кабинет мастера</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body{font-family:'Inter',sans-serif;padding:20px;background:#f4f7fb;}
h1{text-align:center;color:#06b6d4;}
.card{background:white;padding:25px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,0.05);margin-bottom:25px;transition:0.3s;}
.card:hover{transform:translateY(-5px);}
ul{list-style:none;padding-left:0;}
li{padding:5px 0;font-weight:500;}
</style>
</head>
<body>
<h1>Личный кабинет мастера</h1>

<div class="card">
<h2>Мои заявки</h2>
<ul id="requests"></ul>
</div>

<script>
let requests=JSON.parse(localStorage.getItem('requests')||"[]");
let reqList=document.getElementById('requests');
requests.forEach(r=>{
let li=document.createElement('li');
li.textContent=`${r.name} | ${r.phone} | ${r.desc}`;
reqList.appendChild(li);
});
</script>
</body>
</html>
