<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>for ferren 🤍</title>
<link href="https://fonts.googleapis.com/css2?family=Patrick+Hand&display=swap" rel="stylesheet">
<style>
body{
  margin:0;
  font-family:'Patrick Hand',cursive;
  background:#ffeef2;
  overflow:hidden;
}
.slide{
  display:none;
  min-height:100vh;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:40px;
}
.slide.active{display:flex;}
.box{
  background:white;
  padding:35px;
  border-radius:25px;
  max-width:700px;
}
button{
  margin-top:25px;
  padding:12px 30px;
  border:none;
  border-radius:20px;
  background:#ff9abf;
  color:white;
  font-size:18px;
}
#noBtn{
  position:absolute;
}
.flower{
  position:fixed;
  top:-50px;
  font-size:24px;
  animation:fall linear infinite;
}
@keyframes fall{
  to{transform:translateY(110vh);}
}
</style>
</head>

<body>

<div class="slide active"><div class="box">
<h1>HAAIIIII SAYANGGGGGGGG 🤍🤍🤍</h1>
<button onclick="next()">lanjut</button>
</div></div>

<div class="slide"><div class="box">
<p>akuu tauu inii tibaa tibaa bngtt<br>
tapiii menurut aku inii waktu yang pas 🤍</p>
<button onclick="next()">lanjut</button>
</div></div>

<div class="slide"><div class="box">
<p>daannn sebenernyaaa akuu mauu bilanggg iniii</p>
<button onclick="next()">lanjut</button>
</div></div>

<div class="slide"><div class="box"><h1>1.....</h1></div></div>
<div class="slide"><div class="box"><h1>2.....</h1></div></div>
<div class="slide"><div class="box"><h1>3.....</h1></div></div>

<div class="slide"><div class="box">
<p>
HAPPY NEW YEARR SAYANGG<br>
SEMOGAA DII TAHUN YANG BARU INII<br>
KAMUU MENJADII LEBII BAIK<br>
LEBI INI LEBI ANU<br>
POKONYAA HAHAHAHAHAHA
</p>
<button onclick="next()">lanjut</button>
</div></div>

<div class="slide"><div class="box">
<p>
aku nyaman bngtt bngtt bngtt sama kamu<br>
bukan cuma karna momen seru<br>
tapi juga hal sederhana yang berarti<br><br>
jadiiii………..
</p>
<button onclick="next()">lanjut</button>
</div></div>

<div class="slide"><div class="box">
<h2>ferren, will u be my girlfriend? 🤍</h2>
<button onclick="yes()">of course</button>
<button id="noBtn" onmouseover="move()">ngga</button>
</div></div>

<script>
let s=0;
const slides=document.querySelectorAll('.slide');

function next(){
 slides[s].classList.remove('active');
 s++;
 slides[s].classList.add('active');
 if(s>=3 && s<=5) setTimeout(next,800);
}

function move(){
 const b=document.getElementById('noBtn');
 b.style.top=Math.random()*80+'vh';
 b.style.left=Math.random()*80+'vw';
}

function yes(){
 document.body.innerHTML=`
 <div style="padding:40px;text-align:center;font-family:'Patrick Hand',cursive;">
 YEAYYYYY MAKASIII BANYAK SAYANGGG<br><br>
 ASLINYA NIH KITA JADIAN?<br>
 1 JANUARI 2026???????<br><br>
 CIEEEEE MENCET OF COURSE CIEEEEE<br><br>
 ANJAYYYYY LOVEEEEE UUUU SAYANGGGGGGGG 🤍🤍🤍
 </div>`;
}

for(let i=0;i<30;i++){
 let f=document.createElement('div');
 f.className='flower';
 f.innerText='🌸';
 f.style.left=Math.random()*100+'vw';
 f.style.animationDuration=5+Math.random()*5+'s';
 document.body.appendChild(f);
}
</script>

</body>
</html>
