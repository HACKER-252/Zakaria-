# Zakaria-
Hacking 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Zakaria Developer</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
scroll-behavior:smooth;
}

body{
background:#0f172a;
color:white;
transition:0.4s;
}

.light{
background:#f1f5f9;
color:black;
}

/* Header */

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 10%;
background:rgba(0,0,0,0.3);
backdrop-filter:blur(10px);
position:fixed;
width:100%;
top:0;
}

.logo{
font-size:22px;
font-weight:bold;
color:#22c55e;
}

nav a{
margin:0 15px;
text-decoration:none;
color:white;
font-weight:bold;
}

.light nav a{
color:black;
}

button{
padding:8px 15px;
border:none;
background:#22c55e;
color:white;
cursor:pointer;
border-radius:5px;
}

/* Hero */

.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
animation:fade 2s;
}

.hero h1{
font-size:45px;
margin-bottom:10px;
}

.hero p{
opacity:0.8;
margin-bottom:20px;
}

/* Sections */

section{
padding:100px 10%;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:rgba(255,255,255,0.1);
padding:20px;
border-radius:10px;
backdrop-filter:blur(10px);
transition:0.3s;
}

.card:hover{
transform:translateY(-10px);
}

/* Contact */

form{
display:flex;
flex-direction:column;
gap:10px;
max-width:400px;
}

input,textarea{
padding:10px;
border:none;
border-radius:5px;
}

/* Footer */

footer{
text-align:center;
padding:20px;
background:black;
margin-top:40px;
}

/* Animation */

@keyframes fade{
from{opacity:0; transform:translateY(40px);}
to{opacity:1; transform:translateY(0);}
}

</style>
</head>

<body>

<header>

<div class="logo">Zakaria Dev</div>

<nav>
<a href="#home">Home</a>
<a href="#portfolio">Portfolio</a>
<a href="#contact">Contact</a>
</nav>

<button onclick="toggleMode()">Mode</button>

</header>

<!-- HOME -->

<section class="hero" id="home">

<h1>Hello I'm Zakaria</h1>

<p>Cyber Security & Web Developer</p>

<button onclick="scrollPortfolio()">View Work</button>

</section>

<!-- PORTFOLIO -->

<section id="portfolio">

<h2>My Projects</h2>

<br>

<div class="cards">

<div class="card">
<h3>Website Design</h3>
<p>Modern responsive website.</p>
</div>

<div class="card">
<h3>Cyber Security</h3>
<p>Security testing and protection.</p>
</div>

<div class="card">
<h3>App Development</h3>
<p>Simple mobile & web apps.</p>
</div>

</div>

</section>

<!-- CONTACT -->

<section id="contact">

<h2>Contact Me</h2>

<br>

<form>

<input type="text" placeholder="Your Name" required>

<input type="email" placeholder="Email" required>

<textarea placeholder="Message"></textarea>

<button type="submit">Send</button>

</form>

<br>

<p>WhatsApp: 252613926172</p>

<p>Email: tiygersuitfi@gmail.com</p>

<iframe
src="https://maps.google.com/maps?q=Mogadishu&t=&z=13&ie=UTF8&iwloc=&output=embed"
width="100%"
height="250"
style="border:0;">
</iframe>

</section>

<footer>

<p>© 2026 Zakaria Developer</p>

</footer>

<script>

function toggleMode(){
document.body.classList.toggle("light");
}

function scrollPortfolio(){
document.getElementById("portfolio").scrollIntoView();
}

</script>

</body>
</html>
