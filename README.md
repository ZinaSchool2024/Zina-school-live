
<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ZINA SCHOOL LIVE</title>
<style>
body{font-family:Arial;background:#eef2f7;margin:0;color:#183153}
header{background:#123b65;color:white;text-align:center;padding:22px}
main{max-width:500px;margin:25px auto;padding:15px}
.card{background:white;padding:22px;border-radius:12px;margin-bottom:15px;box-shadow:0 2px 8px #ddd}
input,button{width:100%;padding:13px;margin:8px 0;box-sizing:border-box;border-radius:7px}
input{border:1px solid #bbb}
button{background:#123b65;color:white;border:0;font-size:16px}
.hidden{display:none}
</style>
</head>
<body>
<header>
<h2>ZINA SCHOOL LIVE</h2>
<p>ZINA PRIMARY SCHOOL</p>
<p>Bariadi Mji - Simiyu</p>
</header>
<main>
<div class="card" id="login">
<h3>Ingia kwenye mfumo</h3>
<input id="email" type="email" placeholder="Barua pepe">
<input id="password" type="password" placeholder="Password">
<button onclick="loginUser()">INGIA</button>
<p id="message"></p>
</div>
<div class="card hidden" id="dashboard">
<h3>Karibu ZINA SCHOOL LIVE</h3>
<p id="user"></p>
<h4>Huduma za shule</h4>
<p>Maazimio</p>
<p>Maandalio</p>
<p>Shajara za Walimu</p>
<p>Class Journal</p>
<p>Scheme of Work</p>
<p>Record of Work</p>
<p>Ripoti za Shule</p>
<button onclick="logoutUser()">Toka</button>
</div>
</main>
<script type="module">
import { createClient } from
'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';

const SUPABASE_URL = 'https://ofblyfchsumjfwifjksw.supabase.co/rest/v1/';
const SUPABASE_KEY = 'sb_publishable_SBY_5StXRh1CeJzTWMbhyQ_g_1DuGDk';

const db = createClient(SUPABASE_URL, SUPABASE_KEY);

window.loginUser = async function(){
 const email = document.getElementById('email').value;
 const password = document.getElementById('password').value;
 const msg = document.getElementById('message');
 msg.textContent = 'Inaingia...';
 const {data,error} = await db.auth.signInWithPassword({email,password});
 if(error){
   msg.textContent = 'Imeshindikana kuingia. Hakiki email na password.';
   return;
 }
 document.getElementById('login').classList.add('hidden');
 document.getElementById('dashboard').classList.remove('hidden');
 document.getElementById('user').textContent = data.user.email;
};

window.logoutUser = async function(){
 await db.auth.signOut();
 document.getElementById('dashboard').classList.add('hidden');
 document.getElementById('login').classList.remove('hidden');
};
</script>
</body>
</html>
