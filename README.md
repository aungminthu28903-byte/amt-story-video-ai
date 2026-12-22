<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZWO AI Story Video Studio 🎬</title>
<style>
*{box-sizing:border-box}
body{font-family:sans-serif;background:#0f0f1a;color:white;margin:0;padding:15px;padding-bottom:80px}
h1{font-size:22px}
h2{font-size:18px;margin-top:25px}
.box{background:#1e1e30;padding:18px;border-radius:18px;max-width:650px;margin:0 auto 15px auto}
textarea{width:100%;height:160px;border-radius:12px;padding:12px;font-size:16px;border:none;outline:none;background:#fff;color:#000}
select,input[type=file]{width:100%;padding:12px;border-radius:10px;font-size:15px;border:none;margin:8px 0;background:#fff;color:#000}
button{padding:12px 14px;border-radius:12px;font-size:15px;border:none;cursor:pointer;font-weight:bold}
.btn-main{background:#ff4081;color:white;width:100%;margin-top:10px}
.btn-green{background:#00c853;color:white}
.btn-purple{background:#7c4dff;color:white;width:100%;margin-top:10px}
.btn-dark{background:#333;color:white}
.chars{display:flex;gap:8px}
.char{flex:1;border:2px solid #444;padding:10px;border-radius:12px;cursor:pointer;text-align:center;font-size:14px}
.char.active{border-color:#ff4081;background:#2a2a40}
#mainVideo{width:100%;aspect-ratio:9/16;object-fit:cover;border-radius:18px;background:#000}
.video-wrap{max-width:360px;margin:10px auto;background:#000;border-radius:20px;padding:8px}
.part{display:flex;gap:10px;align-items:center;background:#2a2a40;padding:12px;border-radius:14px;margin:10px 0}
.part-thumb{width:56px;height:100px;background:#000;border-radius:10px;overflow:hidden;flex-shrink:0;position:relative}
.part-thumb video{width:100%;height:100%;object-fit:cover}
.part-info{flex:1;text-align:left;font-size:14px;line-height:1.5}
.progress-bg{background:#444;height:12px;border-radius:20px;overflow:hidden;margin:8px 0}
.progress-bar{background:#ff4081;height:12px;border-radius:20px;width:0%;transition:width .5s}
.lib-card{background:#2a2a40;padding:14px;border-radius:14px;margin:10px 0;text-align:left}
.lib-card img{width:100%;border-radius:12px;aspect-ratio:16/9;object-fit:cover}
.small{font-size:13px;color:#ccc}
.tabs{display:flex;gap:8px;margin-bottom:12px}
.tab{flex:1;padding:12px;background:#2a2a40;border-radius:12px;cursor:pointer;text-align:center}
.tab.active{background:#ff4081}
.hidden{display:none}
</style>
</head>
<body>
<div class="box" style="text-align:center">
<h1>🎬 ZWO AI Story Video Studio</h1>
<p class="small">ဇာတ်လမ်း ရေးလိုက် → AI က သရုပ်ဆောင်ပြီး Video လုပ်ပေးမယ်!<br>ကြည့်ရင်း စောင့်လို့ရတယ်! 9:16 TikTok Size!</p>
<div class="tabs">
<div class="tab active" id="tabCreate" onclick="showTab('create')">✍️ ဖန်တီးမယ်</div>
<div class="tab" id="tabLib" onclick="showTab('lib')">📚 Library</div>
</div>
</div>
<div id="pageCreate">
<div class="box">
<h2>✍️ ၁. ဇာတ်လမ်း ရေးပါ</h2>
<textarea id="storyInput" placeholder="တစ်ခါက ရွာလေးမှာ မောင်မောင် ဆိုတဲ့ ကောင်လေး ရှိတယ်။ သူက ပြောတယ် - မင်္ဂလာပါ! ဒီနေ့ ပျော်စရာ တစ်ခု ဖြစ်တယ်..."></textarea>
<p class="small" id="storyInfo">စာလုံး: 0 | ခန့်မှန်း: 0 မိနစ် | ခွဲမယ့် အပိုင်း: 0 ပုဒ်</p>
<button class="btn-dark" onclick="fillDemo()">📝 နမူနာ ဇာတ်လမ်း ထည့်မယ်</button>
</div>
<div class="box">
<h2>🎭 ၂. ဇာတ်ကောင် ရွေးပါ</h2>
<div class="chars">
<div class="char active" onclick="selectChar(this,'zwo')">👦<br><b>မောင်မောင်</b><br><small>ZWO အသံ</small></div>
<div class="char" onclick="selectChar(this,'girl')">👧<br><b>မမ</b><br><small>မိန်းကလေး အသံ</small></div>
<div class="char" onclick="selectChar(this,'old')">👴<br><b>အဘိုး</b><br><small>အသံကြီး</small></div>
</div>
<h2>🎨 ၃. ပုံစံ ရွေးပါ</h2>
<select id="styleInput">
<option value="cartoon">🎨 Cartoon</option>
<option value="real">🎬 Real - လူတကယ်လို</option>
<option value="anime">📚 Anime</option>
</select>
<h2>🖼️ ၄. ဇာတ်ကောင် ပုံ (9:16 အကောင်းဆုံး)</h2>
<input type="file" id="faceImg" accept="image/*">
<p class="small">💡 ပုံ မတင်ရင် Auto Cartoon ပုံ သုံးပေးမယ်!</p>
<h2>✏️ ၅. ဇာတ်လမ်း နာမည်</h2>
<input type="text" id="titleInput" placeholder="ဥပမာ: မောင်မောင် ရွာပြန်လာတယ်" style="width:100%;padding:12px;border-radius:10px;border:none;font-size:15px">
<button class="btn-main" onclick="startStory()">✨ Video စလုပ်မယ် - ကြည့်ရင်း စောင့်မယ်!</button>
</div>
<div class="box" id="playerBox" style="display:none;text-align:center">
<h2>🎬 အခု ကြည့်နေတယ်</h2>
<p id="nowPlaying">မစရသေးဘူး</p>
<div class="video-wrap"><video id="mainVideo" controls playsinline></video></div>
<p id="queueStatus">⏳ စောင့်နေတယ်...</p>
<p id="nextReady" class="small"></p>
<div style="text-align:left">
<p>📦 စုစုပေါင်း: <b id="totalCount">0</b> ပုဒ် | ✅ ပြီးပြီ: <b id="doneCount">0</b> | ⏳ ကျန်: <b id="leftCount">0</b></p>
<div class="progress-bg"><div class="progress-bar" id="progressBar"></div></div>
<p class="small" id="progressText">0%</p>
</div>
</div>
<div class="box" id="partsBox" style="display:none">
<h2>📱 အပိုင်းတွေ - 1 ပုဒ်ချင်း 9:16 Download</h2>
<div id="partsList"></div>
<button class="btn-purple" onclick="downloadAll916()">⬇️ အားလုံး ပေါင်းပြီး 9:16 1 ခု Download</button>
<button class="btn-green" style="width:100%;margin-top:10px" onclick="saveCurrentToLibrary()">💾 Library မှာ သိမ်းမယ်</button>
</div>
</div>
<div id="pageLib" class="hidden">
<div class="box">
<h2>📚 ကျွန်တော့် ဇာတ်လမ်းများ</h2>
<input type="text" id="searchLib" placeholder="🔍 ဇာတ်လမ်း နာမည် ရှာမယ်..." oninput="showLibrary()" style="width:100%;padding:12px;border-radius:10px;border:none">
<div id="myLibrary"></div>
</div>
</div>
<script>
let selectedChar='zwo'; let chunks=[]; let videos={}; let currentPart=1; let isWatching=false; let currentTitle=''; let doneParts=0;
function showTab(t){ document.getElementById('pageCreate').classList.toggle('hidden',t!=='create'); document.getElementById('pageLib').classList.toggle('hidden',t!=='lib'); document.getElementById('tabCreate').classList.toggle('active',t==='create'); document.getElementById('tabLib').classList.toggle('active',t==='lib'); if(t==='lib') showLibrary(); }
function selectChar(el,c){ document.querySelectorAll('.char').forEach(x=>x.classList.remove('active')); el.classList.add('active'); selectedChar=c; }
function fillDemo(){ document.getElementById('storyInput').value=`တစ်ခါက ရွာလေးမှာ မောင်မောင် ဆိုတဲ့ ကောင်လေး ရှိတယ်။ သူက အရမ်း ပျော်တတ်တယ်။ တစ်နေ့ မနက် သူ အိပ်ရာက နိုးလာတော့ အမေက ပြောတယ်။ မောင်မောင် ရေ ဈေးသွားပေးပါဦး တဲ့။ မောင်မောင် က ပြောတယ်။ ဟုတ်ကဲ့ အမေ ကျွန်တော် သွားပါ့မယ် တဲ့။`; document.getElementById('titleInput').value='မောင်မောင် ဈေးသွားတယ်'; updateStoryInfo(); }
document.getElementById('storyInput').addEventListener('input',updateStoryInfo);
function updateStoryInfo(){ let s=document.getElementById('storyInput').value; let mins=Math.ceil(s.length/2500*2); let parts=splitStoryAuto(s).length; if(!s){ document.getElementById('storyInfo').innerText='စာလုံး: 0 | ခန့်မှန်း: 0 မိနစ် | ခွဲမယ့် အပိုင်း: 0 ပုဒ်'; return; } document.getElementById('storyInfo').innerText=`စာလုံး: ${s.length} | ခန့်မှန်း: ~${mins} မိနစ် | ခွဲမယ့် အပိုင်း: ${parts} ပုဒ် (2 မိနစ်စီ)`; }
function splitStoryAuto(story){ if(!story.trim()) return []; let sentences=story.split(/(?<=[။.!?])\s+/); let out=[]; let cur=""; const MAX=2500; for(let sen of sentences){ if((cur+" "+sen).length>MAX){ out.push(cur.trim()); cur=sen; } else cur+=" "+sen; } if(cur.trim()) out.push(cur.trim()); return out; }
async function startStory(){ let story=document.getElementById('storyInput').value.trim(); if(!story){ alert('ဇာတ်လမ်း အရင် ရေးပါ!'); return; } currentTitle=document.getElementById('titleInput').value.trim()||'ZWO ဇာတ်လမ်း'; chunks=splitStoryAuto(story); videos={}; currentPart=1; isWatching=false; doneParts=0; document.getElementById('playerBox').style.display='block'; document.getElementById('partsBox').style.display='block'; document.getElementById('partsList').innerHTML=''; document.getElementById('totalCount').innerText=chunks.length; document.getElementById('nowPlaying').innerText=`📦 ${chunks.length} ပုဒ် ခွဲပြီးပြီ! အပိုင်း 1 လုပ်နေတယ်...`; document.getElementById('playerBox').scrollIntoView({behavior:'smooth'}); generateInBackground(); }
async function generateInBackground(){ for(let i=0;i<chunks.length;i++){ let partNum=i+1; document.getElementById('queueStatus').innerText=`🔄 အပိုင်း ${partNum}/${chunks.length} လုပ်နေတယ်...`; await new Promise(r=>setTimeout(r,3000)); let videoUrl='https://storage.googleapis.com/gtv-videos-bucket/sample/ForBiggerBlazes.mp4'; videos[partNum]=videoUrl; doneParts++; document.getElementById('doneCount').innerText=doneParts; document.getElementById('leftCount').innerText=chunks.length-doneParts; let pct=Math.round(doneParts/chunks.length*100); document.getElementById('progressBar').style.width=pct+'%'; document.getElementById('progressText').innerText=pct+'% ပြီးပြီ'; document.getElementById('queueStatus').innerText=`✅ အပိုင်း ${partNum} ပြီးပြီ!`; addPartToList(partNum,videoUrl); if(partNum===1 && !isWatching) playPart(1); } document.getElementById('queueStatus').innerText=`🎉 အားလုံး ပြီးပြီ!`; }
function addPartToList(partNum,videoUrl){ let div=document.createElement('div'); div.className='part'; div.innerHTML=`<div class="part-thumb"><video src="${videoUrl}" muted playsinline></video></div><div class="part-info"><b>🎬 အပိုင်း ${partNum}/${chunks.length}</b><br><small>⏱️ 2:00 | 📱 9:16</small><br><small>${chunks[partNum-1].substring(0,55)}...</small></div><div style="display:flex;flex-direction:column;gap:6px"><button class="btn-main" style="margin:0;padding:8px 10px" onclick="playPart(${partNum})">▶️ ကြည့်မယ်</button><button class="btn-green" style="padding:8px 10px" onclick="downloadPart(${partNum},'${videoUrl}')">⬇️ 9:16</button></div>`; document.getElementById('partsList').appendChild(div); }
function playPart(partNum){ if(!videos[partNum]){ alert('အပိုင်း '+partNum+' မပြီးသေးဘူး!'); return; } isWatching=true; currentPart=partNum; let v=document.getElementById('mainVideo'); v.src=videos[partNum]; v.play(); document.getElementById('nowPlaying').innerText=`▶️ အခု ကြည့်နေတယ် - အပိုင်း ${partNum}/${chunks.length} - ${currentTitle}`; v.onended=()=>{ if(videos[partNum+1]) playPart(partNum+1); }; }
function downloadPart(partNum,videoUrl){ let a=document.createElement('a'); a.href=videoUrl; a.download=`ZWO-Story-${currentTitle}-Part-${partNum}-9x16.mp4`; a.target='_blank'; document.body.appendChild(a); a.click(); a.remove(); }
function downloadAll916(){ alert('🔗 အားလုံး ပေါင်းပြီး 9:16 1 ခု လုပ်နေတယ်...'); }
function saveCurrentToLibrary(){ if(doneParts===0){ alert('Video 1 ပုဒ်မှ မပြီးသေးဘူး!'); return; } let lib=JSON.parse(localStorage.getItem('zwo_library')||'[]'); let totalMins=Math.ceil(chunks.length*2); let duration=totalMins>=60?`${Math.floor(totalMins/60)} နာရီ ${totalMins%60} မိနစ်`:`${totalMins} မိနစ်`; lib.push({id:Date.now(),title:currentTitle,date:new Date().toLocaleDateString('en-GB'),totalParts:chunks.length,doneParts:doneParts,duration:duration,videos:videos,chunks:chunks,cover:'https://picsum.photos/seed/'+Date.now()+'/600/340',status:doneParts===chunks.length?'done':'doing'}); localStorage.setItem('zwo_library',JSON.stringify(lib)); alert('💾 Library မှာ သိမ်းပြီးပြီ!'); showTab('lib'); }
function showLibrary(){ let lib=JSON.parse(localStorage.getItem('zwo_library')||'[]'); let q=(document.getElementById('searchLib')?.value||'').toLowerCase(); if(q) lib=lib.filter(s=>s.title.toLowerCase().includes(q)); let el=document.getElementById('myLibrary'); if(lib.length===0){ el.innerHTML='<p>ဇာတ်လမ်း မရှိသေးဘူး!</p>'; return; } el.innerHTML=lib.map(s=>`<div class="lib-card"><img src="${s.cover}"><h3>🎬 ${s.title}</h3><p class="small">📅 ${s.date} | ⏱️ ${s.duration} | 📦 ${s.doneParts}/${s.totalParts} ပုဒ်</p><div style="display:flex;gap:8px"><button class="btn-main" style="width:auto" onclick="watchFromLibrary(${s.id})">▶️ ပြန်ကြည့်မယ်</button><button class="btn-dark" onclick="deleteStory(${s.id})">🗑️ ဖျက်မယ်</button></div><div id="lib-player-${s.id}"></div></div>`).join(''); }
function watchFromLibrary(id){ let lib=JSON.parse(localStorage.getItem('zwo_library')||'[]'); let s=lib.find(x=>x.id===id); if(!s) return; let html=`<div style="margin-top:12px"><video controls autoplay playsinline src="${s.videos[1]||''}" style="width:100%;aspect-ratio:9/16;object-fit:cover;border-radius:12px;background:#000"></video></div>`; document.getElementById(`lib-player-${id}`).innerHTML=html; }
function deleteStory(id){ if(!confirm('ဖျက်မှာ သေချာလား?')) return; let lib=JSON.parse(localStorage.getItem('zwo_library')||'[]'); lib=lib.filter(s=>s.id!==id); localStorage.setItem('zwo_library',JSON.stringify(lib)); showLibrary(); }
showLibrary();
</script>
</body>
</html>
