<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Reto Bienestar: ¡Corre por tu Salud!</title>
  <style>
    :root{
      --sky1:#73d7ff;
      --sky2:#dff8ff;
      --grass:#44d66b;
      --ground:#8b5a2b;
      --road:#535c68;
      --roadLine:#f6f1b5;
      --ui:#132238cc;
      --uiSolid:#132238;
      --gold:#ffd54a;
      --good:#22c55e;
      --bad:#ef4444;
      --accent:#7c3aed;
      --white:#ffffff;
      --shadow:0 12px 30px rgba(0,0,0,.18);
    }

    *{
      box-sizing:border-box;
      user-select:none;
      -webkit-user-select:none;
    }

    html,body{
      margin:0;
      width:100%;
      height:100%;
      overflow:hidden;
      font-family:Arial, Helvetica, sans-serif;
      background:linear-gradient(to bottom,var(--sky1),var(--sky2));
    }

    body{
      display:flex;
      align-items:center;
      justify-content:center;
    }

    #game{
      position:relative;
      width:min(1400px,100vw);
      height:min(820px,100vh);
      overflow:hidden;
      background:linear-gradient(to bottom,#81ddff 0%, #d8f8ff 55%, #bff3ff 100%);
      border-radius:24px;
      box-shadow:0 20px 50px rgba(0,0,0,.25);
      border:6px solid rgba(255,255,255,.65);
    }

    .layer{
      position:absolute;
      inset:0;
      overflow:hidden;
      pointer-events:none;
    }

    #sun{
      position:absolute;
      width:120px;
      height:120px;
      border-radius:50%;
      right:80px;
      top:50px;
      background:radial-gradient(circle at 35% 35%, #fff9b0 0%, #ffe66d 35%, #ffc83d 75%);
      box-shadow:0 0 40px #ffd43b;
      animation:sunFloat 5s ease-in-out infinite;
    }

    #sun::before{
      content:"";
      position:absolute;
      inset:-14px;
      border-radius:50%;
      border:8px dashed rgba(255,215,70,.55);
      animation:spin 14s linear infinite;
    }

    .cloud{
      position:absolute;
      width:170px;
      height:56px;
      background:rgba(255,255,255,.92);
      border-radius:40px;
      filter:drop-shadow(0 4px 8px rgba(0,0,0,.08));
    }

    .cloud::before,.cloud::after{
      content:"";
      position:absolute;
      background:rgba(255,255,255,.96);
      border-radius:50%;
    }

    .cloud::before{
      width:70px;
      height:70px;
      left:20px;
      top:-25px;
    }

    .cloud::after{
      width:90px;
      height:90px;
      right:18px;
      top:-35px;
    }

    .bird{
      position:absolute;
      font-size:24px;
      animation:birdFlap .8s infinite alternate;
      opacity:.9;
    }

    #mountains{
      position:absolute;
      inset:0;
      opacity:.85;
      background:
        radial-gradient(circle at 15% 120%, #79b47e 0 22%, transparent 23%),
        radial-gradient(circle at 38% 120%, #6fa871 0 28%, transparent 29%),
        radial-gradient(circle at 60% 120%, #7db883 0 24%, transparent 25%),
        radial-gradient(circle at 82% 120%, #6ca66f 0 30%, transparent 31%);
      transform:translateY(70px);
    }

    .school{
      position:absolute;
      width:220px;
      height:180px;
      right:140px;
      bottom:220px;
      animation:floatTiny 3s ease-in-out infinite;
    }

    .school .base{
      position:absolute;
      left:20px;
      right:20px;
      bottom:0;
      height:110px;
      background:#f4d8a8;
      border:5px solid #8f6a3a;
      border-radius:12px;
      box-shadow:var(--shadow);
    }

    .school .roof{
      position:absolute;
      left:0;
      right:0;
      bottom:96px;
      margin:auto;
      width:0;
      height:0;
      border-left:110px solid transparent;
      border-right:110px solid transparent;
      border-bottom:70px solid #d94b4b;
      filter:drop-shadow(0 6px 8px rgba(0,0,0,.15));
    }

    .school .door{
      position:absolute;
      width:42px;
      height:66px;
      left:calc(50% - 21px);
      bottom:0;
      background:#7c4b24;
      border-radius:10px 10px 0 0;
      border:4px solid #5c3516;
    }

    .school .sign{
      position:absolute;
      left:50%;
      transform:translateX(-50%);
      bottom:122px;
      padding:8px 14px;
      background:#ffffff;
      border-radius:12px;
      border:4px solid #4e7fd8;
      font-weight:800;
      color:#21437a;
      white-space:nowrap;
      box-shadow:var(--shadow);
    }

    .window{
      position:absolute;
      width:36px;
      height:36px;
      background:#8ee3ff;
      border:4px solid #7a5b32;
      border-radius:8px;
      top:18px;
    }

    .w1{left:28px;}
    .w2{left:78px;}
    .w3{right:78px;}
    .w4{right:28px;}

    #world{
      position:absolute;
      inset:0;
      overflow:hidden;
    }

    #track{
      position:absolute;
      left:0;
      right:0;
      bottom:0;
      height:245px;
      background:
        linear-gradient(to top, #6a4622 0 18px, #7f542b 18px 48px, transparent 48px),
        linear-gradient(to right, transparent 0 7%, rgba(255,255,255,.12) 7% 7.5%, transparent 7.5% 100%),
        linear-gradient(to top, #4ac763 0 48px, #50d96d 48px 62px, transparent 62px),
        linear-gradient(to right, #4d5966 0%, #586472 12%, #4e5a67 100%);
    }

    #road{
      position:absolute;
      left:0;
      right:0;
      bottom:46px;
      height:118px;
      background:linear-gradient(to bottom,#616d7a,#444e59);
      border-top:6px solid rgba(255,255,255,.2);
      border-bottom:6px solid rgba(0,0,0,.15);
      overflow:hidden;
    }

    #road::before{
      content:"";
      position:absolute;
      inset:0;
      background:
        repeating-linear-gradient(
          to right,
          transparent 0 70px,
          var(--roadLine) 70px 115px,
          transparent 115px 180px
        );
      animation:roadMove .5s linear infinite;
      opacity:.95;
    }

    #road::after{
      content:"";
      position:absolute;
      left:0;
      right:0;
      top:0;
      bottom:0;
      background:linear-gradient(to bottom, rgba(255,255,255,.10), transparent 35%, rgba(0,0,0,.08));
      pointer-events:none;
    }

    .tree{
      position:absolute;
      bottom:164px;
      width:80px;
      height:150px;
      animation:treeSwing 4s ease-in-out infinite;
    }

    .tree .trunk{
      position:absolute;
      bottom:0;
      left:33px;
      width:16px;
      height:55px;
      background:#7a4a21;
      border-radius:8px;
    }

    .tree .leaf1,.tree .leaf2,.tree .leaf3{
      position:absolute;
      background:#35c759;
      border-radius:50%;
      box-shadow:inset -10px -8px 0 rgba(0,0,0,.08);
    }

    .tree .leaf1{width:55px;height:55px;left:10px;bottom:40px;}
    .tree .leaf2{width:52px;height:52px;left:0;bottom:62px;}
    .tree .leaf3{width:52px;height:52px;left:28px;bottom:70px;}

    .flower{
      position:absolute;
      bottom:56px;
      font-size:24px;
      animation:flowerDance 2.5s ease-in-out infinite;
    }

    .leaf{
      position:absolute;
      top:-30px;
      font-size:18px;
      animation:leafFall linear forwards;
      opacity:.9;
      pointer-events:none;
    }

    #player{
      position:absolute;
      left:170px;
      bottom:150px;
      width:110px;
      height:132px;
      z-index:40;
      transition:transform .12s linear, filter .2s ease;
      transform-origin:center bottom;
      filter:drop-shadow(0 10px 8px rgba(0,0,0,.2));
    }

    #player.turbo{
      filter:drop-shadow(0 0 22px #ffe866) drop-shadow(0 0 36px #ff8a00);
    }

    #player.hit{
      animation:shake .3s linear 1;
    }

    #player .head{
      position:absolute;
      width:48px;
      height:48px;
      left:32px;
      top:8px;
      background:#ffd6a5;
      border-radius:50%;
      border:4px solid #222;
      z-index:3;
    }

    #player .hair{
      position:absolute;
      width:52px;
      height:26px;
      left:30px;
      top:3px;
      background:#2d1e12;
      border-radius:30px 30px 12px 12px;
      z-index:4;
    }

    #player .eye{
      position:absolute;
      width:6px;
      height:6px;
      background:#222;
      border-radius:50%;
      top:25px;
      z-index:5;
    }

    #player .eye.left{left:45px;}
    #player .eye.right{left:60px;}

    #player .smile{
      position:absolute;
      width:16px;
      height:8px;
      border-bottom:3px solid #9b3d3d;
      border-radius:0 0 18px 18px;
      left:47px;
      top:34px;
      z-index:5;
    }

    #player .body{
      position:absolute;
      width:52px;
      height:50px;
      left:28px;
      top:50px;
      background:#4361ee;
      border:4px solid #222;
      border-radius:14px;
      z-index:2;
    }

    #player .arm, #player .leg{
      position:absolute;
      background:#222;
      transform-origin:top center;
      border-radius:8px;
      z-index:1;
    }

    #player .arm{
      width:10px;
      height:42px;
      top:58px;
      background:#ffd6a5;
      border:3px solid #222;
    }

    #player .arm.left{left:20px;}
    #player .arm.right{left:78px;}

    #player .leg{
      width:12px;
      height:46px;
      top:92px;
      background:#1f2937;
      border:3px solid #222;
    }

    #player .leg.left{left:38px;}
    #player .leg.right{left:60px;}

    #player .shoe{
      position:absolute;
      width:24px;
      height:12px;
      background:#ff7f50;
      border:3px solid #222;
      border-radius:12px 14px 10px 10px;
      bottom:6px;
      z-index:2;
    }

    #player .shoe.left{left:28px;}
    #player .shoe.right{left:58px;}

    #player.running .arm.left{animation:armRunL .35s linear infinite;}
    #player.running .arm.right{animation:armRunR .35s linear infinite;}
    #player.running .leg.left{animation:legRunL .35s linear infinite;}
    #player.running .leg.right{animation:legRunR .35s linear infinite;}
    #player.running{animation:bob .35s linear infinite;}

    #player.jumping{
      animation:none;
    }

    #player.jumping .arm.left{transform:rotate(-40deg);}
    #player.jumping .arm.right{transform:rotate(35deg);}
    #player.jumping .leg.left{transform:rotate(20deg);}
    #player.jumping .leg.right{transform:rotate(-20deg);}

    #player.celebrate{
      animation:celebrateBounce .4s ease-in-out infinite;
    }

    #player.celebrate .arm.left{transform:rotate(-55deg);}
    #player.celebrate .arm.right{transform:rotate(55deg);}
    #player.celebrate .leg.left{transform:rotate(10deg);}
    #player.celebrate .leg.right{transform:rotate(-10deg);}

    #player.stumble{
      transform:rotate(12deg);
    }

    #entities{
      position:absolute;
      inset:0;
      z-index:35;
      pointer-events:none;
    }

    .entity{
      position:absolute;
      bottom:156px;
      width:66px;
      height:66px;
      display:flex;
      align-items:center;
      justify-content:center;
      font-size:38px;
      border-radius:18px;
      box-shadow:0 10px 18px rgba(0,0,0,.18);
      animation:floatItem 1.8s ease-in-out infinite;
    }

    .good{
      background:linear-gradient(135deg,#ffffff,#caffdf);
      border:4px solid #43d36a;
    }

    .bad{
      background:linear-gradient(135deg,#fff0f0,#ffd5d5);
      border:4px solid #ff6a6a;
    }

    .spark{
      position:absolute;
      font-size:16px;
      pointer-events:none;
      animation:sparkUp .8s ease-out forwards;
      z-index:80;
    }

    #progressWrap{
      position:absolute;
      top:20px;
      left:50%;
      transform:translateX(-50%);
      width:min(760px,84%);
      z-index:90;
      background:rgba(19,34,56,.72);
      border:4px solid rgba(255,255,255,.42);
      border-radius:999px;
      padding:8px;
      box-shadow:var(--shadow);
      backdrop-filter:blur(8px);
    }

    #progressBar{
      height:24px;
      width:0%;
      border-radius:999px;
      background:linear-gradient(90deg,#22c55e,#ffe866,#ff8a00);
      box-shadow:inset 0 -2px 0 rgba(0,0,0,.15), 0 0 14px rgba(255,214,74,.55);
      transition:width .25s linear;
      position:relative;
      overflow:hidden;
    }

    #progressBar::after{
      content:"";
      position:absolute;
      inset:0;
      background:linear-gradient(120deg,transparent 0 35%, rgba(255,255,255,.45) 45%, transparent 55% 100%);
      animation:shine 2s linear infinite;
    }

    #hud{
      position:absolute;
      top:68px;
      left:18px;
      right:18px;
      display:flex;
      justify-content:space-between;
      align-items:flex-start;
      z-index:90;
      gap:16px;
      pointer-events:none;
    }

    .panel{
      background:var(--ui);
      border:3px solid rgba(255,255,255,.32);
      color:#fff;
      border-radius:20px;
      padding:14px 18px;
      box-shadow:var(--shadow);
      backdrop-filter:blur(8px);
    }

    .stats{
      display:flex;
      gap:14px;
      flex-wrap:wrap;
      max-width:860px;
    }

    .stat{
      min-width:120px;
      padding:10px 14px;
      border-radius:16px;
      background:rgba(255,255,255,.08);
      border:2px solid rgba(255,255,255,.15);
      text-align:center;
    }

    .stat .label{
      font-size:12px;
      opacity:.85;
      font-weight:700;
      letter-spacing:.5px;
    }

    .stat .value{
      font-size:26px;
      font-weight:900;
      margin-top:4px;
    }

    #controls{
      position:absolute;
      bottom:18px;
      left:50%;
      transform:translateX(-50%);
      z-index:92;
      display:flex;
      gap:14px;
      pointer-events:none;
    }

    .controlHint{
      pointer-events:auto;
      background:rgba(19,34,56,.72);
      color:#fff;
      border:3px solid rgba(255,255,255,.28);
      border-radius:18px;
      padding:10px 16px;
      font-size:15px;
      font-weight:800;
      box-shadow:var(--shadow);
    }

    #startScreen, #endScreen, #eventCard, #pauseTip{
      position:absolute;
      inset:0;
      z-index:120;
      display:flex;
      align-items:center;
      justify-content:center;
    }

    .overlay{
      background:linear-gradient(180deg, rgba(28,44,72,.66), rgba(10,18,34,.75));
      backdrop-filter:blur(8px);
    }

    .card{
      width:min(900px,92%);
      background:linear-gradient(180deg,#ffffff,#eef7ff);
      border-radius:28px;
      box-shadow:0 24px 60px rgba(0,0,0,.35);
      border:6px solid #ffffff;
      padding:28px;
      color:#17304f;
      text-align:center;
      position:relative;
      overflow:hidden;
    }

    .card::before{
      content:"";
      position:absolute;
      inset:auto -10% -40% -10%;
      height:220px;
      background:radial-gradient(circle, rgba(124,58,237,.12), transparent 60%);
      pointer-events:none;
    }

    .title{
      font-size:44px;
      font-weight:900;
      margin:8px 0 10px;
      color:#183b62;
      text-shadow:0 2px 0 rgba(255,255,255,.7);
    }

    .subtitle{
      font-size:20px;
      line-height:1.4;
      max-width:760px;
      margin:0 auto 20px;
      color:#34577d;
      font-weight:700;
    }

    .emojiHero{
      font-size:72px;
      animation:bob 1.2s ease-in-out infinite;
    }

    .bigBtn, .answerBtn{
      border:none;
      cursor:pointer;
      border-radius:20px;
      font-weight:900;
      transition:transform .15s ease, box-shadow .15s ease, filter .15s ease;
      box-shadow:0 12px 22px rgba(0,0,0,.16);
      font-family:inherit;
    }

    .bigBtn:hover, .answerBtn:hover{
      transform:translateY(-3px) scale(1.02);
      filter:brightness(1.03);
    }

    .bigBtn:active, .answerBtn:active{
      transform:translateY(1px) scale(.99);
    }

    .bigBtn{
      font-size:26px;
      padding:18px 28px;
      color:#fff;
      background:linear-gradient(180deg,#7c3aed,#5b21b6);
      border:4px solid #d9c6ff;
      margin-top:10px;
    }

    #startGrid{
      display:grid;
      grid-template-columns:repeat(3,1fr);
      gap:14px;
      margin:22px 0 16px;
      text-align:left;
    }

    .feature{
      background:#f4fbff;
      border:3px solid #d7efff;
      border-radius:18px;
      padding:14px;
      font-weight:800;
      color:#28537d;
    }

    #eventBox{
      max-width:860px;
    }

    #eventIcon{
      font-size:82px;
      margin-bottom:8px;
      animation:floatTiny 2s ease-in-out infinite;
    }

    #eventQuestion{
      font-size:34px;
      font-weight:900;
      color:#153657;
      margin-bottom:22px;
    }

    #eventAnswers{
      display:grid;
      grid-template-columns:1fr;
      gap:14px;
      max-width:640px;
      margin:0 auto;
    }

    .answerBtn{
      font-size:28px;
      padding:18px 18px;
      color:#16324f;
      background:linear-gradient(180deg,#ffffff,#e7f5ff);
      border:4px solid #c6e8ff;
    }

    .answerBtn.correctFlash{
      background:linear-gradient(180deg,#c5ffd6,#74e68e);
      border-color:#2dbd59;
    }

    .answerBtn.wrongFlash{
      background:linear-gradient(180deg,#ffd0d0,#ff8e8e);
      border-color:#eb4d4b;
    }

    #feedbackBanner{
      position:absolute;
      top:150px;
      left:50%;
      transform:translateX(-50%);
      z-index:110;
      padding:14px 22px;
      border-radius:18px;
      color:#fff;
      font-size:24px;
      font-weight:900;
      box-shadow:var(--shadow);
      opacity:0;
      pointer-events:none;
      transition:opacity .25s ease, transform .25s ease;
    }

    #feedbackBanner.show{
      opacity:1;
      transform:translateX(-50%) translateY(-8px);
    }

    #feedbackBanner.good{
      background:linear-gradient(180deg,#2dd26f,#159947);
      border:4px solid #d8ffe7;
    }

    #feedbackBanner.bad{
      background:linear-gradient(180deg,#ff6767,#d93636);
      border:4px solid #ffd6d6;
    }

    #endStats{
      margin:20px auto 10px;
      width:min(700px,100%);
      border-collapse:separate;
      border-spacing:0 12px;
    }

    #endStats td{
      background:#f3faff;
      padding:16px;
      font-size:22px;
      font-weight:900;
      color:#23476e;
      border-top:3px solid #d4ecff;
      border-bottom:3px solid #d4ecff;
    }

    #endStats td:first-child{
      border-left:3px solid #d4ecff;
      border-radius:18px 0 0 18px;
      text-align:left;
    }

    #endStats td:last-child{
      border-right:3px solid #d4ecff;
      border-radius:0 18px 18px 0;
      text-align:right;
    }

    #stars{
      font-size:42px;
      letter-spacing:6px;
      margin:10px 0 8px;
    }

    .hidden{
      display:none !important;
    }

    #particles, #confettiLayer{
      position:absolute;
      inset:0;
      pointer-events:none;
      z-index:100;
      overflow:hidden;
    }

    .particle{
      position:absolute;
      border-radius:50%;
      pointer-events:none;
      animation:particlePop .8s ease-out forwards;
    }

    .confetti{
      position:absolute;
      width:14px;
      height:22px;
      top:-30px;
      opacity:.95;
      animation:confettiFall linear forwards;
    }

    #pauseTip{
      align-items:flex-start;
      justify-content:flex-end;
      padding:16px;
      pointer-events:none;
      z-index:95;
    }

    #pauseTip .panel{
      font-weight:900;
      color:#fff;
    }

    @keyframes roadMove{
      from{transform:translateX(0);}
      to{transform:translateX(-180px);}
    }

    @keyframes sunFloat{
      0%,100%{transform:translateY(0) scale(1);}
      50%{transform:translateY(8px) scale(1.03);}
    }

    @keyframes spin{
      from{transform:rotate(0deg);}
      to{transform:rotate(360deg);}
    }

    @keyframes birdFlap{
      from{transform:translateY(0) scale(1);}
      to{transform:translateY(-6px) scale(1.08);}
    }

    @keyframes treeSwing{
      0%,100%{transform:rotate(0deg);}
      50%{transform:rotate(2deg);}
    }

    @keyframes flowerDance{
      0%,100%{transform:rotate(0deg) translateY(0);}
      50%{transform:rotate(5deg) translateY(-2px);}
    }

    @keyframes floatItem{
      0%,100%{transform:translateY(0);}
      50%{transform:translateY(-10px);}
    }

    @keyframes floatTiny{
      0%,100%{transform:translateY(0);}
      50%{transform:translateY(-6px);}
    }

    @keyframes bob{
      0%,100%{transform:translateY(0);}
      50%{transform:translateY(-3px);}
    }

    @keyframes armRunL{
      0%{transform:rotate(30deg);}
      50%{transform:rotate(-35deg);}
      100%{transform:rotate(30deg);}
    }

    @keyframes armRunR{
      0%{transform:rotate(-35deg);}
      50%{transform:rotate(30deg);}
      100%{transform:rotate(-35deg);}
    }

    @keyframes legRunL{
      0%{transform:rotate(-28deg);}
      50%{transform:rotate(24deg);}
      100%{transform:rotate(-28deg);}
    }

    @keyframes legRunR{
      0%{transform:rotate(24deg);}
      50%{transform:rotate(-28deg);}
      100%{transform:rotate(24deg);}
    }

    @keyframes celebrateBounce{
      0%,100%{transform:translateY(0) scale(1);}
      50%{transform:translateY(-8px) scale(1.04);}
    }

    @keyframes shake{
      0%,100%{transform:translateX(0);}
      25%{transform:translateX(-5px);}
      50%{transform:translateX(5px);}
      75%{transform:translateX(-3px);}
    }

    @keyframes sparkUp{
      from{opacity:1;transform:translateY(0) scale(.8);}
      to{opacity:0;transform:translateY(-40px) scale(1.4);}
    }

    @keyframes particlePop{
      from{opacity:1; transform:translate(0,0) scale(1);}
      to{opacity:0; transform:translate(var(--dx),var(--dy)) scale(.2);}
    }

    @keyframes leafFall{
      from{transform:translateY(-20px) rotate(0deg);}
      to{transform:translateY(900px) translateX(var(--leafX)) rotate(540deg);}
    }

    @keyframes confettiFall{
      from{transform:translateY(-40px) rotate(0deg);}
      to{transform:translateY(920px) translateX(var(--confX)) rotate(900deg);}
    }

    @keyframes shine{
      from{transform:translateX(-120%);}
      to{transform:translateX(120%);}
    }

    @media (max-width: 900px){
      #game{
        border-radius:0;
        border:none;
        width:100vw;
        height:100vh;
      }

      .title{font-size:34px;}
      .subtitle{font-size:17px;}
      #eventQuestion{font-size:26px;}
      .answerBtn{font-size:22px;}
      #startGrid{grid-template-columns:1fr;}
      #player{left:90px; transform:scale(.9);}
      .stats{max-width:100%;}
      .stat{min-width:95px;}
      #hud{top:76px;}
    }
  </style>
</head>
<body>
  <div id="game">
    <div class="layer" id="skyLayer">
      <div id="sun"></div>
      <div id="mountains"></div>

      <div class="cloud" style="top:70px; left:120px;"></div>
      <div class="cloud" style="top:120px; left:460px; transform:scale(.8);"></div>
      <div class="cloud" style="top:85px; left:860px; transform:scale(1.1);"></div>

      <div class="bird" style="top:130px; left:250px;">🐦</div>
      <div class="bird" style="top:160px; left:720px;">🐦</div>
      <div class="bird" style="top:110px; left:1020px;">🐦</div>

      <div class="school">
        <div class="roof"></div>
        <div class="base">
          <div class="window w1"></div>
          <div class="window w2"></div>
          <div class="window w3"></div>
          <div class="window w4"></div>
          <div class="door"></div>
        </div>
        <div class="sign">🏫 ESCUELA</div>
      </div>
    </div>

    <div id="world">
      <div id="track"></div>
      <div id="road"></div>

      <div class="tree" style="left:60px;">
        <div class="trunk"></div><div class="leaf1"></div><div class="leaf2"></div><div class="leaf3"></div>
      </div>
      <div class="tree" style="left:320px; transform:scale(.9);">
        <div class="trunk"></div><div class="leaf1"></div><div class="leaf2"></div><div class="leaf3"></div>
      </div>
      <div class="tree" style="left:620px; transform:scale(1.05);">
        <div class="trunk"></div><div class="leaf1"></div><div class="leaf2"></div><div class="leaf3"></div>
      </div>
      <div class="tree" style="left:980px;">
        <div class="trunk"></div><div class="leaf1"></div><div class="leaf2"></div><div class="leaf3"></div>
      </div>
      <div class="tree" style="left:1220px; transform:scale(.95);">
        <div class="trunk"></div><div class="leaf1"></div><div class="leaf2"></div><div class="leaf3"></div>
      </div>

      <div class="flower" style="left:50px;">🌸</div>
      <div class="flower" style="left:140px;">🌼</div>
      <div class="flower" style="left:230px;">🌷</div>
      <div class="flower" style="left:410px;">🌸</div>
      <div class="flower" style="left:540px;">🌼</div>
      <div class="flower" style="left:680px;">🌷</div>
      <div class="flower" style="left:840px;">🌸</div>
      <div class="flower" style="left:1000px;">🌼</div>
      <div class="flower" style="left:1180px;">🌷</div>
      <div class="flower" style="left:1320px;">🌸</div>

      <div id="entities"></div>

      <div id="player" class="running">
        <div class="hair"></div>
        <div class="head"></div>
        <div class="eye left"></div>
        <div class="eye right"></div>
        <div class="smile"></div>
        <div class="body"></div>
        <div class="arm left"></div>
        <div class="arm right"></div>
        <div class="leg left"></div>
        <div class="leg right"></div>
        <div class="shoe left"></div>
        <div class="shoe right"></div>
      </div>
    </div>

    <div id="progressWrap">
      <div id="progressBar"></div>
    </div>

    <div id="hud">
      <div class="panel stats">
        <div class="stat">
          <div class="label">PUNTAJE</div>
          <div class="value" id="score">0</div>
        </div>
        <div class="stat">
          <div class="label">SALUDABLES</div>
          <div class="value" id="goodCount">0</div>
        </div>
        <div class="stat">
          <div class="label">OBSTÁCULOS EVITADOS</div>
          <div class="value" id="avoidedCount">0</div>
        </div>
        <div class="stat">
          <div class="label">VELOCIDAD</div>
          <div class="value" id="speedLabel">1.0x</div>
        </div>
        <div class="stat">
          <div class="label">TIEMPO</div>
          <div class="value" id="timeLabel">0:00</div>
        </div>
      </div>

      <div class="panel">
        <div style="font-size:14px; font-weight:900;">CONTROLES</div>
        <div style="margin-top:6px; font-size:18px; font-weight:900;">Espacio / ↑ / Tap para saltar</div>
      </div>
    </div>

    <div id="feedbackBanner"></div>

    <div id="controls">
      <div class="controlHint">⬆ Saltar</div>
      <div class="controlHint">💚 Elige bienestar</div>
      <div class="controlHint">🏫 Llega a la escuela</div>
    </div>

    <div id="particles"></div>
    <div id="confettiLayer"></div>

    <div id="startScreen" class="overlay">
      <div class="card">
        <div class="emojiHero">🎮🏃</div>
        <div class="title">Reto Bienestar: ¡Corre por tu Salud!</div>
        <div class="subtitle">
          Corre hacia la escuela, recoge hábitos saludables, evita riesgos y toma buenas decisiones para cuidar tu bienestar emocional, el autocuidado y la prevención de adicciones.
        </div>

        <div id="startGrid">
          <div class="feature">🍎 Cada objeto saludable suma <b>100 puntos</b>.</div>
          <div class="feature">🚬 Cada obstáculo resta <b>50 puntos</b> y te frena.</div>
          <div class="feature">🧠 Cada 20 segundos habrá decisiones importantes.</div>
          <div class="feature">✨ Respuesta correcta: <b>Turbo 5 segundos</b>.</div>
          <div class="feature">🐌 Respuesta incorrecta: <b>Ralentización</b>.</div>
          <div class="feature">🏆 Llega a la meta con el mejor puntaje posible.</div>
        </div>

        <button id="startBtn" class="bigBtn">▶ Iniciar misión</button>
      </div>
    </div>

    <div id="eventCard" class="overlay hidden">
      <div id="eventBox" class="card">
        <div id="eventIcon">🧠</div>
        <div id="eventQuestion">Pregunta</div>
        <div id="eventAnswers"></div>
      </div>
    </div>

    <div id="endScreen" class="overlay hidden">
      <div class="card">
        <div class="emojiHero">🏆</div>
        <div class="title">MISIÓN COMPLETADA</div>
        <div class="subtitle">Llegaste a la escuela tomando decisiones que fortalecen tu bienestar.</div>

        <table id="endStats">
          <tr><td>Puntaje final</td><td id="finalScore">0</td></tr>
          <tr><td>Objetos saludables recogidos</td><td id="finalGoods">0</td></tr>
          <tr><td>Obstáculos evitados</td><td id="finalAvoided">0</td></tr>
          <tr><td>Tiempo</td><td id="finalTime">0:00</td></tr>
          <tr><td>Calificación</td><td id="finalGrade">A</td></tr>
        </table>

        <div id="stars">⭐⭐⭐⭐⭐</div>
        <button id="restartBtn" class="bigBtn">🔄 Jugar otra vez</button>
      </div>
    </div>

    <div id="pauseTip">
      <div class="panel">🔊 Haz clic primero para activar audio</div>
    </div>
  </div>

  <script>
    const game = document.getElementById("game");
    const entitiesEl = document.getElementById("entities");
    const particlesEl = document.getElementById("particles");
    const confettiLayer = document.getElementById("confettiLayer");
    const player = document.getElementById("player");
    const progressBar = document.getElementById("progressBar");
    const scoreEl = document.getElementById("score");
    const goodCountEl = document.getElementById("goodCount");
    const avoidedCountEl = document.getElementById("avoidedCount");
    const speedLabelEl = document.getElementById("speedLabel");
    const timeLabelEl = document.getElementById("timeLabel");
    const startScreen = document.getElementById("startScreen");
    const endScreen = document.getElementById("endScreen");
    const eventCard = document.getElementById("eventCard");
    const eventQuestion = document.getElementById("eventQuestion");
    const eventAnswers = document.getElementById("eventAnswers");
    const eventIcon = document.getElementById("eventIcon");
    const feedbackBanner = document.getElementById("feedbackBanner");
    const startBtn = document.getElementById("startBtn");
    const restartBtn = document.getElementById("restartBtn");

    const finalScore = document.getElementById("finalScore");
    const finalGoods = document.getElementById("finalGoods");
    const finalAvoided = document.getElementById("finalAvoided");
    const finalTime = document.getElementById("finalTime");
    const finalGrade = document.getElementById("finalGrade");
    const stars = document.getElementById("stars");

    const GAME_DURATION = 240;
    const EVENT_INTERVAL = 20;
    const PLAYER_X = 170;
    const GROUND_Y = 150;
    const GRAVITY = 0.9;
    const JUMP_POWER = 18;

    const goodObjects = [
      { icon:"🍎", name:"Manzana" },
      { icon:"💧", name:"Agua" },
      { icon:"❤️", name:"Corazón" },
      { icon:"👟", name:"Tenis" },
      { icon:"😊", name:"Felicidad" },
      { icon:"📚", name:"Agenda" },
      { icon:"🌙", name:"Dormir" }
    ];

    const badObjects = [
      { icon:"🚬", name:"Vapeador" },
      { icon:"🍺", name:"Alcohol" },
      { icon:"💊", name:"Drogas" },
      { icon:"📱", name:"Exceso de celular" },
      { icon:"😴", name:"Desvelo" },
      { icon:"😡", name:"Estrés" }
    ];

    const events = [
      {
        icon:"🧠",
        question:"Un amigo te ofrece vapear.",
        answers:[
          { text:"🟢 Decir NO", correct:true },
          { text:"🔴 Probarlo", correct:false },
          { text:"🔴 Aceptarlo", correct:false }
        ]
      },
      {
        icon:"😰",
        question:"Te sientes muy estresado.",
        answers:[
          { text:"✅ Organizar mi tiempo", correct:true },
          { text:"❌ No dormir", correct:false },
          { text:"❌ Saltarme comidas", correct:false }
        ]
      },
      {
        icon:"📱",
        question:"Llevas demasiado tiempo en el celular.",
        answers:[
          { text:"✅ Tomar un descanso y moverme", correct:true },
          { text:"❌ Seguir toda la noche", correct:false },
          { text:"❌ Ignorar mis tareas", correct:false }
        ]
      },
      {
        icon:"💤",
        question:"Mañana hay escuela y ya es tarde.",
        answers:[
          { text:"✅ Dormir a tiempo", correct:true },
          { text:"❌ Desvelarme viendo videos", correct:false },
          { text:"❌ Tomar bebidas para no dormir", correct:false }
        ]
      },
      {
        icon:"🍽️",
        question:"Tienes muchas tareas y poco tiempo.",
        answers:[
          { text:"✅ Comer bien y planear", correct:true },
          { text:"❌ Saltarme comidas", correct:false },
          { text:"❌ Rendirme por estrés", correct:false }
        ]
      },
      {
        icon:"🤝",
        question:"Tus amigos quieren hacer algo riesgoso.",
        answers:[
          { text:"✅ Alejarme y buscar apoyo", correct:true },
          { text:"❌ Seguirlos por presión", correct:false },
          { text:"❌ Ocultarlo siempre", correct:false }
        ]
      }
    ];

    let state = {};

    function resetState(){
      state = {
        running:false,
        gameOver:false,
        paused:false,
        score:0,
        collected:0,
        avoided:0,
        elapsed:0,
        distance:0,
        distanceTarget:5200,
        baseSpeed:8,
        speed:8,
        speedFactor:1,
        turboUntil:0,
        slowUntil:0,
        lastTime:0,
        spawnTimer:0,
        eventTimer:0,
        leafTimer:0,
        isJumping:false,
        y:0,
        vy:0,
        entities:[],
        audioReady:false
      };
    }

    resetState();

    function updateHUD(){
      scoreEl.textContent = state.score;
      goodCountEl.textContent = state.collected;
      avoidedCountEl.textContent = state.avoided;
      speedLabelEl.textContent = (state.speed / state.baseSpeed).toFixed(1) + "x";
      timeLabelEl.textContent = formatTime(Math.floor(state.elapsed));
      progressBar.style.width = Math.min(100, (state.distance / state.distanceTarget) * 100) + "%";
    }

    function formatTime(sec){
      const m = Math.floor(sec / 60);
      const s = sec % 60;
      return m + ":" + String(s).padStart(2,"0");
    }

    function rand(min,max){
      return Math.random() * (max - min) + min;
    }

    function choice(arr){
      return arr[Math.floor(Math.random() * arr.length)];
    }

    function jump(){
      if(!state.running || state.paused || state.gameOver) return;
      if(state.isJumping) return;
      state.isJumping = true;
      state.vy = JUMP_POWER;
      player.classList.add("jumping");
      sound.jump();
      createBurst(PLAYER_X + 40, 270, ["#ffffff","#8ee3ff","#ffe66d"], 12);
    }

    function spawnEntity(forceType = null){
      const type = forceType || (Math.random() < 0.58 ? "good" : "bad");
      const data = type === "good" ? choice(goodObjects) : choice(badObjects);
      const el = document.createElement("div");
      el.className = "entity " + type;
      el.textContent = data.icon;
      const entity = {
        el,
        type,
        icon:data.icon,
        name:data.name,
        x:game.clientWidth + rand(0, 200),
        y:156 + rand(-8, 8),
        w:66,
        h:66,
        passed:false
      };
      el.style.left = entity.x + "px";
      el.style.bottom = entity.y + "px";
      entitiesEl.appendChild(el);
      state.entities.push(entity);
    }

    function rectsOverlap(a,b){
      return (
        a.x < b.x + b.w &&
        a.x + a.w > b.x &&
        a.y < b.y + b.h &&
        a.y + a.h > b.y
      );
    }

    function playerRect(){
      return {
        x:PLAYER_X + 18,
        y:GROUND_Y + state.y + 8,
        w:68,
        h:112
      };
    }

    function collectEntity(entity){
      if(entity.type === "good"){
        state.score += 100;
        state.collected += 1;
        state.speed = Math.min(state.speed + 0.25, 15.5);
        createScoreSpark(entity.x, entity.y, "+100 ✨", true);
        createBurst(entity.x + 25, game.clientHeight - entity.y - 80, ["#7cffb2","#fff178","#ffffff"], 16);
        sound.collect();
      }else{
        state.score = Math.max(0, state.score - 50);
        state.speed = Math.max(5.6, state.speed - 0.6);
        player.classList.remove("hit");
        void player.offsetWidth;
        player.classList.add("hit");
        player.classList.add("stumble");
        setTimeout(() => player.classList.remove("stumble"), 280);
        createScoreSpark(entity.x, entity.y, "-50 💥", false);
        createBurst(entity.x + 18, game.clientHeight - entity.y - 70, ["#ff8e8e","#ffdbdb","#ffd166"], 16);
        sound.error();
      }
      entity.el.remove();
      state.entities = state.entities.filter(e => e !== entity);
      updateHUD();
    }

    function createScoreSpark(x, bottom, text, good){
      const s = document.createElement("div");
      s.className = "spark";
      s.textContent = text;
      s.style.left = x + "px";
      s.style.bottom = (bottom + 70) + "px";
      s.style.color = good ? "#0f9d58" : "#e53935";
      s.style.fontWeight = "900";
      s.style.fontSize = "24px";
      game.appendChild(s);
      setTimeout(() => s.remove(), 850);
    }

    function createBurst(x,y,colors,count){
      for(let i=0;i<count;i++){
        const p = document.createElement("div");
        p.className = "particle";
        p.style.left = x + "px";
        p.style.top = y + "px";
        const size = rand(6,14);
        p.style.width = size + "px";
        p.style.height = size + "px";
        p.style.background = choice(colors);
        p.style.setProperty("--dx", rand(-70,70) + "px");
        p.style.setProperty("--dy", rand(-65,65) + "px");
        particlesEl.appendChild(p);
        setTimeout(() => p.remove(), 820);
      }
    }

    function createLeaf(){
      const leaf = document.createElement("div");
      leaf.className = "leaf";
      leaf.textContent = choice(["🍃","🍂","🌿"]);
      leaf.style.left = rand(0, game.clientWidth) + "px";
      leaf.style.animationDuration = rand(4.5,8) + "s";
      leaf.style.setProperty("--leafX", rand(-150,150) + "px");
      game.appendChild(leaf);
      setTimeout(() => leaf.remove(), 8500);
    }

    function createConfetti(){
      for(let i=0;i<120;i++){
        const c = document.createElement("div");
        c.className = "confetti";
        c.style.left = rand(0, game.clientWidth) + "px";
        c.style.background = choice(["#ff5d8f","#ffd93d","#6bcbef","#7c4dff","#5be37d","#ff8a00"]);
        c.style.animationDuration = rand(2.8,5.8) + "s";
        c.style.setProperty("--confX", rand(-240,240) + "px");
        c.style.transform = "rotate(" + rand(0,360) + "deg)";
        confettiLayer.appendChild(c);
        setTimeout(() => c.remove(), 6200);
      }
    }

    function showFeedback(text, good){
      feedbackBanner.textContent = text;
      feedbackBanner.className = "";
      feedbackBanner.id = "feedbackBanner";
      feedbackBanner.classList.add("show", good ? "good" : "bad");
      setTimeout(() => {
        feedbackBanner.classList.remove("show");
      }, 1800);
    }

    function showEvent(){
      if(state.gameOver) return;
      state.paused = true;
      eventCard.classList.remove("hidden");
      const ev = choice(events);
      eventIcon.textContent = ev.icon;
      eventQuestion.textContent = ev.question;
      eventAnswers.innerHTML = "";

      ev.answers.forEach(ans => {
        const btn = document.createElement("button");
        btn.className = "answerBtn";
        btn.textContent = ans.text;
        btn.onclick = () => resolveEvent(ans.correct, btn);
        eventAnswers.appendChild(btn);
      });
    }

    function resolveEvent(correct, btn){
      [...eventAnswers.children].forEach(b => b.disabled = true);
      btn.classList.add(correct ? "correctFlash" : "wrongFlash");

      if(correct){
        state.turboUntil = state.elapsed + 5;
        state.slowUntil = 0;
        player.classList.add("turbo");
        showFeedback("✨ ¡Excelente decisión! Turbo activado por 5 segundos", true);
        sound.turbo();
        createBurst(game.clientWidth / 2, game.clientHeight / 2, ["#ffe866","#ffffff","#6bffb0"], 30);
      }else{
        state.slowUntil = state.elapsed + 5;
        state.turboUntil = 0;
        player.classList.remove("turbo");
        showFeedback("🐌 Mala decisión. Tu carrera se hace más lenta", false);
        sound.error();
        createBurst(game.clientWidth / 2, game.clientHeight / 2, ["#ff8e8e","#ffd5d5","#ffffff"], 22);
      }

      setTimeout(() => {
        eventCard.classList.add("hidden");
        state.paused = false;
      }, 1200);
    }

    function endGame(){
      state.running = false;
      state.gameOver = true;
      player.classList.remove("running", "jumping", "stumble", "hit");
      player.classList.add("celebrate");
      finalScore.textContent = state.score;
      finalGoods.textContent = state.collected;
      finalAvoided.textContent = state.avoided;
      finalTime.textContent = formatTime(Math.floor(state.elapsed));

      const grade = getGrade(state.score);
      finalGrade.textContent = grade.label;
      stars.textContent = grade.stars;

      endScreen.classList.remove("hidden");
      createConfetti();
      sound.victory();
    }

    function getGrade(score){
      if(score >= 2600) return { label:"A+ Excelente bienestar", stars:"⭐⭐⭐⭐⭐" };
      if(score >= 2000) return { label:"A Muy bien", stars:"⭐⭐⭐⭐⭐" };
      if(score >= 1500) return { label:"B Buen trabajo", stars:"⭐⭐⭐⭐" };
      if(score >= 1000) return { label:"C Puedes mejorar", stars:"⭐⭐⭐" };
      return { label:"D Sigue practicando", stars:"⭐⭐" };
    }

    function updatePlayer(dt){
      if(state.isJumping){
        state.y += state.vy;
        state.vy -= GRAVITY;
        if(state.y <= 0){
          state.y = 0;
          state.vy = 0;
          state.isJumping = false;
          player.classList.remove("jumping");
        }
      }

      player.style.bottom = (GROUND_Y + state.y) + "px";
    }

    function updateEntities(dt){
      const pRect = playerRect();

      for(let i = state.entities.length - 1; i >= 0; i--){
        const e = state.entities[i];
        e.x -= state.speed * dt * 60;
        e.el.style.left = e.x + "px";

        const eRect = {
          x:e.x + 6,
          y:e.y + 2,
          w:54,
          h:54
        };

        if(rectsOverlap(pRect, eRect)){
          collectEntity(e);
          continue;
        }

        if(!e.passed && e.x + e.w < PLAYER_X){
          if(e.type === "bad"){
            state.avoided += 1;
            updateHUD();
          }
          e.passed = true;
        }

        if(e.x < -120){
          e.el.remove();
          state.entities.splice(i,1);
        }
      }
    }

    function updateSpeedEffects(){
      let mult = 1;
      if(state.elapsed < state.turboUntil){
        mult = 1.55;
        player.classList.add("turbo");
      }else if(state.elapsed < state.slowUntil){
        mult = 0.7;
        player.classList.remove("turbo");
      }else{
        player.classList.remove("turbo");
      }
      state.speedFactor = mult;
      state.speed = Math.min(Math.max(state.speed, 5.6), 15.5);
    }

    function animateBackground(){
      const clouds = document.querySelectorAll(".cloud");
      clouds.forEach((cloud, i) => {
        const left = parseFloat(cloud.dataset.x || cloud.offsetLeft);
        const speed = (0.18 + i * 0.05) * state.speedFactor;
        let x = left - speed;
        if(x < -220) x = game.clientWidth + rand(20,120);
        cloud.dataset.x = x;
        cloud.style.left = x + "px";
      });

      const birds = document.querySelectorAll(".bird");
      birds.forEach((bird, i) => {
        const left = parseFloat(bird.dataset.x || bird.offsetLeft);
        let x = left - (0.45 + i * 0.1);
        if(x < -60) x = game.clientWidth + rand(20,160);
        bird.dataset.x = x;
        bird.style.left = x + "px";
      });
    }

    function gameLoop(ts){
      if(!state.lastTime) state.lastTime = ts;
      const dt = Math.min(0.032, (ts - state.lastTime) / 1000);
      state.lastTime = ts;

      if(state.running && !state.gameOver){
        if(!state.paused){
          state.elapsed += dt;
          state.distance += state.speed * state.speedFactor * dt * 7.5;

          updateSpeedEffects();
          updatePlayer(dt);
          updateEntities(dt);
          animateBackground();

          state.spawnTimer += dt;
          state.eventTimer += dt;
          state.leafTimer += dt;

          const spawnGap = Math.max(0.7, 1.35 - ((state.speed - state.baseSpeed) * 0.05));
          if(state.spawnTimer >= spawnGap){
            state.spawnTimer = 0;
            spawnEntity();
            if(Math.random() < 0.22) spawnEntity(Math.random() < 0.65 ? "good" : "bad");
          }

          if(state.eventTimer >= EVENT_INTERVAL){
            state.eventTimer = 0;
            showEvent();
          }

          if(state.leafTimer >= 0.45){
            state.leafTimer = 0;
            createLeaf();
          }

          if(Math.random() < 0.06){
            createBurst(rand(PLAYER_X + 10, PLAYER_X + 85), rand(320, 420), ["rgba(255,255,255,.8)","rgba(255,230,102,.9)"], 2);
          }

          if(state.elapsed >= GAME_DURATION || state.distance >= state.distanceTarget){
            endGame();
          }
        }

        updateHUD();
      }

      requestAnimationFrame(gameLoop);
    }

    function clearGame(){
      state.entities.forEach(e => e.el.remove());
      state.entities = [];
      particlesEl.innerHTML = "";
      confettiLayer.innerHTML = "";
      document.querySelectorAll(".leaf, .spark, .particle, .confetti").forEach(el => el.remove());
    }

    function startGame(){
      clearGame();
      resetState();
      updateHUD();
      startScreen.classList.add("hidden");
      endScreen.classList.add("hidden");
      eventCard.classList.add("hidden");
      player.className = "running";
      player.style.bottom = GROUND_Y + "px";
      state.running = true;
      state.lastTime = 0;
      initAudio();
      sound.musicStart();
      document.getElementById("pauseTip").classList.add("hidden");
    }

    startBtn.addEventListener("click", startGame);
    restartBtn.addEventListener("click", startGame);

    window.addEventListener("keydown", (e) => {
      if(e.code === "Space" || e.code === "ArrowUp"){
        e.preventDefault();
        jump();
      }
    });

    game.addEventListener("pointerdown", () => {
      if(!state.running) return;
      if(state.paused) return;
      jump();
    });

    requestAnimationFrame(gameLoop);

    let audioCtx = null;
    let masterGain = null;
    let musicInterval = null;
    let stepInterval = null;

    function initAudio(){
      if(audioCtx) {
        if(audioCtx.state === "suspended") audioCtx.resume();
        return;
      }

      const AC = window.AudioContext || window.webkitAudioContext;
      if(!AC) return;

      audioCtx = new AC();
      masterGain = audioCtx.createGain();
      masterGain.gain.value = 0.12;
      masterGain.connect(audioCtx.destination);
      state.audioReady = true;
    }

    function tone(freq, duration, type="sine", gain=0.06, when=0){
      if(!audioCtx || !masterGain) return;
      const osc = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime + when);
      g.gain.setValueAtTime(0.0001, audioCtx.currentTime + when);
      g.gain.exponentialRampToValueAtTime(gain, audioCtx.currentTime + when + 0.01);
      g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + when + duration);
      osc.connect(g);
      g.connect(masterGain);
      osc.start(audioCtx.currentTime + when);
      osc.stop(audioCtx.currentTime + when + duration + 0.02);
    }

    const sound = {
      jump(){
        tone(420, 0.12, "square", 0.05, 0);
        tone(620, 0.12, "square", 0.04, 0.05);
      },
      collect(){
        tone(700, 0.09, "triangle", 0.05, 0);
        tone(980, 0.12, "triangle", 0.04, 0.06);
      },
      error(){
        tone(240, 0.12, "sawtooth", 0.06, 0);
        tone(180, 0.18, "sawtooth", 0.05, 0.08);
      },
      turbo(){
        tone(520, 0.08, "square", 0.05, 0);
        tone(720, 0.08, "square", 0.05, 0.07);
        tone(980, 0.14, "square", 0.05, 0.14);
      },
      victory(){
        const notes = [523,659,784,1046];
        notes.forEach((n,i) => tone(n, 0.22, "triangle", 0.06, i * 0.12));
      },
      musicStart(){
        if(!audioCtx) return;

        if(musicInterval) clearInterval(musicInterval);
        if(stepInterval) clearInterval(stepInterval);

        const melody = [523,659,587,698,659,784,698,659];
        let idx = 0;
        musicInterval = setInterval(() => {
          if(!state.running || state.gameOver) return;
          if(state.paused) return;
          const n = melody[idx % melody.length];
          tone(n, 0.18, "triangle", 0.025, 0);
          tone(n / 2, 0.22, "sine", 0.015, 0);
          idx++;
        }, 340);

        stepInterval = setInterval(() => {
          if(!state.running || state.gameOver) return;
          if(state.paused) return;
          if(state.isJumping) return;
          tone(120, 0.04, "square", 0.02, 0);
        }, 190);
      }
    };

    updateHUD();
  </script>
</body>
</html>
