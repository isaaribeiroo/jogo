
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NIGHTMARE - The Forsaken</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050609;color:white;
 font-family:Arial,sans-serif;overflow:hidden;
}
#menu{
 position:absolute;inset:0;z-index:10;
 background:linear-gradient(#050509dd,#080a12ee),
 radial-gradient(circle at center,#39202d,#030408);
 display:flex;align-items:center;justify-content:center;
 text-align:center;
}
.panel{
 width:min(440px,94%);padding:25px;
 background:#11131bea;border:1px solid #762d42;
 border-radius:15px;box-shadow:0 0 40px #a00a2b44;
}
h1{color:#ed304d;font-size:35px;letter-spacing:3px}
h2{color:#ff5368}
button{
 background:#9e1834;color:white;border:0;
 padding:13px 17px;border-radius:7px;
 margin:5px;cursor:pointer;font-weight:bold;
}
button:hover{background:#d52b50}
input{
 padding:12px;background:#20232d;color:white;
 border:1px solid #555;border-radius:7px;width:90%;
 margin:7px;
}
#game{position:absolute;inset:0;display:none}
#hud{
 position:absolute;top:10px;left:10px;z-index:4;
 background:#080a10cc;padding:12px;border-radius:9px;
}
#shop{
 display:none;position:absolute;z-index:8;
 top:50%;left:50%;transform:translate(-50%,-50%);
 background:#11131bf5;padding:20px;border:1px solid #9e1834;
 border-radius:12px;width:min(350px,95%);
 text-align:center;
}
#controls{
 position:absolute;bottom:20px;left:10px;right:10px;
 display:none;justify-content:space-between;z-index:5;
 pointer-events:none;
}
#controls button{pointer-events:auto;width:65px;height:60px;
 background:#333b;border:1px solid #aaa8;font-size:20px}
#message{
 position:absolute;bottom:90px;left:0;right:0;
 text-align:center;color:#ff657a;font-size:19px;
 pointer-events:none;
}
#close{background:#555}
</style>
</head>

<body>

<div id="menu">
 <div class="panel">
  <h1>NIGHTMARE</h1>
  <h3>THE FORSAKEN</h3>
  <p>10 jogadores. Uma floresta. Uma criatura.</p>

  <button onclick="startGame(false)">JOGAR</button>
  <button onclick="startGame(true)">2 JOGADORES NO PC</button>

  <hr>
  <h3>🌐 MULTIPLAYER</h3>
  <button onclick="createRoom(false)">CRIAR SALA PÚBLICA</button>
  <button onclick="createRoom(true)">CRIAR SALA PRIVADA</button>

  <input id="roomCode" placeholder="Código da sala">
  <button onclick="joinRoom()">ENTRAR NA SALA</button>

  <hr>
  <button onclick="openShop()">🛒 LOJA</button>
  <p>💰 Nightmare Coins: <span id="coins">500</span></p>
  <p style="color:#999;font-size:11px">
   Protótipo inicial • Versão 0.1
  </p>
 </div>
</div>

<div id="game">
 <div id="hud">
  <b style="color:#f34b67">NIGHTMARE</b><br>
  💰 <span id="gameCoins">500</span> NC<br>
  ❤️ Vida: <span id="health">100</span><br>
  👥 Jogadores: <span id="players">1</span>/10<br>
  <button onclick="openShop()">LOJA</button>
  <button onclick="exitGame()">SAIR</button>
 </div>

 <div id="message">ENCONTRE A SAÍDA. NÃO DEIXE A CRIATURA TE PEGAR.</div>

 <div id="controls">
  <div>
   <button id="left">◀</button>
   <button id="back">▼</button>
   <button id="right">▶</button>
   <button id="forward">▲</button>
  </div>
  <button id="run">🏃</button>
 </div>
</div>

<div id="shop">
 <h2>🛒 LOJA NIGHTMARE</h2>
 <p>Suas moedas: <span id="shopCoins">500</span> NC</p>

 <button onclick="buy('Lanterna',100)">🔦 Lanterna melhorada - 100 NC</button>
 <button onclick="buy('Roupa preta',150)">🥷 Roupa preta - 150 NC</button>
 <button onclick="buy('Máscara',200)">🎭 Máscara - 200 NC</button>
 <button onclick="buy('Velocidade',250)">⚡ Velocidade - 250 NC</button>
 <button onclick="buy('Armadura',300)">🛡️ Armadura - 300 NC</button>

 <hr>
 <button id="close" onclick="closeShop()">FECHAR</button>
</div>

<script>
let scene,camera,renderer,clock;
let player,player2,monster;
let coins=500,health=100;
let dual=false,playing=false;
let owned=[];
let keys={};
let speed=0.12;
let room="LOCAL";

const menu=document.getElementById("menu");
const game=document.getElementById("game");

function updateCoins(){
 document.getElementById("coins").textContent=coins;
 document.getElementById("gameCoins").textContent=coins;
 document.getElementById("shopCoins").textContent=coins;
}

function createRoom(privateRoom){
 room=Math.random().toString(36).substring(2,8).toUpperCase();
 alert((privateRoom?"Sala privada":"Sala pública")+
 "\nCódigo: "+room+
 "\n\nNo multiplayer online, este código será gerenciado pelo servidor.");
}

function joinRoom(){
 let code=document.getElementById("roomCode").value;
 if(!code.trim()){alert("Digite um código!");return}
 room=code.toUpperCase();
 alert("Solicitação de entrada na sala: "+room+
 "\nA conexão online precisa do servidor multiplayer.");
}

function openShop(){
 document.getElementById("shop").style.display="block";
 updateCoins();
}
function closeShop(){
 document.getElementById("shop").style.display="none";
}

function buy(item,price){
 if(owned.includes(item)){
  alert("Você já possui este item!");
  return;
 }
 if(coins<price){
  alert("Moedas insuficientes!");
  return;
 }
 coins-=price;
 owned.push(item);
 if(item==="Velocidade")speed=0.19;
 if(item==="Armadura")health=Math.min(150,health+50);
 updateCoins();
 alert("Você comprou: "+item+"!");
}

function startGame(twoPlayers){
 dual=twoPlayers;
 menu.style.display="none";
 game.style.display="block";
 playing=true;
 init3D();
 document.getElementById("players").textContent=dual?2:1;
 if(innerWidth<800){
  document.getElementById("controls").style.display="flex";
 }
}

function init3D(){
 if(renderer){
  renderer.dispose();
  game.querySelector("canvas")?.remove();
 }

 scene=new THREE.Scene();
 scene.background=new THREE.Color(0x080a12);
 scene.fog=new THREE.FogExp2(0x080a12,0.035);

 renderer=new THREE.WebGLRenderer({antialias:true});
 renderer.setPixelRatio(Math.min(devicePixelRatio,2));
 renderer.setSize(innerWidth,innerHeight);
 renderer.shadowMap.enabled=true;
 renderer.shadowMap.type=THREE.PCFSoftShadowMap;
 game.appendChild(renderer.domElement);

 clock=new THREE.Clock();

 const ground=new THREE.Mesh(
  new THREE.PlaneGeometry(200,200),
  new THREE.MeshStandardMaterial({color:0x20251e})
 );
 ground.rotation.x=-Math.PI/2;
 ground.receiveShadow=true;
 scene.add(ground);

 const ambient=new THREE.HemisphereLight(0x71809a,0x17100d,0.55);
 scene.add(ambient);

 const moon=new THREE.DirectionalLight(0x91a5d0,1.2);
 moon.position.set(20,35,10);
 moon.castShadow=true;
 scene.add(moon);

 const fire=new THREE.PointLight(0xff321b,4,18);
 fire.position.set(0,4,0);
 scene.add(fire);

 // Floresta
 for(let i=0;i<100;i++){
  const x=(Math.random()-0.5)*100;
  const z=(Math.random()-0.5)*100;
  if(Math.abs(x)<5&&Math.abs(z)<5)continue;

  const height=4+Math.random()*8;
  const trunk=new THREE.Mesh(
   new THREE.CylinderGeometry(.3,.5,height,7),
   new THREE.MeshStandardMaterial({color:0x292019})
  );
  trunk.position.set(x,height/2,z);
  trunk.castShadow=true;
  scene.add(trunk);

  const leaves=new THREE.Mesh(
   new THREE.ConeGeometry(2.8,7,7),
   new THREE.MeshStandardMaterial({color:0x101d18})
  );
  leaves.position.set(x,height+2,z);
  leaves.castShadow=true;
  scene.add(leaves);
 }

 // Casa abandonada
 const house=new THREE.Mesh(
  new THREE.BoxGeometry(12,7,10),
  new THREE.MeshStandardMaterial({color:0x29242a})
 );
 house.position.set(0,3.5,-18);
 house.castShadow=true;
 scene.add(house);

 // Porta
 const door=new THREE.Mesh(
  new THREE.BoxGeometry(2.5,4,.3),
  new THREE.MeshStandardMaterial({color:0x100d0d})
 );
 door.position.set(0,2,-12.85);
 scene.add(door);

 player=createPlayer(0x3498db,-2);
 player2=createPlayer(0x27ae60,2);

 // Monstro
 monster=new THREE.Group();
 const body=new THREE.Mesh(
  new THREE.BoxGeometry(1.4,3,1),
  new THREE.MeshStandardMaterial({
   color:0x170b12,roughness:1
  })
 );
 body.position.y=1.5;
 monster.add(body);

 const eyes=new THREE.Mesh(
  new THREE.BoxGeometry(.65,.2,.15),
  new THREE.MeshBasicMaterial({color:0xff0000})
 );
 eyes.position.set(0,2.2,.53);
 monster.add(eyes);
 monster.position.set(10,0,-15);
 scene.add(monster);

 camera=new THREE.PerspectiveCamera(
  70,innerWidth/innerHeight,.1,300
 );

 animate();
}

function createPlayer(color,x){
 const group=new THREE.Group();

 const material=new THREE.MeshStandardMaterial({
  color,roughness:.65
 });

 const body=new THREE.Mesh(
  new THREE.BoxGeometry(.9,1.4,.5),material
 );
 body.position.y=1.2;
 body.castShadow=true;
 group.add(body);

 const head=new THREE.Mesh(
  new THREE.SphereGeometry(.38,16,16),
  new THREE.MeshStandardMaterial({color:0xe4bd9e})
 );
 head.position.y=2.15;
 group.add(head);

 const legs=new THREE.Mesh(
  new THREE.BoxGeometry(.7,.8,.4),material
 );
 legs.position.y=.4;
 group.add(legs);

 group.position.set(x,0,5);
 scene.add(group);
 return group;
}

function animate(){
 if(!playing)return;
 requestAnimationFrame(animate);

 const delta=Math.min(clock.getDelta(),.05);
 movePlayer(player,0,delta);

 if(dual)movePlayer(player2,1,delta);

 // Monstro persegue o jogador mais próximo
 let target=player;
 if(dual && monster.position.distanceTo(player2.position)<
 monster.position.distanceTo(player.position)){
  target=player2;
 }

 const direction=new THREE.Vector3()
 .subVectors(target.position,monster.position);
 direction.y=0;

 if(direction.length()>2){
  direction.normalize();
  monster.position.addScaledVector(direction,delta*.9);
  monster.lookAt(target.position.x,0,target.position.z);
 }else{
  health=Math.max(0,health-delta*4);
  document.getElementById("health").textContent=Math.floor(health);
  if(health<=0){
   playing=false;
   alert("A CRIATURA TE ENCONTROU! FIM DE JOGO.");
   exitGame();
   return;
  }
 }

 // Câmera dividida para dois jogadores
 if(dual){
  renderer.setScissorTest(true);
  renderer.setScissor(0,0,innerWidth/2,innerHeight);
  renderer.setViewport(0,0,innerWidth/2,innerHeight);
  followCamera(player);
  renderer.render(scene,camera);

  renderer.setScissor(innerWidth/2,0,innerWidth/2,innerHeight);
  renderer.setViewport(innerWidth/2,0,innerWidth/2,innerHeight);
  followCamera(player2);
  renderer.render(scene,camera);
  renderer.setScissorTest(false);
 }else{
  renderer.setViewport(0,0,innerWidth,innerHeight);
  followCamera(player);
  renderer.render(scene,camera);
 }
}

function movePlayer(p,id,delta){
 let forward=0,side=0;
 const factor=delta*60*speed;

 if(id===0){
  if(keys["KeyW"])forward++;
  if(keys["KeyS"])forward--;
  if(keys["KeyA"])side--;
  if(keys["KeyD"])side++;
 }else{
  if(keys["ArrowUp"])forward++;
  if(keys["ArrowDown"])forward--;
  if(keys["ArrowLeft"])side--;
  if(keys["ArrowRight"])side++;
 }

 if(keys["Space"]&&id===0)forward+=1;

 p.position.z-=forward*factor;
 p.position.x+=side*factor;

 p.position.x=Math.max(-90,Math.min(90,p.position.x));
 p.position.z=Math.max(-90,Math.min(90,p.position.z));

 if(forward||side){
  p.rotation.y=Math.atan2(side,-forward);
 }
}

function followCamera(p){
 const offset=dual?6:8;
 camera.position.set(
  p.position.x,
  p.position.y+4,
  p.position.z+offset
 );
 camera.lookAt(p.position.x,p.position.y+1,p.position.z-3);
}

function exitGame(){
 playing=false;
 game.style.display="none";
 menu.style.display="flex";
 document.getElementById("controls").style.display="none";
}

window.addEventListener("keydown",e=>{
 keys[e.code]=true;
});
window.addEventListener("keyup",e=>{
 keys[e.code]=false;
});

function mobileButton(id,key){
 const el=document.getElementById(id);
 el.addEventListener("touchstart",e=>{
  e.preventDefault();keys[key]=true;
 },{passive:false});
 el.addEventListener("touchend",e=>{
  e.preventDefault();keys[key]=false;
 },{passive:false});
 el.addEventListener("mousedown",()=>keys[key]=true);
 el.addEventListener("mouseup",()=>keys[key]=false);
 el.addEventListener("mouseleave",()=>keys[key]=false);
}

mobileButton("forward","KeyW");
mobileButton("back","KeyS");
mobileButton("left","KeyA");
mobileButton("right","KeyD");
mobileButton("run","Space");

window.addEventListener("resize",()=>{
 if(!renderer)return;
 renderer.setSize(innerWidth,innerHeight);
 if(camera){
  camera.aspect=innerWidth/innerHeight;
  camera.updateProjectionMatrix();
 }
});

updateCoins();
</script>
</body>
</html>
