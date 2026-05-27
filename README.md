# kelvinybriseydaboda
Nuestra Boda
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Nuestra Boda</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

<style>

:root{
    --vino:#6D1028;
    --vino-oscuro:#4A081A;
    --dorado:#C9A86A;
    --marfil:#F8F4EE;
    --texto:#3A3A3A;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Montserrat',sans-serif;
    background:var(--marfil);
    color:var(--texto);
}

.hero{
    height:100vh;
    background:
    linear-gradient(rgba(0,0,0,.35),rgba(0,0,0,.35)),
    url("https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&w=1500&q=80");
    background-size:cover;
    background-position:center;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    color:white;
}

.hero-content{
    animation:fadeIn 2s ease;
}

.hero h1{
    font-family:'Great Vibes',cursive;
    font-size:5rem;
    margin-bottom:10px;
}

.hero p{
    font-size:1.2rem;
    letter-spacing:2px;
}

.section{
    padding:80px 20px;
    text-align:center;
}

.titulo{
    color:var(--vino);
    font-size:2.2rem;
    margin-bottom:25px;
}

.decoracion{
    width:120px;
    height:2px;
    background:var(--dorado);
    margin:0 auto 40px;
}

.fecha{
    font-size:1.4rem;
    margin-top:20px;
}

.contador{
    display:flex;
    justify-content:center;
    gap:20px;
    flex-wrap:wrap;
}

.box{
    background:white;
    width:120px;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,.08);
}

.numero{
    font-size:2rem;
    font-weight:700;
    color:var(--vino);
}

.historia{
    max-width:800px;
    margin:auto;
    line-height:1.8;
}

.detalles{
    max-width:900px;
    margin:auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;
}

.card{
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,.08);
}

.card h3{
    color:var(--vino);
    margin-bottom:15px;
}

.btn{
    display:inline-block;
    background:var(--vino);
    color:white;
    text-decoration:none;
    padding:14px 28px;
    border-radius:30px;
    margin-top:20px;
    transition:.3s;
}

.btn:hover{
    background:var(--vino-oscuro);
}

.galeria{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:15px;
    max-width:1200px;
    margin:auto;
}

.galeria img{
    width:100%;
    height:300px;
    object-fit:cover;
    border-radius:15px;
}

.formulario{
    max-width:500px;
    margin:auto;
}

.formulario input,
.formulario textarea{
    width:100%;
    padding:15px;
    margin:10px 0;
    border:1px solid #ddd;
    border-radius:10px;
}

.formulario button{
    border:none;
    cursor:pointer;
}

footer{
    background:var(--vino);
    color:white;
    text-align:center;
    padding:50px 20px;
}

.frase{
    font-family:'Great Vibes',cursive;
    font-size:2rem;
    margin-bottom:15px;
}

@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(30px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

@media(max-width:768px){

.hero h1{
    font-size:3.5rem;
}

}

</style>
</head>
<body>

<section class="hero">

<div class="hero-content">

<p>Con la bendición de Dios y nuestras familias</p>

<h1>Kelvin Rodriguez & Briseyda Urbina</h1>

<p>Tenemos el honor de invitarte a nuestra boda</p>

<div class="fecha">
19 de Diciembre de 2026
</div>

</div>

</section>

<section class="section">

<h2 class="titulo">Cuenta Regresiva</h2>
<div class="decoracion"></div>

<div class="contador">

<div class="box">
<div class="numero" id="dias">0</div>
<div>Días</div>
</div>

<div class="box">
<div class="numero" id="horas">0</div>
<div>Horas</div>
</div>

<div class="box">
<div class="numero" id="minutos">0</div>
<div>Minutos</div>
</div>

<div class="box">
<div class="numero" id="segundos">0</div>
<div>Segundos</div>
</div>

</div>

</section>

<section class="section">

<h2 class="titulo">Nuestra Historia</h2>
<div class="decoracion"></div>

<div class="historia">

<p>
Todo comenzó con un encuentro que cambió nuestras vidas.
Con el paso del tiempo descubrimos que éramos el hogar del otro.
Hoy queremos celebrar junto a ustedes el inicio de una nueva etapa,
unidos por el amor, la fe y nuestros sueños.
</p>

</div>

</section>

<section class="section">

<h2 class="titulo">Detalles del Evento</h2>
<div class="decoracion"></div>

<div class="detalles">

<div class="card">
<h3>Ceremonia</h3>
<p>4:00 PM</p>
<p>Nombre de la Iglesia</p>
<p>Dirección</p>

<a class="btn" href="#" target="_blank">
Ver ubicación
</a>
</div>

<div class="card">
<h3>Recepción</h3>
<p>6:00 PM</p>
<p>Nombre del Salón</p>
<p>Dirección</p>

<a class="btn" href="#" target="_blank">
Ver ubicación
</a>
</div>

</div>

</section>

<section class="section">

<h2 class="titulo">Código de Vestimenta</h2>
<div class="decoracion"></div>

<h3>Formal Elegante</h3>

<p style="margin-top:15px;">
Agradecemos evitar colores blanco y marfil.
</p>

</section>

<section class="section">

<h2 class="titulo">Nuestra Playlist</h2>
<div class="decoracion"></div>

<p>
Escucha las canciones que han acompañado nuestra historia.
</p>

<a class="btn"
href="https://open.spotify.com"
target="_blank">
Escuchar Playlist
</a>

</section>

<section class="section">

<h2 class="titulo">Galería</h2>
<div class="decoracion"></div>

<div class="galeria">

<img src="https://images.unsplash.com/photo-1520854221256-17451cc331bf" alt="">
<img src="https://images.unsplash.com/photo-1522673607200-164d1b6ce486" alt="">
<img src="https://images.unsplash.com/photo-1515934751635-c81c6bc9a2d8" alt="">
<img src="https://images.unsplash.com/photo-1519225421980-715cb0215aed" alt="">

</div>

</section>

<section class="section">

<h2 class="titulo">Confirma tu Asistencia</h2>
<div class="decoracion"></div>

<form class="formulario">

<input type="text" placeholder="Nombre completo">

<input type="number" placeholder="Número de invitados">

<textarea rows="4" placeholder="Mensaje para los novios"></textarea>

<button class="btn">
Confirmar Asistencia
</button>

</form>

</section>

<footer>

<div class="frase">
"Y ahora permanecen la fe, la esperanza y el amor;
pero el mayor de ellos es el amor."
</div>

<p>1 Corintios 13:13</p>

<br>

<p>Kelvin & Briseyda</p>

</footer>

<script>

const fechaBoda =
new Date("December 19, 2026 16:00:00").getTime();

setInterval(() => {

const ahora = new Date().getTime();
const diferencia = fechaBoda - ahora;

document.getElementById("dias").innerHTML =
Math.floor(diferencia/(1000*60*60*24));

document.getElementById("horas").innerHTML =
Math.floor((diferencia%(1000*60*60*24))/(1000*60*60));

document.getElementById("minutos").innerHTML =
Math.floor((diferencia%(1000*60*60))/(1000*60));

document.getElementById("segundos").innerHTML =
Math.floor((diferencia%(1000*60))/1000);

},1000);

</script>

</body>
</html>
