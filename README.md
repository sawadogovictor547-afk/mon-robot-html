<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ALERTE - 1WIN</title>

<style>
body{margin:0;font-family:Arial,sans-serif;background:radial-gradient(circle at top,#0d1b3d,#050b1f);display:flex;justify-content:center;align-items:center;height:100vh;color:white;}
.container{position:relative;width:90%;max-width:500px;padding:40px 25px;border-radius:25px;text-align:center;background:rgba(10,20,60,0.85);backdrop-filter:blur(10px);overflow:hidden;}
.container::before{content:"";position:absolute;inset:0;border-radius:25px;padding:3px;background:linear-gradient(45deg,#00c3ff,#ff6a00,#00c3ff);background-size:400%;animation:animateBorder 6s linear infinite;-webkit-mask:linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);-webkit-mask-composite:xor;mask-composite:exclude;pointer-events:none;}
@keyframes animateBorder{0%{background-position:0%}100%{background-position:400%}}
.alert-icon{font-size:70px;color:red;animation:pulse 1.5s infinite;}
@keyframes pulse{0%{transform:scale(1);}50%{transform:scale(1.1);}100%{transform:scale(1);}}
h1{font-size:45px;margin:10px 0;color:#ff3c00;text-shadow:0 0 20px #ff3c00;}
p{font-size:17px;line-height:1.6;opacity:0.9;}
.promo-box{margin:25px 0;padding:12px;border-radius:50px;background:linear-gradient(90deg,#001f4d,#ff6a00);font-size:20px;font-weight:bold;box-shadow:0 0 20px rgba(255,100,0,0.6);}
.arrow{font-size:35px;margin:15px 0;animation:down 1.5s infinite;}
@keyframes down{0%{transform:translateY(0);}50%{transform:translateY(10px);}100%{transform:translateY(0);}}
.btn{display:block;margin:15px auto;padding:14px;width:80%;border-radius:15px;font-size:18px;font-weight:bold;text-decoration:none;transition:0.3s;}
.btn-primary{background:#0a2e7d;color:white;box-shadow:0 0 15px #003cff;}
.btn-primary:hover{background:#003cff;transform:scale(1.05);}
.btn-orange{background:linear-gradient(90deg,#ff3c00,#ff9500);color:white;box-shadow:0 0 20px #ff6a00;}
.btn-orange:hover{transform:scale(1.05);box-shadow:0 0 30px #ff9500;}
</style>
</head>

<body>

<div class="container">

<div class="alert-icon">⚠</div>
<h1>ALERTE</h1>

<p>Ce bot est strictement réservé aux utilisateurs ayant créé leur compte 1WIN avec le meilleur code promo :</p>

<div class="promo-box">Code promo : MINE15 🔥</div>
<div class="arrow">⬇</div>
<p><strong>👇 Clique pour t'inscrire 👇</strong></p>

<a href="https://1wecpb.top/?p=kvfy" target="_blank" class="btn btn-primary">S'inscrire</a>
<a href="page2.html" class="btn btn-orange" onclick="localStorage.setItem('etape1','ok')">JE SUIS INSCRIT</a>

</div>

</body>
</html>
