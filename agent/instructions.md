<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ahmed & Sohaib | صداقة لا تنتهي</title>

<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">

<style>
:root{
  --cream:#FFFCF7;
  --beige:#EDE2D3;
  --wine:#800020;
  --darkwine:#4D0015;
  --gold:#B38C60;
  --text:#382D2A;
  --muted:#806F63;
}

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
  scroll-padding-top:85px;
}

body{
  font-family:'Cairo',sans-serif;
  background:var(--cream);
  color:var(--text);
  overflow-x:hidden;
}

button,input{
  font:inherit;
}

button,a{
  -webkit-tap-highlight-color:transparent;
}

button{
  cursor:pointer;
}

::selection{
  background:var(--wine);
  color:white;
}

::-webkit-scrollbar{
  width:7px;
}

::-webkit-scrollbar-thumb{
  background:var(--wine);
  border-radius:20px;
}

#particles{
  position:fixed;
  inset:0;
  width:100%;
  height:100%;
  z-index:0;
  pointer-events:none;
}

main,footer{
  position:relative;
  z-index:1;
}

/* Opening */

#intro{
  position:fixed;
  inset:0;
  z-index:9999;
  background:var(--cream);
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  transition:opacity 1s,visibility 1s;
}

#intro.hide{
  opacity:0;
  visibility:hidden;
  pointer-events:none;
}

.intro-logo{
  font-family:'Playfair Display',serif;
  font-size:clamp(65px,12vw,125px);
  color:var(--wine);
  direction:ltr;
  animation:introShow 1.5s ease both;
}

.intro-text{
  color:var(--gold);
  font-size:14px;
  letter-spacing:4px;
  direction:ltr;
}

.loader-line{
  width:160px;
  height:1px;
  background:var(--beige);
  margin-top:30px;
  overflow:hidden;
}

.loader-line::after{
  content:"";
  display:block;
  width:100%;
  height:100%;
  background:var(--wine);
  transform-origin:left;
  animation:loading 2s ease both;
}

@keyframes loading{
  from{transform:scaleX(0)}
  to{transform:scaleX(1)}
}

@keyframes introShow{
  from{opacity:0;transform:translateY(30px)}
  to{opacity:1;transform:translateY(0)}
}

/* Navigation */

nav{
  position:fixed;
  top:18px;
  left:50%;
  transform:translateX(-50%);
  width:min(1120px,92%);
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:13px 26px;
  border:1px solid #b38c602e;
  border-radius:22px;
  background:#fffcf7db;
  backdrop-filter:blur(20px);
  z-index:100;
  box-shadow:0 10px 40px #5c30100a;
}

.brand{
  color:var(--wine);
  font:600 28px 'Playfair Display',serif;
  text-decoration:none;
  direction:ltr;
}

.links{
  display:flex;
  gap:30px;
}

.links a{
  text-decoration:none;
  color:var(--text);
  font-size:14px;
  transition:.3s;
}

.links a:hover{
  color:var(--wine);
}

.music{
  border:1px solid #80002025;
  background:transparent;
  color:var(--wine);
  border-radius:50%;
  width:42px;
  height:42px;
  font-size:21px;
  transition:.4s;
}

.music.active{
  background:var(--wine);
  color:white;
  box-shadow:0 0 0 6px #80002012;
}

/* Hero */

.hero{
  min-height:100svh;
  display:grid;
  grid-template-columns:1.05fr 1fr;
  align-items:center;
  gap:40px;
  max-width:1250px;
  margin:auto;
  padding:145px 6% 100px;
  position:relative;
}

.hero::before{
  content:"";
  position:absolute;
  width:65%;
  aspect-ratio:1;
  left:-20%;
  top:10%;
  background:radial-gradient(
    ellipse,
    #e9d6bc80,
    transparent 70%
  );
  pointer-events:none;
  z-index:-1;
}

.eyebrow{
  font:400 12px 'Playfair Display',serif;
  color:#93704a;
  letter-spacing:4px;
  direction:ltr;
  display:inline-flex;
  align-items:center;
  gap:13px;
  margin-bottom:24px;
}

.eyebrow::before{
  content:"";
  width:34px;
  height:1px;
  background:var(--gold);
}

.hero h1{
  font-family:'Amiri',serif;
  font-size:clamp(63px,7vw,105px);
  line-height:1.35;
  color:var(--wine);
  font-weight:700;
}

.hero h1 span{
  color:var(--gold);
  font-weight:400;
  font-style:italic;
}

.english-title{
  font:italic 400 clamp(22px,3vw,36px)
    'Playfair Display',serif;
  color:var(--gold);
  direction:ltr;
  text-align:right;
  margin:8px 0 25px;
}

.hero p{
  color:#69584d;
  font-size:17px;
  line-height:2.2;
  max-width:510px;
}

.buttons{
  display:flex;
  flex-wrap:wrap;
  gap:14px;
  margin-top:35px;
}

.btn{
  border:none;
  border-radius:12px;
  padding:15px 29px;
  background:var(--wine);
  color:white;
  text-decoration:none;
  display:inline-flex;
  justify-content:center;
  align-items:center;
  gap:12px;
  font-size:15px;
  transition:.4s;
  box-shadow:0 12px 25px #80002020;
}

.btn:hover{
  transform:translateY(-5px);
  background:var(--darkwine);
  box-shadow:0 18px 35px #80002030;
}

.btn.outline{
  background:transparent;
  color:var(--wine);
  border:1px solid #80002045;
  box-shadow:none;
}

.btn.outline:hover{
  background:#80002009;
}

/* 3D Monogram */

.scene{
  height:500px;
  position:relative;
  display:grid;
  place-items:center;
  perspective:1100px;
}

.float-wrap{
  width:min(380px,80vw);
  aspect-ratio:1;
  animation:floating 6s ease-in-out infinite;
  transform-style:preserve-3d;
}

@keyframes floating{
  0%,100%{transform:translateY(-8px)}
  50%{transform:translateY(16px)}
}

.medallion{
  width:100%;
  height:100%;
  display:grid;
  place-items:center;
  position:relative;
  transform-style:preserve-3d;
  transition:transform .3s ease-out;
}

.disc{
  position:absolute;
  inset:6%;
  border-radius:50%;
  background:linear-gradient(
    135deg,#fffefa,#eddfca
  );
  border:1px solid #c9ab8270;
  box-shadow:
    0 35px 70px #603c2425,
    inset 8px 8px 25px #ffffff,
    inset -8px -8px 25px #b8926925;
}

.disc::before{
  content:"";
  position:absolute;
  inset:14px;
  border-radius:50%;
  border:1px solid #bfa17b80;
}

.monogram{
  direction:ltr;
  position:relative;
  font:600 clamp(75px,9vw,125px)
    'Playfair Display',serif;
  color:var(--wine);
  transform:translateZ(60px);
  text-shadow:
    1px 2px 0 #5e0015,
    2px 4px 0 #5e0015,
    0 18px 25px #80002030;
}

.monogram i{
  font-size:.52em;
  color:var(--gold);
  font-weight:400;
  margin:0 -7px;
  text-shadow:0 5px 10px #b38c6040;
}

.medallion-caption{
  position:absolute;
  bottom:23%;
  font:11px 'Playfair Display',serif;
  letter-spacing:5px;
  color:#91704a;
  transform:translateZ(35px);
  direction:ltr;
}

.star{
  position:absolute;
  color:var(--gold);
  font-size:35px;
  top:19%;
  transform:translateZ(40px);
}

.orbit{
  position:absolute;
  inset:-5%;
  border-radius:50%;
  border:1px solid #b38c6060;
  transform-style:preserve-3d;
  animation:orbit 18s linear infinite;
}

.orbit::after{
  content:"";
  position:absolute;
  top:10%;
  left:18%;
  width:13px;
  height:13px;
  background:linear-gradient(140deg,#eccfa8,#996737);
  border-radius:50%;
  box-shadow:0 5px 12px #78482235;
}

.orbit.second{
  inset:-12%;
  border-style:dashed;
  opacity:.55;
  animation-duration:28s;
  animation-direction:reverse;
}

@keyframes orbit{
  from{transform:rotateX(24deg) rotateZ(0)}
  to{transform:rotateX(24deg) rotateZ(360deg)}
}

.hero-shadow{
  position:absolute;
  bottom:3%;
  width:60%;
  height:35px;
  border-radius:50%;
  filter:blur(15px);
  background:#6a3d231c;
}

.scroll-hint{
  position:absolute;
  left:50%;
  bottom:25px;
  color:var(--gold);
  text-decoration:none;
  font-size:25px;
  animation:bounce 2s infinite;
}

@keyframes bounce{
  50%{transform:translateY(9px)}
}

/* Sections */

.section{
  max-width:1150px;
  margin:auto;
  padding:105px 6%;
}

.section-head{
  text-align:center;
  margin-bottom:55px;
}

.section-head small{
  display:block;
  color:#96754e;
  font:13px 'Playfair Display',serif;
  letter-spacing:5px;
  direction:ltr;
  margin-bottom:16px;
}

.section-head h2{
  font:700 clamp(38px,5vw,60px)
    'Amiri',serif;
  color:var(--wine);
}

.section-head p{
  color:var(--muted);
  line-height:2;
  max-width:600px;
  margin:15px auto 0;
}

.divider{
  display:flex;
  justify-content:center;
  align-items:center;
  gap:14px;
  color:var(--gold);
  margin:20px auto;
}

.divider::before,
.divider::after{
  content:"";
  width:65px;
  height:1px;
  background:#b38c6060;
}

.reveal{
  opacity:0;
  transform:translateY(45px);
  transition:opacity 1s ease,transform 1s ease;
}

.reveal.visible{
  opacity:1;
  transform:translateY(0);
}

/* Quote */

.quote-section{
  padding:100px 8%;
  text-align:center;
  background:linear-gradient(120deg,#eee2d245,#f4eadc90);
  border-block:1px solid #b38c6025;
}

.quote-section blockquote{
  color:var(--wine);
  font:400 clamp(27px,4vw,48px)/1.9
    'Amiri',serif;
  max-width:900px;
  margin:auto;
}

.quote-section .mark{
  font:85px 'Playfair Display',serif;
  color:var(--gold);
  height:70px;
}

.quote-sign{
  font:italic 21px 'Playfair Display',serif;
  color:#96754e;
  margin-top:28px;
  direction:ltr;
}

/* Portfolio */

.profiles{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:30px;
  perspective:1200px;
}

.profile{
  position:relative;
  background:linear-gradient(145deg,#fffefa,#f7eee1);
  border:1px solid #c4a37845;
  border-radius:30px;
  text-align:center;
  padding:50px 30px;
  box-shadow:0 15px 45px #5e361210;
  transform-style:preserve-3d;
  transition:transform .3s,box-shadow .4s;
}

.profile:hover{
  box-shadow:0 30px 60px #5e361220;
}

.index{
  position:absolute;
  left:25px;
  top:20px;
  font:italic 27px 'Playfair Display',serif;
  color:#b38c6080;
}

.avatar{
  width:135px;
  height:135px;
  display:grid;
  place-items:center;
  margin:0 auto 25px;
  border-radius:50%;
  border:1px solid #b38c6070;
  background:linear-gradient(135deg,#faefe0,#e2c9a8);
  color:var(--wine);
  font:600 65px 'Playfair Display',serif;
  box-shadow:0 15px 25px #70442115;
  transform:translateZ(30px);
}

.profile:nth-child(2) .avatar{
  background:linear-gradient(135deg,#9b2341,#520016);
  color:#f9e7cb;
}

.profile h3{
  font:700 38px 'Amiri',serif;
  color:var(--wine);
}

.profile h4{
  color:#93704a;
  font:italic 22px 'Playfair Display',serif;
  margin:8px 0 20px;
  direction:ltr;
}

.profile p{
  color:#766356;
  line-height:2.1;
  font-size:15px;
}

.tags{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:9px;
  margin-top:25px;
}

.tags span{
  font-size:12px;
  color:var(--wine);
  padding:7px 16px;
  border-radius:50px;
  background:#80002008;
  border:1px solid #80002018;
}

/* Friendship values */

.values-wrap{
  background:#f5ebdd75;
}

.values{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:22px;
}

.value{
  padding:35px 26px;
  border:1px solid #b38c6035;
  border-radius:22px;
  background:#fffdf9ce;
  transition:.45s;
}

.value:hover{
  transform:translateY(-12px);
  box-shadow:0 20px 40px #5d351615;
}

.value-icon{
  color:var(--gold);
  font-size:38px;
  margin-bottom:18px;
}

.value h3{
  color:var(--wine);
  font:700 30px 'Amiri',serif;
  margin-bottom:12px;
}

.value p{
  font-size:15px;
  line-height:2;
  color:#756458;
}

/* Gallery */

.gallery{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:25px;
}

.polaroid{
  background:#fffefa;
  border:1px solid #b38c6035;
  box-shadow:0 15px 35px #57351c15;
  padding:13px 13px 23px;
  border-radius:5px;
  transform:rotate(-3deg);
  transition:.5s;
}

.polaroid:nth-child(2){
  transform:rotate(3deg) translateY(15px);
}

.polaroid:nth-child(3){
  transform:rotate(-2deg);
}

.polaroid:hover{
  transform:rotate(0) translateY(-12px) scale(1.04);
  z-index:2;
}

.photo{
  width:100%;
  aspect-ratio:1/1;
  background:linear-gradient(145deg,#f1e2ce,#e4cdb0);
  position:relative;
  display:grid;
  place-items:center;
  overflow:hidden;
  cursor:pointer;
  border:none;
  color:#805d39;
}

.photo img{
  width:100%;
  height:100%;
  object-fit:cover;
  position:absolute;
  inset:0;
}

.photo span{
  text-align:center;
  font-size:13px;
}

.photo strong{
  display:block;
  font-size:40px;
  font-weight:300;
}

.polaroid p{
  font:24px 'Amiri',serif;
  color:var(--wine);
  text-align:center;
  margin-top:18px;
}

.gallery-note{
  text-align:center;
  font-size:13px;
  margin-top:55px;
  color:var(--muted);
}

/* Envelope */

.letter-section{
  text-align:center;
  padding:110px 5%;
  background:radial-gradient(
    ellipse at center,#ead7bd70,transparent 70%
  );
}

.envelope-area{
  display:grid;
  place-items:center;
  margin:70px auto 55px;
  perspective:1000px;
}

.envelope{
  width:min(330px,80vw);
  height:210px;
  background:#dcc1a0;
  border:0;
  position:relative;
  border-radius:8px;
  transform-style:preserve-3d;
  box-shadow:0 30px 50px #603a2325;
  transition:transform .6s;
}

.envelope:hover{
  transform:rotateX(8deg) translateY(-12px);
}

.paper{
  position:absolute;
  inset:10px 15px;
  background:#fffdf8;
  border-radius:6px;
  display:grid;
  place-items:start center;
  padding-top:22px;
  font:26px 'Amiri',serif;
  color:var(--wine);
  transition:transform .8s .15s;
}

.envelope:hover .paper,
.envelope.open .paper{
  transform:translateY(-70px);
}

.front{
  position:absolute;
  inset:0;
  background:linear-gradient(135deg,#f6e7d2,#e6ccaa);
  clip-path:polygon(0 0,50% 55%,100% 0,100% 100%,0 100%);
  z-index:3;
  border-radius:8px;
}

.flap{
  position:absolute;
  inset:0;
  z-index:4;
  background:linear-gradient(150deg,#f1dfc7,#d2af85);
  clip-path:polygon(0 0,100% 0,50% 58%);
  transform-origin:top;
  transition:transform .7s,z-index .1s .3s;
  border-radius:8px;
}

.envelope:hover .flap,
.envelope.open .flap{
  transform:rotateX(180deg);
  z-index:0;
}

.seal{
  position:absolute;
  z-index:5;
  left:50%;
  top:53%;
  transform:translate(-50%,-50%);
  width:65px;
  height:65px;
  border-radius:50%;
  display:grid;
  place-items:center;
  color:#edd2a8;
  font:italic 21px 'Playfair Display',serif;
  background:radial-gradient(circle at 30% 30%,#aa3650,#620018);
  box-shadow:
    0 8px 12px #4a001b40,
    inset 0 0 0 4px #b74a5d55;
  direction:ltr;
}

/* Message modal */

dialog{
  margin:auto;
  padding:0;
  border:none;
  border-radius:25px;
  width:min(620px,92%);
  max-height:88svh;
  background:var(--cream);
  color:var(--text);
  box-shadow:0 35px 120px #27000b50;
}

dialog[open]{
  animation:showLetter .6s ease both;
}

@keyframes showLetter{
  from{
    opacity:0;
    transform:translateY(50px) rotateX(-12deg) scale(.93);
  }
  to{
    opacity:1;
    transform:translateY(0) rotateX(0) scale(1);
  }
}

dialog::backdrop{
  background:#31141c65;
  backdrop-filter:blur(9px);
}

.letter-content{
  padding:50px 40px;
  margin:12px;
  border:1px solid #b38c6050;
  border-radius:17px;
  text-align:right;
  position:relative;
}

.close{
  position:absolute;
  top:12px;
  left:17px;
  background:none;
  border:0;
  font-size:30px;
  color:var(--wine);
}

.letter-content h2{
  font:700 38px 'Amiri',serif;
  color:var(--wine);
  margin-bottom:24px;
}

.letter-content p{
  font:22px/2 'Amiri',serif;
  margin-bottom:18px;
}

.signature{
  color:var(--wine);
  text-align:left;
  font:italic 30px 'Playfair Display',serif;
  margin-top:30px;
}

/* Ending */

.ending{
  background:linear-gradient(135deg,#65001a,#850025,#4c0015);
  color:#fff9ed;
  text-align:center;
  padding:110px 6%;
  position:relative;
  overflow:hidden;
}

.ending::before{
  content:"∞";
  position:absolute;
  font:600 550px 'Playfair Display',serif;
  color:#ffffff06;
  top:50%;
  left:50%;
  transform:translate(-50%,-55%);
  pointer-events:none;
}

.ending h2{
  font:700 clamp(40px,6vw,75px) 'Amiri',serif;
  margin-bottom:20px;
  position:relative;
}

.ending p{
  font-size:17px;
  line-height:2.2;
  max-width:650px;
  margin:auto;
  color:#f0dfd0;
  position:relative;
}

.ending .btn{
  margin-top:35px;
  background:#f6ead8;
  color:var(--wine);
  font-weight:700;
  position:relative;
}

#surpriseText{
  min-height:65px;
  font:30px/1.8 'Amiri',serif;
  margin-top:30px;
  color:#f5d3a0;
}

.confetti{
  position:fixed;
  top:-30px;
  pointer-events:none;
  z-index:500;
  animation:fall 4s linear forwards;
}

@keyframes fall{
  to{
    transform:translateY(110vh) rotate(720deg);
    opacity:0;
  }
}

footer{
  text-align:center;
  padding:40px 20px;
  background:var(--cream);
  color:var(--muted);
  font-size:13px;
}

footer .brand{
  display:block;
  margin-bottom:15px;
}

footer b{
  color:var(--wine);
}

/* Responsive */

@media(max-width:850px){
  .hero{
    grid-template-columns:1fr;
    text-align:center;
    padding-top:140px;
    gap:10px;
  }

  .hero p{
    margin:auto;
  }

  .english-title{
    text-align:center;
  }

  .buttons{
    justify-content:center;
  }

  .scene{
    height:420px;
  }

  .float-wrap{
    width:min(320px,72vw);
  }

  .profiles,.values,.gallery{
    grid-template-columns:1fr;
  }

  .gallery{
    max-width:400px;
    margin:auto;
    gap:45px;
  }

  .links{
    gap:16px;
  }

  .links a{
    font-size:12px;
  }

  .section{
    padding-block:80px;
  }

  .scroll-hint{
    display:none;
  }
}

@media(max-width:560px){
  nav{
    padding:12px 18px;
    top:12px;
  }

  .brand{
    font-size:23px;
  }

  .links a:nth-child(2),
  .links a:nth-child(3){
    display:none;
  }

  .hero h1{
    font-size:clamp(55px,15vw,76px);
  }

  .hero p{
    font-size:15px;
  }

  .btn{
    padding:14px 20px;
    font-size:14px;
  }

  .scene{
    height:360px;
  }

  .medallion-caption{
    font-size:9px;
    letter-spacing:3px;
  }

  .letter-content{
    padding:45px 22px 30px;
  }

  .letter-content p{
    font-size:20px;
  }

  .envelope{
    height:185px;
  }

  .profile{
    padding:40px 20px;
  }
}

@media(prefers-reduced-motion:reduce){
  *,*::before,*::after{
    animation-duration:.01ms!important;
    transition-duration:.01ms!important;
    scroll-behavior:auto!important;
  }

  .reveal{
    opacity:1;
    transform:none;
  }
}
</style>
</head>

<body>

<div id="intro">
  <div class="intro-logo">A & S</div>
  <div class="intro-text">A FRIENDSHIP BEYOND TIME</div>
  <div class="loader-line"></div>
</div>

<canvas id="particles" aria-hidden="true"></canvas>

<nav>
  <a class="brand" href="#home">A & S</a>

  <div class="links">
    <a href="#home">الرئيسية</a>
    <a href="#about">حكايتنا</a>
    <a href="#memories">ذكرياتنا</a>
    <a href="#letter">رسالتي</a>
  </div>

  <button class="music" id="music"
    aria-label="تشغيل الموسيقى"
    aria-pressed="false">♫</button>
</nav>

<main>

<section class="hero" id="home">

  <div class="hero-copy">
    <div class="eyebrow">THE ART OF FRIENDSHIP</div>

    <h1>أحمد <span>و</span>صهيب</h1>

    <div class="english-title">
      Two souls, one beautiful story.
    </div>

    <p>
      في زحمة الدنيا، وبين آلاف الوجوه،
      ربنا رزقني بصاحب وجوده في حياتي نعمة.
      مش مجرد صديق بنقضي معاه وقت حلو،
      لكن أخ اختاره قلبي من غير ما تجمعنا صلة دم.
    </p>

    <div class="buttons">
      <a class="btn" href="#letter">
        رسالة من القلب ♡
      </a>

      <a class="btn outline" href="#about">
        اكتشف حكايتنا ↓
      </a>
    </div>
  </div>

  <div class="scene" id="scene">
    <div class="float-wrap">
      <div class="medallion" id="medallion">
        <div class="disc"></div>
        <div class="orbit"></div>
        <div class="orbit second"></div>
        <div class="star">✦</div>

        <div class="monogram">
          A<i>&</i>S
        </div>

        <div class="medallion-caption">
          FRIENDS FOREVER
        </div>
      </div>
    </div>
    <div class="hero-shadow"></div>
  </div>

  <a href="#quote" class="scroll-hint"
    aria-label="الانتقال للأسفل">↓</a>

</section>

<section class="quote-section" id="quote">
  <div class="reveal">
    <div class="mark">“</div>

    <blockquote>
      لم تكن الصداقة يومًا بطول السنين،
      بل بقلبٍ إذا مالت بك الدنيا
      وجدته أول من يميل إليك ليسندك.
    </blockquote>

    <div class="divider">✦</div>

    <div class="quote-sign">
      To my brother, Sohaib.
    </div>
  </div>
</secti