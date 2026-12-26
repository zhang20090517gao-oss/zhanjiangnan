# zhanjiangnan
学习语言的一款软件


<!doctype html>

<html lang="zh-CN">

<head>

<meta charset="utf-8">

<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">

<meta name="theme-color" content="#101d32">

<meta name="description" content="斩江南 - 游戏闯关式英语背词网页">

<title>斩江南 · 词汇修行</title>

<style>

*{box-sizing:border-box}

body{margin:0;background:radial-gradient(ellipse at top,#183c58,#101d32 48%,#0b1220);color:#f1f5f9;font-family:system-ui,-apple-system,"PingFang SC",sans-serif;min-height:100vh}

button,input{font:inherit}

button{cursor:pointer}

.wrap{max-width:560px;margin:auto;padding:20px 16px 100px}

.muted{color:#a8b6ca}

.gold{color:#f8cf70}

.panel{background:#ffffff10;border:1px solid #ffffff20;border-radius:18px;padding:16px;margin-bottom:13px}

.primary{background:linear-gradient(110deg,#e7b957,#f4d78a);color:#172033;font-weight:800;border:0;border-radius:13px;padding:14px 17px;width:100%}

.secondary{background:#ffffff12;color:#f1f5f9;border:1px solid #ffffff20;border-radius:12px;padding:11px}

.row{display:flex;justify-content:space-between;align-items:center;gap:10px}

.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}

.bar{height:9px;border-radius:20px;background:#ffffff20;overflow:hidden}

.bar i{display:block;height:100%;background:linear-gradient(90deg,#d5a43f,#ffe5a1);border-radius:20px}

.hidden{display:none!important}

.word{font-size:36px;font-weight:850;text-align:center;padding:24px 0 5px}

.choice{display:block;width:100%;text-align:left;padding:14px;border:1px solid #ffffff24;border-radius:13px;background:#ffffff0d;color:#fff;margin-top:9px}

.choice.correct{border-color:#34d399;background:#10b98125}

.choice.wrong{border-color:#fb7185;background:#f43f5e25}

.choice:disabled{opacity:1}

.nav{position:fixed;bottom:0;left:0;right:0;background:#0b1220f5;border-top:1px solid #ffffff20;display:flex;justify-content:center;padding:8px max(8px,env(safe-area-inset-right)) calc(8px + env(safe-area-inset-bottom));z-index:5}

.nav button{flex:1;max-width:140px;background:none;border:0;color:#9eacc0;font-size:12px;padding:7px}

.nav button.active{color:#f8d47e}

.nav span{display:block;font-size:20px;margin-bottom:2px}

input{width:100%;padding:12px;border-radius:12px;border:0;margin-bottom:12px;color:#172033}

</style>

</head>

<body>

<div class="wrap">

<header class="row" style="margin-bottom:22px">

<div>

<div class="gold" style="font-size:11px;letter-spacing:4px;font-weight:800">WORD QUEST · ENGLISH</div>

<div style="font-size:25px;font-weight:900;margin-top:4px">斩江南 <small class="muted" style="font-size:13px;font-weight:400">· 词汇修行</small></div>

</div>

<div class="panel" style="padding:9px 12px;margin:0"><span class="gold">✦</span> <b id="topxp">0</b> XP</div>

</header>

<section id="home">

<div class="panel" style="background:linear-gradient(135deg,#ca9d4433,#ffffff0b)">

<div class="row">

<div>

<div class="muted" style="font-size:12px">当前境界</div>

<div class="gold" style="font-size:25px;font-weight:900" id="rank">初入江湖</div>

<div class="muted" style="font-size:12px" id="leveltxt">第 1 级 · 见习剑客</div>

</div>

<div style="font-size:48px">⚔️</div>

</div>

<div class="row muted" style="font-size:12px;margin:12px 0 7px"><span>升级进度</span><span id="xplabel">0 / 100 XP</span></div>

<div class="bar"><i id="xpbar" style="width:0%"></i></div>

<div class="grid" style="grid-template-columns:repeat(3,1fr);text-align:center;margin-top:18px">

<div><b id="learned">0</b><div class="muted" style="font-size:12px">已掌握</div></div>

<div><b id="streak">0 🔥</b><div class="muted" style="font-size:12px">连续学习</div></div>

<div><b id="accuracy">0%</b><div class="muted" style="font-size:12px">正确率</div></div>

</div>

</div>

<h3>今日修行</h3>

<div class="panel">

<div class="row" style="font-size:14px;margin-bottom:9px"><span>今日学习目标</span><b class="gold" id="dailylabel">0 / 5</b></div>

<div class="bar"><i id="dailybar" style="width:0%"></i></div>

<p class="muted" style="font-size:12px">完成 5 道单词挑战，积累经验，突破境界。</p>

</div>

<button class="primary" onclick="start()">⚔️ 开始今日闯关</button>

<div class="grid" style="margin-top:10px">

<button class="secondary" onclick="show('library')">📚 单词图鉴</button>

<button class="secondary" onclick="start(true)">🔁 错题修炼</button>

</div>

<h3 style="margin-top:25px">今日推荐单词</h3>

<div class="grid" id="recommend"></div>

</section>

<section id="game" class="hidden">

<div class="row" style="margin-bottom:15px">

<button class="secondary" onclick="show('home')">← 返回</button>

<b class="gold" id="stage">第 1 关</b>

<span class="muted" id="progress">1 / 5</span>

</div>

<div class="bar" style="margin-bottom:18px"><i id="gamebar" style="width:0%"></i></div>

<div class="panel">

<div class="muted" style="text-align:center;font-size:12px;letter-spacing:2px">选择正确的中文意思</div>

<div class="word" id="question">apple</div>

<div class="muted" style="text-align:center" id="phonetic">/ˈæp.əl/</div>

<div style="text-align:center">

<button class="secondary" style="margin:12px 0 22px" onclick="speak()">🔊 听发音</button>

</div>

<b style="font-size:14px">这个单词是什么意思？</b>

<div id="choices"></div>

<div id="feedback" class="hidden" style="padding:13px;border-radius:12px;margin-top:14px;font-size:14px"></div>

<button id="next" class="primary hidden" style="margin-top:14px" onclick="next()">继续前进 →</button>

</div>

<p class="muted" style="font-size:12px;text-align:center">答对获得 10 XP · 每一次练习都是进步</p>

</section>

<section id="result" class="hidden">

<div class="panel" style="text-align:center;padding:28px 20px">

<div style="font-size:60px">🏆</div>

<div class="gold" style="font-size:11px;letter-spacing:3px">QUEST COMPLETE</div>

<h2>闯关完成！</h2>

<p class="muted" id="resultmsg">今天又进步了一点。</p>

<div class="grid" style="margin:24px 0">

<div class="panel"><b class="gold" style="font-size:25px" id="resultxp">+0</b><div class="muted" style="font-size:12px">获得经验</div></div>

<div class="panel"><b style="font-size:25px" id="resultscore">0/5</b><div class="muted" style="font-size:12px">正确题数</div></div>

</div>

<button class="primary" onclick="start()">再闯一关</button>

<button class="secondary" style="width:100%;margin-top:10px" onclick="show('home')">返回主页</button>

</div>

</section>

<section id="library" class="hidden">

<h2>📚 单词图鉴</h2>

<input id="searchword" placeholder="搜索英文或中文意思..." oninput="renderLibrary()">

<div id="wordlist"></div>

</section>

<section id="profile" class="hidden">

<h2>我的修行</h2>

<div class="panel" style="text-align:center">

<div style="font-size:45px">🗡️</div>

<h2 class="gold" id="prorank">初入江湖</h2>

<div class="muted" id="prolevel">第 1 级</div>

</div>

<div class="grid">

<div class="panel"><div class="muted">总经验值</div><b id="proxp" style="font-size:25px">0</b></div>

<div class="panel"><div class="muted">累计答题</div><b id="proanswered" style="font-size:25px">0</b></div>

<div class="panel"><div class="muted">掌握单词</div><b id="promastered" style="font-size:25px">0</b></div>

<div class="panel"><div class="muted">错题数量</div><b id="prowrong" style="font-size:25px">0</b></div>

</div>

<div class="panel" style="margin-top:13px">

<b>修行说明</b>

<p class="muted" style="font-size:12px;line-height:1.8">答对一道题 +10 XP。每积累 100 XP 升一级。学习记录保存在当前浏览器中。</p>

<button class="secondary" style="width:100%" onclick="resetData()">重置学习记录</button>

</div>

</section>

</div>

<nav class="nav">

<button class="active" data-tab="home" onclick="show('home')"><span>🏠</span>主页</button>

<button data-tab="game" onclick="start()"><span>⚔️</span>闯关</button>

<button data-tab="library" onclick="show('library')"><span>📚</span>词库</button>

<button data-tab="profile" onclick="show('profile')"><span>👤</span>我的</button>

</nav>

<script>

const words=[

["apple","苹果","/ˈæp.əl/","🍎","I eat an apple.","我吃一个苹果。"],

["brave","勇敢的","/breɪv/","🦁","Be brave.","勇敢一点。"],

["create","创造；创作","/kriˈeɪt/","🎨","Create your future.","创造你的未来。"],

["dream","梦想；做梦","/driːm/","🌙","Follow your dream.","追随你的梦想。"],

["energy","能量；精力","/ˈen.ə.dʒi/","⚡","I have enough energy.","我有足够的精力。"],

["freedom","自由","/ˈfriː.dəm/","🕊️","Freedom is important.","自由很重要。"],

["grow","成长；增长","/ɡrəʊ/","🌱","We grow every day.","我们每天都在成长。"],

["honest","诚实的","/ˈɒn.ɪst/","🤝","Be honest with yourself.","对自己诚实。"],

["improve","改善；提高","/ɪmˈpruːv/","📈","I want to improve.","我想要进步。"],

["journey","旅程；过程","/ˈdʒɜː.ni/","🛤️","Life is a journey.","人生是一场旅程。"],

["knowledge","知识","/ˈnɒl.ɪdʒ/","📖","Knowledge is power.","知识就是力量。"],

["learn","学习；学会","/lɜːn/","🧠","Learn something new.","学习一些新东西。"],

["manage","管理；设法做到","/ˈmæn.ɪdʒ/","⏳","Manage your time.","管理你的时间。"],

["nature","自然；大自然","/ˈneɪ.tʃər/","🌳","Nature is beautiful.","大自然很美。"],

["opportunity","机会","/ˌɒp.əˈtjuː.nə.ti/","🚪","Take the opportunity.","抓住机会。"],

["patient","有耐心的；病人","/ˈpeɪ.ʃənt/","🌤️","Be patient.","要有耐心。"],

["quality","质量；品质","/ˈkwɒl.ə.ti/","💎","Quality matters.","品质很重要。"],

["respect","尊重","/rɪˈspekt/","🙏","Respect others.","尊重他人。"],

["success","成功","/səkˈses/","🏆","Success takes time.","成功需要时间。"],

["trust","信任；相信","/trʌst/","🛡️","Trust yourself.","相信自己。"]

];

const fresh=()=>({

xp:0,answered:0,correct:0,mastered:[],wrong:[],

streak:0,lastDate:"",today:0,todayDate:""

});

let d=fresh();

try{

d={...d,...JSON.parse(localStorage.getItem("zjn_progress_v1")||"{}")}

}catch(e){}

let round=[],idx=0,score=0,gain=0,locked=false,review=false;

const $=id=>document.getElementById(id);

const date=()=>new Date().toLocaleDateString("en-CA");

function save(){

try{

localStorage.setItem("zjn_progress_v1",JSON.stringify(d))

}catch(e){}

}

function rank(){

return ["初入江湖","青铜剑客","白银侠客","黄金宗师","剑道传奇","天下无双"][Math.min(5,Math.floor(d.xp/300))]

}

function sync(){

if(d.todayDate!==date()){

d.today=0;

d.todayDate=date()

}

$("topxp").textContent=d.xp;

$("rank").textContent=rank();

$("leveltxt").textContent=`第 ${Math.floor(d.xp/100)+1} 级 · ${rank()}`;

$("xplabel").textContent=`${d.xp%100} / 100 XP`;

$("xpbar").style.width=d.xp%100+"%";

$("learned").textContent=d.mastered.length;

$("streak").textContent=d.streak+" 🔥";

$("accuracy").textContent=d.answered?Math.round(d.correct/d.answered*100)+"%":"0%";

$("dailylabel").textContent=d.today+" / 5";

$("dailybar").style.width=Math.min(100,d.today/5*100)+"%";

$("prorank").textContent=rank();

$("prolevel").textContent="第 "+(Math.floor(d.xp/100)+1)+" 级";

$("proxp").textContent=d.xp;

$("proanswered").textContent=d.answered;

$("promastered").textContent=d.mastered.length;

$("prowrong").textContent=d.wrong.length;

$("recommend").innerHTML=words.slice(0,4).map(x=>`<div class="panel"><div style="font-size:23px">${x[3]}</div><b>${x[0]}</b><div class="muted" style="font-size:12px">${x[1]}</div></div>`).join("");

save()

}

function show(id){

["home","game","result","library","profile"].forEach(x=>$(x).classList.toggle("hidden",x!==id));

document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.tab===(id==="result"?"game":id)));

if(id==="home"||id==="profile")sync();

if(id==="library")renderLibrary()

}

function shuffle(a){

return [...a].sort(()=>Math.random()-.5)

}

function start(r=false){

review=r;

let pool=r?words.filter(x=>d.wrong.includes(x[0])):words.filter(x=>!d.mastered.includes(x[0]));

if(!pool.length)pool=words;

round=shuffle(pool).slice(0,Math.min(5,pool.length));

idx=score=gain=0;

show("game");

draw()

}

function draw(){

locked=false;

let x=round[idx];

$("stage").textContent=review?"错题修炼":"第 "+(Math.floor(d.xp/50)+1)+" 关";

$("progress").textContent=(idx+1)+" / "+round.length;

$("gamebar").style.width=idx/round.length*100+"%";

$("question").textContent=x[0];

$("phonetic").textContent=x[2];

$("feedback").classList.add("hidden");

$("next").classList.add("hidden");

let opts=shuffle([x,...shuffle(words.filter(y=>y!==x)).slice(0,3)]);

$("choices").innerHTML=opts.map(o=>`<button class="choice" data-w="${o[0]}">${o[3]}　${o[1]}</button>`).join("");

document.querySelectorAll(".choice").forEach(b=>b.onclick=()=>answer(b.dataset.w))

}

function answer(v){

if(locked)return;

locked=true;

let x=round[idx],ok=v===x[0];

d.answered++;

if(ok){

score++;

gain+=10;

d.xp+=10;

d.correct++;

if(!d.mastered.includes(x[0]))d.mastered.push(x[0]);

d.wrong=d.wrong.filter(w=>w!==x[0]);

if(d.lastDate!==date()){

let yesterday=new Date(Date.now()-86400000).toLocaleDateString("en-CA");

d.streak=d.lastDate===yesterday?d.streak+1:1;

d.lastDate=date()

}

if(!review)d.today=Math.min(5,d.today+1)

}else if(!d.wrong.includes(x[0]))d.wrong.push(x[0]);

document.querySelectorAll(".choice").forEach(b=>{

b.disabled=true;

if(b.dataset.w===x[0])b.classList.add("correct");

else if(b.dataset.w===v)b.classList.add("wrong")

});

$("feedback").classList.remove("hidden");

$("feedback").style.background=ok?"#10b98122":"#f43f5e22";

$("feedback").innerHTML=`<b>${ok?"✓ 回答正确！ +10 XP":"✕ 再记一下这个词"}</b><div style="font-size:18px;font-weight:bold;margin-top:8px">${x[0]} — ${x[1]}</div><div class="muted" style="margin-top:6px">${x[4]}<br>${x[5]}</div>`;

$("next").classList.remove("hidden");

$("next").textContent=idx===round.length-1?"查看闯关结果 →":"下一题 →";

sync()

}

function next(){

if(idx<round.length-1){

idx++;

draw()

}else{

$("resultxp").textContent="+"+gain;

$("resultscore").textContent=score+"/"+round.length;

$("resultmsg").textContent=score===round.length?"完美通关！你今天状态极佳。":"坚持练习，每一次错误都是进步的机会。";

show("result")

}

}

function speak(){

let x=round[idx];

if(x&&"speechSynthesis"in window){

let u=new SpeechSynthesisUtterance(x[0]);

u.lang="en-US";

u.rate=.85;

speechSynthesis.speak(u)

}

}

function renderLibrary(){

let q=($("searchword").value||"").toLowerCase();

let list=words.filter(x=>x[0].includes(q)||x[1].includes(q));

$("wordlist").innerHTML=list.map(x=>`<div class="panel"><div class="row"><div><b>${x[3]} ${x[0]}</b> <span class="muted" style="font-size:12px">${x[2]}</span><div class="muted" style="font-size:13px;margin-top:5px">${x[1]}</div><div class="muted" style="font-size:12px;margin-top:5px">${x[4]}</div></div><button class="secondary" onclick="sayWord('${x[0]}')">🔊</button></div></div>`).join("")||'<p class="muted">没有找到这个单词</p>'

}

function sayWord(w){

if("speechSynthesis"in window){

let u=new SpeechSynthesisUtterance(w);

u.lang="en-US";

speechSynthesis.speak(u)

}

}

function resetData(){

if(confirm("确定清空所有学习记录吗？")){

d=fresh();

save();

sync();

show("home")

}

}

sync();

renderLibrary();

</script>

</body>

</html>