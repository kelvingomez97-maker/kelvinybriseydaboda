# kelvinybriseydaboda
Nuestra Boda
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Boda Kelvin & Briseyda</title>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">
<style>
:root{--vino:#6D1028;--dorado:#C9A86A;--marfil:#F8F4EE;}
body{margin:0;font-family:Montserrat,sans-serif;background:var(--marfil);color:#333}
.hero{height:100vh;background:linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.45)),url('imagenes/portada.jpg') center/cover;display:flex;align-items:center;justify-content:center;text-align:center;color:white}
.hero h1{font-family:'Great Vibes',cursive;font-size:4rem;margin:0}
.amp{font-size:3rem;color:var(--dorado)}
.section{padding:70px 20px;text-align:center}
.titulo{color:var(--vino)}
.decor{width:120px;height:2px;background:var(--dorado);margin:15px auto 30px}
.count{display:flex;gap:15px;justify-content:center;flex-wrap:wrap}
.box{background:white;padding:20px;border-radius:12px;min-width:90px}
.num{font-size:2rem;color:var(--vino);font-weight:bold}
.btn{background:var(--vino);color:white;padding:12px 24px;text-decoration:none;border-radius:30px;display:inline-block}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px;max-width:900px;margin:auto}
.card{background:white;padding:25px;border-radius:15px}
.slider{display:flex;overflow:auto;gap:15px;padding:10px}
.slider img{height:350px;border-radius:12px}
footer{background:var(--vino);color:white;padding:40px;text-align:center}
</style>
</head>
<body>

<section class="hero">
<div>
<p>Con la bendición de Dios y nuestras familias</p>
<h1>Kelvin Rodriguez</h1>
<div class="amp">&</div>
<h1>Briseyda Urbina</h1>
<p>19 de diciembre de 2026</p>
<p>¡Nos Casamos!</p>
</div>
</section>

<section class="section">
<h2 class="titulo">Cuenta Regresiva</h2><div class="decor"></div>
<div class="count">
<div class="box"><div class="num" id="d">0</div>Días</div>
<div class="box"><div class="num" id="h">0</div>Horas</div>
<div class="box"><div class="num" id="m">0</div>Minutos</div>
<div class="box"><div class="num" id="s">0</div>Segundos</div>
</div>
</section>

<section class="section">
<h2 class="titulo">Nuestro Gran Día</h2><div class="decor"></div>
<p>Después de escribir juntos una hermosa historia de amor, hemos decidido unir nuestras vidas para siempre.</p>
</section>

<section class="section">
<h2 class="titulo">Detalles del Evento</h2><div class="decor"></div>
<div class="cards">
<div class="card">
<h3>Ceremonia Religiosa</h3>
<p>3:00 PM</p>
<p>Parroquia San Bartolomé Apóstol</p>
<p>Perulapía, Cuscatlán</p>
<a class="btn" href="#">Ver ubicación</a>
</div>
<div class="card">
<h3>Recepción</h3>
<p>5:00 PM</p>
<p>Restaurante Entre Fincas</p>
<p>Cuscatlán, El Salvador</p>
<a class="btn" href="#">Ver ubicación</a>
</div>
</div>
</section>

<section class="section">
<h2 class="titulo">Galería</h2><div class="decor"></div>
<div class="slider">
<img src="imagenes/portada.jpg">
<img src="imagenes/propuesta.jpg">
<img src="imagenes/fogata.jpg">
<img src="imagenes/caminando.jpg">
<img src="imagenes/floral.jpg">
</div>
</section>

<section class="section">
<h2 class="titulo">Nuestra Playlist</h2><div class="decor"></div>
<a class="btn" href="#">Agregar Spotify después</a>
</section>

<section class="section">
<h2 class="titulo">Mesa de Regalos</h2><div class="decor"></div>
<p>Tu presencia es nuestro mejor regalo. Si deseas tener un detalle adicional, hemos elegido la modalidad regalo de sobre.</p>
</section>

<section class="section">
<h2 class="titulo">Confirma tu Asistencia</h2><div class="decor"></div>
<a class="btn" href="https://wa.me/50361614079?text=Hola%20Kelvin%20y%20Briseyda,%20confirmo%20mi%20asistencia%20a%20su%20boda.">Confirmar por WhatsApp</a>
</section>

<footer>
<p>"Y ahora permanecen la fe, la esperanza y el amor; pero el mayor de ellos es el amor."</p>
<p>1 Corintios 13:13</p>
<p>Kelvin Rodriguez & Briseyda Urbina</p>
</footer>

<script>
const fecha=new Date("December 19, 2026 15:00:00").getTime();
setInterval(()=>{
let n=new Date().getTime(),d=fecha-n;
document.getElementById('d').innerHTML=Math.floor(d/86400000);
document.getElementById('h').innerHTML=Math.floor((d%86400000)/3600000);
document.getElementById('m').innerHTML=Math.floor((d%3600000)/60000);
document.getElementById('s').innerHTML=Math.floor((d%60000)/1000);
},1000);
</script>
</body>
</html>
