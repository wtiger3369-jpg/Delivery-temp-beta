<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>배달 온도 계산기</title>
<meta name="claude:search" content="음식 종류와 포장지, 배달 시간, 날씨를 바꿔 가며 도착했을 때의 음식 온도를 열전달 공식으로 추정하는 계산기. 온도 그래프로 포장지를 비교하고 음식과 포장 값을 직접 수정하거나 추가할 수 있다.">
<link href="https://fonts.googleapis.com/css2?family=Do+Hyeon&family=Gothic+A1:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#e9eef2;--card:#fff;--ink:#14263d;--sub:#566579;--line:#c9d3dd;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#0f1b2b;--card:#18283d;--ink:#e8eef5;--sub:#9fb0c4;--line:#31445d}}
:root[data-theme=dark]{color-scheme:dark;--bg:#0f1b2b;--card:#18283d;--ink:#e8eef5;--sub:#9fb0c4;--line:#31445d}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.6 'Gothic A1',sans-serif}
main{max-width:760px;margin:auto;padding:20px 16px 40px}
h1,h2,.big{font-family:'Do Hyeon',sans-serif;font-weight:400;margin:0}
h1{font-size:34px}h2{font-size:21px;margin:24px 0 8px}
section.box{background:var(--card);border-radius:14px;padding:16px;margin-top:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
label{display:block;font-size:13px;color:var(--sub)}
select,input,button{width:100%;font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:7px}
input[type=range]{padding:0;border:0}
button{cursor:pointer}
#result{color:#fff;text-align:center;transition:background .3s;text-shadow:0 1px 3px #0008}
.big{font-size:80px;line-height:1.15}
svg{width:100%;height:auto;display:block;font-size:12px;fill:var(--sub)}
.row{display:grid;grid-template-columns:1fr 70px;gap:8px;padding:6px 0;border-bottom:1px solid var(--line)}
.row b{text-align:right}
.dot{display:inline-block;width:10px;height:10px;border-radius:5px;margin-right:8px}
summary{cursor:pointer;font-weight:700}
small{color:var(--sub)}
</style>
</head>
<body>
<main>
<h1>배달 온도 계산기</h1>
<div>음식과 포장을 고르면 도착했을 때의 온도를 추정해요.</div>

<section class="box grid">
<label>음식<select id="food"></select></label>
<label>처음 음식 온도 (조리 직후, °C)<input type="number" id="start" step="1"></label>
<label>포장 용기<select id="pack"></select></label>
<label>내부 포장<select id="inner"></select></label>
<label>외부 포장<select id="bag"></select></label>
<label>배달 시간 <b id="tv"></b><input type="range" id="time" min="0" max="90" value="30"></label>
<label>바깥 기온 <b id="av"></b><input type="range" id="air" min="-20" max="40" value="2"></label>
<label>용기 주변 바람 <b id="wv"></b><input type="range" id="wind" min="0" max="45" step="0.5" value="1"></label>
<label>습도 <b id="hv"></b><input type="range" id="rh" min="0" max="100" step="5" value="50"></label>
<label>출발 전 대기 (실내 22°C) <b id="qv"></b><input type="range" id="wait" min="0" max="60" value="0"></label>
<label>양 <b id="nv"></b><input type="range" id="qty" min="0.5" max="4" step="0.5" value="1"></label>
<label>담는 방식<select id="split"><option value="0">한 용기에 담기</option><option value="1">1인분씩 나눠 담기</option></select></label>
<label>핫팩(+) / 아이스팩(−) <b id="kv"></b><input type="range" id="watt" min="-30" max="30" value="0"></label>
<label>목표 온도 (°C)<input type="number" id="goal" value="60"></label>
</section>

<section class="box" id="result" aria-live="polite"></section>

<section class="box"><b>온도별로 사람이 느끼는 정도</b>
<div class="row"><span>70°C 이상: 아주 뜨거움, 바로 먹으면 데일 수 있음</span></div>
<div class="row"><span>60~70°C: 뜨끈함, 호호 불어 먹음</span></div>
<div class="row"><span>45~60°C: 따뜻함, 먹기 편함</span></div>
<div class="row"><span>30~45°C: 미지근함, 체온과 비슷</span></div>
<div class="row"><span>15~30°C: 식은 느낌</span></div>
<div class="row"><span>5~15°C: 시원함</span></div>
<div class="row"><span>5°C 이하: 아주 차가움</span></div>
<small>대략적인 기준이고 사람과 음식에 따라 달라요. 인용 문헌에서 가져온 값은 아니에요.</small></section>

<h2>나오는 쓰레기 양</h2>
<section class="box"><label>일주일 주문 횟수<input type="number" id="orders" min="0" value="2"></label><div id="trash" aria-live="polite"></div><small>한 용기에 담으면 용기 무게는 양의 2/3제곱으로 늘고(1인분 이하는 그대로), 나눠 담으면 1인분에 1개로 계산해요. 나눈 용기끼리 서로 보온하는 효과는 뺐어요. 무게는 임시값이고 음식물 쓰레기는 뺐어요. 기름이나 양념이 안 지워진 용기와 상자는 보통 일반쓰레기로 버려요.</small></section>

<h2>포장 용기별 온도 변화</h2>
<section class="box"><div id="chart"></div><div id="rank"></div></section>

<section class="box">
<details><summary>음식·용기 값 바꾸기, 새로 추가하기</summary>
<h2>선택한 음식</h2><div class="grid" id="fe"></div>
<p><button id="addF">이 음식을 복사해 새 음식 추가</button></p>
<h2>선택한 용기</h2><div class="grid" id="pe"></div>
<p><button id="addP">이 용기를 복사해 새 용기 추가</button></p>
<h2>선택한 내부 포장</h2><div class="grid" id="ie"></div>
<p><button id="addI">이 내부 포장을 복사해 새 내부 포장 추가</button></p>
<h2>선택한 외부 포장</h2><div class="grid" id="be"></div>
<p><button id="addB">이 외부 포장을 복사해 새 외부 포장 추가</button></p>
<p><button id="reset">처음 값으로 되돌리기</button></p>
</details>
</section>

<section class="box">
<h2>계산에 쓴 과학</h2>
<p><b>열 저항</b>: 음식 내부, 용기 벽(두께 ÷ 열전도율), 공기층, 겉포장, 바깥 표면의 저항을 직렬로 더해요. 바깥 표면은 대류(McAdams 식: 5.7 + 3.8 × 풍속)와 복사(4 × 방사율 × 스테판-볼츠만 상수 × 평균온도³)로 열을 주고받아요.</p>
<p><b>증발 냉각</b>: 앙투안 식으로 수증기압을 구하고, 루이스 관계식(16.5 × 대류계수 × 수증기압 차)에 뚜껑 틈과 음식 수분 비율을 곱해요. 바깥 공기의 습도는 설정값을 써요. 핫팩·아이스팩은 일정한 열량(W)으로, 양을 늘리면 표면적은 양의 2/3제곱으로 계산해요.</p>
<p><b>온도 변화</b>: 질량 × 비열 × 온도 변화 = 드나든 열. 10초 간격으로 반복 계산해요.</p>

<h2>부록: 어떻게 적용되고 작용할까?</h2>
<p>예시 조건(고정): 짬뽕 900g(90°C), PP 용기, 비닐봉투, 기온 2°C, 바람 1m/s, 습도 50%</p>
<p><b>1. 열 저항: 열이 빠져나가는 것을 막는 정도</b><br>열은 음식 내부, 용기 벽, 비닐봉투, 바깥 표면을 차례로 지나요. 직렬 연결이라 저항을 모두 더해요.<br>R = 0.01 + 0.005 + 0.05 + 0.062 ≈ 0.127㎡·K/W<br>Q = 표면적 × 온도 차 ÷ R = 0.06 × 88 ÷ 0.127 ≈ 42W<br>저항이 큰 포장일수록 Q가 작아져 천천히 식어요.</p>
<p><b>2. 증발 냉각: 수증기가 열을 가져가는 현상</b><br>물이 수증기로 변할 때 열을 흡수해요. 앙투안 식으로 구한 90°C의 수증기압은 약 70kPa예요. 뚜껑과 봉투가 수증기를 가두면 증발로 잃는 열은 약 4W지만, 둘 다 없다고 계산하면 약 200W가 돼요.</p>
<p><b>3. 온도 변화: 잃은 열만큼 식는 과정</b><br>온도 변화 = 잃은 열 ÷ (질량 × 비열)<br>10초 동안 잃는 열은 (42 + 4) × 10 = 약 460J이고, 짬뽕은 0.9kg × 3900J/kg·K ≈ 3500J/K이므로 10초에 약 0.13°C 내려가요.</p>
<p><b>4. 전체 작동 과정</b><br>새는 열 계산 → 증발열 더하기 → 온도 낮추기를 10초마다 반복해요. 음식이 식으면 온도 차와 증발량이 줄어서 처음에는 빨리, 나중에는 천천히 식어요.</p>
<p><b>결론</b><br>열 저항이 큰 포장으로 전도·대류·복사를 줄이고, 잘 밀폐되는 뚜껑으로 증발을 막아야 해요. 위 수치는 임시 근사값으로 계산한 예측이라 실험 확인이 필요해요.</p>

<h2>부록: 쉽게 풀어 쓴 설명</h2>
<p>열은 온도가 높은 곳에서 낮은 곳으로 이동해요. 이 계산기는 10초 동안 드나든 열을 구해 온도를 바꾸는 일을 반복해요.</p>
<p><b>1. 전도</b><br>용기 벽을 통해 열이 이동해요. 열저항 = 두께 ÷ 열전도율이고 클수록 보온에 좋아요. PP(1mm)는 0.005, 스티로폼(8mm)은 약 0.23㎡K/W로 40배 넘게 차이 나요.</p>
<p><b>2. 대류</b><br>공기가 흐르며 열을 가져가요. 대류계수 = 5.7 + 3.8 × 풍속(McAdams 식)이라, 바람이 셀수록 빨리 식어요.</p>
<p><b>3. 복사</b><br>표면이 적외선으로 열을 내보내요. 복사계수 = 4 × 방사율 × 스테판-볼츠만 상수 × 평균온도³으로 계산해요. 알루미늄 호일은 방사율을 0.1로 두어, 종이나 플라스틱(0.9)보다 복사 손실이 작아요.</p>
<p><b>4. 증발</b><br>물이 수증기가 되면서 열을 빼앗아요. 앙투안 식으로 수증기압을 구하고, 루이스 관계를 이용해 16.5 × 대류계수(겉포장 안은 5.7) × 수증기압 차에 뚜껑 틈새, 겉포장 통과 비율, 음식 수분 비율, 표면적의 절반을 곱해요.</p>
<p><b>5. 열 저항의 직렬 연결</b><br>전체 저항 = 음식 내부 + 용기 벽 + 공기층 + 겉포장 + 바깥 표면(1 ÷ (대류계수 + 복사계수)).<br>빠져나가는 열(W) = 표면적 × 온도 차 ÷ 전체 저항 + 증발열 − 핫팩 열</p>
<p><b>6. 비열과 온도 변화</b><br>온도 변화 = 빠져나간 열(W) × 10초 ÷ (질량 × 비열). 양이 많거나 비열이 큰 음식은 천천히 식어요. 온도 차가 클수록 빨리 식는 것은 뉴턴의 냉각 법칙과 같은 원리예요.</p>
<p><b>작동 순서</b><br>값 선택 → 출발 전 대기(실내 22°C, 습도 50%) 계산 → 배달 90분 계산 → 온도, 그래프, 순위, 쓰레기 무게 표시</p>
<p><b>한계</b><br>음식 전체의 온도가 같다고 가정했고, 햇빛과 용기 자체가 흡수하는 열은 넣지 않았어요. 수치는 임시 근삿값이라 실험으로 확인해야 해요.</p>
<small>음식 전체가 같은 온도라고 가정한 추정치예요. 기본값은 임시로 넣은 대략적인 수치라서 실측값과 다를 수 있어요.</small>
</section>
<section class="box">
<h2 style="margin-top:0">논문 실험과 비교</h2>
<p>Komprda 등(2025)은 음식 150g을 PP 트레이에 담아 배달을 모의했어요. 보조 용기에 한 층만 넣었을 때 40°C까지 약 45분이 걸렸어요(음식·용기 종류를 합친 평균, 바깥 −2~33°C).</p>
<p>이 계산식으로 으깬 감자 150g, PP 트레이, 17mm 보온 가방, 기온 20°C를 계산하면 <b>약 185분</b>이에요. <b>약 4배 길게 예측</b>하므로 실제 시간 예측에는 아직 쓸 수 없어요. 가방 속 빈 공간과 틈새 누출을 반영하지 못한 것이 원인일 수 있지만 확인되지 않았고, 조건도 완전히 같지 않아요.</p>
<h2>인용 문헌</h2>
<ol>
<li>Komprda, T. 외 (2025). Key Factors Influencing <i>Bacillus cereus</i> Contamination in Hot Ready-to-Eat Meal Delivery. <i>Foods</i> 14(15), 2605. <a href="https://doi.org/10.3390/foods14152605">doi.org/10.3390/foods14152605</a><br><small>사용: PP·바가스 열전도율, 보온 가방 두께와 열전도율, 쌀밥 비열, 비교 실험</small></li>
<li>McAdams 대류식 h = 5.7 + 3.8V. 다음 원고의 식 (16)에서 확인: <a href="https://estudogeral.sib.uc.pt/bitstream/10316/96600/1/Manuscript_Final_2022_Accepted.pdf">코임브라대 저장소 원고</a></li>
<li>복사 열전달계수: Duffie &amp; Beckman, <i>Solar Engineering of Thermal Processes</i>를 인용한 <a href="https://www.ptcusercommunity.com/sejnu66972/attachments/sejnu66972/PTCMathcad/176525/1/5.3_Wind_Heat_Transfer_Coeffiecient.pdf">계산 예제</a></li>
<li>루이스 관계 16.5 K/kPa (사람 땀 증발 연구, arXiv 원고): <a href="https://arxiv.org/pdf/2511.16922">arxiv.org/pdf/2511.16922</a></li>
<li>물의 앙투안 상수 (백과사전): <a href="https://en.wikipedia.org/wiki/Antoine_equation">Wikipedia, Antoine equation</a></li>
<li>발포 폴리스티렌 열전도율 0.035 (아일랜드 SEAI 표): <a href="https://deapguide.seai.ie/fabric/heat-loss-u-value/thermal-conductivity">DEAP guide</a></li>
</ol>
<small>문헌에서 가져오지 않은 가정값: 음식의 표면적·내부저항·수분 비율, 뚜껑 틈새, 증발 면적(절반), 내부 포장, 비닐봉투, 골판지·종이·호일 용기, 바가스 용기 두께와 틈새, 쓰레기 무게, 앞에 적지 않은 음식 값.</small>
</section>
</main>
<script>
// 음식: 이름, 처음온도, 질량g, 비열, 표면적cm², 내부저항, 수분(0~1)
const F0=[['짬뽕',90,900,3900,600,.01,1],['후라이드 치킨',85,800,2800,1200,.06,.3],['피자',85,700,2800,2000,.04,.3],['김치찌개',95,800,3800,550,.01,1],['아이스 아메리카노',3,450,4100,350,.01,0],['쌀밥',90,210,2700,250,.03,.5]];
// 용기: 이름, 두께mm, 열전도율, 공기층 저항, 방사율, 틈새(0~1)
const P0=[['PP 플라스틱 용기',1,.2,0,.9,.03],['스티로폼 용기',8,.035,0,.9,.05],['골판지 상자',3,.06,.03,.9,.2],['알루미늄 호일 용기',.1,205,.02,.1,.1],['종이 용기',.5,.1,0,.9,.15],['사탕수수(바가스) 용기',1,.05,0,.9,.1]];
const B=[['없음',0,1],['비닐봉투',.05,.7],['보냉·보온 가방',.38,.3]];
const BL=['이름','열저항 (㎡K/W)','증발 통과 비율 (0~1)','버려지는 무게 (g, 재사용이면 0)'];
const FL=['이름','처음 온도 (°C)','질량 (g)','비열 (J/kg·K)','표면적 (cm²)','내부 열저항 (㎡K/W)','수분 비율 (0~1)'];
const PL=['이름','벽 두께 (mm)','열전도율 (W/m·K)','공기층 열저항 (㎡K/W)','방사율 (0~1)','뚜껑 틈새 (0~1)','빈 용기 무게 (g)'];
const copy=x=>JSON.parse(JSON.stringify(x));
const I0=[['없음',0,1,0],['비닐 랩',.01,.2,2],['알루미늄 호일',.03,.3,3],['유산지',.02,.7,5]];
let F=copy(F0),P=copy(P0),G=copy(B),H=copy(I0);
try{const s=JSON.parse(localStorage.getItem('dt2'));if(s&&s.F&&s.P){F=s.F;P=s.P;if(s.G)G=s.G;if(s.H)H=s.H}}catch(e){}
const $=id=>document.getElementById(id);
const PW=[30,10,150,8,15,25],BW=[0,8,0];
const fill=()=>{P.forEach((p,i)=>{if(p[6]==null)p[6]=PW[i]??PW[0]});G.forEach((g,i)=>{if(g[3]==null)g[3]=BW[i]??0})};
const boxes=()=>$('split').value=='1'?Math.ceil(+$('qty').value):1;
const size=()=>Math.max(1,Math.pow(+$('qty').value/boxes(),2/3));
const trash=(p,b)=>(p[6]+H[$('inner').selectedIndex][3])*boxes()*size()+b[3]+(+$('watt').value?100:0);
fill();
const save=()=>{try{localStorage.setItem('dt2',JSON.stringify({F,P,G,H}))}catch(e){}};
const ps=t=>t>-40?Math.pow(10,8.07131-1730.63/(233.426+t))*.1333:0; // kPa
function sim(f,p,b,air,wind){
 let T=f[1];const n=+$('qty').value/boxes(),A=f[4]*Math.pow(n,2/3)/1e4,C=f[2]*n/1000*f[3],rh=$('rh').value/100;
 const step=(out,wd,bg,watt,h)=>{const iw=H[$('inner').selectedIndex];
  const hc=5.7+3.8*wd,hr=4*p[4]*5.67e-8*Math.pow((T+out)/2+273.15,3);
  const R=f[5]+p[1]/1000/p[2]+p[3]+iw[1]+bg[1]+1/(hc+hr);
  const q=(T-out)*A/R+p[5]*iw[2]*bg[2]*f[6]*A*.5*16.5*(bg[1]>0?5.7:hc)*Math.max(0,ps(T)-h*ps(out))-watt/boxes();
  let d=q*10/C;if(Math.abs(d)>Math.abs(T-out)&&d*(T-out)>0)d=T-out;T-=d};
 for(let i=0;i<$('wait').value*6;i++)step(22,0,['',0,1],0,.5);
 const res=[T];
 for(let i=1;i<=540;i++){step(air,wind,b,+$('watt').value,rh);if(i%6==0)res.push(T)}
 return res}
const col=t=>`hsl(${Math.max(0,Math.min(220,(75-t)*3.6))} 70% 43%)`;
const hues=['#e4572e','#2f86d6','#2a9d5c','#a45cc4','#c98a00','#6b7280'];
const hue=i=>hues[i%6];
function opts(el,list){const v=el.selectedIndex;el.replaceChildren(...list.map(x=>new Option(x[0])));el.selectedIndex=v<0?0:v}
function draw(){
 const f=F[$('food').selectedIndex],pi=$('pack').selectedIndex,b=G[$('bag').selectedIndex];
 const t=+$('time').value,air=+$('air').value,w=+$('wind').value;
 $('tv').textContent=t+'분';$('av').textContent=air+'°C';$('wv').textContent=w+'m/s'+(w>=33?' 🌀 태풍급':'')+(w>5?' (공식 적용 범위 밖, 참고용)':'');
 $('hv').textContent=$('rh').value+'%';$('qv').textContent=$('wait').value+'분';$('nv').textContent=$('qty').value+'배';$('kv').textContent=$('watt').value+'W';
 const goal=+$('goal').value;
 const cnt=boxes(),one=trash(P[pi],b),year=one*(+$('orders').value||0)*52/1000;
 $('trash').innerHTML=`<div class="big" style="font-size:48px">${Math.round(one)}g</div><div>한 번 주문할 때: 용기 ${Math.round(P[pi][6]*cnt*size())}g (${cnt}개) + 내부 포장 ${Math.round(H[$('inner').selectedIndex][3]*cnt*size())}g + 외부 포장 ${Math.round(b[3])}g${+$('watt').value?' + 핫팩·아이스팩 100g':''}</div><div>1년이면 약 <b>${year.toFixed(1)}kg</b></div>`;
 const S=P.map(p=>sim(f,p,b,air,w)),now=S[pi][t],hot=f[1]>40;
 let msg;
 const m=S[pi].findIndex(v=>hot?v<goal:v>goal);
 msg=m<0?`90분까지 목표 ${goal}°C를 지켜요.`:m==0?`출발할 때 이미 목표 ${goal}°C를 벗어났어요.`:`약 ${m}분에 목표 ${goal}°C를 벗어나요.`;
 $('result').style.background=col(now);
 $('result').innerHTML=`<div>${t}분 뒤 예상 온도</div><div class="big">${now.toFixed(1)}°C</div><div>${msg}</div>`;
 const all=S.flat().concat(air),lo=Math.floor(Math.min(...all)/10)*10,hi=Math.ceil(Math.max(...all)/10)*10||10;
 const x=m=>36+m*6.6,y=v=>240-(v-lo)/(hi-lo||1)*225;
 let g='';
 for(let i=0;i<=4;i++){const v=lo+(hi-lo)*i/4;g+=`<line x1="36" x2="630" y1="${y(v)}" y2="${y(v)}" stroke="var(--line)"/><text x="0" y="${y(v)+4}">${Math.round(v)}°</text>`}
 for(let m=0;m<=90;m+=15)g+=`<text x="${x(m)}" y="258" text-anchor="middle">${m}분</text>`;
 S.forEach((s,i)=>g+=`<polyline fill="none" stroke="${hue(i)}" stroke-width="${i==pi?5:2}" points="${s.map((v,m)=>x(m)+','+y(v)).join(' ')}"/>`);
 g+=`<line x1="${x(t)}" x2="${x(t)}" y1="15" y2="240" stroke="var(--ink)" stroke-dasharray="4"/>`;
 $('chart').innerHTML=`<svg viewBox="0 0 650 265" role="img" aria-label="용기별 온도 그래프">${g}</svg>`;
 const order=P.map((p,i)=>i).sort((a,c)=>(S[c][t]-S[a][t])*(hot?1:-1));
 $('rank').replaceChildren(...order.map(i=>{const d=document.createElement('div');d.className='row';d.innerHTML=`<span><i class="dot" style="background:${hue(i)}"></i><span></span></span><b>${S[i][t].toFixed(1)}°C<br><small>${Math.round(trash(P[i],b))}g</small></b>`;d.querySelector('span span').textContent=P[i][0]+(i==pi?' (선택)':'');return d}))}
function editor(box,labels,item,list,sel){
 box.replaceChildren(...labels.map((l,i)=>{const lb=document.createElement('label'),n=document.createElement('input');lb.textContent=l;n.value=item[i];if(i){n.type='number';n.step='any';n.min=i==1&&labels===FL?-30:0}
  n.onchange=()=>{if(i){let v=parseFloat(n.value);if(!isFinite(v)){n.value=item[i];return}if(!(labels===FL&&i==1))v=Math.max(0,v);if([2,3,4].includes(i)&&labels===FL||i==2&&labels===PL)v=Math.max(v,.001);item[i]=n.value=v}else{item[0]=n.value||item[0];opts(sel,list)}save();draw()};
  lb.append(n);return lb}))}
function refresh(){opts($('food'),F);$('start').value=F[$('food').selectedIndex][1];opts($('pack'),P);editor($('fe'),FL,F[$('food').selectedIndex],F,$('food'));editor($('pe'),PL,P[$('pack').selectedIndex],P,$('pack'));editor($('be'),BL,G[$('bag').selectedIndex],G,$('bag'));editor($('ie'),BL,H[$('inner').selectedIndex],H,$('inner'));draw()}
function add(list,sel){const n=copy(list[sel.selectedIndex]);n[0]+=' (새로 추가)';list.push(n);opts(sel,list);sel.selectedIndex=list.length-1;save();refresh()}
opts($('bag'),G);$('bag').selectedIndex=1;opts($('inner'),H);
$('pack').onchange=$('bag').onchange=$('inner').onchange=refresh;
$('addI').onclick=()=>add(H,$('inner'));
$('food').onchange=()=>{$('goal').value=F[$('food').selectedIndex][1]>40?60:8;refresh()};
['time','air','wind','rh','wait','qty','watt','goal','orders','split'].forEach(i=>$(i).oninput=draw);
$('addB').onclick=()=>add(G,$('bag'));
$('start').oninput=()=>{const v=parseFloat($('start').value);if(isFinite(v)){F[$('food').selectedIndex][1]=v;save();draw()}};
$('start').onchange=refresh;
$('addF').onclick=()=>add(F,$('food'));
$('addP').onclick=()=>add(P,$('pack'));
$('reset').onclick=()=>{F=copy(F0);P=copy(P0);G=copy(B);H=copy(I0);opts($('inner'),H);$('inner').selectedIndex=0;fill();opts($('bag'),G);$('bag').selectedIndex=1;$('food').selectedIndex=$('pack').selectedIndex=0;$('goal').value=60;save();refresh()};
refresh();
$('wind').addEventListener('change',()=>{
 if(+$('wind').value<33||document.getElementById('egg'))return;
 const r=Math.random();if(r>=.06)return;
 const d=document.createElement('button');d.id='egg';
 d.style.cssText='position:fixed;inset:0;z-index:20;width:100%;border:0;border-radius:0;background:#14263dee;color:#fff;overflow:hidden';
 d.innerHTML='<div id="fly" style="display:inline-block;font-size:90px;padding:8px 16px;touch-action:none">🥡</div><div class="big" id="msg" style="font-size:34px">음식이 날아간다!</div><div id="tip">빨리 눌러서 잡아!</div>';
 document.body.append(d);
 if(r<.01){d.innerHTML='<div id="bike" style="display:inline-block;font-size:90px">🛵</div><div class="big" style="font-size:34px">오토바이 쓰러짐 ㅅㄱ</div><div>누르면 닫혀요</div>';d.onclick=()=>d.remove();
  if(!matchMedia('(prefers-reduced-motion: reduce)').matches)d.querySelector('#bike').animate([{transform:'none'},{transform:'translateY(30px) rotate(-90deg)'}],{duration:700,easing:'ease-in',fill:'forwards'});
  return}
 const fly=d.querySelector('#fly'),say=(a,b)=>{d.querySelector('#msg').textContent=a;d.querySelector('#tip').textContent=b};
 let flying=true,lock=0,anim;
 const miss=()=>{flying=false;say('음식이 날아감 ㅅㄱ','누르면 다시 주문')};
 fly.onpointerdown=()=>{if(!flying)return;flying=false;lock=Date.now()+600;if(anim){anim.onfinish=null;anim.pause()}say('잡았다! 🎉','음식 구조 성공. 누르면 닫혀요')};
 d.onclick=()=>{if(!flying&&Date.now()>lock)d.remove()};
 if(matchMedia('(prefers-reduced-motion: reduce)').matches){say('음식이 날아간다!','이모티콘을 누르면 잡아요');setTimeout(()=>{if(flying)miss()},3000)}
 else{anim=fly.animate([{transform:'none'},{transform:'translate(70vw,-70vh) rotate(1080deg)'}],{duration:2200,easing:'ease-in',fill:'forwards'});anim.onfinish=miss}
});
</script>
</body>
</html>
