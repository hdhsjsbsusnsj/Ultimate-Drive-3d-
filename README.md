<!DOCTYPE html>
<html><head><meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>NIGHT DRIVE 3D</title>
<style>
body{margin:0;overflow:hidden;background:#0a0a18;font-family:Arial;color:#fff;user-select:none;-webkit-user-select:none;touch-action:none}
.pill{position:fixed;background:rgba(10,15,30,.75);border:1px solid #456;border-radius:14px;padding:6px 12px;font-weight:bold;z-index:3}
#time{top:12px;left:12px}#mission{top:12px;left:50%;transform:translateX(-50%);white-space:nowrap}
#coins{top:12px;right:12px}
#speedo{top:58px;left:50%;transform:translateX(-50%);text-align:center;font-size:30px;padding:8px 26px}
#speedo small{display:block;font-size:14px;color:#ccc}
#bar{height:6px;background:#333;border-radius:3px;margin-top:4px}
#fill{height:6px;background:orange;border-radius:3px;width:0}
.icon{position:fixed;left:12px;width:52px;height:52px;border-radius:50%;border:1px solid #456;background:rgba(10,15,30,.75);font-size:24px;z-index:3}
#horn{top:120px}#light{top:182px}#snd{top:244px;background:#1a7a3a}
#wheel{position:fixed;left:14px;bottom:26px;width:150px;height:150px;border-radius:50%;border:7px solid #222;outline:3px solid #c00;background:rgba(0,0,0,.25);z-index:3}
#wheel:before{content:'';position:absolute;left:8px;right:8px;top:68px;height:14px;background:#222;border-radius:7px}
#wheel:after{content:'';position:absolute;left:68px;top:68px;width:14px;height:72px;background:#222;border-radius:7px}
#mark{position:absolute;left:66px;top:-14px;width:16px;height:26px;background:#e00;border-radius:4px;z-index:2}
.pedal{position:fixed;bottom:26px;width:72px;border-radius:12px;border:2px solid #888;
background:repeating-linear-gradient(#9aa,#9aa 10px,#667 10px,#667 20px);
color:#111;font-weight:bold;z-index:3}
#gas{right:14px;height:185px}#brake{right:98px;height:150px}
#nitro{position:fixed;right:112px;bottom:196px;width:62px;height:62px;border-radius:50%;border:3px solid orange;background:#532;font-size:30px;z-index:3}
#gear{position:fixed;right:112px;bottom:120px;width:62px;height:62px;border-radius:50%;border:3px solid #48f;background:#123;color:#fff;font-size:24px;font-weight:bold;z-index:3}
#menu{position:fixed;inset:0;background:rgba(5,8,20,.55);z-index:5;display:flex;align-items:center;justify-content:center}
#card{background:rgba(8,14,30,.92);border:1px solid #456;border-radius:22px;padding:22px;width:86%;max-width:420px;text-align:center}
h1{color:#fc0;margin:4px 0;font-size:34px}
.big{border:0;border-radius:14px;padding:15px 26px;font-size:20px;font-weight:bold;color:#fff;margin:6px}
#drive{background:#e33}#garage{background:#246}
#scores{text-align:left;line-height:2}
.col{width:46px;height:46px;border-radius:10px;border:3px solid #fff;margin:5px}
</style></head><body>
<canvas id="c"></canvas>
<div class="pill" id="time">⏱ 00:00</div>
<div class="pill" id="mission">🎯 Do 2 ramp jumps <span id="mj">0</span>/2</div>
<div class="pill" id="coins">★ <span id="star">0</span> · 🪙 <span id="coin">0</span></div>
<div class="pill" id="speedo"><span id="sp">0</span> km/h<small id="gr">D1</small><div id="bar"><div id="fill"></div></div></div>
<button class="icon" id="horn">📯</button>
<button class="icon" id="light">💡</button>
<button class="icon" id="snd">🔊</button>
<div id="wheel"><div id="mark"></div></div>
<button id="nitro">🔥</button><button id="gear">D</button>
<button class="pedal" id="brake">BRAKE</button>
<button class="pedal" id="gas">GAS</button>
<div id="menu"><div id="card">
<h1>🏎 NIGHT DRIVE 3D</h1>
<div style="font-size:20px">🪙 <span id="mcoin">0</span> coins</div>
<button class="big" id="drive">▶ DRIVE</button>
<button class="big" id="garage">🔧 GARAGE</button>
<div id="gar" style="display:none"><p>Gaadi ka rang chuno:</p></div>
<h2>🏆 Scoreboard</h2><div id="scores"></div>
<p>Overtake cars for 100 points each. Any crash ends the run.</p>
<p>Steering ghumao, GAS dabao. Ramp par uchhlo, ? dabba lo!</p>
</div></div>
<script>
let cv=document.getElementById('c'),x=cv.getContext('2d');
function rs(){cv.width=innerWidth;cv.height=innerHeight}rs();addEventListener('resize',rs);
let play=false,speed=0,car=0,off=0,steer=0,pts=0,over=0,secs=0,t0=0;
let coins=+localStorage.getItem('nd_coins')||0;
let carCol=localStorage.getItem('nd_col')||'#d00';
let scores=JSON.parse(localStorage.getItem('nd_scores')||'[]');
let k={},jump=0,jumps=0,ac,osc,gain,muted=false,headlight=true;
let traffic=[],items=[];
function spawn(){
 traffic=[];items=[];
 for(let i=0;i<6;i++)traffic.push({z:.25+i*.14,lane:[-.55,0,.55][i%3],col:['#06c','#fc0','#0a0','#ddd','#f60','#c0c'][i],passed:false});
 items.push({z:.6,lane:0,type:'ramp'},{z:.95,lane:-.55,type:'box'},{z:.4,lane:.55,type:'box'});
}
spawn();
function showScores(){
 document.getElementById('mcoin').textContent=coins;
 document.getElementById('coin').textContent=coins;
 document.getElementById('scores').innerHTML=scores.length?
  scores.map((s,i)=>(i+1)+'. '+s.pts+' pts · '+s.cars+' cars · '+s.secs+'s').join('<hr>'):
  'Abhi koi score nahi, pehle tum khelo!';
}
showScores();
let gar=document.getElementById('gar');
['#d00','#06c','#fc0','#0a0','#c0c','#fff','#f60','#111'].forEach(c=>{
 let b=document.createElement('button');b.className='col';b.style.background=c;
 b.onclick=()=>{carCol=c;localStorage.setItem('nd_col',c)};gar.appendChild(b);
});
document.getElementById('garage').onclick=()=>gar.style.display=gar.style.display=='none'?'block':'none';
function sound(){
 if(ac){ac.resume();return}
 ac=new (window.AudioContext||window.webkitAudioContext)();
 osc=ac.createOscillator();gain=ac.createGain();
 osc.type='sawtooth';gain.gain.value=0;
 let f=ac.createBiquadFilter();f.type='lowpass';f.frequency.value=450;
 osc.connect(f);f.connect(gain);gain.connect(ac.destination);osc.start();
}
function beep(fr,dur,vol){
 if(!ac||muted)return;let o=ac.createOscillator(),g=ac.createGain();
 o.frequency.value=fr;g.gain.setValueAtTime(vol,ac.currentTime);
 g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+dur);
 o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+dur);
}
document.getElementById('drive').onclick=()=>{
 sound();play=true;speed=0;car=0;pts=0;over=0;jumps=0;secs=0;t0=Date.now();spawn();
 document.getElementById('menu').style.display='none';
};
document.getElementById('horn').onclick=()=>{sound();beep(370,.4,.15);setTimeout(()=>beep(370,.4,.15),150)};
document.getElementById('light').onclick=()=>headlight=!headlight;
document.getElementById('snd').onclick=e=>{muted=!muted;e.target.textContent=muted?'🔇':'🔊'};
['gas','brake','nitro'].forEach(id=>{
 let b=document.getElementById(id);
 b.addEventListener('touchstart',e=>{e.preventDefault();k[id]=1;sound()},{passive:false});
 b.addEventListener('touchend',e=>{e.preventDefault();k[id]=0},{passive:false});
 b.addEventListener('mousedown',()=>{k[id]=1;sound()});b.addEventListener('mouseup',()=>k[id]=0);
});
let wh=document.getElementById('wheel'),drag=false;
function steerTo(e){
 let r=wh.getBoundingClientRect(),cx=r.left+75,cy=r.top+75;
 let t=e.touches?e.touches[0]:e;
 let a=Math.atan2(t.clientY-cy,t.clientX-cx)+Math.PI/2;
 if(a>Math.PI)a-=2*Math.PI;
 steer=Math.max(-1,Math.min(1,a/1.4));
 wh.style.transform='rotate('+(steer*80)+'deg)';
}
wh.addEventListener('touchstart',e=>{e.preventDefault();drag=true;steerTo(e)},{passive:false});
addEventListener('touchmove',e=>{if(drag)steerTo(e)},{passive:true});
addEventListener('touchend',()=>{drag=false;steer=0;wh.style.transform='rotate(0deg)'});
wh.addEventListener('mousedown',e=>{drag=true;steerTo(e)});
addEventListener('mousemove',e=>{if(drag)steerTo(e)});
addEventListener('mouseup',()=>{drag=false;steer=0;wh.style.transform='rotate(0deg)'});
function endRun(){
 play=false;beep(90,.6,.25);
 scores.push({pts:pts,cars:over,secs:secs});
 scores.sort((a,b)=>b.pts-a.pts);scores=scores.slice(0,3);
 localStorage.setItem('nd_scores',JSON.stringify(scores));
 localStorage.setItem('nd_coins',coins);
 showScores();document.getElementById('menu').style.display='flex';
}
function drawCar(cx,cy,s,col,mine){
 x.fillStyle='rgba(255,60,60,.35)';
 x.beginPath();x.ellipse(cx,cy+46*s,52*s,12*s,0,0,7);x.fill();
 x.fillStyle='#0a0a0a';x.fillRect(cx-48*s,cy+20*s,18*s,32*s);x.fillRect(cx+30*s,cy+20*s,18*s,32*s);
 x.fillStyle=col;x.fillRect(cx-42*s,cy-4*s,84*s,46*s);
 x.fillStyle=col;x.fillRect(cx-30*s,cy-30*s,60*s,30*s);
 x.fillStyle='#18202e';x.fillRect(cx-24*s,cy-25*s,48*s,19*s);
 x.fillStyle='#f22';x.fillRect(cx-38*s,cy+26*s,76*s,9*s);
 x.fillStyle='#300';x.fillRect(cx-30*s,cy+28*s,60*s,5*s);
 if(mine&&k.nitro&&speed>10){
  x.fillStyle='#48f';x.beginPath();
  x.moveTo(cx-18*s,cy+52*s);x.lineTo(cx-8*s,cy+95*s);x.lineTo(cx+2*s,cy+52*s);x.fill();
  x.beginPath();x.moveTo(cx+4*s,cy+52*s);x.lineTo(cx+14*s,cy+95*s);x.lineTo(cx+24*s,cy+52*s);x.fill();
 }
}
function building(bx,by,bw,bh,seed){
 x.fillStyle='#14141f';x.fillRect(bx,by-bh,bw,bh);
 for(let r=0;r<bh/16;r++)for(let c=0;c<bw/13;c++){
  let on=((seed*31+r*7+c*13)%5)<3;
  x.fillStyle=on?((r+c)%4?'#fc6':'#9cf'):'#22222e';
  x.fillRect(bx+4+c*13,by-bh+6+r*16,7,9);
 }
}
function draw(){
 let w=cv.width,h=cv.height,hz=h*.42;
 if(play){
  let max=k.nitro?190:140;
  if(k.gas)speed=Math.min(max,speed+(k.nitro?1.4:.7));
  if(k.brake)speed=Math.max(0,speed-1.8);
  if(!k.gas)speed=Math.max(0,speed-.25);
  car+=steer*speed*.045;car=Math.max(-150,Math.min(150,car));
  off+=speed*.004;secs=Math.floor((Date.now()-t0)/1000);
  if(jump>0)jump=Math.max(0,jump-.018);
 }
 if(osc){osc.frequency.value=55+speed*1.5;gain.gain.value=(play&&!muted)?.04:0}
 document.getElementById('sp').textContent=Math.round(speed);
 document.getElementById('gr').textContent='D'+(1+Math.floor(speed/45));
 document.getElementById('fill').style.width=Math.min(100,speed/1.9)+'%';
 document.getElementById('star').textContent=pts;
 document.getElementById('mj').textContent=Math.min(2,jumps);
 document.getElementById('time').textContent='⏱ '+String(Math.floor(secs/60)).padStart(2,'0')+':'+String(secs%60).padStart(2,'0');
 let sky=x.createLinearGradient(0,0,0,hz);
 sky.addColorStop(0,'#23233e');sky.addColorStop(1,'#8a93b8');
 x.fillStyle=sky;x.fillRect(0,0,w,hz);
 x.fillStyle='#eef';x.beginPath();x.arc(w-50,90,20,0,7);x.fill();
 x.fillStyle='#15151f';x.fillRect(0,hz,w,h-hz);
 x.fillStyle='#1d5c2a';x.fillRect(0,hz,w,14);
 for(let i=20;i>0;i--){
  let p=i/20,p2=(i-1)/20;
  let y=hz+(h-hz)*p*p,y2=hz+(h-hz)*p2*p2;
  let rw=w*.44*p,rw2=w*.44*p2;
  let cx=w/2-car*p,cx2=w/2-car*p2;
  let seg=Math.floor(off*10)-i,stripe=((seg%2)+2)%2;
  x.fillStyle='#2b2b33';
  x.beginPath();x.moveTo(cx-rw,y);x.lineTo(cx+rw,y);x.lineTo(cx2+rw2,y2);x.lineTo(cx2-rw2,y2);x.fill();
  x.fillStyle='#fc0';
  x.fillRect(cx+rw*.72,y2,4*p+1,y-y2);x.fillRect(cx+rw*.72+9*p,y2,4*p+1,y-y2);
  if(stripe){x.fillStyle='#eee';
   x.fillRect(cx-rw*.36-3*p,y2,6*p,y-y2);
   x.fillRect(cx+rw*.05-3*p,y2,6*p,y-y2);}
  let s=((seg%21)+21)%21;
  if(s%3==0)building(cx-rw-95*p,y,80*p,300*p,Math.abs(seg));
  if(s%3==1)building(cx+rw+15*p,y,80*p,300*p,Math.abs(seg)+9);
  if(s%4==0){x.fillStyle='#555';x.fillRect(cx-rw-8*p,y-70*p,3*p,70*p);
   x.fillStyle='#ffe9a8';x.beginPath();x.arc(cx-rw-6*p,y-72*p,5*p+1,0,7);x.fill();}
 }
 if(headlight){
  let g=x.createRadialGradient(w/2+car*.6,h-190,10,w/2,hz,320);
  g.addColorStop(0,'rgba(255,240,180,.28)');g.addColorStop(1,'rgba(255,240,180,0)');
  x.fillStyle=g;x.fillRect(0,hz,w,h-hz);
 }
 let all=[...traffic.map(t=>({...t,kind:'car',ref:t})),...items.map(t=>({...t,kind:t.type,ref:t}))];
 all.sort((a,b)=>a.z-b.z);
 all.forEach(t=>{
  if(play)t.ref.z-=speed*.00011+.0004;
  let p=t.ref.z;
  if(p<.04){
   let hit=Math.abs(t.lane*170-car)<58;
   if(t.kind=='car'&&play){
    if(hit&&jump==0){endRun()}
    else if(!t.ref.passed){t.ref.passed=true;over++;pts+=100;coins+=5;beep(880,.15,.1)}
   }
   if(t.kind=='ramp'&&hit&&speed>30&&jump==0){jump=1;jumps++;pts+=50;beep(520,.3,.12)}
   if(t.kind=='box'&&hit){coins+=25;pts+=25;beep(1180,.25,.12)}
   t.ref.z=1;t.ref.passed=false;
   t.ref.lane=[-.55,0,.55][Math.floor(Math.random()*3)];
   return;
  }
  let y=hz+(h-hz)*p*p,rw=w*.44*p,cx=w/2-car*p+t.lane*rw;
  if(t.kind=='car')drawCar(cx,y-52*p,Math.max(.07,p*1.05),t.col,false);
  else if(t.kind=='ramp'){
   x.fillStyle='#fc0';x.beginPath();
   x.moveTo(cx-42*p,y);x.lineTo(cx+42*p,y);x.lineTo(cx+30*p,y-46*p);x.lineTo(cx-30*p,y-46*p);x.fill();
   x.fillStyle='#c90';x.fillRect(cx-42*p,y-6*p,84*p,6*p);
  }else{
   x.fillStyle='#94f';x.fillRect(cx-26*p,y-58*p,52*p,52*p);
   x.fillStyle='#fff';x.font='bold '+Math.max(8,38*p)+'px Arial';x.textAlign='center';
   x.fillText('?',cx,y-18*p);
  }
 });
 let jy=Math.sin(jump*Math.PI)*130;
 x.save();x.translate(w/2+car*.6,h-215-jy);x.rotate(steer*.05);
 drawCar(0,0,1.15,carCol,true);x.restore();
 requestAnimationFrame(draw);
}draw();
</script></body></html>
                 
