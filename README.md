# gold-casino
GOLD CASINO - Telegram Mini app

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GOLD CASINO</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090909;color:#f8e7b0;font-family:Arial,sans-serif}
header{padding:22px 18px;background:#15120b;border-bottom:1px solid #9c762d;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:23px;font-weight:900;color:#e9bd55;letter-spacing:2px}
.balance{background:#29200e;border:1px solid #b78b36;border-radius:12px;padding:10px;color:#ffd978}
main{padding:18px;max-width:600px;margin:auto}
h2{color:#eac15e}
.card{background:linear-gradient(145deg,#211b10,#100e09);border:1px solid #75551f;border-radius:17px;padding:18px;margin:15px 0}
.wheel{font-size:70px;text-align:center;padding:22px}
button{background:linear-gradient(135deg,#f6d77c,#a87520);border:0;border-radius:11px;padding:14px;color:#171006;font-weight:900;font-size:16px;width:100%;margin-top:12px}
button:disabled{opacity:.5}
input{width:100%;padding:14px;border-radius:9px;background:#090909;border:1px solid #8e6a2c;color:white;font-size:17px;margin-top:10px}
nav{display:flex;gap:7px;position:sticky;bottom:0;background:#100e09;padding:10px}
nav button{font-size:12px;padding:12px 4px;margin:0}
.item{padding:10px;border-bottom:1px solid #49391e}
.small{color:#b6a77f;font-size:13px}
#message{min-height:24px;text-align:center;margin-top:12px;color:#ffdc81}
</style>
</head>
<body>
<header>
<div class="logo">👑 GOLD CASINO</div>
<div class="balance">🪙 <span id="balance">1000</span></div>
</header>
<main>
<section id="home">
<div class="card">
<h2>Добро пожаловать!</h2>
<p>Золото любит смелых. Испытай удачу!</p>
<p class="small">Игровые монеты виртуальные. Без денежных ставок и вывода средств.</p>
</div>
<div class="card">
<h2>🎰 РУЛЕТКА</h2>
<div class="wheel" id="wheel">🎡</div>
<p>Ставка: 100 монет</p>
<button onclick="spin()">КРУТИТЬ РУЛЕТКУ</button>
<div id="message"></div>
</div>
</section>
<section id="upgrade" hidden>
<div class="card">
<h2>⚡ АПГРЕЙДЕР</h2>
<p>Попробуй улучшить свой предмет!</p>
<div class="wheel">🔫 ➜ 💎</div>
<label>Стоимость попытки:</label>
<input id="upgradeCost" type="number" value="100" min="10">
<p class="small">Шанс успеха — 45%. При успехе получишь x2 от ставки.</p>
<button onclick="upgrade()">УЛУЧШИТЬ</button>
<div id="upgradeMessage"></div>
</div>
</section>
<section id="inventory" hidden>
<div class="card">
<h2>🎒 ИНВЕНТАРЬ</h2>
<div id="items">Пока пусто</div>
</div>
</section>
</main>
<nav>
<button onclick="show('home')">🎰 Игра</button>
<button onclick="show('upgrade')">⚡ Апгрейд</button>
<button onclick="show('inventory')">🎒 Инвентарь</button>
</nav>
<script>
const tg=window.Telegram?.WebApp;
tg?.ready();
tg?.expand();

let balance=1000;
let items=[];
let busy=false;

function update(){
 document.getElementById('balance').textContent=balance;
 document.getElementById('items').innerHTML=items.length
 ?items.map(x=>'<div class="item">💎 '+x+'</div>').join('')
 :'Пока пусто';
}
function show(id){
 ['home','upgrade','inventory'].forEach(x=>{
 document.getElementById(x).hidden=x!==id;
 });
}
function spin(){
 if(busy)return;
 if(balance<100){msg('Недостаточно монет');return}
 busy=true;
 balance-=100;update();
 const wheel=document.getElementById('wheel');
 wheel.textContent='🎡';
 let count=0;
 const timer=setInterval(()=>{
 wheel.textContent=['🎰','💰','7️⃣','👑','💎'][Math.floor(Math.random()*5)];
 count++;
 if(count>=15){
 clearInterval(timer);
 const win=Math.random()<0.4;
 if(win){
 balance+=250;
 msg('🎉 Победа! Ты выиграл 250 монет!');
 }else msg('Не повезло! Попробуй ещё раз.');
 update();busy=false;
 }
 },120);
}
function msg(t){document.getElementById('message').textContent=t}
function upgrade(){
 const cost=Math.floor(Number(document.getElementById('upgradeCost').value));
 const out=document.getElementById('upgradeMessage');
 if(!Number.isFinite(cost)||cost<10){out.textContent='Минимум 10 монет';return}
 if(balance<cost){out.textContent='Недостаточно монет';return}
 balance-=cost;
 if(Math.random()<0.45){
 balance+=cost*2;
 items.push('Золотой предмет');
 out.textContent='🔥 УСПЕХ! Баланс увеличен вдвое!';
 }else out.textContent='Попытка не удалась. Попробуй ещё!';
 update();
}
update();
</script>
</body>
</html>
