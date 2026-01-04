<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BanglaSteps - Day 1</title>
<style>
body{
  margin:0;
  font-family:Segoe UI, Arial;
  background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
  color:#fff;
}
#app{max-width:480px;margin:auto;padding:18px}
h1{text-align:center;margin:10px 0}
.card{
  background:#111;
  border-radius:18px;
  padding:20px;
  box-shadow:0 12px 35px rgba(0,0,0,0.5);
}
.day{
  background:#1f2a38;
  padding:15px;
  border-radius:14px;
  margin:12px 0;
  cursor:pointer;
  transition:0.3s;
}
.day:hover{background:#2e4057}
.locked{
  opacity:0.4;
  pointer-events:none;
}
.big{text-align:center;font-size:80px}
.sub{text-align:center;color:#f1c40f}
.desc{text-align:center;color:#ddd;margin-top:5px}
.example{
  background:#1d2633;
  padding:12px;
  border-radius:12px;
  margin-top:10px;
}
button{
  width:100%;
  padding:14px;
  margin-top:10px;
  border:none;
  border-radius:12px;
  font-size:16px;
  cursor:pointer;
}
.sound{background:#f1c40f;color:#000}
.option{background:#2d3550;color:#fff;margin-top:5px}
.correct{background:#2ecc71!important}
.wrong{background:#e74c3c!important}
.primary{background:#3498db;color:#fff}
.back{background:#555;color:white}
footer{text-align:center;font-size:12px;color:#aaa;margin-top:10px}
</style>
</head>
<body>
<div id="app">

<!-- HOME SCREEN -->
<div id="home">
  <h1>BanglaSteps</h1>
  <p style="text-align:center;color:#ccc">Day 1: Learn Bengali Alphabets step by step (English Guided + Quiz)</p>
  <div class="card">
    <div class="day" onclick="startDay()">📘 Start Day 1</div>
  </div>
</div>

<!-- LESSON SCREEN -->
<div id="lesson" style="display:none">
  <div class="card">
    <h2 id="dayTitle">Day 1 Learning</h2>
    <div class="big" id="letter"></div>
    <div class="sub" id="pron"></div>
    <div class="desc" id="desc"></div>
    <div class="example" id="example"></div>
    <button class="sound" onclick="speak()">🔊 Hear Pronunciation</button>
    <div id="quiz"></div>
    <button class="primary" onclick="next()">Next ➡️</button>
    <button class="back" onclick="back()">⬅ Back to Home</button>
  </div>
</div>

<footer>
  Created by <b>Spandan Das</b>
</footer>

<script>
// Full Day 1 sequence (Vowels + consonants + special letters) por por
const letters=[
{l:"অ",p:"Aw",d:"First Bengali vowel",e:"অজগর — Python snake"},
{l:"আ",p:"Aa",d:"Long vowel",e:"আম — Mango"},
{l:"ই",p:"Ee",d:"Short ee",e:"ইঁদুর — Mouse"},
{l:"ঈ",p:"Eee",d:"Long ee",e:"ঈগল — Eagle"},
{l:"উ",p:"Oo",d:"Short oo",e:"উট — Camel"},
{l:"ঊ",p:"Ooo",d:"Long oo",e:"ঊষা — Dawn"},
{l:"ঋ",p:"Ri",d:"Special vowel",e:"ঋষি — Sage"},
{l:"এ",p:"Eh",d:"E sound",e:"এক — One"},
{l:"ঐ",p:"Oi",d:"Oi sound",e:"ঐক্য — Unity"},
{l:"ও",p:"O",d:"O sound",e:"ওল — Yam"},
{l:"ঔ",p:"Ou",d:"Ou sound",e:"ঔষধ — Medicine"},

// Consonants por por
{l:"ক",p:"Ka",d:"Consonant K",e:"কলম — Pen"},
{l:"খ",p:"Kha",d:"Aspirated K",e:"খাতা — Notebook"},
{l:"গ",p:"Ga",d:"Hard G",e:"গাছ — Tree"},
{l:"ঘ",p:"Gha",d:"Aspirated G",e:"ঘর — Room"},
{l:"ঙ",p:"Ng",d:"Ng sound",e:"কঙ্গনা — Bracelet"},

{l:"চ",p:"Cha",d:"Consonant C",e:"চামচ — Spoon"},
{l:"ছ",p:"Chha",d:"Aspirated C",e:"ছাতা — Umbrella"},
{l:"জ",p:"Ja",d:"Consonant J",e:"জল — Water"},
{l:"ঝ",p:"Jha",d:"Aspirated J",e:"ঝরনা — Waterfall"},
{l:"ঞ",p:"Nya",d:"Nasal sound",e:"ঞাণ — Knowledge"},

{l:"ট",p:"Ta",d:"Hard T",e:"টেবিল — Table"},
{l:"ঠ",p:"Tha",d:"Aspirated T",e:"ঠাকুর — Teacher"},
{l:"ড",p:"Da",d:"Hard D",e:"ডানা — Wing"},
{l:"ঢ",p:"Dha",d:"Aspirated D",e:"ঢাক — Drum"},
{l:"ণ",p:"Na",d:"Retroflex N",e:"পিণ্ড — Body"},

{l:"ত",p:"Ta",d:"Dental T",e:"তরী — Boat"},
{l:"থ",p:"Tha",d:"Aspirated T",e:"থালা — Plate"},
{l:"দ",p:"Da",d:"Dental D",e:"দরজা — Door"},
{l:"ধ",p:"Dha",d:"Aspirated D",e:"ধন — Wealth"},
{l:"ন",p:"Na",d:"Dental N",e:"নদী — River"},

{l:"প",p:"Pa",d:"Consonant P",e:"পান — Drink"},
{l:"ফ",p:"Pha",d:"Aspirated P",e:"ফল — Fruit"},
{l:"ব",p:"Ba",d:"Consonant B",e:"বই — Book"},
{l:"ভ",p:"Bha",d:"Aspirated B",e:"ভাত — Rice"},
{l:"ম",p:"Ma",d:"Consonant M",e:"মাটি — Soil"},

{l:"য",p:"Ya",d:"Consonant Y",e:"যান — Vehicle"},
{l:"র",p:"Ra",d:"Consonant R",e:"রান্না — Cooking"},
{l:"ল",p:"La",d:"Consonant L",e:"লবণ — Salt"},

{l:"শ",p:"Sha",d:"Consonant Sh",e:"শীত — Winter"},
{l:"ষ",p:"Sha",d:"Retroflex Sh",e:"ষট — Six"},
{l:"স",p:"Sa",d:"Consonant S",e:"সাপ — Snake"},
{l:"হ",p:"Ha",d:"Consonant H",e:"হাত — Hand"},

{l:"ড়",p:"Rha",d:"Special R",e:"গড় — Wall"},
{l:"ঢ়",p:"Rhha",d:"Aspirated R",e:"ঢড় — Drum"},
{l:"য়",p:"Ya",d:"Special Y",e:"ময় — Liquor"}
];

let index=0,canNext=false;
const letter=document.getElementById("letter");
const pron=document.getElementById("pron");
const desc=document.getElementById("desc");
const example=document.getElementById("example");
const quiz=document.getElementById("quiz");

function startDay(){
  document.getElementById("home").style.display="none";
  document.getElementById("lesson").style.display="block";
  load();
}

function load(){
  const l=letters[index];
  letter.innerText=l.l;
  pron.innerText="Pronounced: "+l.p;
  desc.innerText=l.d;
  example.innerHTML="<b>Example:</b> "+l.e;
  quiz.innerHTML="";
  canNext=false;

  // Generate MCQ options
  let options=[l.l];
  while(options.length<3){
    let rnd=letters[Math.floor(Math.random()*letters.length)].l;
    if(!options.includes(rnd)) options.push(rnd);
  }
  options.sort(()=>Math.random()-0.5);
  options.forEach(o=>{
    let b=document.createElement("button");
    b.className="option";
    b.innerText=o;
    b.onclick=()=>check(b,o,l.l);
    quiz.appendChild(b);
  });
}

function check(btn,val,ans){
  document.querySelectorAll(".option").forEach(o=>o.onclick=null);
  if(val===ans){btn.classList.add("correct");canNext=true;}
  else{btn.classList.add("wrong");}
}

function next(){
  if(!canNext){alert("✔ Answer correctly to continue");return;}
  index++;
  if(index>=letters.length){alert("🎉 Day 1 Completed!");index=0;}
  load();
}

function speak(){
  let u=new SpeechSynthesisUtterance(letters[index].l);
  u.lang="bn-IN";
  speechSynthesis.speak(u);
}

function back(){
  document.getElementById("lesson").style.display="none";
  document.getElementById("home").style.display="block";
}
</script>

</body>
</html># Learn-Bengali-By-Spandan-
