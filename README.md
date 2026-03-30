<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <title>Zombie Shooter FPS ELITE</title>
  <style>
    body { margin:0; overflow:hidden; }
    #ui { position:absolute; top:10px; left:10px; color:white; font-family:Arial; }
    #menu {
      position:absolute; top:0; left:0; width:100%; height:100%;
      display:flex; align-items:center; justify-content:center;
      background:black; color:white; font-size:30px; cursor:pointer;
    }
    #crosshair {
      position:absolute; top:50%; left:50%;
      width:10px; height:10px; margin-left:-5px; margin-top:-5px;
      border:2px solid white; border-radius:50%;
    }
  </style>
</head>
<body>
<div id="menu">KLIK OM TE STARTEN</div>
<div id="ui"></div>
<div id="crosshair"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r134/three.min.js"></script>
<script>
let scene = new THREE.Scene();
scene.fog = new THREE.Fog(0x000000, 10, 100);

let camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
let renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Lighting
scene.add(new THREE.AmbientLight(0x404040));
let light = new THREE.DirectionalLight(0xffffff,1);
light.position.set(5,10,5);
scene.add(light);

// Textured floor (fake realism)
let texture = new THREE.TextureLoader().load('https://threejsfundamentals.org/threejs/resources/images/checker.png');
texture.wrapS = texture.wrapT = THREE.RepeatWrapping;
texture.repeat.set(20,20);

let floor = new THREE.Mesh(
  new THREE.PlaneGeometry(200,200),
  new THREE.MeshStandardMaterial({map:texture})
);
floor.rotation.x = -Math.PI/2;
scene.add(floor);

// Walls
for(let i=0;i<30;i++){
  let wall = new THREE.Mesh(
    new THREE.BoxGeometry(5,3,1),
    new THREE.MeshStandardMaterial({color:0x777777})
  );
  wall.position.set((Math.random()-0.5)*100,1.5,(Math.random()-0.5)*100);
  scene.add(wall);
}

// Player
let player = new THREE.Object3D();
player.position.y = 1.8;
scene.add(player);
player.add(camera);

let keys={}, bullets=[], zombies=[];
let hp=100, score=0;
let velocityY = 0;
let canJump = true;

// Gun
let gun = new THREE.Mesh(
  new THREE.BoxGeometry(0.3,0.2,1),
  new THREE.MeshStandardMaterial({color:0x111111})
);
gun.position.set(0.5,-0.5,-1);
camera.add(gun);

// Menu
let menu = document.getElementById("menu");
menu.onclick = ()=>{
  menu.style.display="none";
  document.body.requestPointerLock();
};

// Mouse look
document.addEventListener("mousemove", e=>{
  if(document.pointerLockElement===document.body){
    player.rotation.y -= e.movementX*0.002;
    camera.rotation.x -= e.movementY*0.002;
    camera.rotation.x = Math.max(-Math.PI/2, Math.min(Math.PI/2, camera.rotation.x));
  }
});

// Controls
window.addEventListener("keydown", e=>{
  keys[e.key.toLowerCase()] = true;
  if(e.code === "Space" && canJump){ velocityY = 0.2; canJump=false; }
});
window.addEventListener("keyup", e=>keys[e.key.toLowerCase()] = false);

// Shooting sound
let shootSound = new Audio("https://actions.google.com/sounds/v1/impacts/wood_plank_flicks.ogg");

window.addEventListener("click", ()=>{
  if(document.pointerLockElement!==document.body) return;

  shootSound.currentTime=0; shootSound.play();

  let bullet = new THREE.Mesh(
    new THREE.SphereGeometry(0.1),
    new THREE.MeshBasicMaterial({color:0xffff00})
  );

  bullet.position.copy(camera.position);
  let dir = new THREE.Vector3();
  camera.getWorldDirection(dir);
  bullet.velocity = dir.multiplyScalar(2);

  scene.add(bullet);
  bullets.push(bullet);

  gun.position.z += 0.1;
  setTimeout(()=>gun.position.z -= 0.1,50);
});

// Zombies
function spawnZombie(){
  let z = new THREE.Mesh(
    new THREE.CylinderGeometry(0.5,0.5,2,6),
    new THREE.MeshStandardMaterial({color:0x00aa00})
  );
  z.position.set((Math.random()-0.5)*80,1,(Math.random()-0.5)*80);
  z.hp = 3;
  scene.add(z);
  zombies.push(z);
}
setInterval(spawnZombie,1500);

function update(){
  let speed = keys.shift ? 0.2 : 0.1; // sprint

  if(keys.w) player.translateZ(-speed);
  if(keys.s) player.translateZ(speed);
  if(keys.a) player.translateX(-speed);
  if(keys.d) player.translateX(speed);

  // gravity
  velocityY -= 0.01;
  player.position.y += velocityY;
  if(player.position.y <= 1.8){ player.position.y = 1.8; velocityY = 0; canJump=true; }

  // bullets
  bullets.forEach((b,i)=>{
    b.position.add(b.velocity);
    if(b.position.length()>100){ scene.remove(b); bullets.splice(i,1);} 
  });

  // zombies
  zombies.forEach((z,zi)=>{
    let dir = player.position.clone().sub(z.position).normalize();
    z.position.add(dir.multiplyScalar(0.04));

    if(z.position.distanceTo(player.position)<1.5){ hp-=0.2; }

    bullets.forEach((b,bi)=>{
      if(z.position.distanceTo(b.position)<1){
        z.hp--;
        scene.remove(b);
        bullets.splice(bi,1);
        if(z.hp<=0){ scene.remove(z); zombies.splice(zi,1); score++; }
      }
    });
  });
}

function animate(){
  requestAnimationFrame(animate);
  update();
  renderer.render(scene,camera);

  document.getElementById("ui").innerText = `HP:${Math.floor(hp)} Score:${score}`;

  if(hp<=0){ document.getElementById("ui").innerText="GAME OVER"; }
}

animate();
</script>
</body>
</html>
