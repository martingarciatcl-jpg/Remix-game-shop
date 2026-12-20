<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>REMIX — Game Store</title>
<style>
:root{--bg:#090711;--panel:#151020;--line:#ffffff20;--muted:#aaa1b7;--pink:#ff4dd8;--purple:#9857ff}
*{box-sizing:border-box}
body{margin:0;color:#f8f3ff;font:15px/1.5 system-ui,sans-serif;background:radial-gradient(ellipse at 80% 0%,#58277966,transparent 35%),radial-gradient(ellipse at 10% 40%,#28205c66,transparent 35%),var(--bg)}
button,input{font:inherit}
button{cursor:pointer;color:inherit}
header{position:sticky;top:0;z-index:5;display:flex;align-items:center;gap:14px;padding:14px 5%;background:#090711e8;border-bottom:1px solid var(--line);backdrop-filter:blur(15px)}
.logo{font-size:23px;font-weight:950;letter-spacing:2px}.logo b{color:var(--pink)}
.search{flex:1;max-width:500px;margin:auto}
input{width:100%;padding:12px 15px;border-radius:12px;color:white;background:#ffffff0b;border:1px solid var(--line);outline:none}
.btn{border:0;border-radius:11px;padding:11px 15px;font-weight:800;background:linear-gradient(110deg,#8a44f4,#ed3fc5)}
main{width:min(1200px,91vw);margin:auto}
.hero{margin:30px 0;padding:clamp(28px,6vw,65px);min-height:290px;border:1px solid var(--line);border-radius:24px;display:flex;align-items:center;overflow:hidden;background:linear-gradient(100deg,#170e25ee,#281144cc),url('https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1400&q=85') center/cover}
.hero div{max-width:590px}.tag{color:#e8a4ff;text-transform:uppercase;letter-spacing:2px;font-size:12px;font-weight:900}
h1{font-size:clamp(42px,8vw,75px);line-height:1;margin:10px 0}
p,.muted{color:var(--muted)}
.toolbar{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:22px 0}
.toolbar h2{margin:0}
.filters{display:flex;gap:8px;overflow:auto;padding:2px 0 15px}
.chip{white-space:nowrap;border:1px solid var(--line);border-radius:999px;background:#ffffff0b;padding:8px 13px}
.chip.active{border-color:#d282ff;background:#9c4be755}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(195px,1fr));gap:15px;padding-bottom:50px}
.card{background:#151020;border:1px solid var(--line);border-radius:16px;overflow:hidden;transition:.2s}
.card:hover{transform:translateY(-4px);border-color:#c366ff99}
.cover{height:150px;display:grid;place-items:center;position:relative;background:linear-gradient(135deg,#40205f,#191226);background-size:cover;background-position:center}
.cover:after{content:"";position:absolute;inset:0;background:linear-gradient(0deg,#100b19aa,transparent 70%)}
.cover span{z-index:1;font-size:48px;text-shadow:0 3px 20px #000}
.body{padding:13px}.body h3{margin:0;font-size:16px}
.meta{color:var(--muted);font-size:12px;margin-top:3px}
.bottom{display:flex;justify-content:space-between;align-items:center;gap:6px;margin-top:13px}
.price{font-weight:900;color:#e8c1ff}
.small{border:0;border-radius:9px;background:#ffffff14;padding:8px 10px}
.empty{text-align:center;padding:40px;color:var(--muted);grid-column:1/-1}
dialog{width:min(440px,92vw);color:white;background:#171020;border:1px solid #ffffff30;border-radius:18px;padding:23px}
dialog::backdrop{background:#05030acc;backdrop-filter:blur(4px)}
.line{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid var(--line);padding:10px 0}
.actions{display:flex;gap:10px;margin-top:16px}.actions button{flex:1}
.secondary{border:1px solid var(--line);border-radius:10px;background:#ffffff12;padding:10px}
footer{text-align:center;color:var(--muted);border-top:1px solid var(--line);padding:25px}
@media(max-width:600px){header{flex-wrap:wrap}.search{order:3;flex-basis:100%}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.cover{height:115px}}
</style>
</head>
<body>
<header>
  <div class="logo">RE<b>MIX</b></div>
  <div class="search"><input id="search" placeholder="Search 200+ games..." aria-label="Search games"></div>
  <button class="btn" id="cartButton">🛒 Cart <span id="count">0</span></button>
</header>

<main>
  <section class="hero">
    <div>
      <div class="tag">Your game night starts here</div>
      <h1>Find your<br>next obsession.</h1>
      <p>Explore the Remix collection, discover new favorites, and build your game library.</p>
      <button class="btn" onclick="document.querySelector('#catalog').scrollIntoView({behavior:'smooth'})">Explore games ↓</button>
    </div>
  </section>

  <section id="catalog">
    <div class="toolbar"><h2>Explore the collection</h2><span class="muted" id="resultCount"></span></div>
    <div class="filters" id="filters"></div>
    <div class="grid" id="games"></div>
  </section>
</main>
<footer>REMIX · Fan-made demo · Sample prices in JOD · No real payments</footer>
<dialog id="details"></dialog>
<dialog id="cartDialog"></dialog>

<script>
const groups = {
  "Action": `Grand Theft Auto V|Grand Theft Auto: San Andreas|Red Dead Redemption 2|Marvel's Spider-Man Remastered|Marvel's Spider-Man 2|Marvel's Spider-Man: Miles Morales|Batman: Arkham Knight|Batman: Arkham City|Assassin's Creed Valhalla|Assassin's Creed Mirage|Assassin's Creed Odyssey|Assassin's Creed Origins|Ghost of Tsushima|God of War|God of War Ragnarök|Horizon Zero Dawn|Horizon Forbidden West|The Last of Us Part I|The Last of Us Part II|Uncharted 4|Uncharted: The Lost Legacy|Days Gone|Control|Alan Wake 2|Death Stranding|Sekiro: Shadows Die Twice|Devil May Cry 5|Star Wars Jedi: Survivor`,
  "Shooter": `Fortnite|Apex Legends|Overwatch 2|Counter-Strike 2|Valorant|Call of Duty: Modern Warfare III|Call of Duty: Black Ops 6|Call of Duty: Warzone|Rainbow Six Siege|Destiny 2|Halo Infinite|DOOM Eternal|DOOM|Titanfall 2|Battlefield 1|Battlefield 2042|Borderlands 3|Borderlands 2|Far Cry 6|Far Cry 5|The Finals|PUBG: Battlegrounds|Team Fortress 2|Left 4 Dead 2|Metro Exodus|Prey|BioShock Infinite|Payday 2`,
  "Sports": `EA SPORTS FC 25|EA SPORTS FC 24|FIFA 23|eFootball|Rocket League|NBA 2K25|NBA 2K24|Madden NFL 25|Madden NFL 24|WWE 2K25|WWE 2K24|UFC 5|MLB The Show 24|PGA Tour 2K23|Tony Hawk's Pro Skater 1 + 2|Football Manager 2025|Football Manager 2024|Tennis World Tour 2|Riders Republic|Wii Sports|NBA 2K23|EA Sports FC 24 Ultimate Team|F1 Manager 2024|Everybody's Golf|TopSpin 2K25|NHL 25|NHL 24|Super Mega Baseball 4`,
  "Racing": `Forza Horizon 5|Forza Horizon 4|Forza Motorsport|Gran Turismo 7|The Crew Motorfest|The Crew 2|Need for Speed Unbound|Need for Speed Heat|Need for Speed Payback|F1 24|F1 23|Assetto Corsa|Assetto Corsa Competizione|Dirt Rally 2.0|Wreckfest|Trackmania|BeamNG.drive|Hot Wheels Unleashed 2|Burnout Paradise Remastered|Project CARS 2|Automobilista 2|CarX Drift Racing Online|SnowRunner|MudRunner|Art of Rally|GRID Legends|LEGO 2K Drive|Pacific Drive`,
  "RPG": `Elden Ring|Baldur's Gate 3|Cyberpunk 2077|The Witcher 3: Wild Hunt|Final Fantasy VII Remake|Final Fantasy XVI|Final Fantasy XIV|Final Fantasy XV|Persona 5 Royal|Persona 3 Reload|Dragon's Dogma 2|Dragon Age: Inquisition|Dragon Age: The Veilguard|The Elder Scrolls V: Skyrim|The Elder Scrolls Online|Fallout 4|Fallout: New Vegas|Starfield|Mass Effect Legendary Edition|Diablo IV|Diablo III|Path of Exile|Dark Souls III|Dark Souls Remastered|Demon's Souls|Monster Hunter: World|Monster Hunter Rise|Kingdom Come: Deliverance II`,
  "Adventure": `Hogwarts Legacy|Tomb Raider|Rise of the Tomb Raider|Shadow of the Tomb Raider|It Takes Two|A Way Out|Stray|Life Is Strange|Life Is Strange: True Colors|Detroit: Become Human|Beyond: Two Souls|Until Dawn|The Quarry|Firewatch|Journey|Outer Wilds|Sea of Thieves|Subnautica|No Man's Sky|The Walking Dead|Sifu|Kena: Bridge of Spirits|The Talos Principle 2|Indiana Jones and the Great Circle|Little Nightmares II|Inside|Planet of Lana|The Forgotten City`,
  "Simulation": `Minecraft|The Sims 4|Stardew Valley|Cities: Skylines|Cities: Skylines II|Planet Zoo|Planet Coaster|House Flipper 2|PowerWash Simulator|Euro Truck Simulator 2|American Truck Simulator|Microsoft Flight Simulator|Farming Simulator 25|Farming Simulator 22|Two Point Campus|Two Point Hospital|Cooking Simulator|The Forest|Sons of the Forest|Terraria|Unpacking|DAVE THE DIVER|Palworld|Satisfactory|Factorio|RimWorld|Oxygen Not Included|Kerbal Space Program`,
  "Strategy": `Age of Empires IV|Age of Empires II: Definitive Edition|Civilization VI|Civilization VII|XCOM 2|Total War: Warhammer III|Total War: Three Kingdoms|Crusader Kings III|Europa Universalis IV|Hearts of Iron IV|Stellaris|Company of Heroes 3|StarCraft II|Warcraft III: Reforged|Into the Breach|Slay the Spire|Balatro|Hades|Hades II|Vampire Survivors|Plants vs. Zombies|The Banner Saga|Frostpunk|Frostpunk 2|Against the Storm|They Are Billions|Darkest Dungeon|Loop Hero`
};

const icons={Action:"⚔️",Shooter:"🎯",Sports:"⚽",Racing:"🏎️",RPG:"🐉",Adventure:"🧭",Simulation:"🏡",Strategy:"♟️"};
const photo="https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=700&q=80";
const games=Object.entries(groups).flatMap(([genre,list])=>list.split("|").map(name=>({name,genre})));
let genre="All",cart=[];
const grid=document.querySelector("#games"), search=document.querySelector("#search");
const filters=document.querySelector("#filters");

["All",...Object.keys(groups)].forEach(g=>{
  const b=document.createElement("button"); b.className="chip"+(g==="All"?" active":""); b.textContent=g;
  b.onclick=()=>{genre=g;document.querySelectorAll(".chip").forEach(x=>x.classList.toggle("active",x.textContent===g));render()};
  filters.append(b);
});

// Example prices only; these are not live shop prices.
function price(game){
  if(["Fortnite","Rocket League","Apex Legends","Overwatch 2","Counter-Strike 2","Valorant","The Finals","PUBG: Battlegrounds","Team Fortress 2","eFootball"].includes(game.name))return 0;
  let hash=0; for(const c of game.name)hash=(hash+c.charCodeAt(0))%19;
  return [9.99,14.99,19.99,24.99,29.99,34.99,39.99,44.99,49.99,59.99,64.99,69.99][hash%12];
}
function money(n){return n===0?"Free":"JOD "+n.toFixed(2)}

function render(){
  const q=search.value.toLowerCase().trim();
  const shown=games.filter(g=>(genre==="All"||g.genre===genre)&&g.name.toLowerCase().includes(q));
  document.querySelector("#resultCount").textContent=shown.length+" games";
  grid.innerHTML=shown.length?shown.map(g=>{
    const i=games.indexOf(g);
    return `<article class="card">
      <div class="cover" id="cover${i}" style="background-image:linear-gradient(#130b2040,#130b2070),url('${photo}')"><span>${icons[g.genre]}</span></div>
      <div class="body"><h3>${g.name}</h3><div class="meta">${g.genre} · Check platform availability</div>
      <div class="bottom"><span class="price">${money(price(g))}</span><button class="small" onclick="showDetails(${i})">Details</button></div></div>
    </article>`;
  }).join(""):`<div class="empty">No games found. Try a different search or category.</div>`;
  // Try to load a real Steam thumbnail; the photo background stays as a fallback.
  shown.slice(0,24).forEach(g=>{
    const i=games.indexOf(g), el=document.querySelector("#cover"+i);
    fetch("https://store.steampowered.com/api/storesearch/?term="+encodeURIComponent(g.name)+"&l=english&cc=jo")
      .then(r=>r.json()).then(data=>{
        const match=data.items?.find(x=>x.name.toLowerCase()===g.name.toLowerCase())||data.items?.[0];
        if(match?.tiny_image&&el)el.style.backgroundImage=`linear-gradient(#130b2030,#130b2050),url("${match.tiny_image}")`;
      }).catch(()=>{});
  });
}
function showDetails(i){
  const g=games[i],d=document.querySelector("#details");
  d.innerHTML=`<div style="font-size:48px">${icons[g.genre]}</div><div class="tag">${g.genre}</div>
    <h2>${g.name}</h2><p>Browse this game in the Remix demo store. Platform availability and prices may vary by store and region.</p>
    <p class="price">${money(price(g))}</p><p class="muted">Sample price only · Prices are not live listings.</p>
    <div class="actions"><button class="secondary" onclick="this.closest('dialog').close()">Back</button><button class="btn" onclick="add(${i})">Add to cart</button></div>`;
  d.showModal();
}
function add(i){cart.push(games[i]);document.querySelector("#count").textContent=cart.length;document.querySelector("#details").close()}
document.querySelector("#cartButton").onclick=showCart;
function showCart(){
  const d=document.querySelector("#cartDialog"),total=cart.reduce((s,g)=>s+price(g),0);
  d.innerHTML=`<h2>Your cart</h2>${cart.length?cart.map((g,i)=>`<div class="line"><span>${g.name}</span><span>${money(price(g))} <button class="small" onclick="removeItem(${i})">×</button></span></div>`).join(""):`<p class="muted">Your cart is empty.</p>`}
    <p><b>Total: ${money(total)}</b></p><p class="muted">Demo checkout only. No payment or card details are collected.</p>
    <div class="actions"><button class="secondary" onclick="this.closest('dialog').close()">Keep browsing</button><button class="btn" onclick="checkout()" ${cart.length?"":"disabled"}>Demo checkout</button></div>`;
  d.showModal();
}
function removeItem(i){cart.splice(i,1);document.querySelector("#count").textContent=cart.length;showCart()}
function checkout(){alert("Demo only — no payment was taken. Thanks for visiting Remix!");cart=[];document.querySelector("#count").textContent=0;document.querySelector("#cartDialog").close()}
search.addEventListener("input",render);
render();
</script>
</body>
</html>
