<!DOCTYPE html>
<html>

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Mon Programme Gym</title>

<style>

body{
font-family:Arial;
background:#111;
color:white;
text-align:center;
}

button{
padding:12px;
margin:8px;
border:none;
border-radius:8px;
background:#ff4444;
color:white;
font-size:16px;
}

.section{
display:none;
margin-top:20px;
}

iframe{
margin-top:10px;
border-radius:10px;
}

</style>

</head>

<body>

<h1>Programme Musculation</h1>

<div>

<button onclick="show('biceps')">Biceps</button>
<button onclick="show('dos')">Dos</button>
<button onclick="show('poitrine')">Poitrine</button>
<button onclick="show('jambes')">Jambes</button>

</div>

<!-- Biceps -->

<div id="biceps" class="section">

<h2>Biceps</h2>

<h3>Curl barre</h3>

<iframe
src="https://www.tiktok.com/embed/VIDEOID1"
width="325"
height="575">
</iframe>

<h3>Curl incliné</h3>

<iframe
src="https://www.tiktok.com/embed/VIDEOID2"
width="325"
height="575">
</iframe>

</div>

<!-- Dos -->

<div id="dos" class="section">

<h2>Dos</h2>

<h3>Traction</h3>

<iframe
src="https://www.tiktok.com/embed/VIDEOID3"
width="325"
height="575">
</iframe>

</div>

<script>

function show(id){

let sections=document.querySelectorAll(".section");

sections.forEach(s=>{
s.style.display="none";
});

document.getElementById(id).style.display="block";

}

</script>

</body>
</html>
