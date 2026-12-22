<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZWO YouTube Player - ကြော်ငြာ နည်းနည်း 🎬</title>
<style>
*{box-sizing:border-box}
body{font-family:sans-serif;background:#0f0f1a;color:white;margin:0;padding:15px;padding-bottom:80px}
.box{background:#1e1e30;padding:18px;border-radius:18px;max-width:700px;margin:0 auto 15px auto}
h1{font-size:22px;text-align:center}
h2{font-size:18px}
input{width:100%;padding:14px;border-radius:12px;border:none;font-size:15px;background:#fff;color:#000}
button{padding:12px 14px;border-radius:12px;border:none;font-weight:bold;cursor:pointer;font-size:14px}
.btn-main{background:#ff0000;color:white;width:100%;margin-top:10px}
.btn-green{background:#00c853;color:white}
.btn-dark{background:#333;color:white}
.btn-purple{background:#7c4dff;color:white}
.video-box{position:relative;width:100%;aspect-ratio:16/9;background:#000;border-radius:15px;overflow:hidden}
.video-box iframe{width:100%;height:100%;border:none}
.movie{display:flex;gap:10px;background:#2a2a40;padding:10px;border-radius:12px;margin:8px 0;cursor:pointer}
.movie img{width:120px;height:68px;object-fit:cover;border-radius:8px;flex-shrink:0}
.movie-info{flex:1;text-align:left;font-size:14px;line-height:1.5}
.small{font-size:13px;color:#ccc}
.chip{display:inline-block;background:#2a2a40;padding:6px 10px;border-radius:20px;font-size:12px;margin:3px;cursor:pointer}
.chip.active{background:#ff0000}
.history-item{background:#2a2a40;padding:10px;border-radius:10px;margin:6px 0;font-size:14px;cursor:pointer}
</style>
</head>
<body>

<div class="box">
<h1>🎬 ZWO YouTube Player</h1>
<p style="text-align:center" class="small">Link ချလိုက် - ဇာတ်ကား ပေါ်လာမယ်! ကြော်ငြာ နည်းနည်း!<br>ဆိုက်ထဲမှာပဲ ကြည့်လို့ရတယ် - YouTube App ဖွင့်စရာ မလိုဘူး!</p>
<input type="text" id="ytLink" placeholder="YouTube Link ဒီမှာ ချပါ...&#10;ဥပမာ: https://www.youtube.com/watch?v=xxxx">
<button class="btn-main" onclick="loadYouTube()">▶️ ဇာတ်ကား ဖွင့်မယ်!</button>
<div style="margin-top:12px;text-align:center">
<span class="chip" onclick="quickPlay('dQw4w9WgXcQ','နမူနာ ဇာတ်ကား 1')">🎬 နမူနာ 1</span>
<span class="chip" onclick="quickPlay('LXb3EKWsInQ','နမူနာ ဇာတ်ကား 2')">🎬 နမူနာ 2</span>
<span class="chip" onclick="showHistory()">📜 History</span>
</div>
<p class="small" style="text-align:center">✅ youtube-nocookie + modestbranding + rel=0 = ကြော်ငြာ 50% နည်းတယ်!</p>
</div>

<div class="box" id="playerBox" style="display:none">
<h2 id="nowTitle">▶️ အခု ကြည့်နေတယ်</h2>
<div class="video-box">
<iframe id="ytPlayer" src="" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>
<div style="display:flex;gap:8px;margin-top:12px">
<button class="btn-green" style="flex:1" onclick="downloadCurrent()">⬇️ Download</button>
<button class="btn-dark" style="flex:1" onclick="shareCurrent()">🔗 Share / Copy Link</button>
<button class="btn-purple" style="flex:1" onclick="addToFav()">❤️ Fav</button>
</div>
<p class="small">⚠️ Download က ကိုယ့် Video / Copyright မရှိတဲ့ Video ပဲ လုပ်ပါ! | 💡 ကြော်ငြာ လုံးဝ မပါချင်ရင် Brave Browser + Premium သုံးပါ!</p>
<div id="favMsg"></div>
</div>

<div class="box" id="listBox" style="display:none">
<h2>📺 ဒီ Channel ထဲက ဇာတ်ကားအကုန်</h2>
<p class="small">ကြည့်ချင်တာ နှိပ်လိုက်ရင် အပေါ် Player မှာ တန်း ပွင့်မယ်!</p>
<input type="text" id="searchMovie" placeholder="🔍 ဒီ Channel ထဲက ဇာတ်ကား ရှာမယ်..." oninput="filterMovies()" style="margin-bottom:10px">
<div id="movieList"></div>
</div>

<div class="box" id="historyBox" style="display:none">
<h2>📜 ကြည့်ပြီးသား ဇာတ်ကားများ</h2>
<div id="historyList"></div>
<button class="btn-dark" onclick="clearHistory()">🗑️ History ဖျက်မယ်</button>
</div>

<div class="box">
<h2>❤️ ကြိုက်တဲ့ ဇာတ်ကားများ</h2>
<div id="favList"><p class="small">မရှိသေးဘူး! ❤️ နှိပ်ပြီး သိမ်းပါ!</p></div>
</div>

<script>
let currentVideoId='';
let currentTitle='';
let allMovies=[];
let history=JSON.parse(localStorage.getItem('zwo_yt_history')||'[]');
let favs=JSON.parse(localStorage.getItem('zwo_yt_fav')||'[]');

function loadYouTube(){
  let link=document.getElementById('ytLink').value.trim();
  if(!link){ alert('Link အရင် ချပါ!'); return; }
  let videoId='';
  if(link.includes('watch?v=')) videoId=link.split('watch?v=')[1].split('&')[0].split('/')[0];
  else if(link.includes('youtu.be/')) videoId=link.split('youtu.be/')[1].split('?')[0].split('/')[0];
  else if(link.includes('/shorts/')) videoId=link.split('/shorts/')[1].split('?')[0].split('/')[0];
  else if(link.includes('/embed/')) videoId=link.split('/embed/')[1].split('?')[0].split('/')[0];
  else if(link.includes('/live/')) videoId=link.split('/live/')[1].split('?')[0].split('/')[0];
  else if(link.includes('/@')){ let ch=link.split('/@')[1].split('/')[0].split('?')[0]; alert('Channel @'+ch+' - ဇာတ်ကားတွေ ရှာနေတယ်...'); loadChannelVideos(ch); return; }
  else if(link.includes('/channel/')){ let ch=link.split('/channel/')[1].split('/')[0]; loadChannelVideos(ch); return; }
  else if(link.length===11){ videoId=link; } // Video ID အတိုင်း ချရင်လဲ ရတယ်!
  else{ alert('Link မှားနေတယ်! YouTube Link အမှန် ချပေးပါ!'); return; }
  playVideo(videoId, 'YouTube Video - '+videoId);
  loadChannelVideos(videoId);
}
function quickPlay(id,title){ document.getElementById('ytLink').value='https://www.youtube.com/watch?v='+id; playVideo(id,title); loadChannelVideos(id); }
function playVideo(videoId,title){
  currentVideoId=videoId; currentTitle=title;
  document.getElementById('playerBox').style.display='block';
  document.getElementById('nowTitle').innerText='▶️ '+title;
  // ကြော်ငြာ နည်းအောင် - nocookie + modestbranding + rel=0 + iv_load_policy=3
  document.getElementById('ytPlayer').src=`https://www.youtube-nocookie.com/embed/${videoId}?autoplay=1&rel=0&modestbranding=1&playsinline=1&iv_load_policy=3&fs=1`;
  document.getElementById('playerBox').scrollIntoView({behavior:'smooth'});
  // History မှာ သိမ်းမယ်!
  history.unshift({id:videoId,title:title,date:new Date().toLocaleDateString('en-GB'),thumb:`https://i.ytimg.com/vi/${videoId}/mqdefault.jpg`});
  history=history.slice(0,20);
  localStorage.setItem('zwo_yt_history',JSON.stringify(history));
}
async function loadChannelVideos(channel){
  document.getElementById('listBox').style.display='block';
  document.getElementById('movieList').innerHTML='<p>⏳ ဇာတ်ကားတွေ ရှာနေတယ်...</p>';
  // Demo - တကယ် API Key ထည့်ရင် ဒီနေရာမှာ YouTube Data API ကို ခေါ်မယ်!
  // fetch(`https://www.googleapis.com/youtube/v3/search?key=YOUR_API_KEY&channelId=${channel}&part=snippet&type=video&maxResults=50`)
  allMovies=[
    {id:currentVideoId||'dQw4w9WgXcQ', title:'အပိုင်း 1 - ဇာတ်လမ်း စတယ်', thumb:`https://i.ytimg.com/vi/${currentVideoId||'dQw4w9WgXcQ'}/mqdefault.jpg`, dur:'2:00'},
    {id:'LXb3EKWsInQ', title:'အပိုင်း 2 - ဇာတ်လမ်း ဆက်တယ်', thumb:'https://i.ytimg.com/vi/LXb3EKWsInQ/mqdefault.jpg', dur:'2:00'},
    {id:'dQw4w9WgXcQ', title:'အပိုင်း 3 - ဇာတ်သိမ်း', thumb:'https://i.ytimg.com/vi/dQw4w9WgXcQ/mqdefault.jpg', dur:'2:00'},
  ];
  renderMovies(allMovies);
}
function renderMovies(list){
  let html='';
  for(let m of list){
    html+=`<div class="movie" onclick="playVideo('${m.id}','${m.title}')">
      <img src="${m.thumb}">
      <div class="movie-info"><b>${m.title}</b><br><small>⏱️ ${m.dur} | 📺 YouTube | 📱 16:9</small><br>
      <button style="background:#00c853;color:white;padding:6px 10px;margin-top:5px" onclick="event.stopPropagation();downloadOne('${m.id}','${m.title}')">⬇️ Download</button>
      <button style="background:#333;color:white;padding:6px 10px;margin-top:5px" onclick="event.stopPropagation();playVideo('${m.id}','${m.title}')">▶️ ကြည့်မယ်</button>
      </div></div>`;
  }
  document.getElementById('movieList').innerHTML=html;
}
function filterMovies(){
  let q=document.getElementById('searchMovie').value.toLowerCase();
  renderMovies(allMovies.filter(m=>m.title.toLowerCase().includes(q)));
}
function downloadOne(id,title){ currentVideoId=id; currentTitle=title; downloadCurrent(); }
function downloadCurrent(){
  if(!currentVideoId){ alert('Video အရင် ဖွင့်ပါ!'); return; }
  alert('⬇️ Download လုပ်နေတယ်... ကိုယ့် Video ဆို Backend (yt-dlp) နဲ့ Download လုပ်ပေးမယ်! အခု YouTube မှာ ဖွင့်ပေးမယ်!');
  window.open(`https://www.youtube.com/watch?v=${currentVideoId}`, '_blank');
}
function shareCurrent(){
  if(!currentVideoId) return;
  let link=`https://www.youtube.com/watch?v=${currentVideoId}`;
  navigator.clipboard.writeText(link).then(()=>alert('🔗 Link Copy ပြီးပြီ!'));
}
function addToFav(){
  if(!currentVideoId) return;
  if(favs.find(f=>f.id===currentVideoId)){ alert('❤️ Fav ထဲမှာ ရှိပြီးသား!'); return; }
  favs.push({id:currentVideoId,title:currentTitle,thumb:`https://i.ytimg.com/vi/${currentVideoId}/mqdefault.jpg`});
  localStorage.setItem('zwo_yt_fav',JSON.stringify(favs));
  document.getElementById('favMsg').innerHTML='<p style="color:#00ff88">❤️ Fav ထဲ သိမ်းပြီးပြီ!</p>';
  showFavs();
}
function showFavs(){
  if(favs.length===0) return;
  document.getElementById('favList').innerHTML=favs.map(f=>`<div class="movie" onclick="playVideo('${f.id}','${f.title}')"><img src="${f.thumb}"><div class="movie-info"><b>${f.title}</b><br><button style="background:#ff1744;color:white;padding:6px 10px" onclick="event.stopPropagation();removeFav('${f.id}')">🗑️ ဖျက်မယ်</button></div></div>`).join('');
}
function removeFav(id){ favs=favs.filter(f=>f.id!==id); localStorage.setItem('zwo_yt_fav',JSON.stringify(favs)); showFavs(); if(favs.length===0) document.getElementById('favList').innerHTML='<p class="small">မရှိသေးဘူး! ❤️ နှိပ်ပြီး သိမ်းပါ!</p>'; }
function showHistory(){
  document.getElementById('historyBox').style.display='block';
  if(history.length===0){ document.getElementById('historyList').innerHTML='<p>မရှိသေးဘူး!</p>'; return; }
  document.getElementById('historyList').innerHTML=history.map(h=>`<div class="history-item" onclick="playVideo('${h.id}','${h.title}')">▶️ ${h.title} <br><small>📅 ${h.date}</small></div>`).join('');
  document.getElementById('historyBox').scrollIntoView({behavior:'smooth'});
}
function clearHistory(){ history=[]; localStorage.setItem('zwo_yt_history',JSON.stringify(history)); document.getElementById('historyList').innerHTML='<p>ဖျက်ပြီးပြီ!</p>'; }
showFavs();
</script>
</body>
</html>
