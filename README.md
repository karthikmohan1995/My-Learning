<!DOCTYPE html>
<html lang="ta">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>கற்போம்: இந்தி + ஆங்கிலம்</title>
<meta name="claude:search" content="A teacher-style game app for a Tamil speaker learning Hindi from zero and English from a tested starting level. Placement test, step-by-step daily classes with pictures and sound, games, a weekly test, an AI conversation partner, and a daily progress report saying what improved and what to work on. Progress is saved. Similar to Duolingo.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Tiro+Devanagari+Hindi&family=Mukta+Malar:wght@400;600;800&display=swap">
<style>
:root{--bg:#f2f4fa;--surface:#fff;--ink:#1d2550;--mute:#5d668f;--line:#d5daee;--accent:#2f4bd0;--on:#fff;--good:#1c7a52;--bad:#b3322f;--hi:#ffd45e;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#141a38;--surface:#1e2650;--ink:#eef0fb;--mute:#a4abd4;--line:#34407a;--accent:#8fa2ff;--on:#101636;--good:#5fd09a;--bad:#ff8b86;--hi:#e3b93b;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#141a38;--surface:#1e2650;--ink:#eef0fb;--mute:#a4abd4;--line:#34407a;--accent:#8fa2ff;--on:#101636;--good:#5fd09a;--bad:#ff8b86;--hi:#e3b93b;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Mukta Malar",system-ui,sans-serif;font-size:17px;line-height:1.5}
.dv{font-family:"Tiro Devanagari Hindi",serif}
main{max-width:600px;margin:0 auto;padding:16px 16px 40px}
h1{font-size:1.35rem;margin:0 0 10px;font-weight:800}
.sub{color:var(--mute);margin:0}
button{font:inherit}button:focus-visible,input:focus-visible{outline:3px solid var(--hi);outline-offset:2px}
nav{display:flex;gap:4px;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:4px;margin-bottom:16px}
nav button{flex:1;border:0;background:none;color:var(--mute);font-weight:600;padding:9px 2px;border-radius:9px;cursor:pointer}
nav button[aria-selected="true"]{background:var(--accent);color:var(--on)}
.tiles{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.tile{border:0;border-radius:22px;padding:24px 10px;color:#fff;cursor:pointer;display:flex;flex-direction:column;gap:6px;align-items:center;justify-content:center;min-height:220px;font-size:.92rem}
.tile.hi{background:#c2500f}.tile.en{background:#2f4bd0}.tile b{font-size:1.45rem}.glyph{font-size:4rem;line-height:1}
.back{border:1.5px solid var(--accent);background:var(--surface);color:var(--accent);font-weight:800;cursor:pointer;padding:6px 14px;border-radius:20px;margin-bottom:12px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:14px}
.st{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:8px;text-align:center}.st b{display:block;font-size:1.25rem}.st span{color:var(--mute);font-size:.85rem}
.box{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:14px;margin-bottom:12px}
.meter{height:12px;background:var(--line);border-radius:8px;overflow:hidden;margin:8px 0}.meter i{display:block;height:100%;background:var(--good)}
.btn{width:100%;border:0;background:var(--accent);color:var(--on);font-weight:800;font-size:1.1rem;border-radius:12px;padding:14px;cursor:pointer;margin-top:6px}
.btn.alt{background:var(--surface);color:var(--accent);border:2px solid var(--accent)}.btn.bad{background:var(--bad);color:var(--bg)}.btn.ok{background:var(--good);color:var(--bg)}
.top{display:flex;align-items:center;gap:12px;margin-bottom:14px}.prog{flex:1;height:12px;background:var(--line);border-radius:8px;overflow:hidden}.prog i{display:block;height:100%;background:var(--good)}
.xb{border:0;background:none;color:var(--accent);font-size:1rem;font-weight:800;cursor:pointer}
.tag{display:inline-block;border:1.5px solid;border-radius:20px;padding:0 12px;font-weight:600;margin-bottom:10px}.th{color:#c2500f}.te{color:var(--accent)}
.card{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:20px 16px;text-align:center;margin-bottom:14px}
.em{font-size:4.2rem;line-height:1.1}.big{font-size:2rem;line-height:1.4}.r{color:var(--accent);font-weight:600}.ta{font-size:1.25rem}.card hr{border:0;border-top:1px solid var(--line);margin:14px 0}
.opts{display:grid;gap:10px}
.opt{border:2px solid var(--line);background:var(--surface);color:var(--ink);border-radius:12px;padding:13px 14px;text-align:left;cursor:pointer;font-size:1.05rem}
.opt.ok{border-color:var(--good);background:var(--good);color:var(--bg)}.opt.no{border-color:var(--bad);background:var(--bad);color:var(--bg)}
.line{min-height:56px;border-bottom:2px solid var(--line);display:flex;gap:8px;flex-wrap:wrap;padding:8px 0;margin-bottom:14px}
.w{border:2px solid var(--line);background:var(--surface);color:var(--ink);border-radius:10px;padding:6px 12px;cursor:pointer;font-size:1.1rem}.w.u{opacity:.25}
.bank{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}
.fb{border-radius:12px;padding:12px 14px;margin-top:14px}.fb.g{background:color-mix(in srgb,var(--good) 18%,var(--surface));border:2px solid var(--good)}.fb.b{background:color-mix(in srgb,var(--bad) 18%,var(--surface));border:2px solid var(--bad)}
.say{border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:50%;width:44px;height:44px;font-size:1.1rem;cursor:pointer;flex:none}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.row{background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:10px 14px;margin-bottom:8px;display:flex;gap:12px;align-items:center}.row .tx{flex:1;min-width:0}.row .st2{font-size:1.4rem;width:30px;text-align:center}
.chip{border:1px solid var(--line);background:var(--surface);color:var(--accent);border-radius:20px;padding:3px 14px;cursor:pointer;font-weight:600}.chip[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:var(--on)}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
.bars{display:flex;gap:8px;align-items:flex-end;height:90px;margin:8px 0}.bars div{flex:1;text-align:center;font-size:.8rem;color:var(--mute)}.bars i{display:block;background:var(--good);border-radius:6px 6px 0 0;min-height:3px}
.ln{padding:6px 0;border-bottom:1px solid var(--line)}.ln:last-child{border:0}
.msg{border-radius:12px;padding:10px 12px;margin-bottom:8px;white-space:pre-wrap}.msg.user{background:var(--accent);color:var(--on);margin-left:36px}.msg.assistant{background:var(--surface);border:1px solid var(--line);margin-right:12px}.msg .say{margin-top:6px;display:block}
.inp{flex:1;min-width:0;border:2px solid var(--line);border-radius:12px;padding:10px;font:inherit;background:var(--surface);color:var(--ink)}
.note{color:var(--mute);font-size:.9rem;margin-top:22px}.reset{background:none;border:0;color:var(--mute);text-decoration:underline;cursor:pointer;padding:0}
</style>
</head>
<body>
<main>
<h1>கற்போம்: இந்தி + ஆங்கிலம்</h1>
<nav role="tablist" id="tabs"></nav>
<section id="view"></section>
<p class="note" id="note">உங்கள் முன்னேற்றம் தானாகச் சேமிக்கப்படுகிறது. <button class="reset" id="reset">முன்னேற்றத்தை அழி</button></p>
</main>
<script>
const U={hi:[
["வணக்கம்",`🙏|नमस्ते|namaste|வணக்கம்
😊|धन्यवाद|dhanyavaad|நன்றி
🤲|कृपया|kripya|தயவு செய்து
✅|हाँ|haan|ஆம்
❌|नहीं|nahin|இல்லை
👋|फिर मिलेंगे|phir milenge|மீண்டும் சந்திப்போம்`],
["குடும்பம்",`👩|माँ|maa|அம்மா
👨|पिता|pitaa|அப்பா
👦|भाई|bhai|சகோதரன்
👧|बहन|bahan|சகோதரி
🏠|घर|ghar|வீடு
🧑‍🤝‍🧑|दोस्त|dost|நண்பர்`],
["உணவு",`💧|पानी|paani|தண்ணீர்
🍵|चाय|chai|தேநீர்
🥛|दूध|doodh|பால்
🍚|खाना|khaana|உணவு
🚰|मुझे पानी चाहिए|mujhe paani chahiye|எனக்குத் தண்ணீர் வேண்டும்
🍽️|मुझे भूख लगी है|mujhe bhookh lagi hai|எனக்குப் பசிக்கிறது`],
["எண்கள்",`1️⃣|एक|ek|ஒன்று
2️⃣|दो|do|இரண்டு
3️⃣|तीन|teen|மூன்று
4️⃣|चार|chaar|நான்கு
5️⃣|पाँच|paanch|ஐந்து
🔟|दस|das|பத்து`],
["அறிமுகம்",`📛|आपका नाम क्या है?|aapka naam kya hai?|உங்கள் பெயர் என்ன?
🙋|मेरा नाम राज है|mera naam raj hai|என் பெயர் ராஜ்
💬|आप कैसे हैं?|aap kaise hain?|நீங்கள் எப்படி இருக்கிறீர்கள்?
👍|मैं ठीक हूँ|main theek hoon|நான் நலம்
🗣️|मैं तमिल बोलता हूँ|main tamil bolta hoon|நான் தமிழ் பேசுவேன்
❓|मुझे समझ नहीं आया|mujhe samajh nahin aaya|எனக்குப் புரியவில்லை`],
["வெளியே",`💰|यह कितने का है?|yah kitne ka hai?|இது எவ்வளவு?
🚌|बस स्टैंड कहाँ है?|bas stand kahaan hai?|பேருந்து நிலையம் எங்கே?
⏰|कितने बजे हैं?|kitne baje hain?|மணி என்ன?
🐢|धीरे बोलिए|dheere boliye|மெதுவாகப் பேசுங்கள்
🆘|क्या आप मदद कर सकते हैं?|kya aap madad kar sakte hain?|உதவ முடியுமா?
🌙|शुभ रात्रि|shubh raatri|இனிய இரவு`]],
en:[
["அடிப்படை சொற்கள்",`💧|Water|வாட்டர்|தண்ணீர்
🍚|Food|ஃபுட்|உணவு
🏠|House|ஹவுஸ்|வீடு
👩|Mother|மதர்|அம்மா
🧑‍🤝‍🧑|Friend|ஃப்ரெண்ட்|நண்பர்
🚌|Bus|பஸ்|பேருந்து`],
["எளிய சொற்றொடர்கள்",`😊|Thank you|தேங்க் யூ|நன்றி
🌅|Good morning|குட் மார்னிங்|காலை வணக்கம்
🤲|Please|ப்ளீஸ்|தயவு செய்து
🙇|Sorry|சாரி|மன்னிக்கவும்
🙋|Excuse me|எக்ஸ்கியூஸ் மீ|மன்னிக்கவும் (கவனம் ஈர்க்க)
🌙|Good night|குட் நைட்|இனிய இரவு`],
["அறிமுகம்",`💬|How are you?|ஹவ் ஆர் யூ?|நீங்கள் எப்படி இருக்கிறீர்கள்?
👍|I am fine|ஐ ஆம் ஃபைன்|நான் நலம்
📛|What is your name?|வாட் இஸ் யுவர் நேம்?|உங்கள் பெயர் என்ன?
🙋|My name is Raj|மை நேம் இஸ் ராஜ்|என் பெயர் ராஜ்
🤝|Nice to meet you|நைஸ் டு மீட் யூ|உங்களைச் சந்தித்ததில் மகிழ்ச்சி
🌍|Where are you from?|வேர் ஆர் யூ ஃப்ரம்?|நீங்கள் எங்கிருந்து வருகிறீர்கள்?`],
["அன்றாடத் தேவைகள்",`🚰|I need water|ஐ நீட் வாட்டர்|எனக்குத் தண்ணீர் வேண்டும்
🍽️|I am hungry|ஐ ஆம் ஹங்க்ரி|எனக்குப் பசிக்கிறது
💰|How much is this?|ஹவ் மச் இஸ் திஸ்?|இது எவ்வளவு?
🚌|Where is the bus stand?|வேர் இஸ் தி பஸ் ஸ்டாண்ட்?|பேருந்து நிலையம் எங்கே?
⏰|What time is it?|வாட் டைம் இஸ் இட்?|மணி என்ன?
🆘|Can you help me?|கேன் யூ ஹெல்ப் மீ?|எனக்கு உதவ முடியுமா?`],
["புரிந்துகொள்ளுதல்",`❓|I don’t understand|ஐ டோன்ட் அண்டர்ஸ்டாண்ட்|எனக்குப் புரியவில்லை
🐢|Please speak slowly|ப்ளீஸ் ஸ்பீக் ஸ்லோலி|மெதுவாகப் பேசுங்கள்
🔁|Can you repeat that?|கேன் யூ ரிபீட் தட்?|மீண்டும் சொல்ல முடியுமா?
📚|I am learning English|ஐ ஆம் லர்னிங் இங்கிலிஷ்|நான் ஆங்கிலம் கற்கிறேன்
👋|See you tomorrow|சீ யூ டுமாரோ|நாளை சந்திப்போம்
🗣️|Please say it again|ப்ளீஸ் சே இட் அகெய்ன்|தயவு செய்து மீண்டும் சொல்லுங்கள்`],
["வேலை",`🏃|I am running late|ஐ ஆம் ரன்னிங் லேட்|நான் தாமதமாகிறேன்
📅|I have a meeting|ஐ ஹேவ் ஆ மீட்டிங்|எனக்கு ஒரு மீட்டிங் உள்ளது
📞|I will call you later|ஐ வில் கால் யூ லேட்டர்|நான் பிறகு அழைக்கிறேன்
📧|Could you send me an email?|குட் யூ சென்ட் மீ அன் ஈமெயில்?|எனக்கு ஒரு மின்னஞ்சல் அனுப்ப முடியுமா?
🤝|I agree|ஐ அக்ரீ|நான் ஒப்புக்கொள்கிறேன்
🤔|Let me think|லெட் மீ திங்க்|நான் யோசிக்கிறேன்`]]};
const PT=`Water|தண்ணீர்|நெருப்பு|வீடு
Mother|அம்மா|அப்பா|நண்பர்
Thank you|நன்றி|மன்னிக்கவும்|வணக்கம்
How are you?|நீங்கள் எப்படி இருக்கிறீர்கள்?|உங்கள் பெயர் என்ன?|நீங்கள் எங்கே போகிறீர்கள்?
I am hungry|எனக்குப் பசிக்கிறது|நான் களைப்பாக இருக்கிறேன்|நான் மகிழ்ச்சியாக இருக்கிறேன்
Where is the bus stand?|பேருந்து நிலையம் எங்கே?|ரயில் நிலையம் எங்கே?|கடை எங்கே?
I am going to work|நான் வேலைக்குப் போகிறேன்|நான் வேலை செய்தேன்|நான் வேலை செய்வேன்
Could you help me?|எனக்கு உதவ முடியுமா?|என்னை விடுங்கள்|எனக்குத் தெரியும்
I have been waiting for an hour|நான் ஒரு மணி நேரமாகக் காத்திருக்கிறேன்|நான் ஒரு மணிக்கு வந்தேன்|நான் ஒரு மணிக்குப் போவேன்
I would like to book a table|நான் ஒரு மேசையை முன்பதிவு செய்ய விரும்புகிறேன்|நான் ஒரு புத்தகம் வாங்க விரும்புகிறேன்|நான் ஒரு மேசை செய்தேன்`.split("\n");
const ITEMS=[];
Object.entries(U).forEach(([l,us])=>us.forEach(([nm,s],u)=>s.split("\n").forEach((r,j)=>{const p=r.split("|");ITEMS.push({id:l+u+"_"+j,l,u,nm,e:p[0],t:p[1],r:p[2],ta:p[3],k:p[1].split(" ").length>1?"s":"w"})})));
const INT=[0,1,3,7,14,30],PR=["சூப்பர்!","அருமை!","சரி!","கலக்கிட்ட!"];
const pad=n=>String(n).padStart(2,"0"),key=d=>d.getFullYear()+"-"+pad(d.getMonth()+1)+"-"+pad(d.getDate()),today=()=>key(new Date());
const addDays=(k,n)=>{const[y,m,d]=k.split("-").map(Number);return key(new Date(y,m-1,d+n))};
let S={cards:{},log:{},L:{hi:{done:{},pl:null,d0:null,wk:[]},en:{done:{},pl:null,d0:null,wk:[]}},xp:{hi:0,en:0},t:0};
try{const s=localStorage.getItem("kath-v5");if(s)S=Object.assign(S,JSON.parse(s))}catch(e){}
let dbDoc=null,dbReady=false,dbT;
function save(){S.t=Date.now();try{localStorage.setItem("kath-v5",JSON.stringify(S))}catch(e){}
 if(dbReady&&dbDoc){clearTimeout(dbT);dbT=setTimeout(()=>{try{dbDoc.set({json:JSON.stringify(S),t:S.t}).catch(()=>{})}catch(e){}},1500)}}
const $=s=>document.querySelector(s),v=$("#view"),sh=a=>[...a].sort(()=>Math.random()-.5);
let LG=null,tab="home",P=null,ac;
const LS=()=>S.L[LG],of=l=>ITEMS.filter(x=>x.l===(l||LG)),dy=(k,l)=>(S.log[(l||LG)+k]||{}).n||0;
const known=l=>of(l).filter(x=>(S.cards[x.id]||{box:0}).box>=3).length;
const due=()=>of().filter(x=>S.cards[x.id]&&S.cards[x.id].due<=today());
const curUnit=()=>{for(let u=0;u<6;u++)if(!LS().done[u])return u;return 6};
function streak(l){let k=today(),n=0;if(!dy(k,l))k=addDays(k,-1);while(dy(k,l)>0){n++;k=addDays(k,-1)}return n}
function say(x){try{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(x.t);u.lang=x.l==="hi"?"hi-IN":"en-IN";u.rate=.85;speechSynthesis.speak(u)}catch(e){}}
function beep(ok){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.connect(g);g.connect(ac.destination);o.frequency.value=ok?660:200;g.gain.value=.07;o.start();o.stop(ac.currentTime+.12)}catch(e){}}
function glog(){const k=LG+today();return S.log[k]||(S.log[k]={n:0,ok:0,s:0,w:{},u:{}})}
function tick(){const g=glog(),now=Date.now();g.s+=Math.min(90,(now-(P.lt||now))/1000);P.lt=now}
function tabs(){$("#tabs").innerHTML=[["home","வகுப்பு"],["rep","அறிக்கை"],["talk","பேசு"]].map(([k,n])=>`<button role="tab" data-t="${k}" aria-selected="${tab===k}">${n}</button>`).join("");$("#tabs").style.display=P||!LG?"none":"flex";$("#note").style.display=P?"none":"block"}
function mhome(){
 const t=l=>{const n=Object.keys(S.L[l].done).length;return `<button class="tile ${l}" data-l="${l}"><span class="glyph ${l==="hi"?"dv":""}">${l==="hi"?"अ":"A"}</span><b>${l==="hi"?"हिन्दी":"English"}</b><span>வகுப்பு ${n}/6 · 🔥 ${streak(l)}</span><span>📚 ${known(l)} தெரியும் · ⭐ ${S.xp[l]}</span></button>`};
 v.innerHTML=`<p class="sub" style="margin-bottom:12px">எதைக் கற்கப் போகிறீர்கள்?</p><div class="tiles">${t("hi")}${t("en")}</div>`;
 v.querySelectorAll(".tile").forEach(b=>b.onclick=()=>{location.hash=b.dataset.l==="hi"?"hindi":"english";LG=b.dataset.l;tab="home";show()});
}
function lhome(){
 const L=LS(),hi=LG==="hi";
 if(!hi&&!L.pl){v.innerHTML=`<div class="card"><div class="em">📝</div><b>முதலில் உங்கள் ஆங்கில நிலையைச் சோதிப்போம்</b><p class="sub">10 எளிய கேள்விகள். தெரிந்ததைத் தவிர்த்து, உங்களுக்குப் பொருத்தமான வகுப்பிலிருந்து தொடங்குவோம்.</p></div><button class="btn" id="pt">சோதனை தொடங்கு</button><p style="text-align:center"><button class="reset" id="skip">தவிர்த்து முதலிலிருந்து தொடங்கு</button></p>`;$("#pt").onclick=place;$("#skip").onclick=()=>{L.pl={s:0,n:0};L.d0=today();save();show()};return}
 if(!L.d0){L.d0=today();save()}
 let day=1,k=L.d0;while(k<today()){k=addDays(k,1);day++}
 const cu=curUnit(),dn=Object.keys(L.done).length,dd=due().length,names=U[LG];
 let h=`<div class="stats"><div class="st"><b>📅 ${Math.min(day,7)}/7</b><span>நாள்</span></div><div class="st"><b>🔥 ${streak()}</b><span>தொடர்</span></div><div class="st"><b>⭐ ${S.xp[LG]}</b><span>${known()}/${of().length} தெரியும்</span></div></div>`;
 if(cu<6)h+=`<div class="box"><b>இன்றைய வகுப்பு: ${names[cu][0]}</b><p class="sub">முதலில் கற்றுக்கொடுப்பேன், பிறகு விளையாட்டு. 70% சரி என்றால் அடுத்த வகுப்பு திறக்கும்.</p><button class="btn" data-u="${cu}">வகுப்பு தொடங்கு</button></div>`;
 else h+=`<div class="box"><b>🎉 6 வகுப்புகளும் முடிந்தன!</b><p class="sub">மீள்பார்வை செய்து பேசிப் பழகுங்கள்.</p></div>`;
 if(dd)h+=`<div class="box"><b>மீள்பார்வை: ${dd} உருப்படிகள்</b><p class="sub">மறப்பதற்குள் மீண்டும் பார்ப்போம்.</p><button class="btn alt" id="rv">மீள்பார்வை செய்</button></div>`;
 if(dn>=3||day>=7)h+=`<div class="box"><b>வாரச் சோதனை</b><p class="sub">${L.wk.length?"கடைசி மதிப்பெண்: "+L.wk[L.wk.length-1].s+"/10":"இதுவரை கற்றதில் 10 கேள்விகள்"}</p><button class="btn alt" id="wk">சோதனை தொடங்கு</button></div>`;
 h+=`<h2 style="font-size:1.05rem;margin:16px 0 8px">வகுப்புகள்</h2>`+names.map((n,u)=>`<div class="row"><span class="st2">${L.done[u]!=null?"✅":u<=cu?"▶️":"🔒"}</span><div class="tx"><b>${n[0]}</b><div class="sub">${L.done[u]!=null?L.done[u]+"%":u<=cu?"திறந்துள்ளது":"பூட்டியுள்ளது"}</div></div>${L.done[u]!=null?`<button class="chip" data-u="${u}">மீண்டும்</button>`:""}</div>`).join("");
 v.innerHTML=h;
 v.querySelectorAll("[data-u]").forEach(b=>b.onclick=()=>cls(+b.dataset.u));
 if($("#rv"))$("#rv").onclick=review;if($("#wk"))$("#wk").onclick=week;
}
const kinds=x=>{const t=["mcq","listen","pic","speak"];if(x.k==="s")t.push("build","build");return t};
const pick=x=>{const t=kinds(x);return t[Math.floor(Math.random()*t.length)]};
function cls(u){
 const it=of().filter(x=>x.u===u),g=it.flatMap(x=>sh(kinds(x)).slice(0,2).map(ty=>({x,ty})));
 P={kind:"class",u,q:[...it.map(x=>({x,ty:"learn"})),...sh(g)],i:0,ok:0,xp:0,combo:0,ft:0,fn:0,lt:Date.now()};ex();
}
function review(){const q=sh(due()).slice(0,10).map(x=>({x,ty:pick(x)}));P={kind:"review",q,i:0,ok:0,xp:0,combo:0,ft:0,fn:0,lt:Date.now()};ex()}
function week(){
 const it=sh(of().filter(x=>S.cards[x.id])).slice(0,10);
 if(it.length<5){v.insertAdjacentHTML("afterbegin",`<p class="fb b">சோதனைக்கு முன் இன்னும் சில வகுப்புகளை முடியுங்கள்.</p>`);return}
 P={kind:"week",q:it.map(x=>({x,ty:"mcq"})),i:0,ok:0,xp:0,combo:0,ft:0,fn:0,lt:Date.now()};ex();
}
const dis=x=>sh(ITEMS.filter(y=>y.l===x.l&&y.k===x.k&&y.id!==x.id)).slice(0,3);
function ex(){
 tabs();const c=P.q[P.i];if(!c)return fin();
 const x=c.x,hi=x.l==="hi",dv=hi?"dv":"";
 let h=`<div class="top"><button class="xb" id="quit">‹ பின்செல்</button><div class="prog"><i style="width:${P.i/P.q.length*100}%"></i></div><span>${P.combo>1?"🔥"+P.combo:""}</span></div><span class="tag ${hi?"th":"te"}">${hi?"हिन्दी":"English"} · ${x.nm}</span>`;
 if(c.ty==="learn"){
  v.innerHTML=h+`<div class="card"><p class="sub">${c.r?"மீண்டும் கவனியுங்கள்":"கேளுங்கள், மூன்று முறை உரக்கச் சொல்லுங்கள்"}</p><div class="em">${x.e}</div><div class="big ${dv}">${x.t}</div><div class="r">${x.r}</div><button class="say" id="sp" aria-label="கேள்">🔊</button><hr><div class="ta">${x.ta}</div></div><button class="btn" id="go">சொன்னேன்</button>`;
  say(x);$("#sp").onclick=()=>say(x);
  $("#go").onclick=()=>{tick();if(!S.cards[x.id])S.cards[x.id]={box:0,due:today()};if(!c.r){S.xp[LG]+=5;P.xp+=5}save();P.i++;ex()};
 }else if(["mcq","listen","pic"].includes(c.ty)){
  const L=c.ty==="listen",pc=c.ty==="pic",o=sh([x,...dis(x)]);
  v.innerHTML=h+`<div class="card">${L?`<p class="sub">கேட்டு, அர்த்தம் தேர்வு செய்யுங்கள்</p><button class="say" id="sp" aria-label="கேள்">🔊</button>`:pc?`<p class="sub">இந்தப் படத்துக்கு எது சரி?</p><div class="em">${x.e}</div>`:`<p class="sub">இது ${hi?"இந்தியில்":"ஆங்கிலத்தில்"} என்ன?</p><div class="ta">${x.ta}</div>`}</div><div class="opts">${o.map(y=>`<button class="opt ${!L?dv:""}" data-id="${y.id}">${L?y.ta:y.t}</button>`).join("")}</div><div id="fb"></div>`;
  if(L){say(x);$("#sp").onclick=()=>say(x)}
  v.querySelectorAll(".opt").forEach(b=>b.onclick=()=>{v.querySelectorAll(".opt").forEach(z=>{z.disabled=true;if(z.dataset.id===x.id)z.classList.add("ok")});const ok=b.dataset.id===x.id;if(!ok)b.classList.add("no");ans(ok)});
 }else if(c.ty==="build"){
  const tk=x.t.split(" "),bank=sh(tk.map((w,i)=>({w,i}))),sel=[];
  const draw=()=>{$("#ln").innerHTML=sel.map(k=>`<button class="w ${dv}" data-r="${k}">${tk[k]}</button>`).join("");$("#bk").innerHTML=bank.map(b=>`<button class="w ${dv} ${sel.includes(b.i)?"u":""}" data-a="${b.i}" ${sel.includes(b.i)?"disabled":""}>${b.w}</button>`).join("");$("#ck").disabled=sel.length!==tk.length;
   v.querySelectorAll("[data-r]").forEach(b=>b.onclick=()=>{sel.splice(sel.indexOf(+b.dataset.r),1);draw()});v.querySelectorAll("[data-a]").forEach(b=>b.onclick=()=>{sel.push(+b.dataset.a);draw()})};
  v.innerHTML=h+`<div class="card"><p class="sub">சரியான வரிசையில் அமையுங்கள்</p><div class="ta">${x.ta}</div></div><div class="line" id="ln"></div><div class="bank" id="bk"></div><button class="btn" id="ck" disabled>சரிபார்</button><div id="fb"></div>`;
  draw();$("#ck").onclick=()=>{const ok=sel.map(k=>tk[k]).join(" ")===x.t;v.querySelectorAll(".w").forEach(z=>z.disabled=true);$("#ck").style.display="none";ans(ok)};
 }else{
  v.innerHTML=h+`<div class="card"><p class="sub">உரக்கச் சொல்லுங்கள்: ${hi?"இந்தியில்":"ஆங்கிலத்தில்"}</p><div class="ta">${x.ta}</div></div><button class="btn" id="sh">பதிலைக் காட்டு</button><div id="fb"></div>`;
  $("#sh").onclick=()=>{say(x);$("#sh").style.display="none";$("#fb").innerHTML=`<div class="card"><div class="big ${dv}">${x.t}</div><div class="r">${x.r}</div></div><div class="two"><button class="btn bad" id="no">மறந்துவிட்டேன்</button><button class="btn ok" id="yes">சொன்னேன்</button></div>`;$("#yes").onclick=()=>ans(true,1);$("#no").onclick=()=>ans(false,1)};
 }
 $("#quit").onclick=()=>{P=null;show()};
}
function ans(ok,skip){
 const c=P.q[P.i],x=c.x,d=S.cards[x.id]||{box:0},g=glog();tick();
 if(!c.r){P.fn++;if(ok)P.ft++}
 g.n++;const uu=g.u[x.u]||(g.u[x.u]={n:0,ok:0});uu.n++;
 if(ok){d.box=Math.min(5,d.box+1);d.due=addDays(today(),INT[d.box]);P.ok++;P.combo++;P.xp+=10;S.xp[LG]+=10;g.ok++;uu.ok++}
 else{d.box=0;d.due=today();P.combo=0;g.w[x.id]=(g.w[x.id]||0)+1;if(P.kind==="class"||P.kind==="review")P.q.push({x,ty:"learn",r:1},{x,ty:pick(x),r:1})}
 S.cards[x.id]=d;save();beep(ok);if(!skip||!ok)say(x);
 $("#fb").innerHTML=`<div class="fb ${ok?"g":"b"}"><b>${ok?PR[Math.floor(Math.random()*PR.length)]+(P.combo>2?" 🔥 "+P.combo:""):"சரியான பதில்:"}</b>${ok?"":`<div class="${x.l==="hi"?"dv":""}" style="font-size:1.2rem">${x.t}</div><div>${x.ta}</div>`}<button class="btn" id="nx">தொடரு</button></div>`;
 $("#nx").focus();$("#nx").onclick=()=>{P.i++;ex()};
}
function fin(){
 const L=LS(),sc=P.fn?Math.round(P.ft/P.fn*100):0;let msg="",nxt="";
 if(P.kind==="class"){
  const pass=sc>=70;
  if(pass){L.done[P.u]=Math.max(L.done[P.u]||0,sc);S.xp[LG]+=20;P.xp+=20;save()}
  msg=pass?`<b>வகுப்பு முடிந்தது! ✅</b><p>முதல் முயற்சியில் சரி: ${sc}%<br>அடுத்த வகுப்பு திறந்தது.</p>`:`<b>இன்னும் ஒரு முறை 💪</b><p>முதல் முயற்சியில் சரி: ${sc}% (70% தேவை).<br>தவறியவை நாளை மீண்டும் வரும். இந்த வகுப்பை மீண்டும் செய்யுங்கள்.</p>`;
  if(pass&&P.u<5)nxt=`<button class="btn" id="nc">அடுத்த வகுப்பு</button>`;
 }else if(P.kind==="week"){
  const s=P.ok;L.wk.push({d:today(),s});save();
  msg=`<b>வாரச் சோதனை: ${s}/10</b><p>${L.pl&&L.pl.n?`தொடக்கச் சோதனை: ${L.pl.s}/${L.pl.n}<br>`:""}அறிக்கை tab-ல் முழு விவரம்.</p>`;
 }else msg=`<b>மீள்பார்வை முடிந்தது</b><p>சரி: ${P.ok}/${P.q.length}</p>`;
 v.innerHTML=`<div class="card"><div class="em">🎉</div>${msg}<p>⭐ +${P.xp} XP · 🔥 ${streak()} நாள்</p></div>${nxt}<button class="btn alt" id="fn">முடிந்தது</button>`;
 if(nxt)$("#nc").onclick=()=>cls(P.u+1);
 $("#fn").onclick=()=>{P=null;tab="rep";show()};
}
function place(){P={kind:"place",i:0,ok:0,q:PT.map(s=>s.split("|"))};pq()}
function pq(){
 const L=LS();tabs();
 if(P.i>=P.q.length){
  const sc=P.ok,s=Math.min(5,Math.floor(sc/2));L.pl={s:sc,n:P.q.length};L.d0=today();
  for(let u=0;u<s;u++){L.done[u]=100;of("en").filter(x=>x.u===u).forEach(x=>S.cards[x.id]={box:3,due:addDays(today(),3)})}
  save();P=null;tabs();
  v.innerHTML=`<div class="card"><div class="em">📝</div><b>உங்கள் மதிப்பெண்: ${sc}/10</b><p>வகுப்பு ${s+1}-லிருந்து தொடங்குகிறோம்.${s?" முந்தைய வகுப்புகள் தெரிந்தவையாகக் குறிக்கப்பட்டன; மீள்பார்வையில் வரும்.":""}</p></div><button class="btn" id="gc">வகுப்புக்குச் செல்</button>`;
  $("#gc").onclick=()=>show();return}
 const q=P.q[P.i],o=sh([q[1],q[2],q[3]]);
 v.innerHTML=`<div class="top"><div class="prog"><i style="width:${P.i/P.q.length*100}%"></i></div><span>${P.i+1}/${P.q.length}</span></div><div class="card"><p class="sub">இதன் அர்த்தம் என்ன?</p><div class="big">${q[0]}</div></div><div class="opts">${o.map((t,i)=>`<button class="opt" data-i="${i}">${t}</button>`).join("")}<button class="opt" data-i="-1">தெரியாது</button></div>`;
 v.querySelectorAll(".opt").forEach(b=>b.onclick=()=>{if(b.textContent===q[1])P.ok++;P.i++;pq()});
}
function rep(){
 const t=today(),g=S.log[LG+t]||{n:0,ok:0,s:0,w:{},u:{}},y=S.log[LG+addDays(t,-1)],L=LS(),acc=o=>o&&o.n?Math.round(o.ok/o.n*100):0;
 const days=[6,5,4,3,2,1,0].map(n=>{const k=addDays(t,-n),o=S.log[LG+k];return{k,n:o?o.n:0,w:o?o.w:{}}}),mx=Math.max(1,...days.map(d=>d.n));
 const W={};days.forEach(d=>{for(const i in d.w)W[i]=(W[i]||0)+d.w[i]});
 const weak=Object.entries(W).sort((a,b)=>b[1]-a[1]).slice(0,4).map(([i])=>ITEMS.find(x=>x.id===i)).filter(Boolean);
 const us=Object.entries(g.u).filter(([,o])=>o.n>=2).map(([u,o])=>({u:+u,a:acc(o)})).sort((a,b)=>b.a-a.a),mins=Math.round(g.s/60),dd=due().length,L1=[];
 if(!g.n)L1.push("இன்று இன்னும் பயிற்சி இல்லை. 10 நிமிடம் போதும்.");
 else{
  if(y&&y.n){const d=acc(g)-acc(y);L1.push(d>0?`📈 நேற்றை விட துல்லியம் ${d}% அதிகம்.`:d<0?`📉 நேற்றை விட ${-d}% குறைவு. மெதுவாகக் கேட்டுச் சொல்லுங்கள்.`:"நேற்றைப் போலவே துல்லியம்.")}
  if(us.length)L1.push(`👍 நன்றாகச் செய்தது: ${U[LG][us[0].u][0]} (${us[0].a}%)`);
  if(mins<10)L1.push(`⏱️ இன்று ${mins} நிமிடம் மட்டும். தினம் 15 நிமிடம் இலக்கு.`);
 }
 if(dd)L1.push(`🔁 மீள்பார்வை ${dd} உள்ளது. இன்றே முடிக்கவும்.`);
 const tot=of().length;
 v.innerHTML=`<div class="box"><b>இன்றைய அறிக்கை</b><div class="stats" style="margin:10px 0 0"><div class="st"><b>${g.n}</b><span>பயிற்சிகள்</span></div><div class="st"><b>${acc(g)}%</b><span>துல்லியம்</span></div><div class="st"><b>${mins} நிமி</b><span>நேரம்</span></div></div></div>
 <div class="box"><b>கடந்த 7 நாட்கள்</b><div class="bars">${days.map(d=>`<div><i style="height:${d.n/mx*70}px"></i>${d.k.slice(8)}</div>`).join("")}</div><p class="sub">📚 ${known()}/${tot} நன்கு தெரியும் · 🔥 ${streak()} நாள் தொடர்</p></div>
 <div class="box"><b>என்ன மேம்பட்டது / என்ன செய்ய வேண்டும்</b>${L1.map(s=>`<div class="ln">${s}</div>`).join("")}${weak.length?`<div class="ln">⚠️ இவற்றை மீண்டும் பாருங்கள்:</div>`+weak.map(x=>`<div class="ln">${x.e} <span class="${x.l==="hi"?"dv":""}">${x.t}</span> = ${x.ta} <button class="say" data-s="${x.id}" style="width:34px;height:34px">🔊</button></div>`).join(""):""}</div>
 <div class="box"><b>வார முன்னேற்றம்</b><p class="sub">${L.pl&&L.pl.n?`தொடக்கச் சோதனை: ${L.pl.s}/${L.pl.n}<br>`:LG==="hi"?"இந்தி: பூஜ்யத்திலிருந்து தொடக்கம்<br>":""}${L.wk.length?L.wk.map(w=>`${w.d}: ${w.s}/10`).join("<br>"):"வாரச் சோதனை இன்னும் எடுக்கவில்லை."}<br>வகுப்புகள் முடிந்தவை: ${Object.keys(L.done).length}/6</p></div>`;
 v.querySelectorAll("[data-s]").forEach(b=>b.onclick=()=>say(ITEMS.find(x=>x.id===b.dataset.s)));
}
let CH={hi:[],en:[]},T="அறிமுகம்",DH;
const TPC={"அறிமுகம்":"meeting someone and introducing yourself","கடையில்":"shopping and asking prices","உணவகத்தில்":"ordering food","பயணம்":"travel and asking directions","வேலை":"work and daily routine"};
function drawLog(){const L=$("#log");if(!L)return;L.innerHTML="";CH[LG].forEach(m=>{const d=document.createElement("div");d.className="msg "+m.role;d.textContent=m.content;if(m.role==="assistant"&&m.content){const b=document.createElement("button");b.className="say";b.textContent="🔊";b.onclick=()=>say({t:m.content.split("\n")[0],l:LG});d.append(b)}L.append(d)})}
async function ask(txt){
 const e=$("#err"),sm=await claude.use("sample");
 if(!sm){e.textContent="இந்த வசதி இங்கே கிடைக்கவில்லை.";return}
 const hi=LG==="hi",h=CH[LG];if(txt)h.push({role:"user",content:txt});
 const kn=of().filter(x=>(S.cards[x.id]||{box:-1}).box>=0).slice(0,25).map(x=>x.t).join("; ");
 const p=`You are a friendly ${hi?"Hindi":"English"} tutor for a Tamil-speaking beginner. Topic: ${TPC[T]}. Reply in exactly 4 short lines: 1) one simple ${hi?"Hindi (Devanagari)":"English"} sentence ending with a question; 2) its pronunciation in ${hi?"Roman letters":"Tamil script"}; 3) its Tamil meaning; 4) in Tamil: if the learner made a mistake, give the corrected sentence, otherwise praise in a few words. Under 8 words per sentence; prefer words the learner has studied: ${kn}. No markdown.\n\n${h.slice(-8).map(m=>(m.role==="user"?"Learner: ":"Tutor: ")+m.content).join("\n")||"(Begin with a greeting and a first question.)"}\nTutor:`;
 e.textContent="…";const live={role:"assistant",content:""};h.push(live);
 try{const r=await sm(p,{cache:false,onText:({text})=>{live.content=text;drawLog()}});live.content=r.text;e.textContent="";const g=glog();g.n+=0;g.s+=20;save()}
 catch(x){h.pop();e.textContent=x&&x.code==="not_granted"?"அனுமதி தேவை.":"மீண்டும் முயற்சிக்கவும்."}
 drawLog();
}
function talk(){
 const hi=LG==="hi";
 v.innerHTML=`<p class="sub" style="margin-bottom:10px">AI ஆசிரியருடன் ${hi?"இந்தியில்":"ஆங்கிலத்தில்"} பேசிப் பழகுங்கள். ஒரு தலைப்பைத் தேர்வு செய்யுங்கள்.</p><div class="chips">${Object.keys(TPC).map(t=>`<button class="chip" data-t="${t}" aria-pressed="${t===T}">${t}</button>`).join("")}</div><div id="log"></div><div style="display:flex;gap:8px;margin-top:10px"><input id="inp" class="inp" placeholder="${hi?"हिंदी में जवाब लिखें":"Type your reply in English"}"><button class="say" id="mic" style="display:none" aria-label="பேசு">🎤</button><button class="say" id="snd" aria-label="அனுப்பு">➤</button></div><p class="sub" id="err"></p>`;
 drawLog();
 v.querySelectorAll(".chip").forEach(b=>b.onclick=()=>{T=b.dataset.t;CH[LG]=[];talk();ask("")});
 const go=()=>{const i=$("#inp"),t=i.value.trim();if(t){i.value="";ask(t)}};
 $("#snd").onclick=go;$("#inp").onkeydown=e=>{if(e.key==="Enter")go()};
 claude.use("dictation").then(d=>{if(!d)return;const m=$("#mic");if(m){m.style.display="";m.onclick=()=>d.start().catch(()=>{})}if(!DH){DH=1;d.onFinal(({text})=>{const i=$("#inp");if(i)i.value+=(i.value?" ":"")+text})}}).catch(()=>{});
}
function show(){tabs();if(!LG){mhome();return}({home:lhome,rep,talk})[tab]();v.insertAdjacentHTML("afterbegin",`<button class="back" id="back">‹ முகப்பு · ${LG==="hi"?"हिन्दी":"English"}</button>`);$("#back").onclick=()=>{location.hash="home";LG=null;P=null;tab="home";show()}}
$("#tabs").onclick=e=>{const b=e.target.closest("button");if(!b)return;tab=b.dataset.t;show()};
$("#reset").onclick=()=>{if(!$("#reset").dataset.s){$("#reset").dataset.s=1;$("#reset").textContent="உறுதி செய்ய மீண்டும் தட்டு";return}S={cards:{},log:{},L:{hi:{done:{},pl:null,d0:null,wk:[]},en:{done:{},pl:null,d0:null,wk:[]}},xp:{hi:0,en:0},t:0};save();$("#reset").dataset.s="";$("#reset").textContent="முன்னேற்றத்தை அழி";show()};
const hl=()=>({hindi:"hi",english:"en"})[location.hash.slice(1)]||null;
addEventListener("hashchange",()=>{const l=hl();if(l!==LG){LG=l;P=null;tab="home";show()}});
LG=hl();show();
(async()=>{try{const d=await claude.use("db"),u=await claude.use("user");if(!d||!u)return;const id=await u.id();dbDoc=d.doc("data/users/"+id+"/state");const s=await dbDoc.get();
 if(!s.exists&&s.metadata&&s.metadata.fromCache)return;
 if(s.exists){const r=s.data();if(r.t>S.t){S=Object.assign(S,JSON.parse(r.json));try{localStorage.setItem("kath-v5",r.json)}catch(e){}if(!P)show()}}
 dbReady=true;if(!s.exists||S.t>s.data().t)save()}catch(e){}})();
</script>
</body>
</html>
