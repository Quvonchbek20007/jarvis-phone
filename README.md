
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Jarvis</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080d18;color:white;
 font-family:Arial,sans-serif;min-height:100vh;
 display:flex;justify-content:center;align-items:center;
 padding:20px;
}
.app{text-align:center;width:100%;max-width:430px}
h1{letter-spacing:5px;color:#5ddcff}
#orb{
 width:155px;height:155px;margin:35px auto;
 border-radius:50%;
 background:radial-gradient(circle,#5ddcff,#123a65 55%,#080d18 75%);
 box-shadow:0 0 35px #168cff;
}
#orb.active{animation:pulse 1s infinite}
@keyframes pulse{
 50%{transform:scale(1.1);box-shadow:0 0 65px #00cfff}
}
#status{color:#8bc9e8;min-height:25px}
#answer{
 background:#111d2e;border:1px solid #254968;
 border-radius:15px;padding:18px;margin:20px 0;
 min-height:75px;line-height:1.5
}
input{
 width:100%;padding:15px;border-radius:12px;
 border:1px solid #36516b;background:#101b2b;
 color:white;font-size:16px;margin-bottom:10px
}
button{
 padding:14px 18px;border:0;border-radius:12px;
 background:#087db8;color:white;font-size:16px;
 margin:5px;cursor:pointer
}
.small{color:#8293a8;font-size:12px;margin-top:25px}
</style>
</head>
<body>
<div class="app">
<h1>J.A.R.V.I.S</h1>
<p>PERSONAL AI ASSISTANT</p>
<div id="orb"></div>
<div id="status">Tayyor. Men sizni eshitishga tayyorman.</div>
<div id="answer">Assalomu alaykum! Men Jarvisman. Menga gapiring.</div>
<input id="message" placeholder="Bu yerga yozing...">
<div>
<button onclick="listen()">🎤 Gapirish</button>
<button onclick="send()">Yuborish</button>
</div>
<button onclick="speak('Men tayyorman! Buyruq bering.')">🔊 Ovoz sinovi</button>
<div class="small">JARVIS • FIRST TEST VERSION</div>
</div>

<script>
const answer=document.getElementById("answer");
const statusText=document.getElementById("status");
const orb=document.getElementById("orb");
const input=document.getElementById("message");

function speak(text){
 answer.innerText=text;
 statusText.innerText="Javob beryapman...";
 if("speechSynthesis" in window){
  speechSynthesis.cancel();
  let u=new SpeechSynthesisUtterance(text);
  u.lang="uz-UZ";
  u.rate=0.95;
  u.onend=()=>statusText.innerText="Tayyor.";
  speechSynthesis.speak(u);
 }else statusText.innerText="Ovoz imkoniyati mavjud emas.";
}

function respond(q){
 q=q.toLowerCase();
 let r="";
 if(q.includes("salom")||q.includes("assalom"))
  r="Va alaykum assalom! Sizni eshitib turibman.";
 else if(q.includes("isming"))
  r="Mening ismim Jarvis. Sizning shaxsiy yordamchingizman.";
 else if(q.includes("vaqt")||q.includes("soat"))
  r="Hozirgi vaqt: "+new Date().toLocaleTimeString("uz-UZ");
 else if(q.includes("sana")||q.includes("bugun"))
  r="Bugungi sana: "+new Date().toLocaleDateString("uz-UZ");
 else if(q.includes("qalaysan"))
  r="Rahmat, yaxshi! Sizga yordam berishga tayyorman.";
 else if(q.includes("rahmat"))
  r="Marhamat! Yana qanday yordam kerak?";
 else if(q.includes("xayr"))
  r="Xayr! Yana gaplashamiz.";
 else
  r="Sizning gapingizni eshitdim: "+q+
  ". Hozircha men sinov versiyasiman. Menga keyin haqiqiy AI aqlini ulaymiz.";
 speak(r);
}

function send(){
 let q=input.value.trim();
 if(!q)return;
 input.value="";
 respond(q);
}

input.addEventListener("keydown",e=>{
 if(e.key==="Enter")send();
});

function listen(){
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SR){
  speak("Telefon brauzeringiz ovoz orqali eshitishni qo‘llamayapti. Chrome orqali oching.");
  return;
 }
 const rec=new SR();
 rec.lang="uz-UZ";
 rec.interimResults=false;
 rec.onstart=()=>{
  statusText.innerText="Sizni eshityapman...";
  orb.classList.add("active");
 };
 rec.onresult=e=>{
  input.value=e.results[0][0].transcript;
  send();
 };
 rec.onerror=e=>{
  statusText.innerText="Mikrofon xatosi: "+e.error;
 };
 rec.onend=()=>{
  orb.classList.remove("active");
  if(statusText.innerText==="Sizni eshityapman...")
   statusText.innerText="Tayyor.";
 };
 rec.start();
}
</script>
</body>
</html>
