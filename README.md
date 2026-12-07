# 4wordmkdir saja-quiz
cd saja-quiz

cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>사자성어 퀴즈</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:-apple-system,BlinkMacSystemFont,"Malgun Gothic",sans-serif;
  background:linear-gradient(135deg,#e8eaff,#f7f8fc);
  color:#252641;
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:20px
}
.container{width:100%;max-width:680px}
header{text-align:center;margin-bottom:24px}
.tag{background:#ededff;color:#5b5bd6;padding:7px 14px;border-radius:20px;font-size:12px;font-weight:bold}
h1{font-size:34px;margin:18px 0 8px}
.subtitle{color:#777b95}
.card{background:white;padding:30px;border-radius:24px;box-shadow:0 15px 40px #3332}
.progress{height:8px;background:#eee;border-radius:10px;margin:20px 0;overflow:hidden}
.bar{height:100%;width:0;background:#6262db;transition:.3s}
.meta{display:flex;justify-content:space-between;color:#777;font-size:14px}
.question{font-size:22px;line-height:1.6;margin-bottom:25px}
.options{display:grid;gap:12px}
.option{padding:16px;border:1px solid #ddd;border-radius:14px;background:white;text-align:left;font-size:16px;cursor:pointer}
.option:hover{border-color:#6262db;background:#f7f7ff}
.option.correct{background:#e5f8ed;border-color:#15945b}
.option.wrong{background:#fff0f2;border-color:#d94b60}
.option:disabled{cursor:default}
.feedback{display:none;margin-top:20px;padding:16px;border-radius:14px;background:#f4f5fa;line-height:1.7}
.feedback.show{display:block}
button.next,.restart{background:#6262db;color:white;border:0;border-radius:12px;padding:14px 22px;font-weight:bold;cursor:pointer}
.actions{text-align:right;margin-top:22px}
.hidden{display:none}
.result{text-align:center}
.score{font-size:45px;color:#6262db;font-weight:bold;margin:20px}
footer{text-align:center;color:#999;font-size:12px;margin:20px}
@media(max-width:480px){.card{padding:22px}.question{font-size:19px}}
</style>
</head>
<body>
<div class="container">
<header>
<span class="tag">KOREAN IDIOM QUIZ</span>
<h1>사자성어 퀴즈</h1>
<p class="subtitle">사자성어의 의미를 알고 있는지 확인해 보세요!</p>
</header>

<div class="card" id="quiz">
<div class="meta">
<span id="count">문제 1 / 10</span>
<span id="scoreLabel">점수 0점</span>
</div>
<div class="progress"><div class="bar" id="bar"></div></div>
<h2 class="question" id="question"></h2>
<div class="options" id="options"></div>
<div class="feedback" id="feedback"></div>
<div class="actions">
<button class="next hidden" id="next">다음 문제 →</button>
</div>
</div>

<div class="card result hidden" id="result">
<h2>🎉 퀴즈 완료!</h2>
<div class="score" id="finalScore"></div>
<p id="message"></p>
<button class="restart" onclick="restart()">다시 풀기 ↻</button>
</div>
<footer>사자성어를 익히며 한국어 실력을 키워 보세요.</footer>
</div>

<script>
const data=[
{q:"겉과 속이 다르다는 뜻의 사자성어는?",o:["표리부동","상부상조","유유상종","동고동락"],a:0,e:"표리부동(表裏不同): 겉으로 드러나는 태도와 속마음이 서로 다르다는 뜻입니다."},
{q:"작은 이익을 탐하다가 큰 손해를 본다는 뜻은?",o:["전화위복","소탐대실","과유불급","다다익선"],a:1,e:"소탐대실(小貪大失): 작은 것을 탐하다가 큰 것을 잃는다는 뜻입니다."},
{q:"서로 돕고 협력한다는 뜻의 사자성어는?",o:["각자도생","유유상종","상부상조","용두사미"],a:2,e:"상부상조(相扶相助): 서로 돕고 의지한다는 뜻입니다."},
{q:"시작은 좋지만 끝이 좋지 않다는 뜻은?",o:["용두사미","금상첨화","전화위복","역지사지"],a:0,e:"용두사미(龍頭蛇尾): 시작은 거창하지만 끝은 보잘것없다는 뜻입니다."},
{q:"다른 사람의 경험에서 교훈을 얻는다는 뜻은?",o:["타산지석","일석이조","백문불여일견","새옹지마"],a:0,e:"타산지석(他山之石): 다른 사람의 언행에서도 자신의 발전을 위한 교훈을 얻을 수 있다는 뜻입니다."},
{q:"좋은 일에 좋은 일이 더해진다는 뜻은?",o:["설상가상","금상첨화","전화위복","동문서답"],a:1,e:"금상첨화(錦上添花): 비단 위에 꽃을 더한다는 뜻으로, 좋은 일에 좋은 일이 더해짐을 의미합니다."},
{q:"지나친 것은 모자란 것만 못하다는 뜻은?",o:["과유불급","다다익선","대기만성","일취월장"],a:0,e:"과유불급(過猶不及): 지나친 것은 오히려 부족한 것과 같다는 뜻입니다."},
{q:"같은 처지에 있는 사람끼리 서로 이해한다는 뜻은?",o:["이심전심","동병상련","역지사지","일심동체"],a:1,e:"동병상련(同病相憐): 같은 어려움을 겪는 사람끼리 서로 이해하고 동정한다는 뜻입니다."},
{q:"입장을 바꾸어 상대방의 처지에서 생각한다는 뜻은?",o:["역지사지","표리부동","유비무환","자업자득"],a:0,e:"역지사지(易地思之): 상대방의 입장에서 생각해 본다는 뜻입니다."},
{q:"미리 준비하면 걱정할 일이 없다는 뜻은?",o:["새옹지마","유비무환","작심삼일","일석이조"],a:1,e:"유비무환(有備無患): 준비가 되어 있으면 근심이나 걱정이 없다는 뜻입니다."}
];

let current=0,score=0,answered=false;
const question=document.getElementById("question");
const options=document.getElementById("options");
const feedback=document.getElementById("feedback");
const next=document.getElementById("next");

function render(){
answered=false;
let item=data[current];
document.getElementById("count").textContent=`문제 ${current+1} / ${data.length}`;
document.getElementById("scoreLabel").textContent=`점수 ${score*10}점`;
document.getElementById("bar").style.width=`${current/data.length*100}%`;
question.textContent=item.q;
options.innerHTML="";
feedback.className="feedback";
next.classList.add("hidden");
next.textContent=current===data.length-1?"결과 보기 →":"다음 문제 →";
item.o.forEach((text,i)=>{
let btn=document.createElement("button");
btn.className="option";
btn.textContent="ABCD"[i]+". "+text;
btn.onclick=()=>answer(i);
options.appendChild(btn);
});
}

function answer(selected){
if(answered)return;
answered=true;
let item=data[current];
let buttons=options.querySelectorAll("button");
buttons.forEach(b=>b.disabled=true);
if(selected===item.a){
score++;
buttons[selected].classList.add("correct");
feedback.innerHTML="<b>🎉 정답입니다!</b><br>"+item.e;
}else{
buttons[selected].classList.add("wrong");
buttons[item.a].classList.add("correct");
feedback.innerHTML="<b>아쉽지만 오답이에요.</b><br>정답: "+item.o[item.a]+"<br>"+item.e;
}
document.getElementById("scoreLabel").textContent=`점수 ${score*10}점`;
feedback.classList.add("show");
next.classList.remove("hidden");
}

next.onclick=()=>{
current++;
if(current<data.length)render();
else finish();
};

function finish(){
document.getElementById("quiz").classList.add("hidden");
document.getElementById("result").classList.remove("hidden");
document.getElementById("bar").style.width="100%";
document.getElementById("finalScore").textContent=`${score} / ${data.length} (${score*10}점)`;
document.getElementById("message").textContent=
score===10?"완벽해요! 사자성어 실력이 훌륭하네요!":
score>=6?"잘했어요! 조금만 더 공부하면 완벽해질 거예요.":"해설을 읽고 다시 도전해 보세요!";
}

function restart(){
current=0;score=0;
document.getElementById("result").classList.add("hidden");
document.getElementById("quiz").classList.remove("hidden");
render();
}
render();
</script>
</body>
</html>
EOF

git init
git add index.html
git commit -m "Add saja quiz web app"
git branch -M main
git remote add origin https://github.com/habella2310-glitch/-.git
git push -u origin main
