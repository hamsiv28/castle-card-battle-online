<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Castle Card Battle V66</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;width:100%;height:100%;overflow:hidden;font-family:Arial,sans-serif;background:#0b2b65;color:#fff;user-select:none}
button{border:0;border-radius:14px;padding:12px 16px;font-weight:900;background:#ffd23f;color:#111;box-shadow:0 5px 0 #9b6414}
button:active{transform:translateY(3px);box-shadow:0 2px 0 #9b6414}
#game{display:block;width:100vw;height:100vh;background:#2f8f3a}
#lobby{position:fixed;inset:0;z-index:10;background:linear-gradient(#2b7df0,#0b2b65);display:flex;flex-direction:column;padding:12px;gap:10px}
.top{display:flex;justify-content:space-between;align-items:center;background:rgba(0,0,0,.25);padding:10px;border-radius:16px}
.name{font-size:20px;font-weight:900}
.stats{display:flex;gap:8px;font-weight:900}
.stat{background:#173f9f;padding:8px 10px;border-radius:12px}
.arena{height:210px;border:3px solid rgba(255,255,255,.25);border-radius:24px;background:radial-gradient(circle,#67d46f,#18853a);position:relative;overflow:hidden}
.river{position:absolute;left:0;right:0;top:48%;height:25px;background:#188bd4}
.bridge{position:absolute;top:43%;width:80px;height:45px;background:#8b5a2b;border:3px solid #4b2a12;border-radius:8px}
.bridge.l{left:20%}.bridge.r{right:20%}
.tower{position:absolute;width:38px;height:45px;background:#aaa;border:2px solid #333;border-radius:8px}
.t1{left:20%;top:18%}.t2{right:20%;top:18%}.t3{left:50%;top:7%;transform:translateX(-50%)}
.t4{left:20%;bottom:16%}.t5{right:20%;bottom:16%}.t6{left:50%;bottom:6%;transform:translateX(-50%)}
.bigBtn{font-size:24px;padding:16px}
.deckPreview{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;background:rgba(0,0,0,.18);padding:8px;border-radius:16px}
.cardMini,.collectionCard,.deckSlotFull{height:94px;background:linear-gradient(#6840c8,#21135b);border:2px solid rgba(255,255,255,.25);border-radius:14px;text-align:center;padding:5px;font-size:9px;font-weight:900;position:relative}
.cost{position:absolute;left:-5px;top:-6px;background:#b85cff;color:white;width:24px;height:24px;border-radius:50%;border:2px solid white;display:flex;align-items:center;justify-content:center}
.cardArt{height:52px;display:flex;align-items:center;justify-content:center;margin-top:6px}
.cardArt svg{width:54px;height:54px}
.bottom{margin-top:auto;display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}
.chests{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;background:rgba(0,0,0,.25);padding:8px;border-radius:16px}
.chest{height:62px;background:#1745a6;border:2px solid rgba(255,255,255,.22);border-radius:12px;display:flex;align-items:center;justify-content:center;flex-direction:column;font-size:11px;font-weight:900}
#cardBar{position:fixed;left:0;right:0;bottom:0;height:105px;background:linear-gradient(transparent,rgba(0,0,0,.78));display:none;z-index:5;align-items:center;justify-content:center;gap:7px;padding:8px}
.card{width:min(18vw,86px);height:88px;background:linear-gradient(#254a78,#121f3a);border:2px solid rgba(255,255,255,.25);border-radius:14px;text-align:center;padding:5px;position:relative;font-size:9px;font-weight:900}
.card.selected{outline:3px solid #ffd23f;transform:translateY(-6px)}
.card.disabled{filter:grayscale(1) brightness(.6)}
#hud{position:fixed;top:8px;left:8px;right:8px;z-index:4;display:none;justify-content:space-between;pointer-events:none}
.hudBox{background:rgba(0,0,0,.55);padding:8px 12px;border-radius:14px;font-weight:900}
#msg{position:fixed;top:50px;left:50%;transform:translateX(-50%);z-index:4;background:rgba(0,0,0,.5);padding:6px 12px;border-radius:12px;font-size:13px;display:none}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:20;display:none;align-items:center;justify-content:center}
.panel{background:linear-gradient(#2b7df0,#123070);border:2px solid rgba(255,255,255,.3);border-radius:22px;padding:18px;width:min(92vw,420px);text-align:center}
#deckScreen{position:fixed;inset:0;z-index:15;background:linear-gradient(#2b7df0,#123070);display:none;padding:12px;overflow:auto}
.deckGrid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:10px}
.deckSlot{height:104px;border:2px dashed rgba(255,255,255,.45);border-radius:14px;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,.18)}
.deckSlot.full{border-style:solid;background:linear-gradient(#6840c8,#21135b)}
.collection{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:10px}
#coin{position:fixed;left:10px;bottom:112px;z-index:5;display:none;background:rgba(0,0,0,.55);padding:8px 12px;border-radius:14px;font-weight:900}
.small{font-size:12px;padding:6px 10px}

#authScreen{
  position:fixed;inset:0;z-index:100;
  background:linear-gradient(180deg,#1c6fe8,#071d55);
  display:flex;align-items:center;justify-content:center;
  padding:16px;
}
.authBox{
  width:min(92vw,430px);
  background:linear-gradient(180deg,#174cb8,#0a286e);
  border:2px solid rgba(255,255,255,.28);
  border-radius:24px;
  padding:18px;
  box-shadow:0 14px 35px rgba(0,0,0,.35);
  text-align:center;
}
.authTabs{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:12px}
.authTabs button{padding:10px;font-size:14px}
.authTabs button.off{background:#31549a;color:#dbe7ff;box-shadow:0 5px 0 #162653}
.authBox input{
  width:100%;padding:13px;margin:6px 0;
  border-radius:13px;border:2px solid rgba(255,255,255,.3);
  background:#0a1f55;color:white;font-size:16px;font-weight:800;
}
.authBox input::placeholder{color:#b8c8ee}
.authMsg{min-height:22px;font-weight:900;color:#ffdf71;margin-top:8px}
.authTitle{font-size:25px;font-weight:900;margin-bottom:6px}
.authSub{font-size:12px;color:#d5e5ff;margin-bottom:12px}
#logoutBtn{
  font-size:12px;
  padding:6px 10px;
  background:#ff6969;
  box-shadow:0 4px 0 #8a2020;
  color:white;
}


.chest{
  height:74px;background:#1745a6;border:2px solid rgba(255,255,255,.22);
  border-radius:12px;display:flex;align-items:center;justify-content:center;
  flex-direction:column;font-size:11px;font-weight:900;gap:3px;
}
.chestMiniWrap{display:flex;flex-direction:column;align-items:center;gap:2px}
.chestMini{
  position:relative;width:42px;height:30px;filter:drop-shadow(0 3px 0 rgba(0,0,0,.22));
}
.chestMini .cmBody{
  position:absolute;left:2px;right:2px;bottom:1px;height:18px;border-radius:6px;
  background:linear-gradient(#b46a22,#7d4514);border:2px solid #4e2a0b;
}
.chestMini .cmLid{
  position:absolute;left:0;right:0;top:1px;height:14px;border-radius:8px 8px 5px 5px;
  background:linear-gradient(#cf812f,#925119);border:2px solid #4e2a0b;
}
.chestMini .cmBand{
  position:absolute;left:17px;top:2px;width:8px;height:26px;border-radius:2px;
  background:linear-gradient(#d8dde8,#7e8798);border:1px solid #4d5663;
}
.chestMini .cmLock{
  position:absolute;left:15px;top:12px;width:12px;height:11px;border-radius:3px;
  background:linear-gradient(#f4d55c,#c59b23);border:1px solid #6f5411;
}
.chestMini .cmShadow{
  position:absolute;left:6px;right:6px;bottom:-2px;height:5px;border-radius:50%;
  background:rgba(0,0,0,.22);
}
.chestLabel{font-size:10px}
.chestEmpty{font-size:12px;opacity:.8}

.chestPanel{width:min(92vw,420px);padding:20px}
.chestStage{
  height:160px;display:flex;align-items:center;justify-content:center;
  margin:6px 0 10px;
}
.chestModel{
  position:relative;width:178px;height:132px;
  transform-origin:center bottom;
}
.chestModel.idle{animation:chestFloat 1.6s ease-in-out infinite}
.chestModel.opening{animation:chestOpenBounce 1.0s ease-in-out forwards}
.chestModel.open{transform:scale(1.05)}
.chestModel .shadow{
  position:absolute;left:28px;right:28px;bottom:4px;height:15px;border-radius:50%;
  background:rgba(0,0,0,.28);filter:blur(2px);
}
.chestModel .body{
  position:absolute;left:18px;right:18px;bottom:12px;height:64px;border-radius:14px;
  background:linear-gradient(#bf7329,#763f12);border:4px solid #4e2a0b;
}
.chestModel .lid{
  position:absolute;left:8px;right:8px;top:24px;height:46px;border-radius:18px 18px 10px 10px;
  background:linear-gradient(#d48732,#905019);border:4px solid #4e2a0b;
  transform-origin:center bottom;transition:transform .55s ease;
}
.chestModel.opening .lid,.chestModel.open .lid{transform:rotateX(68deg) translateY(-24px)}
.chestModel .metalBand{
  position:absolute;left:79px;top:26px;width:20px;height:76px;border-radius:4px;
  background:linear-gradient(#dae1ec,#7e8798);border:2px solid #4d5663;
}
.chestModel .lock{
  position:absolute;left:70px;top:58px;width:38px;height:30px;border-radius:8px;
  background:linear-gradient(#f6d762,#c89820);border:3px solid #6f5411;
  box-shadow:inset 0 2px 0 rgba(255,255,255,.3);
}
.chestModel .lock:after{
  content:"";position:absolute;left:13px;top:8px;width:8px;height:10px;border-radius:3px;
  background:#845f10;
}
.chestModel .glow{
  position:absolute;inset:0;opacity:0;pointer-events:none;
  background:radial-gradient(circle,#fff4a8 0%, rgba(255,234,128,.75) 24%, rgba(255,234,128,0) 64%);
}
.chestModel.opening .glow,.chestModel.open .glow{opacity:1;animation:chestGlow 1s ease-out}
.chestActions{display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
.rewardBox{
  display:none;
  background:rgba(0,0,0,.22);border:2px solid rgba(255,255,255,.22);
  border-radius:18px;padding:12px;margin:10px 0 14px;
}
.rewardGold{
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;
}
.rewardCoin{
  width:58px;height:58px;border-radius:50%;
  background:radial-gradient(circle at 30% 30%, #fff6ad, #e1ba35 58%, #b88216 100%);
  border:4px solid #7b580f;box-shadow:0 4px 0 rgba(0,0,0,.18);
  position:relative;
}
.rewardCoin:after{
  content:"";position:absolute;inset:16px;border-radius:50%;
  border:3px solid rgba(123,88,15,.55);
}
.rewardBig{font-size:28px;font-weight:900;color:#ffe377}
.rewardLabel{font-size:14px;font-weight:900}
.rewardCardWrap{display:flex;flex-direction:column;align-items:center;gap:8px}
.rewardPoints{
  background:#58d26a;color:#10240d;padding:6px 12px;border-radius:999px;
  font-size:18px;font-weight:900;
}
.rewardCard{
  width:122px;height:142px;background:linear-gradient(#6840c8,#21135b);border:3px solid rgba(255,255,255,.28);
  border-radius:16px;text-align:center;padding:7px;font-size:11px;font-weight:900;position:relative;
}
.rewardCard .cardArt{height:78px}
.rewardCard .cardArt svg{width:72px;height:72px}
@keyframes chestFloat{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-7px)}
}
@keyframes chestOpenBounce{
  0%{transform:scale(1) translateY(0)}
  24%{transform:scale(1.05) translateY(-7px)}
  50%{transform:scale(.98) translateY(0)}
  100%{transform:scale(1.05) translateY(-2px)}
}
@keyframes chestGlow{
  0%{opacity:0;transform:scale(.7)}
  40%{opacity:1;transform:scale(1.1)}
  100%{opacity:.85;transform:scale(1.3)}
}


.deckSlot{
  position:relative;
}
.deckSlot.dragOver{
  outline:4px solid #ffd23f;
  transform:scale(1.03);
}
.collectionCard.dragging,.deckSlotFull.dragging{
  opacity:.45;
  transform:scale(.94);
}
.cardMenu{
  position:fixed;
  z-index:200;
  background:linear-gradient(#173f9f,#0a286e);
  border:2px solid rgba(255,255,255,.35);
  border-radius:16px;
  padding:10px;
  display:none;
  flex-direction:column;
  gap:8px;
  box-shadow:0 10px 28px rgba(0,0,0,.35);
  min-width:150px;
}
.cardMenu button{
  padding:9px 12px;
  font-size:13px;
}
.cardMenu .upgradeBtn{
  background:#61dc72;
  box-shadow:0 4px 0 #1b6b2b;
}
.cardMenu .removeBtn{
  background:#ff6969;
  box-shadow:0 4px 0 #8a2020;
  color:white;
}
.deckHint{
  font-size:12px;
  color:#dbe9ff;
  background:rgba(0,0,0,.18);
  border-radius:12px;
  padding:8px;
  margin-top:8px;
}
.cardPointText{
  font-size:10px;
  color:#ffe377;
  font-weight:900;
  margin-top:2px;
}


.cardLevelBadge{
  position:absolute;
  right:4px;
  top:4px;
  background:linear-gradient(#3d8dff,#1745a6);
  color:white;
  border:2px solid rgba(255,255,255,.8);
  border-radius:8px;
  padding:2px 5px;
  font-size:10px;
  font-weight:900;
  z-index:2;
  box-shadow:0 2px 0 rgba(0,0,0,.25);
}


#clubScreen{
  position:fixed;inset:0;z-index:16;
  background:linear-gradient(#2b7df0,#102866);
  display:none;
  padding:12px;
  color:white;
}
.clubTop{
  display:flex;align-items:center;justify-content:space-between;gap:8px;
  background:rgba(0,0,0,.22);border-radius:16px;padding:10px;
}
.clubTitle{font-size:20px;font-weight:900}
.clubTabs{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:10px 0}
.clubTabs button.off{background:#31549a;color:#dbe7ff;box-shadow:0 5px 0 #162653}
.clubPanel{
  background:rgba(0,0,0,.18);
  border:2px solid rgba(255,255,255,.18);
  border-radius:18px;
  padding:10px;
  height:calc(100vh - 145px);
  overflow:hidden;
}
.clubCreate{
  display:flex;flex-direction:column;gap:8px;
}
.clubCreate input,.chatInputRow input{
  width:100%;padding:12px;border-radius:12px;border:2px solid rgba(255,255,255,.25);
  background:#071d55;color:white;font-weight:900;font-size:15px;
}
.clubCreate input::placeholder,.chatInputRow input::placeholder{color:#b9c8ef}
.chatLayout{display:flex;flex-direction:column;height:100%;gap:8px}
.chatList{
  flex:1;overflow:auto;background:rgba(0,0,0,.20);
  border-radius:14px;padding:8px;border:1px solid rgba(255,255,255,.14);
}
.chatMsg{
  margin:6px 0;padding:8px 10px;border-radius:13px;
  background:#123983;border:1px solid rgba(255,255,255,.14);
  font-size:13px;
}
.chatMsg.me{background:#1850bd}
.chatMsg .who{font-weight:900;color:#ffe377;margin-bottom:3px}
.chatInputRow{display:grid;grid-template-columns:1fr auto;gap:8px}
.clubWarBox{
  background:rgba(255,210,63,.12);
  border:2px solid rgba(255,210,63,.35);
  border-radius:14px;
  padding:8px;
}
.clubWarBox button{width:100%;padding:10px}
.memberList{display:flex;flex-direction:column;gap:8px;overflow:auto;height:100%}
.memberCard{
  display:flex;align-items:center;justify-content:space-between;gap:8px;
  background:rgba(0,0,0,.22);border:1px solid rgba(255,255,255,.16);
  border-radius:14px;padding:10px;
}
.memberLeft{display:flex;align-items:center;gap:10px}
.avatar{
  width:38px;height:38px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  background:linear-gradient(#ffd23f,#b87817);
  color:#111;font-weight:900;border:2px solid rgba(255,255,255,.6);
}
.memberName{font-weight:900}
.memberStatus{font-size:12px;color:#82ff9d;font-weight:900}
.memberOffline{color:#b8c0d8}
.inviteBtn{font-size:12px;padding:8px 10px}
.clubNote{
  font-size:11px;color:#d8e6ff;background:rgba(0,0,0,.2);
  border-radius:10px;padding:7px;margin-top:8px;
}


.clubRequestBox{
  background:linear-gradient(180deg,rgba(255,210,63,.22),rgba(255,210,63,.08));
  border:2px solid rgba(255,210,63,.55);
  border-radius:14px;
  padding:10px;
  margin-top:8px;
}
.clubRequestTitle{
  font-weight:900;
  color:#ffe377;
  margin-bottom:5px;
}
.clubRequestMeta{
  font-size:12px;
  color:#e6f0ff;
  margin-bottom:8px;
}
.clubRequestActions{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:8px;
}
.clubRequestActions button{
  padding:9px;
  font-size:12px;
}
.cancelReqBtn{
  background:#ff6969;
  box-shadow:0 4px 0 #8a2020;
  color:white;
}
.joinReqBtn{
  background:#61dc72;
  box-shadow:0 4px 0 #1b6b2b;
}
.syncNote{
  font-size:11px;
  color:#cfe0ff;
  margin-top:6px;
}

</style>
</head>
<body>

<div id="authScreen">
  <div class="authBox">
    <div class="authTitle">Castle Card Battle</div>
    <div class="authSub">Lobiye girmek için giriş yap veya hesap oluştur</div>
    <div class="authTabs">
      <button id="loginTab" type="button">Giriş Yap</button>
      <button id="registerTab" type="button" class="off">Hesap Oluştur</button>
    </div>

    <div id="loginForm">
      <input id="loginUser" autocomplete="username" placeholder="Kullanıcı adı">
      <input id="loginPass" autocomplete="current-password" type="password" placeholder="Şifre">
      <button id="loginBtn" type="button" style="width:100%;margin-top:8px">GİRİŞ YAP</button>
    </div>

    <div id="registerForm" style="display:none">
      <input id="regUser" autocomplete="username" placeholder="Kullanıcı adı">
      <input id="regPass" autocomplete="new-password" type="password" placeholder="Şifre">
      <input id="regPass2" autocomplete="new-password" type="password" placeholder="Şifre tekrar">
      <button id="registerBtn" type="button" style="width:100%;margin-top:8px">HESAP OLUŞTUR</button>
    </div>

    <div id="authMsg" class="authMsg"></div>
  </div>
</div>

<canvas id="game"></canvas>

<div id="hud">
  <div class="hudBox" id="score">Sen 0 - 0 Bot</div>
  <div class="hudBox" id="topStats">🏆0 🪙0</div>
</div>
<div id="msg">Kart seç</div>
<div id="coin">Coin: 6</div>
<div id="cardBar"></div>

<div id="lobby">
  <div class="top">
    <div>
      <div class="name">Oyuncu</div>
      <button id="nameBtn" class="small">İsim</button> <button id="logoutBtn" type="button">Çıkış</button>
    </div>
    <div class="stats">
      <div class="stat" id="trophyStat">🏆 0</div>
      <div class="stat" id="goldStat">🪙 0</div>
    </div>
  </div>
  <div class="arena">
    <div class="river"></div><div class="bridge l"></div><div class="bridge r"></div>
    <div class="tower t1"></div><div class="tower t2"></div><div class="tower t3"></div>
    <div class="tower t4"></div><div class="tower t5"></div><div class="tower t6"></div>
  </div>
  <button class="bigBtn" id="battleBtn">⚔️ SAVAŞ</button>
  <div class="deckPreview" id="deckPreview"></div>
  <div class="chests" id="chestSlots"></div>
  <div class="bottom">
    <button id="deckBtn">🃏 Savaş Destesi</button>
    <button id="chestBtn">📦 Sandık Aç</button>
    <button id="clubBtn">👥 Kulüp</button>
  </div>
</div>

<div id="deckScreen">
  <div style="display:flex;justify-content:space-between;align-items:center">
    <button id="deckBack">GERİ</button><b>Savaş Destesi 4x2</b><div id="deckCount">8/8</div>
  </div>
  <p>Kart ekle/çıkar. Savaşa tam 8 kartla girilir.</p><div class="deckHint">Kartları sürükleyip slotlara bırakabilirsin. Dolu slota bırakırsan eski kart çıkar ve yenisi gelir. Destedeki karta dokununca Yükselt / Çıkar menüsü açılır.</div>
  <h3>Desteler</h3><div class="deckGrid" id="deckGrid"></div>
  <h3>Koleksiyon</h3><div class="collection" id="collection"></div>
</div>


<div id="clubScreen">
  <div class="clubTop">
    <button id="clubBack" type="button">GERİ</button>
    <div>
      <div class="clubTitle" id="clubTitle">Kulüp</div>
      <div style="font-size:12px;color:#dbe9ff" id="clubSub">Kulüp oluştur veya katıl</div>
    </div>
    <button id="leaveClubBtn" type="button" style="background:#ff6969;box-shadow:0 4px 0 #8a2020;color:white">Ayrıl</button>
  </div>

  <div id="clubCreateBox" class="clubPanel clubCreate">
    <h2>Kulüp</h2>
    <input id="clubNameInput" placeholder="Kulüp adı">
    <button id="createClubBtn" type="button">Kulüp Aç</button>
    <div class="clubNote">Sunucu açıkken kulüp ve sohbet farklı cihazlarda çalışır. Aynı bağlantıya girmeniz gerekir.</div>
  </div>

  <div id="clubMainBox" style="display:none">
    <div class="clubTabs">
      <button id="clubChatTab" type="button">Sohbet</button>
      <button id="clubMembersTab" type="button" class="off">Üyeler</button>
    </div>
    <div class="clubPanel">
      <div id="clubChatPanel" class="chatLayout">
        <div class="clubWarBox">
          <button id="clubMatchBtn" type="button">⚔️ Kulübe Savaş İsteği Gönder</button>
          <div id="clubRequestBox"></div>
          <div class="clubNote">Sunucu açıkken farklı cihazlardan kulüp savaş isteği, sohbet ve online maç çalışır.</div>
        </div>
        <div id="chatList" class="chatList"></div>
        <div class="chatInputRow">
          <input id="chatInput" placeholder="Kulübe mesaj yaz">
          <button id="sendChatBtn" type="button">Gönder</button>
        </div>
      </div>
      <div id="clubMembersPanel" class="memberList" style="display:none"></div>
    </div>
  </div>
</div>

<div class="overlay" id="nameOverlay">
  <div class="panel">
    <h2>İsim</h2>
    <input id="nameInput" style="width:100%;padding:12px;border-radius:12px;font-size:18px;text-align:center" placeholder="İsmin">
    <br><br><button id="saveName">Kaydet</button>
  </div>
</div>

<div class="overlay" id="chestOverlay">
  <div class="panel chestPanel">
    <h2 id="chestTitle">Tahta Sandık</h2>
    <div class="chestStage">
      <div id="chestModel" class="chestModel idle">
        <div class="glow"></div>
        <div class="shadow"></div>
        <div class="lid"></div>
        <div class="body"></div>
        <div class="metalBand"></div>
        <div class="lock"></div>
      </div>
    </div>
    <p id="chestText">Açmak istiyor musun?</p>
    <div id="chestReward" class="rewardBox"></div>
    <div class="chestActions">
      <button id="chestYes">EVET</button>
      <button id="chestNo">HAYIR</button>
    </div>
  </div>
</div>


<div id="cardMenu" class="cardMenu">
  <button id="upgradeCardBtn" class="upgradeBtn" type="button">Yükselt</button>
  <button id="removeCardBtn" class="removeBtn" type="button">Çıkar</button>
</div>

<script>
const canvas=document.getElementById("game"),ctx=canvas.getContext("2d");
const lobby=document.getElementById("lobby"),cardBar=document.getElementById("cardBar"),hud=document.getElementById("hud"),coinEl=document.getElementById("coin"),msg=document.getElementById("msg");
const battleBtn=document.getElementById("battleBtn"),deckBtn=document.getElementById("deckBtn"),chestBtn=document.getElementById("chestBtn"),clubBtn=document.getElementById("clubBtn"),deckScreen=document.getElementById("deckScreen"),deckBack=document.getElementById("deckBack");
const deckGrid=document.getElementById("deckGrid"),collection=document.getElementById("collection"),deckPreview=document.getElementById("deckPreview"),deckCount=document.getElementById("deckCount");
const chestOverlay=document.getElementById("chestOverlay"),chestYes=document.getElementById("chestYes"),chestNo=document.getElementById("chestNo"),chestText=document.getElementById("chestText"),chestSlots=document.getElementById("chestSlots"),chestTitle=document.getElementById("chestTitle"),chestModel=document.getElementById("chestModel"),chestReward=document.getElementById("chestReward");
const nameOverlay=document.getElementById("nameOverlay"),nameBtn=document.getElementById("nameBtn"),saveName=document.getElementById("saveName"),nameInput=document.getElementById("nameInput");
const trophyStat=document.getElementById("trophyStat"),goldStat=document.getElementById("goldStat"),topStats=document.getElementById("topStats"),scoreEl=document.getElementById("score");
const authScreen=document.getElementById("authScreen"),loginTab=document.getElementById("loginTab"),registerTab=document.getElementById("registerTab"),loginForm=document.getElementById("loginForm"),registerForm=document.getElementById("registerForm"),loginUser=document.getElementById("loginUser"),loginPass=document.getElementById("loginPass"),regUser=document.getElementById("regUser"),regPass=document.getElementById("regPass"),regPass2=document.getElementById("regPass2"),loginBtn=document.getElementById("loginBtn"),registerBtn=document.getElementById("registerBtn"),authMsg=document.getElementById("authMsg"),logoutBtn=document.getElementById("logoutBtn");
const cardMenu=document.getElementById("cardMenu"),upgradeCardBtn=document.getElementById("upgradeCardBtn"),removeCardBtn=document.getElementById("removeCardBtn");
const clubScreen=document.getElementById("clubScreen"),clubBack=document.getElementById("clubBack"),clubTitle=document.getElementById("clubTitle"),clubSub=document.getElementById("clubSub"),clubCreateBox=document.getElementById("clubCreateBox"),clubMainBox=document.getElementById("clubMainBox"),clubNameInput=document.getElementById("clubNameInput"),createClubBtn=document.getElementById("createClubBtn"),leaveClubBtn=document.getElementById("leaveClubBtn"),clubChatTab=document.getElementById("clubChatTab"),clubMembersTab=document.getElementById("clubMembersTab"),clubChatPanel=document.getElementById("clubChatPanel"),clubMembersPanel=document.getElementById("clubMembersPanel"),chatList=document.getElementById("chatList"),chatInput=document.getElementById("chatInput"),sendChatBtn=document.getElementById("sendChatBtn"),clubMatchBtn=document.getElementById("clubMatchBtn"),clubRequestBox=document.getElementById("clubRequestBox");


let socket=null;
let socketReady=false;
let onlineClubState=null;
let onlineMode=false;
let currentMatchId=null;
let connectingSocket=false;

function connectServer(){
  if(!currentUser()) return;
  if(socket && (socket.readyState===WebSocket.OPEN || socket.readyState===WebSocket.CONNECTING)) return;
  if(connectingSocket) return;
  connectingSocket=true;
  try{
    const proto=location.protocol==="https:"?"wss":"ws";
    socket=new WebSocket(proto+"://"+location.host);
    socket.onopen=()=>{
      socketReady=true;
      connectingSocket=false;
      sendServer({type:"hello",user:currentUser()});
    };
    socket.onclose=()=>{
      socketReady=false;
      connectingSocket=false;
      setTimeout(()=>{ if(currentUser()) connectServer(); },1500);
    };
    socket.onerror=()=>{
      socketReady=false;
      connectingSocket=false;
    };
    socket.onmessage=(ev)=>{
      let data;
      try{data=JSON.parse(ev.data);}catch(e){return;}
      handleServerMessage(data);
    };
  }catch(e){
    socketReady=false;
    connectingSocket=false;
  }
}
function sendServer(data){
  if(socket && socket.readyState===WebSocket.OPEN){
    socket.send(JSON.stringify(data));
    return true;
  }
  return false;
}
function handleServerMessage(data){
  if(data.type==="clubState"){
    onlineClubState=data.club;
    if(clubScreen.style.display==="block") renderClub(false);
  }
  if(data.type==="battleStart"){
    currentMatchId=data.matchId;
    onlineMode=true;
    clubScreen.style.display="none";
    startGame();
    onlineMode=true;
    msg.textContent="Online maç başladı.";
  }
  if(data.type==="remotePlace"){
    if(!onlineMode || data.matchId!==currentMatchId) return;
    const rx=data.x;
    const ry=field.h-data.y;
    placeCard(rx,ry,0,data.cardKey,true);
  }
}

let W,H,field,riverTop,riverBottom;
function resize(){
  const dpr=Math.max(1, Math.min(3, window.devicePixelRatio || 1));
  canvas.width=Math.floor(innerWidth*dpr);
  canvas.height=Math.floor(innerHeight*dpr);
  canvas.style.width=innerWidth+"px";
  canvas.style.height=innerHeight+"px";
  ctx.setTransform(dpr,0,0,dpr,0,0);
  ctx.imageSmoothingEnabled=true;
  if("imageSmoothingQuality" in ctx) ctx.imageSmoothingQuality="high";
  W=innerWidth;H=innerHeight;field={w:W,h:H-105};riverTop=field.h*0.50-16;riverBottom=field.h*0.50+16;
}
addEventListener("resize",resize);resize();

const CARDS={
  knight:{n:"Knight",c:3,hp:1015,dmg:101,range:34,atk:0.968,speed:47,count:1,kind:"unit",target:"all"},
  skeleton:{n:"Skeletons",c:2,hp:41,dmg:41,range:30,atk:1.1,speed:58,count:3,kind:"unit",target:"all"},
  hog:{n:"Hog Rider",c:4,hp:849,dmg:159,range:38,atk:1.6,speed:74,count:1,kind:"unit",target:"castle"},
  robot:{n:"Mini P.E.K.K.A",c:4,hp:525,dmg:306,range:34,atk:1.17,speed:58,count:1,kind:"unit",target:"all"},
  archer:{n:"Archers",c:3,hp:152,dmg:56,range:105,atk:0.9,speed:47,count:2,kind:"unit",target:"units"},
  fireball:{n:"Fireball",c:4,dmg:200,towerDmg:320,range:80,kind:"spell"},
  giant:{n:"Giant",c:5,hp:1553,dmg:300,range:42,atk:2.1,speed:38,count:1,kind:"unit",target:"castle"},
  spear:{n:"Spear Goblins",c:3,hp:32,dmg:59,range:98,atk:1.2,speed:59,count:3,kind:"unit",target:"all"},
  cage:{n:"Goblin Cage",c:4,hp:800,kind:"building"},
  cageGoblin:{n:"Kaslı Goblin",c:0,hp:630,dmg:100,range:34,atk:1.0,speed:54,count:1,kind:"unit",target:"all"}
};
const ORDER=["knight","skeleton","hog","robot","archer","fireball","giant","spear","cage"];




function authKey(){return "ccb_accounts_stable";}
function sessionKey(){return "ccb_current_user_stable";}
function migrateOldAccounts(){
  const stable=getRawAccounts(authKey());
  const oldKeys=["ccb_v51_accounts","ccb_v52_accounts","ccb_v53_accounts"];
  let changed=false;
  for(const k of oldKeys){
    const old=getRawAccounts(k);
    for(const name in old){
      if(!stable[name]){
        stable[name]=old[name];
        changed=true;
      }
    }
  }
  if(changed) localStorage.setItem(authKey(),JSON.stringify(stable));
}
function getRawAccounts(key){
  try{return JSON.parse(localStorage.getItem(key)) || {};}catch(e){return {};}
}

function getAccounts(){
  migrateOldAccounts();
  return getRawAccounts(authKey());
}
function saveAccounts(accounts){
  localStorage.setItem(authKey(),JSON.stringify(accounts));
}
function userSafeName(name){return (name||"").trim().slice(0,18);}
function setAuthMode(mode){
  const login=mode==="login";
  loginForm.style.display=login?"block":"none";
  registerForm.style.display=login?"none":"block";
  loginTab.classList.toggle("off",!login);
  registerTab.classList.toggle("off",login);
  authMsg.textContent="";
}
function showAuth(message=""){
  authScreen.style.display="flex";
  lobby.style.display="none";
  hud.style.display="none";
  cardBar.style.display="none";
  coinEl.style.display="none";
  msg.style.display="none";
  clubScreen.style.display="none";
  game=false;
  authMsg.textContent=message;
}
function hideAuth(){
  authScreen.style.display="none";
  lobby.style.display="flex";
}
function saveCurrentUser(username){localStorage.setItem(sessionKey(),username);}
function currentUser(){return localStorage.getItem(sessionKey()) || "";}
function clearCurrentUser(){localStorage.removeItem(sessionKey());}
function registerAccount(){
  const u=userSafeName(regUser.value);
  const p=regPass.value;
  const p2=regPass2.value;

  if(!u){authMsg.textContent="Kullanıcı adı boş olamaz.";return;}
  if(u.length<3){authMsg.textContent="Kullanıcı adı en az 3 karakter olsun.";return;}
  if(!p || p.length<4){authMsg.textContent="Şifre en az 4 karakter olsun.";return;}
  if(p!==p2){authMsg.textContent="Şifreler aynı değil.";return;}

  const accounts=getAccounts();
  if(accounts[u]){authMsg.textContent="Bu kullanıcı adı zaten var.";return;}

  accounts[u]={password:p,createdAt:Date.now()};
  saveAccounts(accounts);
  saveCurrentUser(u);

  progress=loadProgress();
  deck=progress.deck.slice();
  updateLobby();
  hideAuth();
  connectServer();
}
function loginAccount(){
  const u=userSafeName(loginUser.value);
  const p=loginPass.value;
  const accounts=getAccounts();

  if(!u || !p){authMsg.textContent="Kullanıcı adı ve şifre gir.";return;}
  if(!accounts[u]){authMsg.textContent="Bu kullanıcı yok. Önce hesap oluştur.";return;}
  if(accounts[u].password!==p){authMsg.textContent="Şifre yanlış.";return;}

  saveCurrentUser(u);
  progress=loadProgress();
  deck=progress.deck.slice();
  updateLobby();
  hideAuth();
  connectServer();
}
function logoutAccount(){
  clearCurrentUser();
  if(socket){try{socket.close();}catch(e){}} socket=null; socketReady=false; onlineClubState=null;
  clubScreen.style.display="none";
  showAuth("Çıkış yapıldı.");
}
let progress=loadProgress();
let deck=progress.deck.slice();
let hand=[],nextIndex=4,selected=null,coins=6,units=[],castles=[],spells=[],buildings=[],projectiles=[],hitEffects=[],game=false,last=0,scoreP=0,scoreE=0,coinTimer=0,enemyTimer=2;

function loadProgress(){
  let p;
  try{
    p=JSON.parse(localStorage.getItem("ccb_profile_"+currentUser()));
    if(!p){
      p=JSON.parse(localStorage.getItem("ccb_v53_"+currentUser())) ||
        JSON.parse(localStorage.getItem("ccb_v52_"+currentUser())) ||
        JSON.parse(localStorage.getItem("ccb_v51_"+currentUser()));
    }
  }catch(e){}
  if(!p)p={name:currentUser()||"Oyuncu",gold:0,trophy:0,chests:1,deck:["knight","skeleton","hog","robot","archer","fireball","giant","spear"]};
  if(!Array.isArray(p.deck)||p.deck.length!==8)p.deck=["knight","skeleton","hog","robot","archer","fireball","giant","spear"];
  if(typeof p.chests!=="number")p.chests=1;
  if(typeof p.gold!=="number")p.gold=0;
  if(typeof p.trophy!=="number")p.trophy=0;
  if(!p.name)p.name="Oyuncu";
  if(!p.cardPoints || typeof p.cardPoints!=="object") p.cardPoints={};
  ORDER.forEach(k=>{ if(typeof p.cardPoints[k]!=="number") p.cardPoints[k]=0; });
  return p;
}
function saveProgress(){progress.deck=deck.slice();localStorage.setItem("ccb_profile_"+currentUser(),JSON.stringify(progress));}


function cardIcon(k){
  const arts = {
    knight:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="61" rx="22" ry="6" fill="rgba(0,0,0,.24)"/><defs><linearGradient id="kh1" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#edf4ff"/><stop offset="100%" stop-color="#8a97a8"/></linearGradient></defs><path d="M20 33 Q35 7 50 33 L45 45 L25 45 Z" fill="url(#kh1)" stroke="#1d2633" stroke-width="3"/><rect x="23" y="38" width="24" height="20" rx="6" fill="#98a7b9" stroke="#1d2633" stroke-width="3"/><rect x="26" y="46" width="18" height="7" rx="2" fill="#2d78ff"/><rect x="25" y="31" width="20" height="5" rx="2" fill="#111"/><circle cx="31" cy="33" r="2" fill="#8ff2ff"/><circle cx="39" cy="33" r="2" fill="#8ff2ff"/><path d="M48 40 L60 24" stroke="#d7dfe8" stroke-width="4"/><circle cx="23" cy="40" r="5" fill="#d9e3ee" stroke="#1d2633" stroke-width="2"/></svg>`,
    skeleton:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="20" ry="5" fill="rgba(0,0,0,.25)"/><circle cx="35" cy="24" r="15" fill="#f3eedb" stroke="#222" stroke-width="3"/><circle cx="29" cy="23" r="4" fill="#111"/><circle cx="41" cy="23" r="4" fill="#111"/><path d="M30 30 Q35 34 40 30" fill="none" stroke="#86795b" stroke-width="2"/><rect x="27" y="41" width="16" height="20" rx="5" fill="#efe7cf" stroke="#222" stroke-width="3"/><path d="M27 48 L16 50 M43 48 L54 50 M31 60 L25 67 M39 60 L45 67" stroke="#efe7cf" stroke-width="5" stroke-linecap="round"/><path d="M47 42 L59 31" stroke="#d9caa6" stroke-width="4"/></svg>`,
    hog:`<svg viewBox="0 0 70 70"><ellipse cx="34" cy="48" rx="24" ry="15" fill="#724025" stroke="#24140c" stroke-width="3"/><circle cx="50" cy="42" r="11" fill="#a76b44" stroke="#24140c" stroke-width="3"/><ellipse cx="56" cy="45" rx="5" ry="4" fill="#d7b093"/><circle cx="30" cy="24" r="10" fill="#d1a079" stroke="#24140c" stroke-width="3"/><path d="M18 27 Q30 9 42 27 L39 39 L21 39 Z" fill="#3f2c7b" stroke="#24140c" stroke-width="3"/><rect x="14" y="57" width="6" height="10" rx="2" fill="#4b2a17"/><rect x="43" y="57" width="6" height="10" rx="2" fill="#4b2a17"/><path d="M40 22 L56 12" stroke="#8b5a2b" stroke-width="4"/><polygon points="56,12 53,18 61,17" fill="#ccc"/></svg>`,
    robot:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="22" ry="6" fill="rgba(0,0,0,.25)"/><defs><linearGradient id="rb1" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#e6edf5"/><stop offset="100%" stop-color="#748396"/></linearGradient></defs><rect x="18" y="27" width="34" height="31" rx="8" fill="url(#rb1)" stroke="#202733" stroke-width="3"/><rect x="24" y="11" width="22" height="18" rx="5" fill="#d5dee9" stroke="#202733" stroke-width="3"/><rect x="27" y="18" width="16" height="5" rx="2" fill="#61eaff"/><circle cx="30" cy="21" r="1.4" fill="#0c151c"/><circle cx="40" cy="21" r="1.4" fill="#0c151c"/><path d="M18 38 L9 33 M52 38 L61 33 M28 58 L25 68 M42 58 L45 68" stroke="#657487" stroke-width="5" stroke-linecap="round"/><path d="M48 29 L61 16" stroke="#b7c1cd" stroke-width="5"/></svg>`,
    archer:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="21" ry="6" fill="rgba(0,0,0,.25)"/><path d="M21 26 Q35 5 49 26 Q54 43 42 54 L28 54 Q16 43 21 26 Z" fill="#ff79c9" stroke="#252525" stroke-width="3"/><circle cx="35" cy="27" r="11" fill="#f1c39d" stroke="#252525" stroke-width="3"/><circle cx="32" cy="26" r="1.2" fill="#111"/><circle cx="38" cy="26" r="1.2" fill="#111"/><rect x="24" y="43" width="22" height="20" rx="6" fill="#2d78ff" stroke="#252525" stroke-width="3"/><path d="M52 17 Q36 34 53 56" fill="none" stroke="#d69b3f" stroke-width="5"/><line x1="44" y1="43" x2="61" y2="34" stroke="#f6e6ba" stroke-width="2"/></svg>`,
    fireball:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="20" ry="5" fill="rgba(0,0,0,.25)"/><circle cx="36" cy="36" r="22" fill="#ff5a1f" stroke="#711900" stroke-width="4"/><circle cx="28" cy="27" r="10" fill="#ffe56b"/><circle cx="42" cy="44" r="7" fill="#ffb02e"/><path d="M20 55 Q8 45 15 33 Q10 20 27 13" fill="none" stroke="#ffc233" stroke-width="7" stroke-linecap="round"/></svg>`,
    giant:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="25" ry="6" fill="rgba(0,0,0,.25)"/><path d="M18 23 Q35 5 52 23 L47 34 L23 34 Z" fill="#4a2e18" stroke="#222" stroke-width="3"/><circle cx="35" cy="27" r="15" fill="#c9966c" stroke="#222" stroke-width="3"/><rect x="17" y="43" width="36" height="22" rx="8" fill="#8b5a2c" stroke="#222" stroke-width="3"/><rect x="26" y="51" width="18" height="7" rx="2" fill="#2d78ff"/><path d="M50 42 L62 35" stroke="#8b5a2c" stroke-width="5"/></svg>`,
    spear:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="20" ry="5" fill="rgba(0,0,0,.25)"/><circle cx="30" cy="28" r="12" fill="#56c85d" stroke="#222" stroke-width="3"/><rect x="22" y="43" width="20" height="20" rx="6" fill="#2d78ff" stroke="#222" stroke-width="3"/><line x1="42" y1="43" x2="64" y2="18" stroke="#d9b56c" stroke-width="5"/><polygon points="64,18 56,21 59,12" fill="#e9edf5" stroke="#222" stroke-width="2"/><circle cx="27" cy="27" r="1.2" fill="#111"/><circle cx="33" cy="27" r="1.2" fill="#111"/></svg>`,
    cage:`<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="22" ry="6" fill="rgba(0,0,0,.25)"/><rect x="15" y="22" width="40" height="38" rx="6" fill="#8b5a2c" stroke="#222" stroke-width="4"/><path d="M22 23 V60 M35 23 V60 M48 23 V60" stroke="#d7a143" stroke-width="5"/><rect x="26" y="10" width="18" height="16" fill="#d14d4d" stroke="#222" stroke-width="3"/></svg>`
  };
  if(k==="cageGoblin"){
    return `<svg viewBox="0 0 70 70"><ellipse cx="35" cy="62" rx="24" ry="6" fill="rgba(0,0,0,.25)"/><circle cx="35" cy="24" r="14" fill="#4fc05b" stroke="#222" stroke-width="3"/><rect x="20" y="40" width="30" height="23" rx="8" fill="#74401f" stroke="#222" stroke-width="3"/><path d="M20 42 L10 52 M50 42 L60 52" stroke="#4fc05b" stroke-width="7" stroke-linecap="round"/><circle cx="31" cy="23" r="1.6" fill="#111"/><circle cx="39" cy="23" r="1.6" fill="#111"/><path d="M29 30 Q35 34 41 30" stroke="#143a14" stroke-width="2" fill="none"/><rect x="26" y="48" width="18" height="6" rx="2" fill="#2d78ff"/></svg>`;
  }
  return arts[k] || arts.knight;
}


function cardLevel(k){
  if(!progress || !progress.cardLevels) return 1;
  return progress.cardLevels[k] || (k==="cageGoblin" ? (progress.cardLevels.cage||1) : 1);
}

function cardHTML(k){
  const c=CARDS[k];
  return `<div class="cardLevelBadge">Sv ${cardLevel(k)}</div><div class="cost">${c.c}</div><div class="cardArt">${cardIcon(k)}</div><div>${c.n}</div>`;
}


function chestSlotHTML(full){
  if(!full) return `<div class="chestEmpty">Boş</div>`;
  return `<div class="chestMiniWrap">
    <div class="chestMini">
      <div class="cmShadow"></div>
      <div class="cmLid"></div>
      <div class="cmBody"></div>
      <div class="cmBand"></div>
      <div class="cmLock"></div>
    </div>
    <div class="chestLabel">Tahta</div>
  </div>`;
}

function weightedChestPoints(){
  const r=Math.random();
  if(r<0.30) return 2;
  if(r<0.52) return 3;
  if(r<0.68) return 4;
  if(r<0.80) return 5;
  if(r<0.89) return 6;
  if(r<0.95) return 7;
  if(r<0.985) return 8;
  return 9;
}
function randomCardKey(){
  return ORDER[Math.floor(Math.random()*ORDER.length)];
}
function makeChestReward(){
  return {
    gold:13+Math.floor(Math.random()*102),
    cardKey:randomCardKey(),
    points:weightedChestPoints()
  };
}
let chestFlow="confirm", chestRewardData=null;
function resetChestView(){
  chestTitle.textContent="Tahta Sandık";
  chestText.textContent="Açmak istiyor musun?";
  chestReward.style.display="none";
  chestReward.innerHTML="";
  chestModel.className="chestModel idle";
  chestYes.style.display="inline-block";
  chestNo.style.display="inline-block";
  chestYes.textContent="EVET";
  chestNo.textContent="HAYIR";
}
function showGoldReward(){
  chestText.textContent="Sandığın içinden altın çıktı!";
  chestReward.style.display="block";
  chestReward.innerHTML=`<div class="rewardGold">
    <div class="rewardCoin"></div>
    <div class="rewardBig">+${chestRewardData.gold}</div>
    <div class="rewardLabel">Altın</div>
  </div>`;
  chestYes.style.display="inline-block";
  chestNo.style.display="none";
  chestYes.textContent="DEVAM";
}
function showCardReward(){
  const k=chestRewardData.cardKey;
  chestText.textContent="Kart geliştirme puanı kazandın!";
  chestReward.style.display="block";
  chestReward.innerHTML=`<div class="rewardCardWrap">
    <div class="rewardPoints">+${chestRewardData.points}</div>
    <div class="rewardCard">${cardHTML(k)}</div>
    <div class="rewardLabel">${CARDS[k].n} seviye puanı</div>
  </div>`;
  chestYes.style.display="inline-block";
  chestNo.style.display="none";
  chestYes.textContent="TAMAM";
}
function closeChestOverlay(){
  chestOverlay.style.display="none";
  chestFlow="confirm";
  chestRewardData=null;
  resetChestView();
}
function chestSecondary(){
  if(chestFlow==="confirm") closeChestOverlay();
}

let selectedDeckIndex=null;
let draggedCardKey=null;

function neededCardPoints(k){
  const lvl=(progress.cardLevels&&progress.cardLevels[k])||1;
  return 6 + (lvl-1)*4;
}
function getCardPointText(k){
  const pts=(progress.cardPoints&&progress.cardPoints[k])||0;
  return `${pts}/${neededCardPoints(k)} puan`;
}
function hideCardMenu(){
  cardMenu.style.display="none";
  selectedDeckIndex=null;
}
function showCardMenu(index,clientX,clientY){
  selectedDeckIndex=index;
  const x=Math.min(clientX, innerWidth-165);
  const y=Math.min(clientY, innerHeight-120);
  cardMenu.style.left=x+"px";
  cardMenu.style.top=y+"px";
  cardMenu.style.display="flex";
}
function upgradeSelectedCard(){
  if(selectedDeckIndex===null) return;
  const k=deck[selectedDeckIndex];
  if(!k) return;
  if(!progress.cardPoints) progress.cardPoints={};
  if(!progress.cardLevels) progress.cardLevels={};
  if(typeof progress.cardPoints[k]!=="number") progress.cardPoints[k]=0;
  if(typeof progress.cardLevels[k]!=="number") progress.cardLevels[k]=1;
  const need=neededCardPoints(k);
  if(progress.cardPoints[k] < need){
    alert(`${CARDS[k].n} yükseltmek için ${need-progress.cardPoints[k]} puan daha lazım.`);
    return;
  }
  progress.cardPoints[k]-=need;
  progress.cardLevels[k]+=1;
  saveProgress();
  renderDeck();
  updateLobby();
  hideCardMenu();
  alert(`${CARDS[k].n} seviye ${progress.cardLevels[k]} oldu!`);
}
function removeSelectedCard(){
  if(selectedDeckIndex===null) return;
  if(deck.length<=1){
    alert("Destede en az 1 kart kalmalı.");
    return;
  }
  deck.splice(selectedDeckIndex,1);
  saveProgress();
  renderDeck();
  updateLobby();
  hideCardMenu();
}
function setDeckSlot(index,key){
  if(!key) return;
  const existingIndex=deck.indexOf(key);

  // Aynı kart başka slottaysa eski yerinden çıkar
  if(existingIndex!==-1 && existingIndex!==index){
    deck.splice(existingIndex,1);
    if(existingIndex<index) index--;
  }

  // Boş slot için ekle, dolu slot için değiştir
  if(index>=deck.length){
    if(deck.length<8) deck.push(key);
  }else{
    deck[index]=key;
  }

  // Deste 8'i geçmesin ve tekrarları temizle
  const cleaned=[];
  for(const k of deck){
    if(k && !cleaned.includes(k)) cleaned.push(k);
  }
  deck=cleaned.slice(0,8);

  saveProgress();
  renderDeck();
  updateLobby();
}
function enableDropOnSlot(slot,index){
  slot.addEventListener("dragover",e=>{
    e.preventDefault();
    slot.classList.add("dragOver");
  });
  slot.addEventListener("dragleave",()=>slot.classList.remove("dragOver"));
  slot.addEventListener("drop",e=>{
    e.preventDefault();
    slot.classList.remove("dragOver");
    const key=e.dataTransfer.getData("text/card") || draggedCardKey;
    if(key) setDeckSlot(index,key);
    draggedCardKey=null;
  });
}

function clubKey(){
  // Ortak kulüp kaydı: aynı cihaz/tarayıcıdaki farklı hesaplar ve sekmeler aynı kulübü görür.
  return "ccb_club_shared_v64";
}
function loadClub(){
  if(socketReady && onlineClubState) return onlineClubState;
  try{
    let shared=JSON.parse(localStorage.getItem(clubKey()));
    if(shared) return shared;
    const old=JSON.parse(localStorage.getItem("ccb_club_"+currentUser()));
    if(old){
      localStorage.setItem(clubKey(),JSON.stringify(old));
      return old;
    }
    return null;
  }catch(e){return null;}
}

function broadcastClubUpdate(){
  try{
    localStorage.setItem("ccb_club_ping_v64",String(Date.now()));
  }catch(e){}
}
function saveClub(club){
  if(socketReady) return;
  localStorage.setItem(clubKey(),JSON.stringify(club));
  broadcastClubUpdate();
}
function ensureMeInClub(club){
  const me=currentUser() || progress.name || "Oyuncu";
  if(!club.members) club.members=[];
  let member=club.members.find(m=>m.name===me);
  if(!member){
    club.members.push({name:me,online:true,role:"Üye"});
  }else{
    member.online=true;
    member.lastSeen=Date.now();
  }
  return club;
}
function nowShort(){
  const d=new Date();
  return String(d.getHours()).padStart(2,"0")+":"+String(d.getMinutes()).padStart(2,"0");
}
let clubPollTimer=null;
let lastHandledBattleId=null;
function startClubPolling(){
  if(clubPollTimer) clearInterval(clubPollTimer);
  clubPollTimer=setInterval(()=>{
    if(clubScreen.style.display==="block"){
      renderClub(false);
      checkAcceptedBattle();
    }
  },1000);
}
window.addEventListener("storage",e=>{
  if(e.key==="ccb_club_ping_v64" || e.key===clubKey()){
    if(clubScreen.style.display==="block") renderClub(false);
    checkAcceptedBattle();
  }
});
function defaultClubMembers(){
  const me=currentUser() || progress.name || "Oyuncu";
  return [
    {name:me,online:true,role:"Sen"},
    {name:"MaviKartal",online:true,role:"Üye"},
    {name:"KralOyuncu",online:true,role:"Üye"},
    {name:"GeceSavaşçısı",online:false,role:"Üye"},
    {name:"MiniPekkaFan",online:true,role:"Üye"}
  ];
}
function ensureClub(){
  let club=loadClub();
  if(socketReady){
    return club || {name:null,members:[],chat:[],pendingBattle:null};
  }
  if(!club) return null;
  if(!Array.isArray(club.members)) club.members=defaultClubMembers();
  if(!Array.isArray(club.chat)) club.chat=[];
  club=ensureMeInClub(club);
  saveClub(club);
  return club;
}
function openClub(){
  if(!currentUser()){showAuth("Önce giriş yap.");return;}
  connectServer();
  lobby.style.display="none";
  clubScreen.style.display="block";
  renderClub();
  startClubPolling();
}
function closeClub(){
  clubScreen.style.display="none";
  lobby.style.display="flex";
}
function createClub(){
  const name=(clubNameInput.value||"").trim().slice(0,20);
  if(!name){alert("Kulüp adı yaz.");return;}
  if(socketReady){sendServer({type:"createClub",name});return;}
  const club={
    name,
    createdBy:currentUser(),
    members:defaultClubMembers(),
    pendingBattle:null,
    chat:[
      {who:"Sistem",text:`${name} kulübü kuruldu.`,time:Date.now()},
      {who:"MaviKartal",text:"Selam, kulübe hoş geldin!",time:Date.now()+1}
    ]
  };
  saveClub(club);
  renderClub();
}
function leaveClub(){
  const club=loadClub();
  if(!club){closeClub();return;}
  if(confirm("Kulüpten ayrılmak istiyor musun?")){
    const me=currentUser()||progress.name||"Oyuncu";
    club.members=(club.members||[]).filter(m=>m.name!==me);
    club.chat=club.chat||[];
    club.chat.push({who:"Sistem",text:`${me} kulüpten ayrıldı.`,time:Date.now()});
    saveClub(club);
    closeClub();
  }
}
function renderClub(full=true){
  const club=ensureClub();
  if(!club || !club.name){
    clubTitle.textContent="Kulüp";
    clubSub.textContent="Kulüp oluştur veya katıl";
    clubCreateBox.style.display="flex";
    clubMainBox.style.display="none";
    leaveClubBtn.style.display="none";
    return;
  }
  clubTitle.textContent=club.name;
  clubSub.textContent=`${club.members.length} üye • ${club.members.filter(m=>m.online).length} online`;
  clubCreateBox.style.display="none";
  clubMainBox.style.display="block";
  leaveClubBtn.style.display="inline-block";
  renderClubChat();
  renderClubMembers();
  renderClubRequest();
}
function setClubTab(tab){
  const chat=tab==="chat";
  clubChatPanel.style.display=chat?"flex":"none";
  clubMembersPanel.style.display=chat?"none":"flex";
  clubChatTab.classList.toggle("off",!chat);
  clubMembersTab.classList.toggle("off",chat);
}
function renderClubChat(){
  const club=ensureClub();
  if(!club) return;
  chatList.innerHTML=club.chat.slice(-80).map(m=>{
    const mine=m.who===(currentUser()||progress.name);
    return `<div class="chatMsg ${mine?"me":""}">
      <div class="who">${m.who}</div>
      <div>${String(m.text).replace(/[<>&]/g,s=>({"<":"&lt;",">":"&gt;","&":"&amp;"}[s]))}</div>
    </div>`;
  }).join("");
  chatList.scrollTop=chatList.scrollHeight;
}
function sendClubMessage(){
  const club=ensureClub();
  if(!club) return;
  const text=(chatInput.value||"").trim();
  if(!text) return;
  if(socketReady){sendServer({type:"sendChat",text});chatInput.value="";return;}
  club.chat.push({who:currentUser()||progress.name||"Oyuncu",text,time:Date.now()});
  chatInput.value="";
  saveClub(club);
  renderClubChat();
  renderClubRequest && renderClubRequest();
}
function renderClubMembers(){
  const club=ensureClub();
  if(!club) return;
  clubMembersPanel.innerHTML=club.members.map(m=>`
    <div class="memberCard">
      <div class="memberLeft">
        <div class="avatar">${m.name.slice(0,1).toUpperCase()}</div>
        <div>
          <div class="memberName">${m.name}</div>
          <div class="${m.online?"memberStatus":"memberStatus memberOffline"}">${m.online?"Online":"Çevrimdışı"} • ${m.role}</div>
        </div>
      </div>
      <button class="inviteBtn" type="button" ${m.online?"":"disabled"} onclick="clubInvite('${m.name.replace(/'/g,"")}')">Maç</button>
    </div>
  `).join("");
}
function clubInvite(name){
  const club=ensureClub();
  if(!club) return;
  club.chat.push({who:"Sistem",text:`${name} için kulüp maçı daveti oluşturuldu.`,time:Date.now()});
  saveClub(club);
  setClubTab("chat");
  renderClubChat();
  requestClubBattle();
}

function activeBattleText(req){
  if(!req) return "";
  const age=Math.max(0,Math.floor((Date.now()-req.createdAt)/1000));
  return `${req.from} savaş isteği gönderdi • ${age} sn önce`;
}
function renderClubRequest(){
  const club=ensureClub();
  if(!club || !clubRequestBox) return;
  const req=club.pendingBattle;
  if(!req || req.status==="cancelled" || req.status==="expired"){
    clubRequestBox.innerHTML="";
    return;
  }
  const me=currentUser()||progress.name||"Oyuncu";
  if(req.status==="accepted"){
    clubRequestBox.innerHTML=`<div class="clubRequestBox">
      <div class="clubRequestTitle">Maç başlıyor</div>
      <div class="clubRequestMeta">${req.from} vs ${req.acceptedBy}</div>
      <div class="syncNote">Eğer otomatik açılmazsa Kulüpten Online Maç Yap tuşuna tekrar bas.</div>
    </div>`;
    return;
  }
  if(req.from===me){
    clubRequestBox.innerHTML=`<div class="clubRequestBox">
      <div class="clubRequestTitle">Savaş isteği gönderildi</div>
      <div class="clubRequestMeta">${activeBattleText(req)}</div>
      <div class="clubRequestActions">
        <button class="cancelReqBtn" onclick="cancelClubBattle()">İptal</button>
        <button disabled>Bekleniyor</button>
      </div>
      <div class="syncNote">Başka kullanıcı kulübe girip isteği kabul edince maç başlayacak.</div>
    </div>`;
  }else{
    clubRequestBox.innerHTML=`<div class="clubRequestBox">
      <div class="clubRequestTitle">Kulüp Savaş İsteği</div>
      <div class="clubRequestMeta">${activeBattleText(req)}</div>
      <div class="clubRequestActions">
        <button class="joinReqBtn" onclick="acceptClubBattle()">Katıl ve Başlat</button>
        <button class="cancelReqBtn" onclick="cancelClubBattle()">Reddet</button>
      </div>
    </div>`;
  }
}
function requestClubBattle(){
  const club=ensureClub();
  if(!club) return;
  if(socketReady){sendServer({type:"requestBattle"});return;}
  const me=currentUser()||progress.name||"Oyuncu";
  if(club.pendingBattle && club.pendingBattle.status==="waiting"){
    alert("Zaten aktif savaş isteği var.");
    return;
  }
  club.pendingBattle={
    id:"battle_"+Date.now()+"_"+Math.floor(Math.random()*9999),
    from:me,
    createdAt:Date.now(),
    status:"waiting",
    acceptedBy:null
  };
  club.chat=club.chat||[];
  club.chat.push({who:"Sistem",text:`${me} kulübe savaş isteği gönderdi.`,time:Date.now()});
  saveClub(club);
  renderClub();
}
function acceptClubBattle(){
  const club=ensureClub();
  if(!club || !club.pendingBattle || club.pendingBattle.status!=="waiting") return;
  const me=currentUser()||progress.name||"Oyuncu";
  if(socketReady){sendServer({type:"acceptBattle",battleId:club.pendingBattle.id});return;}
  if(club.pendingBattle.from===me){
    alert("Kendi savaş isteğine katılamazsın. Başka bir kullanıcı girmeli.");
    return;
  }
  club.pendingBattle.status="accepted";
  club.pendingBattle.acceptedBy=me;
  club.pendingBattle.acceptedAt=Date.now();
  club.chat=club.chat||[];
  club.chat.push({who:"Sistem",text:`${me}, ${club.pendingBattle.from} kullanıcısının savaş isteğini kabul etti.`,time:Date.now()});
  saveClub(club);
  lastHandledBattleId=club.pendingBattle.id;
  clubScreen.style.display="none";
  startGame();
}
function cancelClubBattle(){
  const club=ensureClub();
  if(!club || !club.pendingBattle) return;
  if(socketReady){sendServer({type:"cancelBattle"});return;}
  const me=currentUser()||progress.name||"Oyuncu";
  club.chat=club.chat||[];
  club.chat.push({who:"Sistem",text:`${me} savaş isteğini kapattı.`,time:Date.now()});
  club.pendingBattle=null;
  saveClub(club);
  renderClub();
}
function checkAcceptedBattle(){
  const club=loadClub();
  if(!club || !club.pendingBattle || club.pendingBattle.status!=="accepted") return;
  const me=currentUser()||progress.name||"Oyuncu";
  const req=club.pendingBattle;
  if(req.id===lastHandledBattleId) return;
  if(req.from===me || req.acceptedBy===me){
    lastHandledBattleId=req.id;
    if(clubScreen.style.display==="block"){
      clubScreen.style.display="none";
      startGame();
    }
  }
}
window.acceptClubBattle=acceptClubBattle;
window.cancelClubBattle=cancelClubBattle;
function startClubMatch(){
  requestClubBattle();
}
function updateLobby(){
  document.querySelector(".name").textContent=progress.name||"Oyuncu";
  trophyStat.textContent="🏆 "+progress.trophy;
  goldStat.textContent="🪙 "+progress.gold;
  topStats.textContent=`🏆${progress.trophy} 🪙${progress.gold}`;
  renderDeckPreview();
  renderChests();
}
function renderDeckPreview(){deckPreview.innerHTML=deck.map(k=>`<div class="cardMini">${cardHTML(k)}</div>`).join("")}
function renderChests(){
  chestSlots.innerHTML="";
  for(let i=0;i<5;i++){
    const d=document.createElement("div");
    d.className="chest";
    d.innerHTML=chestSlotHTML(i<progress.chests);
    d.onclick=()=>{if(i<progress.chests)openChest()};
    chestSlots.appendChild(d);
  }
}

function renderDeck(){
  hideCardMenu();
  deckCount.textContent=deck.length+"/8";
  deckGrid.innerHTML="";

  for(let i=0;i<8;i++){
    const k=deck[i];
    const d=document.createElement("div");
    d.className="deckSlot "+(k?"full":"");
    d.dataset.index=String(i);

    if(k){
      d.innerHTML=`<div class="deckSlotFull" draggable="true" data-k="${k}">
        ${cardHTML(k)}
        <div class="cardPointText">${getCardPointText(k)}</div>
      </div>`;
      d.onclick=(e)=>{
        e.stopPropagation();
        showCardMenu(i,e.clientX,e.clientY);
      };
      const inner=d.querySelector(".deckSlotFull");
      inner.addEventListener("dragstart",e=>{
        draggedCardKey=k;
        e.dataTransfer.setData("text/card",k);
        inner.classList.add("dragging");
      });
      inner.addEventListener("dragend",()=>{
        draggedCardKey=null;
        inner.classList.remove("dragging");
      });
    }else{
      d.innerHTML="Boş";
    }

    enableDropOnSlot(d,i);
    deckGrid.appendChild(d);
  }

  collection.innerHTML=ORDER.filter(k=>!deck.includes(k)).map(k=>`<div class="collectionCard" draggable="true" data-k="${k}">
    ${cardHTML(k)}
    <div class="cardPointText">${getCardPointText(k)}</div>
  </div>`).join("");

  collection.querySelectorAll(".collectionCard").forEach(el=>{
    const k=el.dataset.k;
    el.addEventListener("dragstart",e=>{
      draggedCardKey=k;
      e.dataTransfer.setData("text/card",k);
      el.classList.add("dragging");
    });
    el.addEventListener("dragend",()=>{
      draggedCardKey=null;
      el.classList.remove("dragging");
    });
    el.onclick=()=>{
      if(deck.includes(k)) return;
      if(deck.length<8){
        deck.push(k);
        saveProgress();
        renderDeck();
        updateLobby();
      }else{
        alert("Deste dolu. Sürükleyip dolu slotun üstüne bırakırsan o kartla değişir.");
      }
    };
  });
}

function openDeck(){deckScreen.style.display="block";renderDeck();}

function startGame(){
  if(!currentUser()){showAuth("Önce giriş yap.");return;}
  if(deck.length!==8){openDeck();return;}
  lobby.style.display="none";
  hud.style.display="flex";
  cardBar.style.display="flex";
  coinEl.style.display="block";
  msg.style.display="block";
  resetGame();
  game=true;
  last=performance.now();
  requestAnimationFrame(loop);
}



function resetGame(){
  coins=6;coinTimer=0;enemyTimer=3.5;selected=null;
  units=[];spells=[];buildings=[];projectiles=[];hitEffects=[];scoreP=0;scoreE=0;
  hand=deck.slice(0,4);nextIndex=4;

  // Kaleler biraz daha geri alındı
  castles=[
    // Rakip taraf
    makeCastle(0,W*0.22,field.h*0.22,2700,false),
    makeCastle(0,W*0.50,field.h*0.09,4250,true),
    makeCastle(0,W*0.78,field.h*0.22,2700,false),

    // Oyuncu taraf
    makeCastle(1,W*0.22,field.h*0.78,2700,false),
    makeCastle(1,W*0.50,field.h*0.91,4250,true),
    makeCastle(1,W*0.78,field.h*0.78,2700,false)
  ];

  renderHand();
  coinEl.textContent="Coin: "+coins;
  msg.textContent="Kart seç, kendi tarafına dokun.";
  scoreEl.textContent="Sen 0 - 0 Bot";
}

function makeCastle(team,x,y,hp,isKing){
  const lane = isKing ? "center" : (x < W/2 ? "left" : "right");
  return {team,x,y,hp,max:hp,isKing,lane,alive:true,w:isKing?72:60,h:isKing?78:66,cd:0,range:isKing?182:165,attackAnim:0,hitFlash:0};
}

function renderHand(){
  cardBar.innerHTML="";
  hand.forEach((k,i)=>{
    const c=CARDS[k];
    const d=document.createElement("div");
    d.className="card "+(selected===i?"selected ":"")+(coins<c.c?"disabled":"");
    d.innerHTML=cardHTML(k);
    d.onclick=(e)=>{e.stopPropagation();selected=selected===i?null:i;msg.textContent=selected===null?"Kart seç":c.n+" seçildi";renderHand();};
    cardBar.appendChild(d);
  });
}
function cycleHand(i){
  let next=deck[nextIndex%deck.length],safe=0;
  while(hand.includes(next)&&safe<20){nextIndex++;next=deck[nextIndex%deck.length];safe++;}
  hand[i]=next;
  nextIndex=(nextIndex+1)%deck.length;
}


function makeUnit(key,team,x,y){
  const c=CARDS[key];
  const radiusMap={skeleton:8,archer:10,spear:9,robot:12,knight:11,hog:13,giant:15,cageGoblin:14};
  return {
    key,team,x,y,hp:c.hp,max:c.hp,dmg:c.dmg||0,range:c.range||0,atk:c.atk||1,speed:c.speed||0,count:c.count||1,
    target:c.target||"all",kind:c.kind,r:radiusMap[key]||11,alive:true,cd:0,anim:Math.random()*10,attackAnim:0,hitFlash:0,facing:team===1?-1:1,
    aimDelay:0.5,currentTarget:null,lane:x < W/2 ? "left" : "right"
  };
}
function placeCard(x,y,team=1,key=null,suppressSend=false){
  if(!game) return;
  if(team===1){
    if(selected===null){msg.textContent="Önce kart seç";return;}
    key=hand[selected];
    const c=CARDS[key];
    if(coins<c.c){msg.textContent="Yeterli coin yok";return;}
    if(c.kind!=="spell" && y<field.h*0.58){msg.textContent="Kendi tarafına koy";return;}
    coins-=c.c;
    cycleHand(selected);
    selected=null;
    renderHand();
    coinEl.textContent="Coin: "+coins;
  }
  const c=CARDS[key];
  if(!c) return;
  if(c.kind==="spell"){
    spells.push({x,y,team,t:0.7,hit:false});
    msg.textContent="Ateş topu atıldı";
    if(team===1 && onlineMode && currentMatchId && !suppressSend) sendServer({type:"placeCard",matchId:currentMatchId,cardKey:key,x,y});
    return;
  }
  if(c.kind==="building"){
    buildings.push({key, x,y,team,hp:c.hp,max:c.hp,alive:true,spawned:false,lane:x < W/2 ? "left" : "right"});
    msg.textContent="Kafes kondu";
    if(team===1 && onlineMode && currentMatchId && !suppressSend) sendServer({type:"placeCard",matchId:currentMatchId,cardKey:key,x,y});
    return;
  }
  const spread=c.count===1?0:22;
  for(let i=0;i<c.count;i++){
    const ox=(i-(c.count-1)/2)*spread;
    const oy=(i%2)*10;
    units.push(makeUnit(key,team,x+ox,y+oy));
  }
  msg.textContent="Kart yerleştirildi";
  if(team===1 && onlineMode && currentMatchId && !suppressSend){
    sendServer({type:"placeCard",matchId:currentMatchId,cardKey:key,x,y});
  }
}
function boardTap(clientX,clientY){
  if(!game) return;
  const rect=canvas.getBoundingClientRect();
  const x=clientX-rect.left;
  const y=clientY-rect.top;
  if(y>field.h) return;
  placeCard(x,y,1);
}
canvas.addEventListener("pointerup",e=>boardTap(e.clientX,e.clientY));
canvas.addEventListener("click",e=>boardTap(e.clientX,e.clientY));



function spawnProjectile(kind,from,target,team,dmg){
  projectiles.push({
    kind,x:from.x,y:from.y-8,target,team,dmg,
    speed: kind==="arrow" ? 280 : (kind==="cannonball" ? 230 : 260),
    alive:true
  });
}
function updateProjectiles(dt){
  for(const p of projectiles){
    if(!p.alive) continue;
    if(!p.target || !p.target.alive){ p.alive=false; continue; }
    const tx=p.target.x, ty=p.target.y-4;
    const dx=tx-p.x, dy=ty-p.y;
    const d=Math.hypot(dx,dy);
    if(d<10){
      damageTarget(p.target,p.dmg);
      hitEffects.push({x:tx,y:ty,t:0.10,r:8,color:p.team===0?"255,120,120":"120,190,255"});
      p.alive=false;
      continue;
    }
    p.x += dx/Math.max(1,d)*p.speed*dt;
    p.y += dy/Math.max(1,d)*p.speed*dt;
  }
  projectiles=projectiles.filter(p=>p.alive);
}

function drawProjectile(p){
  ctx.save();
  if(p.kind==="arrow"){
    const ang=Math.atan2((p.target?.y ?? p.y)-p.y,(p.target?.x ?? p.x)-p.x);
    ctx.translate(p.x,p.y);
    ctx.rotate(ang);
    ctx.strokeStyle="#d0a160";
    ctx.lineWidth=3;
    ctx.beginPath(); ctx.moveTo(-10,0); ctx.lineTo(8,0); ctx.stroke();
    ctx.fillStyle="#eaeef6";
    ctx.beginPath(); ctx.moveTo(8,0); ctx.lineTo(2,-4); ctx.lineTo(2,4); ctx.closePath(); ctx.fill();
    ctx.strokeStyle="#f1e7c5";
    ctx.lineWidth=1.5;
    ctx.beginPath(); ctx.moveTo(-8,0); ctx.lineTo(-12,-4); ctx.moveTo(-8,0); ctx.lineTo(-12,4); ctx.stroke();
  }else if(p.kind==="cannonball"){
    ctx.fillStyle="rgba(0,0,0,.18)";
    ctx.beginPath(); ctx.arc(p.x+2,p.y+2,5,0,Math.PI*2); ctx.fill();
    ctx.fillStyle="#353535";
    ctx.beginPath(); ctx.arc(p.x,p.y,5,0,Math.PI*2); ctx.fill();
    ctx.strokeStyle="#8d8d8d";
    ctx.lineWidth=1.5;
    ctx.beginPath(); ctx.arc(p.x-1.5,p.y-1.5,1.3,0,Math.PI*2); ctx.stroke();
  }else{
    ctx.fillStyle="#ffd34f";
    ctx.beginPath(); ctx.arc(p.x,p.y,3,0,Math.PI*2); ctx.fill();
  }
  ctx.restore();
}

function sameLane(unit,obj){
  if(!obj) return false;
  if(obj.lane==="center" || obj.isKing) return true;
  return unit.lane===obj.lane;
}
function clampToLane(u){
  const pad=14;
  if(u.lane==="left"){
    const minX=pad;
    const maxX=W/2-pad;
    u.x=Math.max(minX,Math.min(maxX,u.x));
  }else{
    const minX=W/2+pad;
    const maxX=W-pad;
    u.x=Math.max(minX,Math.min(maxX,u.x));
  }
}

function getMovePoint(u,t){
  const crossesRiver = (u.y > riverBottom && t.y < riverTop) || (u.y < riverTop && t.y > riverBottom);
  if(!crossesRiver) return {x:t.x,y:t.y};

  const bridgeX = u.lane==="left" ? W*0.22 : W*0.78;

  if(Math.abs(u.x-bridgeX) > 6){
    return {x:bridgeX, y:u.y};
  }

  return {x:bridgeX, y:t.y};
}
function nearestTarget(u){
  let arr=[];
  if(u.target==="castle"){
    arr=[
      ...buildings.filter(b=>b.team!==u.team&&b.alive&&sameLane(u,b)),
      ...castles.filter(c=>c.team!==u.team&&c.alive&&sameLane(u,c))
    ];
  }else if(u.target==="units"){
    arr=[...units.filter(e=>e.team!==u.team&&e.alive&&sameLane(u,e))];
    if(arr.length===0) arr=[
      ...buildings.filter(b=>b.team!==u.team&&b.alive&&sameLane(u,b)),
      ...castles.filter(c=>c.team!==u.team&&c.alive&&sameLane(u,c))
    ];
  }else{
    arr=[
      ...units.filter(e=>e.team!==u.team&&e.alive&&sameLane(u,e)),
      ...buildings.filter(b=>b.team!==u.team&&b.alive&&sameLane(u,b)),
      ...castles.filter(c=>c.team!==u.team&&c.alive&&sameLane(u,c))
    ];
  }
  let best=null,bd=1e9;
  for(const t of arr){
    const d=Math.hypot(t.x-u.x,t.y-u.y);
    if(d<bd){bd=d;best=t;}
  }
  return best;
}
function damageTarget(t,n){
  t.hp-=n;
  t.hitFlash=0.18;
  hitEffects.push({x:t.x,y:t.y,t:0.18,r:12,color:t.team===0?"255,90,90":"90,160,255"});
  if(t.hp<=0){
    if(t.key==="cage" && !t.spawned){
      spawnCageGoblin(t);
    }
    t.alive=false;
    if(t.max===2700 || t.max===4250){
      if(t.team===0)scoreP++; else scoreE++;
      if(t.max===4250) endGame(t.team===0);
    }
  }
}



function spawnCageGoblin(cage){
  cage.spawned=true;
  const g=makeUnit("cageGoblin",cage.team,cage.x,cage.y);
  g.lane=cage.lane || (g.x < W/2 ? "left" : "right");
  g.facing=g.team===1?-1:1;
  units.push(g);
  hitEffects.push({x:cage.x,y:cage.y,t:0.32,r:24,color:cage.team===0?"255,110,110":"120,190,255"});
}
function updateGame(dt){
  coinTimer+=dt;
  if(coinTimer>=2){coins=Math.min(10,coins+1);coinTimer=0;renderHand();coinEl.textContent="Coin: "+coins;}
  if(!onlineMode) enemyTimer-=dt;
  if(!onlineMode && enemyTimer<=0){
    const opts=["knight","skeleton","hog","robot","archer","giant","spear","cage"];
    const k=opts[Math.floor(Math.random()*opts.length)];
    if(k==="cage") placeCard((Math.random()<0.5?W*0.22:W*0.78),field.h*0.35,0,"cage");
    else placeCard((Math.random()<0.5?W*0.22:W*0.78),field.h*0.35,0,k);
    enemyTimer=4.8+Math.random()*2.8;
  }

  for(const u of units){
    if(!u.alive) continue;
    u.cd-=dt;
    u.anim+=dt*Math.max(3,u.speed*0.06);
    u.attackAnim=Math.max(0,u.attackAnim-dt*5);
    u.hitFlash=Math.max(0,u.hitFlash-dt*4);

    const t=nearestTarget(u);
    if(!t){
      u.currentTarget=null;
      u.aimDelay=0.5;
      continue;
    }

    const d=Math.hypot(t.x-u.x,t.y-u.y);
    const inRange=d<u.range+18;

    if(u.currentTarget!==t){
      u.currentTarget=t;
      u.aimDelay=0.5;
    }

    if(inRange){
      if(u.aimDelay>0){
        u.aimDelay=Math.max(0,u.aimDelay-dt);
      }else if(u.cd<=0){
        if(u.key==="archer"){
          spawnProjectile("arrow",{x:u.x+u.facing*8,y:u.y-8},t,u.team,u.dmg);
        }else{
          damageTarget(t,u.dmg);
          hitEffects.push({x:t.x,y:t.y,t:0.12,r:10,color:u.team===0?"255,120,120":"120,190,255"});
        }
        u.cd=u.atk;
        u.attackAnim=1;
      }
    }else{
      u.aimDelay=0.5;
      const mp=getMovePoint(u,t);
      const md=Math.hypot(mp.x-u.x, mp.y-u.y);
      const nx=(mp.x-u.x)/Math.max(1,md), ny=(mp.y-u.y)/Math.max(1,md);
      u.facing=nx>=0?1:-1;
      u.x += nx*u.speed*dt;
      u.y += ny*u.speed*dt;
      clampToLane(u);
    }
  }

  for(const c of castles){
    if(!c.alive) continue;
    c.cd-=dt;
    c.attackAnim=Math.max(0,c.attackAnim-dt*4);
    c.hitFlash=Math.max(0,c.hitFlash-dt*4);

    // Kaleler karakterlere ateş etsin
    let best=null, bd=1e9;
    for(const u of units){
      if(!u.alive || u.team===c.team || !sameLane(c,u)) continue;
      const d=Math.hypot(u.x-c.x,u.y-c.y);
      if(d<c.range && d<bd){bd=d;best=u;}
    }

    if(best && c.cd<=0){
      const muzzleY = c.team===0 ? c.y-c.h/2+24 : c.y-c.h/2+2;
      spawnProjectile("cannonball",{x:c.x,y:muzzleY},best,c.team,26);
      c.cd=0.675;
      c.attackAnim=1;
      hitEffects.push({x:c.x,y:muzzleY,t:0.10,r:7,color:c.team===0?"255,220,120":"180,220,255"});
    }
  }

  for(const b of buildings){
    if(!b.alive) continue;
    b.hp -= 45*dt;
    b.hitFlash=Math.max(0,(b.hitFlash||0)-dt*4);
    if(b.hp<=0){ if(b.key==="cage" && !b.spawned) spawnCageGoblin(b); b.alive=false; }
  }

  for(const s of spells){
    s.t-=dt;
    if(s.t<=0 && !s.hit){
      s.hit=true;
      hitEffects.push({x:s.x,y:s.y,t:0.26,r:28,color:"255,160,60"});
      for(const u of units) if(u.team!==s.team && Math.hypot(u.x-s.x,u.y-s.y)<80) damageTarget(u,200);
      for(const c of castles) if(c.team!==s.team && c.alive && Math.hypot(c.x-s.x,c.y-s.y)<80) damageTarget(c,320);
      for(const b of buildings) if(b.team!==s.team && b.alive && Math.hypot(b.x-s.x,b.y-s.y)<80) damageTarget(b,200);
    }
  }

  updateProjectiles(dt);

  for(const e of hitEffects) e.t-=dt;
  units=units.filter(u=>u.alive);
  buildings=buildings.filter(b=>b.alive);
  spells=spells.filter(s=>s.t>-0.4);
  hitEffects=hitEffects.filter(e=>e.t>0);
  scoreEl.textContent=`Sen ${scoreP} - ${scoreE} Bot`;
}



function drawUnitModel(u){
  const enemy=u.team===0;
  const bob=Math.sin(u.anim*8)*1.4;
  const swing=Math.sin(Math.max(0,u.attackAnim)*Math.PI)*5;
  ctx.save();
  ctx.translate(u.x,u.y+bob);
  const s=u.r/11;
  ctx.scale(u.facing*s,s);

  // shadow + team ring
  ctx.fillStyle="rgba(0,0,0,.24)";
  ctx.beginPath();ctx.ellipse(0,12,13,4,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle=enemy?"#e04343":"#2f77ff";
  ctx.lineWidth=2.5;
  ctx.beginPath();ctx.arc(0,0,12,0,Math.PI*2);ctx.stroke();

  if(u.key==="robot"){ // Mini P.E.K.K.A.
    let g=ctx.createLinearGradient(0,-18,0,18);g.addColorStop(0,"#ecf4ff");g.addColorStop(1,"#6f7d90");
    ctx.fillStyle=g;ctx.strokeStyle="#202733";ctx.lineWidth=2;
    ctx.beginPath();ctx.roundRect(-10,-2,20,18,5);ctx.fill();ctx.stroke();
    ctx.beginPath();ctx.roundRect(-7,-15,14,12,4);ctx.fillStyle="#dbe5f0";ctx.fill();ctx.stroke();
    ctx.fillStyle="#61eaff";ctx.fillRect(-5,-11,10,3);
    ctx.fillStyle="rgba(255,255,255,.3)";ctx.fillRect(-8,-1,6,4);
    ctx.strokeStyle="#6a7888";ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(-10,4);ctx.lineTo(-16+swing*0.2,1-swing*0.2);ctx.moveTo(10,4);ctx.lineTo(16+swing*0.2,1-swing*0.2);ctx.stroke();
    ctx.strokeStyle="#b7c1cd";ctx.lineWidth=5;ctx.beginPath();ctx.moveTo(7,-1);ctx.lineTo(18+swing,-11);ctx.stroke();
    ctx.strokeStyle="#eef4fb";ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(15+swing,-8);ctx.lineTo(22+swing,-15);ctx.stroke();
  }else if(u.key==="knight"){
    let h=ctx.createLinearGradient(0,-20,0,5);h.addColorStop(0,"#eef5ff");h.addColorStop(1,"#8996a7");
    ctx.fillStyle=h;ctx.strokeStyle="#1d2633";ctx.lineWidth=2;
    ctx.beginPath();ctx.moveTo(-9,-6);ctx.quadraticCurveTo(0,-22,9,-6);ctx.lineTo(7,3);ctx.lineTo(-7,3);ctx.closePath();ctx.fill();ctx.stroke();
    let b=ctx.createLinearGradient(0,0,0,18);b.addColorStop(0,"#aab7c7");b.addColorStop(1,"#8794a6");
    ctx.fillStyle=b;ctx.beginPath();ctx.roundRect(-8,2,16,15,4);ctx.fill();ctx.stroke();
    ctx.fillStyle="#2d78ff";ctx.fillRect(-6,8,12,5);
    ctx.fillStyle="#111";ctx.fillRect(-5,-6,10,3);
    ctx.fillStyle="#8ff2ff";ctx.fillRect(-3,-6,2,2);ctx.fillRect(1,-6,2,2);
    ctx.strokeStyle="#d9e3ee";ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(8,-1);ctx.lineTo(18+swing,-10);ctx.stroke();
    ctx.fillStyle="#dce6f0";ctx.beginPath();ctx.arc(-11,7,5,0,Math.PI*2);ctx.fill();ctx.stroke();
  }else if(u.key==="skeleton"){
    ctx.fillStyle="#f3eedb";ctx.strokeStyle="#222";ctx.lineWidth=2;
    ctx.beginPath();ctx.arc(0,-8,8,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#111";ctx.beginPath();ctx.arc(-3,-9,2,0,Math.PI*2);ctx.arc(3,-9,2,0,Math.PI*2);ctx.fill();
    ctx.strokeStyle="#86795b";ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(-2,-3);ctx.lineTo(2,-3);ctx.stroke();
    ctx.fillStyle="#efe7cf";ctx.fillRect(-5,1,10,10);ctx.strokeRect(-5,1,10,10);
    ctx.strokeStyle="#efe7cf";ctx.lineWidth=3;ctx.lineCap="round";
    ctx.beginPath();ctx.moveTo(-5,4);ctx.lineTo(-12,6);ctx.moveTo(5,4);ctx.lineTo(12+swing,6-swing*0.3);ctx.moveTo(-2,11);ctx.lineTo(-5,17);ctx.moveTo(2,11);ctx.lineTo(5,17);ctx.stroke();
    ctx.strokeStyle="#d9caa6";ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(6,-1);ctx.lineTo(15+swing,-10);ctx.stroke();
  }else if(u.key==="hog"){
    ctx.fillStyle="#724025";ctx.strokeStyle="#24140c";ctx.lineWidth=2;
    ctx.beginPath();ctx.ellipse(0,3,14,9,0,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#a76b44";ctx.beginPath();ctx.arc(9,-1,6,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#d7b093";ctx.beginPath();ctx.ellipse(12,1,3,2,0,0,Math.PI*2);ctx.fill();
    ctx.fillStyle="#d1a079";ctx.beginPath();ctx.arc(-2,-12,6,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#3f2c7b";ctx.beginPath();ctx.moveTo(-10,-9);ctx.quadraticCurveTo(-2,-20,7,-9);ctx.lineTo(4,-1);ctx.lineTo(-7,-1);ctx.closePath();ctx.fill();ctx.stroke();
    ctx.strokeStyle="#8b5a2b";ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(3,-8);ctx.lineTo(15+swing,-14);ctx.stroke();
    ctx.fillStyle="#ccc";ctx.beginPath();ctx.moveTo(15+swing,-14);ctx.lineTo(12+swing,-10);ctx.lineTo(19+swing,-10);ctx.closePath();ctx.fill();
  }else if(u.key==="archer"){
    ctx.fillStyle="#ff79c9";ctx.strokeStyle="#252525";ctx.lineWidth=2;
    ctx.beginPath();ctx.moveTo(-9,-12);ctx.quadraticCurveTo(0,-23,9,-12);ctx.quadraticCurveTo(13,1,5,8);ctx.lineTo(-5,8);ctx.quadraticCurveTo(-13,1,-9,-12);ctx.fill();ctx.stroke();
    ctx.fillStyle="#f1c39d";ctx.beginPath();ctx.arc(0,-8,7,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#111";ctx.beginPath();ctx.arc(-2,-9,0.9,0,Math.PI*2);ctx.arc(2,-9,0.9,0,Math.PI*2);ctx.fill();
    ctx.fillStyle="#2d78ff";ctx.beginPath();ctx.roundRect(-8,3,16,14,4);ctx.fill();ctx.stroke();
    ctx.strokeStyle="#d69b3f";ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(9,-11);ctx.quadraticCurveTo(17+swing*0.6,-2,10+swing,11);ctx.stroke();
    ctx.strokeStyle="#f6e6ba";ctx.lineWidth=1.6;ctx.beginPath();ctx.moveTo(9,-11);ctx.lineTo(10+swing,11);ctx.stroke();
  }else if(u.key==="giant"){
    ctx.fillStyle="#4a2e18";ctx.strokeStyle="#222";ctx.lineWidth=2;
    ctx.beginPath();ctx.moveTo(-11,-13);ctx.quadraticCurveTo(0,-22,11,-13);ctx.lineTo(8,-6);ctx.lineTo(-8,-6);ctx.closePath();ctx.fill();ctx.stroke();
    ctx.fillStyle="#c9966c";ctx.beginPath();ctx.arc(0,-8,10,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#111";ctx.beginPath();ctx.arc(-2,-9,1,0,Math.PI*2);ctx.arc(2,-9,1,0,Math.PI*2);ctx.fill();
    ctx.fillStyle="#8b5a2c";ctx.beginPath();ctx.roundRect(-12,4,24,16,5);ctx.fill();ctx.stroke();
    ctx.fillStyle="#2d78ff";ctx.fillRect(-6,10,12,4);
    ctx.strokeStyle="#8b5a2c";ctx.lineWidth=5;ctx.beginPath();ctx.moveTo(10,4);ctx.lineTo(19+swing,1);ctx.stroke();
  }else if(u.key==="cageGoblin"){
    ctx.fillStyle="#4fc05b";ctx.strokeStyle="#222";ctx.lineWidth=2;
    ctx.beginPath();ctx.arc(0,-9,10,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#111";ctx.beginPath();ctx.arc(-3,-10,1.2,0,Math.PI*2);ctx.arc(3,-10,1.2,0,Math.PI*2);ctx.fill();
    ctx.strokeStyle="#173b17";ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(-4,-4);ctx.quadraticCurveTo(0,-1,4,-4);ctx.stroke();
    ctx.fillStyle="#74401f";ctx.beginPath();ctx.roundRect(-12,3,24,17,6);ctx.fill();ctx.stroke();
    ctx.fillStyle="#2d78ff";ctx.fillRect(-7,10,14,4);
    ctx.strokeStyle="#4fc05b";ctx.lineWidth=6;ctx.lineCap="round";
    ctx.beginPath();ctx.moveTo(-10,5);ctx.lineTo(-18-swing,13);ctx.moveTo(10,5);ctx.lineTo(18+swing,13);ctx.stroke();
    ctx.fillStyle="#3d8a42";ctx.beginPath();ctx.arc(-18-swing,13,4,0,Math.PI*2);ctx.arc(18+swing,13,4,0,Math.PI*2);ctx.fill();
}else if(u.key==="spear"){
    ctx.fillStyle="#56c85d";ctx.strokeStyle="#222";ctx.lineWidth=2;
    ctx.beginPath();ctx.arc(-2,-6,7,0,Math.PI*2);ctx.fill();ctx.stroke();
    ctx.fillStyle="#111";ctx.beginPath();ctx.arc(-4,-7,0.9,0,Math.PI*2);ctx.arc(0,-7,0.9,0,Math.PI*2);ctx.fill();
    ctx.fillStyle="#2d78ff";ctx.beginPath();ctx.roundRect(-8,3,14,13,4);ctx.fill();ctx.stroke();
    ctx.strokeStyle="#d9b56c";ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(6,2);ctx.lineTo(20+swing,-15);ctx.stroke();
    ctx.fillStyle="#e9edf5";ctx.beginPath();ctx.moveTo(20+swing,-15);ctx.lineTo(15+swing,-12);ctx.lineTo(17+swing,-19);ctx.closePath();ctx.fill();ctx.stroke();
  }else{
    ctx.fillStyle="#cfd8e5";ctx.strokeStyle="#1d2633";ctx.lineWidth=2;ctx.beginPath();ctx.arc(0,-8,6,0,Math.PI*2);ctx.fill();ctx.stroke();ctx.fillStyle="#999";ctx.fillRect(-6,1,12,12);ctx.strokeRect(-6,1,12,12);
  }

  if(u.hitFlash>0){ctx.fillStyle=`rgba(255,80,80,${u.hitFlash*0.6})`;ctx.beginPath();ctx.arc(0,0,14,0,Math.PI*2);ctx.fill();}
  ctx.restore();

  // Can barı: kendi takımın mavi, rakip takım kırmızı
  const barX=u.x-16, barY=u.y-u.r-12;
  ctx.fillStyle="#111";
  ctx.fillRect(barX,barY,32,4);
  ctx.fillStyle=u.team===1 ? "#3d8dff" : "#e04343";
  ctx.fillRect(barX,barY,32*(u.hp/u.max),4);

  // Oyun içi kart seviyesi: can barının solunda
  ctx.fillStyle=u.team===1 ? "#3d8dff" : "#e04343";
  ctx.strokeStyle="#111";
  ctx.lineWidth=2;
  ctx.beginPath();
  ctx.roundRect(barX-24,barY-7,20,14,5);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle="#fff";
  ctx.font="9px Arial";
  ctx.textAlign="center";
  ctx.textBaseline="middle";
  ctx.fillText("Sv"+cardLevel(u.key),barX-14,barY);
  ctx.textBaseline="alphabetic";
}

function drawBuilding(b){
  ctx.save();
  ctx.translate(b.x,b.y);
  ctx.fillStyle="rgba(0,0,0,.22)";ctx.beginPath();ctx.ellipse(0,20,18,5,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle=b.team===0?"#d14d4d":"#2f77ff";
  ctx.fillRect(-20,-18,40,36);
  ctx.strokeStyle="#4a2a12";ctx.lineWidth=4;ctx.strokeRect(-20,-18,40,36);
  ctx.strokeStyle="#d7a143";ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(-10,-18);ctx.lineTo(-10,18);ctx.moveTo(0,-18);ctx.lineTo(0,18);ctx.moveTo(10,-18);ctx.lineTo(10,18);ctx.stroke();
  if((b.hitFlash||0)>0){ctx.fillStyle=`rgba(255,80,80,${(b.hitFlash||0)*0.6})`;ctx.fillRect(-20,-18,40,36);}
  ctx.restore();
  ctx.fillStyle="#111";ctx.fillRect(b.x-18,b.y-28,36,4);
  ctx.fillStyle="#51d96a";ctx.fillRect(b.x-18,b.y-28,36*(b.hp/b.max),4);
}
function drawSpell(s){
  const yy=s.y-120*Math.max(0,s.t/0.7);
  ctx.fillStyle="#ff5a1f";ctx.beginPath();ctx.arc(s.x,yy,18,0,Math.PI*2);ctx.fill();
  ctx.fillStyle="#ffe56b";ctx.beginPath();ctx.arc(s.x-5,yy-5,8,0,Math.PI*2);ctx.fill();
}

function drawHitEffects(){
  for(const e of hitEffects){
    const p=e.t/0.18;
    ctx.strokeStyle=`rgba(${e.color},${Math.max(0.1,Math.min(1,p))})`;
    ctx.lineWidth=3;
    ctx.beginPath();ctx.arc(e.x,e.y,e.r*(1.3-p*0.6),0,Math.PI*2);ctx.stroke();
  }
}



function drawGame(){
  ctx.clearRect(0,0,W,H);
  const grassGrad=ctx.createLinearGradient(0,0,0,field.h);grassGrad.addColorStop(0,"#4b9b47");grassGrad.addColorStop(1,"#3f8c3c");ctx.fillStyle=grassGrad;ctx.fillRect(0,0,W,field.h);
  for(let y=0;y<field.h;y+=36){
    ctx.fillStyle=((y/36)%2<1)?"rgba(255,255,255,.04)":"rgba(0,0,0,.04)";
    ctx.fillRect(0,y,W,36);
  }

  const riverGrad=ctx.createLinearGradient(0,riverTop,0,riverBottom);riverGrad.addColorStop(0,"#3a9cf2");riverGrad.addColorStop(1,"#2879c8");ctx.fillStyle=riverGrad;ctx.fillRect(0,riverTop,W,riverBottom-riverTop);
  ctx.fillStyle="#8b5a2b";ctx.fillRect(W*0.22-45,riverTop-8,90,riverBottom-riverTop+16);ctx.fillRect(W*0.78-45,riverTop-8,90,riverBottom-riverTop+16);

  for(const c of castles){
    if(!c.alive) continue;
    ctx.save();ctx.translate(c.x,c.y + Math.sin(c.attackAnim*Math.PI)*-2);
    const body=c.team===0?"#e04343":"#2f77ff";
    const roof=c.team===0?"#b52a2a":"#1f5bd3";
    const recoil=Math.sin(c.attackAnim*Math.PI)*4;

    ctx.fillStyle="rgba(0,0,0,.22)";
    ctx.beginPath();ctx.ellipse(0,c.h*0.45,c.w*0.32,6,0,0,Math.PI*2);ctx.fill();

    ctx.fillStyle=body;
    ctx.fillRect(-c.w/2,-c.h/2+8,c.w,c.h-8);
    ctx.strokeStyle="#51321d";ctx.lineWidth=5;ctx.strokeRect(-c.w/2,-c.h/2+8,c.w,c.h-8);

    ctx.fillStyle=roof;
    for(let i=-2;i<=2;i++) ctx.fillRect(i*12-5,-c.h/2,10,14);

    ctx.fillStyle="#d7b16f";
    ctx.fillRect(-c.w/2+8,-c.h/2+10,c.w-16,10);

    const cannonBaseY=-c.h/2+15;
    ctx.fillStyle="#2f2f2f";
    ctx.beginPath(); ctx.arc(0,cannonBaseY,4.5,0,Math.PI*2); ctx.fill();
    if(c.team===0){
      ctx.fillRect(-3,cannonBaseY,6,13-recoil);
    }else{
      ctx.fillRect(-3,cannonBaseY-(13-recoil),6,13-recoil);
    }
    ctx.fillStyle="#585858";
    ctx.beginPath(); ctx.arc(0,cannonBaseY,2.2,0,Math.PI*2); ctx.fill();

    ctx.fillStyle="#6c3f1d";
    ctx.beginPath();ctx.roundRect(-9,c.h/2-22,18,22,6);ctx.fill();
    ctx.fillStyle="#bfe6ff";
    ctx.fillRect(-c.w/2+10,-2,8,10);ctx.fillRect(c.w/2-18,-2,8,10);
    ctx.fillStyle="#f2d266";
    ctx.fillRect(-2,-c.h/2-10,4,14);
    ctx.fillStyle=c.team===0?"#ffd6d6":"#d6e6ff";
    ctx.beginPath();ctx.moveTo(2,-c.h/2-10);ctx.lineTo(18,-c.h/2-4);ctx.lineTo(2,-c.h/2+2);ctx.closePath();ctx.fill();

    if(c.isKing){
      ctx.fillStyle="#f2d266";
      ctx.beginPath();ctx.moveTo(-10,-c.h/2+10);ctx.lineTo(-4,-c.h/2+2);ctx.lineTo(0,-c.h/2+10);ctx.lineTo(4,-c.h/2+2);ctx.lineTo(10,-c.h/2+10);ctx.closePath();ctx.fill();
    }
    if(c.hitFlash>0){ctx.fillStyle=`rgba(255,80,80,${c.hitFlash*0.5})`;ctx.fillRect(-c.w/2,-c.h/2+8,c.w,c.h-8);}
    ctx.restore();

    ctx.fillStyle="#fff";ctx.font="9px Arial";ctx.textAlign="center";
    ctx.fillText(Math.ceil(c.hp),c.x,c.y-c.h/2-18);
  }

  for(const b of buildings) drawBuilding(b);
  for(const u of units) drawUnitModel(u);
  for(const p of projectiles) drawProjectile(p);
  for(const s of spells) drawSpell(s);
  drawHitEffects();
}

function endGame(win){
  game=false;
  progress.trophy=Math.max(0,progress.trophy+(win?24:-22));
  progress.chests=Math.min(5,progress.chests+1);
  saveProgress();
  updateLobby();
  lobby.style.display="flex";
  hud.style.display="flex"; // briefly set then hide next lines? ensure consistency
  hud.style.display="none";
  cardBar.style.display="none";
  coinEl.style.display="none";
  msg.style.display="none";
  alert(win?"Kazandın!":"Kaybettin!");
}
function loop(t){
  if(!game) return;
  const dt=Math.min((t-last)/1000,1/30);
  last=t;
  updateGame(dt);
  drawGame();
  requestAnimationFrame(loop);
}

function openChest(){
  if(progress.chests<=0){alert("Sandık yok");return;}
  chestFlow="confirm";
  resetChestView();
  chestOverlay.style.display="flex";
}
function doChest(){
  if(chestFlow==="confirm"){
    if(progress.chests<=0){closeChestOverlay();return;}
    chestFlow="opening";
    chestRewardData=makeChestReward();
    progress.chests=Math.max(0,progress.chests-1);
    progress.gold=Math.max(0,progress.gold+chestRewardData.gold);
    if(!progress.cardPoints) progress.cardPoints={};
    ORDER.forEach(k=>{ if(typeof progress.cardPoints[k]!=="number") progress.cardPoints[k]=0; });
    progress.cardPoints[chestRewardData.cardKey]+=chestRewardData.points;
    saveProgress();
    updateLobby();

    chestText.textContent="Sandık açılıyor...";
    chestReward.style.display="none";
    chestYes.style.display="none";
    chestNo.style.display="none";
    chestModel.className="chestModel opening";

    setTimeout(()=>{
      if(chestFlow!=="opening") return;
      chestFlow="gold";
      chestModel.className="chestModel open";
      showGoldReward();
    }, 1200);
    return;
  }
  if(chestFlow==="gold"){
    chestFlow="card";
    showCardReward();
    return;
  }
  if(chestFlow==="card"){
    closeChestOverlay();
    return;
  }
}



function bindTap(el,fn){
  if(!el) return;
  let lastTap=0;
  const run=(e)=>{
    if(e){e.preventDefault();e.stopPropagation();}
    const now=performance.now();
    if(now-lastTap<160) return;
    lastTap=now;
    try{fn();}catch(err){
      console.error(err);
      if(authMsg) authMsg.textContent="Buton hatası: "+err.message;
    }
  };
  el.onclick=run;
  el.addEventListener("pointerup",run,{passive:false});
  el.addEventListener("touchend",run,{passive:false});
}

bindTap(battleBtn,()=>{onlineMode=false;currentMatchId=null;startGame();});
bindTap(deckBtn,openDeck);
bindTap(deckBack,()=>{deckScreen.style.display="none";});
bindTap(chestBtn,openChest);
bindTap(clubBtn,openClub);
bindTap(chestYes,doChest);
bindTap(chestNo,chestSecondary);
bindTap(nameBtn,()=>{nameOverlay.style.display="flex";nameInput.value=progress.name||"";});
bindTap(saveName,()=>{progress.name=nameInput.value.trim()||"Oyuncu";saveProgress();updateLobby();nameOverlay.style.display="none";});

bindTap(loginTab,()=>setAuthMode("login"));
bindTap(registerTab,()=>setAuthMode("register"));
bindTap(loginBtn,loginAccount);
bindTap(registerBtn,registerAccount);
bindTap(logoutBtn,logoutAccount);
bindTap(clubBack,closeClub);
bindTap(createClubBtn,createClub);
bindTap(leaveClubBtn,leaveClub);
bindTap(clubChatTab,()=>setClubTab("chat"));
bindTap(clubMembersTab,()=>setClubTab("members"));
bindTap(sendChatBtn,sendClubMessage);
bindTap(clubMatchBtn,startClubMatch);
chatInput.addEventListener("keydown",e=>{if(e.key==="Enter")sendClubMessage();});
bindTap(upgradeCardBtn,upgradeSelectedCard);
bindTap(removeCardBtn,removeSelectedCard);
document.addEventListener("click",e=>{if(cardMenu.style.display==="flex" && !cardMenu.contains(e.target)) hideCardMenu();});

loginPass.addEventListener("keydown",e=>{if(e.key==="Enter")loginAccount();});
regPass2.addEventListener("keydown",e=>{if(e.key==="Enter")registerAccount();});

migrateOldAccounts();
updateLobby();
if(currentUser()){
  hideAuth();
  connectServer();
}else{
  setAuthMode("login");
  showAuth();
}

window.clubInvite=clubInvite;
window.acceptClubBattle=acceptClubBattle;
window.cancelClubBattle=cancelClubBattle;
</script>
</body>
</html>
