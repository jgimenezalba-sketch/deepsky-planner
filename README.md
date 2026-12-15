
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d18">
<title>DeepSky Planner</title>
<style>
:root {
  --bg:#080d18;--panel:#111b2c;--panel2:#15243a;
  --line:#263954;--blue:#55aaff;--text:#eaf1ff;
  --muted:#91a3bf;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);
font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{height:72px;display:flex;align-items:center;justify-content:space-between;
padding:0 22px;border-bottom:1px solid var(--line);background:#0b1423;
position:sticky;top:0;z-index:5}
.brand{display:flex;align-items:center;gap:12px}
.logo{font-size:30px}
.brand h1{font-size:18px;margin:0}
.brand small{font-size:10px;color:var(--muted);letter-spacing:1.5px}
nav{display:flex;gap:7px;overflow-x:auto;padding:12px 16px;
border-bottom:1px solid var(--line);background:#0b1423}
nav button,.filter{
background:transparent;color:var(--muted);border:1px solid transparent;
padding:10px 13px;border-radius:9px;white-space:nowrap;cursor:pointer}
nav button.active,nav button:hover,.filter.active{
color:white;background:#193252;border-color:#315783}
main{max-width:1100px;margin:auto;padding:25px 18px 60px}
.hero{padding:27px;border:1px solid #24446d;border-radius:17px;
background:linear-gradient(120deg,#102b4b,#111b2c 75%)}
.eyebrow{color:var(--blue);font-size:11px;letter-spacing:2px}
h2{font-size:26px;margin:10px 0}
p{color:var(--muted);line-height:1.6}
.section-head{display:flex;justify-content:space-between;
align-items:center;gap:12px;flex-wrap:wrap;margin:28px 0 15px}
.section-head h2{font-size:19px;margin:0}
.stats,.catalog{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:13px}
.card{background:var(--panel);border:1px solid var(--line);
border-radius:13px;padding:17px;cursor:pointer;transition:.2s}
.card:hover{border-color:var(--blue);transform:translateY(-2px)}
.card .symbol{font-size:27px}
.card h3{margin:12px 0 5px;font-size:17px}
.card p{font-size:12px;margin:5px 0}
.tag{display:inline-block;background:#1a3453;color:#8dc5ff;
padding:5px 8px;border-radius:6px;font-size:11px;margin:7px 4px 0 0}
.search{width:100%;padding:14px;background:#101b2c;border:1px solid var(--line);
border-radius:10px;color:white;font-size:15px;outline:none}
.search:focus{border-color:var(--blue)}
.filters{display:flex;gap:7px;flex-wrap:wrap;margin:13px 0 18px}
.detail{background:var(--panel);border:1px solid var(--line);
border-radius:15px;padding:22px;margin-top:18px}
.detail h2{font-size:28px}
.data{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:10px;margin-top:20px}
.datum{background:#0b1423;padding:13px;border-radius:9px}
.datum small{display:block;color:var(--muted);font-size:11px;margin-bottom:7px}
.datum strong{font-size:15px}
.back{background:#193252;color:white;border:1px solid #315783;
padding:10px 15px;border-radius:8px;cursor:pointer}
.empty{text-align:center;padding:35px;color:var(--muted)}
footer{text-align:center;padding:25px;color:#63748f;font-size:11px}
@media(min-width:700px){main{padding-top:35px}.hero{padding:40px}}
</style>
</head>
<body>
<header>
 <div class="brand">
  <div class="logo">🌌</div>
  <div><h1>DeepSky Planner</h1><small>ASTROPHOTOGRAPHY PLATFORM</small></div>
 </div>
 <span style="color:#65b5ff;font-size:12px">BETA 0.2</span>
</header>
<nav id="nav">
 <button class="active" data-page="home">⌂ Home</button>
 <button data-page="catalog">✦ Catalog</button>
 <button data-page="map">◎ Sky Map</button>
 <button data-page="planner">▦ Planner</button>
 <button data-page="gear">⚙ My Gear</button>
</nav>
<main id="app"></main>
<footer>DEEP SKY PLANNER · DARK OBSERVATORY · VERSION 0.2</footer>

<script>
const objects=[
 {name:"Orion Nebula",id:"M42",type:"Nebula",constellation:"Orion",
  mag:"4.0",size:"85 × 60 arcmin",distance:"~1,344 ly",
  ra:"05h 35m 17s",dec:"−05° 23′ 28″",difficulty:"Beginner",
  season:"Winter",description:"A bright diffuse emission nebula and one of the most famous deep-sky imaging targets."},
 {name:"Andromeda Galaxy",id:"M31",type:"Galaxy",constellation:"Andromeda",
  mag:"3.4",size:"190 × 60 arcmin",distance:"~2.5 million ly",
  ra:"00h 42m 44s",dec:"+41° 16′ 09″",difficulty:"Beginner",
  season:"Autumn",description:"The nearest large spiral galaxy to the Milky Way, with an extensive visible disk."},
 {name:"Whirlpool Galaxy",id:"M51",type:"Galaxy",constellation:"Canes Venatici",
  mag:"8.4",size:"11 × 7 arcmin",distance:"~23 million ly",
  ra:"13h 29m 53s",dec:"+47° 11′ 43″",difficulty:"Intermediate",
  season:"Spring",description:"A beautiful interacting galaxy pair with prominent spiral structure."},
 {name:"Great Hercules Cluster",id:"M13",type:"Globular Cluster",constellation:"Hercules",
  mag:"5.8",size:"20 arcmin",distance:"~22,000 ly",
  ra:"16h 41m 41s",dec:"+36° 27′ 36″",difficulty:"Beginner",
  season:"Summer",description:"A spectacular globular cluster containing hundreds of thousands of stars."}
];
let page="home",filter="All",selected=null,query="";
const app=document.getElementById("app");
function go(p){
 page=p;selected=null;
 document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===p));
 render();
}
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>go(b.dataset.page));
function card(o){
 return `<article class="card" onclick="openObject('${o.id}')">
 <div class="symbol">${o.type==="Galaxy"?"🌀":o.type==="Nebula"?"☁️":"✨"}</div>
 <span class="tag">${o.id}</span><span class="tag">${o.type}</span>
 <h3>${o.name}</h3><p>${o.constellation}</p>
 <p>Magnitude ${o.mag} · ${o.size}</p>
 </article>`;
}
function openObject(id){selected=objects.find(o=>o.id===id);render()}
function home(){
 return `<section class="hero"><div class="eyebrow">YOUR PERSONAL OBSERVATORY</div>
 <h2>Explore the universe.</h2>
 <p>Discover deep-sky targets, explore astronomical data and plan your next imaging session.</p>
 <button class="back" onclick="go('catalog')">Explore object catalog →</button></section>
 <div class="section-head"><h2>Observatory overview</h2></div>
 <section class="stats">
 <div class="card"><div class="symbol">✦</div><h3>${objects.length} objects</h3><p>Demo catalog</p></div>
 <div class="card"><div class="symbol">🌀</div><h3>Deep sky</h3><p>Galaxies, nebulae and clusters</p></div>
 <div class="card"><div class="symbol">🔭</div><h3>Imaging tools</h3><p>Planning features coming next</p></div>
 </section>
 <div class="section-head"><h2>Featured targets</h2><button class="back" onclick="go('catalog')">View catalog →</button></div>
 <section class="catalog">${objects.map(card).join("")}</section>`;
}
function detail(o){
 return `<button class="back" onclick="selected=null;render()">← Back to catalog</button>
 <section class="detail"><span class="tag">${o.id}</span><span class="tag">${o.type}</span>
 <h2>${o.name}</h2><p>${o.description}</p>
 <div class="data">
 ${[["Constellation",o.constellation],["Magnitude",o.mag],["Angular size",o.size],
 ["Distance",o.distance],["Right ascension",o.ra],["Declination",o.dec],
 ["Difficulty",o.difficulty],["Best season",o.season]].map(x=>`<div class="datum"><small>${x[0]}</small><strong>${x[1]}</strong></div>`).join("")}
 </div></section>`;
}
function catalog(){
 if(selected)return detail(selected);
 let list=objects.filter(o=>(filter==="All"||o.type===filter)&&
 (o.name+" "+o.id+" "+o.constellation+" "+o.type).toLowerCase().includes(query.toLowerCase()));
 return `<div class="eyebrow">DEEP SKY DATABASE</div><h2>Object Catalog</h2>
 <p>Explore astronomical targets and their key properties.</p>
 <input class="search" placeholder="Search name, Messier, constellation..." value="${query.replace(/"/g,"&quot;")}" oninput="query=this.value;renderCatalog()">
 <div class="filters">${["All","Galaxy","Nebula","Globular Cluster"].map(f=>`<button class="filter ${filter===f?"active":""}" onclick="filter='${f}';render()">${f}</button>`).join("")}</div>
 <div id="results" class="catalog">${list.length?list.map(card).join(""):'<div class="empty">No objects found.</div>'}</div>
 <p style="font-size:11px">Demo dataset. Scientific values are approximate and require source verification before production use.</p>`;
}
function renderCatalog(){
 const input=document.querySelector(".search");
 const pos=input.selectionStart;
 const list=objects.filter(o=>(filter==="All"||o.type===filter)&&
 (o.name+" "+o.id+" "+o.constellation+" "+o.type).toLowerCase().includes(query.toLowerCase()));
 document.getElementById("results").innerHTML=list.length?list.map(card).join(""):'<div class="empty">No objects found.</div>';
 input.focus();input.setSelectionRange(pos,pos);
}
function placeholder(title,icon,desc){
 return `<div class="hero"><div class="eyebrow">COMING NEXT</div><h2>${icon} ${title}</h2><p>${desc}</p><p>This section will be developed in a future version.</p></div>`;
}
function render(){
 app.innerHTML=page==="home"?home():
 page==="catalog"?catalog():
 page==="map"?placeholder("Sky Map","◎","Interactive sky chart with object positions and visibility."):
 page==="planner"?placeholder("Imaging Planner","▦","Plan sessions, targets, dates and imaging conditions."):
 placeholder("My Equipment","⚙","Manage telescopes, cameras, mounts, filters and smart telescopes.");
}
render();
</script>
</body>
</html>
