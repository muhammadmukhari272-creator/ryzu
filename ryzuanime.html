<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<style>
*{margin:0;padding:0;box-sizing:border-box}
html,body{width:100%;height:100%;overflow:hidden;font-family:sans-serif}
body{background:linear-gradient(160deg,#111214,#3a3d44 55%,#8b9099);display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff;text-align:center}
#char svg,#char img{height:56vh;max-width:90vw;object-fit:contain}
#char{filter:drop-shadow(0 0 14px #ffffff55);animation:lompat 3s ease-in-out infinite}
@keyframes lompat{50%{transform:translateY(-6px)}}
.mata{animation:kedip 2.4s infinite;transform-origin:121px 99px}
@keyframes kedip{0%,92%,100%{transform:scaleY(1)}96%{transform:scaleY(.1)}}
h1{font-size:min(6vw,7vh);letter-spacing:2px;text-shadow:0 3px 0 #4b4f57,0 0 18px #cfd4dc}
p{font-size:14px;margin:6px 0 10px;min-height:18px}
.bar{width:min(70vw,380px);height:16px;border:2px solid #fff;border-radius:20px;overflow:hidden;background:#0003}
#isi{height:100%;width:0;background:repeating-linear-gradient(45deg,#9aa0aa 0 10px,#e3e6eb 10px 20px)}
b{margin-top:6px;font-size:15px}
.s{position:fixed;top:-30px;color:#d5d9e0;animation:jatuh linear infinite;pointer-events:none}
@keyframes jatuh{to{transform:translateY(115vh) rotate(360deg)}}
</style><style>
#kartu{position:relative;overflow:hidden;isolation:isolate;width:min(88vw,460px);max-height:96vh;padding:12px 16px;border:2px solid #cfd4dc;border-radius:22px;background:#0f1012a6;box-shadow:0 0 28px #ffffff44;display:flex;flex-direction:column;align-items:center}
#vk{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;z-index:-1;filter:brightness(.55)}
#kartu #char img{height:38vh!important}
#kartu .bar{width:90%}
#suara{position:fixed;top:12px;right:12px;z-index:10;width:46px;height:46px;border-radius:50%;border:2px solid #cfd4dc;background:#000a;color:#fff;font-size:21px}
</style>
<style>
#jam{position:fixed;top:10px;left:10px;z-index:10;padding:6px 12px;border:2px solid #cfd4dc;border-radius:14px;background:#000a;box-shadow:0 0 14px #ffffff44;text-align:center;line-height:1.25}
#jam #pukul{display:block;margin:0;font:700 20px monospace;color:#fff}
#jam #tgl{display:block;font-size:11px;color:#cfd4dc}
@media(max-width:600px){body{padding-top:70px}}
</style>
</head><body>
<video id="bg" src="bgload.mp4" loop playsinline preload="auto"></video><div id="gelap"></div>
<style>#bg{position:fixed;inset:0;width:100%;height:100%;object-fit:cover;z-index:-2;filter:grayscale(1) brightness(.65)}#gelap{position:fixed;inset:0;z-index:-1;background:linear-gradient(#0002,#000c)}#char img{height:48vh!important;border-radius:50%}h1,p,b{text-shadow:0 2px 6px #000}</style>
<style>
#intro{position:fixed;inset:0;z-index:9;background:#0b0c0e;display:flex;align-items:center;justify-content:center;animation:hilang 1s 3s forwards}
#intro div{width:42vmin;height:42vmin;border-radius:50%;border:3px solid #cfd4dc;box-shadow:0 0 35px #ffffff66,inset 0 0 25px #ffffff44;display:flex;align-items:center;justify-content:center;font:italic 900 26vmin serif;color:#e9ecf1;text-shadow:0 0 20px #fff,0 5px 0 #5b606a;animation:muncul 2s ease-out both}
@keyframes muncul{from{opacity:0;transform:scale(.4) rotate(-20deg)}to{opacity:1;transform:none}}
@keyframes hilang{to{opacity:0;visibility:hidden}}
</style><div id="intro"><div>R</div></div>

<div id="kartu"><video id="vk" src="kartu.mp4" autoplay muted loop playsinline></video>
<div id="char"><img src="karakter.png"></div>
<h1>WELCOME TO RYZU</h1>
<p id="teks">Selamat datang...</p>
<div class="bar"><div id="isi"></div></div>
<b id="persen">0%</b>
</div>
<div id="jam"><span id="pukul"></span><span id="tgl"></span></div>
<button id="suara">🔊</button>
<script>
var lg=new Image();lg.onload=function(){var d=document.querySelector("#intro div");d.textContent="";lg.style.cssText="width:100%;height:100%;border-radius:50%;object-fit:cover";d.appendChild(lg)};lg.src="logo.png";
function waktu(){var d=new Date(),z=function(n){return(n<10?"0":"")+n};
document.getElementById("pukul").textContent=z(d.getHours())+":"+z(d.getMinutes())+":"+z(d.getSeconds());
document.getElementById("tgl").textContent=["Minggu","Senin","Selasa","Rabu","Kamis","Jumat","Sabtu"][d.getDay()]+", "+d.getDate()+" "+["Jan","Feb","Mar","Apr","Mei","Jun","Jul","Agu","Sep","Okt","Nov","Des"][d.getMonth()]+" "+d.getFullYear()}
waktu();setInterval(waktu,1000);
var vk=document.getElementById("vk");vk.onerror=function(){vk.style.display="none"};
var tb=document.getElementById("suara"),bg=document.getElementById("bg");
function ikon(){tb.textContent=bg.muted?"🔇":"🔊"}
tb.onclick=function(){bg.muted=!bg.muted;ikon();if(!bg.paused)return;bg.play()};
bg.addEventListener("volumechange",ikon);
setTimeout(function(){var v=document.getElementById("bg");v.play().catch(function(){v.muted=true;v.play()})},3000);
for(var i=0;i<18;i++){var s=document.createElement('span');s.className='s';s.textContent=i%3?'•':'✦';s.style.left=Math.random()*100+'%';s.style.fontSize=12+Math.random()*16+'px';s.style.animationDuration=3+Math.random()*4+'s';s.style.animationDelay=-Math.random()*6+'s';document.body.appendChild(s)}
var kata=['Selamat datang...','Menyiapkan mouse kamu...','Sedikit lagi...','Siap bertarung!'],mulai=Date.now()+3500;
var t=setInterval(function(){var n=Math.min(100,Math.max(0,Math.floor((Date.now()-mulai)/90)));
document.getElementById('isi').style.width=n+'%';document.getElementById('persen').textContent=n+'%';
document.getElementById('teks').textContent=kata[Math.min(3,Math.floor(n/30))];if(n>=100)clearInterval(t)},50);
</script>
</body></html>
