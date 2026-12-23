[index.html](https://github.com/user-attachments/files/36769362/index.html)
<!doctype html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>Ладошки с камерой</title>
<style>
body{margin:0;background:#0c2129;color:#e3f1f2;font:17px/1.4 system-ui,sans-serif;text-align:center;padding:env(safe-area-inset-top) 12px env(safe-area-inset-bottom)}
#box{position:relative;max-width:480px;margin:8px auto}
video,canvas{width:100%;display:block;transform:scaleX(-1);border-radius:14px}
canvas{position:absolute;top:0;left:0}
#count{font-size:64px;font-weight:700;margin:0}#say{font-size:26px;font-weight:600;min-height:72px}
button,select{font:inherit;padding:14px 20px;border-radius:12px;border:0;margin:4px}
button{background:#6cc9cf;color:#06222a;font-weight:700}small{color:#9bbac0;display:block;margin:8px 0}
</style></head><body>
<div id="box"><video id="v" playsinline muted></video><canvas id="c"></canvas></div>
<p id="count">0</p><div id="say">Поставьте телефон на уровне груди и отойдите на 1,5–2 м</div>
<select id="n"><option value="3">3 серии (проба)</option><option value="12">12 серий</option></select>
<button id="go">Начать</button>
<small id="hint"></small>
<small>Встаньте лицом к камере, локти вниз, ладони раскрыты. При головокружении или боли остановитесь. Видео не покидает телефон.</small>
<script type="module">
window.dbg=(...a)=>console.log(...a);
const $=i=>document.getElementById(i),v=$("v"),c=$("c"),g=c.getContext("2d");
const CDN="https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";
const M="https://storage.googleapis.com/mediapipe-models/";
let pose,hands,on=false,s,lastSaid={},frameTime=-1;

function speak(t,now){ $("say").textContent=t; speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(t);u.lang="ru-RU";u.rate=1.15;speechSynthesis.speak(u); }
function warn(key,text){const t=performance.now();
  if(t-(lastSaid[key]||-1e9)<6000||t-(lastSaid.any||-1e9)<2500)return;
  lastSaid[key]=lastSaid.any=t;s.errors[key]=(s.errors[key]||0)+1;speak(text)}

async function load(){
  if(pose)return;
  const {FilesetResolver,PoseLandmarker,HandLandmarker}=await import(CDN+"/vision_bundle.mjs");
  const f=await FilesetResolver.forVisionTasks(CDN+"/wasm");
  hands=await HandLandmarker.createFromOptions(f,{baseOptions:{modelAssetPath:M+"hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task"},runningMode:"VIDEO",numHands:2});
  pose=await PoseLandmarker.createFromOptions(f,{baseOptions:{modelAssetPath:M+"pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task"},runningMode:"VIDEO"});
}

$("go").onclick=async()=>{
  if(on)return finish("Занятие остановлено.");
  speechSynthesis.speak(new SpeechSynthesisUtterance(" "));
  $("say").textContent="Загружаю, подождите…";
  try{
    if(!v.srcObject){v.srcObject=await navigator.mediaDevices.getUserMedia({video:{facingMode:"user",width:640,height:480},audio:false});await v.play()}
    await load();
  }catch(e){$("say").textContent="Не получилось включить камеру или загрузить модель: "+e.message;return}
  c.width=v.videoWidth;c.height=v.videoHeight;
  try{await navigator.wakeLock.request("screen")}catch(e){}
  s={series:0,count:0,fist:false,base:[],errors:{},last:0,restUntil:0,total:+$("n").value};
  lastSaid={};on=true;$("go").textContent="Остановить";$("count").textContent="0";
  speak("Стойте прямо, опустите плечи, раскройте ладони");
  s.calib=performance.now()+4000;requestAnimationFrame(loop);
};

function finish(text){on=false;$("go").textContent="Начать";
  const names={sh:"плечи",el:"локти",slow:"темп"};
  const e=Object.entries(s.errors).map(([k,n])=>names[k]+" — "+n).join(", ");
  speak(text+" Вдохов: "+(s.series*8+s.count)+". "+(e?"Замечания: "+e:"Замечаний нет."))}

const d=(a,b)=>Math.hypot((a.x-b.x)*c.width,(a.y-b.y)*c.height);
const dot=p=>{g.beginPath();g.arc(p.x*c.width,p.y*c.height,6,0,7);g.fill()};

function loop(){
  if(!on)return;
  requestAnimationFrame(loop);
  if(v.currentTime===frameTime)return;frameTime=v.currentTime;
  const t=performance.now();
  const P=pose.detectForVideo(v,t).landmarks[0],H=hands.detectForVideo(v,t).landmarks;
  g.clearRect(0,0,c.width,c.height);g.fillStyle="#6cc9cf";
  if(!P||P[11].visibility<.5||P[12].visibility<.5){$("hint").textContent="Не вижу плечи. Отойдите или поправьте телефон.";return}
  [7,8,11,12,13,14].forEach(i=>dot(P[i]));H.forEach(h=>h.forEach(dot));
  const w=d(P[11],P[12]);
  const neck=((P[11].y+P[12].y)-(P[7].y+P[8].y))/2*c.height/w;

  const states=H.map(h=>{const k=[8,12,16,20].filter(i=>d(h[i],h[0])<d(h[i-2],h[0])).length;return k>=3?1:k<=1?0:-1});
  const closed=states.length&&states.every(x=>x===1),open=states.length&&states.every(x=>x===0);
  $("hint").textContent="Кистей видно: "+H.length+(closed?", кулаки":open?", ладони":"");

  if(t<s.calib){s.base.push(neck);return}
  if(!s.neck){
    if(!s.base.length)return;
    s.neck=s.base.sort((a,b)=>a-b)[s.base.length>>1];speak("Начали. Вдох!");s.last=t;return}
  if(neck<s.neck*.82)warn("sh","Опустите плечи");
  if([[11,13],[12,14]].some(([a,b])=>P[b].visibility>.5&&Math.abs(P[b].x-P[a].x)*c.width>w*.6))warn("el","Локти ближе к телу, вниз");

  if(open)s.fist=false;
  if(t<s.restUntil){s.last=s.restUntil;return}
  if(s.resting){s.resting=false;s.count=0;$("count").textContent="0";speak("Следующая серия")}
  if(closed&&!s.fist&&!s.resting){
    s.fist=true;s.count++;s.last=t;$("count").textContent=s.count;
    if(s.count===8){s.series++;s.count=0;
      if(s.series>=s.total)return finish("Занятие выполнено.");
      s.resting=true;s.restUntil=t+4000;speak("Отдых. Серия "+s.series+" из "+s.total)}
  }else if(t-s.last>2500){warn("slow",H.length?"Резкий вдох и сжимайте кулаки":"Покажите ладони камере")}
}
</script></body></html>
