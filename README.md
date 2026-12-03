<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#ffe5f0">
<title>Thông báo tuyển người yêu | Đỗ Mai Hương (Trang)</title>
<style>
:root{
  --pink:#f06fa7;--pink-dark:#c83f7d;--pink-soft:#fff0f6;
  --green:#5e9c71;--green-soft:#eff8ef;--ink:#493b45;
  --muted:#887783;--white:#fff;--line:#f4dce7;
  --shadow:0 12px 34px rgba(178,91,133,.12);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{
  margin:0;font-family:system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
  color:var(--ink);line-height:1.7;
  background:linear-gradient(145deg,#fff8fb 0%,#f4fbf2 55%,#fff5f9 100%);
}
a{color:inherit}
.wrap{width:min(100% - 32px,960px);margin:auto}
.hero{
  position:relative;overflow:hidden;text-align:center;padding:68px 20px 48px;
  background:linear-gradient(135deg,#ffd8e9,#fff0f6 55%,#e6f5e6);
  border-bottom:1px solid var(--line);
}
.hero:before,.hero:after{content:"♡";position:absolute;color:#fff8;font-size:150px;line-height:1}
.hero:before{left:3%;top:10px;transform:rotate(-18deg)}
.hero:after{right:4%;bottom:-20px;transform:rotate(16deg)}
.hero-inner{position:relative;z-index:1;max-width:700px;margin:auto}
.kicker{display:inline-block;padding:6px 15px;border-radius:30px;background:#ffffffb8;color:var(--pink-dark);font-weight:800;letter-spacing:1.5px;font-size:.78rem}
h1{font-size:clamp(2rem,7vw,3.6rem);line-height:1.12;margin:16px 0 8px;color:#b83d78}
.hero-nick{font-size:0.62em;font-weight:750;color:#c83f7d}
.hero-name{font-size:1.25rem;font-weight:800;color:#5e946b}
.hero p{max-width:560px;margin:12px auto 22px;color:#705c69}
.tags{display:flex;flex-wrap:wrap;justify-content:center;gap:9px;margin:20px 0 26px}
.tag{background:#ffffffc9;border:1px solid #fff;padding:7px 13px;border-radius:30px;font-size:.9rem;font-weight:700}
.cta{
  display:inline-flex;align-items:center;justify-content:center;gap:6px;
  text-decoration:none;border:none;cursor:pointer;font-family:inherit;font-size:.98rem;
  background:linear-gradient(120deg,#ed75a9,#d84e8c);color:#fff;padding:12px 22px;border-radius:30px;
  font-weight:800;box-shadow:0 8px 18px #d84e8c38;transition:transform .2s, box-shadow .2s;
}
.cta:hover{transform:translateY(-2px);box-shadow:0 10px 22px #d84e8c52}
.cta-secondary{
  background:#fff;color:var(--pink-dark);border:1.5px solid #f0b3ce;box-shadow:none;
}
.cta-secondary:hover{background:#fff5f9;box-shadow:0 6px 15px #d84e8c1f}
.cta-fb{
  background:linear-gradient(120deg,#1877f2,#0d65d9);color:#fff;box-shadow:0 8px 18px rgba(24,119,242,.25);
}
.cta-fb:hover{box-shadow:0 10px 22px rgba(24,119,242,.38)}
.cta-zalo{
  background:linear-gradient(120deg,#0068ff,#0052cc);color:#fff;box-shadow:0 8px 18px rgba(0,104,255,.24);
}
.cta-zalo:hover{box-shadow:0 10px 22px rgba(0,104,255,.36)}
.cta-tiktok{
  background:linear-gradient(120deg,#242429,#473545);color:#fff;box-shadow:0 8px 18px rgba(36,36,41,.22);
}
.cta-tiktok:hover{box-shadow:0 10px 22px rgba(36,36,41,.34)}
nav{position:sticky;top:0;z-index:10;background:#fffdf8ed;backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
.nav-inner{display:flex;gap:8px;overflow-x:auto;padding:11px 0;scrollbar-width:none}
.nav-inner::-webkit-scrollbar{display:none}
nav a{white-space:nowrap;text-decoration:none;font-size:.84rem;font-weight:750;color:#806b78;background:#fff2f7;padding:7px 12px;border-radius:20px}
nav a:hover{background:#fbd7e7;color:var(--pink-dark)}
main{padding:28px 0 54px}
section{margin:0 0 24px;scroll-margin-top:84px}
.section-head{display:flex;align-items:center;gap:13px;margin:0 0 14px}
.num{flex:0 0 42px;height:42px;display:grid;place-items:center;border-radius:14px;background:var(--pink-soft);color:var(--pink-dark);font-weight:900}
h2{font-size:1.35rem;margin:0;color:#a94375}
.sub{margin:1px 0 0;color:var(--muted);font-size:.9rem}
.panel{background:#ffffffdc;border:1px solid var(--line);border-radius:22px;padding:20px;box-shadow:var(--shadow)}
.profile-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}
.info{background:#fff8fb;border:1px solid #f8e6ee;border-radius:15px;padding:12px 14px;min-width:0}
.info small{display:block;color:var(--muted);font-size:.72rem;font-weight:800;letter-spacing:.6px}
.info strong{display:block;font-size:1rem;overflow-wrap:anywhere}
.quote{margin:17px 0 0;padding:15px 17px;border-left:4px solid #78ad7c;background:var(--green-soft);border-radius:0 14px 14px 0;font-weight:750;color:#477653}
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.subpanel{padding:17px;border-radius:18px;background:#fff8fb;border:1px solid var(--line)}
.subpanel.green{background:var(--green-soft);border-color:#dceedd}
h3{margin:0 0 10px;font-size:1.06rem}
ul{margin:0;padding-left:20px}
li{padding:3px 0}
.poem-mini{margin:16px 0 0;text-align:center;padding:15px;background:#f7f2fb;border-radius:16px;color:#765b79;font-style:italic}

/* Khu vực nổi bật riêng cho Xem Hương nhép nhạc TikTok */
.tiktok-showcase{
  position:relative;overflow:hidden;text-align:center;
  padding:28px 20px;border-radius:24px;
  background:linear-gradient(135deg,#1d1722 0%,#3a1d35 48%,#1b2b28 100%);
  color:#fff;
  border:2px solid #ff6fb1;
  box-shadow:0 16px 36px rgba(216,78,140,.28);
}
.tiktok-showcase:before{
  content:"♪";position:absolute;left:18px;top:8px;font-size:68px;
  color:rgba(37,244,238,.18);transform:rotate(-15deg);pointer-events:none;
}
.tiktok-showcase:after{
  content:"♫";position:absolute;right:20px;bottom:6px;font-size:74px;
  color:rgba(254,44,85,.22);transform:rotate(14deg);pointer-events:none;
}
.tiktok-badge{
  display:inline-flex;align-items:center;gap:6px;
  padding:5px 14px;border-radius:30px;
  background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.24);
  font-size:.78rem;font-weight:850;letter-spacing:1.2px;color:#ff9ac8;
}
.tiktok-showcase h3{
  font-size:clamp(1.35rem,4.5vw,1.85rem);margin:10px 0 6px;color:#fff;
}
.tiktok-showcase p{
  max-width:540px;margin:0 auto 18px;color:#f3dce8;font-size:.96rem;
}
.btn-tiktok-hero{
  display:inline-flex;align-items:center;justify-content:center;gap:9px;
  border:none;cursor:pointer;font-family:inherit;font-size:1.05rem;font-weight:900;
  padding:14px 28px;border-radius:40px;color:#fff;
  background:linear-gradient(120deg,#fe2c55,#f06fa7 55%,#25f4ee);
  background-size:180% 180%;
  box-shadow:0 10px 26px rgba(254,44,85,.45);
  transition:transform .2s, box-shadow .2s;
  animation:pulseGlow 2.4s infinite;
}
.btn-tiktok-hero:hover{
  transform:translateY(-2px) scale(1.02);
  box-shadow:0 14px 30px rgba(254,44,85,.6);
}
@keyframes pulseGlow{
  0%,100%{box-shadow:0 10px 24px rgba(254,44,85,.42)}
  50%{box-shadow:0 12px 32px rgba(37,244,238,.52)}
}

/* Khung hiển thị video Drive sau khi bấm */
.tiktok-viewer{
  display:none;margin-top:20px;padding:18px;border-radius:20px;
  background:rgba(255,255,255,.97);color:var(--ink);
  border:1.5px solid #f4b6d2;text-align:center;
  animation:fadeIn .32s ease;
}
.tiktok-viewer.open{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(-8px)}to{opacity:1;transform:translateY(0)}}
.clip-picker{
  display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin-bottom:14px;
}
.clip-btn{
  border:1px solid #e6c2d3;background:#fdf7fa;color:#6c3a56;
  padding:7px 14px;border-radius:18px;font-weight:750;font-size:.84rem;cursor:pointer;font-family:inherit;
  transition:all .15s;
}
.clip-btn:hover{border-color:var(--pink);background:#fff0f6}
.clip-btn.active{
  background:#242429;color:#fff;border-color:#242429;
}
.media-stage{
  max-width:380px;margin:0 auto;border-radius:18px;overflow:hidden;
  background:#151218;border:2px solid #f2bdd5;box-shadow:0 10px 24px rgba(0,0,0,.16);
}
.media-stage iframe{
  display:block;width:100%;height:520px;border:0;background:#000;
}
.media-caption{
  margin:10px auto 0;max-width:440px;font-size:.88rem;font-weight:700;color:#7a4462;
}
.viewer-controls{
  display:flex;flex-wrap:wrap;justify-content:center;gap:9px;margin-top:14px;
}

.warning{
  margin-top:17px;padding:22px 16px;text-align:center;border-radius:20px;
  background:linear-gradient(135deg,#fff0c9,#ffe0d8 52%,#ffe8f1);
  border:2px solid #f1a05e;box-shadow:0 10px 28px rgba(225,123,65,.2);
}
.warning .warning-title{font-size:.82rem;font-weight:950;letter-spacing:2px;color:#a94c20}
.warning .warning-main{font-size:clamp(1.45rem,5vw,2.1rem);font-weight:1000;color:#9d351f;line-height:1.25;margin:8px 0}
.warning .warning-note{font-size:.9rem;font-weight:700;color:#89513c}
.note{font-size:.88rem;color:var(--muted);margin:14px 0 0}
.benefits{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.benefit{border:1px solid var(--line);background:#fff9fc;border-radius:17px;padding:15px}
.benefit .emoji{font-size:1.55rem}
.benefit h3{margin:4px 0 3px}
.benefit p{margin:0;color:#756674;font-size:.92rem}
.vip{
  margin-top:20px;padding:24px 20px;text-align:center;border-radius:24px;
  color:#81365f;background:linear-gradient(135deg,#ffe0ed 0%,#fff1f7 45%,#e7f6e7 100%);
  border:2px solid #ee9bc0;box-shadow:0 14px 32px rgba(210,91,147,.22);
  position:relative;overflow:hidden;
}
.vip:before{content:"✧";position:absolute;top:4px;left:14px;font-size:44px;color:#fff}
.vip:after{content:"✧";position:absolute;bottom:0;right:15px;font-size:50px;color:#fff}
.vip-label{font-size:.78rem;letter-spacing:2px;font-weight:900;color:#b34a7c}
.vip h3{font-size:1.55rem;margin:6px 0;color:#c13f80}
.vip-lead{font-size:1.08rem;font-weight:850}
.vip p{margin:8px auto;max-width:620px}
.vip .vip-last{font-weight:900;color:#a33b70;margin-top:14px}
.poems{display:grid;gap:13px}
.poem{padding:18px;text-align:center;border-radius:18px;background:#fff8fb;border:1px solid var(--line);white-space:pre-line}
.poem:nth-child(2){background:#f1f8ef;border-color:#dcebd9}
.poem strong{display:block;margin-bottom:8px;color:#a94375}
.poem-end{font-weight:850;color:#a94375;font-size:1.04rem;text-align:center;margin:18px 0 0}
.apply{text-align:center;background:linear-gradient(135deg,#fff0f6,#f0f8ef)}
.apply p{margin:4px 0 16px}
.btn-group{display:flex;flex-wrap:wrap;justify-content:center;gap:10px}

.apply-form{
  display:none;
  margin-top:22px;
  padding:20px;
  background:#ffffffeb;
  border:1.5px solid #f2bdd5;
  border-radius:18px;
  text-align:left;
  max-width:580px;
  margin-left:auto;
  margin-right:auto;
  box-shadow:0 8px 24px rgba(200,63,125,.08);
  animation:fadeIn .3s ease;
}
.apply-form.open{display:block}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.form-group{margin-bottom:13px}
.form-group label{display:block;font-size:.85rem;font-weight:750;color:#81365f;margin-bottom:5px}
.form-group input,.form-group textarea,.form-group select{
  width:100%;padding:10px 13px;border:1px solid #ecc6d7;border-radius:12px;
  font-family:inherit;font-size:.94rem;color:var(--ink);background:#fff9fc;outline:none;
}
.form-group input:focus,.form-group textarea:focus,.form-group select:focus{
  border-color:var(--pink);background:#fff;box-shadow:0 0 0 3px #f06fa722;
}
.email-provider-box{
  background:#fff5f9;border:1px dashed #e9abc7;border-radius:14px;padding:12px 14px;margin-bottom:14px;
}
.provider-options{
  display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-top:8px;
}
.provider-item{
  display:flex;align-items:center;gap:7px;background:#fff;border:1px solid #f0cde0;
  padding:8px 11px;border-radius:10px;cursor:pointer;font-size:.88rem;font-weight:650;
  transition:all .15s;
}
.provider-item:hover{border-color:var(--pink);background:#fff9fc}
.provider-item input[type="radio"]{width:auto;accent-color:var(--pink-dark);margin:0}
.form-actions{display:flex;flex-wrap:wrap;justify-content:flex-end;gap:10px;margin-top:8px}
.btn-cancel{
  background:#f5eef2;color:#7a6773;border:none;padding:10px 18px;border-radius:25px;
  font-weight:700;cursor:pointer;font-family:inherit;
}
.btn-copy{
  background:var(--green-soft);color:#3c6e49;border:1px solid #b8dec0;padding:10px 16px;
  border-radius:25px;font-weight:750;cursor:pointer;font-family:inherit;font-size:.9rem;
}
.btn-copy:hover{background:#e2f3e3}
.copy-status{
  display:none;margin-top:10px;padding:10px 13px;border-radius:12px;
  background:#eff8ef;border:1px solid #b8dec0;color:#3c6e49;font-size:.86rem;font-weight:650;
}

.contacts{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}
.contact{display:flex;align-items:center;gap:12px;padding:13px;border-radius:15px;background:#fff8fb;border:1px solid var(--line);text-decoration:none;min-width:0}
.contact .ci{font-size:1.45rem}
.contact small{display:block;color:var(--muted);font-size:.76rem}
.contact strong{display:block;overflow-wrap:anywhere}
footer{text-align:center;padding:32px 16px 42px;color:#8a7180;background:#fff8fb;border-top:1px solid var(--line)}
footer .heart{font-size:1.6rem;color:var(--pink)}
footer p{margin:5px 0}
@media(max-width:640px){
 .wrap{width:min(100% - 22px,960px)}
 .hero{padding:52px 15px 38px}
 .two-col,.form-row,.provider-options{grid-template-columns:1fr}
 .benefits{grid-template-columns:1fr}
 .profile-grid{gap:8px}
 .info{padding:10px}
 .info strong{font-size:.94rem}
 .panel{padding:15px}
 .contacts{grid-template-columns:1fr}
 .media-stage iframe{height:460px}
}
</style>
</head>
<body>
<header class="hero">
  <div class="hero-inner">
    <span class="kicker">💗 THÔNG BÁO TUYỂN NGƯỜI YÊU</span>
    <h1>Đỗ Mai Hương <span class="hero-nick">(Trang)</span></h1>
    <div class="hero-name">Một chiếc profile tìm người thương ♡</div>
    <p>Tìm một người thương thật lòng,<br>cùng nhau vui vẻ và đồng hành lâu dài.</p>
    <div class="tags">
      <span class="tag">🎀 Tone hồng</span><span class="tag">🍀 Yêu màu xanh</span>
      <span class="tag">✨ ABG</span><span class="tag">🎮 Roblox</span>
    </div>
    <a class="cta" href="#ung-tuyen">Gửi tín hiệu làm quen 💌</a>
  </div>
</header>

<nav aria-label="Điều hướng">
  <div class="wrap nav-inner">
    <a href="#ho-so">01 · Hồ sơ</a><a href="#so-thich">02 · Sở thích</a>
    <a href="#tiktok-nhep">03 · TikTok</a><a href="#tieu-chi">04 · Tiêu chí</a>
    <a href="#quyen-loi">05 · Quyền lợi</a><a href="#tho-tinh">06 · Thơ tình</a>
    <a href="#ung-tuyen">07 · Gửi tín hiệu</a><a href="#lien-he">08 · Liên hệ</a>
  </div>
</nav>

<main class="wrap">
<section id="ho-so">
  <div class="section-head"><span class="num">01</span><div><h2>🌷 Hồ sơ ứng viên</h2><p class="sub">Một vài thông tin cơ bản về Hương (Trang)</p></div></div>
  <div class="panel">
    <div class="profile-grid">
      <div class="info"><small>👩 HỌ VÀ TÊN (BIỆT DANH)</small><strong>Đỗ Mai Hương (Trang)</strong></div>
      <div class="info"><small>🎂 NGÀY SINH</small><strong>29/10/2009</strong></div>
      <div class="info"><small>📍 QUÊ QUÁN</small><strong>Cổ Loa, Đông Anh, Hà Nội</strong></div>
      <div class="info"><small>📏 CHIỀU CAO</small><strong>1m55</strong></div>
      <div class="info"><small>⚖️ CÂN NẶNG</small><strong>40kg</strong></div>
      <div class="info"><small>👟 SIZE GIÀY</small><strong>36</strong></div>
      <div class="info"><small>👗 SIZE QUẦN ÁO</small><strong>M</strong></div>
      <div class="info"><small>🎨 MÀU YÊU THÍCH</small><strong>Xanh lá</strong></div>
      <div class="info"><small>📚 LỚP</small><strong>12A10</strong></div>
      <div class="info"><small>🏫 TRƯỜNG</small><strong>TT GDNN–GDTX Số 3</strong></div>
    </div>
    <div class="quote">“Người mét 5 nhưng cái tôi 5 mét mốt.”<br><span style="font-weight:500">Nhỏ nhắn về chiều cao, cá tính thì không hề nhỏ! ♡</span></div>
  </div>
</section>

<section id="so-thich">
  <div class="section-head"><span class="num">02</span><div><h2>🎀 Sở thích &amp; phong cách</h2><p class="sub">Những điều làm nên màu sắc riêng</p></div></div>
  <div class="two-col">
    <div class="subpanel"><h3>💗 Sở thích</h3><ul>
      <li>📸 Thích chụp ảnh, lưu lại khoảnh khắc xinh xắn.</li>
      <li>🎵 Thích nhép nhạc TikTok, bắt trend theo tâm trạng.</li>
      <li>🎮 Game yêu thích: Roblox.</li>
    </ul></div>
    <div class="subpanel green"><h3>✨ Phong cách</h3><ul>
      <li>Em ghệ tone hồng.</li><li>Phong cách ABG, cá tính.</li><li>Có nét đáng yêu và chất riêng.</li>
    </ul></div>
  </div>
  <div class="poem-mini">Ban ngày thích chụp ảnh xinh xinh,<br>Ban đêm Roblox cùng mình chill chill.<br>TikTok nhép nhạc hết mình,<br>Tone hồng ABG, chân tình vẫn luôn.</div>
</section>

<section id="tiktok-nhep">
  <div class="section-head"><span class="num">03</span><div><h2>🎬 Góc TikTok của Hương</h2><p class="sub">Xem trực tiếp 4 video nhép nhạc ngay trên trang</p></div></div>
  <div class="tiktok-showcase">
    <span class="tiktok-badge">✨ GÓC NỔI BẬT · @DMAIHUOG</span>
    <h3>🎵 Xem Hương nhép nhạc TikTok</h3>
    <p>Bấm vào nút bên dưới để mở ngay khung xem video nhép nhạc của Hương (Trang) ngay tại trang này!</p>
    <button type="button" class="btn-tiktok-hero" id="openTiktokMediaBtn">🎬 Xem Hương nhép nhạc TikTok</button>

    <div class="tiktok-viewer" id="tiktokViewer">
      <div class="clip-picker" id="clipPicker"></div>
      <div class="media-stage" id="mediaStage"></div>
      <div class="media-caption" id="mediaCaption"></div>

      <div class="viewer-controls">
        <a class="cta cta-tiktok" href="https://www.tiktok.com/@dmaihuog?_r=1&_t=ZS-9BuSCaT9FFR" target="_blank" rel="noopener noreferrer">Mở kênh TikTok @dmaihuog ↗</a>
        <button type="button" class="btn-cancel" id="closeTiktokMediaBtn">Thu gọn</button>
      </div>
    </div>
  </div>
</section>

<section id="tieu-chi">
  <div class="section-head"><span class="num">04</span><div><h2>📋 Tiêu chí tuyển người yêu</h2><p class="sub">Có tiêu chuẩn, nhưng quan trọng nhất vẫn là chân thành</p></div></div>
  <div class="panel">
    <div class="two-col">
      <div class="subpanel"><h3>✨ Ngoại hình mong muốn</h3><ul>
        <li>Chiều cao trên 1m70.</li><li>Có cơ bụng 6 múi là điểm cộng.</li><li>Da sáng, mũi cao.</li><li>Tóc tai gọn gàng, sạch sẽ.</li>
      </ul></div>
      <div class="subpanel green"><h3>💚 Tính cách &amp; lối sống</h3><ul>
        <li>Học hành tốt, có mục tiêu và biết cố gắng.</li><li>Biết quan tâm, lắng nghe và chia sẻ.</li><li>Không gia trưởng, không kiểm soát người yêu.</li><li>Không vô tâm, không mập mờ nhiều mối quan hệ.</li><li>Không boy phố.</li>
      </ul></div>
    </div>
    <div class="warning">
      <div class="warning-title">⚠️ LƯU Ý ĐẶC BIỆT ⚠️</div>
      <div class="warning-main">Không mang họ TRƯƠNG</div>
      <div class="warning-note">Đây là tiêu chí ngoại lệ — vui lòng đọc kỹ trước khi gửi tín hiệu!</div>
    </div>
    <p class="note">Ghi chú: Ngoại hình là điểm cộng; sự tử tế, tôn trọng và chân thành mới là điều quan trọng nhất.</p>
  </div>
</section>

<section id="quyen-loi">
  <div class="section-head"><span class="num">05</span><div><h2>🎁 Quyền lợi khi trúng tuyển</h2><p class="sub">Gói quyền lợi dành cho người thương chính thức</p></div></div>
  <div class="benefits">
    <article class="benefit"><div class="emoji">🌞</div><h3>Chăm sóc mỗi ngày</h3><p>Nhận lời chúc buổi sáng, chúc ngủ ngon và những tin nhắn hỏi han.</p></article>
    <article class="benefit"><div class="emoji">🫶</div><h3>Lắng nghe &amp; sẻ chia</h3><p>Có người ở bên khi vui, lúc buồn và biết lắng nghe tâm sự.</p></article>
    <article class="benefit"><div class="emoji">💗</div><h3>Yêu thương &amp; dỗ dành</h3><p>Được khen xinh, quan tâm và dỗ dành lúc giận.</p></article>
    <article class="benefit"><div class="emoji">📸</div><h3>Lưu giữ kỷ niệm</h3><p>Cùng chụp ảnh, đi chơi và tạo thật nhiều khoảnh khắc đẹp.</p></article>
    <article class="benefit"><div class="emoji">🍚</div><h3>Nhắc nhở nhẹ nhàng</h3><p>Nhớ ăn uống đầy đủ, nghỉ ngơi và chăm sóc bản thân.</p></article>
    <article class="benefit"><div class="emoji">🌱</div><h3>Cùng nhau tiến bộ</h3><p>Đồng hành trong học tập, phát triển và cố gắng tốt hơn.</p></article>
    <article class="benefit"><div class="emoji">🤝</div><h3>Tôn trọng lẫn nhau</h3><p>Tôn trọng không gian riêng và các mối quan hệ cá nhân.</p></article>
    <article class="benefit"><div class="emoji">🗓️</div><h3>Nhớ ngày đặc biệt</h3><p>Quan tâm những dịp quan trọng và tạo bất ngờ nho nhỏ.</p></article>
  </div>
  <div class="vip">
    <div class="vip-label">✧ CHỈ DÀNH CHO NGƯỜI ĐẶC BIỆT ✧</div>
    <h3>💎 ĐẶC QUYỀN VIP 💎</h3>
    <div class="vip-lead">Một vị trí độc quyền trong trái tim Hương 💗</div>
    <p>Được ưu tiên yêu thương, quan tâm và đồng hành mỗi ngày.</p>
    <p>Có những buổi hẹn hò riêng, những bất ngờ nho nhỏ và thật nhiều kỷ niệm đáng nhớ.</p>
    <p>💕 Một tình cảm rõ ràng, nghiêm túc và chân thành.</p>
    <div class="vip-last">Đặc quyền này không áp dụng đại trà — chỉ trao cho đúng người!</div>
  </div>
</section>

<section id="tho-tinh">
  <div class="section-head"><span class="num">06</span><div><h2>💌 Một chút thơ gửi người đang đọc</h2><p class="sub">Gửi đến người có ý định gửi tín hiệu</p></div></div>
  <div class="poems">
    <div class="poem"><strong>🌷 Bài thơ thứ nhất</strong>Trời xanh mây trắng nắng vàng,<br>Em đây tuyển bạn đồng hành dài lâu.<br>Không cần giàu có sang giàu,<br>Chỉ cần tử tế, trước sau chân thành.</div>
    <div class="poem"><strong>🍀 Bài thơ thứ hai</strong>Hoa xanh rồi cũng sẽ tàn,<br>Nhưng tình chân thật chẳng màng thời gian.<br>Nếu anh đã có tấm lòng,<br>Đừng ngần ngại nhé, mình cùng làm quen!</div>
  </div>
  <p class="poem-end">Không cần anh là chàng trai hoàn hảo.<br>Chỉ cần anh là người không khiến em phải hoài nghi.<br><br>“Em không tìm người để khoe, em tìm người để thương.” 💗</p>
</section>

<section id="ung-tuyen">
  <div class="section-head"><span class="num">07</span><div><h2>📝 Gửi tín hiệu làm quen</h2><p class="sub">Nếu thấy phù hợp thì đừng ngại bắt chuyện nhé</p></div></div>
  <div class="panel apply">
    <h3>💌 Bạn muốn làm quen với Hương (Trang)?</h3>
    <p>Chọn hình thức gửi tín hiệu thuận tiện nhất cho bạn nhé.</p>
    <div class="btn-group">
      <button type="button" class="cta" id="toggleApplyBtn">Gửi tín hiệu qua Email 💌</button>
      <a class="cta cta-zalo" href="https://zalo.me/0328375293" target="_blank" rel="noopener noreferrer">Gửi tín hiệu qua Zalo 💬</a>
      <a class="cta cta-tiktok" href="https://www.tiktok.com/@dmaihuog?_r=1&_t=ZS-9BuSCaT9FFR" target="_blank" rel="noopener noreferrer">Gửi tín hiệu qua TikTok 🎵</a>
      <a class="cta cta-fb" href="https://www.facebook.com/maihuongg.do.2024?mibextid=wwXIfr&mibextid=wwXIfr" target="_blank" rel="noopener noreferrer">Gửi tín hiệu qua Facebook 📘</a>
      <a class="cta cta-secondary" href="https://www.instagram.com/d_huong29/" target="_blank" rel="noopener noreferrer">Nhắn qua Instagram 📸</a>
    </div>

    <form class="apply-form" id="applyForm">
      <div class="form-row">
        <div class="form-group">
          <label for="appName">Họ và tên của bạn *</label>
          <input type="text" id="appName" placeholder="VD: Nguyễn Văn A (Không họ Trương nha)" required>
        </div>
        <div class="form-group">
          <label for="appBirth">Năm sinh *</label>
          <input type="text" id="appBirth" placeholder="VD: 2008" required>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="appHeight">Chiều cao</label>
          <input type="text" id="appHeight" placeholder="VD: 1m75">
        </div>
        <div class="form-group">
          <label for="appSenderEmail">Email của bạn (để gửi &amp; nhận hồi âm) *</label>
          <input type="email" id="appSenderEmail" placeholder="VD: ban@gmail.com" required>
        </div>
      </div>

      <div class="form-group">
        <label for="appSocial">Link Facebook / TikTok / Zalo / SĐT *</label>
        <input type="text" id="appSocial" placeholder="Để Hương tiện liên hệ lại" required>
      </div>

      <div class="form-group">
        <label for="appIntro">Giới thiệu bản thân &amp; lời nhắn gửi Hương *</label>
        <textarea id="appIntro" rows="4" placeholder="Chia sẻ một chút về tính cách, sở thích hoặc lý do bạn muốn làm quen với Hương..." required></textarea>
      </div>

      <div class="email-provider-box">
        <label style="display:block;font-size:.85rem;font-weight:750;color:#81365f;">Chọn cách gửi Email từ tài khoản của bạn:</label>
        <div class="provider-options">
          <label class="provider-item"><input type="radio" name="mailProvider" value="gmail" checked> Gmail (Trình duyệt web)</label>
          <label class="provider-item"><input type="radio" name="mailProvider" value="outlook"> Outlook / Hotmail (Web)</label>
          <label class="provider-item"><input type="radio" name="mailProvider" value="yahoo"> Yahoo Mail (Web)</label>
          <label class="provider-item"><input type="radio" name="mailProvider" value="default"> Ứng dụng Mail trên máy</label>
        </div>
      </div>

      <div class="form-actions">
        <button type="button" class="btn-cancel" id="closeApplyBtn">Đóng</button>
        <button type="button" class="btn-copy" id="copyProfileBtn">📋 Sao chép nội dung</button>
        <button type="submit" class="cta">Mở Email &amp; Gửi ngay 💘</button>
      </div>

      <div class="copy-status" id="copyStatus"></div>
    </form>

    <p class="note">Bạn có thể gửi tín hiệu nhanh qua Zalo (032 8375293), TikTok, Facebook hoặc gửi Email trực tiếp.</p>
  </div>
</section>

<section id="lien-he">
  <div class="section-head"><span class="num">08</span><div><h2>📱 Thông tin liên hệ</h2><p class="sub">Chọn nền tảng bạn muốn nhắn tin</p></div></div>
  <div class="contacts">
    <a class="contact" href="tel:0328375293"><span class="ci">📞</span><span><small>Điện thoại</small><strong>032 8375293</strong></span></a>
    <a class="contact" href="https://zalo.me/0328375293" target="_blank" rel="noopener noreferrer"><span class="ci">💬</span><span><small>Zalo</small><strong>032 8375293</strong></span></a>
    <a class="contact" href="https://www.tiktok.com/@dmaihuog?_r=1&_t=ZS-9BuSCaT9FFR" target="_blank" rel="noopener noreferrer"><span class="ci">🎵</span><span><small>TikTok</small><strong>@dmaihuog</strong></span></a>
    <a class="contact" href="https://www.facebook.com/maihuongg.do.2024?mibextid=wwXIfr&mibextid=wwXIfr" target="_blank" rel="noopener noreferrer"><span class="ci">📘</span><span><small>Facebook</small><strong>Đỗ Mai Hương (Trang)</strong></span></a>
    <a class="contact" href="https://www.instagram.com/d_huong29/" target="_blank" rel="noopener noreferrer"><span class="ci">📸</span><span><small>Instagram</small><strong>@d_huong29</strong></span></a>
    <a class="contact" href="https://www.threads.net/@d_huong209" target="_blank" rel="noopener noreferrer"><span class="ci">🧵</span><span><small>Threads</small><strong>@d_huong209</strong></span></a>
    <div class="contact"><span class="ci">💛</span><span><small>Locket</small><strong>maihuongdo</strong></span></div>
  </div>
</section>
</main>

<footer>
  <div class="heart">💗</div>
  <strong>Cảm ơn vì đã ghé qua!</strong>
  <p>Biết đâu người đang đọc chính là người Hương (Trang) đang tìm kiếm.</p>
  <p>Made with love ♡ Đỗ Mai Hương (Trang)</p>
  <small>© 2026 – Tuyển người yêu không thời hạn</small>
</footer>

<script>
  const RECEIVER_EMAIL = "mhuong291009@gmail.com";

  // 4 link Google Drive đã chuyển sang dạng nhúng xem trước (/preview) để xem ngay trên trang
  const DRIVE_CLIPS = [
    {
      title: "Clip 1",
      previewUrl: "https://drive.google.com/file/d/1hm_gS4BcblrngUJ3nCPA4g_d2QE1q8G4/preview"
    },
    {
      title: "Clip 2",
      previewUrl: "https://drive.google.com/file/d/1jm6-Na9wS96RbwgejCIxjVyeE25tEsGQ/preview"
    },
    {
      title: "Clip 3",
      previewUrl: "https://drive.google.com/file/d/1SnvJsHFje7B1lL3FuX2t03_k8qW-st4D/preview"
    },
    {
      title: "Clip 4",
      previewUrl: "https://drive.google.com/file/d/1U2_6h_Iv-KG6CpPCrqesv6GAfNliTsb_/preview"
    }
  ];

  const openTiktokMediaBtn = document.getElementById("openTiktokMediaBtn");
  const closeTiktokMediaBtn = document.getElementById("closeTiktokMediaBtn");
  const tiktokViewer = document.getElementById("tiktokViewer");
  const clipPicker = document.getElementById("clipPicker");
  const mediaStage = document.getElementById("mediaStage");
  const mediaCaption = document.getElementById("mediaCaption");

  let activeClipIndex = 0;

  function renderDriveClip(index) {
    activeClipIndex = index;
    clipPicker.innerHTML = "";

    DRIVE_CLIPS.forEach((clip, idx) => {
      const btn = document.createElement("button");
      btn.type = "button";
      btn.className = "clip-btn" + (idx === activeClipIndex ? " active" : "");
      btn.textContent = `🎥 ${clip.title}`;
      btn.addEventListener("click", () => renderDriveClip(idx));
      clipPicker.appendChild(btn);
    });

    const current = DRIVE_CLIPS[activeClipIndex];
    mediaStage.innerHTML = `<iframe src="${current.previewUrl}" allow="autoplay; encrypted-media" allowfullscreen title="Hương nhép nhạc TikTok - ${current.title}"></iframe>`;
    mediaCaption.textContent = `Đang xem ${current.title} ngay trong trang (nếu khung báo quyền truy cập, hãy mở chia sẻ công khai file trên Google Drive).`;
  }

  openTiktokMediaBtn.addEventListener("click", () => {
    tiktokViewer.classList.add("open");
    renderDriveClip(activeClipIndex);
  });

  closeTiktokMediaBtn.addEventListener("click", () => {
    tiktokViewer.classList.remove("open");
    mediaStage.innerHTML = "";
  });

  const toggleBtn = document.getElementById("toggleApplyBtn");
  const closeBtn = document.getElementById("closeApplyBtn");
  const applyForm = document.getElementById("applyForm");
  const senderEmailInput = document.getElementById("appSenderEmail");
  const copyProfileBtn = document.getElementById("copyProfileBtn");
  const copyStatus = document.getElementById("copyStatus");

  toggleBtn.addEventListener("click", () => {
    applyForm.classList.toggle("open");
    if (applyForm.classList.contains("open")) {
      document.getElementById("appName").focus();
    }
  });

  closeBtn.addEventListener("click", () => {
    applyForm.classList.remove("open");
  });

  senderEmailInput.addEventListener("input", () => {
    const val = senderEmailInput.value.trim().toLowerCase();
    if (val.endsWith("@gmail.com")) {
      document.querySelector('input[name="mailProvider"][value="gmail"]').checked = true;
    } else if (val.endsWith("@outlook.com") || val.endsWith("@hotmail.com") || val.endsWith("@live.com")) {
      document.querySelector('input[name="mailProvider"][value="outlook"]').checked = true;
    } else if (val.endsWith("@yahoo.com") || val.endsWith("@yahoo.com.vn")) {
      document.querySelector('input[name="mailProvider"][value="yahoo"]').checked = true;
    }
  });

  function buildMailContent() {
    const name = document.getElementById("appName").value.trim();
    const birth = document.getElementById("appBirth").value.trim();
    const height = document.getElementById("appHeight").value.trim() || "Chưa cập nhật";
    const senderEmail = senderEmailInput.value.trim();
    const social = document.getElementById("appSocial").value.trim();
    const intro = document.getElementById("appIntro").value.trim();

    const subjectText = `[Gửi Tín Hiệu Làm Quen] Hồ sơ của ${name}`;
    const bodyText =
      `Chào Đỗ Mai Hương (Trang) 💗,\n\n` +
      `Mình đã đọc thông báo tuyển người yêu của Hương và muốn gửi tín hiệu làm quen:\n\n` +
      `• Họ và tên: ${name}\n` +
      `• Năm sinh: ${birth}\n` +
      `• Chiều cao: ${height}\n` +
      `• Email người gửi: ${senderEmail}\n` +
      `• Liên hệ (FB/TikTok/Zalo/SĐT): ${social}\n\n` +
      `💌 Lời nhắn gửi Hương:\n${intro}\n\n` +
      `Mong sớm nhận được hồi âm từ Hương!`;

    return { name, senderEmail, subjectText, bodyText };
  }

  copyProfileBtn.addEventListener("click", async () => {
    if (!applyForm.reportValidity()) return;
    const { name, subjectText, bodyText } = buildMailContent();

    if (name.toLowerCase().startsWith("trương ")) {
      alert("⚠️ Tiếc quá! Hương có lưu ý đặc biệt là không tuyển người mang họ Trương rồi.");
      return;
    }

    const fullCopy = `Gửi tới: ${RECEIVER_EMAIL}\nTiêu đề: ${subjectText}\n\n${bodyText}`;
    try {
      await navigator.clipboard.writeText(fullCopy);
      copyStatus.style.display = "block";
      copyStatus.textContent = `✅ Đã sao chép tín hiệu và email nhận (${RECEIVER_EMAIL})! Bạn chỉ cần mở hộp thư của mình và dán vào để gửi.`;
    } catch {
      copyStatus.style.display = "block";
      copyStatus.textContent = `📩 Email nhận: ${RECEIVER_EMAIL} — Hãy bôi đen nội dung trong form để sao chép nhé!`;
    }
  });

  applyForm.addEventListener("submit", (e) => {
    e.preventDefault();

    const { name, senderEmail, subjectText, bodyText } = buildMailContent();

    if (name.toLowerCase().startsWith("trương ")) {
      alert("⚠️ Tiếc quá! Hương có lưu ý đặc biệt là không tuyển người mang họ Trương rồi.");
      return;
    }

    const provider = document.querySelector('input[name="mailProvider"]:checked').value;
    const subject = encodeURIComponent(subjectText);
    const body = encodeURIComponent(bodyText);

    if (provider === "gmail") {
      const gmailUrl = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(RECEIVER_EMAIL)}&su=${subject}&body=${body}&authuser=${encodeURIComponent(senderEmail)}`;
      window.open(gmailUrl, "_blank", "noopener,noreferrer");
    } else if (provider === "outlook") {
      const outlookUrl = `https://outlook.live.com/mail/0/deeplink/compose?to=${encodeURIComponent(RECEIVER_EMAIL)}&subject=${subject}&body=${body}`;
      window.open(outlookUrl, "_blank", "noopener,noreferrer");
    } else if (provider === "yahoo") {
      const yahooUrl = `https://compose.mail.yahoo.com/?to=${encodeURIComponent(RECEIVER_EMAIL)}&subject=${subject}&body=${body}`;
      window.open(yahooUrl, "_blank", "noopener,noreferrer");
    } else {
      window.location.href = `mailto:${RECEIVER_EMAIL}?subject=${subject}&body=${body}`;
    }
  });
</script>
</body>
</html>
