<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>ChirpLite — Mini SNS (HTML/CSS/JS Only)</title>
<style>
:root{
  --bg:#ffffff; --panel:#f6f8fa; --text:#0f1419; --muted:#536471; --line:#e6ecf0;
  --accent:#1d9bf0; --accent-weak:#e8f3ff; --red:#f91880; --green:#00ba7c;
}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,"Noto Sans JP","Hiragino Kaku Gothic ProN",Meiryo,sans-serif}
a{color:var(--accent);text-decoration:none}
a:hover{text-decoration:underline}
button{cursor:pointer;border:0;border-radius:9999px;background:var(--accent);color:#fff;padding:10px 16px;font-weight:700}
button[disabled]{opacity:.5;cursor:not-allowed}
.iconbtn{background:transparent;color:var(--muted);border-radius:9999px;padding:6px 10px}
.iconbtn:hover{background:var(--accent-weak);color:var(--accent)}
input[type="file"]{display:none}
input,textarea{font:inherit}
textarea{resize:none;border:1px solid var(--line);background:#fff;border-radius:12px;padding:12px;line-height:1.4;outline:none}
textarea:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--accent-weak)}
/* layout */
.app{max-width:1250px;margin:0 auto;display:grid;grid-template-columns:260px 1fr 330px;gap:0}
@media (max-width:1100px){.app{grid-template-columns:80px 1fr}}
@media (max-width:880px){.app{grid-template-columns:1fr}}
.left{border-right:1px solid var(--line);min-height:100vh;padding:12px;position:sticky;top:0;background:var(--bg)}
.main{min-height:100vh;border-right:1px solid var(--line)}
.right{padding:12px;position:sticky;top:0;height:100vh;overflow:auto;background:var(--bg)}
.brand{display:flex;align-items:center;gap:10px;padding:10px;border-radius:9999px;font-weight:800;font-size:20px}
.brand .logo{width:36px;height:36px;border-radius:50%;background:var(--accent)}
.nav a{display:flex;align-items:center;gap:14px;padding:12px 14px;border-radius:9999px;color:var(--text);font-weight:700}
.nav a.active,.nav a:hover{background:var(--panel)}
header.top{position:sticky;top:0;background:rgba(255,255,255,0.85);backdrop-filter:saturate(180%) blur(16px);z-index:5;border-bottom:1px solid var(--line)}
header.top .row{display:flex;align-items:center;gap:12px;padding:10px 16px}
.search{flex:1;display:flex;gap:8px;align-items:center;background:var(--panel);padding:8px 12px;border-radius:9999px;border:1px solid var(--line)}
.search input{flex:1;border:0;background:transparent;outline:none}
.compose{padding:12px 16px;border-bottom:1px solid var(--line);display:flex;gap:10px}
.avatar{width:44px;height:44px;border-radius:50%;flex:0 0 auto;overflow:hidden;background:#ddd}
.compose .area{flex:1}
.tools{display:flex;align-items:center;gap:8px;margin-top:8px}
.counter{margin-left:auto;color:var(--muted);font-size:12px}
.feed .post{display:grid;grid-template-columns:56px 1fr;gap:10px;padding:12px 16px;border-bottom:1px solid var(--line)}
.post .meta{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.name{font-weight:800}
.handle,.dot,.time{color:var(--muted);font-size:14px}
.post .text{white-space:pre-wrap;word-wrap:break-word;margin:6px 0 8px}
.badge{padding:2px 8px;border-radius:9999px;background:var(--panel);color:var(--muted);font-size:12px}
.actions{display:flex;gap:8px;align-items:center;color:var(--muted)}
.actions .iconbtn{padding:6px 8px}
.grid{display:grid;gap:8px}
.grid.cols-1{grid-template-columns:1fr}
.grid.cols-2{grid-template-columns:1fr 1fr}
.grid.cols-3{grid-template-columns:1fr 1fr 1fr}
.thumb{border-radius:12px;border:1px solid var(--line);overflow:hidden}
.thumb img{display:block;width:100%;height:auto}
.sidebar-card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:12px}
.kv{display:flex;align-items:center;gap:10px}
.kv .kvimg{width:48px;height:48px;border-radius:10px;background:var(--accent)}
.meta-row{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
.badge.green{background:#e6fff7;color:#007a57}
.badge.pink{background:#ffe6f2;color:#b3005e}
footer.bottomnav{display:none}
@media (max-width:880px){
  .left,.right{display:none}
  footer.bottomnav{position:sticky;bottom:0;display:flex;justify-content:space-around;border-top:1px solid var(--line);background:#fff}
  footer.bottomnav a{padding:10px 0;flex:1;text-align:center;color:var(--text);font-weight:700}
}
/* tiny helpers */
.hr{height:1px;background:var(--line);margin:12px 0}
.small{font-size:12px;color:var(--muted)}
</style>
</head>
<body>
<div class="app">
  <!-- Left -->
  <aside class="left">
    <div class="brand"><div class="logo"></div> <span class="label">ChirpLite</span></div>
    <nav class="nav" id="nav"></nav>
    <div style="padding:12px">
      <button id="newPostBtn" style="width:100%">投稿する</button>
    </div>
  </aside>

  <!-- Main -->
  <main class="main" id="main">
    <header class="top">
      <div class="row">
        <strong id="routeTitle">ホーム</strong>
        <div class="search">
          <span>🔎</span>
          <input id="q" placeholder="キーワードや #ハッシュタグ を検索" />
        </div>
        <button id="shareBtn" class="iconbtn" title="このページを共有">🔗</button>
      </div>
    </header>

    <section class="compose" id="composer">
      <div class="avatar"><img id="meAvatar" alt="" /></div>
      <div class="area">
        <textarea id="text" rows="3" maxlength="280" placeholder="いまどうしてる？（280文字まで）"></textarea>
        <div class="tools">
          <label class="iconbtn">🖼 画像<input type="file" id="file" accept="image/*" multiple /></label>
          <span id="fileHint" class="small">最大4枚</span>
          <span class="counter" id="counter">0/280</span>
          <button id="postBtn" disabled>投稿</button>
        </div>
        <div id="preview" class="grid"></div>
      </div>
    </section>

    <section id="timeline" class="feed"></section>
  </main>

  <!-- Right -->
  <aside class="right">
    <div class="sidebar-card">
      <div class="kv">
        <div class="kvimg"></div>
        <div>
          <div style="font-weight:800">トレンド</div>
          <div class="small">過去7日・ローカル計測</div>
        </div>
      </div>
      <div class="hr"></div>
      <div id="trends"></div>
    </div>
    <div class="hr"></div>
    <div class="sidebar-card">
      <div style="font-weight:800;margin-bottom:6px">Tips</div>
      <div class="small">本格運用は Firebase / Supabase を繋げると複数ユーザー化できます。</div>
    </div>
  </aside>
</div>

<footer class="bottomnav">
  <a href="#/home">🏠</a>
  <a href="#/explore">🔎</a>
  <a href="#/profile/me">👤</a>
  <a href="#/settings">⚙️</a>
</footer>

<script>
/* ========= Data & Storage ========= */
const DBKEY = 'chirplite-db-v1';
const now = () => Date.now();
const uid = () => Math.random().toString(36).slice(2,10);
const escapeHTML = (s)=>s.replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;').replaceAll('"','&quot;').replaceAll("'","&#39;");
const hashtagRe = /(^|[\s　])#([0-9A-Za-zぁ-んァ-ヶｦ-ﾟ一-龥ー_]+)\b/g;
const mentionRe = /(^|[\s　])@([0-9A-Za-z_]{1,15})\b/g;

const db = load() || seed();

function load(){
  try{ return JSON.parse(localStorage.getItem(DBKEY) || ''); }catch{return null}
}
function save(){ localStorage.setItem(DBKEY, JSON.stringify(db)); }

function seed(){
  const me = {id:'me', name:'あなた', handle:'you', bio:'フロントだけで動くミニSNSをお試し中', avatar:avatarData('あなた'), following:[], followers:[]};
  const other = {id:'u_'+uid(), name:'Chirp 公式', handle:'chirp', bio:'デモ用アカウント', avatar:avatarData('Chirp'), following:[], followers:[]};
  const p1 = postNew(other.id, 'ようこそ！#ChirpLite へ。これはHTML/CSS/JSだけで動くローカルSNSのデモです。', []);
  const p2 = postNew(other.id, '検索では #ハッシュタグ とキーワード両方OK。いいね・RT・返信もできます。', []);
  const p3 = postNew(other.id, '本物のSNSにするにはバックエンドを繋ぎましょう（Firebase / Supabase 推奨）。', []);
  return {users:[me, other], posts:[p3,p2,p1], session:{userId:me.id}};
}

/* ========= Avatar Generator (SVG data URI) ========= */
function avatarData(name){
  const bg = pickColor(name);
  const initials = [...name].slice(0,2).join('');
  const svg = `<svg xmlns='http://www.w3.org/2000/svg' width='128' height='128'>
    <rect width='100%' height='100%' rx='22' fill='${bg}'/>
    <text x='50%' y='58%' text-anchor='middle' font-family='system-ui, -apple-system' font-size='64' fill='white'>${escapeHTML(initials)}</text>
  </svg>`;
  return 'data:image/svg+xml;base64,'+btoa(svg);
}
function pickColor(s){
  let h=0; for(const c of s) h=(h*31 + c.charCodeAt(0))>>>0;
  return `hsl(${h%360} 70% 45%)`;
}

/* ========= Core CRUD ========= */
function getUser(id){ return db.users.find(u=>u.id===id); }
function getUserByHandle(h){ return db.users.find(u=>u.handle.toLowerCase()===h.toLowerCase()); }
function me(){ return getUser(db.session.userId); }

function postNew(userId, text, images, extra={}){
  const tags = [...new Set((text.match(hashtagRe)||[]).map(m=>m.trim().slice(1)))];
  const mentions = [...new Set((text.match(mentionRe)||[]).map(m=>m.trim().slice(1)))];
  const p = {id:'p_'+uid(), userId, text, images, ts:now(), likes:[], rts:[], replies:0, parentId:null, type:'post', tags, mentions, ...extra};
  return p;
}
function addPost(p){ db.posts.unshift(p); save(); }
function findPost(id){ return db.posts.find(p=>p.id===id); }
function likeToggle(postId){
  const u = me().id; const p=findPost(postId);
  const i = p.likes.indexOf(u); if(i>=0) p.likes.splice(i,1); else p.likes.push(u); save();
}
function rtToggle(postId){
  const u = me().id; const p=findPost(postId);
  const i = p.rts.indexOf(u); if(i>=0) p.rts.splice(i,1); else p.rts.push(u); save();
}
function removePost(postId){
  const i = db.posts.findIndex(p=>p.id===postId && p.userId===me().id);
  if(i>=0){ db.posts.splice(i,1); save(); }
}
function replyTo(postId, text, images){
  const parent = findPost(postId);
  const p = postNew(me().id, text, images, {parentId:postId, type:'reply'});
  addPost(p); parent.replies++; save();
}

/* ========= Router ========= */
const routes = {
  '#/home': renderHome,
  '#/explore': renderExplore,
  '#/profile': renderProfile,
  '#/post': renderPermalink,
  '#/settings': renderSettings,
  '#/search': renderSearch
};
function go(hash){ location.hash = hash; }
window.addEventListener('hashchange', renderRoute);
document.addEventListener('DOMContentLoaded', ()=>{ renderRoute(); initUI(); });

function renderRoute(){
  const h = location.hash || '#/home';
  const [base, arg] = h.split('/').slice(0,3).join('/').match(/^#\/\w+/) ? [h.split('/').slice(0,2).join('/'), h.split('/').slice(2).join('/')] : ['#/home',''];
  const fn = routes[base] || renderHome;
  document.querySelectorAll('.nav a').forEach(a=>a.classList.toggle('active', a.getAttribute('href')===base));
  fn(arg||'');
}

/* ========= UI Init ========= */
function initUI(){
  // nav
  const nav = document.getElementById('nav');
  nav.innerHTML = `
    <a href="#/home">🏠 ホーム</a>
    <a href="#/explore">🔎 探索</a>
    <a href="#/profile/me">👤 プロフィール</a>
    <a href="#/settings">⚙️ 設定</a>
  `;
  // composer
  document.getElementById('meAvatar').src = me().avatar;
  const text = document.getElementById('text');
  const file = document.getElementById('file');
  const counter = document.getElementById('counter');
  const postBtn = document.getElementById('postBtn');
  const preview = document.getElementById('preview');
  const newPostBtn = document.getElementById('newPostBtn');
  const q = document.getElementById('q');
  const shareBtn = document.getElementById('shareBtn');

  const selImages = [];
  function updateCounter(){ counter.textContent = `${text.value.length}/280`; }
  function updatePostBtn(){ postBtn.disabled = !(text.value.trim() || selImages.length); }
  function renderPreview(){
    preview.innerHTML='';
    if(!selImages.length){ preview.className='grid'; return; }
    preview.className='grid '+(selImages.length===1?'cols-1':selImages.length===2?'cols-2':'cols-3');
    selImages.slice(0,4).forEach((src,i)=>{
      const d=document.createElement('div'); d.className='thumb';
      d.innerHTML = `<img src="${src}" alt="img${i}"><div class="small" style="padding:4px 8px">画像${i+1}</div>`;
      preview.appendChild(d);
    });
  }
  function resetComposer(){
    text.value=''; selImages.length=0; renderPreview(); updateCounter(); updatePostBtn();
  }
  text.addEventListener('input', ()=>{ autoResize(text); updateCounter(); updatePostBtn(); });
  file.addEventListener('change', async (e)=>{
    selImages.length=0;
    const files = [...e.target.files].slice(0,4);
    for(const f of files){
      const b64 = await readFile(f);
      selImages.push(b64);
    }
    renderPreview(); updatePostBtn();
  });
  postBtn.addEventListener('click', ()=>{
    const p = postNew(me().id, text.value.trim(), selImages.slice(0,4));
    addPost(p); resetComposer(); renderRoute();
  });
  newPostBtn.addEventListener('click', ()=>{ document.getElementById('text').focus(); window.scrollTo({top:0,behavior:'smooth'}); });

  q.addEventListener('keydown', (e)=>{ if(e.key==='Enter'){ go('#/search?q='+encodeURIComponent(q.value.trim())); q.blur(); }});
  shareBtn.addEventListener('click', async ()=>{
    const url = location.href;
    if(navigator.share){ try{ await navigator.share({title:document.title,url}); }catch{} }
    else{ await navigator.clipboard.writeText(url); alert('URLをコピーしました'); }
  });

  updateCounter(); updatePostBtn(); renderTrends();
}

/* ========= Views ========= */
function renderHome(){
  setTitle('ホーム');
  document.getElementById('composer').style.display='';
  renderFeed({filter:(p)=>!p.parentId});
}
function renderExplore(){
  setTitle('探索');
  document.getElementById('composer').style.display='none';
  const el = document.getElementById('timeline');
  el.innerHTML = `<div style="padding:16px">人気のハッシュタグ</div>`;
  renderTrends(true);
}
function renderProfile(arg){
  const who = (arg||'me').split('/')[0];
  const u = who==='me' ? me() : getUserByHandle(who) || me();
  setTitle(`@${u.handle} のプロフィール`);
  document.getElementById('composer').style.display = (u.id===me().id)?'':'none';
  const el = document.getElementById('timeline');
  const header = `
    <div class="feed post">
      <div class="avatar"><img src="${u.avatar}" alt=""></div>
      <div>
        <div class="meta">
          <span class="name">${escapeHTML(u.name)}</span>
          <span class="handle">@${u.handle}</span>
        </div>
        <div class="small" style="margin:6px 0">${escapeHTML(u.bio||'自己紹介は未設定')}</div>
        <div class="meta-row">
          <span class="badge">投稿 ${db.posts.filter(p=>p.userId===u.id).length}</span>
          <span class="badge green">いいね ${db.posts.reduce((n,p)=>n+(p.likes.includes(u.id)?1:0),0)}</span>
        </div>
      </div>
    </div>`;
  el.innerHTML = header;
  renderFeed({container:el, filter:(p)=>p.userId===u.id && !p.parentId});
}
function renderPermalink(arg){
  const id = (arg||'').split('/')[0];
  const p = findPost(id);
  setTitle('投稿');
  document.getElementById('composer').style.display='none';
  const el = document.getElementById('timeline');
  el.innerHTML = '';
  if(!p){ el.innerHTML = `<div style="padding:16px">投稿が見つかりませんでした。</div>`; return; }
  el.appendChild(postNode(p, {expanded:true}));
  // replies
  const reps = db.posts.filter(x=>x.parentId===p.id);
  if(reps.length){
    const h = document.createElement('div');
    h.innerHTML = `<div class="small" style="padding:8px 16px">返信 ${reps.length}</div>`;
    el.appendChild(h);
    reps.sort((a,b)=>a.ts-b.ts).forEach(r=>el.appendChild(postNode(r)));
  }
}
function renderSettings(){
  setTitle('設定');
  document.getElementById('composer').style.display='none';
  const el = document.getElementById('timeline');
  const u = me();
  el.innerHTML = `
    <div style="padding:16px" class="feed">
      <div class="post">
        <div class="avatar"><img src="${u.avatar}"></div>
        <div>
          <div class="meta"><span class="name">${escapeHTML(u.name)}</span> <span class="handle">@${u.handle}</span></div>
          <div class="small">名前/ハンドル/自己紹介を編集して保存できます。</div>
          <div style="display:grid;gap:8px;margin-top:8px">
            <label>名前 <input id="setName" value="${escapeHTML(u.name)}" style="width:100%;border:1px solid var(--line);border-radius:8px;padding:8px"></label>
            <label>ハンドル（英数字_15文字まで） <input id="setHandle" value="${escapeHTML(u.handle)}" style="width:100%;border:1px solid var(--line);border-radius:8px;padding:8px" maxlength="15"></label>
            <label>自己紹介 <textarea id="setBio" rows="3" style="width:100%">${escapeHTML(u.bio||'')}</textarea></label>
            <div class="tools"><button id="saveProfile">保存</button>
              <button class="iconbtn" id="resetApp" title="全データ削除">🗑 全消去</button>
            </div>
          </div>
        </div>
      </div>
    </div>`;
  document.getElementById('saveProfile').onclick = ()=>{
    const name = document.getElementById('setName').value.trim()||'あなた';
    let handle = document.getElementById('setHandle').value.trim()||'you';
    handle = handle.replace(/[^0-9a-zA-Z_]/g,'').slice(0,15);
    const bio = document.getElementById('setBio').value.slice(0,160);
    u.name=name; u.handle=handle; u.bio=bio; u.avatar=avatarData(name); save(); alert('保存しました'); renderProfile('me');
  };
  document.getElementById('resetApp').onclick = ()=>{
    if(confirm('ローカル保存のデータをすべて削除します。よろしいですか？')){
      localStorage.removeItem(DBKEY); location.reload();
    }
  };
}
function renderSearch(){
  setTitle('検索');
  document.getElementById('composer').style.display='none';
  const el = document.getElementById('timeline');
  const params = new URLSearchParams((location.hash.split('?')[1]||''));
  const q = (params.get('q')||'').trim();
  const results = q ? db.posts.filter(p=>{
    if(p.type==='reply') return false;
    const body = p.text.toLowerCase();
    const qq = q.toLowerCase();
    const tags = p.tags.map(t=>t.toLowerCase());
    return body.includes(qq) || tags.includes(q.replace(/^#/,'').toLowerCase());
  }) : [];
  el.innerHTML = `<div class="small" style="padding:12px 16px">検索: <strong>${escapeHTML(q)}</strong>（${results.length}件）</div>`;
  if(!results.length){ el.innerHTML += `<div style="padding:16px">投稿がありません。</div>`; return; }
  results.forEach(p=>document.getElementById('timeline').appendChild(postNode(p)));
}

function renderFeed({container, filter}={}){
  const el = container || document.getElementById('timeline');
  el.innerHTML = '';
  (db.posts.filter(filter||(()=>true))).forEach(p=> el.appendChild(postNode(p)));
}

function setTitle(t){
  document.getElementById('routeTitle').textContent = t;
}

/* ========= Post Node ========= */
function postNode(p,{expanded=false}={}){
  const u = getUser(p.userId) || me();
  const wrap = document.createElement('article'); wrap.className='post';
  const isMine = (p.userId===me().id);
  const isRT = (p.type==='retweet');
  const isReply = (p.type==='reply');
  const userLine = `
    <span class="name">${escapeHTML(u.name)}</span>
    <span class="handle">@${u.handle}</span>
    <span class="dot">·</span>
    <a class="time" href="#/post/${p.id}" title="${new Date(p.ts).toLocaleString()}">${timeAgo(p.ts)}</a>
    ${isReply?`<span class="badge">返信</span>`:''}
  `;
  wrap.innerHTML = `
    <div class="avatar"><img src="${u.avatar}" alt=""></div>
    <div>
      <div class="meta">${userLine}</div>
      <div class="text">${formatText(p.text)}</div>
      ${renderImages(p.images)}
      <div class="actions">
        <button class="iconbtn" title="返信">💬 <span>${p.replies||0}</span></button>
        <button class="iconbtn" title="リツイート">🔁 <span>${p.rts.length}</span></button>
        <button class="iconbtn" title="いいね">❤️ <span>${p.likes.length}</span></button>
        <button class="iconbtn" title="共有">🔗</button>
        ${isMine?`<button class="iconbtn" title="削除">🗑</button>`:''}
      </div>
    </div>`;
  const [replyBtn, rtBtn, likeBtn, shareBtn, delBtn] = wrap.querySelectorAll('.iconbtn');

  replyBtn.onclick = ()=> quickReply(p.id);
  rtBtn.onclick = ()=>{ rtToggle(p.id); rerenderSelf(); }
  likeBtn.onclick = ()=>{ likeToggle(p.id); rerenderSelf(); }
  shareBtn.onclick = async ()=>{
    const url = location.origin+location.pathname+'#/post/'+p.id;
    if(navigator.share){ try{ await navigator.share({title:document.title,url}); }catch{} }
    else{ await navigator.clipboard.writeText(url); alert('URLをコピーしました'); }
  };
  if(delBtn) delBtn.onclick = ()=>{ if(confirm('削除しますか？')){ removePost(p.id); wrap.remove(); } };

  function rerenderSelf(){
    const fresh = findPost(p.id); if(!fresh){ wrap.remove(); return; }
    wrap.replaceWith(postNode(fresh,{expanded}));
    renderTrends(); // counts may change
  }
  return wrap;
}

function formatText(s){
  const safe = escapeHTML(s);
  return safe
    .replace(hashtagRe, (_,sp,tag)=> `${sp}<a href="#/search?q=%23${encodeURIComponent(tag)}">#${tag}</a>`)
    .replace(mentionRe,  (_,sp,id)=> `${sp}<a href="#/profile/${id}">@${id}</a>`);
}

function renderImages(imgs){
  if(!imgs || !imgs.length) return '';
  const n = Math.min(imgs.length,4);
  const cls = n===1?'cols-1':n===2?'cols-2':'cols-3';
  let html = `<div class="grid ${cls}">`;
  imgs.slice(0,4).forEach(src=>{
    html += `<div class="thumb"><img src="${src}" alt=""></div>`;
  });
  html += `</div>`;
  return html;
}

/* ========= Quick Reply ========= */
function quickReply(postId){
  const p = findPost(postId);
  const text = prompt('返信を入力：');
  if(!text) return;
  replyTo(postId, text.slice(0,280), []);
  go('#/post/'+postId);
}

/* ========= Trends ========= */
function renderTrends(inExplore=false){
  const area = document.getElementById('trends');
  const weekAgo = Date.now() - 7*24*3600*1000;
  const tags = {};
  db.posts.filter(p=>p.ts>=weekAgo && p.type!=='reply').forEach(p=>{
    for(const t of p.tags){ tags[t] = (tags[t]||0)+1; }
  });
  const sorted = Object.entries(tags).sort((a,b)=>b[1]-a[1]).slice(0,10);
  if(!sorted.length){ area.innerHTML = `<div class="small">まだトレンドはありません。</div>`; return; }
  area.innerHTML = sorted.map(([t,n])=>`
    <div style="padding:8px 6px;display:flex;justify-content:space-between;align-items:center">
      <a href="#/search?q=%23${encodeURIComponent(t)}">#${t}</a>
      <span class="small">${n}件</span>
    </div>`).join('');
  if(inExplore){
    const el = document.getElementById('timeline');
    sorted.forEach(([t])=>{
      const h = document.createElement('div');
      h.innerHTML = `<div style="padding:8px 16px;font-weight:800">#${t}</div>`;
      el.appendChild(h);
      db.posts.filter(p=>p.tags.includes(t)).forEach(p=>el.appendChild(postNode(p)));
    });
  }
}

/* ========= Helpers ========= */
function autoResize(ta){
  ta.style.height = 'auto';
  ta.style.height = Math.min(300, ta.scrollHeight)+'px';
}
function timeAgo(ts){
  const s = Math.floor((now()-ts)/1000);
  if(s<60) return `${s}秒`;
  const m = Math.floor(s/60); if(m<60) return `${m}分`;
  const h = Math.floor(m/60); if(h<24) return `${h}時間`;
  const d = Math.floor(h/24); if(d<7) return `${d}日`;
  return new Date(ts).toLocaleDateString();
}
function readFile(file){
  return new Promise((res,rej)=>{
    const r=new FileReader();
    r.onload=()=>res(r.result);
    r.onerror=rej;
    r.readAsDataURL(file);
  });
}
</script>
</body>
</html>
