<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tec de Jocotitlán 3D · Maqueta</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
</head>
<body>



<div id="panel">
  <h1 id="tituloPanel" title="Mostrar / ocultar el panel">
    <span class="logo">🏫</span> Tec de Jocotitlán <span class="flecha">▼</span>
  </h1>
  <div id="contenidoPanel">
    <div class="sub">Maqueta interactiva 3D</div>
    <div class="ayuda">
      <div><b>Click izq.</b> arrastrar → rotar</div>
      <div><b>Click der.</b> arrastrar → mover</div>
      <div><b>Rueda</b> → zoom · Táctil: 1 dedo rota, 2 mueven/zoom</div>
      <div><b>Flechas</b> → mover el mapa (Shift = rápido)</div>
    </div>
    <div class="fila">
      <button id="bCenital" class="ancho">🛰️ Cenital (1)</button>
      <button id="bCaminar" class="ancho">🚶 Recorrer campus (V)</button>
      <button id="bNoche" class="ancho">🌙 Noche (N)</button>
      <button id="bEtq" class="activo">🏷️ Etiquetas (L)</button>
      <button id="bNubes" class="activo">☁️ Nubes (C)</button>
      <button id="bOrbita">🔄 Girar (O)</button>
      <button id="bReset">↺ Reset (R)</button>
    </div>
  </div>
</div>



<div id="edificios">
  <h2 id="tituloEdificios" title="Mostrar / ocultar los nombres">🏢 Edificios <span class="flecha">▼</span></h2>
  <div id="listaEdificios"></div>
</div>
<div id="mira"></div>
<div id="guiaCaminar"> <b>Clic</b> = avanzar · <b>mantén clic</b> = caminar · <b>arrastra</b> = mirar · <b>W A S D</b> · <b>Esc</b> = salir</div>
<div id="aviso"></div>


<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function () {
"use strict";

// =====================================================================
//  Mismas coordenadas que Processing (píxeles del mapa 790x529,
//  x → derecha, y → abajo, z → arriba). El grupo "world" las convierte
//  al sistema de Three.js.
// =====================================================================

const C = (r, g, b) => new THREE.Color(r / 255, g / 255, b / 255);
const BLANCO = 0xffffff, NEGRO = 0x000000;
const rad = a => a * Math.PI / 180;
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));

// ---------- Renderer, escena, cámara ----------
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setClearColor(0x000000, 0);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);
const canvas = renderer.domElement;

const scene = new THREE.Scene();
scene.fog = new THREE.Fog(0x7ebef4, 1600, 4200);

const FOV = 60;
const camera = new THREE.PerspectiveCamera(FOV, window.innerWidth / window.innerHeight, 5, 6000);
scene.add(camera);

// ---------- Luces ----------
const hemi = new THREE.HemisphereLight(0xbfd7ff, 0x789664, 0.65);
scene.add(hemi);

const sol = new THREE.DirectionalLight(0xffecd0, 0.9);
sol.position.set(-250, 380, 220);
sol.castShadow = true;
sol.shadow.mapSize.set(2048, 2048);
const sc = sol.shadow.camera;
sc.left = -520; sc.right = 520; sc.top = 420; sc.bottom = -420; sc.near = 10; sc.far = 1100;
sol.shadow.bias = -0.0008;
sol.shadow.normalBias = 0.4;
scene.add(sol);

// world: (x, y, z) del mapa -> (X = x-395, Y = z, Z = y-264.5)
const world = new THREE.Group();
world.matrixAutoUpdate = false;
world.matrix.set(1, 0, 0, -395,
                 0, 0, 1, 0,
                 0, 1, 0, -264.5,
                 0, 0, 0, 1);
world.matrixWorldNeedsUpdate = true;
scene.add(world);

// ---------- Utilidades ----------
const matCache = new Map();
function mat(color) {
  if (color && color.isMaterial) return color;
  const c = color.isColor ? color : new THREE.Color(color);
  const k = c.getHex();
  if (!matCache.has(k)) {
    matCache.set(k, new THREE.MeshLambertMaterial({ color: c, side: THREE.DoubleSide }));
  }
  return matCache.get(k);
}

function box(parent, w, d, h, x, y, z, color, opt) {
  opt = opt || {};
  const g = new THREE.BoxGeometry(w, d, h);
  const m = new THREE.Mesh(g, mat(color));
  m.position.set(x, y, z);
  if (opt.rot) m.rotation.z = opt.rot;
  m.castShadow = !opt.noShadow;
  m.receiveShadow = true;
  if (opt.edge !== undefined) {
    const op = opt.edgeOpacity === undefined ? 1 : opt.edgeOpacity;
    m.add(new THREE.LineSegments(
      new THREE.EdgesGeometry(g),
      new THREE.LineBasicMaterial({ color: opt.edge, transparent: op < 1, opacity: op })
    ));
  }
  parent.add(m);
  return m;
}

function lines(parent, arr, color, opacity) {
  const op = opacity === undefined ? 1 : opacity;
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(arr, 3));
  const l = new THREE.LineSegments(g, new THREE.LineBasicMaterial({ color: color, transparent: op < 1, opacity: op }));
  parent.add(l);
  return l;
}
function rectSegs(w, d, z, cx, cy) {
  cx = cx || 0; cy = cy || 0;
  const x0 = cx - w / 2, x1 = cx + w / 2, y0 = cy - d / 2, y1 = cy + d / 2;
  return [x0,y0,z, x1,y0,z, x1,y0,z, x1,y1,z, x1,y1,z, x0,y1,z, x0,y1,z, x0,y0,z];
}
function lineSeg(x0, y0, x1, y1, z) { return [x0, y0, z, x1, y1, z]; }
function ellipseSegs(rx, ry, z, cx, cy, n) {
  cx = cx || 0; cy = cy || 0; n = n || 32;
  const s = [];
  for (let i = 0; i < n; i++) {
    const a0 = Math.PI * 2 * i / n, a1 = Math.PI * 2 * (i + 1) / n;
    s.push(cx + rx * Math.cos(a0), cy + ry * Math.sin(a0), z, cx + rx * Math.cos(a1), cy + ry * Math.sin(a1), z);
  }
  return s;
}
function polySegs(pts, z, closed) {
  const s = [];
  for (let i = 0; i < pts.length - 1; i++) s.push(pts[i][0], pts[i][1], z, pts[i+1][0], pts[i+1][1], z);
  if (closed) { const a = pts[pts.length - 1], b = pts[0]; s.push(a[0], a[1], z, b[0], b[1], z); }
  return s;
}

function strip(a, b, closed) {
  const n = a.length, pos = [], idx = [];
  for (let i = 0; i < n; i++) pos.push(a[i][0], a[i][1], a[i][2], b[i][0], b[i][1], b[i][2]);
  const m = closed ? n : n - 1;
  for (let i = 0; i < m; i++) {
    const j = (i + 1) % n;
    const a0 = 2 * i, b0 = 2 * i + 1, a1 = 2 * j, b1 = 2 * j + 1;
    idx.push(a0, b0, b1, a0, b1, a1);
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  g.setIndex(idx);
  g.computeVertexNormals();
  return g;
}
function addStrip(parent, a, b, color, closed) {
  const m = new THREE.Mesh(strip(a, b, closed), mat(color));
  m.receiveShadow = true;
  parent.add(m);
  return m;
}

// ---------- Texturas generadas por código ----------
function texturaPasto() {
  const w = 1024, h = 683, cv = document.createElement('canvas');
  cv.width = w; cv.height = h;
  const g = cv.getContext('2d');
  g.fillStyle = '#6cb04f'; g.fillRect(0, 0, w, h);
  // franjas de corte de pasto
  for (let i = -h; i < w; i += 46) {
    g.fillStyle = (Math.floor(i / 46) % 2) ? 'rgba(255,255,255,.045)' : 'rgba(0,40,0,.035)';
    g.beginPath(); g.moveTo(i, 0); g.lineTo(i + 23, 0); g.lineTo(i + 23 + h, h); g.lineTo(i + h, h); g.fill();
  }
  // manchas suaves
  for (let i = 0; i < 900; i++) {
    const x = Math.random() * w, y = Math.random() * h, r = 6 + Math.random() * 38;
    const c = Math.random() < .5 ? '255,255,170' : '20,90,40';
    const gr = g.createRadialGradient(x, y, 0, x, y, r);
    gr.addColorStop(0, 'rgba(' + c + ',' + (0.07 + Math.random() * 0.07) + ')');
    gr.addColorStop(1, 'rgba(' + c + ',0)');
    g.fillStyle = gr; g.beginPath(); g.arc(x, y, r, 0, 7); g.fill();
  }
  // florecitas
  for (let i = 0; i < 260; i++) {
    g.fillStyle = ['#fff3a6', '#ffd0e0', '#ffffff'][i % 3];
    g.fillRect(Math.random() * w, Math.random() * h, 2, 2);
  }
  const t = new THREE.CanvasTexture(cv);
  t.anisotropy = 4;
  return t;
}
function texturaPastoRepetible() {
  const s = 512, cv = document.createElement('canvas');
  cv.width = cv.height = s;
  const g = cv.getContext('2d');
  g.fillStyle = '#6cb04f'; g.fillRect(0, 0, s, s);
  for (let i = 0; i < 160; i++) {
    const x = Math.random() * s, y = Math.random() * s, r = 8 + Math.random() * 40;
    const c = Math.random() < .5 ? '255,255,170' : '20,90,40', a = 0.07 + Math.random() * 0.07;
    for (let ox = -s; ox <= s; ox += s) for (let oy = -s; oy <= s; oy += s) {
      const gr = g.createRadialGradient(x + ox, y + oy, 0, x + ox, y + oy, r);
      gr.addColorStop(0, 'rgba(' + c + ',' + a + ')');
      gr.addColorStop(1, 'rgba(' + c + ',0)');
      g.fillStyle = gr; g.beginPath(); g.arc(x + ox, y + oy, r, 0, 7); g.fill();
    }
  }
  for (let i = 0; i < 70; i++) {
    g.fillStyle = ['#fff3a6', '#ffd0e0', '#ffffff'][i % 3];
    g.fillRect(Math.random() * s, Math.random() * s, 2, 2);
  }
  const t = new THREE.CanvasTexture(cv);
  t.wrapS = t.wrapT = THREE.RepeatWrapping;
  t.repeat.set(4, 4);
  t.anisotropy = 4;
  return t;
}
function texturaBrillo() {
  const cv = document.createElement('canvas'); cv.width = cv.height = 64;
  const g = cv.getContext('2d');
  const gr = g.createRadialGradient(32, 32, 0, 32, 32, 32);
  gr.addColorStop(0, 'rgba(255,240,190,1)'); gr.addColorStop(.35, 'rgba(255,220,140,.45)'); gr.addColorStop(1, 'rgba(255,200,100,0)');
  g.fillStyle = gr; g.fillRect(0, 0, 64, 64);
  return new THREE.CanvasTexture(cv);
}
function texturaEtiqueta(txt, color) {
  const cv = document.createElement('canvas'); cv.width = 512; cv.height = 128;
  const g = cv.getContext('2d');
  g.font = '700 46px Poppins, system-ui, sans-serif';
  const w = Math.min(480, g.measureText(txt).width + 64);
  const x = (512 - w) / 2;
  g.fillStyle = 'rgba(0,0,0,.25)';
  g.beginPath(); g.roundRect ? g.roundRect(x + 3, 24, w, 76, 38) : g.rect(x + 3, 24, w, 76); g.fill();
  g.fillStyle = color;
  g.beginPath(); g.roundRect ? g.roundRect(x, 18, w, 76, 38) : g.rect(x, 18, w, 76); g.fill();
  g.fillStyle = '#fff'; g.textAlign = 'center'; g.textBaseline = 'middle';
  g.fillText(txt, 256, 58);
  const t = new THREE.CanvasTexture(cv);
  return t;
}

// =====================================================================
//  DIORAMA: terreno, base de tierra y mesa
// =====================================================================
// Posición del Edificio B (esquina noroeste) y hoyo del almacén que se abre en el terreno
const B_ANCHO = 80;                      // ancho (profundidad) del Edificio B
const B_POS = { x: -45, y: 450 };
const HOYO = { x0: B_POS.x + B_ANCHO, x1: B_POS.x + B_ANCHO + 17, y0: B_POS.y - 4, y1: B_POS.y + 41, prof: 9 };
// Patio inglés junto a la fachada oeste del B (dentro del barandal): u -10..0, v -10..54 respecto al edificio
const HOYO2 = { x0: B_POS.x - 10, x1: B_POS.x + 3.6, y0: B_POS.y - 10, y1: B_POS.y + 54, prof: 9 };
const HOYO3 = { x0: B_POS.x + 50, x1: B_POS.x + 79.8, y0: B_POS.y - 10, y1: B_POS.y, prof: 9 };   // patio inglés del lado del almacén (norte)
function placaConHoyo(x0, y0, x1, y1, e) {               // rectángulo con huecos (sótano y patios); e = cuánto se encogen (capas de tierra)
  e = e || 0;
  const sh = new THREE.Shape([new THREE.Vector2(x0, y0), new THREE.Vector2(x1, y0), new THREE.Vector2(x1, y1), new THREE.Vector2(x0, y1)]);
  const dx = 600, dy = -650;                             // el campus se desplaza (reubicarCampus), el terreno no
  [HOYO, HOYO3].forEach(h => sh.holes.push(new THREE.Path([[h.x0 + e, h.y0 + e], [h.x0 + e, h.y1 - e], [h.x1 - e, h.y1 - e], [h.x1 - e, h.y0 + e]]
                .map(p => new THREE.Vector2(p[0] + dx, p[1] + dy)))));
  const h2 = HOYO2, xe = B_POS.x + 30.4, yn = B_POS.y;   // patio oeste en L: rodea también la esquina norte
  sh.holes.push(new THREE.Path([[h2.x0 + e, h2.y0 + e], [h2.x0 + e, h2.y1 - e], [h2.x1 - e, h2.y1 - e], [h2.x1 - e, yn - e], [xe - e, yn - e], [xe - e, h2.y0 + e]]
                .map(p => new THREE.Vector2(p[0] + dx, p[1] + dy))));
  return sh;
}
const pastoTex = texturaPasto();
const terrenoMat = new THREE.MeshLambertMaterial({ map: pastoTex, color: 0xffffff, side: THREE.DoubleSide });
(function terreno() {
  const g = new THREE.ShapeGeometry(placaConHoyo(0, 0, 790, 529));
  const p = g.attributes.position, uv = g.attributes.uv;
  for (let i = 0; i < uv.count; i++) uv.setXY(i, p.getX(i) / 790, 1 - p.getY(i) / 529);
  const m = new THREE.Mesh(g, terrenoMat);
  m.receiveShadow = true;
  world.add(m);
})();
// suelo ampliado: 2000 x 2000 alrededor del mapa
(function sueloAmpliado() {
  const g = new THREE.ShapeGeometry(placaConHoyo(395 - 1050, 264.5 - 1050, 395 + 1050, 264.5 + 1050));
  const p = g.attributes.position, uv = g.attributes.uv;
  for (let i = 0; i < uv.count; i++) uv.setXY(i, (p.getX(i) - 395) / 2100 + .5, (p.getY(i) - 264.5) / 2100 + .5);
  g.translate(0, 0, -0.3);
  const m = new THREE.Mesh(g, new THREE.MeshLambertMaterial({ map: texturaPastoRepetible(), side: THREE.DoubleSide }));
  m.receiveShadow = true;
  world.add(m);
})();
// capas de la maqueta (ahora de 2000 x 2000)
[[2000, 4, -4.4, C(150, 150, 146)], [1992, 12, -16.4, C(78, 86, 104)]].forEach(([w, h, z0, col]) => {
  const g = new THREE.ExtrudeGeometry(placaConHoyo(395 - w / 2, 264.5 - w / 2, 395 + w / 2, 264.5 + w / 2, 0.25), { depth: h, bevelEnabled: false });
  g.translate(0, 0, z0);
  world.add(new THREE.Mesh(g, mat(col)));
});
box(world, 1980, 1980, 3, 395, 264.5, -17.65, C(48, 54, 72));

const mesaMat = new THREE.MeshLambertMaterial({ color: 0xcfd9e6 });
const mesa = new THREE.Mesh(new THREE.PlaneGeometry(9000, 9000), mesaMat);
mesa.rotation.x = -Math.PI / 2;
mesa.position.y = -19.2;
mesa.receiveShadow = true;
mesa.visible = false;          // sin el plano claro: se ve el cielo azul
scene.add(mesa);

// =====================================================================
//  2. PISTA DE ATLETISMO
// =====================================================================
const pistaX = 683, pistaY = 354, radioInt = 48, anchoCarril = 2.2, carriles = 6, largoRecta = 99;

function estadioPts(r, largo) {
  const pasos = 60, p = [];
  for (let i = 0; i <= pasos; i++) { const a = Math.PI + Math.PI * i / pasos; p.push([r * Math.cos(a), -largo / 2 + r * Math.sin(a)]); }
  for (let i = 0; i <= pasos; i++) { const a = Math.PI * i / pasos;           p.push([r * Math.cos(a),  largo / 2 + r * Math.sin(a)]); }
  return p;
}
const con = (pts, z) => pts.map(p => [p[0], p[1], z]);

function panelRed(segs, a, b, c, d) {
  const nu = 6, nv = 5, L = (p, q, t) => p + (q - p) * t;
  for (let i = 0; i <= nu; i++) {
    const t = i / nu;
    segs.push(L(a[0],b[0],t), L(a[1],b[1],t), L(a[2],b[2],t), L(d[0],c[0],t), L(d[1],c[1],t), L(d[2],c[2],t));
  }
  for (let j = 0; j <= nv; j++) {
    const t = j / nv;
    segs.push(L(a[0],d[0],t), L(a[1],d[1],t), L(a[2],d[2],t), L(b[0],c[0],t), L(b[1],c[1],t), L(b[2],c[2],t));
  }
}
function porteria(parent, x, y, w, h) {
  const dir = (y < 0) ? -1 : 1, prof = h * 0.3, hAtras = h * 0.3, py = dir * prof;
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  parent.add(g);
  box(g, 0.6, 0.6, h, -w / 2, 0, h / 2, BLANCO);
  box(g, 0.6, 0.6, h, w / 2, 0, h / 2, BLANCO);
  box(g, w, 0.6, 0.6, 0, 0, h, BLANCO);
  const s = [];
  panelRed(s, [-w/2, py, 0], [w/2, py, 0], [w/2, py, hAtras], [-w/2, py, hAtras]);
  panelRed(s, [-w/2, 0, 0], [-w/2, py, 0], [-w/2, py, hAtras], [-w/2, 0, h]);
  panelRed(s, [w/2, 0, 0], [w/2, py, 0], [w/2, py, hAtras], [w/2, 0, h]);
  panelRed(s, [-w/2, 0, h], [w/2, 0, h], [w/2, py, hAtras], [-w/2, py, hAtras]);
  lines(g, s, BLANCO, 0.6);
}

let pistaGrupo = null;
(function pista() {
  const g = new THREE.Group();
  g.position.set(pistaX, pistaY, 0);
  world.add(g);
  pistaGrupo = g;

  const fp = estadioPts(radioInt, largoRecta);
  const shape = new THREE.Shape();
  shape.moveTo(fp[0][0], fp[0][1]);
  for (let i = 1; i < fp.length; i++) shape.lineTo(fp[i][0], fp[i][1]);
  const campo = new THREE.Mesh(new THREE.ShapeGeometry(shape), mat(C(86, 176, 72)));
  campo.position.z = 0.8;
  campo.receiveShadow = true;
  g.add(campo);

  const s = rectSegs(radioInt * 2 - 16, largoRecta + radioInt * 0.9, 1.2)
    .concat(lineSeg(-(radioInt - 8), 0, radioInt - 8, 0, 1.2))
    .concat(ellipseSegs(10, 10, 1.2, 0, 0, 32));
  lines(g, s, 0xf4f4f4);

  for (let i = 0; i < carriles; i++) {
    const r1 = radioInt + i * anchoCarril, r2 = r1 + anchoCarril;
    addStrip(g, con(estadioPts(r1, largoRecta), 1), con(estadioPts(r2, largoRecta), 1),
             i % 2 === 0 ? C(222, 84, 66) : C(236, 110, 88), true);
  }
  let ls = [];
  for (let i = 0; i <= carriles; i++) ls = ls.concat(polySegs(estadioPts(radioInt + i * anchoCarril, largoRecta), 1.3, true));
  lines(g, ls, BLANCO);

  const y = largoRecta / 2 + radioInt * 0.45;
  porteria(g, 0, -y, 14, 7);
  porteria(g, 0, y, 14, 7);
})();

function actualizarCorredores(dt, t) {}
// =====================================================================
//  3. CANCHAS DE VOLEIBOL Y GRADAS
// =====================================================================
const voleyW = 14, voleyD = 25;
function canchaVoley(x, y, w, d) {
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  world.add(g);
  box(g, w, d, 0.8, 0, 0, 0.4, C(240, 214, 140));
  const s = rectSegs(w - 1.5, d - 1.5, 0.9)
    .concat(lineSeg(-(w - 1.5) / 2, 0, (w - 1.5) / 2, 0, 0.9))
    .concat(lineSeg(-(w - 1.5) / 2, -d / 6, (w - 1.5) / 2, -d / 6, 0.9))
    .concat(lineSeg(-(w - 1.5) / 2, d / 6, (w - 1.5) / 2, d / 6, 0.9));
  lines(g, s, C(28, 112, 230));
  box(g, 0.9, 0.9, 5, -(w / 2 - 0.5), 0, 2.5, C(90, 90, 100));
  box(g, 0.9, 0.9, 5, w / 2 - 0.5, 0, 2.5, C(90, 90, 100));
  box(g, w - 1, 0.15, 1.4, 0, 0, 4.2, C(255, 255, 255));
}
function grada(x, y, largo, fondo, escalones, altoEsc, rot) {
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  g.rotation.z = rot;
  world.add(g);
  const fe = fondo / escalones;
  for (let i = 0; i < escalones; i++) {
    const h = altoEsc * (i + 1);
    box(g, fe, largo, h, -fondo / 2 + fe * (i + 0.8), 0, h / 2, i % 2 ? C(120, 170, 235) : C(150, 190, 245), { edge: 0x5d7fb0, edgeOpacity: .6 });
  }
}
canchaVoley(572, 357, voleyW, voleyD);
canchaVoley(600, 357, voleyW, voleyD);
grada(584, 358, 13, 3.3, 3, 0.8, 0);
grada(588, 358, 13, 3.3, 3, 0.8, Math.PI);

// =====================================================================
//  4. CANCHAS DE BÁSQUET
// =====================================================================
function aro(parent, x, y, dir) {
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  parent.add(g);
  box(g, 1.2, 1.2, 7, 0, 0, 3.5, C(90, 90, 100));
  box(g, 5, 0.3, 3, 0, 0, 7, C(250, 250, 250));
  const t = new THREE.Mesh(new THREE.TorusGeometry(1.5, 0.15, 6, 18),
                           new THREE.MeshBasicMaterial({ color: C(255, 120, 0) }));
  t.position.set(0, dir * 1.8, 6.4);
  g.add(t);
}
function canchaBasquet(x, y, w, d) {
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  world.add(g);
  box(g, w, d, 0.8, 0, 0, 0.4, C(222, 112, 66));
  const s = rectSegs(w - 2, d - 2, 0.9)
    .concat(lineSeg(-(w - 2) / 2, 0, (w - 2) / 2, 0, 0.9))
    .concat(ellipseSegs(4, 4, 0.9, 0, 0, 28))
    .concat(rectSegs(10, 10, 0.9, 0, -(d - 2) / 2 + 5))
    .concat(rectSegs(10, 10, 0.9, 0, (d - 2) / 2 - 5));
  lines(g, s, BLANCO);
  aro(g, 0, -d / 2, 1);
  aro(g, 0, d / 2, -1);
}
canchaBasquet(577, 312, 27, 43);
canchaBasquet(607, 312, 26, 43);

// =====================================================================
//  5. PLAZA Y KIOSCO
// =====================================================================
box(world, 26, 42, 0.4, 543, 309.6, 0.2, C(232, 220, 200));

(function kiosco() {
  const lado = 18, alto = 7, zBase = 0.6, c = lado / 2 + 2, z0 = zBase + alto;
  const g = new THREE.Group();
  g.position.set(543, 308, 0);
  world.add(g);
  box(g, lado + 2, lado + 2, zBase, 0, 0, zBase / 2, C(214, 190, 160));
  const p = lado / 2 - 0.8;
  [[-p, -p], [p, -p], [p, p], [-p, p]].forEach(q => box(g, 1.2, 1.2, alto, q[0], q[1], zBase + alto / 2, C(250, 244, 230)));
  box(g, lado * 0.45, lado * 0.45, 3, 0, 0, zBase + 1.5, C(170, 120, 80));
  const t = z0 + 5;
  const pos = [-c,-c,z0, c,-c,z0, 0,0,t, c,-c,z0, c,c,z0, 0,0,t, c,c,z0, -c,c,z0, 0,0,t, -c,c,z0, -c,-c,z0, 0,0,t];
  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  geo.computeVertexNormals();
  const techo = new THREE.Mesh(geo, mat(C(232, 92, 72)));
  techo.castShadow = true;
  g.add(techo);
  const perilla = new THREE.Mesh(new THREE.SphereGeometry(0.9, 10, 8), mat(C(255, 200, 60)));
  perilla.position.z = t + 0.8;
  g.add(perilla);
})();


//------------------------------------------------------------------------
//  6. EDIFICIOS
// =====================================================================
const loaderPared = new THREE.TextureLoader();
const ATRAS = 40;        // cuánto se recorren los edificios hacia atrás (eje Y)
const IZQUIERDA = -50;    // CAMBIO: antes 40. Ahora 45 puntos más a la izquierda (eje X)

function edificio(x, y, giro, ancho, prof, alto, color) {
  y -= ATRAS;
  x += IZQUIERDA;
  const r = rad(giro), crema = C(248, 242, 230);

  const t = loaderPared.load('pared.jpg');
  t.wrapS = t.wrapT = THREE.RepeatWrapping;
  t.anisotropy = 4;
  t.repeat.set(Math.max(ancho, prof) / 45, alto / 22);

  const matPared = new THREE.MeshPhongMaterial({
    map: t,
    bumpMap: t,
    bumpScale: 0.4,
    color: color,
    shininess: 2
  });

  box(world, ancho, prof, alto, x, y, alto / 2, matPared, { rot: r, edge: 0x2b3042, edgeOpacity: .45 });
  box(world, ancho + 18, prof + 18, 1.6, x, y, alto + 0.8, crema, { rot: r });

  const along = prof > ancho ? 'y' : 'x';
  [-0.28, 0.28].forEach(f => {
    const ox = along === 'x' ? f * prof : 0, oy = along === 'y' ? f * prof : 0;
    const c = Math.cos(r), s = Math.sin(r);
    const px = x + ox * c - oy * s, py = y + ox * s + oy * c;
    box(world, 5, 4, 2.4, px, py, alto + 1.6 + 1.2, C(190, 196, 206), { rot: r });
  });
}

edificio(450, 150, 0, 30, 90, 35, C(255, 255, 255)); //sistemas
edificio(390, 150, 0, 30, 90, 35, C(255, 255, 255)); //contabilidad
edificio(425, 65, 90, 30, 90, 35, C(255, 255, 255)); // mecatronica
edificio(300, 65, 90, 30, 90, 35, C(255, 255, 255)); // electromecanica

const EDIFICIOS = [
  { nombre: 'Sistemas', x: 450 + IZQUIERDA, y: 230 - ATRAS, alto: 35, color: '#76aae8', rotX: 1.15, rotZ: 0, zoom: 2.5, px: 450 + IZQUIERDA, py: 310 - ATRAS, yaw: 0 },
  { nombre: 'Contabilidad', x: 390 + IZQUIERDA, y: 230 - ATRAS, alto: 35, color: '#f3947e', rotX: 1.15, rotZ: 0, zoom: 2.5, px: 390 + IZQUIERDA, py: 310 - ATRAS, yaw: 0 },
  { nombre: 'Mecatrónica', x: 425 + IZQUIERDA, y: 145 - ATRAS, alto: 35, color: '#7ecdac', rotX: 0.6, rotZ: 0, zoom: 2.0, px: 420 + IZQUIERDA, py: 186 - ATRAS, yaw: 0 },
  { nombre: 'Electromecanica', x: 300 + IZQUIERDA, y: 145 - ATRAS, alto: 35, color: '#f7ce76', rotX: 1.1, rotZ: 0, zoom: 2.3, px: 300 + IZQUIERDA, py: 205 - ATRAS, yaw: 0 },
  { nombre: 'Edificio E', x: 28, y: 320, alto: 34, color: '#a58ae6', rotX: 1.0, rotZ: -1.5, zoom: 1.7, px: -33, py: 306, yaw: Math.PI / 2 },
  { nombre: 'Edificio F', x: -290, y: 70, alto: 30, color: '#d4915f', rotX: 1.1, rotZ: 0, zoom: 2.2, px: -290, py: 160, yaw: 0 },
  { nombre: 'Lab. Optimización', x: -110, y: 80, alto: 22, color: '#5fb3d9', rotX: 1.1, rotZ: 0, zoom: 2.8, px: -110, py: 150, yaw: 0 },
  { nombre: 'Edificio B', x: -38, y: 504, alto: 34, color: '#8a6fe0', rotX: 1.0, rotZ: -1.5, zoom: 1.7, px: -100, py: 500, yaw: Math.PI / 2 },
  { nombre: 'Velaria', x: 145, y: 295, alto: 28, color: '#e2e8f0', rotX: 1.05, rotZ: 0, zoom: 2.0, px: 145, py: 375, yaw: 0 },
];

// ---------- Ventanas ----------
function crearTexVentana(encendida) {
  const w = 256, h = 120, cv = document.createElement('canvas');
  cv.width = w; cv.height = h;
  const g = cv.getContext('2d');

  g.fillStyle = encendida ? '#000000' : '#1a1d22';
  g.fillRect(0, 0, w, h);

  const vidrio  = encendida ? '#ffffff' : '#dfe8ec';
  const lateral = encendida ? '#a8a8a8' : '#bcc6cb';
  g.fillStyle = lateral;
  g.fillRect(8, 8, 76, h - 16);
  g.fillRect(w - 84, 8, 76, h - 16);
  g.fillStyle = vidrio;
  g.fillRect(92, 8, w - 184, h - 16);

  const t = new THREE.CanvasTexture(cv);
  t.anisotropy = 4;
  return t;
}

const texVentana = crearTexVentana(false);
const texVentanaLuz = crearTexVentana(true);

const winMat = new THREE.MeshPhongMaterial({
  map: texVentana,
  color: 0xffffff,
  specular: 0x888888,
  shininess: 60,
  emissive: 0xffffff,
  emissiveMap: texVentanaLuz,
  emissiveIntensity: 0,
  side: THREE.DoubleSide
});

// Vidrios de otros edificios que también se encienden de noche
const vidriosNoche = [];
function brillaDeNoche(m) {
  m.emissive.set(0xffffff);
  m.emissiveMap = texVentanaLuz;
  m.emissiveIntensity = 0;
  vidriosNoche.push(m);
  return m;
}

function ventana(x, z, y, giro) {
  y -= ATRAS;
  x += IZQUIERDA;
  box(world, 15, 0.8, 7, x, y, z, winMat, {
    rot: rad(giro), edge: 0x222222, edgeOpacity: .6, noShadow: true
  });
}

[455, 435, 415, 393].forEach(x => ventana(x, 25, 80, 0));
[455, 435, 415].forEach(x => ventana(x, 10, 80, 0));

[393, 415, 435, 455].forEach(x => {
  ventana(x, 25, 50, 0);
  ventana(x, 10, 50, 0);
});

[335, 316, 283, 265].forEach(x =>
  [50, 80].forEach(y => {
    ventana(x, 25, y, 0);
    ventana(x, 10, y, 0);
  })
);

[465, 435].forEach(x =>
  [186, 168, 150, 132, 114].forEach(y => {
    ventana(x, 25, y, 90);
    ventana(x, 10, y, 90);
  })
);

[405, 375].forEach(x =>
  [186, 168, 150, 132].forEach(y => {
    ventana(x, 25, y, 90);
    ventana(x, 10, y, 90);
  })
);

function columna(x, y, alto, giro) {
  y -= ATRAS;
  x += IZQUIERDA;
  box(world, 4, 3, alto, x, y, alto / 2, C(40, 90, 180), {
    rot: rad(giro), edge: 0x1d3557, edgeOpacity: .6
  });
}

[465, 445, 425, 405, 380].forEach(x => columna(x, 80, 35, 0));
[465, 445, 425, 405, 380].forEach(x => columna(x, 50, 35, 0));

[345, 325.5, 310, 290, 274.5, 255].forEach(x => columna(x, 50, 35, 0));
[345, 325.5, 310, 290, 274.5, 255].forEach(x => columna(x, 80, 35, 0));

[195, 177, 159, 141, 123, 105].forEach(y => columna(465, y, 35, 90));
[195, 177, 159, 141, 123, 105].forEach(y => columna(435, y, 35, 90));

[195, 177, 159, 141, 123, 105].forEach(y => columna(405, y, 35, 90));
[195, 177, 159, 141, 123, 105].forEach(y => columna(375, y, 35, 90));

// ---------- Escaleras metálicas ----------
(function escalerasMetalicas() {
  const metal = C(142, 156, 164), huella = C(112, 122, 128);
  const ALTO = 17.75;                       // altura del pasillo del primer piso
  const LARGO = 22, N = 12;                 // largo del tramo y número de escalones
  const PARED = 195 - ATRAS;                // pared del frente de Sistemas y Contabilidad
  const Y0E = PARED + 0.8, Y1E = PARED + 9.6;   // lado de la pared y lado de la calle
  const ANG_Y = (Y0E + Y1E) / 2;
  // Mismas alturas y color que los barandales del pasillo
  const ALTURAS = [21, 23], blancoB = C(255, 255, 255);
  const FIN_BAR = 202 - ATRAS;              // donde termina el barandal del pasillo
  const estiloB = { edge: 0x555a66, edgeOpacity: .6 };

  // barra recta entre dos puntos que están en el mismo plano y
  function barra(x0, z0, x1, z1, y, ancho, grosor, color, opt) {
    const m = box(world, Math.hypot(x1 - x0, z1 - z0), ancho, grosor,
                  (x0 + x1) / 2, y, (z0 + z1) / 2, color || metal, opt);
    m.rotation.y = Math.atan2(z0 - z1, x1 - x0);
  }

  // xIni: orilla del descanso junto al hueco; dir: hacia dónde baja (-1 o 1)
  function escalera(xIni, dir) {
    xIni += IZQUIERDA;                      // se mueve junto con los edificios
    const xTop = xIni + dir * 9.5, xPie = xTop + dir * LARGO;
    const xMed = (xIni + xTop) / 2;

    // Descanso de arriba y sus columnas
    box(world, 9.5, Y1E - PARED, 0.7, xMed, (PARED + Y1E) / 2, ALTO - 0.35, metal, { edge: 0x4a565e });
    [xIni + dir * 0.5, xTop - dir * 0.5].forEach(x =>
      [Y0E, Y1E - 0.5].forEach(y => box(world, 1, 1, ALTO, x, y, ALTO / 2, metal, { edge: 0x4a565e })));

    // Escalones abiertos
    for (let i = 1; i < N; i++) {
      box(world, LARGO / N * 0.8, Y1E - Y0E, 0.3,
          xTop + dir * (i - 0.5) * LARGO / N, ANG_Y, ALTO * (1 - i / N), huella, { edge: 0x39434a });
    }

    // Largueros
    [Y0E, Y1E].forEach(y => barra(xTop, ALTO - 0.4, xPie, 0.4, y, 0.5, 1.1));

    // Barandal: viene del pasillo, rodea el descanso y baja por la escalera
    ALTURAS.forEach(z => {
      box(world, 0.5, Y1E - FIN_BAR + 0.25, 1, xIni, (FIN_BAR + Y1E + 0.25) / 2, z, blancoB, estiloB);
      box(world, 9.5, 0.5, 1, xMed, Y1E, z, blancoB, estiloB);
      barra(xTop, z, xPie, z - ALTO, Y1E, 0.5, 1, blancoB, estiloB);
    });

    // Postes verticales del barandal
    const alturaPoste = ALTURAS[1] + 0.5 - ALTO;
    function posteB(x, y, piso) {
      box(world, 0.5, 0.5, alturaPoste, x, y, piso + alturaPoste / 2, blancoB, estiloB);
    }
    posteB(xIni, Y1E, ALTO);
    for (let k = 0; k <= 4; k++) posteB(xTop + dir * LARGO * k / 4, Y1E, ALTO * (1 - k / 4));
    [118.25, 133, 147.5, FIN_BAR].forEach(y => posteB(xIni, y, ALTO));
  }
  escalera(412, -1);     // Contabilidad
  escalera(427.5, 1);    // Sistemas
})();

// ---------- Pasillos ----------
const cPasillo = C(122, 208, 218);

function pasillo(x, y, z, giro, largo = 151, ancho = 7) {
  y -= ATRAS;
  x += IZQUIERDA;
  box(world, largo, ancho, 0.5, x, y, z / 2, cPasillo, {
    rot: rad(giro), edge: 0x3c3c3c, edgeOpacity: .5
  });
}

pasillo(431, 149.5, 35, 90, 106);
pasillo(409, 149.5, 35, 90, 106);
pasillo(372, 149.5, 35, 90, 90, 7);
pasillo(467, 149.5, 35, 90, 90, 7);

box(world, 15, 15, 0.5, 420 + IZQUIERDA, 149 - ATRAS, 35 / 2, cPasillo, {
  edge: 0x3c3c3c, edgeOpacity: 0.4
});

// ---------- Barandales ----------
function barandal(x, y, z, largo, giro) {
  y -= ATRAS;
  x += IZQUIERDA;
  box(world, largo, 0.5, 1, x, y, z, C(255, 255, 255), {
    rot: rad(giro), edge: 0x555a66, edgeOpacity: .6
  });
}

[[126.5, 21], [126.5, 23], [112, 21], [112, 23]]
 .forEach(b => barandal(420, b[0] + 30, b[1], 15, 0));


[[427.5, 21], [427.5, 23], [412, 21], [412, 23]]
  .forEach(b => barandal(b[0], 180, b[1], 44, 90));

[[369, 21], [369, 23], ]
  .forEach(b => barandal(b[0], 150, b[1], 90, 90));

[194.7, 105.3].forEach(y =>
  [21, 23].forEach(z => barandal(372, y, z, 6, 0))
);

[[470, 21], [470, 23], ]
  .forEach(b => barandal(b[0], 150, b[1], 90, 90));

[194.6, 105.2].forEach(y =>
  [21, 23].forEach(z => barandal( 468, y, z, 4, 0))
);

// ---------- Postes ----------
function poste(x, y, escala) {
  y -= ATRAS;
  x += IZQUIERDA;
  const z = 25, ajuste = 12.5 * (1 - escala);
  box(world, 2, 1, 25 * escala, x, y, z / 2 - ajuste,
    C(250, 244, 232), {
      edge: 0x444a58, edgeOpacity: .6
    });
}

[[426.5, 156, 0.7], [426.5, 145, 0.7],
 [413.5, 156, 0.7], [413.5, 145, 0.7]
].forEach(p => poste(p[0], p[1], p[2]));

// ---------- Puertas ----------
function puerta(x, z, y, giro) {
  y -= ATRAS;
  x += IZQUIERDA;
  box(world, 5, 1, 11, x, y, z, C(138, 125, 98), {
    rot: rad(giro), edge: 0x3b2a1a, edgeOpacity: .7
  });
}

puerta(405, 25, 110, 90);
puerta(405, 25, 118, 90);
puerta(405, 8.5, 110, 90);
puerta(405, 8.5, 118, 90);
puerta(395, 9, 80, 0);
puerta(385, 9, 80, 0);

// =====================================================================
//  7. ZONA DE ÁRBOLES Y PLANTA DE AGUA (a un lado del estacionamiento)
//  NUEVO: pinos más chicos y con más forma, y un kiosco blanco
// =====================================================================
// Para mover toda la zona cambia solo x, y o giro.
//let colocarPino = null;   // se llena dentro de crearZonaVerde
const ZONA_VERDE = { x: 17, y: 20, giro: 0 };

(function crearZonaVerde() {
  const zona = new THREE.Group();
  zona.position.set(ZONA_VERDE.x, ZONA_VERDE.y, 0);
  zona.rotation.z = rad(ZONA_VERDE.giro);
  world.add(zona);

  const PISO = 0;

  const mat = (r, g, b) => new THREE.MeshPhongMaterial({ color: C(r, g, b), shininess: 3 });

  // Cilindros y conos parados sobre el eje Z
  function redondo(geo, material, x, y, z) {
    const m = new THREE.Mesh(geo, material);
    m.rotation.x = Math.PI / 2;
    m.position.set(x, y, z);
    m.castShadow = true;
    m.receiveShadow = true;
    zona.add(m);
    return m;
  }

  // Kiosco: posición relativa a la zona (x, y) y escala. x = -34 lo deja en medio de los árboles.
  const KIOSCO = { x: -34, y: 62, esc: 0.7 };
  // Caseta junto al camino (posición relativa a la zona)
  const CASETA = { x: -61.5, y: 91.5 };

  // ---------- Pinos (más chicos, con copa en capas y faldones caídos) ----------
  const matTronco = mat(82, 62, 46);
  const matCal = mat(232, 232, 225);                 // base pintada de blanco
  const verdes = [
    [mat(26, 74, 42), mat(34, 90, 48)],
    [mat(38, 98, 52), mat(48, 112, 58)],
    [mat(30, 82, 50), mat(60, 118, 60)],
    [mat(22, 66, 40), mat(40, 96, 54)]
  ];
  // Racimo de agujas: bola irregular compartida por todos los pinos
  const racimoBase = new THREE.IcosahedronGeometry(1, 1);
  (function () {
    const p = racimoBase.attributes.position;
    for (let i = 0; i < p.count; i++) {
      const x = p.getX(i), y = p.getY(i), z = p.getZ(i);
      const k = 1 + 0.32 * Math.sin(x * 7.1 + y * 13.3 + z * 5.7);
      p.setXYZ(i, x * k, y * k, z * k);
    }
  })();

  function pino(x, y, s, n) {
    if (Math.hypot(x - KIOSCO.x, y - KIOSCO.y) < 11) return;   // deja libre el kiosco
    if (Math.abs(x - CASETA.x) < 10 && Math.abs(y - CASETA.y) < 13) return;   // y la caseta
    s *= 0.6;                                        // << tamaño general
    const g = new THREE.Group();
    g.position.set(x, y, PISO);
    g.rotation.z = n * 1.7;
    zona.add(g);

    // tronco alto y base blanca
    const tr = new THREE.CylinderGeometry(0.25 * s, 0.95 * s, 25 * s, 8);
    tr.rotateX(Math.PI / 2);
    const mt = new THREE.Mesh(tr, matTronco);
    mt.position.z = 12.5 * s; mt.castShadow = true; g.add(mt);
    const cal = new THREE.CylinderGeometry(0.93 * s, 1.02 * s, 3.4 * s, 8);
    cal.rotateX(Math.PI / 2);
    const mc = new THREE.Mesh(cal, matCal);
    mc.position.z = 1.7 * s; g.add(mc);

    // número "al azar" pero siempre igual para cada pino
    const azar = k => { const v = Math.sin(n * 91.7 + k * 47.3) * 43758.5; return v - Math.floor(v); };

    // todos los racimos del mismo tono se unen en una sola pieza
    const puntos = [[], []];
    const pieza = new THREE.Object3D(), v = new THREE.Vector3();
    function racimo(px, py, pz, ancho, alto, giro, tono) {
      pieza.position.set(px, py, pz);
      pieza.scale.set(ancho, ancho * 0.8, alto);
      pieza.rotation.set(0, 0, giro);
      pieza.updateMatrix();
      const p = racimoBase.attributes.position;
      for (let i = 0; i < p.count; i++) {
        v.fromBufferAttribute(p, i).applyMatrix4(pieza.matrix);
        puntos[tono].push(v.x, v.y, v.z);
      }
    }

    const NIVELES = 7;
    for (let i = 0; i < NIVELES; i++) {
      const t = i / (NIVELES - 1);                   // 0 abajo, 1 arriba
      const z = (8.5 + 16 * t) * s;
      const r = (6.2 - 4.6 * t) * s;                 // la copa se angosta hacia arriba
      const ramas = i < 4 ? 5 : 3;
      for (let j = 0; j < ramas; j++) {
        const a = (j + azar(i * 7 + j) * 0.6) * Math.PI * 2 / ramas + i * 1.1;
        const d = r * (0.45 + 0.3 * azar(i * 11 + j));
        racimo(Math.cos(a) * d, Math.sin(a) * d, z + (azar(i * 5 + j) - 0.5) * 1.8 * s,
               r * (0.55 + 0.2 * azar(j * 3 + i)), (1.1 + 0.5 * (1 - t)) * s, a, (i + j) % 2);
      }
      racimo(0, 0, z + 0.6 * s, r * 0.5, 1.8 * s, i, i % 2);        // centro
    }
    racimo(0, 0, 26 * s, 1.1 * s, 2.2 * s, 0, 1);                   // punta

    const par = verdes[n % verdes.length];
    puntos.forEach((lista, i) => {
      const geo = new THREE.BufferGeometry();
      geo.setAttribute('position', new THREE.Float32BufferAttribute(lista, 3));
      geo.computeVertexNormals();
      const m = new THREE.Mesh(geo, par[i]);
      m.castShadow = true;
      m.receiveShadow = true;
      g.add(m);
    });
  }

  // [x, y, tamaño] relativos al centro de la zona (+y = hacia el camino)
  // (el centro queda libre para el kiosco)
  [
    [-24, 124, 1.0], [-6, 120, 1.15], [14, 125, 0.9], [27, 114, 1.05],
    [-17, 106, 1.2], [4, 103, 1.0], [21, 96, 1.15], [-27, 89, 0.95],
    [-4, 85, 1.1], [13, 76, 0.9], [-19, 69, 1.05], [26, 65, 1.0],
    [-25, 36, 1.1], [18, 31, 0.75], [4, 10, 1.0],
    [-21, -5, 0.8], [26, -10, 1.05], [-8, -29, 0.9], [20, -39, 0.7],
    // un par extra alrededor del kiosco
    [-12, 52, 0.9], [14, 52, 0.95]
  ].forEach((p, i) => pino(p[0], p[1], p[2], i));

  // ---------- Más pinos: franja entre el camino y la zona de árboles ----------
  // (columnas de pinos con variación; x relativa a la zona: -62 ≈ junto al camino)
  (function masPinos() {
    let k = 0;
    [-62, -50, -40].forEach(bx => {
      for (let y = 4; y <= 121; y += 17) {
        const j = k++;
        const x = bx + (j % 2 ? 5 : 0) + Math.sin(j * 2.7) * 3;
        const yy = y + Math.cos(j * 1.9) * 4;
        const tam = 0.8 + 0.35 * Math.abs(Math.sin(j * 1.3));
        pino(x, yy, tam, j + 30);
      }
    });
  })();

  // ---------- Caseta blanca con franja azul, junto al camino ----------
  (function casetaCamino() {
    const blanco = C(240, 241, 236), azul = C(24, 70, 160), gris = C(150, 156, 164);
    const x = CASETA.x, y = CASETA.y;
    box(zona, 9, 14, 10, x, y, 5, blanco, { edge: 0x555a66, edgeOpacity: .5 });    // paredes
    box(zona, 9.3, 14.3, 2.5, x, y, 8.75, azul);                                   // franja azul
    box(zona, 11, 16, 0.8, x, y, 10.4, gris);                                      // techo
    box(zona, 0.4, 4, 7, x - 4.6, y, 3.5, C(190, 205, 215));                       // puerta (da al camino)
  })();

  // ---------- Kiosco blanco con techo de dos niveles (igual al de Electro) ----------

  (function kioscoZona() {
    const blanco = C(240, 241, 236), concreto = C(166, 166, 160), beige = C(206, 198, 164);
    const g = new THREE.Group();
    g.position.set(KIOSCO.x, KIOSCO.y, PISO);
    g.scale.set(KIOSCO.esc, KIOSCO.esc, KIOSCO.esc * 1.35);
    zona.add(g);

    // Parche de tierra con hojarasca de pino alrededor
    const parche = new THREE.Mesh(new THREE.CircleGeometry(13 / KIOSCO.esc, 28),
                                  new THREE.MeshLambertMaterial({ color: C(150, 96, 70) }));
    parche.position.z = 0.15;
    parche.receiveShadow = true;
    g.add(parche);

    function techo(x, y, z, abajo, arriba, alto) {
      const geo = new THREE.CylinderGeometry(arriba * Math.SQRT1_2, abajo * Math.SQRT1_2, alto, 4);
      geo.rotateY(Math.PI / 4);
      geo.rotateX(Math.PI / 2);
      const m = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({ color: beige, side: THREE.DoubleSide }));
      m.position.set(x, y, z + alto / 2);
      m.castShadow = true;
      m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo),
            new THREE.LineBasicMaterial({ color: 0xf4f4ee })));
      g.add(m);
    }
    function celosia(x, y, alto) {                 // poste con enrejado cruzado
      [-1, 1].forEach(a => [-1, 1].forEach(b =>
        box(g, 0.3, 0.3, alto, x + a, y + b, alto / 2 + 0.5, blanco)));
      const s = [];
      for (let z = 0.5; z < alto; z += 2) {
        const z1 = Math.min(z + 2, alto + 0.5);
        [-1, 1].forEach(a => {
          s.push(x - 1, y + a, z, x + 1, y + a, z1,  x + 1, y + a, z, x - 1, y + a, z1);
          s.push(x + a, y - 1, z, x + a, y + 1, z1,  x + a, y + 1, z, x + a, y - 1, z1);
        });
      }
      lines(g, s, 0xf4f4ee, 1);
    }
    function silla(x, y) {
      box(g, 1.6, 1.6, 0.25, x, y, 2.2, blanco);
      box(g, 1.6, 0.25, 2, x, y - 0.7, 3.2, blanco);
      box(g, 1.2, 1.2, 1.6, x, y, 1.3, blanco);
    }

    const lado = 16, m = lado / 2 - 1.2;
    box(g, lado + 2, lado + 2, 0.5, 0, 0, 0.25, concreto, { noShadow: true });
    [-m, m].forEach(a => [-m, m].forEach(b => celosia(a, b, 9)));
    box(g, lado, lado, 0.5, 0, 0, 9.7, blanco);
    techo(0, 0, 9.9, lado + 2.4, lado * 0.62, 2.2);
    box(g, lado * 0.56, lado * 0.56, 0.6, 0, 0, 12.4, blanco);
    techo(0, 0, 12.7, lado * 0.72, 0.6, 2);
    // mesita y dos sillas
    box(g, 2.6, 2.6, 0.3, 0, 0, 3, blanco);
    box(g, 0.5, 0.5, 2.5, 0, 0, 1.7, blanco);
    silla(-3, 0); silla(3, 0);
  })();


  // ---------- Planta de agua (al fondo) ----------
  const gris = C(200, 202, 200), blanco = C(244, 244, 240);
  const azul = C(20, 88, 185), negro = C(30, 32, 36);
  const borde = { edge: 0x555a66, edgeOpacity: .5 };

  // firme de concreto
  box(zona, 66, 74, 0.6, 0, -96, PISO + 0.3, gris, borde);
  const base = PISO + 0.6;

  // caseta blanca con franjas azules y ventana
  box(zona, 24, 16, 17, 17, -122, base + 8.5, blanco, borde);
  box(zona, 25.5, 17.5, 1, 17, -122, base + 17.5, blanco, borde);
  [8, 26].forEach(x => box(zona, 2, 0.6, 15, x, -113.8, base + 7.5, azul));
  box(zona, 16, 0.5, 3.5, 17, -113.8, base + 9, negro);

  // plataforma de la fosa con tapas negras
  box(zona, 34, 22, 3.5, -14, -119, base + 1.75, blanco, borde);
  [-25, -14, -3].forEach(x =>
    [-124, -114].forEach(y => box(zona, 4, 3, 0.4, x, y, base + 3.7, negro))
  );

  // tinacos azules
  const matAzul = mat(20, 88, 185);
  [11, -11].forEach((x, i) => {
    const radio = i === 0 ? 7 : 5.8, alto = i === 0 ? 11 : 9.5;
    redondo(new THREE.CylinderGeometry(radio, radio, alto, 24), matAzul, x, -88, base + alto / 2);
  });

  // techo plano sobre postes
  const matPoste = mat(130, 136, 144);
  [-27, 0, 27].forEach(x =>
    [-103, -72].forEach(y =>
      redondo(new THREE.CylinderGeometry(0.7, 0.7, 19, 8), matPoste, x, y, base + 9.5))
  );
  box(zona, 62, 38, 1, 0, -87.5, base + 19.5, C(50, 55, 66), borde);
})();


// =====================================================================
//  8. VELARIA (frente a Cafetería / Arquitectura y a un lado del Edificio E)
// =====================================================================
const VELARIA = { x: 145, y: 295, giro: -90, escala: 0.9 };

(function crearVelaria() {
  const g = new THREE.Group();
  g.position.set(VELARIA.x, VELARIA.y, 0);
  g.rotation.z = rad(VELARIA.giro);
  g.scale.setScalar(VELARIA.escala);
  world.add(g);

  const ancho = 76;   // eje X
  const prof  = 96;   // eje Y
  const alto  = 26;   // altura máxima de la lona en el centro

  const matConcreto = new THREE.MeshPhongMaterial({ color: C(195, 198, 202), shininess: 4 });
  const matDado     = new THREE.MeshPhongMaterial({ color: C(155, 158, 162), shininess: 4 });
  const matAcero    = new THREE.MeshPhongMaterial({ color: C(242, 244, 248), shininess: 35 });
  const matLona     = new THREE.MeshPhongMaterial({
    color: C(246, 242, 232),
    shininess: 10,
    side: THREE.DoubleSide
  });

  // 1. Piso de concreto de la explanada/velaria
  box(g, ancho + 14, prof + 14, 0.8, 0, 0, 0.4, matConcreto, { edge: 0x6b7280, edgeOpacity: 0.4 });

  // 2. Dados de concreto en las 4 esquinas
  const hx = ancho / 2, hy = prof / 2;
  [[-hx, -hy], [hx, -hy], [-hx, hy], [hx, hy]].forEach(([cx, cy]) => {
    box(g, 5, 5, 4.5, cx, cy, 2.25, matDado, { edge: 0x4b5563, edgeOpacity: 0.5 });
  });

  // 3. Lona tensada curva (paraboloide/domo apoyado en las 4 esquinas)
  const segX = 28, segY = 28;
  const geoLona = new THREE.PlaneGeometry(ancho, prof, segX, segY);
  const pos = geoLona.attributes.position;
  for (let i = 0; i < pos.count; i++) {
    const px = pos.getX(i);
    const py = pos.getY(i);
    const nx = px / hx; // -1 a 1
    const ny = py / hy; // -1 a 1
    // Sube al centro y baja en las esquinas
    const z = 4.2 + (alto - 4.2) * (1 - 0.48 * (nx * nx + ny * ny));
    pos.setZ(i, Math.max(4.0, z));
  }
  geoLona.computeVertexNormals();
  const lona = new THREE.Mesh(geoLona, matLona);
  lona.castShadow = true;
  lona.receiveShadow = true;
  g.add(lona);

  // 4. Arcos metálicos principales (diagonales cruzadas y arcos de borde)
  function crearArco(p0, p1, alturaMax, grosor) {
    const mid = new THREE.Vector3(
      (p0.x + p1.x) / 2,
      (p0.y + p1.y) / 2,
      alturaMax
    );
    const curva = new THREE.QuadraticBezierCurve3(p0, mid, p1);
    const geo = new THREE.TubeGeometry(curva, 24, grosor, 8, false);
    const m = new THREE.Mesh(geo, matAcero);
    m.castShadow = true;
    g.add(m);
  }

  const c1 = new THREE.Vector3(-hx, -hy, 4.2);
  const c2 = new THREE.Vector3( hx, -hy, 4.2);
  const c3 = new THREE.Vector3( hx,  hy, 4.2);
  const c4 = new THREE.Vector3(-hx,  hy, 4.2);

  // Arcos diagonales principales
  crearArco(c1, c3, alto + 1.2, 0.9);
  crearArco(c2, c4, alto + 1.2, 0.9);

  // Arcos perimetrales
  crearArco(c1, c2, alto * 0.72, 0.75);
  crearArco(c2, c3, alto * 0.72, 0.75);
  crearArco(c3, c4, alto * 0.72, 0.75);
  crearArco(c4, c1, alto * 0.72, 0.75);

  // 5. Muro bajo al fondo (como en la referencia)
  const matMuro = new THREE.MeshPhongMaterial({ color: C(214, 206, 186), shininess: 2 });
  box(g, ancho * 0.65, 1.5, 7, 0, -hy + 8, 3.9, matMuro, { edge: 0x6b7280, edgeOpacity: 0.35 });
})();


//-------------------------------------------------------------------------
//  7. CANCHA DE FÚTBOL RÁPIDO
// =====================================================================
(function futbolRapido() {
  const x = 542, y = 374, w = 32, d = 69;
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  world.add(g);
  box(g, w, d, 0.8, 0, 0, 0.4, C(34, 160, 150));
  const h = 1.8, muro = C(250, 238, 215);
  box(g, w + 1.2, 0.6, h, 0, -(d / 2 + 0.3), h / 2 + 0.8, muro);
  box(g, w + 1.2, 0.6, h, 0, d / 2 + 0.3, h / 2 + 0.8, muro);
  box(g, 0.6, d, h, -(w / 2 + 0.3), 0, h / 2 + 0.8, muro);
  box(g, 0.6, d, h, w / 2 + 0.3, 0, h / 2 + 0.8, muro);
  const s = rectSegs(w - 3, d - 3, 0.9)
    .concat(lineSeg(-(w - 3) / 2, 0, (w - 3) / 2, 0, 0.9))
    .concat(ellipseSegs(5, 5, 0.9, 0, 0, 28))
    .concat(rectSegs(w * 0.55, 12, 0.9, 0, -(d - 3) / 2 + 6))
    .concat(rectSegs(w * 0.55, 12, 0.9, 0, (d - 3) / 2 - 6));
  lines(g, s, BLANCO);
  const gp = new THREE.Group();
  gp.position.z = 0.8;
  g.add(gp);
  porteria(gp, 0, -(d - 3) / 2, 9, 4);
  porteria(gp, 0, (d - 3) / 2, 9, 4);
})();

// =====================================================================
//  8. CALLES, BANQUETAS, GLORIETA, CAMINO DE TIERRA Y ANDADOR
// =====================================================================
const calleIzquierda = [
  [519.5, 290.5], [511, 304], [506, 330], [505, 375], [503, 410],
  [499, 418], [490, 423], [470, 423], [445, 422], [421, 421]
];
// Conecta la glorieta este (521, 212) con el inicio de calleIzquierda
const accesoArriba = [[521, 236], [521.5, 255], [521, 275], [519.5, 290.5]];
// calleIzquierda y accesoArriba ahora son parte del bulevar (ver circuitoVial)
const vias = [];
const anchos = [];

// ALTURA DE LA CARRETERA: 1 = como antes, 2 = el doble.
const ALTO_CALLE = 2;
const BAJA_CALLE = (ALTO_CALLE - 1) * 209;   // cuánto baja la parte de abajo

const caminoAbajo = [
  [421, 442], [455, 444], [486, 446], [520, 449], [550, 452], [582, 459],
  [609, 470], [634, 478], [665, 481], [693, 483], [744, 484], [790, 480]
].filter(p => p[0] >= 486)                    // empieza después de la curva
 .map(p => [p[0], p[1] + BAJA_CALLE]);       // el camino de tierra baja junto con la calle
const anchoCamino = 6.5;
const andador = [[515, 335], [540, 335], [570, 337], [620, 339]];

const alturaAsfalto = 0.2, alturaBanqueta = .7, banqueta = 2;
const cAsfalto = 0x4a4e5a, cBanqueta = 0xe8e2d4, cBordillo = 0xb8b2a2, cIsla = 0x6bb04f;
const cTierra = 0xd2b48a, cCuneta = 0xa8895e;
const glorietaX = 521, glorietaY = 212, glorietaR = 26;   // glorieta este (misma altura y que la del oeste)

function normalEn(p, i) {
  const n = p.length;
  let dx, dy;
  if (i === 0) { dx = p[1][0] - p[0][0]; dy = p[1][1] - p[0][1]; }
  else if (i === n - 1) { dx = p[n-1][0] - p[n-2][0]; dy = p[n-1][1] - p[n-2][1]; }
  else { dx = p[i+1][0] - p[i-1][0]; dy = p[i+1][1] - p[i-1][1]; }
  const l = Math.sqrt(dx * dx + dy * dy);
  return [-dy / l, dx / l];
}
function offsetPts(p, d, z) {
  return p.map((q, i) => {
    const nv = normalEn(p, i);
    return [q[0] + nv[0] * d, q[1] + nv[1] * d, z];
  });
}
function cinta(p, ancho, z, color) {
  addStrip(world, offsetPts(p, -ancho / 2, z), offsetPts(p, ancho / 2, z), color, false);
}
function bordillo(p, d1, d2, alto) {
  addStrip(world, offsetPts(p, d1, alto), offsetPts(p, d2, alto), cBanqueta, false);
  [d1, d2].forEach(d => addStrip(world, offsetPts(p, d, 0), offsetPts(p, d, alto), cBordillo, false));
}
function circ(cx, cy, r, z, n) {
  n = n || 48;
  const a = [];
  for (let i = 0; i < n; i++) {
    const t = Math.PI * 2 * i / n;
    a.push([cx + r * Math.cos(t), cy + r * Math.sin(t), z]);
  }
  return a;
}
function anilloAlto(cx, cy, r1, r2, alto, cTop, cLado) {
  addStrip(world, circ(cx, cy, r1, alto), circ(cx, cy, r2, alto), cTop, true);
  addStrip(world, circ(cx, cy, r2, 0), circ(cx, cy, r2, alto), cLado, true);
  if (r1 > 0) addStrip(world, circ(cx, cy, r1, 0), circ(cx, cy, r1, alto), cLado, true);
}

(function dibujarVias() {
  for (let i = 0; i < vias.length; i++) cinta(vias[i], anchos[i], alturaAsfalto, cAsfalto);
  for (let i = 0; i < vias.length; i++) {
    const m = anchos[i] / 2;
    bordillo(vias[i], m, m + banqueta, alturaBanqueta);
    bordillo(vias[i], -m, -(m + banqueta), alturaBanqueta);
  }
  cinta(caminoAbajo, anchoCamino + 3, 0.3, cCuneta);
  cinta(caminoAbajo, anchoCamino, 0.45, cTierra);
  cinta(andador, 5, 0.6, C(196, 112, 90));
})();

// ---------- Lámparas ----------
const bombillaMat = new THREE.MeshBasicMaterial({ color: 0xb8bcc8 });
const brilloMat = new THREE.SpriteMaterial({
  map: texturaBrillo(), transparent: true, opacity: 0,
  depthWrite: false, blending: THREE.AdditiveBlending
});
function lampara(x, y, base, h) {
  box(world, 0.55, 0.55, h, x, y, base + h / 2, C(70, 74, 88));
  const b = new THREE.Mesh(new THREE.SphereGeometry(1.1, 10, 8), bombillaMat);
  b.position.set(x, y, base + h + 0.6);
  world.add(b);
  const s = new THREE.Sprite(brilloMat);
  s.position.copy(b.position);
  s.scale.set(18, 18, 1);
  world.add(s);
}
[[560, 329], [610, 333], [430, 140]]
  .forEach(p => lampara(p[0], p[1], 0.5, 9));
  

// =====================================================================
//  8-B. BULEVAR: banqueta | calzada | camellón con árboles | calzada | banqueta
//  Basado en las fotos del campus (guarniciones amarillas, concreto,
//  cipreses en el camellón y lámparas de doble brazo).
// =====================================================================
const cAmarillo = 0xe8b923, cConcreto = 0x8c8f93, cAcera = 0xbdbcb6, cPasto = 0x5f9e45;

function remuestrear(p, paso) {
  const out = [[p[0][0], p[0][1]]];
  for (let i = 1; i < p.length; i++) {
    const a = p[i - 1], b = p[i];
    const L = Math.hypot(b[0] - a[0], b[1] - a[1]);
    const n = Math.max(1, Math.round(L / paso));
    for (let k = 1; k <= n; k++) out.push([a[0] + (b[0] - a[0]) * k / n, a[1] + (b[1] - a[1]) * k / n]);
  }
  return out;
}

// Raya discontinua hecha con cintas (se ve en cualquier zoom)
function rayas(p, d, ancho, z, dash, gap, color) {
  const q = remuestrear(p, 1), pos = [], idx = [];
  for (let s = 0; s + dash < q.length; s += dash + gap) {
    const base = pos.length / 3;
    for (let j = 0; j <= dash; j++) {
      const i = s + j, n = normalEn(q, i);
      pos.push(q[i][0] + n[0] * (d - ancho / 2), q[i][1] + n[1] * (d - ancho / 2), z,
               q[i][0] + n[0] * (d + ancho / 2), q[i][1] + n[1] * (d + ancho / 2), z);
    }
    for (let j = 0; j < dash; j++) { const a = base + 2 * j; idx.push(a, a + 1, a + 3, a, a + 3, a + 2); }
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  g.setIndex(idx);
  g.computeVertexNormals();
  world.add(new THREE.Mesh(g, mat(color)));
}

function bordeAmarillo(p, d1, d2, alto) {
  addStrip(world, offsetPts(p, d1, alto), offsetPts(p, d2, alto), cAmarillo, false);
  [d1, d2].forEach(d => addStrip(world, offsetPts(p, d, 0.2), offsetPts(p, d, alto), cAmarillo, false));
}

// Ciprés alto y delgado, como los de las fotos
const geoCipres = (function () {
  const g = new THREE.ConeGeometry(1.6, 17, 8);
  g.rotateX(Math.PI / 2);
  return g;
})();
const coloresCipres = [C(28, 92, 62), C(34, 104, 66), C(24, 82, 58)];
const coloresArbusto = [C(90, 150, 70), C(120, 170, 80), C(70, 130, 70)];

function cipres(x, y, zBase, esc) {
  const e = esc || 1;
  const m = new THREE.Mesh(geoCipres, mat(coloresCipres[Math.floor(Math.random() * 3)]));
  m.scale.set(e, e, e * (0.85 + Math.random() * 0.4));
  m.position.set(x, y, zBase + 8.5 * m.scale.z);
  m.castShadow = true; m.receiveShadow = true;
  world.add(m);
}
function arbusto(x, y, zBase) {
  const m = new THREE.Mesh(new THREE.IcosahedronGeometry(1.7, 0), mat(coloresArbusto[Math.floor(Math.random() * 3)]));
  m.scale.z = 0.8;
  m.position.set(x, y, zBase + 1.2);
  m.castShadow = true; m.receiveShadow = true;
  world.add(m);
}

// Lámpara alta de dos brazos (sobre el camellón)
function lamparaDoble(x, y, nx, ny, base) {
  const h = 20, gris = C(150, 154, 162), ang = Math.atan2(ny, nx);
  box(world, 0.7, 0.7, h, x, y, base + h / 2, gris);
  box(world, 11, 0.45, 0.45, x, y, base + h, gris, { rot: ang });
  [-1, 1].forEach(s => {
    const bx = x + nx * 5 * s, by = y + ny * 5 * s;
    const b = new THREE.Mesh(new THREE.BoxGeometry(2.4, 1.1, 0.5), bombillaMat);
    b.position.set(bx, by, base + h - 0.4);
    b.rotation.z = ang;
    world.add(b);
    const sp = new THREE.Sprite(brilloMat);
    sp.position.set(bx, by, base + h - 0.6);
    sp.scale.set(14, 14, 1);
    world.add(sp);
  });
}

// ---- El bulevar completo sobre una ruta ----
function bulevar(ruta, o) {
  o = Object.assign({ mediana: 8, calzada: 10, acera: 4, borde: 1.1,
                      margen: 26, sepCipres: 9, sepLampara: 54 }, o || {});
  const m = o.mediana / 2, W = o.calzada, cb = o.borde, S = o.acera;
  const zC = alturaAsfalto, zP = 0.8, zB = 1.1, zA = 1.0;

  // Camellón de pasto
  addStrip(world, offsetPts(ruta, -(m - cb), zP), offsetPts(ruta, (m - cb), zP), cPasto, false);

  [-1, 1].forEach(s => {
    // Calzada de concreto
    addStrip(world, offsetPts(ruta, s * m, zC), offsetPts(ruta, s * (m + W), zC), cConcreto, false);
    // Raya blanca discontinua al centro de cada calzada
    rayas(ruta, s * (m + W / 2), 0.35, zC + 0.12, 4, 4, 0xffffff);
    // Guarnición amarilla junto al camellón y junto a la banqueta
    bordeAmarillo(ruta, s * (m - cb), s * m, zB);
    bordeAmarillo(ruta, s * (m + W), s * (m + W + cb), zB);
    // Banqueta exterior
    addStrip(world, offsetPts(ruta, s * (m + W + cb), zA), offsetPts(ruta, s * (m + W + cb + S), zA), cAcera, false);
    addStrip(world, offsetPts(ruta, s * (m + W + cb + S), 0), offsetPts(ruta, s * (m + W + cb + S), zA), cBordillo, false);
  });

  // Cipreses, arbustos y lámparas en el camellón
  const q = remuestrear(ruta, 1);
  for (let i = o.margen; i < q.length - o.margen; i++) {
    const k = i - o.margen, n = normalEn(q, i);
    if (k % o.sepCipres === 0) cipres(q[i][0], q[i][1], zP, 1);
    if (k % o.sepCipres === Math.floor(o.sepCipres / 2)) {
      const lado = (Math.floor(k / o.sepCipres) % 2) ? 1.3 : -1.3;
      arbusto(q[i][0] + n[0] * lado, q[i][1] + n[1] * lado, zP);
    }
    if (k % o.sepLampara === Math.floor(o.sepLampara / 2)) lamparaDoble(q[i][0], q[i][1], n[0], n[1], zP);
  }
}

// ---- Carretera de ida y regreso SIN jardinera ----
// Al inicio se angosta poco a poco para unirse con el bulevar.
function carreteraSimple(ruta, opt) {
  const W = 10, cb = 1.1, S = 4, transicion = 45;
  const huecos = (opt && opt.huecos) || [];      // [{lado, y0, y1}]: tramos sin guarnición ni banqueta (cruces, uniones)
  const zC = alturaAsfalto, zB = 1.1, zA = 1.0;
  const q = remuestrear(ruta, 2);
  let recorrido = 0;
  const medio = q.map((p, i) => {                 // mitad de la mediana: de 4 a 0
    if (i) recorrido += Math.hypot(p[0] - q[i-1][0], p[1] - q[i-1][1]);
    return (opt && opt.sinTransicion ? 0 : 4) * Math.max(0, 1 - recorrido / transicion);
  });
  // puntos a una distancia d del borde del carril, del lado s
  const lado = (s, d, z) => q.map((p, i) => {
    const n = normalEn(q, i), t = s * (medio[i] + W + d);
    return [p[0] + n[0] * t, p[1] + n[1] * t, z];
  });

  addStrip(world, lado(-1, 0, zC), lado(1, 0, zC), cConcreto, false);   // calzada
  const enHueco = (i, s) => huecos.some(h => h.lado === s && q[i][1] >= h.y0 && q[i][1] <= h.y1);
  const trozos = s => {                                                  // tramos continuos sin hueco
    const r = []; let ini = -1;
    for (let i = 0; i < q.length; i++) {
      const ok = !enHueco(i, s);
      if (ok && ini < 0) ini = i;
      if (ini >= 0 && (!ok || i === q.length - 1)) { const fin = ok ? i : i - 1; if (fin - ini >= 1) r.push([ini, fin]); ini = -1; }
    }
    return r;
  };
  [-1, 1].forEach(s => {
    const A0 = lado(s, 0, zB), A1 = lado(s, cb, zB), B0 = lado(s, 0, zC),
          C1 = lado(s, cb, zA), C2 = lado(s, cb + S, zA), D0 = lado(s, cb + S, 0), D1 = lado(s, cb + S, zA);
    trozos(s).forEach(r => {
      const t = a => a.slice(r[0], r[1] + 1);
      addStrip(world, t(A0), t(A1), cAmarillo, false);  // guarnición
      addStrip(world, t(B0), t(A0), cAmarillo, false);
      addStrip(world, t(C1), t(C2), cAcera, false);     // banqueta
      addStrip(world, t(D0), t(D1), cBordillo, false);
    });
  });
  rayas(q, 0, 0.5, zC + 0.12, 5, 3, 0xffffff);                          // divide los dos sentidos
}

// Anillo elevado (banqueta) con aberturas donde entran las calles
function anilloAbierto(cx, cy, r1, r2, alto, cTop, cLado, aberturas) {
  const n = 120;
  const dentro = t => (aberturas || []).some(ab => {
    let d = Math.abs(Math.atan2(Math.sin(t - ab[0]), Math.cos(t - ab[0])));
    return d < ab[1];
  });
  let seg = [];
  const cerrar = () => {
    if (seg.length > 1) {
      const A = seg.map(t => [cx + r1 * Math.cos(t), cy + r1 * Math.sin(t)]);
      const B = seg.map(t => [cx + r2 * Math.cos(t), cy + r2 * Math.sin(t)]);
      addStrip(world, A.map(q => [q[0], q[1], alto]), B.map(q => [q[0], q[1], alto]), cTop, false);
      addStrip(world, B.map(q => [q[0], q[1], 0]), B.map(q => [q[0], q[1], alto]), cLado, false);
      addStrip(world, A.map(q => [q[0], q[1], 0]), A.map(q => [q[0], q[1], alto]), cLado, false);
    }
    seg = [];
  };
  for (let i = 0; i <= n; i++) {
    const t = Math.PI * 2 * i / n;
    if (dentro(t)) cerrar(); else seg.push(t);
  }
  cerrar();
}

// Glorieta estilo bulevar (concreto, anillo, isla con cipreses y flores).
// aberturas: [[ángulo, semiancho]] — ángulo 0 = este, π/2 = sur, π = oeste.
function glorietaBulevar(gX, gY, gR, aberturas) {
  const Z = alturaAsfalto;
  addStrip(world, circ(gX, gY, 0, Z + 0.05), circ(gX, gY, gR, Z + 0.05), cConcreto, true);
  anilloAbierto(gX, gY, gR, gR + banqueta, alturaBanqueta, cBanqueta, cBordillo, aberturas);
  anilloAlto(gX, gY, 0, gR * 0.5, alturaBanqueta * 0.7, cIsla, cBordillo);
  for (let i = 0; i < 8; i++) {
    const a = i * Math.PI / 4;
    cipres(gX + Math.cos(a) * gR * 0.3, gY + Math.sin(a) * gR * 0.3, alturaBanqueta * 0.7, 0.8);
  }
  [0, 1, 2, 3, 4, 5].forEach(i => {
    const a = i * Math.PI / 3;
    const f = new THREE.Mesh(new THREE.SphereGeometry(0.9, 8, 6), mat([0xff7aa8, 0xffd166, 0xffffff][i % 3]));
    f.position.set(gX + Math.cos(a) * 4, gY + Math.sin(a) * 4, alturaBanqueta * 0.7 + 0.6);
    world.add(f);
  });
}

// Glorieta de pinos (curva de la carretera oeste). Se llena en circuitoVial; los pinos se plantan en plazaAndadores.
const glorietaPlaza = { x: 0, y: 0, R: 26 };
function glorietaIsla(gX, gY, gR, aberturas) {
  const Z = alturaAsfalto;
  addStrip(world, circ(gX, gY, 0, Z + 0.05), circ(gX, gY, gR, Z + 0.05), cConcreto, true);
  anilloAbierto(gX, gY, gR, gR + banqueta, alturaBanqueta, cBanqueta, cBordillo, aberturas);
  anilloAlto(gX, gY, 0, gR * 0.5, alturaBanqueta * 0.7, cIsla, cBordillo);
}

const rutaCarreteraOeste = [];    // la usa el camino de adoquín para saber dónde termina
const rutaSur = [];               // eje de la carretera que baja de la glorieta oeste (junto al estacionamiento de autos)
(function circuitoVial() {
  const Z = alturaAsfalto;
  const FRENTE_Y = 212;
  // La calle mide ~964 (4x lo anterior): del borde de la glorieta este (x≈495)
  // hacia el oeste, mucho más allá del edificio de Electromecánica (x≈300).
  const LARGO = 964;
  const X_ESTE = glorietaX - glorietaR;          // 495
  const X_OESTE = X_ESTE - LARGO;                // borde oeste de la calle
  const gX = X_OESTE - 26, gY = FRENTE_Y, gR = 26;   // glorieta oeste al final de la calle

  function suave(pts, n) {
    const c = new THREE.CatmullRomCurve3(
      pts.map(p => new THREE.Vector3(p[0], p[1], 0)), false, 'centripetal');
    return c.getSpacedPoints(n).map(v => [v.x, v.y]);
  }

  // PARTE AMARILLA DEL MAPA: abajo y lado izquierdo, sin jardinera.
  // Va de la curva del tramo rojo hasta la glorieta oeste.
  const factorY = (209 + BAJA_CALLE) / 418;      // se ajusta con ALTO_CALLE
  // Forma pedida (trazo rojo): sale recto de la glorieta hacia el sur, gira en la esquina de abajo,
  // corre derecho hacia el este con curvitas, sube en una curva y se une recto al tramo rojo.
  // Los puntos van de este a oeste (x e y del mapa). Mueve las x del lado oeste o las y del fondo para ajustar.
  const puntosAmarillo = [
    [430, 636], [350, 638], [290, 639], [240, 641], [206, 653],
    [186, 684], [178, 714], [170, 733], [130, 736], [60, 734],
    [-20, 736], [-100, 734], [-180, 737], [-260, 735], [-340, 734],
    [-420, 736], [-470, 732], [-495, 718], [-506, 695], [-508, 650],
    [-506, 590], [-509, 540], [-506, 490], [-509, 440], [-506, 390],
    [-508, 340], [-505, 295], [-503, 262], [-503, 250],
    [gX, gY + 17]
  ].map(p => [p[0], p[1] <= 262 ? p[1] : 212 + (p[1] - 212) * factorY]);

  // Calle recta de glorieta a glorieta
  const frente = suave([
    [gX + 17, FRENTE_Y], [gX + 330, FRENTE_Y], [gX + 660, FRENTE_Y], [300, FRENTE_Y],
    [glorietaX - 17, FRENTE_Y]
  ], 420);

  // Calle del kiosco y las canchas: ahora bulevar de doble sentido.
  // Sale de la glorieta este, baja por el oeste del kiosco/canchas y gira al oeste
  // hasta unirse con la curva del lado izquierdo (una sola ruta continua).
  const puntosRojo = [
    [glorietaX, glorietaY + 17], [521, 262], [516, 285], [505, 310], [498, 335],
    [497, 375],
    // tramo recto nuevo y curva de abajo
    ...(BAJA_CALLE > 80 ? [[496.4, 375 + BAJA_CALLE * 0.33], [495.6, 375 + BAJA_CALLE * 0.7]] : []),
    ...[[495, 405], [490, 418], [480, 423], [462, 423.5]].map(p => [p[0], p[1] + BAJA_CALLE])
  ];

  // Una sola curva (para que no quede hueco) que se corta donde cambia de color
  const completa = suave(puntosRojo.concat(puntosAmarillo), 1600);
  const union = puntosRojo[puntosRojo.length - 1];
  const dist = p => Math.hypot(p[0] - union[0], p[1] - union[1]);
  const corte = completa.reduce((m, p, i) => dist(p) < dist(completa[m]) ? i : m, 0);
  const sur = completa.slice(0, corte + 2);       // rojo
  const izquierda = completa.slice(corte);        // amarillo
  izquierda.forEach(p => rutaCarreteraOeste.push(p));

  bulevar(sur);                  // rojo: con jardinera y árboles
  bulevar(frente);               // rojo: con jardinera y árboles
  // ---- GLORIETA EN LA CURVA (círculo naranja del plano) ----
  // GLORIETA_X = en qué x de la carretera oeste va la glorieta. Entran: este (0), oeste (π) y sur (π/2).
  const GLORIETA_X = -445;
  let iG = 0;
  izquierda.forEach((p, i) => { if (Math.abs(p[0] - GLORIETA_X) < Math.abs(izquierda[iG][0] - GLORIETA_X)) iG = i; });
  const gc = izquierda[iG], ABRE = 17;
  const dG = p => Math.hypot(p[0] - gc[0], p[1] - gc[1]);
  let ia = iG; while (ia > 0 && dG(izquierda[ia]) < ABRE) ia--;
  let ib = iG; while (ib < izquierda.length - 1 && dG(izquierda[ib]) < ABRE) ib++;
  carreteraSimple(izquierda.slice(0, ia + 1));                              // amarillo, lado este de la glorieta
  carreteraSimple(izquierda.slice(ib), { sinTransicion: true });            // amarillo, lado oeste (la curva)
  glorietaPlaza.x = gc[0]; glorietaPlaza.y = gc[1]; glorietaPlaza.R = 26;
  glorietaIsla(gc[0], gc[1], 26, [[0, 45 * Math.PI / 180], [Math.PI, 45 * Math.PI / 180], [Math.PI / 2, 45 * Math.PI / 180]]);
  // Calle que sale de la glorieta hacia el sur (borde inferior del plano) y termina junto a la glorieta de ladrillo
  // (prolongada hacia el sur: pasa junto al estacionamiento de autos y llega a la entrada principal)
  const ptsSur = suave([
    [gc[0], gc[1] + ABRE], [gc[0], gc[1] + 60], [gc[0] + 0.5, gc[1] + 130], [gc[0] + 2, gc[1] + 190],
    [gc[0] + 8.5, gc[1] + 221], [gc[0] + 8.2, gc[1] + 250], [gc[0] + 7.8, gc[1] + 275], [gc[0] + 7, gc[1] + 300]
  ], 330);
  ptsSur.forEach(p => rutaSur.push(p));
  // La calle sur llega hasta y = 893; de ahí en adelante el camino 1 (gris claro, en embudo) y el camino 2 (gris oscuro)
  // se dibujan en entradaYEstacionamiento.
  carreteraSimple(ptsSur.filter(p => p[1] <= 893), { sinTransicion: true, huecos: [
    { lado: -1, y0: 868, y1: 99999 },     // lado este: se abre para el camino 2
    { lado: 1,  y0: 950, y1: 99999 }      // lado oeste: se abre hacia el estacionamiento de autos
  ] });


  // Glorietas (misma que la del bulevar)
  const AB = 45 * Math.PI / 180;      // semiancho de la abertura para el bulevar
  glorietaBulevar(gX, gY, gR, [[0, AB], [Math.PI / 2, AB]]);                       // oeste: entra el bulevar (este) y la curva (sur)
  glorietaBulevar(glorietaX, glorietaY, glorietaR, [[Math.PI, AB], [Math.PI / 2, AB]]);  // este: bulevar (oeste) y calle al kiosco (sur)
})();

// =====================================================================
//  9. ÁRBOLES: PINOS Y COPAS REDONDAS
// =====================================================================
const arboles = [
  [765, 300, 5], [768, 350, 5], [766, 400, 5], [760, 440, 4.5],
  [660, 232, 4.5], [705, 230, 4.5],
  [550, 280, 5], [570, 260, 5], [600, 255, 5],
  [558, 299, 4],
  [572, 382, 3], [585, 385, 3.5], [598, 382, 3],
];
const pinos = [C(30, 112, 84), C(44, 134, 90), C(26, 98, 96), C(66, 146, 78)];
const copas = [C(242, 150, 92), C(240, 198, 78), C(242, 132, 156), C(130, 196, 92)];
const balanceo = [];

function cono(parent, zBase, rBase, alto, color) {
  const g = new THREE.ConeGeometry(rBase, alto, 7);
  g.rotateX(Math.PI / 2);
  const m = new THREE.Mesh(g, mat(color));
  m.position.z = zBase + alto / 2;
  m.castShadow = true;
  m.receiveShadow = true;
  parent.add(m);
}
function arbol(x, y, r, i) {
  const g = new THREE.Group();
  g.position.set(x, y, 0);
  world.add(g);
  const redondo = (i % 4 === 1);
  if (!redondo) {
    box(g, r * 0.25, r * 0.25, r, 0, 0, r * 0.5, C(112, 78, 50));
    const verde = pinos[i % pinos.length];
    cono(g, r * 0.8, r * 1.2, r * 1.0, verde);
    cono(g, r * 1.6, r * 0.9, r * 0.9, verde);
    cono(g, r * 2.3, r * 0.6, r * 0.8, verde);
  } else {
    box(g, r * 0.28, r * 0.28, r * 1.3, 0, 0, r * 0.65, C(112, 78, 50));
    const col = copas[(i >> 2) % copas.length];
    const a = new THREE.Mesh(new THREE.IcosahedronGeometry(r * 1.15, 0), mat(col));
    a.position.z = r * 2.0;
    a.castShadow = true;
    a.receiveShadow = true;
    const b = new THREE.Mesh(new THREE.IcosahedronGeometry(r * 0.75, 0), mat(col));
    b.position.set(r * 0.7, 0, r * 2.6);
    b.castShadow = true;
    g.add(a);
    g.add(b);
  }
  balanceo.push({ g: g, fase: Math.random() * 6.28 });
}
arboles.forEach((a, i) => arbol(a[0], a[1], a[2], i));

// =====================================================================
//  AMBIENTE: NUBES, ESTRELLAS Y ETIQUETAS
// =====================================================================
const nubeMat = new THREE.MeshLambertMaterial({ color: 0xffffff, transparent: true, opacity: 0.9 });
const nubes = new THREE.Group();
scene.add(nubes);
const nubesLista = [];

(function crearNubes() {
  for (let i = 0; i < 9; i++) {
    const g = new THREE.Group();
    const n = 4 + Math.floor(Math.random() * 3);
    for (let k = 0; k < n; k++) {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(14 + Math.random() * 14, 1), nubeMat);
      m.position.set((k - n / 2) * 20 + Math.random() * 6,
                     Math.random() * 8, (Math.random() - 0.5) * 20);
      m.scale.y = 0.6;
      m.castShadow = true;
      g.add(m);
    }
    g.position.set((Math.random() - 0.5) * 1500, 200 + Math.random() * 40,
                   (Math.random() - 0.5) * 900);
    nubes.add(g);
    nubesLista.push({ g: g, v: 5 + Math.random() * 7 });
  }
})();

const estrellasMat = new THREE.PointsMaterial({
  color: 0xffffff, size: 14, transparent: true, opacity: 0,
  fog: false, depthWrite: false
});
(function crearEstrellas() {
  const p = [];
  for (let i = 0; i < 1400; i++) {
    const a = Math.random() * Math.PI * 2;
    const e = Math.acos(Math.random() * 0.95 + 0.05);
    p.push(3500 * Math.sin(e) * Math.cos(a),
           3500 * Math.cos(e),
           3500 * Math.sin(e) * Math.sin(a));
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(p, 3));
  scene.add(new THREE.Points(g, estrellasMat));
})();

const etiquetas = new THREE.Group();
world.add(etiquetas);
function etiqueta(txt, x, y, z, color) {
  const s = new THREE.Sprite(new THREE.SpriteMaterial({
    map: texturaEtiqueta(txt, color), transparent: true, depthWrite: false
  }));
  s.position.set(x, y, z);
  s.scale.set(48, 12, 1);
  etiquetas.add(s);
}
etiqueta('Sistemas', 450 + IZQUIERDA, 150 - ATRAS, 52, '#3f7fd6');
etiqueta('Contabilidad', 390 + IZQUIERDA, 150 - ATRAS, 52, '#e0674a');
etiqueta('Mecatrónica', 425 + IZQUIERDA, 65 - ATRAS, 52, '#2aa377');
etiqueta('Electromecanica', 300 + IZQUIERDA, 65 - ATRAS, 52, '#d9961a');
etiqueta('Pista', 683, 354, 30, '#d84a3a');
etiqueta('Kiosco', 543, 308, 30, '#e5604a');
etiqueta('Básquet', 592, 312, 24, '#e07a30');
etiqueta('Voleibol', 586, 357, 22, '#caa23a');
etiqueta('Fútbol rápido', 542, 374, 22, '#1d9a90');

// =====================================================================
//  ESTACIONAMIENTO al OESTE de Electromecánica (largo de norte a sur)
//  Línea blanca central, cajones y autos en los dos bordes largos,
//  guarniciones amarillas y entrada abierta hacia el bulevar.
// =====================================================================
(function estacionamiento() {
  const cAsf = C(76, 78, 86);
  const X0 = 50, X1 = 196, Y0 = 3.8, Y1 = 153.8; //81 ancho x  196 de largo
  const CX = (X0 + X1) / 2, CY = (Y0 + Y1) / 2;
  const ENT0 = CX - 28, ENT1 = CX + 28; // abertura de entrada (sur), centrada

  // Asfalto y banqueta pegada al edificio
  box(world, X1 - X0, Y1 - Y0, 0.4, CX, CY, 0.2, cAsf);
  box(world, 7, Y1 - Y0, 0.6, X1 + 3.5, CY, 0.3, C(189, 188, 182));

  // Guarniciones amarillas: oeste, este, norte y sur (con la entrada abierta)
  box(world, 1.2, Y1 - Y0, 0.9, X0 - 0.6, CY, 0.45, cAmarillo);
  box(world, 1.2, Y1 - Y0, 0.9, X1 + 0.6, CY, 0.45, cAmarillo);
  box(world, X1 - X0 + 2.4, 1.2, 0.9, CX, Y0 - 0.6, 0.45, cAmarillo);
  box(world, ENT0 - X0, 1.2, 0.9, X0 + (ENT0 - X0) / 2, Y1 + 0.6, 0.45, cAmarillo);
  box(world, X1 - ENT1, 1.2, 0.9, X1 - (X1 - ENT1) / 2, Y1 + 0.6, 0.45, cAmarillo);

  // Entrada ancha con rampa sobre la banqueta del bulevar
  addStrip(world,
    [[ENT0, Y1, 0.42], [ENT0, 192.6, 1.2], [ENT0, 197.4, 1.2], [ENT0, 199.8, 0.3]],
    [[ENT1, Y1, 0.42], [ENT1, 192.6, 1.2], [ENT1, 197.4, 1.2], [ENT1, 199.8, 0.3]],
    cAsf, false);

  // Línea blanca central (a lo largo del estacionamiento)
  lines(world, lineSeg(CX, Y0 + 3, CX, Y1 - 3, 0.45), 0xffffff, 1);

  // Cajones en los dos bordes largos: rayas perpendiculares al borde
  const prof = 5.5, ancho = 2.8, nb = Math.floor((Y1 - Y0 - 6) / ancho), ys0 = Y0 + 3;
  const rayasBlancas = [];
  [[X0, 1], [X1, -1]].forEach(([xb, dir]) => {
    for (let k = 0; k <= nb; k++) {
      const y = ys0 + k * ancho;
      rayasBlancas.push(xb, y, 0.45, xb + dir * prof, y, 0.45);
    }
    rayasBlancas.push(xb + dir * prof, ys0, 0.45, xb + dir * prof, ys0 + nb * ancho, 0.45);
  });
  lines(world, rayasBlancas, 0xffffff, 0.9);

  // Autos (largo en x, hacia el borde)
  const autosColor = [C(200, 40, 44), C(110, 116, 126), C(236, 236, 238), C(28, 32, 40),
                      C(40, 80, 160), C(150, 154, 160), C(190, 60, 50), C(90, 100, 112)];
  const vidrio = C(44, 54, 68), bajos = C(30, 32, 38);
  function auto(x, y, col) {
    box(world, 4.2, 1.9, 0.45, x, y, 0.4 + 0.225, bajos, { noShadow: true });
    box(world, 4.6, 2.0, 0.8, x, y, 0.4 + 0.45 + 0.4, col);
    box(world, 2.4, 1.7, 0.7, x - 0.1, y, 0.4 + 0.45 + 0.8 + 0.35, vidrio);
  }
  [[X0, 1], [X1, -1]].forEach(([xb, dir]) => {
    for (let k = 0; k < nb; k++) {
      if (Math.random() < 0.25) {
        auto(xb + dir * (prof / 2) + (Math.random() - 0.5) * 0.3,
             ys0 + (k + 0.5) * ancho + (Math.random() - 0.5) * 0.3,
             autosColor[Math.floor(Math.random() * autosColor.length)]);
      }
    }
  });

  // Pinos por el lado oeste, como en las fotos
  //[62, 100, 138, 172].forEach((y, i) => arbol(X0 - 7, y, 4, i * 2));

  // Lámparas
  [CX - 35, CX + 35].forEach(x => [85, 145].forEach(y => lampara(x, y, 0.4, 10)));

  etiqueta('Estacionamiento', CX, CY, 24, '#6b7280');
})();

// =====================================================================
//  ÁREA ELECTRO: banqueta entre el bulevar y los edificios
//  Pegar dentro del HTML, justo ANTES de la sección "DÍA / NOCHE".
//  Coordenadas del mapa: x → derecha, y → hacia la calle, z → arriba.
// =====================================================================
(function areaElectro() {
  const tonos = [C(168, 168, 162), C(180, 179, 172), C(157, 158, 154)];
  const cJunta = C(112, 113, 108), cHierba = C(88, 134, 62);
  const blanco = C(238, 240, 236), azul = C(24, 70, 160), gris = C(150, 156, 164);

  // ---------- Losas de concreto ----------
  function firme(x0, x1, y0, y1) {
    box(world, x1 - x0, y1 - y0, 0.8, (x0 + x1) / 2, (y0 + y1) / 2, 0.4, cJunta, { noShadow: true });
  }
  function losas(x0, x1, y0, y1, tam) {
    const w = x1 - x0, d = y1 - y0, horizontal = w >= d;
    const largo = horizontal ? w : d;
    const n = Math.max(1, Math.round(largo / (tam || 11))), p = largo / n;
    for (let i = 0; i < n; i++) {
      const color = tonos[(i + Math.floor(y0)) % tonos.length];
      if (horizontal) box(world, p - 0.3, d, 1, x0 + p * (i + 0.5), (y0 + y1) / 2, 0.5, color, { noShadow: true });
      else            box(world, w, p - 0.3, 1, (x0 + x1) / 2, y0 + p * (i + 0.5), 0.5, color, { noShadow: true });
    }
  }

  // Ancho de la banqueta: de la pared de los edificios (Y_ESC) a la calle (Y_CALLE).
  // Las escaleras (sección 6) quedan encima de ella.
  const Y_ESC = 155, Y_CALLE = 192.9, Y_MED = (Y_ESC + Y_CALLE) / 2;
  const X_CURVA = 486;                  // donde empieza la curva de la glorieta este
  const ENT0 = 95, ENT1 = 151;          // hueco para la entrada del estacionamiento
  const espejoX = x => 2 * 13 - x;      // refleja entre las dos glorietas (centro x = 13)
  const espejoY = y => 2 * glorietaY - y;   // pasa al otro lado de la calle

  // Tramo recto: dos filas de losas y junta central con pasto
  function tramo(x0, x1, ya, yb) {
    const ym = (ya + yb) / 2;
    firme(x0, x1, ya, yb);
    losas(x0, x1, ya, ym - 0.3, 14);
    losas(x0, x1, ym + 0.3, yb, 14);
    box(world, x1 - x0, 0.6, 0.95, (x0 + x1) / 2, ym, 0.475, cHierba, { noShadow: true });
  }

  // 1) Lado de los edificios, de glorieta a glorieta
  tramo(espejoX(X_CURVA), ENT0, Y_ESC, Y_CALLE);
  tramo(ENT1, X_CURVA, Y_ESC, Y_CALLE);

  // Del otro lado de la calle: UNA sola fila. En el oeste sigue la orilla de la curva.
  const S0 = espejoY(Y_CALLE), S1 = S0 + (Y_CALLE - Y_ESC) / 2;
  const X_SUR0 = -446, X_SUR1 = 492;
  firme(X_SUR0, X_SUR1, S0, S1);
  losas(X_SUR0, X_SUR1, S0, S1, 14);
  const orilla = [[-473.5, S0], [-473.5, S1]];
  addStrip(world, orilla.map(p => [p[0], p[1], 1]), orilla.map(p => [X_SUR0, p[1], 1]), tonos[1], false);
  lines(world, [-460, S0, 1.05, -460, S1, 1.05], cJunta, 1);

  // 2) Andador hacia Electromecánica (la "T" del dibujo)
  // Alineado con las dos columnas centrales de Electromecánica
  firme(240, 260, 65, Y_ESC);
  losas(240, 260, 65, Y_ESC);

  // 3) Remates curvos junto a las dos glorietas, del lado de los edificios
  const rInt = 28.5;                                    // orilla junto a la glorieta
  const rExt = rInt + (Y_CALLE - Y_ESC);                // orilla del lado de los edificios
  const a0 = Math.asin((glorietaY - Y_CALLE) / rInt);
  const b0 = Math.asin((glorietaY - Y_ESC) / rExt);
  const FIN = rad(265);
  const enArco = (r, a) => [glorietaX + r * Math.cos(a), glorietaY + r * Math.sin(a)];
  const calle = [[X_CURVA, Y_CALLE]], fondo = [[X_CURVA, Y_ESC]];
  for (let i = 0; i <= 12; i++) {
    calle.push(enArco(rInt, Math.PI + a0 + (FIN - Math.PI - a0) * i / 12));
    fondo.push(enArco(rExt, Math.PI + b0 + (FIN - Math.PI - b0) * i / 12));
  }
  [false, true].forEach(oeste => {
  const px = x => oeste ? espejoX(x) : x;
  // punto entre las dos orillas (f = 0 fondo, f = 1 calle)
  const entre = (i, f, z) => [px(fondo[i][0] + (calle[i][0] - fondo[i][0]) * f),
                              fondo[i][1] + (calle[i][1] - fondo[i][1]) * f, z];
  const juntas = [];
  [0, 1, 5, 9, 13].forEach((ini, k, cortes) => {
    if (k === cortes.length - 1) return;
    const ids = [];
    for (let i = ini; i <= cortes[k + 1]; i++) ids.push(i);
    addStrip(world, ids.map(i => entre(i, 0, 1)), ids.map(i => entre(i, 1, 1)), tonos[k % tonos.length], false);
    juntas.push(...entre(ini, 0, 1.05), ...entre(ini, 1, 1.05));
  });
  lines(world, juntas, cJunta, 1);
  const todos = fondo.map((p, i) => i);
  addStrip(world, todos.map(i => entre(i, 0.49, 1.03)), todos.map(i => entre(i, 0.51, 1.03)), cHierba, false);
  });

  // ---------- Faroles blancos ----------
  function farol(x, y) {
    box(world, 1.1, 1.1, 2, x, y, 2, azul);
    box(world, 0.6, 0.6, 17, x, y, 9.5, blanco);
    const foco = new THREE.Mesh(new THREE.SphereGeometry(1.3, 10, 8), bombillaMat);
    foco.position.set(x, y, 18.8);
    foco.scale.z = 0.75;
    world.add(foco);
    box(world, 3, 3, 0.5, x, y, 19.9, gris);
    const luz = new THREE.Sprite(brilloMat);
    luz.position.copy(foco.position);
    luz.scale.set(16, 16, 1);
    world.add(luz);
  }
  for (let x = -435; x <= 465; x += 60)                        // lado de los edificios
    if (x < ENT0 - 3 || x > ENT1 + 3) farol(x, 178);           // (sin estorbar la entrada)
  for (let x = -375; x <= 465; x += 60) farol(x, S1 - 1.5);   // otro lado

  // ---------- Árboles verde amarillo (foto 4) ----------
  [213, 223, 233, 268, 278, 288, 298].forEach((x, i) => {
    const g = new THREE.Group();
    g.position.set(x, 149, 0);
    world.add(g);
    const verde = i % 2 ? C(152, 172, 48) : C(124, 154, 44);
    box(g, 1.1, 1.1, 6, 0, 0, 3, C(118, 100, 82));
    cono(g, 4, 3.8, 9, verde);
    cono(g, 8.5, 3.1, 9, verde);
    cono(g, 13.5, 2.1, 7.5, verde);
    balanceo.push({ g: g, fase: i * 0.9 });
  });

  // ---------- Caseta blanca con franja azul (foto 2) ----------
  box(world, 14, 9, 10, 312, 150, 5, blanco, { edge: 0x555a66, edgeOpacity: .5 });
  box(world, 14.3, 9.3, 2.5, 312, 150, 8.75, azul);
  box(world, 16, 11, 0.8, 312, 150, 10.4, gris);
  box(world, 4, 0.4, 7, 312, 154.6, 3.5, C(190, 205, 215));

  // ---------- Bote de basura azul ----------
  box(world, 2.2, 2.2, 3.2, 385, 190.5, 2.6, azul, { edge: 0x10264f });
  box(world, 0.35, 0.35, 6, 387.5, 190.5, 4, blanco);
  box(world, 0.4, 1.4, 2, 387.5, 190.5, 7, blanco);

  // ---------- Señal de cruce peatonal ----------
  box(world, 0.35, 0.35, 8, 350, 191.5, 5, gris);
  const senal = box(world, 0.4, 3.6, 3.6, 350, 191.5, 10.5, C(245, 205, 40), { edge: 0x222222 });
  senal.rotation.x = Math.PI / 4;
  const negro = C(25, 25, 25);
  box(world, 0.6, 0.55, 1.3, 350, 191.5, 10.7, negro);            // cuerpo
  box(world, 0.6, 0.6, 0.6, 350, 191.5, 11.85, negro);            // cabeza
  [-1, 1].forEach(s => {                                          // piernas
    const pierna = box(world, 0.6, 0.3, 1.3, 350, 191.5 + s * 0.35, 9.6, negro);
    pierna.rotation.x = s * 0.45;
  });

  // ---------- Paso peatonal frente a Contabilidad ----------
  const PX = 340;                          // centro del paso (centro del edificio)
  const amarillo = C(232, 180, 45), rayaB = C(232, 232, 226);

  // Quita los cipreses, arbustos y lámparas del camellón que estorban
  world.children.filter(o => Math.abs(o.position.x - PX) < 9 &&
                             Math.abs(o.position.y - glorietaY) < 6)
                .forEach(o => world.remove(o));

  // Reductor con franjas en zigzag sobre cada carril
  const perfil = [[-7, 0.25], [-4, 1.15], [0, 1.15], [4, 1.15], [7, 0.25]];
  [[198, 208], [216, 226]].forEach(([ya, yb]) => {
    const ancho = 1.25;
    for (let i = -2; ya + i * ancho < yb; i++) {
      const orillaPaso = extra => perfil.map(([dx, z]) => {
        const y = ya + i * ancho + extra + 1.6 * (1 - Math.abs(dx) / 7);
        return [PX + dx, Math.min(yb, Math.max(ya, y)), z];
      });
      addStrip(world, orillaPaso(0), orillaPaso(ancho), (i + 2) % 2 ? rayaB : amarillo, false);
    }
  });

  // Uniones de concreto con las banquetas (cubren la guarnición)
  [[Y_CALLE, 198], [226, S0]].forEach(([ya, yb]) =>
    box(world, 8, yb - ya, 0.9, PX, (ya + yb) / 2, 0.75, tonos[0], { noShadow: true }));

  // Cruce pintado en el camellón
  box(world, 10, 8, 0.5, PX, glorietaY, 0.95, C(70, 128, 140), { noShadow: true });
  box(world, 6, 8, 0.1, PX, glorietaY, 1.22, C(62, 96, 150), { noShadow: true });

  // Botes de basura con marco blanco
  [-2.4, 2.4].forEach(dx => box(world, 0.3, 0.3, 8, PX + dx, glorietaY, 5.2, blanco));
  box(world, 5.1, 0.3, 0.3, PX, glorietaY, 9.2, blanco);
  [-1.15, 1.15].forEach(dx => {
    box(world, 1.9, 1.7, 3.6, PX + dx, glorietaY, 3.4, azul, { edge: 0x10264f });
    box(world, 1.7, 0.25, 1.4, PX + dx, glorietaY, 8.2, blanco, { edge: 0x8a2a2a });
  });

  // ---------- Detrás de Sistemas (foto 3): cipreses y registro ----------
  cipres(448, 150, 0, 0.7);
  cipres(458, 149, 0, 0.8);
  box(world, 4, 4, 1.8, 436, 151, 0.9, C(150, 146, 136), { edge: 0x4a4a44 });
  box(world, 2.2, 2.2, 0.2, 436, 151, 1.9, C(92, 70, 54));
})();

// =====================================================================
//  CAMINO RECTO desde la banqueta hacia el sur (11 plaquitas)
//  CX = centro del camino en x · ANCHO = ancho (igual a una losa de la banqueta)
//  LARGO_LOSA = largo de cada plaquita · N = cuántas plaquitas
// =====================================================================
(function caminoSur() {
  const tonos = [C(168, 168, 162), C(180, 179, 172), C(157, 158, 154)];
  const junta = C(112, 113, 108);
  const CX = -64.6, ANCHO = 28, LARGO_LOSA = 12, N = 10; //para cambiar el ancho de las lozas
  const Y0 = 155;                                   // orilla de la banqueta del lado de los edificios
  const largoTotal = N * LARGO_LOSA;

  box(world, ANCHO, largoTotal, 0.8, CX, Y0 - largoTotal / 2, 0.4, junta, { noShadow: true });
  for (let i = 0; i < N; i++)
    box(world, ANCHO - 0.3, LARGO_LOSA - 0.3, 1, CX, Y0 - LARGO_LOSA * (i + 0.5), 0.5, tonos[i % 3], { noShadow: true });
})();

// =====================================================================
//  JARDÍN Y BANQUETA DE ELECTROMECÁNICA
//  Pegar justo DESPUÉS del bloque areaElectro.
// =====================================================================
(function jardinElectro() {
  const blanco = C(240, 241, 236), azul = C(24, 70, 160), amarillo = C(226, 180, 40);
  const concreto = C(166, 166, 160), concreto2 = C(182, 181, 174), junta = C(112, 113, 108);
  const beige = C(206, 198, 164), tierra = C(112, 86, 62), verde = C(66, 118, 52);

  // El camino corre entre las paredes de Electro y Mecatrónica (y = 40)
  // y el frente del jardín y de Sistemas (y = 65).
  const C0 = 47.5, C1 = 57.5;                  // orillas del camino
  const X0 = 203, X1 = 428;                    // del estacionamiento hasta pasar Mecatrónica
  const grava = C(104, 54, 44);

  // Camino de concreto con losas grandes
  box(world, X1 - X0, C1 - C0, 0.8, (X0 + X1) / 2, (C0 + C1) / 2, 0.4, C(184, 183, 176), { noShadow: true });
  const n = Math.round((X1 - X0) / 17), p = (X1 - X0) / n;
  for (let i = 0; i < n; i++)
    box(world, p - 0.25, C1 - C0, 1, X0 + p * (i + 0.5), (C0 + C1) / 2, 0.5,
        [C(138, 136, 128), C(146, 144, 135), C(132, 131, 124)][i % 3], { noShadow: true });
  // unión con el andador que viene de la banqueta
  box(world, 20, 65 - C1, 0.96, 250, (C1 + 65) / 2, 0.48, C(160, 159, 152), { noShadow: true });

  // Jardineras de grava roja a los lados, con piedritas
  function jardinera(x0, x1, y0, y1) {
    box(world, x1 - x0, y1 - y0, 0.5, (x0 + x1) / 2, (y0 + y1) / 2, 0.25, grava, { noShadow: true });
    const tonosG = [C(132, 66, 52), C(80, 40, 34), C(150, 92, 76)];
    for (let i = 0; i < (x1 - x0) * 1.6; i++)
      box(world, 0.5, 0.5, 0.2, x0 + 0.4 + Math.random() * (x1 - x0 - 0.8),
          y0 + 0.4 + Math.random() * (y1 - y0 - 0.8), 0.55, tonosG[i % 3], { noShadow: true });
  }
  jardinera(322, X1, 40, C0);                  // lado de Mecatrónica
  jardinera(298, 355.5, C1, 64.5);             // lado de Sistemas y Contabilidad
  jardinera(385, 413, C1, 64.5);

  // ---------- Plantas ----------
  function palma(x, y, alto) {
    box(world, 1.3, 1.3, alto, x, y, alto / 2, C(104, 82, 58));
    for (let i = 0; i < 9; i++) {
      const g = new THREE.Group();
      g.position.set(x, y, alto);
      g.rotation.z = i * Math.PI * 2 / 9;
      const hoja = box(g, 4.6, 1.1, 0.2, 2.1, 0, 0.5, C(70, 128, 60));
      hoja.rotation.y = i % 2 ? 0.35 : -0.25;
      world.add(g);
    }
  }
  function agave(x, y, s, color) {
    for (let i = 0; i < 10; i++) {
      const geo = new THREE.ConeGeometry(0.55 * s, 5 * s, 4);
      geo.translate(0, 2.5 * s, 0);
      geo.rotateX(Math.PI / 2);                    // punta hacia arriba
      const m = new THREE.Mesh(geo, mat(color || C(104, 140, 122)));
      m.position.set(x, y, 0.6);
      m.rotation.set(0, 0, i * Math.PI * 2 / 10);
      m.rotateX(i % 2 ? 0.95 : 0.45);
      m.castShadow = true;
      world.add(m);
    }
  }
  // Matas de hojas delgadas (zacatón)
  function mata(x, y, s) {
    for (let i = 0; i < 46; i++) {
      const geo = new THREE.ConeGeometry(0.16 * s, 4 * s, 3);
      geo.translate(0, 2 * s, 0);
      geo.rotateX(Math.PI / 2);
      const m = new THREE.Mesh(geo, mat([C(78, 112, 62), C(108, 138, 78), C(64, 96, 54)][i % 3]));
      m.position.set(x, y, 0.8);
      m.rotation.z = i * 2.4;
      m.rotateX(0.15 + (i % 5) * 0.27);
      world.add(m);
    }
  }
  // Arbusto redondo podado
  function arbolRedondo(x, y) {
    box(world, 0.9, 0.9, 5, x, y, 2.5, C(104, 82, 58));
    const copa = new THREE.Mesh(new THREE.IcosahedronGeometry(3.3, 1), mat(C(92, 142, 74)));
    copa.position.set(x, y, 7.2);
    copa.scale.z = 1.15;
    copa.castShadow = true;
    world.add(copa);
  }
  // Pino verde amarillo
  function pinoClaro(x, y, s) {
    box(world, 0.8, 0.8, 3 * s, x, y, 1.5 * s, tierra);
    const g = new THREE.Group();
    g.position.set(x, y, 0);
    world.add(g);
    [[2, 3.6, 6], [5.2, 2.8, 5.5], [8.4, 1.8, 5]].forEach(c =>
      cono(g, c[0] * s, c[1] * s, c[2] * s, C(128, 158, 52)));
  }

  // Lado de los edificios: palmas y seto frente a Electro
  [220, 244, 268, 292, 312].forEach(x => palma(x, 43.8, 8));
  [[232, 14], [256, 14], [280, 14], [303, 10]].forEach(h =>
    box(world, h[1], 1.8, 1.5, h[0], 46, 0.75, verde));
  // Frente a Mecatrónica: arbusto redondo, agaves rayados y arbusto grande
  [348, 398].forEach(x => arbolRedondo(x, 43.9));
  [355, 405].forEach(x => {
    agave(x, 43.8, 0.9, C(70, 122, 72));
    agave(x + 0.3, 43.8, 0.65, C(204, 192, 88));
  });
  [372, 424].forEach(x => pinoClaro(x, 43.8, 0.9));
  // Lado de Sistemas y Contabilidad
  [[308, 61], [314, 60.5], [334, 61], [341, 60.5], [394, 61]].forEach((q, i) => mata(q[0], q[1], i % 2 ? 0.7 : 0.95));
  [230, 278].forEach(x => pinoClaro(x, 63, 0.95));

  // Faroles altos
  [220, 288, 366, 420].forEach(x => {
    box(world, 1, 1, 2, x, C1 + 1.2, 1, azul);
    box(world, 0.45, 0.45, 17, x, C1 + 1.2, 9.5, blanco);
    const foco = new THREE.Mesh(new THREE.SphereGeometry(0.9, 8, 6), bombillaMat);
    foco.position.set(x, C1 + 1.2, 18.6);
    world.add(foco);
    box(world, 2.2, 2.2, 0.5, x, C1 + 1.2, 19.6, C(40, 42, 46));
    const luz = new THREE.Sprite(brilloMat);
    luz.position.copy(foco.position);
    luz.scale.set(13, 13, 1);
    world.add(luz);
  });

  // Techito curvo junto al camino
  (function () {
    const x = 268, arcoA = [], arcoB = [];
    for (let i = 0; i <= 10; i++) {
      const t = i / 10, y = 51 + 10 * t, z = 10.5 + 1.8 * Math.sin(Math.PI * t);
      arcoA.push([x - 3, y, z]);
      arcoB.push([x + 3, y, z]);
    }
    addStrip(world, arcoA, arcoB, C(150, 158, 166), false);
    [-2.2, 2.2].forEach(d => box(world, 0.4, 0.4, 11.2, x + d, 59, 5.6, blanco));
    box(world, 1.6, 1.4, 4.5, x, 59.3, 2.25, C(120, 126, 132));
  })();

  // Registros con marco azul en el pasto
  [[284, 70], [226, 66]].forEach(q => {
    box(world, 5, 4, 0.5, q[0], q[1], 0.25, azul);
    box(world, 3.6, 2.6, 0.15, q[0], q[1], 0.55, C(170, 170, 160));
  });

  // Botes de basura con marco blanco, junto al estacionamiento
  [208, 214].forEach(x => {
    [-2.2, 2.2].forEach(d => box(world, 0.3, 0.3, 7, x + d, 60, 3.5, blanco));
    box(world, 4.7, 0.3, 0.3, x, 60, 7, blanco);
    [-1, 1].forEach(d => box(world, 1.7, 1.5, 3.2, x + d, 60, 2.3, azul, { edge: 0x10264f }));
  });

  // ---------- Árbol de Navidad ----------
  (function arbolNavidad(x, y) {
    const g = new THREE.Group();
    g.position.set(x, y, 0);
    world.add(g);
    const oscuro = C(46, 74, 78), bolas = [C(220, 50, 60), C(60, 120, 230), C(240, 240, 245)];
    box(g, 1.5, 1.5, 3, 0, 0, 1.5, tierra);
    [[2, 6.5, 6], [6, 5, 5.5], [9.5, 3.8, 5], [12.8, 2.6, 4.5]].forEach((p, n) => {
      cono(g, p[0], p[1], p[2], oscuro);
      for (let i = 0; i < 7; i++) {
        const a = i * Math.PI * 2 / 7 + n;
        const b = new THREE.Mesh(new THREE.SphereGeometry(0.45, 6, 5), mat(bolas[(i + n) % 3]));
        b.position.set(Math.cos(a) * p[1] * 0.85, Math.sin(a) * p[1] * 0.85, p[0] + p[2] * 0.18);
        g.add(b);
      }
    });
    const estrella = new THREE.Mesh(new THREE.OctahedronGeometry(1.2), mat(C(235, 235, 220)));
    estrella.position.z = 18.4;
    g.add(estrella);
  })(229, 77);                     // posición del árbol

  // ---------- Kioscos blancos con techo de dos niveles ----------
  function techo(x, y, z, abajo, arriba, alto) {
    const geo = new THREE.CylinderGeometry(arriba * Math.SQRT1_2, abajo * Math.SQRT1_2, alto, 4);
    geo.rotateY(Math.PI / 4);
    geo.rotateX(Math.PI / 2);
    const m = new THREE.Mesh(geo, mat(beige));
    m.position.set(x, y, z + alto / 2);
    m.castShadow = true;
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo),
          new THREE.LineBasicMaterial({ color: 0xf4f4ee })));
    world.add(m);
  }
  function celosia(x, y, alto) {                 // poste con enrejado
    [-1, 1].forEach(a => [-1, 1].forEach(b =>
      box(world, 0.3, 0.3, alto, x + a, y + b, alto / 2 + 0.5, blanco)));
    const s = [];
    for (let z = 0.5; z < alto; z += 2) {
      const z1 = Math.min(z + 2, alto + 0.5);
      [-1, 1].forEach(a => {
        s.push(x - 1, y + a, z, x + 1, y + a, z1,  x + 1, y + a, z, x - 1, y + a, z1);
        s.push(x + a, y - 1, z, x + a, y + 1, z1,  x + a, y + 1, z, x + a, y - 1, z1);
      });
    }
    lines(world, s, 0xf4f4ee, 1);
  }
  function silla(x, y) {
    box(world, 1.6, 1.6, 0.25, x, y, 2.2, blanco);
    box(world, 1.6, 0.25, 2, x, y - 0.7, 3.2, blanco);
    box(world, 1.2, 1.2, 1.6, x, y, 1.3, blanco);
  }
  // Se arma a tamaño 16 y se reduce con ESCALA
  const ESCALA = 0.72;                       // más chico: ahora los 5 kioscos se ven separados
  function kiosco(cx, cy, conSillas) {
    const antes = world.children.length;
    const x = 0, y = 0, lado = 16;
    box(world, lado + 2, lado + 2, 0.5, x, y, 0.25, concreto, { noShadow: true });
    const m = lado / 2 - 1.2;
    [-m, m].forEach(a => [-m, m].forEach(b => celosia(x + a, y + b, 9)));
    box(world, lado, lado, 0.5, x, y, 9.7, blanco);
    techo(x, y, 9.9, lado + 2.4, lado * 0.62, 2.2);
    box(world, lado * 0.56, lado * 0.56, 0.6, x, y, 12.4, blanco);
    techo(x, y, 12.7, lado * 0.72, 0.6, 2);
    if (conSillas) {
      box(world, 2.6, 2.6, 0.3, x, y, 3, blanco);
      box(world, 0.5, 0.5, 2.5, x, y, 1.7, blanco);
      silla(x - 3, y); silla(x + 3, y);
    }
    // junta las piezas en un grupo, lo reduce y lo coloca
    const g = new THREE.Group();
    world.children.slice(antes).forEach(o => g.add(o));
    g.scale.set(ESCALA, ESCALA, 0.78);
    g.position.set(cx, cy, 0);
    world.add(g);
    return g;
  }
  // Cinco kioscos en forma de cruz
  const CRUZ_X = 291, CRUZ_Y = 105, SEP_X = 16, SEP_Y = 17;
  kiosco(CRUZ_X, CRUZ_Y, false);                    // centro
  kiosco(CRUZ_X - SEP_X, CRUZ_Y, true);             // izquierda
  kiosco(CRUZ_X + SEP_X, CRUZ_Y, true);             // derecha
  kiosco(CRUZ_X, CRUZ_Y - SEP_Y, true);             // atrás
  kiosco(CRUZ_X, CRUZ_Y + SEP_Y, true);             // al frente

  // Caseta blanca con base azul en el kiosco del centro
  box(world, 4.6, 4, 6.4, CRUZ_X, CRUZ_Y, 3.6, blanco, { edge: 0x555a66, edgeOpacity: .5 });
  box(world, 4.8, 4.2, 1.1, CRUZ_X, CRUZ_Y, 0.95, azul);
  box(world, 1.4, 0.3, 4.4, CRUZ_X + 1, CRUZ_Y + 2.1, 2.7, C(150, 92, 66));

  // Panel solar sobre el kiosco derecho
  const panel = box(world, 4, 2.4, 0.25, CRUZ_X + SEP_X, CRUZ_Y + 2.6, 10, C(28, 38, 66), { edge: 0xc8ccd4 });
  panel.rotation.x = -0.45;

  // Agaves, arbolitos jóvenes y marco amarillo
  agave(277, 87, 0.9);
  agave(306, 124, 0.9);
  [[214, 92], [214, 118], [216, 134], [230, 92], [231, 116], [232, 132], [222, 86], [221, 126]].forEach(p => {
    box(world, 0.35, 0.35, 4, p[0], p[1], 2, blanco);
    box(world, 0.25, 0.25, 3, p[0], p[1], 5, tierra);
    box(world, 1.6, 1.6, 1.4, p[0], p[1], 6.4, verde);
  });
  [136, 144].forEach(y => box(world, 0.5, 0.5, 10, 209, y, 5, amarillo));
  [3, 6, 9.8].forEach(z => box(world, 0.35, 8, 0.35, 209, 140, z, amarillo));

  // ---------- Pasamanos amarillo (derecho, giro 0) ----------
  (function pasamanos(x, y, giro) {
    const g = new THREE.Group();
    g.position.set(x, y, 0);
    g.rotation.z = rad(giro);
    world.add(g);
    const largo = 15, ancho = 3.4, alto = 8.5, amar = C(232, 176, 24);
    [-1, 1].forEach(e => {
      const px = e * largo / 2;
      [-1, 1].forEach(l => {
        box(g, 0.4, 0.4, alto, px, l * ancho / 2, alto / 2, amar);         // postes
        box(g, 1.3, 1.3, 0.2, px, l * ancho / 2, 0.1, C(176, 160, 124));   // tierra
      });
      [1.5, 2.8, 4.1].forEach(z => box(g, 0.3, ancho, 0.3, px, 0, z, amar)); // escalones
      box(g, 0.35, ancho, 0.35, px, 0, alto, amar);
    });
    [-1, 1].forEach(l => box(g, largo, 0.35, 0.35, 0, l * ancho / 2, alto, amar)); // barras
  })(286, 141.5, 0);                        // posición y giro

  // ---------- Columpios para 2 personas (derechos, giro 0) ----------
  function columpios(x, y, giro) {
    const g = new THREE.Group();
    g.position.set(x, y, 0);
    g.rotation.z = rad(giro);
    world.add(g);
    const largo = 10, alto = 7.8, abre = 2.3, metalC = C(205, 209, 212);
    [-1, 1].forEach(e => {
      const px = e * largo / 2;
      [-1, 1].forEach(l => {                     // patas verticales
        box(g, 0.45, 0.45, alto, px, l * abre / 2, alto / 2, metalC, { edge: 0x6a7076 });
      });
      box(g, 0.3, abre * 1.2, 0.3, px, 0, alto * 0.4, metalC);
      box(g, 2.2, 4, 0.1, px * 0.45, 0, 0.06, C(122, 96, 70), { noShadow: true });  // tierra
    });
    box(g, largo + 0.8, 0.5, 0.5, 0, 0, alto, metalC, { edge: 0x6a7076 });
    [-2.3, 2.3].forEach(px => {                  // dos asientos
      box(g, 2.2, 1.3, 0.3, px, 0, 2.1, C(240, 241, 236), { edge: 0x555a66 });
      lines(g, [px - 0.9, 0, alto, px - 0.9, 0, 2.2,  px + 0.9, 0, alto, px + 0.9, 0, 2.2], 0x50555c, 1);
    });
  }
  columpios(270, 133, 90);                        // el original
  columpios(223, 96, 0);                         // frente al árbol de Navidad, fuera del andador

  // ---------- Paneles solares sobre el pasto ----------
  function panelSolar(x, y) {
    const w = 5.2, d = 3.2, tilt = -0.5;         // inclinado hacia la calle (+y)
    const metalP = C(170, 176, 182);
    box(world, 0.35, 0.35, 3.4, x - w * 0.32, y - 1.4, 1.7, metalP);   // postes traseros (altos)
    box(world, 0.35, 0.35, 3.4, x + w * 0.32, y - 1.4, 1.7, metalP);
    box(world, 0.35, 0.35, 1.8, x - w * 0.32, y + 1.4, 0.9, metalP);   // postes delanteros (bajos)
    box(world, 0.35, 0.35, 1.8, x + w * 0.32, y + 1.4, 0.9, metalP);
    const p = box(world, w, d, 0.2, x, y, 2.6, C(26, 40, 82), { edge: 0xc8ccd4, edgeOpacity: .9 });
    p.rotation.x = tilt;
    // celdas: 3 divisiones a lo ancho y 1 a lo largo
    let s = [];
    for (let i = 1; i < 4; i++) s = s.concat(lineSeg(-w / 2 + w * i / 4, -d / 2, -w / 2 + w * i / 4, d / 2, 0.11));
    s = s.concat(lineSeg(-w / 2, 0, w / 2, 0, 0.11));
    lines(p, s, 0x9fb0d8, 0.8);
  }
  [115, 120].forEach(y =>                   // filas de paneles (cada número es una fila en y)
    [214, 220.5, 227, 233.5].forEach(x => panelSolar(x, y)));
})();

// =====================================================================
//  CAMINO EN "L" (una sola fila de losas, como la banqueta sur)
//  Sale de la banqueta del otro lado del bulevar, baja recto y luego
//  gira: un tramo largo horizontal que pasa frente al bosquecito
//  y del lado de Arqui.
//  X_V   = x del tramo vertical     · Y_H = y del tramo horizontal
//  X_IZQ / X_DER = dónde empieza y termina el tramo horizontal
//  ANCHO = ancho del camino         · LOSA = largo de cada plaquita
// =====================================================================
(function caminoL() {
  const tonos = [C(168, 168, 162), C(180, 179, 172), C(157, 158, 154)];
  const junta = C(112, 113, 108);
  const ANCHO = 25;        // ancho del tramo vertical
  const ANCHO_H = 35;      // ancho del tramo largo horizontal para cambiar
  const LOSA = 14;
  const X_V = 325.6, Y_H = 403;
  const X_IZQ = -236, X_DER = 470;
  const Y_INI = 250.1;                    // orilla sur de la banqueta del bulevar

  // Un tramo recto de losas (una sola fila)
  function tramo(x0, x1, y0, y1) {
    const horiz = (x1 - x0) >= (y1 - y0);
    const L = horiz ? x1 - x0 : y1 - y0;
    const n = Math.max(1, Math.round(L / LOSA)), p = L / n;
    box(world, x1 - x0, y1 - y0, 0.8, (x0 + x1) / 2, (y0 + y1) / 2, 0.4, junta, { noShadow: true });
    for (let i = 0; i < n; i++) {
      const color = tonos[i % tonos.length];
      if (horiz) box(world, p - 0.3, y1 - y0, 1, x0 + p * (i + 0.5), (y0 + y1) / 2, 0.5, color, { noShadow: true });
      else       box(world, x1 - x0, p - 0.3, 1, (x0 + x1) / 2, y0 + p * (i + 0.5), 0.5, color, { noShadow: true });
    }
  }

  tramo(X_V - ANCHO / 2, X_V + ANCHO / 2, Y_INI, Y_H - ANCHO_H / 2);   // baja desde la banqueta
  tramo(X_IZQ, X_DER, Y_H - ANCHO_H / 2, Y_H + ANCHO_H / 2);           // tramo largo horizontal
})();

class edificioE {
  constructor(o) {
    Object.assign(this, { x: 3, y: 266, ancho: 50, largo: 108, alto: 34,
                          banqueta: 250, andadorSur: 13, nombre: 'Edificio E', letra: 'E', simple: false }, o || {});
    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    world.add(this.g);

    // muro blanco hueso (el 'emissive' evita que se vea gris en la sombra)
    this.blanco   = new THREE.MeshLambertMaterial({ color: C(212, 210, 200),
                      emissive: C(44, 43, 40), side: THREE.DoubleSide });
    this.gris     = C(112, 114, 120);
    this.azul     = C(28, 62, 150);
    this.concreto = C(168, 166, 158);
    this.amarillo = C(234, 182, 36);
    this.metal    = C(196, 200, 204);
    this.R = 3.6;                       // qué tan metidas van las ventanas
    this.PISO = 2.4;                    // altura del piso de las entradas
    this.crearMateriales();

    // medidas de la parte central de las fachadas largas
    const util = this.largo - 6;
    const bIzq = this.simple ? 5 : 3, bDer = this.simple ? 5 : 6;   // simple: ventanal alto justo en medio del edificio
    const cw = this.simple ? 36 : 18;                // ancho de la parte central (el B la tiene más ancha)
    this.moduloBahia = (util - cw) / (bIzq + bDer);  // 9 ventanales por fachada (10 en el B)
    this.c0 = 3 + this.moduloBahia * bIzq;              // 3 del lado de la carretera
    this.c1 = this.c0 + cw;                          // y 6 hacia atrás
    this.vc = (this.c0 + this.c1) / 2;

    this.cuerpo();
    this.fachadaLarga(true);            // oeste: entrada principal
    this.fachadaLarga(false);           // este
    this.extremo(true);                 // lado carretera (con rampa)
    this.extremo(false);                // lado de atrás (con arco de ciprés)
    this.rampa();
    if (!this.simple) this.entradaPrincipal();   // simple: sin escalones al frente
    this.jardinFrente();
    if (!this.simple) this.andadorYArco();       // simple: sin andador ni arco de ciprés
    this.letreroE();
    this.azotea();
    //this.antena(); //eliminar esto no
    if (!this.simple) this.pozoConMalla();       // simple: sin pozo ni malla

    etiqueta(this.nombre, this.x + this.ancho / 2, this.y + this.largo / 2,
             this.alto + 20, '#2456b8');
  }

  // ---------- utilidades ----------
  caja(u0, u1, v0, v1, z0, z1, color, opt) {
    return box(this.g, u1 - u0, v1 - v0, z1 - z0,
               (u0 + u1) / 2, (v0 + v1) / 2, (z0 + z1) / 2, color, opt);
  }

  malla(pos, material, uv) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    if (uv) geo.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, material);
    m.castShadow = true;
    m.receiveShadow = true;
    this.g.add(m);
    return m;
  }

  // Pieza con perfil inclinado. eje 'v': perfil [u, z] estirado a lo largo de v
  //                            eje 'u': perfil [v, z] estirado a lo largo de u
  perfil(pts, a, b, eje, color) {
    const P = (p, t) => eje === 'v' ? [p[0], t, p[1]] : [t, p[0], p[1]];
    const pos = [];
    for (let i = 0; i < pts.length; i++) {
      const p = pts[i], q = pts[(i + 1) % pts.length];
      pos.push(...P(p, a), ...P(q, a), ...P(q, b), ...P(p, a), ...P(q, b), ...P(p, b));
    }
    for (let i = 1; i < pts.length - 1; i++) {
      [a, b].forEach(t => pos.push(...P(pts[0], t), ...P(pts[i], t), ...P(pts[i + 1], t)));
    }
    return this.malla(pos, color.isMaterial ? color
      : new THREE.MeshLambertMaterial({ color: color, side: THREE.DoubleSide }));
  }

  // Rectángulo vertical con textura: de p0 a p1 (en planta), entre z0 y z1
  cuadro(p0, p1, z0, z1, material) {
    const a = [p0[0], p0[1], z0], b = [p1[0], p1[1], z0];
    const c = [p1[0], p1[1], z1], d = [p0[0], p0[1], z1];
    return this.malla([...a, ...b, ...c, ...a, ...c, ...d], material,
                      [0, 0, 1, 0, 1, 1, 0, 0, 1, 1, 0, 1]);
  }

  barra(p0, p1, grosor, color) {
    const a = new THREE.Vector3(...p0), b = new THREE.Vector3(...p1);
    const dir = b.clone().sub(a);
    const m = new THREE.Mesh(new THREE.BoxGeometry(dir.length(), grosor, grosor), mat(color));
    m.position.copy(a).add(b).multiplyScalar(0.5);
    m.quaternion.setFromUnitVectors(new THREE.Vector3(1, 0, 0), dir.normalize());
    m.castShadow = true;
    this.g.add(m);
  }

  crearMateriales() {
    // ventanas oscuras con marcos negros; de noche se encienden
    const textura = (cols, filas, fondo, marco) => {
      const cv = document.createElement('canvas');
      cv.width = 192; cv.height = 160;
      const c = cv.getContext('2d');
      c.fillStyle = marco; c.fillRect(0, 0, 192, 160);
      const w = (192 - 6) / cols, h = (160 - 6) / filas;
      for (let i = 0; i < cols; i++) for (let j = 0; j < filas; j++) {
        c.fillStyle = fondo[(i + j) % fondo.length];
        c.fillRect(6 + i * w, 6 + j * h, w - 6, h - 6);
      }
      const t = new THREE.CanvasTexture(cv);
      t.anisotropy = 4;
      return t;
    };
    const vidrio = (cols, filas) => new THREE.MeshPhongMaterial({
      map: textura(cols, filas, ['#2b3844', '#34434f', '#25313c'], '#101216'),
      emissiveMap: textura(cols, filas, ['#ffe9a8', '#8c805c', '#d9c58a'], '#000000'),
      emissive: 0xffffff, emissiveIntensity: 0,
      specular: 0x99aabb, shininess: 70, side: THREE.DoubleSide
    });
    this.matVentana = vidrio(3, 2);
    this.matVentanal = vidrio(7, 4);                 // ventanal central del B: 4 divisiones
    this.matPuerta = vidrio(4, 1);
  }

  encender(m) {                         // sigue la luz de las demás ventanas
    m.onBeforeRender = () => { m.material.emissiveIntensity = winMat.emissiveIntensity * 0.8; };
  }

  // ---------- volumen principal ----------
  cuerpo() {
    const W = this.ancho, L = this.largo, H = this.alto, R = this.R;
    this.caja(R, W - R, 0, L, 0, H, this.blanco);
  }

  fachadaLarga(oeste) {
    const W = this.ancho, L = this.largo, H = this.alto, R = this.R;
    const U = d => oeste ? d : W - d;            // d = profundidad desde la orilla
    const caja = (d0, d1, v0, v1, z0, z1, color, opt) =>
      this.caja(Math.min(U(d0), U(d1)), Math.max(U(d0), U(d1)), v0, v1, z0, z1, color, opt);
    const borde = { edge: 0x77776e, edgeOpacity: .45 };

    // esquinas macizas y pretil superior
    caja(0, R, 0, 3, 0, H, this.blanco, borde);
    caja(0, R, L - 3, L, 0, H, this.blanco, borde);
    caja(0, R, 3, L - 3, 28, H, this.blanco, borde);
    [[0, 3], [L - 3, L]].forEach(([a, b]) => caja(-0.15, 0, a, b, 1.6, 2.9, this.azul));

    // columnas blancas de la parte central
    caja(0, R, this.c0, this.c0 + 3, 0, 28, this.blanco, borde);
    caja(0, R, this.c1 - 3, this.c1, 0, 28, this.blanco, borde);

    const grupos = [[3, this.c0, this.simple ? 5 : 3], [this.c1, L - 3, this.simple ? 5 : 6]];
    grupos.forEach(([a, b, n]) => {
      const p = (b - a) / n;
      caja(1.4, R, a, b, 0, 5, this.blanco);                        // zoclo
      caja(1.25, 1.4, a, b, 1.6, 2.9, this.azul);                   // franja azul
      // repisa inclinada entre los dos pisos
      this.perfil([[U(R), 14], [U(0.25), 14], [U(0.25), 17.6], [U(R), 21.4]],
                  a, b, 'v', this.blanco);
      for (let i = 0; i < n; i++) {
        const v0 = a + p * i, v1 = v0 + p, u = U(R - 0.08);
        this.encender(this.cuadro([u, v0], [u, v1], 5, 14, this.matVentana));
        this.encender(this.cuadro([u, v0], [u, v1], 21.4, 28, this.matVentana));
      }
      // columnas grises inclinadas entre ventanales
      for (let i = 1; i < n + (a < this.c0 ? 0 : 0); i++) {
        const v = a + p * i;
        caja(0.9, R, v - 1.1, v + 1.1, 0, 14, this.gris, borde);
        this.perfil([[U(R), 28], [U(0.35), 28], [U(0.35), 21], [U(R), 17.8]],
                    v - 1.1, v + 1.1, 'v', this.gris);
      }
    });

    // parte central: ventanal alto arriba, losa y acceso abajo
    const u = U(R - 0.1), v0 = this.c0 + 3, v1 = this.c1 - 3;
    if (this.simple) {                           // ventanal continuo que cubre los dos pisos
      this.encender(this.cuadro([u, v0], [u, v1], 0.3, 28, this.matVentanal));
      return;
    }
    this.encender(this.cuadro([u, v0], [u, v1], 17, 28, this.matVentana));
    caja(1, R, v0, v1, 14, 17, this.blanco, borde);
    this.encender(this.cuadro([u, v0], [u, v1], this.PISO, 14,
                              oeste ? this.matPuerta : this.matVentana));
  }

  extremo(norte) {
    const W = this.ancho, L = this.largo, H = this.alto;
    const base = norte ? 0 : L, s = norte ? -1 : 1;     // s = hacia afuera
    const V = d => base + s * d;
    const caja = (u0, u1, d0, d1, z0, z1, color, opt) =>
      this.caja(u0, u1, Math.min(V(d0), V(d1)), Math.max(V(d0), V(d1)), z0, z1, color, opt);
    const c = W / 2, m = 7, ancho = 3.2;
    const borde = { edge: 0x66665e, edgeOpacity: .5 };

    // muro liso con ranuras horizontales y franja azul
    const ranuras = [];
    [9.5, 17.5, 25.5].forEach(z => {
      ranuras.push(0, V(0.06), z, c - m - ancho, V(0.06), z,
                   c + m + ancho, V(0.06), z, W, V(0.06), z);
    });
    lines(this.g, ranuras, 0x8d8c84, 0.9);
    [[0, c - m - ancho], [c + m + ancho, W]].forEach(([a, b]) =>
      caja(a, b, 0, 0.18, 1.6, 2.9, this.azul));

    // dos columnas grises que sobresalen, con remate inclinado
    [c - m - ancho, c + m].forEach(u0 =>
      this.perfil([[V(0), 0], [V(3), 0], [V(3), H - 0.6], [V(0), H + 2.2]],
                  u0, u0 + ancho, 'u', this.gris));

    // entre las columnas: puerta, losa inclinada, ventana y remate
    const piso = norte && !this.simple ? this.PISO : 0.4;
    const puerta = this.cuadro([c - m, V(0.1)], [c + m, V(0.1)], piso, 14, this.matPuerta);
    this.encender(puerta);
    if (this.simple) {                                  // puerta doble con marco, travesaño y jaladeras (ambos extremos)
      const mk = C(214, 216, 214), top = 14;
      caja(c - m, c + m, 0.1, 0.7, top - 0.8, top, mk);                       // dintel
      caja(c - m, c - m + 0.7, 0.1, 0.7, piso, top, mk);                      // jambas
      caja(c + m - 0.7, c + m, 0.1, 0.7, piso, top, mk);
      caja(c - 0.3, c + 0.3, 0.1, 0.85, piso, top, mk);                       // unión central de las dos hojas
      caja(c - m, c + m, 0.1, 0.7, piso, piso + 1.6, mk);                     // zoclo
      caja(c - m, c + m, 0.1, 0.7, 7.4, 7.9, mk);                             // travesaño
      [-1, 1].forEach(sd => caja(c + sd * 1.1 - 0.15, c + sd * 1.1 + 0.15, 0.8, 1.2, 5.2, 8.2, this.metal));
    }
    this.perfil([[V(0), 14], [V(2.4), 14], [V(2.4), 17.8], [V(0), 20.6]],
                c - m, c + m, 'u', this.blanco);
    this.encender(this.cuadro([c - m, V(0.1)], [c + m, V(0.1)], 20.6, 28.6, this.matVentana));
    caja(c - m, c + m, 0, 2, 28.6, H - 0.5, this.blanco, borde);

    if (!norte && !this.simple) {                      // tubería junto a la esquina
      [6, 7.2].forEach(u => caja(u, u + 0.45, 0, 0.5, 1, 28, this.metal));
    }
  }

  // ---------- camino de concreto desde el ventanal central hasta el pasillo de adoquín ----------
  caminoFrente() {
    // arranca en todo el ancho entre las dos columnas blancas y se abre un poco hacia el pasillo de adoquín
    const uW = -182 - this.x, f = 0;                    // f = cuánto se abre en cada lado
    const a0 = this.c0, a1 = this.c1, b0 = a0 - f, b1 = a1 + f;
    const poli = (pts, z, color, sombra) => {
      const m = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(pts.map(p => new THREE.Vector2(p[0], p[1])))), mat(color));
      m.position.z = z; m.receiveShadow = true; this.g.add(m); return m;
    };
    poli([[this.R + 0.3, a0], [this.R + 0.3, a1], [uW, b1], [uW, b0]], 0.3, this.concreto);
    // filos amarillos a los lados (siguen la orilla inclinada)
    [[a0, b0, -1], [a1, b1, 1]].forEach(([p, q, sd]) =>
      poli([[this.R + 0.3, p], [this.R + 0.3, p + sd * 0.7], [uW, q + sd * 0.7], [uW, q]], 0.34, this.amarillo));
    const j = [];
    for (let u = uW; u <= 0; u += 9) {
      const t = (u - uW) / (this.R + 0.3 - uW);
      j.push(u, b0 + (a0 - b0) * t, 0.4, u, b1 + (a1 - b1) * t, 0.4);
    }
    j.push(uW, this.vc, 0.4, this.R + 0.3, this.vc, 0.4);
    lines(this.g, j, 0x77766f, 0.8);
    // muritos con tope inclinado a los lados de la entrada (altos junto al edificio, bajan hacia afuera)
    const u0 = this.R + 0.3, T = 2.6, ALTO = 5, LARGO = 24, claro = C(214, 214, 208);
    [[a0 - T, a0], [a1, a1 + T]].forEach(([v0, v1]) => {
      const cuna = (pts, va, vb, color) => {
        const sh = new THREE.Shape(pts.map(p => new THREE.Vector2(p[0], p[1])));
        const geo = new THREE.ExtrudeGeometry(sh, { depth: vb - va, bevelEnabled: false });
        geo.rotateX(Math.PI / 2);                 // (u, z, profundidad) -> (u, profundidad, z)
        const m = new THREE.Mesh(geo, mat(color));
        m.position.y = vb; m.castShadow = true; m.receiveShadow = true; this.g.add(m);
      };
      cuna([[u0, 0], [u0, ALTO], [u0 - LARGO, 0]], v0, v1, this.concreto);
      cuna([[u0, ALTO], [u0, ALTO + 0.4], [u0 - LARGO, 0.4], [u0 - LARGO, 0]], v0 - 0.2, v1 + 0.2, claro);
    });

  }

  // ---------- banqueta de loza: de camino L al caminito de concreto, al lado de la entrada ----------
  banquetaNorte() {
    const uc = -28, h = 5.5, v0 = this.banqueta - this.y - 1, v1 = this.c0 + 0.3;
    const u0 = uc - h, u1 = uc + h;
    this.caja(u0, u1, v0, v1, 0, 0.3, this.concreto, { noShadow: true });
    const j = [];
    for (let v = v0 + 1; v < v1; v += 9) j.push(u0, v, 0.36, u1, v, 0.36);
    j.push(uc, v0, 0.36, uc, v1, 0.36);
    lines(this.g, j, 0x77766f, 0.8);
    [u0 - 0.5, u1].forEach(u => this.caja(u, u + 0.5, v0, v1 - 0.3, 0, 0.4, this.amarillo, { noShadow: true }));
  }

  // ---------- patio inglés al frente (fachada oeste): hueco real con la pared y las ventanas de abajo ----------
  patioOeste() {
    const D = HOYO2.prof, v0 = HOYO2.y0 - this.y, v1 = HOYO2.y1 - this.y, u0 = HOYO2.x0 - this.x, u1 = this.R;   // la pared está remetida R
    const muro = C(192, 192, 186);
    this.caja(u0, u1, v0, v1, -D - 1, -D, C(120, 118, 112), { noShadow: true });          // piso del fondo
    this.caja(u0, u0 + 0.4, v0, v1, -D, 0, muro);                                         // muro exterior (lado del barandal)
    this.caja(u0, u1, v0, v0 + 0.4, -D, 0, muro);                                         // muro norte
    this.caja(u0, u1, v1 - 0.4, v1, -D, 0, muro);                                         // muro sur
    this.caja(u1 - 0.4, u1, 0, v1, -D, 0, this.blanco);                                  // pared del edificio hacia abajo
    this.caja(u1 - 0.45, u1, 0, v1, -3.2, -2.5, this.azul);                              // franja azul
    const n = 5, p = (v1 - 4) / n;
    for (let i = 0; i < n; i++) {                                                         // ventanas bajas oscuras entre columnas
      const a = 2 + p * i;
      this.encender(this.cuadro([u1 - 0.5, a + 1.2], [u1 - 0.5, a + p - 1.2], -D + 1.5, -4.4, this.matVentana));
    }
    for (let i = 0; i <= n; i++) {
      const v = 2 + p * i;
      this.caja(u1 - 1.6, u1, v - 1.1, v + 1.1, -D, 0, this.gris, { edge: 0x66665e, edgeOpacity: .4 });   // columnas grises
    }
  }

  // ---------- patio inglés: tramo norte del lado oeste (esquina, entre el barandal y la pared norte) ----------
  patioEsquina() {
    const D = HOYO2.prof, u0 = this.R, u1 = HOYO2.x1 - this.x + 26.8, v0 = HOYO2.y0 - this.y, muro = C(192, 192, 186);
    this.caja(u0, u1, v0, 0.4, -D - 1, -D, C(120, 118, 112), { noShadow: true });
    this.caja(u0, u1, v0, v0 + 0.4, -D, 0, muro);
    this.caja(u1 - 0.4, u1, v0, 0, -D, 0, muro);
    this.caja(u0, u1, 0, 0.4, -D, 0, this.blanco);
    this.caja(u0, u1, -0.45, 0, -3.2, -2.5, this.azul);
    const n = 3, p = (u1 - u0 - 4) / n;
    for (let i = 0; i < n; i++) {
      const a = u0 + 2 + p * i;
      this.encender(this.cuadro([a + 1.2, -0.5], [a + p - 1.2, -0.5], -D + 1.5, -4.4, this.matVentana));
    }
    for (let i = 0; i <= n; i++) { const u = u0 + 2 + p * i; this.caja(u - 1.1, u + 1.1, -1.6, 0, -D, 0, this.gris, { edge: 0x66665e, edgeOpacity: .4 }); }
  }

  // ---------- patio inglés del lado norte-este (dentro del barandal junto al almacén) ----------
  patioNorte() {
    const D = HOYO3.prof, u0 = HOYO3.x0 - this.x, u1 = HOYO3.x1 - this.x, v0 = HOYO3.y0 - this.y, muro = C(192, 192, 186);
    this.caja(u0, u1, v0, 0.4, -D - 1, -D, C(120, 118, 112), { noShadow: true });
    this.caja(u0, u1, v0, v0 + 0.4, -D, 0, muro);
    this.caja(u0, u0 + 0.4, v0, 0, -D, 0, muro);
    this.caja(u1 - 0.4, u1, v0, 0, -D, 0, muro);
    this.caja(u0, u1, 0, 0.4, -D, 0, this.blanco);                       // pared del edificio hacia abajo
    this.caja(u0, u1, -0.45, 0, -3.2, -2.5, this.azul);                  // franja azul
    const n = 3, p = (u1 - u0 - 4) / n;
    for (let i = 0; i < n; i++) {
      const a = u0 + 2 + p * i;
      this.encender(this.cuadro([a + 1.2, -0.5], [a + p - 1.2, -0.5], -D + 1.5, -4.4, this.matVentana));
    }
    for (let i = 0; i <= n; i++) {
      const u = u0 + 2 + p * i;
      this.caja(u - 1.1, u + 1.1, -1.6, 0, -D, 0, this.gris, { edge: 0x66665e, edgeOpacity: .4 });
    }
  }

  // ---------- almacén: caminito desde camino L + bajada real (hoyo en el terreno) junto al muro este ----------
  almacen() {
    const W = this.ancho, orilla = this.banqueta - this.y, D = HOYO.prof;
    const U0 = HOYO.x0 - this.x, U1 = HOYO.x1 - this.x, V0 = HOYO.y0 - this.y, V1 = HOYO.y1 - this.y - 1;
    const conc = this.concreto, muro = C(192, 192, 186), blanco = C(240, 242, 242), gris = C(205, 206, 204);
    const suelo = v => 0.3 - (0.3 + D) * (v - V0) / (V1 - V0);      // altura del piso de la rampa
    // caminito pegado a camino L (mismo nivel) hasta el borde del hoyo
    this.perfil([[orilla - 1.5, 0], [orilla - 1.5, 0.97], [V0, 0.3], [V0, 0]], U0, U1, 'u', conc);
    [U0 - 0.5, U1].forEach(u => this.caja(u, u + 0.5, orilla, V0, 0, 0.4, this.amarillo));
    // piso inclinado que baja hasta el fondo
    this.perfil([[V0, 0.3], [V1, -D], [V1, -D - 1], [V0, -D - 1]], U0, U1, 'u', conc);
    // muros del hoyo: al lado del edificio, exterior, y del fondo
    this.perfil([[V0, 0.3], [V0, 0], [V1 + 1, 0], [V1 + 1, -D]], U0, U0 + 0.4, 'u', gris);
    this.perfil([[V0, 0.3], [V0, 0], [V1 + 1, 0], [V1 + 1, -D]], U1 - 1, U1, 'u', muro);
    this.caja(U0, U1, V1, V1 + 1, -D, 0, muro);
    // barandal blanco horizontal sobre el muro exterior y sobre el muro del fondo
    [1.0, 2.1, 3.2].forEach(h => {
      this.caja(U1 - 0.6, U1 - 0.2, V0, V1 + 1, h - 0.12, h + 0.12, blanco, { noShadow: true });
      this.caja(U0, U1, V1 + 0.6, V1 + 0.9, h - 0.12, h + 0.12, blanco, { noShadow: true });
    });
    for (let v = V0 + 1; v <= V1 + 0.5; v += 4) this.caja(U1 - 0.6, U1 - 0.2, v - 0.2, v + 0.2, 0, 3.4, blanco, { noShadow: true });
    for (let u = U0 + 3; u <= U1 - 2; u += 4) this.caja(u - 0.2, u + 0.2, V1 + 0.5, V1 + 0.9, 0, 3.4, blanco, { noShadow: true });
    // murito bajo que continúa la orilla del hoyo hacia atrás, hasta el final del edificio
    this.caja(U1 - 1, U1, V1 + 1, this.largo + 16, 0, 1.4, muro, { edge: 0x77776e, edgeOpacity: .4 });
    this.caja(U1 - 1.2, U1 + 0.2, V1 + 1, this.largo + 16, 1.4, 1.7, C(214, 214, 208), { noShadow: true });   // cadena de remate
    // vuelta del murito hacia el edificio, por la parte trasera
    const VT = this.largo + 16, UT = W * 0.65;
    this.caja(UT, U1, VT - 1, VT, 0, 1.4, muro, { edge: 0x77776e, edgeOpacity: .4 });
    this.caja(UT, U1 + 0.2, VT - 1.2, VT + 0.2, 1.4, 1.7, C(214, 214, 208), { noShadow: true });
    // puerta del almacén al fondo, en el muro del edificio
    const vc = V1 - 7, z0 = suelo(vc);
    this.caja(U0 - 0.2, U0 + 0.5, vc - 5, vc + 5, z0, z0 + 8.6, gris);                  // marco
    this.caja(U0 + 0.4, U0 + 0.7, vc - 4.2, vc + 4.2, z0, z0 + 7.8, C(14, 16, 20));      // vano oscuro
    this.caja(U0 + 0.6, U0 + 1.0, vc - 0.15, vc + 0.15, z0, z0 + 7.8, gris);             // unión de las hojas
    this.caja(U0 - 0.2, U0 + 3.5, vc - 5.6, vc + 5.6, z0 + 8.6, z0 + 9.4, gris);         // visera
  }

  // ---------- entrada cubierta (techo arqueado) + barandal blanco junto al muro (edificio B) ----------
  entradaCubierta() {
    const c = this.ancho / 2, largo = 26, ancho = 17, Z = 14.5;
    const blanco = C(240, 242, 242), azul = this.azul;
    // único concreto: el piso bajo el techito
    // piso bajo el techito: llega hasta camino L (a su mismo nivel) y baja suave hacia la puerta
    const orilla = this.banqueta - this.y;
    this.perfil([[orilla - 1.5, 0], [orilla - 1.5, 0.97], [-1, 0.3], [0, 0.3], [0, 0]],
                c - ancho / 2 - 0.6, c + ancho / 2 + 0.6, 'u', this.concreto);
    // postes blancos con pie azul
    [-1, 1].forEach(sd => [2, 2 + largo / 3, 2 + 2 * largo / 3, largo].forEach(d => {
      const u = c + sd * ancho / 2;
      this.caja(u - 0.35, u + 0.35, -d - 0.35, -d + 0.35, 0.3, Z, blanco);
      this.caja(u - 0.36, u + 0.36, -d - 0.36, -d + 0.36, 0.3, 1.6, azul);
    }));
    // techo arqueado translúcido
    const geo = new THREE.CylinderGeometry(ancho / 2 + 0.6, ancho / 2 + 0.6, largo, 18, 1, true, -Math.PI / 2, Math.PI);
    const m = new THREE.Mesh(geo, new THREE.MeshPhongMaterial({ color: C(206, 184, 150), side: THREE.DoubleSide, shininess: 30 }));
    m.scale.set(1, 1, 0.36); m.position.set(c, -largo / 2 - 1, Z); m.castShadow = true; this.g.add(m);
    // viga de borde blanca
    [-1, 1].forEach(sd => this.caja(c + sd * (ancho / 2 + 0.6) - 0.25, c + sd * (ancho / 2 + 0.6) + 0.25, -largo - 1, -1, Z - 0.3, Z + 0.3, blanco, { noShadow: true }));

    // barandal blanco (3 barras) junto al muro, con vuelta en esquina, como en la foto
    const R = (u0, v0, u1, v1) => {
      const x0 = Math.min(u0, u1), x1 = Math.max(u0, u1), y0 = Math.min(v0, v1), y1 = Math.max(v0, v1);
      [1.2, 2.4, 3.6].forEach(z => this.caja(x0 - 0.2, x1 + 0.2, y0 - 0.2, y1 + 0.2, z - 0.15, z + 0.15, blanco, { noShadow: true }));
      const n = Math.max(1, Math.round(Math.hypot(x1 - x0, y1 - y0) / 4));
      for (let i = 0; i <= n; i++) {
        const u = x0 + (x1 - x0) * i / n, v = y0 + (y1 - y0) * i / n;
        this.caja(u - 0.25, u + 0.25, v - 0.25, v + 0.25, 0.3, 3.8, blanco, { noShadow: true });
      }
    };
    // barandal metálico blanco a lo largo del muro norte (a cada lado de la entrada cubierta), como en la foto
    const W = this.ancho, VR = -10, bl = C(238, 240, 240);
    const pasam = (ua, ub) => {
      const n = Math.max(1, Math.round((ub - ua) / 5));
      for (let i = 0; i <= n; i++) { const u = ua + (ub - ua) * i / n; this.caja(u - 0.2, u + 0.2, VR - 0.2, VR + 0.2, 0, 3.8, bl, { noShadow: true }); }
      [1.2, 2.4].forEach(z => this.caja(ua, ub, VR - 0.12, VR + 0.12, z - 0.1, z + 0.1, bl, { noShadow: true }));
      this.caja(ua, ub, VR - 0.3, VR + 0.3, 3.5, 4.1, bl, { noShadow: true });     // pasamanos superior más grueso
    };
    pasam(1.5, c - ancho / 2 - 1);
    // lado este: barandal pegado al muro, da la vuelta y regresa al barandal del techito
    const rail = (ua, va, ub, vb) => {
      const L = Math.hypot(ub - ua, vb - va), n = Math.max(1, Math.round(L / 5)), x0 = Math.min(ua, ub), x1 = Math.max(ua, ub), y0 = Math.min(va, vb), y1 = Math.max(va, vb);
      for (let i = 0; i <= n; i++) { const u = ua + (ub - ua) * i / n, v = va + (vb - va) * i / n; this.caja(u - 0.2, u + 0.2, v - 0.2, v + 0.2, 0, 3.8, bl, { noShadow: true }); }
      [1.2, 2.4].forEach(z => this.caja(x0 - 0.1, x1 + 0.1, y0 - 0.1, y1 + 0.1, z - 0.1, z + 0.1, bl, { noShadow: true }));
      this.caja(x0 - 0.3, x1 + 0.3, y0 - 0.3, y1 + 0.3, 3.5, 4.1, bl, { noShadow: true });
    };
    const arco = (cu, cv, r, a0, a1) => {                 // esquina curva: tramos inclinados + postes
      const N = 8, pts = [];
      for (let i = 0; i <= N; i++) { const t = a0 + (a1 - a0) * i / N; pts.push([cu + r * Math.cos(t), cv + r * Math.sin(t)]); }
      for (let i = 0; i < N; i++) {
        const [pa, pb] = [pts[i], pts[i + 1]], L = Math.hypot(pb[0] - pa[0], pb[1] - pa[1]) + 0.2, ang = Math.atan2(pb[1] - pa[1], pb[0] - pa[0]);
        const mx = (pa[0] + pb[0]) / 2, my = (pa[1] + pb[1]) / 2;
        [1.2, 2.4].forEach(z => box(this.g, L, 0.24, 0.2, mx, my, z, bl, { rot: ang, noShadow: true }));
        box(this.g, L, 0.6, 0.6, mx, my, 3.8, bl, { rot: ang, noShadow: true });
        if (i % 2 === 0) box(this.g, 0.4, 0.4, 3.8, pa[0], pa[1], 1.9, bl, { noShadow: true });
      }
    };
    // setos recortados al frente de los barandales (norte), a cada lado de la entrada
    const seto = (ua, ub, v) => {
      const verde = C(46, 94, 40), claro = C(62, 112, 46), hoja = new THREE.IcosahedronGeometry(1.7, 0);
      this.caja(ua, ub, v - 1.6, v + 1.6, 0, 2.6, verde);
      for (let u = ua + 1, i = 0; u < ub - 0.5; u += 1.8, i++) {
        const m = new THREE.Mesh(hoja, mat(i % 3 ? verde : claro));
        m.position.set(u, v + Math.sin(i * 7) * 0.3, 2.6); m.scale.set(0.9, 1.0, 0.55); m.rotation.z = i; m.castShadow = true; this.g.add(m);
      }
    };
    seto(-9, c - ancho / 2 - 3, VR - 4.5);
    seto(c + ancho / 2 + 3, W + 0.4, VR - 4.5);
    const uE = c + ancho / 2 - 0.4, uF = W + 0.4;
    // (tramo pegado al muro eliminado)
    rail(uF, 0, uF, -10 + 6);
    arco(uF - 6, -10 + 6, 6, 0, -Math.PI / 2);         // vuelta
    rail(uF - 6, -10, uE, -10);        // de regreso hasta el barandal del techito
    // barandal a lo largo de la fachada oeste (frente), desde la esquina norte hasta el murito de la entrada
    const uO = -10;
    const rc = 6;
    rail(1.5, VR, uO + rc, VR);
    arco(uO + rc, VR + rc, rc, -Math.PI / 2, -Math.PI);
    rail(uO, VR + rc, uO, this.c0 - 2.8);
    // barandales pegados a las vigas/postes del techito: dos costados y frente con paso al centro
    const ub = ancho / 2 - 0.4;
    R(c - ub, -2, c - ub, -largo); R(c + ub, -2, c + ub, -largo);
    // (barandales del frente y de la vuelta en esquina eliminados)
  }

  // ---------- rampa con barandales (lado de la carretera) ----------
  rampa() {
    const W = this.ancho, c = W / 2, F = this.PISO;
    const d0 = -9, d1 = -3;                              // fondo de la rampa
    const ini = 2, p0 = c - 8, p1 = c + 8;

    // banqueta de concreto desde la carretera hasta el edificio
    const orilla = this.banqueta - this.y;
    if (this.simple) { this.entradaCubierta(); this.almacen(); this.caminoFrente(); this.banquetaNorte(); this.patioOeste(); this.patioNorte(); this.patioEsquina(); return; }   // simple: solo concreto bajo el techo, el resto pasto
    this.caja(-1, W + 1, orilla, 0, 0, 0.3, this.concreto, { noShadow: true });
    this.caja(-1, -0.2, orilla, 0, 0, 0.8, this.amarillo);

    // descanso frente a la puerta
    this.caja(p0, p1, d0, 0, 0, F, this.concreto, { edge: 0x6f6e68, edgeOpacity: .6 });
    // rampa que baja hacia la fachada principal
    this.perfil([[ini, 0], [p0, 0], [p0, F], [ini, 0.35]], d0, d1, 'v', this.concreto);
    // escalones del otro lado
    [0, 1, 2].forEach(i => {
      const u = p1 + i * 2.4, z = F * (3 - i) / 4;
      this.caja(u, u + 2.4, d0, d1, 0, z, this.concreto);
      this.caja(u + 1.9, u + 2.4, d0, d1, z, z + 0.12, this.amarillo);
    });
    this.caja(p0, p1, d0, d0 + 0.6, F, F + 0.12, this.amarillo);

    // barandales metálicos
    const suelo = u => u < p0 ? 0.35 + (F - 0.35) * (u - ini) / (p0 - ini)
                     : u <= p1 ? F : Math.max(0, F * (1 - (u - p1) / 7.2));
    const tramos = [[ini, p0], [p0, p0 + 3.5], [p1 - 3.5, p1], [p1, p1 + 7]];
    [d0 + 0.3, d1 - 0.3].forEach(v => {
      tramos.forEach(([a, b], k) => {
        if (v > d0 + 1 && (k === 1 || k === 2)) return;  // paso libre a la puerta
        [3, 5].forEach(h => this.barra([a, v, suelo(a) + h], [b, v, suelo(b) + h], 0.35, this.metal));
        const n = Math.max(1, Math.round((b - a) / 5));
        for (let i = 0; i <= n; i++) {
          const u = a + (b - a) * i / n;
          this.barra([u, v, suelo(u)], [u, v, suelo(u) + 5], 0.35, this.metal);
        }
      });
    });
  }

  // ---------- entrada principal (fachada de la flecha) ----------
  entradaPrincipal() {
    const v0 = this.c0 - 1, v1 = this.c1 + 1, F = this.PISO;
    const filo = (u, a, b, z) => this.caja(u, u + 0.6, a, b, z, z + 0.14, this.amarillo);
    // descanso y tres escalones con filo amarillo
    this.caja(-3.5, this.R, this.c0 + 3, this.c1 - 3, 0, F, this.concreto);
    this.caja(-3.5, 0, v0, v1, 0, F, this.concreto);
    filo(-3.5, v0, v1, F);
    [1, 2, 3].forEach(i => {
      const u = -3.5 - i * 2.2, z = F * (4 - i) / 4;
      this.caja(u, u + 2.2, v0 - i * 0.8, v1 + i * 0.8, 0, z, this.concreto);
      filo(u, v0 - i * 0.8, v1 + i * 0.8, z);
    });
  }

  // ---------- jardín, seto y explanada frente a la fachada principal ----------
  jardinFrente() {
    const L = this.largo, a = this.c0 - 5, b = this.c1 + 5;
    const seto = C(46, 94, 40), seto2 = C(62, 112, 46);
    if (this.simple) return;                       // simple: sin explanada, juntas ni cajón azul (solo pasto)

    // explanada de concreto con juntas
    this.caja(-27, -9.5, 0, L, 0, 0.3, this.concreto, { noShadow: true });
    this.caja(-9.5, -1, a + 2, b - 2, 0, 0.25, this.concreto, { noShadow: true });
    const juntas = [];
    for (let v = 0; v <= L; v += 9) juntas.push(-27, v, 0.36, -9.5, v, 0.36);
    [-27, -18, -9.5].forEach(u => juntas.push(u, 0, 0.36, u, L, 0.36));
    lines(this.g, juntas, 0x77766f, 0.8);

    // cajón azul para personas con discapacidad
    this.caja(-23, -12, 4, 17, 0.3, 0.45, C(30, 120, 214), { noShadow: true });
    if (this.simple) return;                       // simple: sin setos, arbustos, palmera ni pino

    // seto recortado, interrumpido en la entrada
    const hoja = new THREE.IcosahedronGeometry(1.5, 0);
    [[2, a], [b, L - 1]].forEach(([v0, v1]) => {
      this.caja(-9, -7, v0, v1, 0, 3.2, seto);
      for (let v = v0 + 0.8, i = 0; v < v1 - 0.5; v += 1.6, i++) {
        const m = new THREE.Mesh(hoja, mat(i % 3 ? seto : seto2));
        m.position.set(-8 + Math.sin(i * 7) * 0.3, v, 3.1);
        m.scale.set(0.85, 0.9, 0.55);
        m.rotation.z = i;
        this.g.add(m);
      }
    });

    // arbustos pegados al muro
    [[24, 2.1], [b + 6, 1.8], [L - 9, 2.6]].forEach(([v, r]) => {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(r, 1), mat(C(76, 128, 52)));
      m.position.set(-3.5, v, r * 0.9);
      m.castShadow = true;
      this.g.add(m);
    });

    // palmera chica del jardín
    const vp = this.c1 + (L - this.c1) * 0.45;
    this.caja(-4.3, -2.7, vp - 0.8, vp + 0.8, 0, 6, C(104, 84, 60));
    for (let i = 0; i < 22; i++) {
      const ang = i * 2.4, alcance = 4 + (i % 3), alza = (i % 4) * 1.3 - 1.2;
      const x = -3.5 + Math.cos(ang) * alcance, y = vp + Math.sin(ang) * alcance;
      const lx = -Math.sin(ang) * 1.1, ly = Math.cos(ang) * 1.1;
      const mx = (x - 3.5) / 2, my = (y + vp) / 2;
      this.malla([-3.5, vp, 6.5, mx + lx, my + ly, 8 + alza / 2, x, y, 6 + alza,
                  -3.5, vp, 6.5, x, y, 6 + alza, mx - lx, my - ly, 8 + alza / 2],
        new THREE.MeshLambertMaterial({ color: i % 2 ? C(112, 150, 60) : C(88, 130, 52),
                                        side: THREE.DoubleSide }));
    }

    // conífera grande junto a la esquina de la carretera
    this.caja(-4, -3, 7.5, 8.5, 0, 6, C(96, 72, 52));
    for (let i = 0; i < 7; i++) {
      const r = 7 - i * 0.85;
      const geo = new THREE.ConeGeometry(r, 8, 9);
      geo.rotateX(Math.PI / 2);
      const m = new THREE.Mesh(geo, mat(i % 2 ? C(40, 92, 62) : C(32, 78, 54)));
      m.position.set(-3.5, 8, 8 + i * 3.8);
      m.rotation.z = i * 0.7;
      m.castShadow = true;
      this.g.add(m);
    }
  }

  // ---------- andador trasero con arco de ciprés ----------
  andadorYArco() {
    const c = this.ancho / 2, L = this.largo, fin = L + this.andadorSur;
    this.caja(c - 6, c + 6, L, fin, 0, 0.95, this.concreto, { noShadow: true });
    [c - 6.6, c + 6].forEach(u => this.caja(u, u + 0.6, L, fin, 0, 1.1, this.amarillo));

    const v = L + 7;
    const curva = new THREE.CatmullRomCurve3([
      [-9, 5], [-9.6, 11], [-9.2, 18], [-6.6, 24], [-2.8, 27], [0, 27.5],
      [2.8, 27], [6.6, 24], [9.2, 18], [9.6, 11], [9, 5]
    ].map(p => new THREE.Vector3(c + p[0], v, p[1])));
    const mata = new THREE.IcosahedronGeometry(1, 1);       // racimo irregular
    const pos = mata.attributes.position;
    for (let i = 0; i < pos.count; i++) {
      const x = pos.getX(i), y = pos.getY(i), z = pos.getZ(i);
      const k = 1 + 0.35 * Math.sin(x * 7.1 + y * 13.3 + z * 5.7);
      pos.setXYZ(i, x * k, y * k, z * k);
    }
    mata.computeVertexNormals();
    const verdes = [mat(C(34, 78, 50)), mat(C(46, 94, 58)), mat(C(28, 66, 44))];
    for (let i = 0; i <= 220; i++) {
      const t = i / 220, p = curva.getPoint(t);
      const grueso = 1.1 + Math.sin(Math.min(t, 1 - t) * Math.PI) * 0.9;
      const a = i * 2.4, d = grueso * 0.55;
      const m = new THREE.Mesh(mata, verdes[i % 3]);
      m.position.set(p.x + Math.cos(a) * d, p.y + Math.sin(a) * d, p.z + Math.sin(i * 5.3) * 0.5);
      m.scale.set(grueso * 0.85, grueso * 0.75, grueso * 1.1);
      m.rotation.set(i, i * 2, i * 3);
      m.castShadow = true;
      this.g.add(m);
    }
    [-9, 9].forEach(d => {
      this.caja(c + d - 0.6, c + d + 0.6, v - 0.6, v + 0.6, 0, 5, C(232, 232, 226));
      for (let i = 0; i < 10; i++) {                    // arriate de ladrillos
        const a = i * Math.PI / 5;
        box(this.g, 1.1, 0.6, 0.9, c + d + Math.cos(a) * 2.2, v + Math.sin(a) * 2.2, 0.45,
            C(160, 78, 52), { rot: a + Math.PI / 2 });
      }
    });
  }

  // ---------- letrero "E" en la esquina de atrás ----------
  letreroE() {
    const cv = document.createElement('canvas');
    cv.width = cv.height = 128;
    const c = cv.getContext('2d');
    c.fillStyle = '#f4f4f0'; c.fillRect(0, 0, 128, 128);
    c.fillStyle = '#8a929c';
    for (let i = 0; i < 4; i++) for (let j = 0; j < 4 - i; j++) {
      c.fillRect(100 + (i + j) * 6, 6 + i * 8, 4, 4);
      c.fillRect(6 + j * 6, 118 - i * 8, 4, 4);
    }
    c.fillStyle = '#1c3f9c';                            // la letra del edificio
    if (this.letra === 'E') {
      c.fillRect(34, 22, 22, 84);
      c.fillRect(34, 22, 62, 18);
      c.fillRect(34, 55, 54, 17);
      c.fillRect(34, 88, 62, 18);
    } else {
      c.font = 'bold 104px Poppins, Arial, sans-serif'; c.textAlign = 'center'; c.textBaseline = 'middle';
      c.fillText(this.letra, 64, 68);
    }
    const m = new THREE.MeshBasicMaterial({ map: new THREE.CanvasTexture(cv), side: THREE.DoubleSide });
    const v = this.largo - 11;
    this.caja(-0.45, 0, v - 0.25, v + 7.25, this.alto - 6.75, this.alto + 0.35, C(210, 212, 214));
    this.cuadro([-0.52, v], [-0.52, v + 7], this.alto - 6.5, this.alto + 0.1, m);
  }

  // ---------- azotea: solo el antena ----------
  azotea() {
    const W = this.ancho, H = this.alto;
    this.caja(3, W - 3, 3, this.largo - 3, H, H + 0.15, C(190, 189, 180), { noShadow: true });
    this.caja(W * 0.5, W * 0.5 + 12, this.vc - 6, this.vc + 6, H, H + 4.5, this.blanco,
              { edge: 0x77776e, edgeOpacity: .5 });

    if (this.simple) return;                       // simple: sin antena
    const u = W * 0.62, v = this.vc + 22, tramo = 9, n = 8, r = 1.5;
    const pies = [0, 1, 2].map(k => [u + r * Math.cos(k * 2.094), v + r * Math.sin(k * 2.094)]);
    const celosia = [];
    for (let i = 0; i < n; i++) {
      const z0 = H + i * tramo, z1 = z0 + tramo;
      const color = i % 2 ? C(236, 236, 232) : C(196, 70, 54);
      pies.forEach((p, k) => {
        this.barra([p[0], p[1], z0], [p[0], p[1], z1], 0.3, color);
        const q = pies[(k + 1) % 3];
        celosia.push(p[0], p[1], z0, q[0], q[1], z0 + tramo / 2,
                     q[0], q[1], z0 + tramo / 2, p[0], p[1], z1);
      });
    }
    // tirantes
    const cima = H + n * tramo * 0.85;
    [[4, 4], [W - 4, 4], [4, this.largo - 4], [W - 4, this.largo - 4]]
      .forEach(p => celosia.push(u, v, cima, p[0], p[1], H));
    lines(this.g, celosia, 0x9a9ea4, 0.7);
  }
// ---------- cerco de malla ciclónica con pozo de agua (costado este) ----------
  pozoConMalla() {
    const OFFSET_X = 10;    // Sin movimiento lateral
    const OFFSET_Y = 40;   // puntos hacia enfrente

    const W = this.ancho;
    // Coordenadas originales + desplazamiento
    const x0 = W + 4 + OFFSET_X,  x1 = W + 22 + OFFSET_X;
    const y0 = 50 + OFFSET_Y,     y1 = 68 + OFFSET_Y;
    
    const alto = 7, celda = 1.5, z0 = 0.35;
    const metal = C(150, 156, 162), blancoP = C(236, 238, 234), negro = C(40, 44, 48);

    // firme de concreto
    this.caja(x0, x1, y0, y1, 0, z0, this.concreto, { noShadow: true });

    // lados del cerco
    const lados = [[x0, y0, x1, y0], [x1, y0, x1, y1], [x1, y1, x0, y1], [x0, y1, x0, y0]];
    const nz = Math.round(alto / celda), seg = [];
    lados.forEach(l => {
      const xa = l[0], ya = l[1], xb = l[2], yb = l[3];
      const L = Math.hypot(xb - xa, yb - ya), n = Math.round(L / celda);
      // malla: diagonales cruzadas en rombos
      for (let i = 0; i < n; i++) for (let j = 0; j < nz; j++) {
        const ax = xa + (xb - xa) * i / n,       ay = ya + (yb - ya) * i / n;
        const bx = xa + (xb - xa) * (i + 1) / n, by = ya + (yb - ya) * (i + 1) / n;
        const za = z0 + alto * j / nz, zb = z0 + alto * (j + 1) / nz;
        seg.push(ax, ay, za, bx, by, zb,  bx, by, za, ax, ay, zb);
      }
      // postes cada ~4.5
      const np = Math.ceil(L / 4.5);
      for (let k = 0; k <= np; k++) {
        const x = xa + (xb - xa) * k / np, y = ya + (yb - ya) * k / np;
        this.caja(x - 0.25, x + 0.25, y - 0.25, y + 0.25, 0, z0 + alto + 0.3, metal);
      }
      // travesaño superior
      this.caja(Math.min(xa, xb) - 0.15, Math.max(xa, xb) + 0.15,
                Math.min(ya, yb) - 0.15, Math.max(ya, yb) + 0.15, z0 + alto, z0 + alto + 0.35, metal);
    });
    lines(this.g, seg, 0xaeb4ba, 0.85);

    // cajita del pozo de agua (blanca con marco azul y tapa)
    const xc = (x0 + x1) / 2 - 3, yc = (y0 + y1) / 2;
    this.caja(xc - 3.5, xc + 3.5, yc - 3, yc + 3, z0, 1.6, blancoP, { edge: 0x888c94, edgeOpacity: .6 });
    this.caja(xc - 3.7, xc + 3.7, yc - 3.2, yc + 3.2, 1.6, 1.9, this.azul);
    this.caja(xc - 3, xc + 3, yc - 2.5, yc + 2.5, 1.9, 2.05, C(190, 190, 184), { noShadow: true });

    // gabinete oscuro (como el de la foto)
    this.caja(x1 - 6, x1 - 2, yc - 2.2, yc + 2.2, z0, 4.8, negro, { edge: 0x14161a, edgeOpacity: .6 });
  }
}

// andadorSur = 11.5 → el andador del arco llega justo al camino en "L"
new edificioE({ x: 3, y: 266, andadorSur: 11.5 });

// EDIFICIO B: mismo diseño que el E, en las coordenadas donde estaba el B anterior.
// Cambia x / y para moverlo (x,y = esquina noroeste). banqueta = y de la orilla de camino L.
new edificioE({ x: B_POS.x, y: B_POS.y, banqueta: 421, andadorSur: 11.5, nombre: 'Edificio B', letra: 'B', simple: true, largo: 150, ancho: B_ANCHO });

// =====================================================================
//  EDIFICIO K · LABORATORIO DE OPTIMIZACIÓN DE PROCESOS
//  Frente hacia +x · y local positivo = IZQUIERDA vista de frente.
//  Cambia CX / CY para moverlo, GIRO para rotarlo.
// =====================================================================
(function labOptimizacion() {
  const CX = -110, CY = 80, GIRO = 0;

  const blanco = C(246, 246, 242), azul = C(24, 62, 160);
  const concreto = C(176, 175, 168), ladrillo = C(124, 76, 62);
  const vidrioMat = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(34, 44, 58), shininess: 80, specular: 0x667788 }));
  const borde = { edge: 0x555a66, edgeOpacity: .35 };
  const FUENTE = 'Poppins, system-ui, sans-serif';
  const azulTxt = '#1f4fd8';

  const g = new THREE.Group();
  g.position.set(CX, CY, 0);
  g.rotation.z = rad(GIRO);
  world.add(g);

  // ---------- Medidas ----------
  const L = 100;                 // largo del edificio
  const D = 30;                  // profundidad (ancho del edificio visto de lado)
  const H1 = 15, H2 = 12, LOSA = 1.2;
  const zPiso2 = H1 + LOSA;
  const XA = 3;                  // cara frontal de la planta baja
  const XB = XA - D;             // cara trasera (-27)
  const zTecho = zPiso2 + H2 + 1.2;

  // ---------- Explanada frontal con orilla azul ----------
  box(g, 20, L + 8, 1.6, 23, 0, 0.8, concreto, { noShadow: true });
  box(g, 0.9, L + 8, 0.7, 33.05, 0, 1.25, azul, { noShadow: true });
  box(g, 10, 34, 0.1, 22, 0, 1.65, ladrillo, { noShadow: true });
  box(g, 10, L, 0.5, 8, 0, 0.25, concreto, { noShadow: true });

  // ---------- Planta baja ----------
  box(g, D, L, H1, XA - D / 2, 0, H1 / 2, blanco, borde);

  // Zócalo azul en los lados y atrás
  [-1, 1].forEach(s => box(g, D + 0.8, 0.5, 1.4, XA - D / 2 - 0.4, s * (L / 2 + 0.2), 1.4, azul, { noShadow: true }));
  box(g, 0.5, L + 0.9, 1.4, XB - 0.2, 0, 1.4, azul, { noShadow: true });

  // Ventanas de planta baja (frente)
  [-40, -28, -16, 16, 28].forEach(y =>
    box(g, 0.5, 8, 6, XA + 0.15, y, 6.5, vidrioMat, { edge: 0x222222, edgeOpacity: .5, noShadow: true }));

  // Puerta de vidrio central
  box(g, 0.7, 13, 10.5, XA + 0.15, 0, 5.75, blanco, { noShadow: true });
  box(g, 0.9, 5.4, 9.2, XA + 0.2, -3, 5.3, vidrioMat, { noShadow: true });
  box(g, 0.9, 5.4, 9.2, XA + 0.2, 3, 5.3, vidrioMat, { noShadow: true });

  // Puerta blanca lateral
  box(g, 0.5, 5, 9, XA + 0.2, 42, 4.5, C(235, 238, 240), { edge: 0x888c94, edgeOpacity: .6, noShadow: true });

  // Columnas bajo el volado
  for (let y = -L / 2 + 4; y <= L / 2 - 3; y += 12)
    box(g, 1, 1, H1, 12.5, y, H1 / 2, blanco);

  // ---------- Losa entre pisos (volado frontal) ----------
  const XS = 14;
  box(g, XS - (XB - 1), L + 2, LOSA, (XS + XB - 1) / 2, 0, H1 + LOSA / 2, blanco, borde);

  // Fachada del letrero + pilares azules
  const LF = L * 0.62;
  box(g, 1, LF, 6.5, 13.5, 0, H1 - 2, blanco, borde);
  [-1, 1].forEach(s => {
    box(g, 1.8, 2.6, 8.5, 13.5, s * (LF / 2 + 1.3), H1 - 1.2, azul, { edge: 0x10264f, edgeOpacity: .5 });
    box(g, 1.8, 2.6, 8.5, 13.5, s * (L / 2 - 2), H1 - 1.2, azul, { edge: 0x10264f, edgeOpacity: .5 });
  });

  // Rótulo general: dibuja en un plano que mira al frente (+x)
  function rotulo(v, z, w, h, dibujar, px) {
    const cw = 1024, ch = Math.round(1024 * h / w);
    const cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const c2 = cv.getContext('2d');
    c2.translate(cw, 0); c2.scale(-1, 1);
    dibujar(c2, cw, ch);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(w, h);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex, transparent: true, depthWrite: false }));
    m.position.set(px, -v, z);
    g.add(m);
    return m;
  }
  function textoLineas(lineas, color) {
    return (c, cw, ch) => {
      const n = lineas.length;
      let tam = ch / n * 0.78;
      c.font = '700 ' + tam + 'px ' + FUENTE;
      const mw = Math.max(...lineas.map(t => c.measureText(t).width));
      if (mw > cw * 0.94) { tam *= cw * 0.94 / mw; c.font = '700 ' + tam + 'px ' + FUENTE; }
      c.fillStyle = color; c.textAlign = 'center'; c.textBaseline = 'middle';
      lineas.forEach((t, i) => c.fillText(t, cw / 2, ch * (i + 0.5) / n));
    };
  }

  // Letrero principal
  rotulo(0, H1 - 2, LF - 4, (LF - 4) * 128 / 2048,
    textoLineas(['LABORATORIO DE OPTIMIZACIÓN DE PROCESOS'], '#1a3fa0'), 14.08);

  // ---------- Segundo piso ----------
  const X2F = 0, X2B = XB + 1;
  box(g, X2F - X2B, L - 4, H2, (X2F + X2B) / 2, 0, zPiso2 + H2 / 2, blanco, borde);

  // Franjas azules verticales en los extremos del 2º piso (como en la foto)
  [-1, 1].forEach(s => {
    box(g, 2.2, 0.5, H2, -2, s * ((L - 4) / 2 + 0.1), zPiso2 + H2 / 2, azul, { noShadow: true });
    box(g, 2.2, 0.5, H2, X2B + 2, s * ((L - 4) / 2 + 0.1), zPiso2 + H2 / 2, azul, { noShadow: true });
  });

  // Techo con volado
  box(g, 36, L + 3, 3, -10, 0, zPiso2 + H2 + 0.6, blanco, borde);

  const zT = zPiso2 + 7;

  // 5 ventanas a la izquierda
  [-36.5, -26, -17, -8, 2].forEach(v => {
    box(g, 0.5, 8, 6.4, 0.15, -v, zPiso2 + 6.2, vidrioMat, { edge: 0xdfe4e8, edgeOpacity: .8, noShadow: true });
    box(g, 0.2, 0.3, 6.4, 0.45, -v, zPiso2 + 6.2, C(230, 232, 236), { noShadow: true });
  });

  // Rótulos
  rotulo(10, zT, 8, 6.5, textoLineas(['UNIDAD', 'REGIONAL', 'TecNM', 'VIRTUAL'], azulTxt), 0.12);
  rotulo(29, zT, 14, 5.5, textoLineas(['LABORATORIO', 'NACIONAL', 'DE METAVERSO'], azulTxt), 0.12);

  // Logo TESJo
  rotulo(38, zPiso2 + 6.2, 4.6, 5.2, (c, cw, ch) => {
    c.strokeStyle = '#3a4350'; c.lineWidth = 34;
    c.beginPath(); c.arc(cw / 2, ch * 0.4, cw * 0.3, 0, 7); c.stroke();
    c.fillStyle = '#3a4350';
    for (let i = 0; i < 10; i++) {
      const a = i * Math.PI / 5;
      c.save(); c.translate(cw / 2 + Math.cos(a) * cw * 0.36, ch * 0.4 + Math.sin(a) * cw * 0.36);
      c.rotate(a); c.fillRect(-26, -26, 52, 52); c.restore();
    }
    c.fillStyle = azulTxt; c.font = '700 150px ' + FUENTE;
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.fillText('TESJo', cw / 2, ch * 0.88);
  }, 0.12);

  // Dos puertas blancas con letrero LED
  [[15.6, ['BIENVENIDOS']], [19.7, ['AL TESJo']]].forEach(([v, txt]) => {
    box(g, 0.5, 3.6, 8, 0.2, -v, zPiso2 + 4, C(244, 244, 240), { edge: 0x888c94, edgeOpacity: .6, noShadow: true });
    box(g, 0.2, 2.4, 4.2, 0.5, -v, zPiso2 + 4, C(236, 226, 214), { noShadow: true });
    box(g, 0.2, 1.1, 1.1, 0.62, -v, zPiso2 + 4.8, C(150, 70, 60), { noShadow: true });
    box(g, 0.8, 3.9, 1.3, 0.35, -v, zPiso2 + 8.5, C(12, 14, 20), { noShadow: true });
    rotulo(v, zPiso2 + 8.5, 3.5, 0.9, textoLineas(txt, '#3d7bff'), 0.78);
  });

  // Hueco oscuro al extremo derecho
  box(g, 0.5, 3.5, 7, 0.15, -44, zPiso2 + 5.5, C(20, 22, 28), { noShadow: true });

  // ---------- Barandal de la terraza: FRENTE + LATERALES ----------
  (function barandal() {
    const RY = (L + 2) / 2 - 0.4, XR = 13.6;
    const alturas = [2, 3.9];
    // frente
    for (let y = -RY; y <= RY + 0.01; y += 4)
      box(g, 0.35, 0.35, 4, XR, y, zPiso2 + 2, blanco);
    alturas.forEach(h => box(g, 0.35, RY * 2, 0.35, XR, 0, zPiso2 + h, blanco, { edge: 0x555a66, edgeOpacity: .4 }));
    // laterales (de la pared del 2º piso hasta el frente)
    [-1, 1].forEach(s => {
      [0.6, 3.8, 7, 10.2, XR].forEach(x => box(g, 0.35, 0.35, 4, x, s * RY, zPiso2 + 2, blanco));
      alturas.forEach(h => box(g, XR - 0.6, 0.35, 0.35, (XR + 0.6) / 2, s * RY, zPiso2 + h, blanco, { edge: 0x555a66, edgeOpacity: .4 }));
      // diagonales como en la foto
      lines(g, [0.6, s * RY, zPiso2 + 0.3, 7, s * RY, zPiso2 + 3.9, 7, s * RY, zPiso2 + 0.3, XR, s * RY, zPiso2 + 3.9], 0xe8ecef, 1);
    });
  })();

  // ---------- Letra K: cara lateral izquierda, esquina frontal del techo ----------
  (function letraK() {
    const S = 3;                          // TAMAÑO de la K
    const xK = 4.5;                       // posición adelante(+) / atrás(-)
    const yE = (L + 3) / 2;               // borde izquierdo del techo
    const zc = zPiso2 + H2 + 0.8;         // altura
    box(g, S, 1.2, S, xK, yE, zc, C(236, 238, 242), { edge: 0x9aa0aa, edgeOpacity: .7 });
    const cw = 512, ch = 512, cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);
    c.fillStyle = '#f2f4f7'; c.fillRect(0, 0, cw, ch);
    c.fillStyle = '#8f9bb5';
    for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
      if (i + j < 3) continue;
      c.beginPath(); c.arc(cw * 0.66 + i * 36, 40 + j * 36, 8, 0, 7); c.fill();
      c.beginPath(); c.arc(40 + (3 - i) * 36, ch - 40 - j * 36, 8, 0, 7); c.fill();
    }
    c.fillStyle = '#1a3fa8'; c.font = '900 380px ' + FUENTE;
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.fillText('K', cw * 0.5, ch * 0.54);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(S - 0.7, S - 0.7);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI);          // mira hacia +y (la izquierda)
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex }));
    m.position.set(xK, yE + 0.62, zc);
    g.add(m);
  })();

  // ---------- Antena en la azotea ----------
  (function antena() {
    const x = -20, y = -12, h = 24, base = zTecho;
    box(g, 0.7, 0.7, h, x, y, base + h / 2, C(190, 194, 200));
    box(g, 1.6, 1.6, 0.6, x, y, base + 0.3, C(150, 154, 160));
    const top = base + h;
    lines(g, [x, y, top, x + 14, y + 14, base, x, y, top, x - 14, y + 14, base,
              x, y, top, x + 14, y - 14, base, x, y, top, x - 14, y - 14, base], 0x8a8f98, 0.7);
  })();

  // ---------- Jardineras blancas con plantas al frente ----------
  [[-36, 16], [-14, 14], [18, 12], [38, 14]].forEach((p, k) => {
    box(g, 3, p[1], 3, 9, p[0], 2, blanco, borde);
    for (let i = 0; i < 3; i++) {
      const arb = new THREE.Mesh(new THREE.IcosahedronGeometry(1.6 + (i % 2) * 0.5, 0),
        mat([C(88, 146, 70), C(112, 164, 78), C(70, 126, 64)][(i + k) % 3]));
      arb.scale.z = 0.8;
      arb.position.set(9 + (i % 2 ? 0.6 : -0.4), p[0] + (i - 1) * p[1] * 0.3, 4.2);
      arb.castShadow = true;
      g.add(arb);
    }
  });

  // =====================================================================
  //  PARTE TRASERA: 2 DESCANSOS (columnas de celosía blanca,
  //  techo a 4 aguas con rayas azul y blanco, mesa y sillas)
  // =====================================================================
  const ESC_DESC = 0.9;                      // tamaño de los descansos

  // Textura de celosía: rombos blancos con huecos (calada)
  const texCelosia = (function () {
    const cv = document.createElement('canvas'); cv.width = cv.height = 128;
    const c = cv.getContext('2d');
    c.strokeStyle = '#ffffff'; c.lineWidth = 8;
    for (let i = -128; i <= 256; i += 42) {
      c.beginPath(); c.moveTo(i, 0); c.lineTo(i + 128, 128); c.stroke();
      c.beginPath(); c.moveTo(i, 128); c.lineTo(i + 128, 0); c.stroke();
    }
    c.lineWidth = 16; c.strokeRect(0, 0, 128, 128);          // marco
    c.fillRect(0, 60, 128, 10);                              // travesaño central
    const t = new THREE.CanvasTexture(cv); t.anisotropy = 4; return t;
  })();
  const matCelosia = new THREE.MeshLambertMaterial({
    map: texCelosia, transparent: true, alphaTest: 0.4, side: THREE.DoubleSide
  });

  // Textura de rayas azul / blanco
  const texRayas = (function () {
    const cv = document.createElement('canvas'); cv.width = 64; cv.height = 8;
    const c = cv.getContext('2d');
    c.fillStyle = '#f4f6f8'; c.fillRect(0, 0, 32, 8);
    c.fillStyle = '#1f4fb0'; c.fillRect(32, 0, 32, 8);
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.anisotropy = 4; return t;
  })();
  const matRayas = new THREE.MeshLambertMaterial({ map: texRayas, side: THREE.DoubleSide });

  // Techo a cuatro aguas; las rayas bajan por cada pendiente
  function techoRayado(w, d, z0, z1) {
    const rl = Math.max(0, (w - d) / 2), k = 1 / 3, pos = [], uv = [];
    const V = (x, y, z, u) => [x, y, z, u];
    const tri = (a, b, c) => [a, b, c].forEach(p => { pos.push(p[0], p[1], p[2]); uv.push(p[3], 0.5); });
    let a, b, c, e;
    a = V(-w / 2, -d / 2, z0, -w / 2 * k); b = V(w / 2, -d / 2, z0, w / 2 * k);
    c = V(rl, 0, z1, rl * k);              e = V(-rl, 0, z1, -rl * k);
    tri(a, b, c); tri(a, c, e);
    a = V(w / 2, d / 2, z0, w / 2 * k);    b = V(-w / 2, d / 2, z0, -w / 2 * k);
    c = V(-rl, 0, z1, -rl * k);            e = V(rl, 0, z1, rl * k);
    tri(a, b, c); tri(a, c, e);
    tri(V(-w / 2, d / 2, z0, d / 2 * k), V(-w / 2, -d / 2, z0, -d / 2 * k), V(-rl, 0, z1, 0));
    tri(V(w / 2, -d / 2, z0, -d / 2 * k), V(w / 2, d / 2, z0, d / 2 * k), V(rl, 0, z1, 0));
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    geo.computeVertexNormals();
    return geo;
  }

  function descanso(cx, cy, giro, padre, esquinas) {
    const W = 24, Dd = 14, ALTO = 10;
    const gz = new THREE.Group();
    gz.position.set(cx, cy, 0);
    gz.rotation.z = rad(giro);
    gz.scale.set(ESC_DESC, ESC_DESC, ESC_DESC * 1.1);
    (padre || g).add(gz);

    // Losa de concreto
    box(gz, W + 5, Dd + 5, 0.5, 0, 0, 0.25, C(150, 152, 150), { noShadow: true });

    // Seis columnas gruesas de celosía blanca (3 por lado largo)
    (esquinas ? [-1, 1] : [-1, 0, 1]).forEach(i => [-1, 1].forEach(j => {
      const x = i * (W / 2 - 1.6), y = j * (Dd / 2 - 1.6);
      box(gz, 3, 3, ALTO, x, y, ALTO / 2 + 0.5, matCelosia, { noShadow: true });
      box(gz, 3.3, 3.3, 0.5, x, y, 0.75, blanco, { noShadow: true });         // base
      box(gz, 3.3, 3.3, 0.5, x, y, ALTO + 0.5, blanco, { noShadow: true });   // remate
    }));

    // Viga perimetral blanca bajo el techo
    box(gz, W + 1, Dd + 1, 0.6, 0, 0, ALTO + 0.9, blanco);

    // Techo con rayas azules y blancas
    const t = new THREE.Mesh(techoRayado(W + 4, Dd + 4, ALTO + 1.2, ALTO + 5.5), matRayas);
    t.castShadow = true;
    gz.add(t);

    // Mesa redonda blanca
    const tg = new THREE.CylinderGeometry(3, 3, 0.35, 20); tg.rotateX(Math.PI / 2);
    const mesa = new THREE.Mesh(tg, mat(blanco)); mesa.position.z = 3.4; mesa.castShadow = true; gz.add(mesa);
    box(gz, 0.6, 0.6, 2.9, 0, 0, 2, blanco);
    box(gz, 2.4, 2.4, 0.3, 0, 0, 0.7, blanco);

    // Cuatro sillas blancas con respaldo hacia afuera
    function silla(x, y, rot) {
      const s = new THREE.Group();
      s.position.set(x, y, 0);
      s.rotation.z = rad(rot);
      gz.add(s);
      box(s, 1.9, 1.9, 0.3, 0, 0, 2.3, blanco);                  // asiento
      box(s, 1.9, 0.3, 2.4, 0, -0.8, 3.6, blanco);               // respaldo
      [[-0.7, -0.7], [0.7, -0.7], [-0.7, 0.7], [0.7, 0.7]]
        .forEach(p => box(s, 0.3, 0.3, 2.1, p[0], p[1], 1.25, blanco));
    }
    silla(-5.2, 0, 90);
    silla(5.2, 0, -90);
    silla(0, -4.6, 0);
    silla(0, 4.6, 180);
  }

  // (x local, y local, giro) · x más negativo = más atrás del edificio
  descanso(XB - 18, 24, 90);
  descanso(XB - 18, -24, 90);
  //descanso(XB - 18, 50, 90);    // tercer descanso
  descanso(181, 223, 90);   // junto al Edificio E (lado este)
  window.__descanso = descanso;   // se reutiliza en las carpas del Edificio B

  // ---------- Árboles ----------
  const verdesPino = [C(26, 86, 56), C(34, 100, 62)];
  function pinoAlto(x, y, s, k, z) {
    const t = new THREE.Group();
    t.position.set(x, y, z === undefined ? 1.6 : z);
    g.add(t);
    box(t, 1.1 * s, 1.1 * s, 11 * s, 0, 0, 5.5 * s, C(96, 70, 50));
    [[6, 6.8, 9.5], [12, 5.6, 9], [18, 4.5, 8.5], [24, 3.4, 8], [29.5, 2.2, 7.5]]
      .forEach(c => cono(t, c[0] * s, c[1] * s, c[2] * s, verdesPino[k % 2]));
    balanceo.push({ g: t, fase: k * 0.7 });
  }
  // Los 2 pinos de la banqueta (lado izquierdo)
  pinoAlto(27, 44, 0.9, 0);
  pinoAlto(27, 22, 0.8, 1);

  // Pinos de fondo, detrás de los descansos (pon false para quitarlos)
  const PINOS_FONDO = true;
  if (PINOS_FONDO) { pinoAlto(XB - 44, 8, 1.1, 2, 0); pinoAlto(XB - 40, -48, 1.0, 3, 0); }

  // Cipreses a un lado del edificio, como en las fotos (pon false para quitarlos)
  const CIPRESES = true;
  if (CIPRESES) [[8, 60], [-10, 61], [-26, 60], [22, 62]].forEach((p, i) => {
    const t = new THREE.Group();
    t.position.set(p[0], p[1], 0);
    g.add(t);
    const cg = new THREE.ConeGeometry(2.4, 26, 8); cg.rotateX(Math.PI / 2);
    const m = new THREE.Mesh(cg, mat(C(28 + i * 4, 92, 62)));
    m.position.z = 13; m.castShadow = true; t.add(m);
    balanceo.push({ g: t, fase: i * 1.9 });
  });

  etiqueta('Lab. Optimización', CX, CY, 52, '#2a58b8');
})();

// =====================================================================
//  EDIFICIO F · INGENIERÍA QUÍMICA (beige y café)
//  Frente hacia la carretera. FX / FY = centro del edificio.
// =====================================================================
(function edificioF() {
  const FX = -290, FY = 70;
  const ESCALA = 1.3;                      // tamaño del edificio (1 = original)

  const beige = C(234, 208, 180), beigeClaro = C(244, 226, 202), beigeOsc = C(218, 190, 160);
  const cafe = C(160, 98, 70);
  const concreto = C(184, 183, 176), azul = C(24, 62, 160), amarillo = C(232, 180, 45);
  const blanco = C(240, 241, 236);
  const vidrio = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(18, 24, 32), shininess: 90, specular: 0x8899aa }));
  const ventanaMat = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(26, 30, 36), shininess: 60, specular: 0x556677 }));
  const marco = { edge: 0x14161a, edgeOpacity: .7, noShadow: true };
  const borde = { edge: 0x6a5a48, edgeOpacity: .3 };
  const colEdge = { edge: 0x4a2e22, edgeOpacity: .5 };
  const parteluz = C(70, 74, 80);
  const FUENTE = 'Poppins, system-ui, sans-serif';

  const g = new THREE.Group();
  g.position.set(FX, FY, 0);
  g.rotation.z = Math.PI / 2;              // el frente (+x local) mira a la carretera (+y)
  g.scale.set(ESCALA, ESCALA, ESCALA);     // agranda todo: ancho, fondo y altura
  world.add(g);

  // ---------- Medidas ----------
  const L = 130, D = 40, H1 = 15, H2 = 15;
  const XF = D / 2;                        // cara frontal
  const zTecho = H1 + H2;

  // ---------- Cuerpo ----------
  box(g, D, L, zTecho, 0, 0, zTecho / 2, beige, borde);
  box(g, D + 1.6, L + 1.6, 1.2, 0, 0, zTecho + 0.6, beigeClaro, borde);          // azotea
  box(g, 3.2, L + 1.6, 4.5, XF + 1, 0, zTecho - 1.25, beige, borde);              // fachada del letrero

  // Esquinas beige gruesas en los extremos
  [-1, 1].forEach(s => box(g, D + 3, 6, zTecho, 1.5, s * 62, zTecho / 2, beige, borde));

  // Líneas horizontales (como en las fotos) en los laterales y en las esquinas
  (function juntas() {
    const sg = [];
    [-1, 1].forEach(s => [8, 16, 23].forEach(z => {
      sg.push(-D / 2, s * (L / 2 + 0.05), z, XF + 3, s * (L / 2 + 0.05), z);
      sg.push(XF + 3.05, s * 59, z, XF + 3.05, s * 65, z);
    }));
    lines(g, sg, 0xa88c70, 0.9);
  })();

  // ---------- Volado inclinado entre pisos ----------
  function cuna(y0, y1, pts, color) {
    const pos = [], idx = [], n = pts.length;
    pts.forEach(p => pos.push(p[0], y0, p[1]));
    pts.forEach(p => pos.push(p[0], y1, p[1]));
    for (let i = 0; i < n; i++) { const j = (i + 1) % n; idx.push(i, j, n + j, i, n + j, n + i); }
    for (let i = 1; i < n - 1; i++) idx.push(0, i, i + 1, n, n + i, n + i + 1);
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setIndex(idx);
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(color));
    m.castShadow = true; m.receiveShadow = true;
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo),
          new THREE.LineBasicMaterial({ color: 0x6a5a48, transparent: true, opacity: .3 })));
    g.add(m);
  }
  const perfil = [[XF, H1 - 0.8], [XF + 5.2, H1 - 0.8], [XF + 5.2, H1 + 0.6], [XF, H1 + 2.5]];
  cuna(21, 59, perfil, beigeOsc);
  cuna(-59, -21, perfil, beigeOsc);

  // ---------- Alas: columnas café y ventanas ----------
  [-1, 1].forEach(s => {
    [22, 31, 40, 49, 58].forEach(y => {
      box(g, 2.8, 3, 14, XF + 0.7, s * y, 7.5, cafe, colEdge);        // planta baja
      box(g, 2.8, 3, 10, XF + 0.7, s * y, 21.5, cafe, colEdge);       // piso alto
    });
    [26.5, 35.5, 44.5, 53.5].forEach(y => {
      [[7.8, 7.5], [22.5, 8]].forEach(([z, h]) => {
        box(g, 0.5, 6, h, XF + 0.15, s * y, z, ventanaMat, marco);
        box(g, 0.25, 0.3, h, XF + 0.5, s * y, z, parteluz, marco);
        box(g, 0.25, 6, 0.3, XF + 0.5, s * y, z + h * 0.18, parteluz, marco);
      });
    });
  });

  // ---------- Entrada central de vidrio ----------
  [-1, 1].forEach(s => box(g, 5, 6.6, 26.5, XF + 0.5, s * 17.3, 13.25, beige, borde));
  box(g, 0.5, 28, 25.5, XF + 0.1, 0, 13.25, vidrio, { noShadow: true });
  for (let y = -14; y <= 14.01; y += 2.8)
    box(g, 0.3, 0.3, 25.5, XF + 0.45, y, 13.25, C(40, 44, 50), { noShadow: true });
  [2, 14.5, 25].forEach(z => box(g, 0.3, 28, 0.35, XF + 0.45, 0, z, C(40, 44, 50), { noShadow: true }));

  // ---------- Fachada trasera (igual que el frente) ----------
  const XT = -D / 2;                       // cara trasera
  const perfilT = perfil.map(p => [-p[0], p[1]]).reverse();
  cuna(21, 59, perfilT, beigeOsc);
  cuna(-59, -21, perfilT, beigeOsc);

  [-1, 1].forEach(s => {
    [22, 31, 40, 49, 58].forEach(y => {
      box(g, 2.8, 3, 14, XT - 0.7, s * y, 7.5, cafe, colEdge);        // planta baja
      box(g, 2.8, 3, 10, XT - 0.7, s * y, 21.5, cafe, colEdge);       // piso alto
    });
    [26.5, 35.5, 44.5, 53.5].forEach(y => {
      [[7.8, 7.5], [22.5, 8]].forEach(([z, h]) => {
        box(g, 0.5, 6, h, XT - 0.15, s * y, z, ventanaMat, marco);
        box(g, 0.25, 0.3, h, XT - 0.5, s * y, z, parteluz, marco);
        box(g, 0.25, 6, 0.3, XT - 0.5, s * y, z + h * 0.18, parteluz, marco);
      });
    });
  });

  // Ventanal central trasero
  [-1, 1].forEach(s => box(g, 5, 6.6, 26.5, XT - 0.5, s * 17.3, 13.25, beige, borde));
  box(g, 0.5, 28, 25.5, XT - 0.1, 0, 13.25, vidrio, { noShadow: true });
  for (let y = -14; y <= 14.01; y += 2.8)
    box(g, 0.3, 0.3, 25.5, XT - 0.45, y, 13.25, C(40, 44, 50), { noShadow: true });
  [2, 14.5, 25].forEach(z => box(g, 0.3, 28, 0.35, XT - 0.45, 0, z, C(40, 44, 50), { noShadow: true }));

  // ---------- Laterales (como la primera foto) ----------
  [-1, 1].forEach(s => {
    const yE = s * L / 2, out = 5, xb = 4, hB = zTecho - 1.5;
    // cuerpo saliente + columnas café
    box(g, 15, out, hB, xb, yE + s * out / 2, hB / 2, beige, borde);
    [-1, 1].forEach(a => box(g, 2.6, out + 0.8, hB, xb + a * 8.2, yE + s * (out + 0.8) / 2, hB / 2, cafe, colEdge));
    // ventana arriba
    const yF = yE + s * (out + 0.1);
    box(g, 9.5, 0.4, 7, xb, yF, 21.5, ventanaMat, marco);
    box(g, 0.3, 0.3, 7, xb, yF + s * 0.25, 21.5, parteluz, marco);
    box(g, 9.5, 0.3, 0.3, xb, yF + s * 0.25, 22.8, parteluz, marco);
    // volado entre pisos
    box(g, 12, 2.4, 1.6, xb, yE + s * (out + 1.2), H1 - 0.2, beigeOsc, borde);
    // puerta de vidrio abajo
    box(g, 9.5, 0.4, 11.5, xb, yF, 6.5, vidrio, marco);
    box(g, 0.3, 0.3, 11.5, xb, yF + s * 0.25, 6.5, parteluz, marco);
    box(g, 9.5, 0.3, 0.3, xb, yF + s * 0.25, 9.5, parteluz, marco);
    // aire acondicionado
    box(g, 4.6, 1.4, 2.8, -7, yE + s * 0.7, 8.5, blanco, { edge: 0x888c94, edgeOpacity: .6, noShadow: true });
    // camino de concreto
    box(g, 9, 14, 0.4, xb, yE + s * (out + 7), 0.2, concreto, { noShadow: true });
  });

  // ---------- Rótulos ----------
  function rotulo(v, z, w, h, dibujar, px, res) {
    const cw = res || 2048, ch = Math.round(cw * h / w);
    const cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const c2 = cv.getContext('2d');
    c2.translate(cw, 0); c2.scale(-1, 1);
    dibujar(c2, cw, ch);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(w, h);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex, transparent: true, depthWrite: false }));
    m.position.set(px, -v, z);
    g.add(m);
  }
  const zR = zTecho - 1.25;

  rotulo(0, zR, 60, 3.2, (c, cw, ch) => {
    const txt = 'TECNOLOGICO DE ESTUDIOS SUPERIORES DE JOCOTITLAN';
    let tam = ch * 0.78;
    c.font = '700 ' + tam + 'px ' + FUENTE;
    const w = c.measureText(txt).width;
    if (w > cw * 0.97) { tam *= cw * 0.97 / w; c.font = '700 ' + tam + 'px ' + FUENTE; }
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.fillStyle = 'rgba(70,60,50,.55)'; c.fillText(txt, cw / 2 + 4, ch / 2 + 5);
    c.fillStyle = '#e8e8e4'; c.fillText(txt, cw / 2, ch / 2);
  }, XF + 2.7);

  rotulo(-48, zR, 18, 4, (c, cw, ch) => {
    const sw = ch * 0.62, x0 = 30, y0 = ch * 0.1;
    c.fillStyle = '#c9a85a'; c.strokeStyle = '#8c7236'; c.lineWidth = 6;
    c.beginPath(); c.moveTo(x0, y0); c.lineTo(x0 + sw, y0); c.lineTo(x0 + sw, y0 + sw * 0.8);
    c.quadraticCurveTo(x0 + sw / 2, y0 + sw * 1.35, x0, y0 + sw * 0.8); c.closePath(); c.fill(); c.stroke();
    c.fillStyle = '#a8883f'; c.beginPath(); c.arc(x0 + sw / 2, y0 + sw * 0.45, sw * 0.28, 0, 7); c.fill();
    c.fillStyle = '#6e5a2a'; c.font = '700 ' + (ch * 0.2) + 'px ' + FUENTE;
    c.textAlign = 'left'; c.textBaseline = 'middle';
    c.fillText('GOBIERNO DEL', x0 + sw + 30, ch * 0.36);
    c.fillText('ESTADO DE MÉXICO', x0 + sw + 30, ch * 0.64);
  }, XF + 2.7);

  // ---------- Letra F al frente, en la parte superior (esquina derecha) ----------
  (function letraF() {
    const S = 4, vF = 54, zc = zTecho -2.9+ S / 2;
    box(g, 2.4, S, S, XF + 1.4, -vF, zc, C(236, 238, 242), { edge: 0x9aa0aa, edgeOpacity: .7 });
    rotulo(vF, zc, S - 0.8, S - 0.8, (c, cw, ch) => {
      c.fillStyle = '#f2f4f7'; c.fillRect(0, 0, cw, ch);
      c.fillStyle = '#8f9bb5';
      for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
        if (i + j < 3) continue;
        c.beginPath(); c.arc(cw * 0.66 + i * 36, 40 + j * 36, 8, 0, 7); c.fill();
        c.beginPath(); c.arc(40 + (3 - i) * 36, ch - 40 - j * 36, 8, 0, 7); c.fill();
      }
      c.fillStyle = '#1a3fa8'; c.font = '900 380px ' + FUENTE;
      c.textAlign = 'center'; c.textBaseline = 'middle';
      c.fillText('F', cw * 0.5, ch * 0.54);
    }, XF + 2.75, 512);
  })();

  // ---------- Patio de concreto al frente ----------
  const X0P = 26, X1P = 46;                              // termina antes de la banqueta del bulevar
  box(g, X1P - X0P, L + 4, 0.5, (X0P + X1P) / 2, 0, 0.25, concreto, { noShadow: true });
  (function juntasPatio() {
    const sg = [];
    for (let y = -L / 2 - 2; y <= L / 2 + 2.01; y += 13.4) sg.push(X0P, y, 0.52, X1P, y, 0.52);
    sg.push((X0P + X1P) / 2, -L / 2 - 2, 0.52, (X0P + X1P) / 2, L / 2 + 2, 0.52);
    lines(g, sg, 0x8c8c86, 1);
  })();

  // Escalones amarillos de la entrada
  box(g, 3, 30, 0.9, XF + 5, 0, 0.5, amarillo, { noShadow: true });
  box(g, 2.4, 30, 0.7, XF + 7.6, 0, 0.45, amarillo, { noShadow: true });

  // Jardinera con arbustos junto a las alas
  [-1, 1].forEach(s => {
    box(g, 3.2, 38, 0.7, XF + 4.2, s * 40, 0.35, C(98, 132, 72), { noShadow: true });
    for (let y = 24; y <= 58; y += 6.5) {
      const arb = new THREE.Mesh(new THREE.IcosahedronGeometry(1.5 + (y % 3) * 0.3, 0),
        mat([C(88, 146, 70), C(112, 164, 78), C(70, 126, 64)][Math.floor(y) % 3]));
      arb.scale.z = 0.85;
      arb.position.set(XF + 4.2, s * y, 1.9);
      arb.castShadow = true;
      g.add(arb);
    }
  });

  // ---------- Palmera y cipreses al frente (como la foto 3) ----------
  function palma(x, y, alto, k) {
    const t = new THREE.Group();
    t.position.set(x, y, 0);
    g.add(t);
    box(t, 1.9, 1.9, alto, 0, 0, alto / 2, C(120, 92, 64));
    const bulbo = new THREE.Mesh(new THREE.SphereGeometry(1.8, 10, 8), mat(C(112, 86, 58)));
    bulbo.position.z = alto; bulbo.scale.z = 1.2; t.add(bulbo);
    for (let i = 0; i < 14; i++) {
      const h = new THREE.Group();
      h.position.z = alto + 0.6;
      h.rotation.z = i * Math.PI * 2 / 14;
      t.add(h);
      const hoja = box(h, 9, 1.6, 0.3, 4.4, 0, 0.5, i % 2 ? C(70, 128, 60) : C(88, 144, 66), { noShadow: true });
      hoja.rotation.y = 0.3 + (i % 3) * 0.18;
    }
    balanceo.push({ g: t, fase: k });
  }
  function cipresF(x, y, alto, k) {
    const t = new THREE.Group();
    t.position.set(x, y, 0);
    g.add(t);
    box(t, 0.8, 0.8, 3, 0, 0, 1.5, C(96, 70, 50));
    const cg = new THREE.ConeGeometry(3, alto, 8); cg.rotateX(Math.PI / 2);
    const m = new THREE.Mesh(cg, mat(C(28 + k * 5, 90, 60)));
    m.position.z = alto / 2 + 2; m.castShadow = true; t.add(m);
    balanceo.push({ g: t, fase: k * 1.7 });
  }
  palma(XF + 14, 10, 11, 0.4);
  cipresF(XF + 14, 32, 34, 0);
  cipresF(XF + 14, -30, 27, 1);

  // Lámpara alta frente al edificio (coordenadas del mundo)
  lampara(FX - 2, FY + (XF + 22) * ESCALA, 0.5, 26);

  etiqueta('Edificio F', FX, FY, 64 * ESCALA, '#c07848');
})();

// =====================================================================
//  PASO PEATONAL FRENTE AL EDIFICIO K
//  Cruza las dos calzadas y el camellón, alineado con el camino del K.
//  Cambia PX para moverlo a lo largo de la calle.
// =====================================================================
(function pasoPeatonalK() {
  const PX = -64.6;                        // posición en x (centro del paso)
  const MITAD = 7;                         // medio ancho del paso (ancho total = 14)
  const Y_CALLE = 192.9;                   // orilla de la banqueta norte
  const S0 = 2 * glorietaY - Y_CALLE;      // orilla de la banqueta sur
  const blanco = C(238, 240, 236), azul = C(24, 70, 160);
  const amarillo = C(232, 180, 45), rayaB = C(232, 232, 226);
  const tono = C(168, 168, 162);

  // Quita cipreses, arbustos y lámparas del camellón que estorben
  world.children.filter(o => Math.abs(o.position.x - PX) < MITAD + 2 &&
                            Math.abs(o.position.y - glorietaY) < 8 &&
                            o.position.z > 0.5)
                .forEach(o => world.remove(o));

  // Reductor con franjas amarillas y blancas sobre cada calzada
  const perfil = [[-MITAD, 0.25], [-MITAD + 3, 1.15], [0, 1.15], [MITAD - 3, 1.15], [MITAD, 0.25]];
  [[198, 208], [216, 226]].forEach(([ya, yb]) => {
    const ancho = 1.25;
    for (let i = -2; ya + i * ancho < yb; i++) {
      const borde = extra => perfil.map(([dx, z]) => {
        const y = ya + i * ancho + extra + 1.6 * (1 - Math.abs(dx) / MITAD);
        return [PX + dx, Math.min(yb, Math.max(ya, y)), z];
      });
      addStrip(world, borde(0), borde(ancho), (i + 2) % 2 ? rayaB : amarillo, false);
    }
  });

  // Uniones de concreto con las banquetas (cubren la guarnición)
  [[Y_CALLE, 198], [226, S0]].forEach(([ya, yb]) =>
    box(world, MITAD + 1, yb - ya, 0.9, PX, (ya + yb) / 2, 0.75, tono, { noShadow: true }));

  // Cruce del camellón: losa oscura con rampas pintadas en los extremos
  box(world, 10, 10, 0.5, PX, glorietaY, 0.95, C(58, 62, 70), { noShadow: true });
  [-1, 1].forEach(s => {
    const y0 = glorietaY + s * 4.2;
    for (let i = 0; i < 3; i++)
      box(world, 10, 0.7, 0.12, PX, y0 + s * i * 1.0 * -1, 1.25, i % 2 ? rayaB : amarillo, { noShadow: true });
  });

    // Botes de basura azules con marco blanco, girados 90° (a lo largo del cruce)
  const botes = new THREE.Group();
  botes.position.set(PX, glorietaY, 0);
  botes.rotation.z = Math.PI / 2;          // 90° = vertical / en dirección del peatón
  world.add(botes);

  [-2.4, 2.4].forEach(dx => box(botes, 0.3, 0.3, 8, dx, 0, 5.2, blanco));
  box(botes, 5.1, 0.3, 0.3, 0, 0, 9.2, blanco);
  [-1.15, 1.15].forEach(dx => {
    box(botes, 1.9, 1.7, 3.6, dx, 0, 3.4, azul, { edge: 0x10264f });
    box(botes, 1.7, 0.25, 1.4, dx, 0, 8.2, blanco, { edge: 0x8a2a2a });
  });
})();



// =====================================================================
//  PASILLO ANCHO JUNTO AL EDIFICIO E + ESTACIONAMIENTO
//  (la forma marcada en rojo de la foto satelital)
//
//  · El pasillo corre por el lado oeste del E, ahora de 33 de ancho
//    (antes 17.5), y llega desde la banqueta del bulevar hasta el camino
//    en "L". Tiene 2 jardineras con bancas (como en las fotos).
//  · El estacionamiento queda al oeste del pasillo, con la forma del
//    dibujo rojo: abierto hacia la calle, lado oeste inclinado y un
//    escalón en la orilla sur. Concreto estampado, rayas amarillas,
//    cajón azul, flechas y guarniciones amarillas.
//
//  Para moverlo o cambiarlo: P_X0 / P_X1 (ancho del pasillo),
//  POLIGONO (forma del estacionamiento), JARDINERAS (posición).
// =====================================================================
(function pasilloYEstacionamientoE() {
  // ---------- Medidas ----------
  const Y_N = 250.1, Y_S = 385.5;      // de la banqueta del bulevar al camino en "L"
  const P_X0 = -40, P_X1 = -7;         // pasillo: ancho 33 (antes 17.5)
  const ZP = 0.7;                      // altura de la banqueta
  const ZL = 0.4;                      // altura del estacionamiento
  const ENT0 = -123, ENT1 = -87;       // entrada desde el bulevar
  const AZUL_X0 = -58, AZUL_X1 = -45, AZUL_Y0 = 270.7, AZUL_Y1 = 281.3;  // cajón azul

  // Forma marcada en rojo (x, y del mapa)
  const POLIGONO = [
    [-213, Y_N], [P_X0 - 1, Y_N],        // orilla norte (junto al bulevar)
    [P_X0 - 1, 296], [-87, 296],           // pegado al pasillo y escalón
    [-87, 316], [-100, 322],               // lado sur (escalón)
    [-213, 322]                            // el estacionamiento se extiende al oeste
  ];
  const JARDINERAS = [[-24, 282, 'redondo'], [-24, 331, 'conifera']];

  // ---------- Colores y números "al azar" repetibles ----------
  const blanco = C(240, 241, 236), azul = C(24, 70, 160), gris = C(150, 156, 164);
  const cJunta = C(128, 129, 124);
  const tonosLosa = [C(192, 191, 184), C(184, 183, 176), C(198, 197, 190)];
  let sem = 11;
  const rnd = () => {
    sem |= 0; sem = sem + 0x6D2B79F5 | 0;
    let t = Math.imul(sem ^ sem >>> 15, 1 | sem);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 4294967296;
  };

  // =================== 1) PASILLO ===================
  (function pasillo() {
    const w = P_X1 - P_X0, d = Y_S - Y_N, cx = (P_X0 + P_X1) / 2, cy = (Y_N + Y_S) / 2;
    box(world, w, d, ZP - 0.04, cx, cy, (ZP - 0.04) / 2, cJunta, { noShadow: true });
    const nC = 3, nF = Math.round(d / 11.3), pC = w / nC, pF = d / nF;
    for (let i = 0; i < nC; i++) for (let j = 0; j < nF; j++) {
      box(world, pC - 0.3, pF - 0.3, ZP, P_X0 + pC * (i + 0.5), Y_N + pF * (j + 0.5), ZP / 2,
          tonosLosa[(i + j * 2) % 3], { noShadow: true });
    }
    // manchas de desgaste, como en las fotos
    const mancha = C(182, 181, 174);
    for (let k = 0; k < 34; k++) {
      box(world, 2 + rnd() * 6, 1.5 + rnd() * 4, 0.03, P_X0 + 2 + rnd() * (w - 4), Y_N + 3 + rnd() * (d - 6),
          ZP + 0.015, mancha, { noShadow: true, rot: (rnd() - 0.5) * 0.12 });
    }

    // Guarnición amarilla del lado del estacionamiento (con hueco para la rampa del cajón azul)
    const curva = (y0, y1) => box(world, 1.2, y1 - y0, 0.9, P_X0 - 0.6, (y0 + y1) / 2, 0.45, cAmarillo);
    curva(Y_N, AZUL_Y0 - 1.5);
    curva(AZUL_Y1 + 1.5, 296);
    // rampa para silla de ruedas: del pasillo al cajón azul
    const rampa = [[P_X0, AZUL_Y0 - 1.5, ZP], [AZUL_X1 + 0.5, AZUL_Y0 - 1.5, ZL + 0.03]];
    const rampaB = [[P_X0, AZUL_Y1 + 1.5, ZP], [AZUL_X1 + 0.5, AZUL_Y1 + 1.5, ZL + 0.03]];
    addStrip(world, rampa, rampaB, tonosLosa[0], false);
    [AZUL_Y0 - 1.5, AZUL_Y1 + 1.5].forEach(y => box(world, 5, 0.3, 0.9, (P_X0 + AZUL_X1) / 2 - 0.2, y, 0.45, cAmarillo));
  })();

  // =================== 2) ESTACIONAMIENTO ===================
  const dentro = (x, y, p) => {                       // punto dentro del polígono
    let c = false;
    for (let i = 0, j = p.length - 1; i < p.length; j = i++) {
      const a = p[i], b = p[j];
      if ((a[1] > y) !== (b[1] > y) && x < (b[0] - a[0]) * (y - a[1]) / (b[1] - a[1]) + a[0]) c = !c;
    }
    return c;
  };

  // Concreto estampado (piedras agrietadas) y juntas de losas
  function texturaConcretoEstampado() {
    const N = 256, S = 34;
    const cv = document.createElement('canvas');
    cv.width = cv.height = N;
    const g = cv.getContext('2d'), img = g.createImageData(N, N);
    const pts = [];
    for (let i = 0; i < S; i++) pts.push([rnd() * N, rnd() * N, rnd()]);
    for (let y = 0; y < N; y++) for (let x = 0; x < N; x++) {
      let d1 = 1e9, d2 = 1e9, k = 0;
      for (let j = 0; j < S; j++) for (let ox = -1; ox <= 1; ox++) for (let oy = -1; oy <= 1; oy++) {
        const dx = pts[j][0] + ox * N - x, dy = pts[j][1] + oy * N - y, d = dx * dx + dy * dy;
        if (d < d1) { d2 = d1; d1 = d; k = j; } else if (d < d2) d2 = d;
      }
      const t = Math.min(1, (Math.sqrt(d2) - Math.sqrt(d1)) / 3.2);
      const v = (146 + (pts[k][2] - 0.5) * 14 + (rnd() - 0.5) * 5) * (0.6 + 0.4 * t);
      const o = (y * N + x) * 4;
      img.data[o] = v; img.data[o + 1] = v; img.data[o + 2] = v * 0.97; img.data[o + 3] = 255;
    }
    g.putImageData(img, 0, 0);
    g.fillStyle = 'rgb(78,78,76)';                    // juntas de las losas grandes (cada 15)
    g.fillRect(0, 0, N, 3); g.fillRect(0, N / 2, N, 3);
    g.fillRect(0, 0, 3, N); g.fillRect(N / 2, 0, 3, N);
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping;
    t.repeat.set(1 / 24, 1 / 24);                     // una repetición = 24 unidades
    t.anisotropy = 4;
    return t;
  }
  const suelo = new THREE.Mesh(
    new THREE.ShapeGeometry(new THREE.Shape(POLIGONO.map(p => new THREE.Vector2(p[0], p[1])))),
    new THREE.MeshLambertMaterial({ map: texturaConcretoEstampado(), side: THREE.DoubleSide }));
  suelo.position.z = ZL;
  suelo.receiveShadow = true;
  world.add(suelo);

  // Guarniciones amarillas en toda la orilla (menos el lado del pasillo y la entrada)
  const rayaAmarilla = [];
  function cintaRecta(arr, x0, y0, x1, y1, ancho, z) {      // una raya plana (dos triángulos)
    const L = Math.hypot(x1 - x0, y1 - y0), nx = -(y1 - y0) / L * ancho / 2, ny = (x1 - x0) / L * ancho / 2;
    arr.push(x0 + nx, y0 + ny, z, x0 - nx, y0 - ny, z, x1 - nx, y1 - ny, z,
             x0 + nx, y0 + ny, z, x1 - nx, y1 - ny, z, x1 + nx, y1 + ny, z);
  }
  function mallaPlana(arr, color) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(arr, 3));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(color));
    m.receiveShadow = true;
    world.add(m);
  }
  function guarnicion(x0, y0, x1, y1) {
    const L = Math.hypot(x1 - x0, y1 - y0);
    box(world, L + 1.2, 1.2, 0.9, (x0 + x1) / 2, (y0 + y1) / 2, 0.45, cAmarillo, { rot: Math.atan2(y1 - y0, x1 - x0) });
  }
  const P = POLIGONO;
  guarnicion(P[0][0], P[0][1] + 0.6, ENT0, P[0][1] + 0.6);          // norte, hasta la entrada
  guarnicion(ENT1, P[0][1] + 0.6, P[1][0], P[1][1] + 0.6);          // norte, después de la entrada
  for (let i = 3; i < P.length; i++) guarnicion(P[i - 1][0], P[i - 1][1], P[i][0], P[i][1]);
  guarnicion(P[P.length - 1][0], P[P.length - 1][1], P[0][0], P[0][1]);   // lado oeste inclinado
  guarnicion(P[2][0], P[2][1], P[3][0], P[3][1]);                   // escalón: borde sur del cuello

  // Entrada con rampa sobre la banqueta del bulevar
  addStrip(world,
    [[ENT0, Y_N, ZL + 0.02], [ENT0, Y_N - 3.6, 1.15], [ENT0, 231.4, 1.15], [ENT0, 228, 0.3]],
    [[ENT1, Y_N, ZL + 0.02], [ENT1, Y_N - 3.6, 1.15], [ENT1, 231.4, 1.15], [ENT1, 228, 0.3]],
    C(148, 148, 142), false);

  // Cajones: filas con rayas amarillas
  const ANCHO = 3.2, XE = P_X0 - 1.2;                // los cajones se miden desde la guarnición del pasillo
  const filas = [
    { y0: 251.4, y1: 257.6, entrada: true },         // junto a la banqueta del bulevar
    { y0: 269.7, y1: 275.9 }, { y0: 275.9, y1: 282.1 },   // doble fila (espalda con espalda)
    { y0: 294.1, y1: 300.3 }, { y0: 300.3, y1: 306.5 },   // doble fila del fondo
    { y0: 315.1, y1: 321.3 }                               // fila pegada a la orilla sur
  ];
  const autosColor = [C(200, 40, 44), C(110, 116, 126), C(236, 236, 238), C(28, 32, 40),
                      C(40, 80, 160), C(150, 154, 160), C(190, 60, 50), C(90, 100, 112),
                      C(236, 236, 238), C(120, 180, 60)];
  const vidrio = C(44, 54, 68), bajos = C(30, 32, 38);
  function auto(x, y, col, camioneta) {              // largo en y (hacia el fondo del cajón)
    const L = camioneta ? 5.2 : 4.6, H = camioneta ? 1.3 : 0.8;
    box(world, 1.9, L - 0.4, 0.45, x, y, ZL + 0.225, bajos, { noShadow: true });
    box(world, 2.0, L, H, x, y, ZL + 0.45 + H / 2, col);
    box(world, 1.7, L * 0.5, 0.7, x, y - 0.1, ZL + 0.45 + H + 0.35, vidrio);
  }
  filas.forEach(f => {
    for (let i = 0; i < 60; i++) {
      const xa = XE - (i + 1) * ANCHO, xb = xa + ANCHO;
      if (f.entrada && xb > ENT0 - 1.5 && xa < ENT1 + 1.5) continue;       // no tapar la entrada
      if (xb > AZUL_X0 - 0.5 && xa < P_X0 && f.y1 > AZUL_Y0 - 2 && f.y0 < AZUL_Y1 + 2) continue;  // cajón azul y rampa
      const m = 0.4;
      if (![[xa + m, f.y0 + m], [xb - m, f.y0 + m], [xa + m, f.y1 - m], [xb - m, f.y1 - m]]
            .every(q => dentro(q[0], q[1], POLIGONO))) continue;
      cintaRecta(rayaAmarilla, xa, f.y0, xa, f.y1, 0.35, ZL + 0.12);
      cintaRecta(rayaAmarilla, xb, f.y0, xb, f.y1, 0.35, ZL + 0.12);
      if (rnd() < 0.36) auto((xa + xb) / 2 + (rnd() - 0.5) * 0.3, (f.y0 + f.y1) / 2 + (rnd() - 0.5) * 0.4,
                             autosColor[Math.floor(rnd() * autosColor.length)], rnd() < 0.3);
    }
  });
  mallaPlana(rayaAmarilla, C(232, 180, 45));

  // Cajón azul para personas con discapacidad (con el símbolo)
  (function () {
    const cv = document.createElement('canvas');
    cv.width = cv.height = 128;
    const g = cv.getContext('2d');
    g.fillStyle = '#1e78d6'; g.fillRect(0, 0, 128, 128);
    g.strokeStyle = g.fillStyle = '#ffffff'; g.lineWidth = 9; g.lineCap = 'round'; g.lineJoin = 'round';
    g.beginPath(); g.arc(48, 24, 9, 0, 7); g.fill();                                   // cabeza
    g.beginPath(); g.moveTo(48, 40); g.lineTo(48, 74); g.lineTo(80, 74); g.lineTo(92, 102); g.stroke();   // cuerpo y pierna
    g.beginPath(); g.moveTo(48, 54); g.lineTo(74, 54); g.stroke();                       // brazo
    g.beginPath(); g.arc(50, 80, 28, 0.12 * Math.PI, 1.72 * Math.PI, false); g.stroke();   // rueda
    const m = new THREE.Mesh(new THREE.PlaneGeometry(AZUL_X1 - AZUL_X0, AZUL_Y1 - AZUL_Y0),
      new THREE.MeshLambertMaterial({ map: new THREE.CanvasTexture(cv), side: THREE.DoubleSide }));
    m.position.set((AZUL_X0 + AZUL_X1) / 2, (AZUL_Y0 + AZUL_Y1) / 2, ZL + 0.1);
    m.receiveShadow = true;
    world.add(m);
    const cx = (AZUL_X0 + AZUL_X1) / 2, cy = (AZUL_Y0 + AZUL_Y1) / 2, a = [];
    [[AZUL_X0, AZUL_Y0, AZUL_X1, AZUL_Y0], [AZUL_X0, AZUL_Y1, AZUL_X1, AZUL_Y1], [AZUL_X0, AZUL_Y0, AZUL_X0, AZUL_Y1]]
      .forEach(s => cintaRecta(a, s[0], s[1], s[2], s[3], 0.4, ZL + 0.13));
    mallaPlana(a, C(232, 180, 45));
  })();

  // Flechas blancas pintadas en los pasillos de circulación
  (function () {
    const forma = [[-0.45, -2.2], [0.45, -2.2], [0.45, 0.4], [1.5, 0.4], [0, 2.4], [-1.5, 0.4], [-0.45, 0.4]];
    function flecha(x, y, ang) {                      // ang: 0 = hacia +x
      const s = new THREE.Shape(forma.map(p => {
        const u = p[1], v = -p[0];                    // la punta apunta a +x
        return new THREE.Vector2(x + u * Math.cos(ang) - v * Math.sin(ang), y + u * Math.sin(ang) + v * Math.cos(ang));
      }));
      const m = new THREE.Mesh(new THREE.ShapeGeometry(s), mat(C(236, 238, 232)));
      m.position.z = ZL + 0.14;
      m.receiveShadow = true;
      world.add(m);
    }
    flecha(-62, 263.6, Math.PI);       // hacia el oeste
    flecha(-72, 263.6, Math.PI);
    flecha(-105, 262.5, Math.PI / 2);  // hacia el sur (justo en la entrada)
    flecha(-66, 288.1, 0);             // hacia el este
    flecha(-112, 288.1, 0);
    [-145, -180].forEach(x => { flecha(x, 263.6, Math.PI); flecha(x, 288.1, 0); });   // zona oeste
    [-110, -145, -180].forEach(x => flecha(x, 310.8, Math.PI));
  })();

  // Cipreses en la orilla (como en las fotos) y lámparas
  (function () {
    const mx = P.reduce((s, p) => s + p[0], 0) / P.length, my = P.reduce((s, p) => s + p[1], 0) / P.length;
    for (let i = 5; i < P.length + 1; i++) {      // (sin el borde del camino pavimentado)
      const a = P[i - 1], b = P[i % P.length], L = Math.hypot(b[0] - a[0], b[1] - a[1]);
      const n = Math.max(1, Math.floor(L / 13));
      for (let k = 0; k < n; k++) {
        const t = (k + 0.5) / n, x = a[0] + (b[0] - a[0]) * t, y = a[1] + (b[1] - a[1]) * t;
        const dx = x - mx, dy = y - my, l = Math.hypot(dx, dy);
        if (y > 321 && x < -178) continue;                    // ahí está el camino morado
        cipres(x + dx / l * 3.2, y + dy / l * 3.2, 0, 0.58 + rnd() * 0.12);
      }
    }
    [[-72, 276], [-112, 276], [-72, 263.6], [-150, 276], [-190, 276], [-150, 300], [-190, 300], [-130, 311]].forEach(p => lampara(p[0], p[1], ZL, 10));
  })();

  etiqueta('Estacionamiento', -125, 285, 24, '#6b7280');

  // =================== 3) JARDINERAS CON BANCAS EN EL PASILLO ===================
  function jardinera(px, py, arbol) {
    const g = new THREE.Group();
    g.position.set(px, py, ZP);
    world.add(g);
    const alto = 3.4, S0 = 6, S1 = 9;
    // cuerpo blanco que se abre hacia arriba, con borde azul
    const geo = new THREE.CylinderGeometry(S1 * Math.SQRT1_2, S0 * Math.SQRT1_2, alto, 4);
    geo.rotateY(Math.PI / 4); geo.rotateX(Math.PI / 2);
    const cuerpo = new THREE.Mesh(geo, mat(blanco));
    cuerpo.position.z = alto / 2; cuerpo.castShadow = true; cuerpo.receiveShadow = true;
    cuerpo.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo), new THREE.LineBasicMaterial({ color: 0x9a9a92, transparent: true, opacity: 0.5 })));
    g.add(cuerpo);
    [[0, -S1 / 2, S1 + 0.6, 0.6], [0, S1 / 2, S1 + 0.6, 0.6]].forEach(r => box(g, r[2], r[3], 0.45, r[0], r[1], alto + 0.1, azul));
    [[-S1 / 2, 0], [S1 / 2, 0]].forEach(r => box(g, 0.6, S1 - 0.6, 0.45, r[0], r[1], alto + 0.1, azul));
    box(g, S1 - 0.8, S1 - 0.8, 0.2, 0, 0, alto + 0.2, C(86, 66, 48), { noShadow: true });      // tierra
    // dos bancas azules a los lados
    // bancas a TODO el alrededor (4 lados)
    [-1, 1].forEach(s => {
      box(g, 2.6, S1 + 0.4, 1.4, s * 5.0, 0, 0.7, blanco);                 // lados en x
      box(g, 3.0, S1 + 0.8, 0.3, s * 5.0, 0, 1.55, azul);
      box(g, S1 - 1.6, 2.6, 1.4, 0, s * 5.0, 0.7, blanco);                 // lados en y
      box(g, S1 - 1.2, 3.0, 0.3, 0, s * 5.0, 1.55, azul);
    });
    // seto bajo y árbol
    for (let i = 0; i < 6; i++) {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(1.4, 0), mat(C(60, 110, 48)));
      m.position.set(-2.6 + i * 1.05, (i % 2 ? 1 : -1) * 2.6, alto + 1.0);
      m.scale.z = 0.8; m.castShadow = true;
      g.add(m);
    }
    if (arbol === 'conifera') {
      box(g, 1.2, 1.2, 5, 0, 0, alto + 2.5, C(98, 76, 56));
      [[5, 5.6, 7], [9, 4.6, 6.5], [13, 3.5, 6], [17, 2.3, 5]].forEach((c, i) =>
        cono(g, alto + c[0] - 2, c[1], c[2], i % 2 ? C(36, 92, 58) : C(28, 78, 50)));
    } else {
      const TAM = 3;                                  // el árbol mide 3 veces lo de antes
      const ar = new THREE.Group();
      ar.position.z = alto;
      ar.scale.set(TAM, TAM, TAM);
      g.add(ar);
      box(ar, 1.1, 1.1, 7, 0, 0, 3.5, C(104, 82, 58));
      [[0, 0, 11.5, 4.6], [-2.6, 1.2, 9.6, 3.4], [2.6, -1.2, 10, 3.6], [0.6, 2.4, 13, 3]].forEach((c, i) => {
        const m = new THREE.Mesh(new THREE.IcosahedronGeometry(c[3], 1), mat(i % 2 ? C(86, 138, 62) : C(104, 152, 66)));
        m.position.set(c[0], c[1], c[2]); m.scale.z = 0.85; m.castShadow = true; m.receiveShadow = true;
        ar.add(m);
      });
    }
  }
  JARDINERAS.forEach(j => jardinera(j[0], j[1], j[2]));

  // =================== 4) CAMINOS PAVIMENTADOS (como el camino en "L") Y ARBOLEDA ===================
  //  MORADO: camino al oeste.   AZUL: camino entre el estacionamiento y el pasillo.
  //  VERDE: arboleda entre los dos.
  const caminos = [
    { x0: -227, x1: -180, y0: 322, y1: Y_S, z: 1.0 },       // morado (a la altura del camino en "L")
    { x0: -86,  x1: P_X0, y0: 296.6, y1: Y_S, z: ZP }       // azul (a la altura del pasillo)
  ];
  caminos.forEach(c => {
    const w = c.x1 - c.x0, d = c.y1 - c.y0;
    box(world, w, d, c.z - 0.2, (c.x0 + c.x1) / 2, (c.y0 + c.y1) / 2, (c.z - 0.2) / 2, cJunta, { noShadow: true });
    const nx = Math.max(1, Math.round(w / 14)), ny = Math.max(1, Math.round(d / 14)), px = w / nx, py = d / ny;
    for (let i = 0; i < nx; i++) for (let j = 0; j < ny; j++)
      box(world, px - 0.3, py - 0.3, c.z, c.x0 + px * (i + 0.5), c.y0 + py * (j + 0.5), c.z / 2,
          tonosLosa[(i + j) % 3], { noShadow: true });
  });

  (function arboleda() {
    const X0 = -176, X1 = -98, Y0 = 336, Y1 = 381, sep = 12;
    const puestos = [];
    for (let intento = 0; intento < 400 && puestos.length < 26; intento++) {
      const x = X0 + rnd() * (X1 - X0), y = Y0 + rnd() * (Y1 - Y0);
      if (puestos.every(q => Math.hypot(q[0] - x, q[1] - y) > sep)) puestos.push([x, y]);
    }
    puestos.forEach((q, k) => {
      if (k % 3 === 1) {                                         // árbol de copa redonda
        const r = 3.6 + rnd() * 1.2, g = new THREE.Group();
        g.position.set(q[0], q[1], 0);
        world.add(g);
        box(g, 1.1, 1.1, 6, 0, 0, 3, C(104, 82, 58));
        [[0, 0, 8.6, r], [-r * 0.5, r * 0.3, 7.4, r * 0.7], [r * 0.5, -r * 0.3, 7.8, r * 0.75]].forEach((c, i) => {
          const m = new THREE.Mesh(new THREE.IcosahedronGeometry(c[3], 1), mat(i ? C(92, 146, 66) : C(76, 130, 58)));
          m.position.set(c[0], c[1], c[2]); m.scale.z = 0.85; m.castShadow = true; m.receiveShadow = true;
          g.add(m);
        });
        balanceo.push({ g: g, fase: rnd() * 6.28 });
      } else {
        arbol(q[0], q[1], 4 + rnd() * 1.4, [0, 2, 3][k % 3] + 4 * k);   // pino (nunca copa de color)
      }
    });
  })();

  // =================== 5) CAMINO DE ADOQUÍN HASTA LA CARRETERA (con escalones y rampas) ===================
  //  Sale del camino en "L" hacia el sur y se detiene donde topa con la carretera del lado oeste.
  //  W = ancho del camino · ZB = altura del adoquín · PUNTOS = por dónde pasa el centro (el
  //  final se recorta solo contra la carretera).
  (function caminoAdoquin() {
    const W = 44, ZB = 0.55, D_FIN = 14.6;           // D_FIN: distancia a la carretera donde se detiene
    const PUNTOS = [[-204, 420.5], [-204, 765]];
    //const PUNTOS = [[-204, 420.5], [-208, 450], [-214, 500], [-219, 563], [-220, 632], [-222, 680], [-214, 722], [-205, 765]];
    const ruta = rutaCarreteraOeste;
    const dRuta = (x, y) => { let m = 1e9; for (let i = 0; i < ruta.length; i++) { const d = Math.hypot(ruta[i][0] - x, ruta[i][1] - y); if (d < m) m = d; } return m; };
    const curva = new THREE.CatmullRomCurve3(PUNTOS.map(p => new THREE.Vector3(p[0], p[1], 0)), false, 'centripetal');
    const c = curva.getSpacedPoints(180).map(v => [v.x, v.y]);
    const Lz = [], Rz = [];
    c.forEach((p, i) => { const n = normalEn(c, i); Lz.push([p[0] + n[0] * W / 2, p[1] + n[1] * W / 2]); Rz.push([p[0] - n[0] * W / 2, p[1] - n[1] * W / 2]); });
    const fin = E => { for (let i = 0; i < E.length; i++) if (ruta.length && dRuta(E[i][0], E[i][1]) < D_FIN) return i; return E.length; };
    const iL = fin(Lz), iR = fin(Rz), iC = Math.min(iL, iR);

    // Adoquín rojizo
    const cv = document.createElement('canvas');
    cv.width = cv.height = 128;
    const g2 = cv.getContext('2d');
    g2.fillStyle = 'rgb(112,100,96)'; g2.fillRect(0, 0, 128, 128);
    for (let r = 0; r < 16; r++) for (let q = -1; q < 8; q++) {
      const t = 0.5 + rnd() * 0.5, x = q * 16 + (r % 2) * 8;
      g2.fillStyle = `rgb(${Math.round(150 * t + 40)},${Math.round(98 * t + 36)},${Math.round(88 * t + 32)})`;
      g2.fillRect(x + 1, r * 8 + 1, 14, 6);
    }
    const tex = new THREE.CanvasTexture(cv);
    tex.wrapS = tex.wrapT = THREE.RepeatWrapping; tex.repeat.set(1 / 12, 1 / 12); tex.anisotropy = 4;
    const poli = Lz.slice(0, iL).concat(Rz.slice(0, iR).reverse());
    const piso = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(poli.map(p => new THREE.Vector2(p[0], p[1])))),
      new THREE.MeshLambertMaterial({ map: tex, side: THREE.DoubleSide }));
    piso.position.z = ZB; piso.receiveShadow = true;
    world.add(piso);

    // Bordes de concreto a los lados
    const borde = (E, k) => {
      const a = E.slice(0, k).map((p, i) => { const n = normalEn(c, i), s = p === E[i] && E === Lz ? 1 : -1; return [p[0] + n[0] * s * 0.9, p[1] + n[1] * s * 0.9, ZB + 0.12]; });
      addStrip(world, E.slice(0, k).map(p => [p[0], p[1], ZB + 0.12]), a, C(190, 189, 182), false);
    };
    borde(Lz, iL); borde(Rz, iR);

    // Unión con el camino en "L": rampa al centro y raya amarilla en la orilla
    const yL = 420.5, cx0 = PUNTOS[0][0];
    [[-1, W / 2 - 5], [1, W / 2 - 5]].forEach(([sg, len]) =>
      box(world, len, 0.8, 0.14, cx0 + sg * (5 + len / 2), yL - 0.4, 1.07, cAmarillo));
    addStrip(world, [[cx0 - 5, yL, 1.0], [cx0 - 5, yL + 8, ZB + 0.04]], [[cx0 + 5, yL, 1.0], [cx0 + 5, yL + 8, ZB + 0.04]], C(184, 183, 176), false);
    [-5, 5].forEach(x => addStrip(world, [[cx0 + x, yL, 1.0], [cx0 + x, yL + 8, ZB + 0.04]], [[cx0 + x, yL, 0], [cx0 + x, yL + 8, 0]], C(150, 150, 144), false));

    // Distancia acumulada y marco local en cada punto del camino
    const sAcum = [0];
    for (let i = 1; i < c.length; i++) sAcum.push(sAcum[i - 1] + Math.hypot(c[i][0] - c[i - 1][0], c[i][1] - c[i - 1][1]));
    const idxEn = s => { let i = 0; while (i < iC - 1 && sAcum[i] < s) i++; return i; };

    // Tramos de escalones (suben, plataforma, bajan) y una rampa en un lado
    const concreto = C(178, 174, 166), RW = 8, TL = 3, PL = 9, PASO = 0.35;
    function escalones(i0) {
      const i1 = Math.min(i0 + 1, c.length - 1), a = Math.atan2(c[i1][1] - c[i0][1], c[i1][0] - c[i0][0]);
      const g = new THREE.Group();
      g.position.set(c[i0][0], c[i0][1], ZB);
      g.rotation.z = a;
      world.add(g);
      const Wt = W - RW, yc = -W / 2 + Wt / 2, mitad = 3 * TL + PL / 2;
      const alturas = [];
      for (let k = 0; k < 3; k++) alturas.push({ x0: -mitad + k * TL, x1: -mitad + (k + 1) * TL, h: (k + 1) * PASO, borde: -mitad + k * TL });
      alturas.push({ x0: -PL / 2, x1: PL / 2, h: 3 * PASO, borde: null });
      for (let k = 0; k < 3; k++) alturas.push({ x0: PL / 2 + k * TL, x1: PL / 2 + (k + 1) * TL, h: (3 - k - 1) * PASO, borde: PL / 2 + (k + 1) * TL });
      alturas.forEach(t => {
        if (t.h <= 0) return;
        box(g, t.x1 - t.x0, Wt, t.h, (t.x0 + t.x1) / 2, yc, t.h / 2, concreto, { edge: 0x6f6e68, edgeOpacity: 0.5 });
        if (t.borde !== null) box(g, 0.7, Wt, 0.12, t.borde + (t.borde < 0 ? 0.35 : -0.35), yc, t.h + 0.06, cAmarillo);
      });
      // la rampa (del lado derecho)
      const y0 = W / 2 - RW, y1 = W / 2, X = [-mitad, -PL / 2, PL / 2, mitad], Zr = [0, 3 * PASO, 3 * PASO, 0];
      addStrip(g, X.map((x, k) => [x, y0, Zr[k]]), X.map((x, k) => [x, y1, Zr[k]]), concreto, false);
      [y0, y1].forEach(y => addStrip(g, X.map((x, k) => [x, y, Zr[k]]), X.map(x => [x, y, 0]), C(150, 150, 144), false));
      [y0, y1].forEach(y => box(g, mitad * 2, 0.3, 0.12, 0, y, 3 * PASO + 0.06, cAmarillo, { noShadow: true }).scale.x = 0.0001);
      box(g, PL, 0.5, 0.12, 0, y0, 3 * PASO + 0.06, cAmarillo);          // raya entre escalones y rampa
    }
const N_ESCALONES = 5;   // cuántas rampas con escalones quieres
// El tramo con escalones que caía justo frente al caminito del Edificio B se quita y se recorre más adelante (al sur)
    const LIBRE_Y0 = B_POS.y + 40, LIBRE_Y1 = B_POS.y + 112, MEDIA = 3 * TL + PL / 2;   // franja ocupada por el caminito + medio tramo
    const choca = i => c[i][1] + MEDIA > LIBRE_Y0 && c[i][1] - MEDIA < LIBRE_Y1;
    const usados = [];
    for (let k = 0; k < N_ESCALONES; k++) {
      const i = idxEn(sAcum[iC - 1] * (k + 1) / (N_ESCALONES + 1));
      if (choca(i)) continue;
      usados.push(c[i][1]); escalones(i);
    }
    let iN = 0; while (iN < iC - 1 && c[iN][1] < LIBRE_Y1 + MEDIA + 4) iN++;       // primer punto libre justo después del caminito
    if (!usados.some(y => Math.abs(y - c[iN][1]) < 2 * MEDIA)) escalones(iN);

    // Arbustos cuadrados podados a los lados y lámparas
    function setoCuadrado(x, y, largo, ancho, alto, ang) {
      const verde = C(52, 108, 46), verdeClaro = C(74, 130, 58);
      const borde = { rot: ang, edge: 0x1f4a24, edgeOpacity: .55 };
      box(world, largo, ancho, alto, x, y, alto / 2, verde, borde);                                    // cuerpo
      box(world, largo * 0.95, ancho * 0.9, 0.8, x, y, alto + 0.4, verdeClaro, { rot: ang });         // tapa
    }
    for (let s = 35, k = 0; s < sAcum[iC - 1] - 25; s += 48, k++) {
      const i = idxEn(s), nv = normalEn(c, i), lado = k % 2 ? 1 : -1, d = W / 2 + 6;
      const j = Math.min(i + 1, c.length - 1), ang = Math.atan2(c[j][1] - c[i][1], c[j][0] - c[i][0]);
      setoCuadrado(c[i][0] + nv[0] * lado * d, c[i][1] + nv[1] * lado * d, 16, 6, 10, ang);
      if (k % 3 === 0) { const j = idxEn(s + 24), nj = normalEn(c, j); lampara(c[j][0] - nj[0] * lado * (W / 2 + 4), c[j][1] - nj[1] * lado * (W / 2 + 4), 0, 10); }
    }
  })();

  // =================== 6) CAMINO DE TIERRITA (a un lado del edificio E, de la banqueta al camino en "L") ===================
  //  PUNTOS_TIERRA = por dónde pasa (x, y del mapa) · ANCHO_TIERRA = ancho del camino
  (function caminoTierrita() {
    const ANCHO_TIERRA = 6;
    const PUNTOS_TIERRA = [[126, Y_N], [124, 285], [118, 322], [100, 347], [92, 365], [92, Y_S]];   // curvas suaves (mueve las x para más o menos curva)
    const curva = new THREE.CatmullRomCurve3(PUNTOS_TIERRA.map(p => new THREE.Vector3(p[0], p[1], 0)), false, 'centripetal');
    const c = curva.getSpacedPoints(120).map(v => [v.x, v.y]);
    cinta(c, ANCHO_TIERRA + 1.8, 0.3, cCuneta);      // orilla más oscura
    cinta(c, ANCHO_TIERRA, 0.45, cTierra);           // tierra clara
    // piedritas sueltas a los lados, para que no se vea liso
    for (let i = 4; i < c.length - 4; i += 3) {
      const n = normalEn(c, i), lado = rnd() < 0.5 ? -1 : 1, d = ANCHO_TIERRA / 2 + 0.6 + rnd() * 1.2;
      box(world, 0.5 + rnd() * 0.5, 0.5 + rnd() * 0.4, 0.35, c[i][0] + n[0] * lado * d, c[i][1] + n[1] * lado * d, 0.17,
          C(150 + rnd() * 30, 140 + rnd() * 25, 120 + rnd() * 20), { noShadow: true, rot: rnd() * 3 });
    }

    // ---------- Árboles en el pasto a los lados del camino ----------
    //  ZONA = área donde se plantan · LIBRES = rectángulos que se respetan (descanso, caseta con malla, edificio)
    const ZONA = { x0: 62, x1: 185, y0: 260, y1: 380 }, N_ARBOLES = 11, SEPARACION = 12;   // solo del lado del edificio E (oeste del camino)
    const LIBRES = [[62, 284, 98, 322], [58, 348, 98, 384], [0, 250, 62, 386]];
    const distCamino = (x, y) => { let m = 1e9; for (let i = 0; i < c.length; i++) m = Math.min(m, Math.hypot(c[i][0] - x, c[i][1] - y)); return m; };
    const puestos = [];
    for (let k = 0; k < 600 && puestos.length < N_ARBOLES; k++) {
      const x = ZONA.x0 + rnd() * (ZONA.x1 - ZONA.x0), y = ZONA.y0 + rnd() * (ZONA.y1 - ZONA.y0);
      if (distCamino(x, y) < 10) continue;
      let cm = c[0]; for (let i = 1; i < c.length; i++) if (Math.abs(c[i][1] - y) < Math.abs(cm[1] - y)) cm = c[i];
      if (x > cm[0]) continue;                                   // el lado este (derecha del camino) se queda sin árboles
      if (LIBRES.some(r => x > r[0] - 5 && x < r[2] + 5 && y > r[1] - 5 && y < r[3] + 5)) continue;
      if (puestos.every(q => Math.hypot(q[0] - x, q[1] - y) > SEPARACION)) puestos.push([x, y]);
    }
    puestos.forEach((q, k) => {
      if (k % 3 === 1) {                                           // árbol de copa redonda
        const e = 1.0 + rnd() * 0.35, g = new THREE.Group();
        g.position.set(q[0], q[1], 0);
        g.scale.set(e, e, e);
        world.add(g);
        box(g, 1.2, 1.2, 6.5, 0, 0, 3.25, C(104, 82, 58));
        [[0, 0, 10, 4.8], [-2.8, 1.2, 8.4, 3.5], [2.8, -1.2, 8.8, 3.7]].forEach((p, i) => {
          const m = new THREE.Mesh(new THREE.IcosahedronGeometry(p[3], 1), mat(i % 2 ? C(86, 142, 62) : C(66, 120, 52)));
          m.position.set(p[0], p[1], p[2]); m.scale.z = 0.85; m.castShadow = true; m.receiveShadow = true;
          g.add(m);
        });
        balanceo.push({ g: g, fase: rnd() * 6.28 });
      } else {
        arbol(q[0], q[1], 4.2 + rnd() * 1.6, [0, 2, 3][k % 3] + 4 * k);   // pino (nunca copa de color)
      }
    });
  })();

  // Faroles y botes de basura sobre el pasillo
  function farol(x, y) {
    box(world, 1.1, 1.1, 2, x, y, ZP + 1, azul);
    box(world, 0.6, 0.6, 17, x, y, ZP + 9.5, blanco);
    const foco = new THREE.Mesh(new THREE.SphereGeometry(1.3, 10, 8), bombillaMat);
    foco.position.set(x, y, ZP + 18.8); foco.scale.z = 0.75;
    world.add(foco);
    box(world, 3, 3, 0.5, x, y, ZP + 19.9, gris);
    const luz = new THREE.Sprite(brilloMat);
    luz.position.copy(foco.position); luz.scale.set(16, 16, 1);
    world.add(luz);
  }
  [[-36, 268], [-36, 312], [-36, 356]].forEach(p => farol(p[0], p[1]));
  [[-24, 305], [-24, 357]].forEach(p => {
    [-2.2, 2.2].forEach(d => box(world, 0.3, 0.3, 7, p[0] + d, p[1], ZP + 3.5, blanco));
    box(world, 4.7, 0.3, 0.3, p[0], p[1], ZP + 7, blanco);
    [-1, 1].forEach(d => box(world, 1.7, 1.5, 3.2, p[0] + d, p[1], ZP + 2.3, azul, { edge: 0x10264f }));
  });
})();

// =====================================================================
//  KIOSQUITO BLANCO (caseta con techo escalonado, como la foto)
//  KX / KY = centro. Mira hacia el sur (+y). Cambia KX, KY o KGIRO para moverlo.
// =====================================================================
(function kiosquitoBlanco() {
  const KX = -152, KY = 566, KGIRO = Math.PI;
  const blanco = C(238, 240, 240), gris = C(176, 180, 186), techoC = C(204, 208, 214), azul = C(30, 80, 160), persiana = C(222, 224, 222);
  const g = new THREE.Group();
  const KESCALA = 1.6;                      // tamaño del kiosquito (1 = original). No afecta a los 5 kioscos de Electromecánica
  g.scale.set(KESCALA, KESCALA, KESCALA);
  g.position.set(KX, KY, 0); g.rotation.z = KGIRO; world.add(g);
  // piso de concreto
  box(g, 15, 13, 0.4, 0, 0, 0.2, C(190, 190, 184), { noShadow: true });
  // caseta: cuerpo blanco con base azul
  box(g, 8.6, 4.6, 6.6, 0, -1.2, 3.7, blanco, { edge: 0x666b72, edgeOpacity: .45 });
  box(g, 8.8, 4.8, 1.0, 0, -1.2, 0.9, azul);
  // ventanilla con persiana y repisa (frente, hacia +y)
  box(g, 5.4, 0.3, 3.2, 0.4, 1.15, 3.9, persiana, { edge: 0x888d94, edgeOpacity: .6 });
  box(g, 5.8, 0.9, 0.3, 0.4, 1.55, 2.1, gris);
  [-1.8, -0.6, 0.6, 1.8].forEach((x, i) => box(g, 0.9, 0.12, 0.9, 0.4 + x, 1.32, 3.2 + (i % 2) * 0.9, [C(70, 110, 170), C(220, 190, 80), C(190, 80, 70), C(90, 150, 100)][i]));
  // paneles laterales: llenan todo el hueco entre los postes y el techo
  [-6.4].forEach(x => {          // (el panel del lado +6.4 se quitó)
    box(g, 0.3, 6.2, 8.2, x, -0.9, 4.7, blanco, { edge: 0x666b72, edgeOpacity: .4 });
    box(g, 0.34, 6.2, 1.0, x, -0.9, 1.0, azul);
  });
  // pared del lado +6.4: tramo corto junto al poste delantero (el resto queda abierto)
  box(g, 0.3, 6.2, 8.2, 6.4, -0.9, 4.7, blanco, { edge: 0x666b72, edgeOpacity: .4 });
  box(g, 0.34, 6.2, 1.0, 6.4, -0.9, 1.0, azul);
  // pared trasera: cierra el hueco entre los dos postes de atrás
  box(g, 12.8, 0.3, 8.2, 0, -4.2, 4.7, blanco, { edge: 0x666b72, edgeOpacity: .4 });
  box(g, 12.8, 0.34, 1.0, 0, -4.2, 1.0, azul);
  // postes de aluminio con pie azul
  [[-6.4, 2.4], [6.4, 2.4], [-6.4, -4.2], [6.4, -4.2]].forEach(p => {
    box(g, 0.4, 0.4, 8.6, p[0], p[1], 4.5, blanco);
    box(g, 0.45, 0.45, 0.8, p[0], p[1], 0.8, azul);
  });
  // techo escalonado de 3 niveles (pirámides truncadas)
  [[16, 4.6, 8.9, 1.4], [12, 3.6, 10.0, 1.3], [8, 2.6, 11.0, 1.2]].forEach(([ancho, , z, h]) => {
    const r = ancho / 2 * Math.SQRT2;
    const geo = new THREE.CylinderGeometry(r * 0.72, r, h, 4, 1);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI / 4);
    const m = new THREE.Mesh(geo, mat(techoC)); m.position.set(0, -0.9, z + h / 2); m.castShadow = true; m.receiveShadow = true;
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo), new THREE.LineBasicMaterial({ color: 0x8a9098, transparent: true, opacity: .6 })));
    g.add(m);
  });
  box(g, 6, 0.3, 0.6, 0, 2.3, 8.7, C(110, 114, 120), { noShadow: true });       // toldo/cortina oscura frontal

  // banqueta de loza que une el kiosquito con el caminito de concreto del Edificio B
  (function banqueta() {
    const x0 = KX - 12, x1 = KX + 12, yN = 543, yS = KY - 11, ym = (yN + yS) / 2, L = yS - yN;
    box(world, x1 - x0, L, 0.45, KX, ym, 0.225, C(196, 196, 192), { noShadow: true });
    [x0 - 0.3, x1 + 0.3].forEach(x => box(world, 0.6, L, 0.5, x, ym, 0.25, C(240, 190, 30), { noShadow: true }));
    const j = [];
    for (let y = yN + 6; y < yS; y += 6) j.push(x0, y, 0.5, x1, y, 0.5);
    j.push(KX, yN, 0.5, KX, yS, 0.5);
    lines(world, j, 0x77766f, 0.8);
  })();
})();

// =====================================================================
//  CARPAS AZUL Y BLANCO frente al Edificio B (2 pegadas, como en la foto)
//  CX / CY = centro del par. GIRO = 0 deja las dos una junto a otra a lo largo de y.
// =====================================================================
(function carpasB() {
  const CX = -110, CY = 574, GIRO = 0, SEP = 14.2;
  window.__descanso(CX, CY - SEP / 2, GIRO, world, true);   // true = solo 4 columnas (esquinas)
  window.__descanso(CX, CY + SEP / 2, GIRO, world, true);
})();

// =====================================================================
//  SETOS en L junto al caminito del Edificio B (norte del caminito, entre adoquín y banqueta)
//  Cambia SX (línea vertical) y SY (línea horizontal) para moverlos.
// =====================================================================
(function setosB() {
  const SX = -83, SY = 504, X0 = -179, Y0 = 424, ANCHO = 3.2, ALTO = 2.6;
  const verde = C(46, 94, 40), claro = C(62, 112, 46), hoja = new THREE.IcosahedronGeometry(1.7, 0);
  function seto(xa, ya, xb, yb) {
    const L = Math.hypot(xb - xa, yb - ya), ang = Math.atan2(yb - ya, xb - xa);
    box(world, L, ANCHO, ALTO, (xa + xb) / 2, (ya + yb) / 2, ALTO / 2, verde, { rot: ang });
    for (let d = 1, i = 0; d < L - 0.5; d += 1.8, i++) {
      const m = new THREE.Mesh(hoja, mat(i % 3 ? verde : claro));
      m.position.set(xa + Math.cos(ang) * d, ya + Math.sin(ang) * d, ALTO);
      m.scale.set(0.9, 0.9, 0.55); m.rotation.z = i; m.castShadow = true; world.add(m);
    }
  }
  seto(X0, SY, SX, SY);      // horizontal, pegado al caminito
  seto(SX, Y0, SX, SY);      // vertical, junto a la banqueta de loza
})();

//-----------------------------------------------------------------------------------------------------------------------------------------------------
// =====================================================================
//  EDIFICIO T · LABORATORIO AUDIOVISUAL / TALLER DE GASTRONOMÍA
// =====================================================================
class EdificioT {
  constructor(o) {
    Object.assign(this, { x: 0, y: 0, giro: 0, largo: 118, ancho: 34, alto: 34,
                          modulos: 10, bloques: [1, -1], torre: true, camino: true, nombre: 'Edificio T' }, o || {});
    this.R = 3.6;                         // qué tan metidas van las ventanas
    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    this.g.rotation.z = rad(this.giro);
    world.add(this.g);

    this.crearMateriales();
    this.cuerpo();
    this.fachada(-1, true);               // frente: letrero y puertas
    this.fachada(1, false);               // parte trasera
    this.extremos();
    this.zocalo();
    this.azotea();
    this.aire();
    this.bloques.forEach(e => this.bloque(e));
    // this.caminos();                    // camino de concreto quitado (descomenta para volver a ponerlo)
    if (this.camino) this.caminoEste();  // camino del lado este (de la banqueta en "L" hasta la calle)
    this.jardin();
    if (this.torre) this.torreAntena();

    const p = this.aMundo(0, 0);
    etiqueta(this.nombre, p[0], p[1], this.alto + 20, '#2f9a62');
  }

  // ---------- utilidades ----------
  aMundo(u, v) {                           // local -> coordenadas del mapa
    const a = rad(this.giro), c = Math.cos(a), s = Math.sin(a);
    return [this.x + u * c - v * s, this.y + u * s + v * c];
  }

  caja(u0, u1, v0, v1, z0, z1, color, opt) {
    return box(this.g, u1 - u0, v1 - v0, z1 - z0,
               (u0 + u1) / 2, (v0 + v1) / 2, (z0 + z1) / 2, color, opt);
  }

  malla(pos, material) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, material);
    m.castShadow = true;
    m.receiveShadow = true;
    this.g.add(m);
    return m;
  }

  // eje 'v': perfil [u, z] estirado a lo largo de v · eje 'u': perfil [v, z] estirado a lo largo de u
  perfil(pts, a, b, eje, color) {
    const P = (p, t) => eje === 'v' ? [p[0], t, p[1]] : [t, p[0], p[1]];
    const pos = [];
    for (let i = 0; i < pts.length; i++) {
      const p = pts[i], q = pts[(i + 1) % pts.length];
      pos.push(...P(p, a), ...P(q, a), ...P(q, b), ...P(p, a), ...P(q, b), ...P(p, b));
    }
    for (let i = 1; i < pts.length - 1; i++) {
      [a, b].forEach(t => pos.push(...P(pts[0], t), ...P(pts[i], t), ...P(pts[i + 1], t)));
    }
    return this.malla(pos, color.isMaterial ? color
      : new THREE.MeshLambertMaterial({ color: color, side: THREE.DoubleSide }));
  }

  barra(p0, p1, grosor, color) {
    const a = new THREE.Vector3(...p0), b = new THREE.Vector3(...p1);
    const dir = b.clone().sub(a);
    const m = new THREE.Mesh(new THREE.BoxGeometry(dir.length(), grosor, grosor), mat(color));
    m.position.copy(a).add(b).multiplyScalar(0.5);
    m.quaternion.setFromUnitVectors(new THREE.Vector3(1, 0, 0), dir.normalize());
    m.castShadow = true;
    this.g.add(m);
  }

  crearMateriales() {
    // muro blanco hueso
    this.blanco = new THREE.MeshLambertMaterial({ color: C(226, 228, 225), emissive: C(40, 40, 38), side: THREE.DoubleSide });
    this.gris = C(142, 152, 162);          // columnas gris azulado
    this.azul = C(28, 62, 150);
    this.concreto = C(178, 178, 172);
    this.metal = C(196, 200, 204);
    this.marco = C(30, 34, 40);
    // vidrio oscuro: de noche se enciende con las demás ventanas
    this.vidrio = brillaDeNoche(new THREE.MeshPhongMaterial({
      color: C(24, 30, 38), shininess: 70, specular: 0x667788, side: THREE.DoubleSide }));
  }

  // ---------- volumen principal ----------
  cuerpo() {
    const L = this.largo, D = this.ancho, H = this.alto, R = this.R;
    this.caja(-L / 2, L / 2, -(D / 2 - R), D / 2 - R, 0, H, this.blanco);
  }

  // s = -1 frente · s = +1 trasera
  fachada(s, frente) {
    const L = this.largo, D = this.ancho, H = this.alto, R = this.R;
    const V = d => s * (D / 2 - d);                    // d = profundidad desde la orilla
    const caja = (u0, u1, d0, d1, z0, z1, color, opt) =>
      this.caja(u0, u1, Math.min(V(d0), V(d1)), Math.max(V(d0), V(d1)), z0, z1, color, opt);
    const borde = { edge: 0x77776e, edgeOpacity: .4 };
    const n = this.modulos, uA = -L / 2 + 6, uB = L / 2 - 6, p = (uB - uA) / n;
    const puertas = frente ? [2, 4, 5, 7] : [3, 6];          // en qué módulos hay puerta
    const blancaIdx = frente ? 7 : -1;                 // cuál es puerta blanca

    // pilares de esquina y pretil superior grueso
    caja(-L / 2, uA, 0, R, 0, H, this.blanco, borde);
    caja(uB, L / 2, 0, R, 0, H, this.blanco, borde);
    caja(uA, uB, -0.3, R, 28.4, H, this.blanco, borde);

    // repisa inclinada entre los dos pisos (aquí va el letrero)
    this.perfil([[V(R), 14], [V(-0.5), 14], [V(-0.5), 17.6], [V(R), 21.2]], uA, uB, 'u', this.blanco);

    // ventana con parteluces
    const vent = (u0, u1, z0, z1) => {
      caja(u0, u1, R - 0.35, R - 0.05, z0, z1, this.vidrio, { noShadow: true, edge: 0x111111, edgeOpacity: .7 });
      const um = (u0 + u1) / 2, zm = (z0 + z1) / 2;
      caja(um - 0.15, um + 0.15, R - 0.5, R - 0.3, z0, z1, this.marco, { noShadow: true });
      caja(u0, u1, R - 0.5, R - 0.3, zm - 0.15, zm + 0.15, this.marco, { noShadow: true });
    };
    // puerta (de vidrio oscuro o blanca)
    const puerta = (u0, u1, blanca) => {
      const a = u0 + 0.9, b = u1 - 0.9, um = (u0 + u1) / 2;
      caja(u0, u1, 1.4, R, 11.2, 14, this.blanco);                              // dintel
      caja(a - 0.3, b + 0.3, R - 0.45, R - 0.05, 0.3, 11.4, this.marco, { noShadow: true });
      caja(a, b, R - 0.55, R - 0.1, 0.3, 11, blanca ? C(236, 238, 238) : this.vidrio, { noShadow: true });
      caja(um - 0.15, um + 0.15, R - 0.6, R - 0.4, 0.3, 11, this.marco, { noShadow: true });
      caja(b - 1.3, b - 1.0, R - 0.95, R - 0.55, 4.5, 6.5, this.metal, { noShadow: true });  // jaladera
    };

    for (let i = 0; i < n; i++) {
      const u0 = uA + p * i, u1 = u0 + p;
      vent(u0 + 1.4, u1 - 1.4, 21.6, 27.8);                                     // piso alto
      if (puertas.includes(i)) puerta(u0, u1, i === blancaIdx);
      else {                                                                     // planta baja
        caja(u0, u1, 1.4, R, 0, 5, this.blanco);
        vent(u0 + 1.4, u1 - 1.4, 5.4, 13.6);
      }
    }
    // columnas grises entre módulos (planta baja recta, piso alto con base inclinada)
    for (let i = 0; i <= n; i++) {
      const u = uA + p * i;
      caja(u - 1.1, u + 1.1, 0.3, R, 0, 14, this.gris, borde);
      this.perfil([[V(R), 28.4], [V(0.4), 28.4], [V(0.4), 21.8], [V(R), 18.6]], u - 1.1, u + 1.1, 'u', this.gris);
    }

    if (frente) this.letrero(V(-0.56), uA + p * 0.5, uB - p * 0.3, 15.8, 2.7);
  }

  // letrero azul sobre la repisa del frente
  letrero(v, u0, u1, z, alto) {
    const w = u1 - u0, cw = 4096, ch = Math.round(cw * alto / w);
    const cv = document.createElement('canvas');
    cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);               // el mundo está en espejo: se dibuja volteado
    c.fillStyle = '#1f4fd8'; c.textAlign = 'center'; c.textBaseline = 'middle';
    [['LABORATORIO AUDIOVISUAL', 0.24], ['TALLER DE GASTRONOMÍA', 0.74]].forEach(([t, f]) => {
      let tam = ch * 0.72;
      c.font = '700 ' + tam + 'px Poppins, system-ui, sans-serif';
      const mw = c.measureText(t).width;
      if (mw > cw * 0.46) { tam *= cw * 0.46 / mw; c.font = '700 ' + tam + 'px Poppins, system-ui, sans-serif'; }
      c.fillText(t, cw * f, ch / 2);
    });
    const tex = new THREE.CanvasTexture(cv);
    tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(w, alto);
    geo.rotateX(Math.PI / 2);                          // mira hacia -v (el frente)
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({
      map: tex, transparent: true, depthWrite: false, side: THREE.DoubleSide }));
    m.position.set((u0 + u1) / 2, v, z);
    this.g.add(m);
  }

  // muros de los extremos
  extremos() {
    const L = this.largo, D = this.ancho, w2 = 7.2;
    [-1, 1].forEach(e => {
      const u = e * (L / 2 + 0.06), seg = [];
      [9.5, 17.5, 25.5].forEach(z =>
        seg.push(u, -D / 2, z, u, -w2, z, u, w2, z, u, D / 2, z));
      lines(this.g, seg, 0x8d8c84, 0.9);
    });
  }

  // franja azul en la base de todo el edificio
  zocalo() {
    const L = this.largo, D = this.ancho, az = this.azul;
    this.caja(-L / 2 - 0.4, L / 2 + 0.4, -(D / 2 + 0.45), -(D / 2 - 0.4), 0, 1.4, az, { noShadow: true });
    this.caja(-L / 2 - 0.4, L / 2 + 0.4, D / 2 - 0.4, D / 2 + 0.45, 0, 1.4, az, { noShadow: true });
    this.caja(L / 2 - 0.4, L / 2 + 0.45, -(D / 2 + 0.45), D / 2 + 0.45, 0, 1.4, az, { noShadow: true });
    this.caja(-L / 2 - 0.45, -L / 2 + 0.4, -(D / 2 + 0.45), D / 2 + 0.45, 0, 1.4, az, { noShadow: true });
  }

  azotea() {
    const L = this.largo, D = this.ancho, H = this.alto, R = this.R;
    this.caja(-L / 2 + 2, L / 2 - 2, -(D / 2 - R), D / 2 - R, H, H + 0.15, C(190, 189, 180), { noShadow: true });
    this.caja(8, 20, -5, 5, H, H + 4.5, this.blanco, { edge: 0x77776e, edgeOpacity: .5 });
  }

  // rejilla de aire acondicionado, al frente cerca del extremo +u
  aire() {
    const L = this.largo, D = this.ancho, u0 = L / 2 - 15, u1 = L / 2 - 8;
    this.caja(u0, u1, -(D / 2 + 1.6), -(D / 2 + 0.4), 0.8, 5.6, C(238, 240, 240), { edge: 0x888c94, edgeOpacity: .6 });
    const s = [];
    for (let k = 0; k < 7; k++) s.push(u0 + 0.3, -(D / 2 + 1.62), 1.5 + k * 0.55, u1 - 0.3, -(D / 2 + 1.62), 1.5 + k * 0.55);
    lines(this.g, s, 0x8a8f98, 0.9);
  }

  // ---------- bloque saliente de los extremos ----------
  bloque(e) {
    const L = this.largo, H = this.alto, w = 14, prof = 8;
    const borde = { edge: 0x77776e, edgeOpacity: .45 };
    const c = (d0, d1, v0, v1, z0, z1, col, opt) =>
      this.caja(Math.min(e * (L / 2 + d0), e * (L / 2 + d1)), Math.max(e * (L / 2 + d0), e * (L / 2 + d1)),
                v0, v1, z0, z1, col, opt);
    c(-0.5, prof, -w / 2, w / 2, 6, H - 2, this.blanco, borde);                       // cuerpo
    c(-1, prof + 3.5, -w / 2 - 1.4, w / 2 + 1.4, H - 9, H + 0.8, this.blanco, borde);  // cubo volado
    this.perfil([[e * (L / 2 - 0.2), 0], [e * (L / 2 + prof), 6], [e * (L / 2 - 0.2), 6]],
                -w / 2, w / 2, 'v', this.gris);                                         // gris de abajo
    c(prof - 0.05, prof + 0.25, -w / 2 + 2.2, w / 2 - 2.2, 8, 24, this.vidrio, { noShadow: true, edge: 0x111111, edgeOpacity: .6 });  // panel de vidrio (se enciende de noche)
    [-1, 1].forEach(sg =>                                                               // ranura vertical
      c(2.2, 3.8, sg * w / 2 - 0.15, sg * w / 2 + 0.15, 10, 25, this.vidrio, { noShadow: true }));
  }

  // ---------- caminito de concreto con borde azul ----------
  caminos() {
    const D = this.ancho, w = 8;
    const losa = (eje, c, t0, t1, ancho) => {
      if (eje === 'u') this.caja(t0, t1, c - ancho / 2, c + ancho / 2, 0, 0.8, this.concreto, { noShadow: true });
      else             this.caja(c - ancho / 2, c + ancho / 2, t0, t1, 0, 0.8, this.concreto, { noShadow: true });
      const s = [];
      for (let t = t0 + 8; t < t1 - 1; t += 8) {
        if (eje === 'u') s.push(t, c - ancho / 2, 0.82, t, c + ancho / 2, 0.82);
        else             s.push(c - ancho / 2, t, 0.82, c + ancho / 2, t, 0.82);
      }
      if (s.length) lines(this.g, s, 0x8c8c86, 0.8);
    };
    const borde = (eje, c, t0, t1) => {
      if (eje === 'u') this.caja(t0, t1, c - 0.45, c + 0.45, 0, 1.25, this.azul, { noShadow: true });
      else             this.caja(c - 0.45, c + 0.45, t0, t1, 0, 1.25, this.azul, { noShadow: true });
    };
    const vA = -D / 2 - 26, vB = -D / 2 - 14, vC = -D / 2 - 3.2;
    const u1 = 0, u2 = 26;

    // tramo 1: baja desde atrás del Edificio B
    losa('v', u1, vA, vB + w / 2, w);
    borde('v', u1 - w / 2, vA, vB + w / 2);
    borde('v', u1 + w / 2, vA, vB - w / 2);
    // tramo 2: gira hacia el este
    losa('u', vB, u1 - w / 2, u2 + w / 2, w);
    borde('u', vB + w / 2, u1 - w / 2, u2 - w / 2);
    borde('u', vB - w / 2, u1 + w / 2, u2 + w / 2);
    // tramo 3: baja hasta la banqueta del edificio
    losa('v', u2, vB - w / 2, -D / 2 - 1, w);
    borde('v', u2 + w / 2, vB - w / 2, -D / 2 - 1);
    borde('v', u2 - w / 2, vB + w / 2, vC - 2.2);
    // banqueta angosta pegada al frente del edificio
    losa('u', vC, -34, 46, 4.4);
    borde('u', vC - 2.2, -34, u2 - w / 2);
    borde('u', vC - 2.2, u2 + w / 2, 46);
  }

  // ---------- camino del lado este: sale de la banqueta en "L", baja en diagonal, corre paralelo al frente
  caminoEste() {
    const cx = this.x, cy = this.y, W = 9;                  // ancho del camino
    const az = C(28, 62, 150), concreto = C(178, 178, 172);
    const frente = cx + this.ancho / 2;
    const xr = this.ancho / 2 + 31;                      // el tramo recto va 31 al este del frente
    const rel = (dx, dy) => [cx + dx, cy + dy];
    // Extremo sur: llega hasta la banqueta de la calle y entra de frente (perpendicular a la orilla).
    const calle = (typeof rutaCarreteraOeste !== 'undefined' && rutaCarreteraOeste.length) ? rutaCarreteraOeste : null;
    const ORILLA = 15.1;                                 // distancia del centro de la calle al borde de su banqueta
    let fin = rel(xr - 21, 87), fin2 = fin;
    if (calle) {
      let m = 1e9, R0 = null;
      calle.forEach(q => { const d = Math.hypot(q[0] - fin[0], q[1] - fin[1]); if (d < m) { m = d; R0 = q; } });
      const ux = (fin[0] - R0[0]) / m, uy = (fin[1] - R0[1]) / m;
      fin = [R0[0] + ux * (ORILLA - 0.6), R0[1] + uy * (ORILLA - 0.6)];     // termina sobre la banqueta
      fin2 = [R0[0] + ux * (ORILLA + 13), R0[1] + uy * (ORILLA + 13)];      // últimos 13 de frente a la calle
    }
    const cercaCalle = q => calle && calle.some(c => Math.hypot(c[0] - q[0], c[1] - q[1]) < ORILLA + 0.3);
    // Extremo norte: tramo recto que entra de frente a la banqueta en "L" (su orilla sur está en y = 420.5)
    const v = [rel(xr + 27, -127), rel(xr + 27, -103), rel(xr, -84), rel(xr, 31)];
    if (calle) v.push(fin2, fin); else v.push(rel(xr - 21, 87));

    // esquinas redondeadas (curvas de Bézier)
    const redondear = (pts, r) => {
      const out = [pts[0]];
      for (let i = 1; i < pts.length - 1; i++) {
        const a = pts[i - 1], b = pts[i], c = pts[i + 1];
        const la = Math.hypot(b[0] - a[0], b[1] - a[1]), lc = Math.hypot(c[0] - b[0], c[1] - b[1]);
        const ra = Math.min(r, la / 2), rc = Math.min(r, lc / 2);
        const p0 = [b[0] + (a[0] - b[0]) * ra / la, b[1] + (a[1] - b[1]) * ra / la];
        const p1 = [b[0] + (c[0] - b[0]) * rc / lc, b[1] + (c[1] - b[1]) * rc / lc];
        for (let k = 0; k <= 6; k++) {
          const t = k / 6, u = 1 - t;
          out.push([u * u * p0[0] + 2 * u * t * b[0] + t * t * p1[0], u * u * p0[1] + 2 * u * t * b[1] + t * t * p1[1]]);
        }
      }
      out.push(pts[pts.length - 1]);
      return out;
    };
    const ruta = remuestrear(redondear(v, 12), 2);

    // concreto y juntas
    cinta(ruta, W, 0.98, concreto);
    const juntas = [];
    for (let i = 4; i < ruta.length - 4; i += 4) {
      const n = normalEn(ruta, i);
      juntas.push(ruta[i][0] - n[0] * W / 2, ruta[i][1] - n[1] * W / 2, 1.0,
                  ruta[i][0] + n[0] * W / 2, ruta[i][1] + n[1] * W / 2, 1.0);
    }
    lines(world, juntas, 0x8c8c86, 0.8);

    // ramales rectos del laboratorio (puerta blanca, módulo 7) y del taller (módulo 2) hasta el camino
    const pM = (this.largo - 12) / this.modulos;
    const W2 = pM + 0.4;                                 // un poco más anchos que la puerta
    const ramales = [7, 2].map(i => {
      const y = cy - this.largo / 2 + 6 + pM * (i + 0.5);
      let q0 = ruta[0];
      ruta.forEach(q => { if (Math.abs(q[1] - y) < Math.abs(q0[1] - y)) q0 = q; });
      return { y: y, xp: q0[0] };
    });
    const enRamal = q => ramales.some(r => Math.abs(q[1] - r.y) < W2 / 2 + 0.3);

    // bordes azules a los dos lados
    [-1, 1].forEach(s => {
      const d0 = s * (W / 2 - 0.9), d1 = s * (W / 2);
      const saltar = q => (s === 1 && enRamal(q))                    // entrada de los ramales
                       || q[1] < 419.99                             // dentro de la banqueta en "L"
                       || cercaCalle(q);                           // dentro de la banqueta de la calle
      let run = [];
      const cerrar = () => {
        if (run.length > 1) {
          addStrip(world, offsetPts(run, d0, 1.2), offsetPts(run, d1, 1.2), az, false);
          addStrip(world, offsetPts(run, d1, 0.95), offsetPts(run, d1, 1.2), az, false);
          addStrip(world, offsetPts(run, d0, 0.95), offsetPts(run, d0, 1.2), az, false);
        }
        run = [];
      };
      ruta.forEach(q => { if (saltar(q)) cerrar(); else run.push(q); });
      cerrar();
    });

    // concreto y bordes azules de cada ramal (del frente del edificio al camino)
    const x0 = frente + 0.5;
    const curbs = [];
    ramales.forEach(r => {
      const x1 = r.xp, w = x1 - x0;
      box(world, w, W2, 0.96, (x0 + x1) / 2, r.y, 0.48, concreto, { noShadow: true });
      const xc1 = x1 - W / 2 + 0.3, wc = xc1 - x0;                 // los bordes llegan hasta el borde del camino
      [-1, 1].forEach(sg => {
        box(world, wc, 0.9, 1.2, (x0 + xc1) / 2, r.y + sg * (W2 / 2 - 0.45), 0.6, az, { noShadow: true });
      });
      for (let x = x0 + 8; x < xc1 - 1; x += 8) curbs.push(x, r.y - W2 / 2 + 0.9, 0.98, x, r.y + W2 / 2 - 0.9, 0.98);
    });
    if (curbs.length) lines(world, curbs, 0x8c8c86, 0.8);
  }

  // ---------- jardín: registros azules, arbustos, pinos y lámpara ----------
  jardin() {
    const D = this.ancho;
    // registros con marco azul en el pasto (quitados: cambia REGISTROS a true para volver a ponerlos)
    const REGISTROS = false;
    if (REGISTROS) [[-26, -D / 2 - 24], [-36, -D / 2 - 12], [50, -D / 2 - 24]].forEach(q => {
      this.caja(q[0] - 2.6, q[0] + 2.6, q[1] - 2.1, q[1] + 2.1, 0, 0.5, this.azul, { noShadow: true });
      this.caja(q[0] - 1.9, q[0] + 1.9, q[1] - 1.4, q[1] + 1.4, 0.5, 0.65, C(186, 186, 176), { noShadow: true });
    });
    // arbustitos junto al frente
    [-14, 8, 44].forEach((u, i) => {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(1.1, 0), mat([C(76, 128, 52), C(88, 146, 70)][i % 2]));
      m.position.set(u, -D / 2 - 6.6, 0.9);
      m.scale.z = 0.8;
      m.castShadow = true;
      this.g.add(m);
    });
    // pinos (coordenadas del mapa) y lámpara
    // (los 2 pinos del lado este se quitaron)
    const l = this.aMundo(36, -D / 2 - 12);
    lampara(l[0], l[1], 0.5, 10);
  }

  // ---------- torre de antena de celosía, atrás del edificio ----------
  torreAntena() {
    const L = this.largo, D = this.ancho;
    const x = -L / 2 - 24, y = 0, h = 58, r0 = 2.6, r1 = 1.0, N = 10;
    const pata = (k, t) => {
      const a = k * 2.094 + 0.5, r = r0 + (r1 - r0) * t;
      return [x + r * Math.cos(a), y + r * Math.sin(a), h * t];
    };
    const seg = [];
    for (let i = 0; i < N; i++) {
      const t0 = i / N, t1 = (i + 1) / N;
      for (let k = 0; k < 3; k++) {
        this.barra(pata(k, t0), pata(k, t1), 0.35, i % 2 ? C(236, 236, 232) : C(196, 70, 54));
        const a0 = pata(k, t0), a1 = pata(k, t1), b0 = pata((k + 1) % 3, t0), b1 = pata((k + 1) % 3, t1);
        seg.push(...a0, ...b1, ...b0, ...a1, ...a0, ...b0);
      }
    }
    lines(this.g, seg, 0x9a9ea4, 0.8);
    // plataforma, antenas y baliza
    const zp = h * 0.9;
    this.caja(x - 2.6, x + 2.6, y - 2.6, y + 2.6, zp, zp + 0.4, C(150, 154, 160));
    [0, 1, 2].forEach(k => {
      const a = k * 2.094 + 0.5;
      this.caja(x + Math.cos(a) * 3.2 - 0.4, x + Math.cos(a) * 3.2 + 0.4,
                y + Math.sin(a) * 3.2 - 0.9, y + Math.sin(a) * 3.2 + 0.9, zp + 0.4, zp + 5.6, C(232, 234, 236),
                { edge: 0x888c94, edgeOpacity: .6 });
    });
    const b = new THREE.Mesh(new THREE.SphereGeometry(0.7, 8, 6), new THREE.MeshBasicMaterial({ color: 0xff3b30 }));
    b.position.set(x, y, h + 0.8);
    this.g.add(b);
  }
}

// Al ESTE del Edificio B, en el cuadro amarillo, con el doble de separación del muro
const T_GIRO = 90;
const T_DX = -25;                                  // cuánto se recorrió el Edificio T (con su camino, carpa y bosquecito) hacia el oeste
const edT = new EdificioT({ x: 133 + T_DX, y: 541, giro: T_GIRO, largo: 118, ancho: 66, modulos: 10, torre: false });

// Botón en el menú de edificios (se crea solo): vista de frente y punto de recorrido
EDIFICIOS.push({ nombre: 'Edificio T', x: edT.x, y: edT.y, alto: 34, color: '#3aa06a',
                 rotX: 1.0, rotZ: Math.PI - rad(T_GIRO), zoom: 1.9,
                 px: edT.x + 70 * Math.sin(rad(T_GIRO)), py: edT.y - 70 * Math.cos(rad(T_GIRO)),
                 yaw: rad(T_GIRO) + Math.PI });
//-----------------------------------------------------------------------------------------------------------------------------------------------------


// =====================================================================
//  CARPA AZUL Y BLANCO + ÁRBOLES al norte del Edificio T
//  CARPA_X / CARPA_Y = centro de la carpa. Edita ARBOLES_T para mover o quitar árboles.
// =====================================================================
(function carpaYArbolesT() {
  const CARPA_X = 133 + T_DX, CARPA_Y = 454;
  window.__descanso(CARPA_X, CARPA_Y, 0, world, true);          // 1 sola carpa, 4 columnas
  const ARBOLES_T = [[70, 433], [84, 452], [96, 437], [104, 463], [93, 472], [76, 468], [112, 430],
                     [112, 476], [130, 431], [150, 434], [151, 449], [151, 466]];
  ARBOLES_T.forEach((p, i) => [0, 1, 5].includes(i) || arbol(p[0] + T_DX, p[1], 4.6 + (i % 3) * 0.5, [0, 2, 3, 0, 2, 3][i % 6]));
})();

// Árbol en la esquina sureste del barandal del Edificio B (cambia X / Y para moverlo)
(function arbolEsquinaB() {
  const X = 46, Y = 613;
  arbol(X, Y, 5.5, 0);
})();

// =====================================================================
//  BANQUETA DE LOSAS junto a la autopista (lado del campus): misma banqueta ancha del bulevar
//  (una fila de losas de ~19 de ancho, losa de 14 de largo, tres tonos, juntas oscuras)
// =====================================================================
(function banquetaAutopista() {
  const ANCHO = 19, LOSA = 14, cb = 1.1, W = 10, ZF = 1.0, ZL = 1.04, ZJ = 1.07;
  const tonos = [C(168, 168, 162), C(180, 179, 172), C(157, 158, 154)];
  const cJunta = C(112, 113, 108);
  const q = remuestrear(rutaCarreteraOeste, 1);
  let rec = 0;
  const dist = q.map((p, i) => (i ? rec += Math.hypot(p[0] - q[i - 1][0], p[1] - q[i - 1][1]) : 0));
  const medio = dist.map(d => 4 * Math.max(0, 1 - d / 45));
  const CX = -100, CY = 450;
  const lado = (i, d) => {
    const n = normalEn(q, i), base = medio[i] + W + d;
    const a = [q[i][0] + n[0] * base, q[i][1] + n[1] * base], b = [q[i][0] - n[0] * base, q[i][1] - n[1] * base];
    const s = Math.hypot(a[0] - CX, a[1] - CY) < Math.hypot(b[0] - CX, b[1] - CY) ? 1 : -1;
    return [q[i][0] + n[0] * s * base, q[i][1] + n[1] * s * base];
  };
  const salta = i => {
    const p = q[i];
    return p[1] < 231.5
        || (Math.abs(p[0] + 204) < 22.6 && p[1] > 690)
        || Math.hypot(p[0] - glorietaPlaza.x, p[1] - glorietaPlaza.y) < 42   // glorieta de pinos de la curva
        ;
  };
  const zona = i => q[i][0] > 100 && q[i][0] < 260 && q[i][1] > 585 && q[i][1] < 715;   // curva cerrada: se rellena por tramitos para que no queden huecos
  let run = [];
  const cerrar = () => {
    if (run.length > 2) {
      const esq = i => q[i][1] < 256;                                            // tramo de la curva: llena hasta la banqueta del bulevar
      const ext = (i, d) => { const p = lado(i, cb); return (d > cb && esq(i)) ? [-473.5, p[1]] : lado(i, d); };
      const I = run.map(i => [...lado(i, cb), ZF]), O = run.map(i => [...ext(i, cb + ANCHO), ZF]);
      addStrip(world, I, O, cJunta, false);                                   // firme (juntas)
      { const R = run.filter(i => !esq(i)); if (R.length > 1) { const Oe = R.map(i => [...lado(i, cb + ANCHO), ZF]); addStrip(world, Oe, Oe.map(p => [p[0], p[1], 0]), cBordillo, false); } }
      // losas: tramos de 14 con un tono distinto
      let k = 0, ini = 0;
      const d0 = dist[run[0]];
      for (let j = 1; j <= run.length; j++) {
        const fin = j === run.length;
        const cambia = !fin && Math.floor((dist[run[j]] - d0) / LOSA) !== Math.floor((dist[run[j - 1]] - d0) / LOSA);
        if (fin || cambia) {
          const a = Math.min(ini + 0, run.length - 1), b = Math.min(j, run.length - 1);
          if (b - a >= 1) {
            const sub = run.slice(a, b + 1);
            // recortar 0.15 por cada lado de ancho para ver la junta
            const Ii = sub.map(i => [...lado(i, cb + 0.15), ZL]), Oo = sub.map(i => [...ext(i, cb + ANCHO - 0.15), ZL]);
            addStrip(world, Ii, Oo, tonos[k % 3], false);
          }
          // junta transversal
          const i = run[Math.min(j, run.length - 1)], i2 = run[Math.min(j + 1, run.length - 1)];
          if (!fin && i2 !== i) {
            const t = [q[i2][0] - q[i][0], q[i2][1] - q[i][1]], L = Math.hypot(t[0], t[1]) || 1;
            const A = lado(i, cb), B = ext(i, cb + ANCHO), e = 0.3;
            addStrip(world, [[A[0], A[1], ZJ], [B[0], B[1], ZJ]],
                            [[A[0] + t[0] / L * e, A[1] + t[1] / L * e, ZJ], [B[0] + t[0] / L * e, B[1] + t[1] / L * e, ZJ]], cJunta, false);
          }
          ini = j; k++;
        }
      }
    }
    run = [];
  };
  q.forEach((p, i) => { if (salta(i) || zona(i)) cerrar(); else run.push(i); });
  cerrar();
  // curva cerrada: cada tramito por separado, todo del mismo tono, sin juntas (así no se pliega ni queda pasto)
  const cT = tonos[1];
  for (let i = 0; i < q.length - 1; i++) {
    if (salta(i) || salta(i + 1) || !(zona(i) || zona(i + 1))) continue;
    const I = [i, i + 1].map(k => [...lado(k, cb), ZL]), O = [i, i + 1].map(k => [...lado(k, cb + ANCHO), ZL]);
    addStrip(world, I, O, cT, false);
    const Of = O.map(p => [p[0], p[1], ZF]);
    addStrip(world, Of, Of.map(p => [p[0], p[1], 0]), cBordillo, false);
    const Ig = [i, i + 1].map(k => [...lado(k, cb), ZF]);
    addStrip(world, Ig, O.map(p => [p[0], p[1], ZF]), cJunta, false);
  }
  // parche liso en el rincón de la curva cerrada (tapa cualquier pliegue)
  { const P = [[146, 705.5], [169, 705.5], [166.5, 712], [165, 719], [164.2, 724.4], [146, 725.4]];
    const m = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(P.map(p => new THREE.Vector2(p[0], p[1])))),
      new THREE.MeshLambertMaterial({ color: cT, side: THREE.DoubleSide }));
    m.position.z = 1.08; m.receiveShadow = true; world.add(m); }
})();

// =====================================================================
//  DUELA (cancha techada: muros blancos, banda de vidrio y techo azul)
// =====================================================================
class Duela {
  constructor(o) {
    Object.assign(this, { x: -18, y: 809, giro: 0, largo: 184, ancho: 68, frente: -1,
                          gradas: true, nombre: 'Duela', zonaAzul: 26,
                          panelAncho: 13, panelAlto: 11.5, panelDist: 20, panelY: 0, gradasCol: 6, ladosGradasLargas: [-1],
                          puertaX: 34.5, margenCancha: 30, proporcionCancha: 2.15, alturaAro: 11, puerta2X: -13.5, lobosX: 57.5, logoX: 11.5 }, o || {});

    // Colores
    this.muro     = new THREE.MeshLambertMaterial({ color: C(232, 232, 228), emissive: C(34, 34, 32), side: THREE.DoubleSide });
    this.blanco   = C(240, 241, 236);
    this.azul     = C(24, 56, 190);
    this.metal    = C(196, 200, 204);
    this.concreto = C(172, 171, 164);
    this.pint     = C(36, 90, 190);            // color de la pintura de la cancha
    this.techoInt = C(74, 84, 100);
    this.vidrio   = brillaDeNoche(new THREE.MeshPhongMaterial({
      color: C(130, 170, 195), transparent: true, opacity: 0.3,
      shininess: 90, specular: 0x99aabb, side: THREE.DoubleSide, depthWrite: false }));

    // Medidas
    this.HW = 17;                 // altura del muro blanco
    this.HV = 15;                 // altura de la banda de vidrio
    this.HF = 4;                  // altura del faldón azul
    this.H  = this.HW + this.HV;
    this.PW = 16; this.PH = 15;   // ancho y alto de la puerta
    this.ca = this.ancho - this.margenCancha;  // ancho de la cancha pintada
    this.cl = Math.round(this.ca * this.proporcionCancha);       // largo de la cancha pintada

    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    this.g.rotation.z = rad(this.giro);
    world.add(this.g);

    this.piso();
    this.cancha();
    this.logoCentro();
    if (this.gradas) this.crearGradas();
    this.estructura();
    this.fondo();
    this.entrada();
    this.panelCalado();
    this.muroSur();
    this.jardineras();
    this.extras();

    etiqueta(this.nombre, this.x, this.y, this.H + this.HF + 14, '#2456b8');

    // Botón del menú y punto de recorrido: frente a la puerta
    const gi = rad(this.giro), fx = this.frente;
    const ox = fx * Math.cos(gi), oy = fx * Math.sin(gi);     // dirección hacia afuera de la puerta
    const d = this.largo / 2 + 45;
    EDIFICIOS.push({ nombre: this.nombre, x: this.x, y: this.y, alto: 20, color: '#2f6fd8',
                     rotX: 0.9, rotZ: Math.atan2(ox, oy), zoom: 1.1,
                     px: this.x + ox * d, py: this.y + oy * d,
                     yaw: Math.atan2(-ox, oy) });
  }

  // ---------- utilidades ----------
  aMundo(u, v) {
    const a = rad(this.giro), c = Math.cos(a), s = Math.sin(a);
    return [this.x + u * c - v * s, this.y + u * s + v * c];
  }

  barra(p0, p1, grosor, color) {
    const a = new THREE.Vector3(...p0), b = new THREE.Vector3(...p1), dir = b.clone().sub(a);
    const m = new THREE.Mesh(new THREE.BoxGeometry(dir.length(), grosor, grosor), mat(color));
    m.position.copy(a).add(b).multiplyScalar(0.5);
    m.quaternion.setFromUnitVectors(new THREE.Vector3(1, 0, 0), dir.normalize());
    m.castShadow = true;
    this.g.add(m);
  }

  // Pasto oscuro: matas de hojas delgadas y curvas (w sobre x, d sobre y), centrado en (cx, cy)
  // alto = altura máxima de las hojas · paso = separación entre matas
  pasto(cx, cy, w, d, z, alto, paso) {
    alto = Math.min(alto, 2.4) * 0.75;             // más bajas y chicas
    paso = Math.max(paso, 1.5);
    const HOJAS = 7;                               // hojas por mata

    // Hoja: cinta delgada con punta que se curva
    const seg = 4, pos = [], idx = [];
    for (let i = 0; i <= seg; i++) {
      const t = i / seg, ancho = 0.16 * (1 - t) + 0.015, curva = t * t * 0.6;
      pos.push(-ancho, curva, t, ancho, curva, t);          // altura normalizada 0..1 en z
    }
    for (let i = 0; i < seg; i++) { const a = 2 * i; idx.push(a, a + 1, a + 3, a, a + 3, a + 2); }
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setIndex(idx);
    geo.computeVertexNormals();

    const nx = Math.max(1, Math.round(w / paso)), ny = Math.max(1, Math.round(d / paso));
    const total = nx * ny * HOJAS;
    const colores = [C(30, 78, 44), C(44, 104, 56), C(58, 122, 62)];
    const im = new THREE.InstancedMesh(geo,
      new THREE.MeshLambertMaterial({ color: 0xffffff, side: THREE.DoubleSide }), total);
    im.frustumCulled = false;
    const o = new THREE.Object3D(), al = k => { const v = Math.sin(k * 91.7 + 13.3) * 43758.5; return v - Math.floor(v); };
    let k = 0;
    for (let i = 0; i < nx; i++) for (let j = 0; j < ny; j++) {
      const mx = cx - w / 2 + (i + al(i * 31 + j * 17)) * w / nx;
      const my = cy - d / 2 + (j + al(i * 13 + j * 29 + 5)) * d / ny;
      for (let h = 0; h < HOJAS; h++, k++) {
        const a = al(k + 1) * Math.PI * 2;                  // hacia dónde se abre la hoja
        o.position.set(mx + Math.cos(a) * 0.12, my + Math.sin(a) * 0.12, z);
        o.rotation.set(0, 0, a + Math.PI / 2);
        o.rotateX(-(0.12 + al(k + 3) * 0.5));               // se inclina hacia afuera
        const s = 0.55 + al(k + 7) * 0.45;                  // cada hoja con su altura
        o.scale.set(1.3, 1, alto * s);
        o.updateMatrix();
        im.setMatrixAt(k, o.matrix);
        im.setColorAt(k, colores[Math.floor(al(k + 9) * 3)]);
      }
    }
    im.instanceColor.needsUpdate = true;
    this.g.add(im);
  }

  // ---------- textura de tablones de madera ----------
  texturaMadera() {
    const N = 512, n = 16, w = N / n, cv = document.createElement('canvas');
    cv.width = cv.height = N;
    const c = cv.getContext('2d');
    for (let i = 0; i < n; i++) {
      const t = 0.9 + ((Math.sin(i * 12.9898) * 43758.5) % 1 + 1) % 1 * 0.2;
      c.fillStyle = `rgb(${Math.round(206 * t)},${Math.round(150 * t)},${Math.round(88 * t)})`;
      c.fillRect(i * w, 0, w, N);
      c.fillStyle = 'rgba(120,70,30,.12)';
      for (let k = 0; k < 5; k++) c.fillRect(i * w + 4 + k * 5, 0, 1, N);
      c.fillStyle = 'rgba(90,50,20,.45)';
      c.fillRect(i * w, 0, 1.5, N);
      c.fillRect(i * w + (i % 2 ? 0 : w / 2), N * 0.5, w / 2, 1.5);
    }
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping;
    t.repeat.set(this.ancho / 24, this.largo / 24);
    t.anisotropy = 4;
    return t;
  }

  // ---------- textura del panel calado: lámina blanca con el patrón de "Y" y los dibujos recortados ----------
  // pw, ph = tamaño del panel en unidades del mundo (da la proporción del lienzo).
  // Lo recortado queda transparente (alphaTest). Se lee bien visto desde la puerta (del otro lado se ve al revés).
  texturaCalada(pw, ph) {
    const S = 1.5, LW = 1024, LH = Math.round(LW * ph / pw);
    const cv = document.createElement('canvas');
    cv.width = Math.round(LW * S); cv.height = Math.round(LH * S);
    const c = cv.getContext('2d');
    c.scale(S, S);
    const BL = '#f3f4f0';

    // dibuja "recortando" la lámina
    const corta = fn => {
      c.save(); c.globalCompositeOperation = 'destination-out';
      c.strokeStyle = '#000'; c.fillStyle = '#000'; c.lineCap = 'round'; c.lineJoin = 'round';
      fn(); c.restore();
    };
    // medallón sólido con una ranura fina alrededor
    const disco = (x, y, r) => {
      c.fillStyle = BL; c.beginPath(); c.arc(x, y, r, 0, 7); c.fill();
      corta(() => { c.lineWidth = 5; c.beginPath(); c.arc(x, y, r + 1, 0, 7); c.stroke(); });
    };

    // 1) lámina blanca
    c.fillStyle = BL; c.fillRect(0, 0, LW, LH);

    // 2) patrón de "Y" de tres brazos (con orilla lisa)
    corta(() => {
      c.lineWidth = 5;
      const dx = 44, dy = 38;
      for (let j = 0, y = 20; y < LH - 20; j++, y += dy) {
        for (let x = 20 + (j % 2) * dx / 2; x < LW - 20; x += dx) {
          if (x < 26 || x > LW - 26 || y < 26) continue;
          const r = ((j + Math.round(x / dx)) % 2) * Math.PI / 3 - Math.PI / 2;
          c.beginPath();
          for (let k = 0; k < 3; k++) {
            const a = r + k * 2 * Math.PI / 3;
            c.moveTo(x, y); c.lineTo(x + Math.cos(a) * 15, y + Math.sin(a) * 15);
          }
          c.stroke();
        }
      }
    });

    // 3) medallones sólidos (tapan el patrón)
    const yT = LH * 0.14, yM = LH * 0.35, yB = LH * 0.84;
    const yy = [130, yM], at = [270, yT], br = [754, yT], ar = [894, yM], ro = [150, yB], rb = [874, yB], lg = [512, LH * 0.5];
    disco(yy[0], yy[1], 88); disco(at[0], at[1], 82); disco(br[0], br[1], 82);
    disco(ar[0], ar[1], 92); disco(ro[0], ro[1], 92); disco(rb[0], rb[1], 80); disco(lg[0], lg[1], 170);
    c.fillStyle = BL; c.fillRect(lg[0] - 175, lg[1] + 214 - 56, 350, 112);      // placa del texto TESJo

    // 4) dibujos recortados
    corta(() => {
      // yin-yang
      let [x, y] = yy;
      c.lineWidth = 6; c.beginPath(); c.arc(x, y, 68, 0, 7); c.stroke();
      c.lineWidth = 9; c.beginPath(); c.moveTo(x, y - 56); c.lineTo(x, y + 56); c.stroke();
      c.beginPath(); c.arc(x, y - 28, 10, 0, 7); c.fill(); c.beginPath(); c.arc(x, y + 28, 10, 0, 7); c.fill();

      // átomo
      [x, y] = at; c.lineWidth = 6;
      [0, Math.PI / 3, 2 * Math.PI / 3].forEach(a => { c.beginPath(); c.ellipse(x, y, 62, 22, a, 0, 7); c.stroke(); });
      c.beginPath(); c.arc(x, y, 13, 0, 7); c.fill();

      // gráfica de barras con nodos
      [x, y] = br; c.lineWidth = 5;
      [34, 66, 96, 54, 78].forEach((h, i) => c.fillRect(x - 56 + i * 24, y + 46 - h, 14, h));
      [[-50, 14], [-2, -20], [46, 0]].forEach(([a, b]) => { c.beginPath(); c.arc(x + a, y + b, 8, 0, 7); c.fill(); });

      // flecha circular con figura
      [x, y] = ar; c.lineWidth = 11;
      c.beginPath(); c.arc(x, y + 6, 56, Math.PI * 0.9, Math.PI * 2.1); c.stroke();
      c.beginPath(); c.moveTo(x + 40, y - 44); c.lineTo(x + 74, y - 8); c.lineTo(x + 28, y - 8); c.closePath(); c.fill();
      c.beginPath(); c.arc(x, y - 4, 11, 0, 7); c.fill();
      c.lineWidth = 9; c.beginPath(); c.moveTo(x, y + 8); c.lineTo(x, y + 44); c.stroke();

      // brazo robótico
      [x, y] = ro; c.lineWidth = 10;
      c.beginPath(); c.moveTo(x - 62, y + 52); c.lineTo(x - 18, y + 4); c.lineTo(x + 34, y + 20); c.lineTo(x + 62, y - 20); c.stroke();
      [[-62, 52], [-18, 4], [34, 20]].forEach(([a, b]) => { c.beginPath(); c.arc(x + a, y + b, 12, 0, 7); c.fill(); });
      c.lineWidth = 7; c.beginPath(); c.moveTo(x + 62, y - 20); c.lineTo(x + 78, y - 38); c.moveTo(x + 62, y - 20); c.lineTo(x + 82, y - 6); c.stroke();

      // rombo con flecha
      [x, y] = rb; c.lineWidth = 13;
      c.save(); c.translate(x, y); c.rotate(Math.PI / 4); c.strokeRect(-32, -32, 64, 64); c.restore();
      c.lineWidth = 8; c.beginPath(); c.moveTo(x - 52, y + 52); c.lineTo(x + 10, y - 10); c.stroke();
      c.beginPath(); c.moveTo(x + 12, y - 42); c.lineTo(x + 12, y - 8); c.lineTo(x + 46, y - 8); c.stroke();

      // LOGO TESJo: engrane, órbitas, cerro, figura, libro y texto
      [x, y] = lg;
      c.save(); c.translate(x, y);
      c.lineWidth = 24; c.beginPath(); c.arc(0, 0, 112, 0, 7); c.stroke();                // aro del engrane
      for (let i = 0; i < 16; i++) { c.save(); c.rotate(i * Math.PI / 8); c.fillRect(-12, -148, 24, 28); c.restore(); }   // dientes
      c.lineWidth = 4;
      [-0.5, 0.5].forEach(a => { c.beginPath(); c.ellipse(0, -8, 92, 30, a, 0, 7); c.stroke(); });
      c.beginPath(); c.moveTo(-96, 70); c.quadraticCurveTo(-56, 64, -20, 38); c.quadraticCurveTo(0, 28, 20, 38);
      c.quadraticCurveTo(56, 64, 96, 70); c.closePath(); c.fill();                          // cerro
      c.beginPath(); c.arc(0, -62, 11, 0, 7); c.fill();                                     // cabeza
      c.lineWidth = 15; c.beginPath(); c.moveTo(0, -44); c.lineTo(0, 0); c.stroke();
      c.lineWidth = 7;
      c.beginPath(); c.moveTo(0, -38); c.lineTo(-62, -56); c.moveTo(0, -38); c.lineTo(62, -56); c.stroke();
      c.beginPath(); c.moveTo(-3, 0); c.lineTo(-9, 38); c.moveTo(3, 0); c.lineTo(9, 38); c.stroke();
      [-1, 1].forEach(s => {                                                                // libro
        c.beginPath(); c.moveTo(0, 50); c.lineTo(s * 62, 58); c.lineTo(s * 66, 74); c.lineTo(0, 66); c.closePath(); c.fill();
      });
      c.restore();
      c.textAlign = 'center'; c.textBaseline = 'middle';
      c.font = '900 84px Poppins, system-ui, sans-serif';
      c.fillText('TESJo', x, y + 214);
    });

    const t = new THREE.CanvasTexture(cv);
    t.anisotropy = 4;
    return t;
  }

  // ---------- piso de concreto + duela ----------
  piso() {
    const g = this.g, L = this.largo, A = this.ancho, hx = L / 2, fx = this.frente;
    box(g, L + 2, A + 2, 0.6, 0, 0, 0.3, this.concreto, { noShadow: true });
    const geo = new THREE.PlaneGeometry(A - 2, L - 2);
    const m = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({ map: this.texturaMadera(), side: THREE.DoubleSide }));
    m.rotation.z = Math.PI / 2;                   // los tablones corren a lo largo de x
    m.position.z = 0.75;
    m.receiveShadow = true;
    g.add(m);

    // Franja de piso pintado de azul, de lado a lado, justo adentro de la puerta
    const za = this.zonaAzul;
    if (za > 0) box(g, za, A - 2, 0.1, fx * (hx - 1 - za / 2), 0, 0.85, this.pint, { noShadow: true });
  }

  // ---------- cancha: pintura, líneas y tableros (se arma con el largo sobre y y se gira 90°) ----------
  cancha() {
    const cg = new THREE.Group();
    cg.position.set(0, 0, 0);
    cg.rotation.z = Math.PI / 2;
    this.g.add(cg);

    const { cl, ca } = this, kd = cl * 0.21, kw = ca * 0.33;
    const z = 1.05, rf = ca * 0.12, r3 = ca * 0.45, xc = r3 * 0.95;

    // zonas pintadas
    [-1, 1].forEach(d => box(cg, kw, kd, 0.1, 0, d * (cl / 2 - kd / 2), 0.85, this.pint, { noShadow: true }));

    // líneas
    let s = rectSegs(ca, cl, z)
      .concat(lineSeg(-ca / 2, 0, ca / 2, 0, z))
      .concat(ellipseSegs(ca * 0.16, ca * 0.16, z, 0, 0, 40));   // círculo central (lleva el logo del Tec)
    [-1, 1].forEach(d => {
      const yk = d * (cl / 2 - kd), yb = d * (cl / 2 - 2.2);
      s = s.concat(rectSegs(kw, kd, z, 0, d * (cl / 2 - kd / 2)))
           .concat(ellipseSegs(rf, rf, z, 0, yk, 24))
           .concat(ellipseSegs(1.1, 1.1, z, 0, yb, 14));
      const a = Math.asin(xc / r3), dyc = Math.sqrt(r3 * r3 - xc * xc), arco = [];
      for (let i = 0; i <= 20; i++) {
        const t = -a + 2 * a * i / 20;
        arco.push([r3 * Math.sin(t), yb - d * r3 * Math.cos(t)]);
      }
      s = s.concat(polySegs(arco, z, false));
      [-1, 1].forEach(sx => { s = s.concat(lineSeg(sx * xc, yb - d * dyc, sx * xc, d * cl / 2, z)); });
    });
    lines(cg, s, 0xf6f6f2, 1);

    // tableros y aros
    [-1, 1].forEach(d => {
      const t = new THREE.Group();
      t.position.set(0, d * (cl / 2), 0);
      cg.add(t);
      const yp = d * 3.6, HA = this.alturaAro;
      box(t, 0.9, 0.9, HA + 2, 0, yp, (HA + 2) / 2, C(90, 90, 100));
      box(t, 0.5, 3.8, 0.5, 0, yp - d * 1.8, HA + 2, C(90, 90, 100));
      box(t, 5.6, 0.25, 3.4, 0, -d * 0.8, HA + 1, C(250, 250, 250), { edge: 0x555a66, edgeOpacity: .7 });
      box(t, 2.2, 0.28, 1.6, 0, -d * 0.7, HA + 0.6, C(210, 60, 50), { noShadow: true });
      const aro = new THREE.Mesh(new THREE.TorusGeometry(1.1, 0.14, 6, 18), new THREE.MeshBasicMaterial({ color: C(255, 120, 0) }));
      aro.position.set(0, -d * 2.2, HA);
      t.add(aro);
    });
  }

  // ---------- logo del Tec pintado en el círculo central de la cancha ----------
  // Va pintado en el piso, con el texto "TESJo" legible desde la puerta mirando hacia adentro.
  logoCentro() {
    const R = this.ca * 0.16, N = 512, cv = document.createElement('canvas');
    cv.width = cv.height = N;
    const c = cv.getContext('2d');
    c.translate(0, N); c.scale(1, -1);                     // el piso se ve volteado en vertical: se compensa
    const blanco = '#f4f5f1', azul = '#1b3a8a', gris = '#9a9fa6';

    // disco blanco con aro azul
    c.fillStyle = blanco; c.beginPath(); c.arc(256, 256, 250, 0, 7); c.fill();
    c.strokeStyle = azul; c.lineWidth = 14; c.beginPath(); c.arc(256, 256, 236, 0, 7); c.stroke();

    // emblema: engrane, órbitas, anillo, cerro, figura y libro
    c.save(); c.translate(256, 205); c.scale(1.5, 1.5);
    c.fillStyle = gris;
    for (let i = 0; i < 12; i++) { c.save(); c.translate(0, 8); c.rotate(i * Math.PI / 6); c.fillRect(-10, -92, 20, 18); c.restore(); }
    c.beginPath(); c.arc(0, 8, 78, 0, 7); c.fill();
    c.fillStyle = blanco; c.beginPath(); c.arc(0, 8, 58, 0, 7); c.fill();
    c.strokeStyle = '#7c86b0'; c.lineWidth = 2;
    [-0.5, 0.5].forEach(a => { c.beginPath(); c.ellipse(0, -2, 62, 20, a, 0, 7); c.stroke(); });
    c.strokeStyle = azul; c.lineWidth = 7;
    c.beginPath(); c.arc(0, 0, 58, 0.15 * Math.PI, 0.85 * Math.PI, true); c.stroke();
    c.fillStyle = azul;
    c.beginPath(); c.moveTo(-76, 54); c.quadraticCurveTo(-42, 50, -14, 30); c.quadraticCurveTo(0, 22, 14, 30);
    c.quadraticCurveTo(42, 50, 76, 54); c.closePath(); c.fill();
    c.strokeStyle = azul; c.fillStyle = azul; c.lineCap = 'round';
    c.beginPath(); c.arc(0, -38, 7, 0, 7); c.fill();
    c.lineWidth = 11; c.beginPath(); c.moveTo(0, -27); c.lineTo(0, 0); c.stroke();
    c.lineWidth = 5;
    c.beginPath(); c.moveTo(0, -24); c.lineTo(-42, -36); c.moveTo(0, -24); c.lineTo(42, -36); c.stroke();
    c.beginPath(); c.moveTo(-2, 0); c.lineTo(-6, 28); c.moveTo(2, 0); c.lineTo(6, 28); c.stroke();
    c.fillStyle = blanco; c.lineWidth = 3; c.lineJoin = 'round';
    [-1, 1].forEach(s => {
      c.beginPath(); c.moveTo(0, 38); c.lineTo(s * 44, 44); c.lineTo(s * 48, 56); c.lineTo(0, 50);
      c.closePath(); c.fill(); c.stroke();
    });
    c.restore();

    // texto
    c.fillStyle = azul; c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = '900 76px Poppins, system-ui, sans-serif';
    c.fillText('TESJo', 256, 420);

    const tex = new THREE.CanvasTexture(cv);
    tex.anisotropy = 4;
    const m = new THREE.Mesh(new THREE.PlaneGeometry(2 * R, 2 * R), new THREE.MeshLambertMaterial({
      map: tex, transparent: true, depthWrite: false,
      polygonOffset: true, polygonOffsetFactor: -2, polygonOffsetUnits: -2 }));
    m.rotation.z = this.frente < 0 ? Math.PI / 2 : -Math.PI / 2;     // el texto se lee desde la puerta
    m.position.set(0, 0, 0.96);
    m.receiveShadow = true;
    this.g.add(m);
  }

  // ---------- gradas en "L": cada escalón es una L continua (frente + muros largos) con esquina unida ----------
  crearGradas() {
    const L = this.largo, hx = L / 2, hy = this.ancho / 2, fx = this.frente, PW = this.PW;
    const COL = Math.min(this.gradasCol, Math.round(L / 23));   // hasta qué columna llegan por los muros largos
    const sepCol = L / Math.round(L / 23);
    const dFin = sepCol * (COL - 1);                   // distancia desde el extremo del frente hasta esa columna
    const E = 3.2, N = 3;                              // ancho de cada escalón y número de escalones
    const yPared = hy - 1.6;                           // cara interior de las columnas (muros largos)
    const yPuerta = PW / 2 + 1.5;                      // donde terminan junto a la puerta
    const colores = k => k % 2 ? C(120, 170, 235) : C(150, 190, 245);
    const borde = { edge: 0x5d7fb0, edgeOpacity: .6 };

    // k = 0 es el escalón más alto (pegado a las paredes) y k = N-1 el más bajo
    for (let k = 0; k < N; k++) {
      const a = E * k, b = E * (k + 1);
      const h = 1.3 * (N - k);
      const col = colores(N - 1 - k);

      // Tramo del frente: de la puerta hasta la esquina, llega justo a la cara de la columna
      // En el lado que no lleva gradas largas, todos los escalones llegan hasta la pared
      const yLo = yPuerta;
      const xF = fx * (hx - 1 - (a + b) / 2);
      [-1, 1].forEach(s => {
        const yHi = this.ladosGradasLargas.includes(s) ? yPared - a : yPared;
        box(this.g, E, yHi - yLo, h, xF, s * (yLo + yHi) / 2, 0.6 + h / 2, col, borde);
      });

      // Tramo largo: empieza donde termina el del frente y sigue hasta la columna COL
      const largo = dFin - (1 + b);
      if (largo > 0) {
        const xL = fx * (hx - (1 + b + dFin) / 2);
        const yL = yPared - (a + b) / 2;
        this.ladosGradasLargas.forEach(s => {
          box(this.g, largo, E, h, xL, s * yL, 0.6 + h / 2, col, borde);
        });
      }
    }
  }

  // ---------- muros, columnas, vidrio y techo ----------
  estructura() {
    const g = this.g, L = this.largo, A = this.ancho, { HW, HV, HF, H, PW, PH } = this;
    const hx = L / 2, hy = A / 2, fx = this.frente;
    const borde = { edge: 0x9a9a92, edgeOpacity: .35 };

    // Muros blancos
    [-1, 1].forEach(s => box(g, L, 1, HW, 0, s * (hy - 0.5), HW / 2, this.muro, borde));
    box(g, 1, A, HW, -fx * (hx - 0.5), 0, HW / 2, this.muro, borde);               // extremo de atrás
    const lado = (A - PW) / 2;                                                       // extremo del frente, con hueco de puerta
    [-1, 1].forEach(s => box(g, 1, lado, HW, fx * (hx - 0.5), s * (PW / 2 + lado / 2), HW / 2, this.muro, borde));
    box(g, 1, PW, HW - PH, fx * (hx - 0.5), 0, PH + (HW - PH) / 2, this.muro, borde);

    // Banda de vidrio en los cuatro lados
    const zV = HW + HV / 2;
    [-1, 1].forEach(s => {
      box(g, L, 0.3, HV, 0, s * (hy - 0.5), zV, this.vidrio, { noShadow: true });
      box(g, 0.3, A, HV, s * (hx - 0.5), 0, zV, this.vidrio, { noShadow: true });
    });

    // Columnas blancas
    const n = Math.round(L / 23);
    for (let i = 0; i <= n; i++) [-1, 1].forEach(s =>
      box(g, 2.2, 2.6, H, -hx + L * i / n, s * (hy - 0.3), H / 2, this.blanco, borde));
    [-1, 1].forEach(e => [-1, 1].forEach(s =>
      box(g, 2.6, 2.2, H, e * (hx - 0.3), s * A / 6, H / 2, this.blanco, borde)));

    // Techo: cielo oscuro, vigas vistas desde afuera, línea blanca y faldón azul
    box(g, L - 1, A - 1, 0.5, 0, 0, H - 0.25, this.techoInt, { noShadow: true });
    const v = [];
    for (let i = 0; i <= n; i++) {
      const x = -hx + L * i / n;
      v.push(x, -hy + 1, H - 0.6, x, hy - 1, H - 0.6);
      if (i < n) {
        const x2 = -hx + L * (i + 1) / n;
        [-1, 1].forEach(s => v.push(x, s * (hy - 1), H - 0.6, (x + x2) / 2, 0, H - 0.6, (x + x2) / 2, 0, H - 0.6, x2, s * (hy - 1), H - 0.6));
      }
    }
    lines(g, v, 0x6b7380, 0.9);
    box(g, L + 2.6, A + 2.6, 0.5, 0, 0, H + 0.25, this.blanco, { noShadow: true });
    box(g, L + 2.4, A + 2.4, HF - 0.5, 0, 0, H + 0.5 + (HF - 0.5) / 2, this.azul, { edge: 0x10264f, edgeOpacity: .5 });
  }

  // ---------- muro del fondo: bloques de piedra, letrero del Tec, placa con el logo TESJo y jardinera ----------
  fondo() {
    const g = this.g, L = this.largo, A = this.ancho, hx = L / 2, fx = this.frente;
    const W = A - 3.2, Hh = this.HW - 0.6;               // ancho y alto del muro
    const cw = 2048, ch = Math.round(cw * Hh / W);
    const cv = document.createElement('canvas');
    cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);                  // el mundo está en espejo: se dibuja volteado

    // Bloques de piedra gris con junta oscura
    c.fillStyle = '#5f6366'; c.fillRect(0, 0, cw, ch);
    const fila = 36;
    for (let y = 0, r = 0; y < ch; y += fila, r++) {
      let x = -(r % 2) * 60;
      while (x < cw) {
        const bw = 110 + Math.random() * 90, t = 112 + Math.random() * 30;
        c.fillStyle = `rgb(${t},${t + 3},${t + 4})`;
        c.fillRect(x + 2, y + 2, bw - 4, fila - 4);
        x += bw;
      }
    }

    // Letrero (centrado en el muro)
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = '700 78px Poppins, system-ui, sans-serif';
    c.fillStyle = 'rgba(0,0,0,.35)';
    c.fillText('TECNOLÓGICO DE ESTUDIOS', cw * 0.5 + 3, ch * 0.36 + 3);
    c.fillText('SUPERIORES DE JOCOTITLÁN', cw * 0.5 + 3, ch * 0.54 + 3);
    c.fillStyle = '#eef0f0';
    c.fillText('TECNOLÓGICO DE ESTUDIOS', cw * 0.5, ch * 0.36);
    c.fillText('SUPERIORES DE JOCOTITLÁN', cw * 0.5, ch * 0.54);

    // Placa rectangular del Tec (a la izquierda del letrero): fondo blanco con el logo TESJo
    // lx, ly = centro de la placa en el lienzo · esc = tamaño
    {
      const lx = cw * 0.143, ly = ch * 0.33, esc = 0.75;
      const azul = '#1b2a6b', gris = '#9a9fa6';
      c.save();
      c.translate(lx, ly); c.scale(esc, esc);

      // placa blanca con marco fino
      c.fillStyle = '#f6f7f8'; c.fillRect(-100, -120, 200, 262);
      c.strokeStyle = '#2a2f36'; c.lineWidth = 4; c.strokeRect(-100, -120, 200, 262);

      // engrane gris
      c.fillStyle = gris;
      for (let i = 0; i < 12; i++) {
        c.save(); c.translate(0, 8); c.rotate(i * Math.PI / 6);
        c.fillRect(-10, -92, 20, 18);
        c.restore();
      }
      c.beginPath(); c.arc(0, 8, 78, 0, 7); c.fill();
      c.fillStyle = '#f6f7f8';
      c.beginPath(); c.arc(0, 8, 58, 0, 7); c.fill();

      // órbitas del átomo
      c.strokeStyle = '#7c86b0'; c.lineWidth = 2;
      [-0.5, 0.5].forEach(a => { c.beginPath(); c.ellipse(0, -2, 62, 20, a, 0, 7); c.stroke(); });

      // anillo azul
      c.strokeStyle = azul; c.lineWidth = 7;
      c.beginPath(); c.arc(0, 0, 58, 0.15 * Math.PI, 0.85 * Math.PI, true); c.stroke();

      // cerro
      c.fillStyle = azul;
      c.beginPath();
      c.moveTo(-76, 54);
      c.quadraticCurveTo(-42, 50, -14, 30);
      c.quadraticCurveTo(0, 22, 14, 30);
      c.quadraticCurveTo(42, 50, 76, 54);
      c.closePath(); c.fill();

      // figura con los brazos abiertos
      c.strokeStyle = azul; c.fillStyle = azul; c.lineCap = 'round';
      c.beginPath(); c.arc(0, -38, 7, 0, 7); c.fill();
      c.lineWidth = 11; c.beginPath(); c.moveTo(0, -27); c.lineTo(0, 0); c.stroke();
      c.lineWidth = 5;
      c.beginPath(); c.moveTo(0, -24); c.lineTo(-42, -36); c.moveTo(0, -24); c.lineTo(42, -36); c.stroke();
      c.beginPath(); c.moveTo(-2, 0); c.lineTo(-6, 28); c.moveTo(2, 0); c.lineTo(6, 28); c.stroke();

      // libro abierto
      c.fillStyle = '#f4f6f6'; c.strokeStyle = azul; c.lineWidth = 3; c.lineJoin = 'round';
      [-1, 1].forEach(s => {
        c.beginPath();
        c.moveTo(0, 38); c.lineTo(s * 44, 44); c.lineTo(s * 48, 56); c.lineTo(0, 50);
        c.closePath(); c.fill(); c.stroke();
      });

      // texto
      c.fillStyle = '#1a2a8a'; c.textAlign = 'center'; c.textBaseline = 'middle';
      c.font = '900 60px Poppins, system-ui, sans-serif';
      c.fillText('TESJo', 0, 108);
      c.restore();
    }

    const tex = new THREE.CanvasTexture(cv);
    tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(W, Hh);
    geo.rotateX(Math.PI / 2);
    geo.rotateZ(fx > 0 ? Math.PI / 2 : -Math.PI / 2);    // la cara mira hacia la puerta
    const m = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({
      map: tex, emissive: C(40, 40, 40), side: THREE.DoubleSide }));
    m.position.set(-fx * (hx - 1.75), 0, 0.6 + Hh / 2);
    m.receiveShadow = true;
    g.add(m);

    // Jardinera con plantas al pie del muro
    const xj = -fx * (hx - 3.2), wj = A - 8, HJ = 1.2;
    box(g, 2.6, wj, HJ, xj, 0, 0.6 + HJ / 2, this.blanco, { edge: 0x9a9a92, edgeOpacity: .4 });
    box(g, 2.8, wj + 0.2, 0.3, xj, 0, 0.6 + HJ, this.azul, { noShadow: true });
    this.pasto(xj, 0, 2, wj - 1, 0.6 + HJ + 0.15, 2.4, 1.4);
  }

  // ---------- puerta de vidrio y techito de celosía ----------
  entrada() {
    const g = this.g, L = this.largo, hx = L / 2, hy = this.ancho / 2, fx = this.frente;
    const { PW, PH } = this;
    const X = d => fx * (hx + d), xp = fx * (hx - 0.5);

    // Puerta: dos hojas de vidrio con marco y jaladeras largas
    const hojaW = (PW - 1) / 2;
    [-1, 1].forEach(s => {
      const cy = s * (hojaW / 2 + 0.25);
      box(g, 0.2, hojaW, PH, xp, cy, PH / 2 + 0.3, this.vidrio, { noShadow: true, edge: 0x2a3038, edgeOpacity: .7 });
      box(g, 0.4, hojaW, 0.4, xp, cy, PH + 0.1, this.metal, { noShadow: true });
      box(g, 0.4, hojaW, 0.4, xp, cy, 0.5, this.metal, { noShadow: true });
      box(g, 0.4, 0.4, PH, xp, cy - s * hojaW / 2, PH / 2 + 0.3, this.metal, { noShadow: true });
      box(g, 0.4, 0.4, PH, xp, cy + s * hojaW / 2, PH / 2 + 0.3, this.metal, { noShadow: true });
      box(g, 0.5, 0.4, 5, X(0.5), s * 0.9, 7.5, this.metal, { noShadow: true });      // jaladera larga
    });

    // Techito de celosía blanca (inclinado hacia afuera)
    const CW = 28, CD = 15, z0 = 18, z1 = 16.6, T = 0.9;
    const Z = d => z0 + (z1 - z0) * d / CD;
    [-1, 1].forEach(s => [0, T].forEach(dz => this.barra([X(0), s * CW / 2, Z(0) + dz], [X(CD), s * CW / 2, Z(CD) + dz], 0.35, this.blanco)));
    [0, CD].forEach(d => [0, T].forEach(dz => this.barra([X(d), -CW / 2, Z(d) + dz], [X(d), CW / 2, Z(d) + dz], 0.35, this.blanco)));
    const s = [], nd = 6, ny = 8, dd = CD / nd, dy = CW / ny;
    for (let i = 0; i <= nd; i++) { s.push(X(i * dd), -CW / 2, Z(i * dd) + T, X(i * dd), CW / 2, Z(i * dd) + T); }
    for (let j = 0; j <= ny; j++) { s.push(X(0), -CW / 2 + j * dy, Z(0) + T, X(CD), -CW / 2 + j * dy, Z(CD) + T); }
    for (let j = 0; j < ny; j++) for (let i = 0; i < nd; i++)
      s.push(X(i * dd), -CW / 2 + j * dy, Z(i * dd) + T, X((i + 1) * dd), -CW / 2 + (j + 1) * dy, Z((i + 1) * dd) + T);
    [-1, 1].forEach(sd => {
      for (let i = 0; i < nd; i++)
        s.push(X(i * dd), sd * CW / 2, Z(i * dd), X((i + 1) * dd), sd * CW / 2, Z((i + 1) * dd) + T,
               X((i + 1) * dd), sd * CW / 2, Z((i + 1) * dd), X(i * dd), sd * CW / 2, Z(i * dd) + T);
    });
    lines(g, s, 0xffffff, 1);

    // Dos postes blancos con pie azul
    [-1, 1].forEach(sd => {
      const alto = Z(CD) + 0.2;
      box(g, 0.9, 0.9, alto, X(CD - 1.2), sd * (CW / 2 - 1.5), alto / 2, this.blanco, { edge: 0x888c94, edgeOpacity: .5 });
      box(g, 1.3, 1.3, 1.6, X(CD - 1.2), sd * (CW / 2 - 1.5), 0.8, this.azul);
    });

    // Andador de concreto con filo amarillo
    const lp = 46, wp = PW + 6, cx = X(lp / 2 + 1);
    box(g, lp, wp, 0.5, cx, 0, 0.25, this.concreto, { noShadow: true });
    [-1, 1].forEach(sd => box(g, lp, 0.7, 0.6, cx, sd * (wp / 2 + 0.3), 0.3, cAmarillo, { noShadow: true }));
    const j = [];
    for (let d = 8; d < lp; d += 8) j.push(X(d), -wp / 2, 0.52, X(d), wp / 2, 0.52);
    lines(g, j, 0x8c8c86, 0.8);
  }

  // ---------- panel blanco calado (como el de la foto): parado en una jardinera de piedra, ya adentro de la puerta ----------
  panelCalado() {
    const g = this.g, hx = this.largo / 2, fx = this.frente, pw = this.panelAncho, ph = this.panelAlto;
    const xp = fx * (hx - 1 - this.panelDist);
    const yp = this.panelY, HB = 2.4, DB = 6, zb = 0.9 + HB + 0.4;               // alto de la jardinera y base del panel
    const borde = { edge: 0x9a9a92, edgeOpacity: .4 };

    // Jardinera de piedra oscura con remate claro y pasto
    box(g, DB, pw + 2, HB, xp, yp, 0.9 + HB / 2, C(78, 84, 88), { edge: 0x2c3236, edgeOpacity: .5 });
    box(g, DB + 0.6, pw + 2.6, 0.4, xp, yp, 0.9 + HB + 0.2, C(206, 206, 198), { noShadow: true });
    this.pasto(xp, yp, DB - 1.4, pw - 1, zb, 2.4, 1.4);

    // Lámina calada (lo recortado es transparente)
    const geo = new THREE.PlaneGeometry(pw, ph);
    geo.rotateX(Math.PI / 2);
    geo.rotateZ(fx < 0 ? Math.PI / 2 : -Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({
      map: this.texturaCalada(pw, ph), alphaTest: 0.5, side: THREE.DoubleSide }));
    m.position.set(xp, yp, zb + ph / 2);
    m.receiveShadow = true;
    g.add(m);

    // Marco blanco
    [-1, 1].forEach(s => box(g, 1.4, 1.2, ph + 1, xp, yp + s * (pw / 2 + 0.6), zb + ph / 2, this.blanco, borde));
    box(g, 1.4, pw + 2.4, 1, xp, yp, zb + ph + 0.5, this.blanco, borde);
  }

  // ---------- logo de los LOBOS (cabeza de lobo roja sobre escudo azul) ----------
  // Se dibuja volteado (el mundo está en espejo) para que se lea bien visto desde adentro del muro sur.
  texturaLobos() {
    const cw = 512, ch = 560, cv = document.createElement('canvas');
    cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);
    c.lineJoin = 'round';
    const oscuro = '#161c2c';

    // escudo azul
    const gr = c.createLinearGradient(0, 250, 0, 525);
    gr.addColorStop(0, '#5a9be0'); gr.addColorStop(1, '#2459ad');
    c.beginPath(); c.moveTo(60, 250); c.lineTo(452, 250);
    c.quadraticCurveTo(452, 440, 256, 525); c.quadraticCurveTo(60, 440, 60, 250); c.closePath();
    c.fillStyle = gr; c.fill(); c.lineWidth = 12; c.strokeStyle = oscuro; c.stroke();

    const poly = (pts, fill, trazo) => {
      c.beginPath(); pts.forEach(([x, y], i) => i ? c.lineTo(x, y) : c.moveTo(x, y)); c.closePath();
      c.fillStyle = fill; c.fill();
      if (trazo) { c.lineWidth = 8; c.strokeStyle = oscuro; c.stroke(); }
    };
    // cabeza de lobo
    poly([[256,90],[300,70],[345,20],[360,115],[405,150],[385,215],[330,270],[300,330],[256,350],
          [212,330],[182,270],[127,215],[107,150],[152,115],[167,20],[212,70]], '#d4202a', true);
    poly([[256,200],[300,230],[285,290],[256,322],[227,290],[212,230]], '#eceeee');          // hocico
    poly([[190,160],[238,176],[226,192],[186,182]], '#ffffff');                              // ojos
    poly([[322,160],[274,176],[286,192],[326,182]], '#ffffff');
    poly([[240,296],[272,296],[256,316]], oscuro);                                           // nariz

    // texto
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = 'italic 900 112px Poppins, system-ui, sans-serif';
    c.lineWidth = 20; c.strokeStyle = oscuro; c.strokeText('LOBOS', 256, 372);
    c.lineWidth = 10; c.strokeStyle = '#ffffff'; c.strokeText('LOBOS', 256, 372);
    c.fillStyle = '#d4202a'; c.fillText('LOBOS', 256, 372);
    c.font = '900 62px Poppins, system-ui, sans-serif';
    c.lineWidth = 8; c.strokeStyle = oscuro; c.strokeText('TESJo', 256, 460);
    c.fillStyle = '#ffffff'; c.fillText('TESJo', 256, 460);

    const t = new THREE.CanvasTexture(cv);
    t.anisotropy = 4;
    return t;
  }

  // ---------- logo del TESJo (engrane, anillo con átomo, figura sobre el cerro, libro, texto y nombre completo) ----------
  texturaLogoTESJo() {
    const cw = 512, ch = 620, cv = document.createElement('canvas');
    cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);
    const azul = '#1b2f7a', gris = '#9a9fa6';

    c.save();
    c.translate(256, 235); c.scale(1.9, 1.9);

    // engrane gris
    c.fillStyle = gris;
    for (let i = 0; i < 12; i++) {
      c.save(); c.translate(0, 8); c.rotate(i * Math.PI / 6);
      c.fillRect(-10, -92, 20, 18);
      c.restore();
    }
    c.beginPath(); c.arc(0, 8, 78, 0, 7); c.fill();
    c.save(); c.globalCompositeOperation = 'destination-out';
    c.beginPath(); c.arc(0, 8, 58, 0, 7); c.fill();
    c.restore();

    // órbitas del átomo
    c.strokeStyle = '#7c86b0'; c.lineWidth = 2;
    [-0.5, 0.5].forEach(a => { c.beginPath(); c.ellipse(0, -2, 62, 20, a, 0, 7); c.stroke(); });

    // anillo azul
    c.strokeStyle = azul; c.lineWidth = 7;
    c.beginPath(); c.arc(0, 0, 58, 0.15 * Math.PI, 0.85 * Math.PI, true); c.stroke();

    // cerro
    c.fillStyle = azul;
    c.beginPath();
    c.moveTo(-76, 54); c.quadraticCurveTo(-42, 50, -14, 30); c.quadraticCurveTo(0, 22, 14, 30);
    c.quadraticCurveTo(42, 50, 76, 54); c.closePath(); c.fill();

    // figura con los brazos abiertos
    c.strokeStyle = azul; c.fillStyle = azul; c.lineCap = 'round';
    c.beginPath(); c.arc(0, -38, 7, 0, 7); c.fill();
    c.lineWidth = 11; c.beginPath(); c.moveTo(0, -27); c.lineTo(0, 0); c.stroke();
    c.lineWidth = 5;
    c.beginPath(); c.moveTo(0, -24); c.lineTo(-42, -36); c.moveTo(0, -24); c.lineTo(42, -36); c.stroke();
    c.beginPath(); c.moveTo(-2, 0); c.lineTo(-6, 28); c.moveTo(2, 0); c.lineTo(6, 28); c.stroke();

    // libro abierto
    c.fillStyle = '#f4f6f6'; c.strokeStyle = azul; c.lineWidth = 3; c.lineJoin = 'round';
    [-1, 1].forEach(s => {
      c.beginPath();
      c.moveTo(0, 38); c.lineTo(s * 44, 44); c.lineTo(s * 48, 56); c.lineTo(0, 50);
      c.closePath(); c.fill(); c.stroke();
    });
    c.restore();

    // texto
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.fillStyle = '#1a2a8a';
    c.font = '900 112px Poppins, system-ui, sans-serif';
    c.fillText('TESJo', 256, 440);
    c.fillStyle = '#6a7078';
    c.font = '700 31px Poppins, system-ui, sans-serif';
    c.fillText('TECNOLÓGICO DE ESTUDIOS', 256, 520);
    c.fillText('SUPERIORES DE JOCOTITLÁN', 256, 560);

    const t = new THREE.CanvasTexture(cv);
    t.anisotropy = 4;
    return t;
  }

  // ---------- hoja de la puerta: blanca con el patrón de "Y", letrero ACCESO 1 y el emblema abajo ----------
  // Se dibuja volteado (el mundo está en espejo) para que se lea bien desde los dos lados del muro.
  texturaPuerta(w, h, rotulo) {
    const cw = 512, ch = Math.round(cw * h / w), cv = document.createElement('canvas');
    cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);
    const blanco = '#f1f2ee', oscuro = '#5c6068', taupe = '#6b5f50';
    c.fillStyle = blanco; c.fillRect(0, 0, cw, ch);

    // patrón de "Y" de tres brazos
    c.strokeStyle = oscuro; c.lineWidth = 7; c.lineCap = 'round';
    const dx = 64, dy = 56;
    for (let j = 0, y = 24; y < ch - 10; j++, y += dy) {
      for (let x = 24 + (j % 2) * dx / 2; x < cw - 10; x += dx) {
        const r = ((j + Math.round(x / dx)) % 2) * Math.PI / 3 - Math.PI / 2;
        c.beginPath();
        for (let k = 0; k < 3; k++) {
          const a = r + k * 2 * Math.PI / 3;
          c.moveTo(x, y); c.lineTo(x + Math.cos(a) * 22, y + Math.sin(a) * 22);
        }
        c.stroke();
      }
    }

    // letrero
    c.fillStyle = blanco; c.fillRect(24, 38, cw - 48, 100);
    c.fillStyle = '#3b4350'; c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = '900 66px Poppins, system-ui, sans-serif';
    c.fillText(rotulo || 'ACCESO 1', cw / 2, 90);

    // emblema abajo: aro con figura sobre el cerro
    const ex = cw / 2, ey = ch - 150;
    c.fillStyle = blanco; c.beginPath(); c.arc(ex, ey, 132, 0, 7); c.fill();
    c.strokeStyle = taupe; c.lineWidth = 9;
    c.beginPath(); c.arc(ex, ey, 112, 0, 7); c.stroke();
    c.fillStyle = taupe;
    c.beginPath(); c.moveTo(ex - 100, ey + 72); c.quadraticCurveTo(ex - 40, ey + 56, ex, ey + 18);
    c.quadraticCurveTo(ex + 40, ey + 56, ex + 100, ey + 72); c.closePath(); c.fill();     // cerro
    c.strokeStyle = taupe; c.lineCap = 'round';
    c.beginPath(); c.arc(ex, ey - 52, 11, 0, 7); c.fill();                                // cabeza
    c.lineWidth = 15; c.beginPath(); c.moveTo(ex, ey - 36); c.lineTo(ex, ey + 14); c.stroke();
    c.lineWidth = 8;
    c.beginPath(); c.moveTo(ex, ey - 30); c.lineTo(ex - 56, ey - 62); c.moveTo(ex, ey - 30); c.lineTo(ex + 56, ey - 62); c.stroke();

    const t = new THREE.CanvasTexture(cv);
    t.anisotropy = 4;
    return t;
  }

  // ---------- muro sur: puerta ACCESO 1, logo de los Lobos y logo del TESJo (se ven desde adentro de la cancha) ----------
  muroSur() {
    const g = this.g, hy = this.ancho / 2;
    const yIn = hy - 1;                                   // cara interior del muro sur
    const borde = { edge: 0x9a9a92, edgeOpacity: .4 };

    // Puerta "ACCESO 1": marco gris claro y hoja blanca con el patrón de "Y", por dentro y por fuera
    const PWd = 8, PHd = 11, z0 = 0.6;
    const wH = PWd - 0.4, hH = PHd - 0.4;
    [[this.puertaX, 'ACCESO 1'], [this.puerta2X, 'ACCESO 2']].forEach(([xd, rotulo]) => {
    const texP = this.texturaPuerta(wH, hH, rotulo);
    [[yIn, -1], [hy, 1]].forEach(([yb, d]) => {
      const p = o => yb + d * o;
      box(g, PWd + 1.2, 0.4, PHd + 0.6, xd, p(0.2), z0 + (PHd + 0.6) / 2, C(190, 194, 198), borde);   // marco
      box(g, wH, 0.3, hH, xd, p(0.5), z0 + hH / 2, C(236, 238, 234));                                  // hoja
      const geo = new THREE.PlaneGeometry(wH - 0.1, hH - 0.1);
      geo.rotateX(Math.PI / 2);
      if (d > 0) geo.rotateZ(Math.PI);                                                                 // por fuera mira al norte
      const dm = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({
        map: texP, emissive: C(30, 30, 30), polygonOffset: true, polygonOffsetFactor: -2, polygonOffsetUnits: -2 }));
      dm.position.set(xd, p(0.68), z0 + hH / 2);
      g.add(dm);
      box(g, 5, 0.4, 0.4, xd, p(0.9), z0 + 4.6, this.metal, { noShadow: true });                      // barra
      box(g, 0.4, 0.5, 2.6, xd + 2.8, p(0.9), z0 + 4.6, this.metal, { noShadow: true });              // manija
    });
    });

    // Logos pegados al muro (por dentro)
    const decal = (tex, w, h, x, zc) => {
      const geo = new THREE.PlaneGeometry(w, h);
      geo.rotateX(Math.PI / 2);                            // la cara mira hacia adentro de la cancha
      const m = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({
        map: tex, transparent: true, depthWrite: false, emissive: C(34, 34, 34),
        polygonOffset: true, polygonOffsetFactor: -2, polygonOffsetUnits: -2 }));
      m.position.set(x, yIn - 0.06, zc);
      g.add(m);
    };
    decal(this.texturaLobos(), 10, 10.9, this.lobosX, 9.6);
    decal(this.texturaLogoTESJo(), 9, 10.9, this.logoX, 9.6);
  }

  // ---------- jardineras con pasto oscuro ----------
  jardineras() {
    const g = this.g, L = this.largo, A = this.ancho, hx = L / 2, hy = A / 2, fx = this.frente, PW = this.PW;
    const X = d => fx * (hx + d);
    const GR = 3.4, HJ = 2.2, ZB = HJ + 0.25;          // grosor, altura y altura del borde azul
    const borde = { edge: 0x9a9a92, edgeOpacity: .4 };

    // Costado: solo el lado norte (carretera), recorre todo el largo y cubre las esquinas
    const lc = L + 2 * (GR + 0.7);
    [-1].forEach(s => {
      const yc = s * (hy + 0.7 + GR / 2);
      box(g, lc, GR, HJ, 0, yc, HJ / 2, this.blanco, borde);
      box(g, lc + 0.3, GR + 0.3, 0.5, 0, yc, ZB, this.azul);
      this.pasto(0, yc, lc - 1, GR - 0.8, HJ + 0.5, 4.5, 1.1);
    });

    // Frente: van de la puerta hasta la esquina del edificio
    const y0 = PW / 2 + 2, y1 = hy + 0.7, w = y1 - y0, yc0 = (y0 + y1) / 2;
    [-1, 1].forEach(s => {
      box(g, GR, w, HJ, X(0.7 + GR / 2), s * yc0, HJ / 2, this.blanco, borde);
      box(g, GR + 0.3, w + 0.15, 0.5, X(0.7 + GR / 2), s * yc0, ZB, this.azul);
      this.pasto(X(0.7 + GR / 2), s * yc0, GR - 0.8, w - 1, HJ + 0.5, 4.5, 1.1);
    });
  }

  // ---------- farola ----------
  extras() {
    const L = this.largo, hy = this.ancho / 2;
    const p = this.aMundo(L * 0.18, -(hy + 12));
    lampara(p[0], p[1], 0.5, 24);
  }
}

// frente: -1 = la puerta mira al oeste · 1 = mira al este.
const duela1 = new Duela({ x: -18, y: 809, giro: 0, frente: -1 });

// =====================================================================
//  PLAZA, ANDADORES Y GLORIETAS DE LADRILLO (al sur de la carretera oeste, frente a la Duela)
//  Recreada del plano aéreo: andador de concreto, jardín en gota, glorieta con espiral,
//  glorieta de ladrillo, círculo de concreto, pinos, árboles y un peatón que camina.
//  K = unidades del mapa por píxel del plano · X_CAM = eje del andador principal.
//  P(u, v) convierte un punto del plano (u → derecha, v → abajo) a coordenadas del mapa.
// =====================================================================
let actualizarPeatonPlaza = function () {};
let actualizarBandera = function () {};
(function plazaAndadores() {
  const K = 0.72, X_CAM = -215, W_P = 22;      
  let yR = 735, mejor = 1e9;
  rutaCarreteraOeste.forEach(p => { const d = Math.abs(p[0] - X_CAM); if (d < mejor) { mejor = d; yR = p[1]; } });
  const P = (u, v) => [X_CAM - K * (v - 206), yR + K * (u - 130)];
  const PP = arr => arr.map(p => P(p[0], p[1]));
  let semilla = 11;
  const az = () => { semilla = (semilla * 16807) % 2147483647; return (semilla - 1) / 2147483646; };

  const cConc = C(189, 188, 182), cConcOsc = C(116, 118, 122), cJunta = 0x8c8c86;
  const aXY = pts => pts.map(p => new THREE.Vector2(p[0], p[1]));

  // ---------- Ladrillo rojo ----------
  const texLad = (function () {
    const cv = document.createElement('canvas'); cv.width = cv.height = 128;
    const g = cv.getContext('2d');
    g.fillStyle = 'rgb(122,92,84)'; g.fillRect(0, 0, 128, 128);
    for (let r = 0; r < 16; r++) for (let q = -1; q < 8; q++) {
      const t = 0.82 + az() * 0.3, x = q * 16 + (r % 2) * 8;
      g.fillStyle = 'rgb(' + Math.round(178 * t) + ',' + Math.round(84 * t) + ',' + Math.round(64 * t) + ')';
      g.fillRect(x + 1, r * 8 + 1, 14, 6);
    }
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(1 / 10, 1 / 10); t.anisotropy = 4;
    return t;
  })();
  const matLad = new THREE.MeshLambertMaterial({ map: texLad, side: THREE.DoubleSide });
  const matTierra = new THREE.MeshLambertMaterial({ color: C(150, 128, 98), side: THREE.DoubleSide });

  // ---------- Utilidades de relleno ----------
  function relleno(pts, z, material) {
    const m = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(aXY(pts))), material);
    m.position.z = z; m.receiveShadow = true; world.add(m); return m;
  }
  const disco = (cx, cy, r, z, material) => relleno(circ(cx, cy, r, 0, 64), z, material);
  function corona(cx, cy, r1, r2, z, material) {
    const sh = new THREE.Shape(aXY(circ(cx, cy, r2, 0, 64)));
    sh.holes.push(new THREE.Path(aXY(circ(cx, cy, r1, 0, 64))));
    const m = new THREE.Mesh(new THREE.ShapeGeometry(sh), material);
    m.position.z = z; m.receiveShadow = true; world.add(m); return m;
  }
  function muro(pts, z0, z1, color) {
    addStrip(world, pts.map(p => [p[0], p[1], z0]), pts.map(p => [p[0], p[1], z1]), color, true);
  }
  function bandaLadrillo(a, b, ancho) {
    const dx = b[0] - a[0], dy = b[1] - a[1], l = Math.hypot(dx, dy), nx = -dy / l * ancho / 2, ny = dx / l * ancho / 2;
    relleno([[a[0] + nx, a[1] + ny], [b[0] + nx, b[1] + ny], [b[0] - nx, b[1] - ny], [a[0] - nx, a[1] - ny]], 0.5, matLad);
  }

  // ---------- 1) Andador principal de concreto (continúa el camino de adoquín al otro lado de la calle) ----------
  const yIni = yR + 15.0, yFin = P(472, 206)[1];
  box(world, W_P, yFin - yIni, 0.5, X_CAM, (yIni + yFin) / 2, 0.25, cConc, { noShadow: true });
  [-1, 1].forEach(sd => box(world, 0.8, yFin - yIni, 0.6, X_CAM + sd * (W_P / 2 + 0.4), (yIni + yFin) / 2, 0.3, cBordillo, { noShadow: true }));
  (function juntas() {
    const j = [];
    for (let y = yIni + 8; y < yFin - 2; y += 8) j.push(X_CAM - W_P / 2, y, 0.52, X_CAM + W_P / 2, y, 0.52);
    j.push(X_CAM, yIni, 0.52, X_CAM, yFin, 0.52);
    lines(world, j, cJunta, 0.8);
  })();
  // ---------- Paso peatonal amarillo/blanco (ancho del adoquín = 44, cruza toda la calzada) ----------
  const NF = 17, WF = 44 / NF;
  for (let k = 0; k < NF; k++)
    box(world, WF * 0.8, 20, 0.1, -226 + WF * (k + 0.5), yR, 0.3, k % 2 ? 0xffffff : 0xf2c500, { noShadow: true });

  // ---------- Cuadro de adoquín al sur de la calle (igual al del lado norte) ----------
  const texAdo = (function () {
    const cv = document.createElement('canvas'); cv.width = cv.height = 128;
    const g = cv.getContext('2d');
    g.fillStyle = 'rgb(112,100,96)'; g.fillRect(0, 0, 128, 128);
    for (let r = 0; r < 16; r++) for (let q = -1; q < 8; q++) {
      const t = 0.5 + az() * 0.5, x = q * 16 + (r % 2) * 8;
      g.fillStyle = 'rgb(' + Math.round(150 * t + 40) + ',' + Math.round(98 * t + 36) + ',' + Math.round(88 * t + 32) + ')';
      g.fillRect(x + 1, r * 8 + 1, 14, 6);
    }
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(1 / 12, 1 / 12); t.anisotropy = 4;
    return t;
  })();
  const PAD_X0 = -226, PAD_X1 = -182, PAD_Y0 = yR + 15.1, PAD_Y1 = yR + 15.1 + 43;
  const pad = new THREE.Mesh(
    new THREE.ShapeGeometry(new THREE.Shape(aXY([[PAD_X0, PAD_Y0], [PAD_X1, PAD_Y0], [PAD_X1, PAD_Y1], [PAD_X0, PAD_Y1]]))),
    new THREE.MeshLambertMaterial({ map: texAdo, side: THREE.DoubleSide }));
  pad.position.z = 0.62; pad.receiveShadow = true; world.add(pad);
  // bordes de concreto a los lados, como en el del lado norte
  [PAD_X0, PAD_X1].forEach(x => box(world, 0.9, PAD_Y1 - PAD_Y0, 0.12, x, (PAD_Y0 + PAD_Y1) / 2, 0.68, C(190, 189, 182), { noShadow: true }));
  // rampa desde la banqueta de la calle hasta el adoquín
  addStrip(world, [[PAD_X0, PAD_Y0, 1.0], [PAD_X0, PAD_Y0 + 5, 0.63]], [[PAD_X1, PAD_Y0, 1.0], [PAD_X1, PAD_Y0 + 5, 0.63]], cConc, false);

  // Unión con el andador de la Duela (termina en x = -157)
    const xC0 = X_CAM + W_P / 2, xC1 = -157;
  box(world, xC1 - xC0, 22, 0.5, (xC0 + xC1) / 2, 809, 0.25, cConc, { noShadow: true });
  [-1, 1].forEach(sd => box(world, xC1 - xC0, 0.7, 0.6, (xC0 + xC1) / 2, 809 + sd * 11.3, 0.3, cAmarillo, { noShadow: true }));

  // ---------- 2) PLAZA según el plano aéreo real ----------
  // M(u, v) convierte un punto del plano aéreo (píxeles) a coordenadas del mapa. 2.12 px = 1 unidad.
  // El andador de concreto (u = 492) queda en X_CAM; la unión con la Duela está en v = 125.
  const S1 = 2.12;
  const M = (u, v) => [X_CAM + (u - 492) / S1, 809 + (v - 125) / S1];
  const MM = arr => arr.map(p => M(p[0], p[1]));
  const curvaPx = (pts, n) => new THREE.CatmullRomCurve3(pts.map(p => new THREE.Vector3(p[0], p[1], 0)), false, 'centripetal')
    .getSpacedPoints(n).map(v => [v.x, v.y]);

  const ALT_LAD = 0.8;                       // ← cuánto más alto queda el camino rojo (súbelo o bájalo si lo quieres distinto)
  const ZT = 0.56 + ALT_LAD;               // altura de la cara superior del ladrillo
  const cParedLad = C(140, 84, 72);        // paredes laterales del camino elevado

  // plataforma circular elevada con pared lateral
  function discoAlto(cx, cy, r, zTop, material) {
    relleno(circ(cx, cy, r, 0, 64), zTop, material);
    addStrip(world, circ(cx, cy, r, zTop, 64), circ(cx, cy, r, 0, 64), cParedLad, true);
  }
  // camino de ladrillo elevado que sigue una curva. rampIni / rampFin = largo (en unidades) de la rampa
  // que baja al nivel del suelo en cada extremo (0 = sin rampa, queda a la altura del ladrillo).
  function caminoLad(ptsPx, anchoPx, rampIni, rampFin) {
    const c = curvaPx(MM(ptsPx), 140), w = anchoPx / S1 / 2, n = c.length;
    const L = [], R = [], Z = [], s = [0];
    for (let i = 1; i < n; i++) s.push(s[i - 1] + Math.hypot(c[i][0] - c[i - 1][0], c[i][1] - c[i - 1][1]));
    c.forEach((p, i) => {
      const nn = normalEn(c, i);
      L.push([p[0] + nn[0] * w, p[1] + nn[1] * w]); R.push([p[0] - nn[0] * w, p[1] - nn[1] * w]);
      let k = 1;
      if (rampIni) k = Math.min(k, s[i] / rampIni);
      if (rampFin) k = Math.min(k, (s[n - 1] - s[i]) / rampFin);
      k = Math.max(0, Math.min(1, k)); k = k * k * (3 - 2 * k);
      Z.push(0.5 + (ZT - 0.5) * k);
    });
    const pos = [], uv = [], nor = [], idx = [];
    for (let i = 0; i < n; i++) {
      pos.push(L[i][0], L[i][1], Z[i], R[i][0], R[i][1], Z[i]);
      uv.push(L[i][0], L[i][1], R[i][0], R[i][1]);
      nor.push(0, 0, 1, 0, 0, 1);
    }
    const cruz = (pos[3] - pos[0]) * (pos[7] - pos[1]) - (pos[4] - pos[1]) * (pos[6] - pos[0]);   // orientación de la cara superior
    for (let i = 0; i < n - 1; i++) {
      const a = 2 * i, b = 2 * i + 1, c2 = 2 * i + 2, d = 2 * i + 3;
      if (cruz >= 0) idx.push(a, b, c2, b, d, c2); else idx.push(a, c2, b, b, c2, d);
    }
    const g = new THREE.BufferGeometry();
    g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    g.setAttribute('normal', new THREE.Float32BufferAttribute(nor, 3));
    g.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    g.setIndex(idx);
    const m = new THREE.Mesh(g, matLad); m.receiveShadow = true; m.castShadow = true; world.add(m);
    [L, R].forEach(E => addStrip(world, E.map((p, i) => [p[0], p[1], Z[i]]), E.map(p => [p[0], p[1], 0]), cParedLad, false));
  }

    // ---------- 3) Jardín seco (la "gota") ----------
  const splineCerrada = (pts, n) => new THREE.CatmullRomCurve3(pts.map(p => new THREE.Vector3(p[0], p[1], 0)), true, 'centripetal')
    .getSpacedPoints(n).map(v => [v.x, v.y]);
  const BED = splineCerrada(MM([[290,150],[300,118],[345,108],[400,110],[438,126],[436,200],[424,252],[408,296],[372,334],[328,362],
                                [282,392],[238,424],[200,414],[168,380],[150,340],[170,318],[212,312],[246,292],[268,254],[280,205]]), 100);
  const cenBed = BED.reduce((a, p) => [a[0] + p[0] / BED.length, a[1] + p[1] / BED.length], [0, 0]);
  relleno(BED, 0.52, mat(C(112, 150, 72)));                                                   // orilla con pasto verde
  relleno(BED.map(p => [cenBed[0] + (p[0] - cenBed[0]) * 0.8, cenBed[1] + (p[1] - cenBed[1]) * 0.8]), 0.55, mat(C(176, 152, 88)));   // pasto seco
  MM([[320,190],[372,240],[270,300],[345,150],[230,350]]).forEach((p, i) => disco(p[0], p[1], 3 + (i % 3), 0.57, mat(C(122, 98, 68))));  // manchas de tierra

  const geoHoja = (r, h) => { const g = new THREE.ConeGeometry(r, h, 5); g.rotateX(Math.PI / 2); g.translate(0, 0, h / 2); return g; };
  const gAgave = geoHoja(0.55, 4.2), gYuca = geoHoja(0.2, 3.6), gPasto = geoHoja(0.14, 3.0), gPluma = geoHoja(0.32, 1.9), gCipres = geoHoja(1.15, 9.5);
  const gPenca = new THREE.SphereGeometry(1, 8, 6), gRoca = new THREE.IcosahedronGeometry(1, 0), gMata = new THREE.IcosahedronGeometry(1, 1);
  const mAgave = mat(C(104, 146, 126)), mYuca = mat(C(92, 140, 52)), mNopal = mat(C(84, 128, 66)), mCipres = mat(C(34, 76, 44)),
        mSeco = mat(C(190, 170, 100)), mVerde = mat(C(96, 150, 56)), mPluma = mat(C(226, 218, 180)), mRoca = mat(C(112, 58, 46)), mMata = mat(C(46, 94, 50));
  const Z0 = 0.55;
  function hojas(x, y, z, geo, material, n, inclina, escala) {
    for (let i = 0; i < n; i++) {
      const m = new THREE.Mesh(geo, material);
      m.rotation.order = 'ZXY';
      m.rotation.set(inclina * (0.6 + az() * 0.7), 0, i / n * Math.PI * 2 + az() * 0.5);
      const e = escala * (0.8 + az() * 0.4); m.scale.set(e, e, e);
      m.position.set(x, y, z); m.castShadow = true; world.add(m);
    }
  }
  const agave = (x, y, s) => hojas(x, y, Z0, gAgave, mAgave, 11, 0.95, s);
  const yuca = (x, y, s) => hojas(x, y, Z0, gYuca, mYuca, 16, 0.75, s);
  const pasto = (x, y, s, seco) => hojas(x, y, Z0, gPasto, seco ? mSeco : mVerde, 7, 0.5, s);
  function mata(x, y, s, z) {                                                // arbusto redondo verde oscuro
    const m = new THREE.Mesh(gMata, mMata); m.scale.set(2.2 * s, 2.2 * s, 1.7 * s); m.position.set(x, y, (z || Z0) + 1.4 * s);
    m.castShadow = true; m.receiveShadow = true; world.add(m);
  }
  function cipres(x, y, s, z) {
    const m = new THREE.Mesh(gCipres, mCipres); m.scale.set(s, s, s); m.position.set(x, y, z || Z0); m.castShadow = true; world.add(m);
  }
  function pampa(x, y, s) {                                                  // pasto de la pampa con plumas
    hojas(x, y, Z0, gPasto, mSeco, 22, 0.55, s * 1.7);
    for (let i = 0; i < 9; i++) {
      const a = az() * 6.283, d = 0.5 + az() * 1.2, m = new THREE.Mesh(gPluma, mPluma);
      m.position.set(x + Math.cos(a) * d * s, y + Math.sin(a) * d * s, Z0 + 3.8 * s); m.scale.set(s, s, s); world.add(m);
    }
  }
  function nopal(x, y, s) {                                                  // pencas aplanadas apiladas
    const g = new THREE.Group(); g.position.set(x, y, Z0); world.add(g);
    [[0, 0, 1.1, 0.2], [0.9, 0.1, 2.5, 0.9], [-0.9, 0, 2.4, -0.5], [1.7, 0.2, 3.6, 1.3], [-0.1, 0, 3.7, 0.1]].forEach(q => {
      const m = new THREE.Mesh(gPenca, mNopal);
      m.scale.set(0.95 * s, 0.2 * s, 1.3 * s); m.position.set(q[0] * s, q[1] * s, q[2] * s); m.rotation.set(0, 0, q[3]);
      m.castShadow = true; g.add(m);
    });
  }
  MM([[362,176]]).forEach(p => pampa(p[0], p[1], 1.6));
  MM([[300,238]]).forEach(p => pampa(p[0], p[1], 1.0));
  MM([[322,150],[312,288],[252,334],[385,262]]).forEach((p, i) => mata(p[0], p[1], 1.1 + (i % 2) * 0.4));
  MM([[405,152],[332,214],[282,264]]).forEach((p, i) => nopal(p[0], p[1], 1.0 + (i % 2) * 0.3));
  MM([[390,215],[262,302],[215,372],[345,312],[300,200]]).forEach((p, i) => agave(p[0], p[1], 0.9 + (i % 3) * 0.2));
  MM([[352,266],[238,346]]).forEach(p => yuca(p[0], p[1], 1.0));
  MM([[345,205],[372,282],[285,232],[240,332],[330,328],[392,235],[305,268]]).forEach((p, i) => {
    const r = new THREE.Mesh(gRoca, mRoca), e = 0.9 + (i % 3) * 0.5;
    r.scale.set(e, e * 0.8, e * 0.6); r.position.set(p[0], p[1], Z0 + 0.3); r.rotation.set(0, 0, i); r.castShadow = true; world.add(r);
  });
  MM([[330,235],[300,205],[260,270],[395,270],[250,310],[325,340],[215,355],[355,305],[310,172],[375,200],[285,330],[345,250]])
    .forEach((p, i) => pasto(p[0], p[1], 0.7, i % 4 !== 0));
  MM([[282,215],[279,262],[264,306],[232,332]]).forEach((p, i) => cipres(p[0], p[1], 0.9 + (i % 2) * 0.25));      // cipreses junto al estacionamiento

  // ---------- 4) Los dos caminos de ladrillo (elevados) que se unen al andador de concreto ----------
  // Camino 1: sale del andador (rampa de 10), rodea el jardín por arriba y baja (rampa de 10) hasta la abertura del estacionamiento de motos
  caminoLad([[466,112],[430,102],[385,98],[340,102],[305,112],[280,130],[258,142]], 36, 10, 10);
  // Camino 2: baja por el lado derecho del jardín, hace la "S" y llega a la plaza de la entrada
  caminoLad([[440,115],[436,150],[425,200],[414,250],[398,292],[366,328],[325,356],[280,384],[235,418],[190,455],[158,495]], 40, 0, 0);

  // utilidad: muro curvo con cara superior, cara interior y cara exterior (ángulos en grados)
  function muroArco(cx, cy, r1, r2, a0, a1, zBin, zBout, zT, cTop, cIn, cOut) {
    const A = [], B = [], A0 = [], B0 = [], n = 60;
    for (let i = 0; i <= n; i++) {
      const a = (a0 + (a1 - a0) * i / n) * Math.PI / 180, co = Math.cos(a), si = Math.sin(a);
      A.push([cx + r1 * co, cy + r1 * si, zT]); B.push([cx + r2 * co, cy + r2 * si, zT]);
      A0.push([cx + r1 * co, cy + r1 * si, zBin]); B0.push([cx + r2 * co, cy + r2 * si, zBout]);
    }
    addStrip(world, A, B, cTop, false); addStrip(world, A0, A, cIn, false); addStrip(world, B, B0, cOut, false);
  }
  // utilidad: cara curva con textura (u a lo largo del arco de a0 a a1, v hacia arriba). uRep = repeticiones de la textura
  function caraArco(cx, cy, r, a0, a1, z0, z1, material, uRep) {
    const N = 40, pos = [], uv = [], idx = [];
    for (let i = 0; i <= N; i++) {
      const a = (a0 + (a1 - a0) * i / N) * Math.PI / 180, co = Math.cos(a), si = Math.sin(a);
      pos.push(cx + r * co, cy + r * si, z0, cx + r * co, cy + r * si, z1);
      uv.push((uRep || 1) * i / N, 0, (uRep || 1) * i / N, 1);
    }
    for (let i = 0; i < N; i++) { const a = 2 * i; idx.push(a, a + 2, a + 1, a + 1, a + 2, a + 3); }
    const g = new THREE.BufferGeometry();
    g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    g.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    g.setIndex(idx); g.computeVertexNormals();
    const m = new THREE.Mesh(g, material); world.add(m); return m;
  }

  // ---------- 5) El caracol: anillo de ladrillo, óvalo de pasto con arbustos, plataforma con mosaico y muro curvo ----------
  const cc = M(372, 433), R_C = 27;
  discoAlto(cc[0], cc[1], 37, ZT, matLad);                                           // anillo de ladrillo
  const gx = cc[0] + 2.5, gy = cc[1] + 5;                                            // el óvalo de pasto va desplazado al sureste
  relleno(circ(gx, gy, 25, 0, 64), ZT + 0.06, mat(C(128, 152, 64)));
  corona(gx, gy, 24, 25, ZT + 0.1, mat(cBanqueta));
  for (let k = 0; k < 14; k++) {                                                     // arbustos bajos alrededor del pasto
    const a = (-60 + k * 25) * Math.PI / 180;
    mata(gx + 22.5 * Math.cos(a), gy + 22.5 * Math.sin(a), 0.5, ZT + 0.06);
  }
  const px = cc[0] - 4, py = cc[1] - 11;                                             // plataforma central (norte-oeste)
  relleno(circ(px, py, 17, 0, 64), ZT + 0.14, matLad);
  corona(px, py, 16, 17, ZT + 0.18, mat(cBanqueta));
  disco(px, py, 11, ZT + 0.2, mat(C(176, 168, 148)));                                // mosaico de piedra
  corona(px, py, 6, 6.8, ZT + 0.24, mat(C(138, 130, 108)));
  corona(px, py, 9, 9.6, ZT + 0.24, mat(C(150, 142, 120)));
  disco(px, py, 3, ZT + 0.26, mat(C(196, 188, 160)));
  muroArco(cc[0], cc[1], 37, 41.5, -125, 160, ZT, 0.5, ZT + 3, C(222, 214, 200), C(226, 170, 142), C(206, 198, 184));   // muro curvo, abierto al oeste

  // ---------- 5b) Bandera de México en asta alta (la bandera ondea) ----------
  const poleX = cc[0] - 18, poleY = cc[1] - 29, H_ASTA = 46, W_BAN = 12, H_BAN = 7.5, NXB = 24, NYB = 8;
  box(world, 3.2, 3.2, 2.6, poleX, poleY, ZT + 1.3, C(228, 220, 204));                // base de la asta
  (function () {
    const gp = new THREE.CylinderGeometry(0.45, 0.45, H_ASTA, 10); gp.rotateX(Math.PI / 2); gp.translate(0, 0, H_ASTA / 2);
    const m = new THREE.Mesh(gp, mat(C(216, 200, 168))); m.position.set(poleX, poleY, ZT + 2.6); m.castShadow = true; world.add(m);
    const sensor = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.25, 2.2, 8), mat(C(60, 60, 64)));
    sensor.rotation.x = Math.PI / 2; sensor.position.set(poleX, poleY, ZT + 2.6 + H_ASTA + 1); world.add(sensor);
    // textura: verde | blanco | rojo con escudo
    const cv = document.createElement('canvas'); cv.width = 192; cv.height = 128;
    const g = cv.getContext('2d');
    g.fillStyle = '#006847'; g.fillRect(0, 0, 64, 128);
    g.fillStyle = '#ffffff'; g.fillRect(64, 0, 64, 128);
    g.fillStyle = '#ce1126'; g.fillRect(128, 0, 64, 128);
    g.fillStyle = '#8a6a3a'; g.beginPath(); g.ellipse(96, 62, 13, 17, 0, 0, Math.PI * 2); g.fill();     // escudo (águila)
    g.fillStyle = '#c9a24a'; g.beginPath(); g.ellipse(96, 74, 11, 6, 0, 0, Math.PI * 2); g.fill();
    g.strokeStyle = '#3c7a3c'; g.lineWidth = 4;
    g.beginPath(); g.arc(96, 66, 24, Math.PI * 0.62, Math.PI * 1.38); g.stroke();
    g.beginPath(); g.arc(96, 66, 24, Math.PI * 1.62, Math.PI * 2.38); g.stroke();
    // malla de la bandera: sale del asta hacia el este
    const zTop = ZT + 2.6 + H_ASTA - 1.2, fx0 = poleX + 0.5, pos = [], uv = [], idx = [];
    for (let j = 0; j <= NYB; j++) for (let i = 0; i <= NXB; i++) { pos.push(0, 0, 0); uv.push(i / NXB, 1 - j / NYB); }
    for (let j = 0; j < NYB; j++) for (let i = 0; i < NXB; i++) {
      const a = j * (NXB + 1) + i, b = a + 1, c = a + NXB + 1, d = c + 1; idx.push(a, c, b, b, c, d);
    }
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    geo.setIndex(idx);
    const bandera = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({ map: new THREE.CanvasTexture(cv), side: THREE.DoubleSide }));
    bandera.castShadow = true; world.add(bandera);
    actualizarBandera = function (dt, t) {
      const arr = geo.attributes.position.array; let k = 0;
      for (let j = 0; j <= NYB; j++) for (let i = 0; i <= NXB; i++) {
        const s = i / NXB, onda = Math.sin(s * 8 - t * 4.5 + j * 0.18) * (0.12 + 0.88 * s) * 1.7;
        arr[k++] = fx0 + s * W_BAN * (1 - 0.05 * Math.abs(onda));
        arr[k++] = poleY + onda;
        arr[k++] = zTop - j / NYB * H_BAN - 0.5 * s * s + Math.cos(s * 6 - t * 4.5) * 0.15 * s;
      }
      geo.attributes.position.needsUpdate = true; geo.computeVertexNormals();
    };
    actualizarBandera(0, 0);
  })();

  // ---------- 6) Plaza de la entrada: unida al caracol, con muros curvos, cerca, rampa y caseta con domo ----------
  const dd = M(220, 478), R_DD = 45;       
  discoAlto(dd[0], dd[1], R_DD, ZT, matLad);
  // zona de ladrillo que une la plaza con la abertura del caracol (una sola superficie)
  (function () {
    const N = splineCerrada(MM([[205,436],[255,414],[300,386],[330,372],[345,398],[330,432],[300,462],[262,498],[236,500],[215,470]]), 60);
    relleno(N, ZT, matLad);
    addStrip(world, N.map(p => [p[0], p[1], ZT]), N.map(p => [p[0], p[1], 0]), cParedLad, true);
  })();
  const fin = [glorietaPlaza.x + 9, glorietaPlaza.y + 220];                          // donde termina la calle sur
  // (rampa de concreto desde la calle eliminada)
  // muros curvos sobre el borde sur de la plaza (de oeste a este: rótulo, muro con escudo, muro blanco)
  (function () {
    const cw = [dd[0] - 13.5, dd[1] - 33.4], Rw = 40.6;
    const r1 = Rw - 1.4, r2 = Rw + 1.4, rc = r2 + 0.05;
    const A_INI = 102, A_ROT = 75, A_LAD = 57, A_FIN = 17.5;
    // rótulo blanco (curvo): letras metálicas en tres renglones y base azul (como la foto)
    const ALT_B = ZT + 6.2;                                            // altura de los muros blancos
    muroArco(cw[0], cw[1], r1, r2, A_INI, A_ROT, ZT, 0.5, ALT_B, C(248, 248, 244), C(240, 240, 236), C(246, 246, 242));
    (function () {
      const W = 1024, H = 306, cvT = document.createElement('canvas'); cvT.width = W; cvT.height = H;
      const gT = cvT.getContext('2d');
      const gr = gT.createLinearGradient(0, 0, 0, H); gr.addColorStop(0, '#f7f7f4'); gr.addColorStop(1, '#e8e8e3');
      gT.fillStyle = gr; gT.fillRect(0, 0, W, H);
      gT.fillStyle = '#1b2f78'; gT.fillRect(0, H - 12, W, 12);          // base azul
      const lineas = ['TECNOLOGICO DE', 'ESTUDIOS SUPERIORES', 'DE JOCOTITLAN'];
      let fs = 72; gT.font = 'bold ' + fs + 'px Arial';
      while (gT.measureText(lineas[1]).width > W * 0.88 && fs > 20) { fs -= 2; gT.font = 'bold ' + fs + 'px Arial'; }
      gT.textAlign = 'left'; gT.textBaseline = 'middle';
      lineas.forEach((t, i) => {
        const x = W * 0.05, y = 62 + i * 84;
        gT.fillStyle = '#4a4f55'; gT.fillText(t, x + 3, y + 3);          // sombra de la letra
        gT.fillStyle = '#c3c8cd'; gT.fillText(t, x - 1, y - 1);          // brillo
        gT.fillStyle = '#8c9298'; gT.fillText(t, x, y);                  // letra metálica
      });
      caraArco(cw[0], cw[1], rc, A_INI, A_ROT, 0.5, ALT_B, new THREE.MeshLambertMaterial({ map: new THREE.CanvasTexture(cvT), side: THREE.DoubleSide }), 1);
    })();
    // muro de ladrillo (curvo) con el escudo del TESJo
    muroArco(cw[0], cw[1], r1, r2, A_ROT, A_LAD, ZT, 0.5, ZT + 7.4, C(240, 236, 228), C(160, 74, 52), C(160, 74, 52));
    (function () {
      const W = 1100, H = 512, cv = document.createElement('canvas'); cv.width = W; cv.height = H;
      const g = cv.getContext('2d');
      g.fillStyle = '#d9cebf'; g.fillRect(0, 0, W, H);                   // mortero
      const bh = 16, bw = 44; let sd = 7;
      const rnd = () => { sd = (sd * 16807) % 2147483647; return sd / 2147483647; };
      for (let r = 0; r < H / bh; r++) for (let q = -1; q < W / bw + 1; q++) {
        const t = 0.82 + rnd() * 0.32, x = q * bw + (r % 2) * bw / 2;
        g.fillStyle = 'rgb(' + Math.round(198 * t) + ',' + Math.round(92 * t) + ',' + Math.round(54 * t) + ')';
        g.fillRect(x + 1.5, r * bh + 1.5, bw - 3, bh - 3);
      }
      const cx = W / 2, cy = H / 2 + 4;
      const disco = (r, c) => { g.fillStyle = c; g.beginPath(); g.arc(cx, cy, r, 0, Math.PI * 2); g.fill(); };
      disco(176, '#8f3f26'); disco(166, '#c9ced4'); disco(160, '#1f3ea8');             // aro de ladrillo, marco metálico y disco azul
      g.strokeStyle = '#dfe4ee'; g.lineWidth = 5;
      [0, Math.PI / 3, 2 * Math.PI / 3].forEach(a => { g.beginPath(); g.ellipse(cx, cy - 74, 64, 22, a, 0, Math.PI * 2); g.stroke(); });   // átomo
      g.fillStyle = '#dfe4ee'; g.beginPath(); g.arc(cx, cy - 74, 8, 0, Math.PI * 2); g.fill();
      g.fillStyle = '#d3d8df'; g.beginPath();                                          // alas / libro
      g.moveTo(cx - 74, cy + 28); g.lineTo(cx - 10, cy + 12); g.lineTo(cx + 10, cy + 12); g.lineTo(cx + 74, cy + 28);
      g.lineTo(cx + 52, cy + 48); g.lineTo(cx, cy + 38); g.lineTo(cx - 52, cy + 48); g.closePath(); g.fill();
      g.strokeStyle = '#d3d8df'; g.lineWidth = 7; g.lineCap = 'round';                // figura con los brazos abiertos
      g.beginPath(); g.moveTo(cx, cy - 22); g.lineTo(cx, cy + 12); g.moveTo(cx, cy - 12); g.lineTo(cx - 34, cy - 38); g.moveTo(cx, cy - 12); g.lineTo(cx + 34, cy - 38); g.stroke();
      g.fillStyle = '#d3d8df'; g.beginPath(); g.arc(cx, cy - 36, 10, 0, Math.PI * 2); g.fill();
      g.fillStyle = '#e9edf3'; [[-118, 0], [92, 0]].forEach(q => { g.fillRect(cx + q[0], cy + q[1] - 6, 26, 36); g.fillRect(cx + q[0] - 5, cy + q[1] + 8, 36, 8); });   // engranes a los lados
      g.fillStyle = '#ffffff'; g.font = 'bold 62px Arial'; g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillText('TESJo', cx, cy + 100);
      caraArco(cw[0], cw[1], rc, A_ROT, A_LAD, 0.5, ZT + 7.4, new THREE.MeshLambertMaterial({ map: new THREE.CanvasTexture(cv), side: THREE.DoubleSide }), 1);
    })();
    // muro blanco curvo con base azul
    muroArco(cw[0], cw[1], r1, r2, A_LAD, A_FIN, ZT, 0.5, ALT_B, C(248, 248, 244), C(240, 240, 236), C(236, 236, 232));
    caraArco(cw[0], cw[1], rc + 0.01, A_LAD, A_FIN, 0.5, ZT + 0.45, new THREE.MeshLambertMaterial({ color: C(27, 47, 120), side: THREE.DoubleSide }), 1);

    // cerca blanca de tablillas (la tabla se repite cada 8 unidades)
    const cv = document.createElement('canvas'); cv.width = 256; cv.height = 64;
    const g = cv.getContext('2d');
    g.fillStyle = '#f4f4f0';
    for (let i = 0; i < 8; i++) { const x = i * 32 + 6; g.beginPath(); g.moveTo(x, 64); g.lineTo(x, 12); g.lineTo(x + 10, 2); g.lineTo(x + 20, 12); g.lineTo(x + 20, 64); g.closePath(); g.fill(); }
    g.fillStyle = '#d6d6d0'; g.fillRect(0, 22, 256, 5); g.fillRect(0, 46, 256, 5);
    const tx = new THREE.CanvasTexture(cv); tx.wrapS = THREE.RepeatWrapping;
    const matCerca = () => new THREE.MeshLambertMaterial({ map: tx, transparent: true, alphaTest: 0.4, side: THREE.DoubleSide });
    (function puertasReja() {
      const rg = Rw, ALTR = 3.4, P0 = A_INI, P1 = A_INI + 24, P2 = A_INI + 20, P3 = A_INI + 32;
      const pa = a => [cw[0] + rg * Math.cos(a * Math.PI / 180), cw[1] + rg * Math.sin(a * Math.PI / 180)];
      [P0, P1].forEach(a => { const p = pa(a); box(world, 0.8, 0.8, ALTR + 0.7, p[0], p[1], ZT + (ALTR + 0.7) / 2, 0xf4f4f0); });
      const hoja = (aBis, aCen, abre) => {
        const H = pa(aBis), Cn = pa(aCen), w = Math.hypot(Cn[0] - H[0], Cn[1] - H[1]) - 0.5;
        const psi = Math.atan2(Cn[1] - H[1], Cn[0] - H[0]);
        const G = new THREE.Group(); G.position.set(H[0], H[1], ZT); G.rotation.z = psi + abre; world.add(G);
        const t2 = tx.clone(); t2.needsUpdate = true; t2.repeat.set(w / 8, 1);
        const pg = new THREE.PlaneGeometry(w, ALTR - 0.5); pg.rotateX(Math.PI / 2);
        const pm = new THREE.Mesh(pg, new THREE.MeshLambertMaterial({ map: t2, transparent: true, alphaTest: 0.4, side: THREE.DoubleSide }));
        pm.position.set(0.4 + w / 2, 0, 0.25 + (ALTR - 0.5) / 2); G.add(pm);
        box(G, w, 0.22, 0.22, 0.4 + w / 2, 0, 0.25 + ALTR - 0.5, 0xf4f4f0, { noShadow: true });
        box(G, w, 0.22, 0.22, 0.4 + w / 2, 0, 0.35, 0xf4f4f0, { noShadow: true });
        box(G, 0.22, 0.22, ALTR - 0.4, 0.45, 0, 0.25 + (ALTR - 0.5) / 2, 0xf4f4f0, { noShadow: true });
        box(G, 0.22, 0.22, ALTR - 0.4, 0.4 + w, 0, 0.25 + (ALTR - 0.5) / 2, 0xf4f4f0, { noShadow: true });
      };
      hoja(P0, P1, 0);
    })();
    const RF = 46.5, ruta = [];
    for (let a = 180; a >= 90; a -= 3) ruta.push([cc[0] + RF * Math.cos(a * Math.PI / 180), cc[1] + RF * Math.sin(a * Math.PI / 180)]);
    ruta.push([-120, cc[1] + RF]);
    const zB = 0.5, zA = ZT + 3.4, np = ruta.length;
    const pos = [], uvs = [], idx = [], pos2 = [];
    let sAcum = 0;
    ruta.forEach((p, k) => {
      if (k) sAcum += Math.hypot(p[0] - ruta[k - 1][0], p[1] - ruta[k - 1][1]);
      pos.push(p[0], p[1], zB, p[0], p[1], zA); uvs.push(sAcum / 8, 0, sAcum / 8, 1);
      const a = ruta[Math.max(0, k - 1)], b = ruta[Math.min(np - 1, k + 1)];
      const tl = Math.hypot(b[0] - a[0], b[1] - a[1]) || 1, nx = -(b[1] - a[1]) / tl * 0.28, ny = (b[0] - a[0]) / tl * 0.28;
      pos2.push(p[0] + nx, p[1] + ny, zA + 0.05, p[0] - nx, p[1] - ny, zA + 0.05);
      if (k) { const q = 2 * (k - 1); idx.push(q, q + 1, q + 2, q + 1, q + 3, q + 2); }
    });
    const gF = new THREE.BufferGeometry();
    gF.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); gF.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
    gF.setIndex(idx); gF.computeVertexNormals();
    const mF = new THREE.Mesh(gF, new THREE.MeshLambertMaterial({ map: tx, transparent: true, alphaTest: 0.4, side: THREE.DoubleSide }));
    mF.castShadow = true; world.add(mF);
    const gR = new THREE.BufferGeometry();
    gR.setAttribute('position', new THREE.Float32BufferAttribute(pos2, 3)); gR.setIndex(idx); gR.computeVertexNormals();
    world.add(new THREE.Mesh(gR, new THREE.MeshLambertMaterial({ color: 0xf4f4f0, side: THREE.DoubleSide })));
  })();
  // ---------- Caseta de acceso: techo de vidrio en arco pegado al rótulo (sobre la tangente del muro), 5 torniquetes de reconocimiento facial y huellas azules ----------
  (function entradaTorniquetes() {
    const GIRO = 10 * Math.PI / 180;   // largo paralelo al muro del rotulo (tangente en su arranque); y local mira al frente (sur), como el rotulo
    const bx = dd[0] - 27.81, by = dd[1] - 6.48;   // pegado al arranque del muro del rotulo, sin tocarlo
    const L = 16, HW = 7.35, HC = 5.4, RISE = 2.8;                        // largo (x local), medio ancho (y local), alto de columnas, flecha del arco
    const zP = ZT, zC = ZT + HC;                                         // piso y arranque del arco
    const cBlanco = C(244, 244, 240), cCafe = C(118, 74, 46), cCrema = C(216, 206, 182), cAzul = C(24, 56, 170), cAmar = C(240, 196, 24);
    const mAcero = new THREE.MeshPhongMaterial({ color: C(206, 210, 214), shininess: 90, specular: 0x888888 });
    const mAceroOsc = new THREE.MeshPhongMaterial({ color: C(150, 154, 160), shininess: 90, specular: 0x666666 });
    const mNegro = new THREE.MeshPhongMaterial({ color: C(26, 28, 32), shininess: 40 });
    const mPantalla = new THREE.MeshPhongMaterial({ color: C(40, 70, 120), emissive: C(18, 40, 90), shininess: 120 });
    const mVidrio = new THREE.MeshPhongMaterial({ color: C(150, 190, 210), transparent: true, opacity: 0.28, shininess: 100, specular: 0xffffff, side: THREE.DoubleSide, depthWrite: false });
    const mTecho = new THREE.MeshPhongMaterial({ color: C(118, 126, 132), transparent: true, opacity: 0.55, shininess: 110, specular: 0xaaccdd, side: THREE.DoubleSide, depthWrite: false });
    const mParche = new THREE.MeshPhongMaterial({ color: C(70, 130, 215), transparent: true, opacity: 0.8, shininess: 60, side: THREE.DoubleSide, depthWrite: false });
    const G = new THREE.Group(); G.position.set(bx, by, 0); G.rotation.z = GIRO; world.add(G);   // x local = a lo largo del muro · y local = hacia afuera (sur)

    // ---- techo de vidrio gris en arco (bóveda de cañón) con parches azules, nervaduras café y orillas crema ----
    const bov = new THREE.CylinderGeometry(HW, HW, L, 32, 1, true, -Math.PI / 2, Math.PI);
    bov.rotateZ(Math.PI / 2);
    const techo = new THREE.Mesh(bov, mTecho);
    techo.scale.set(1, 1, RISE / HW); techo.position.set(0, 0, zC); techo.renderOrder = 2; G.add(techo);
    [[-6, 8, -1.2, 1.3], [4.5, 7, -0.2, 1.4]].forEach(q => {            // parches azules sobre el techo
      const pg = new THREE.CylinderGeometry(HW + 0.06, HW + 0.06, q[1], 16, 1, true, q[2], q[3]); pg.rotateZ(Math.PI / 2);
      const p = new THREE.Mesh(pg, mParche); p.scale.set(1, 1, RISE / HW); p.position.set(q[0], 0, zC); p.renderOrder = 3; G.add(p);
    });
    const arco = (x, rad, material) => {
      const pts = [];
      for (let i = 0; i <= 28; i++) { const a = Math.PI * i / 28; pts.push(new THREE.Vector3(x, -HW * Math.cos(a), zC + RISE * Math.sin(a))); }
      const m = new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts), 40, rad, 6, false), material);
      m.castShadow = true; G.add(m);
    };
    const mCafe = mat(cCafe), mCrema = mat(cCrema);
    for (let k = 1; k < 5; k++) arco(-L / 2 + L * k / 5, 0.17, mCafe);            // nervaduras transversales
    arco(-L / 2, 0.4, mCrema); arco(L / 2, 0.4, mCrema);                          // orillas de tela crema en los extremos
    for (let k = 1; k < 7; k++) {                                                  // largueros a lo largo del arco
      const a = Math.PI * k / 7;
      box(G, L, 0.2, 0.2, 0, -HW * Math.cos(a), zC + RISE * Math.sin(a), cCafe, { noShadow: true });
    }
    [-1, 1].forEach(sd => {
      box(G, L + 0.8, 0.9, 0.45, 0, sd * (HW + 0.1), zC + 0.1, cCrema);             // orilla crema larga
      box(G, L, 0.6, 0.5, 0, sd * HW, zC - 0.35, cBlanco);                          // viga blanca sobre las columnas
    });

    // ---- columnas blancas ----
    [-8, -2.7, 2.7, 8].forEach(x => [-1, 1].forEach(sd => box(G, 0.9, 0.9, HC, x, sd * HW, zP + HC / 2, cBlanco)));

    // ---- caseta de vigilancia (extremo este): medio muro blanco con base azul y vidrio arriba ----
    const x0b = L / 2 - 5.4, x1b = L / 2, BW = x1b - x0b, xb = (x0b + x1b) / 2, HM = 2.4;
    [-1, 1].forEach(sd => {
      const y = sd * (HW - 0.25);
      box(G, BW, 0.5, HM, xb, y, zP + HM / 2, cBlanco);
      box(G, BW + 0.05, 0.54, 0.45, xb, y, zP + 0.225, cAzul, { noShadow: true });
      box(G, BW, 0.12, HC - HM, xb, y, zP + HM + (HC - HM) / 2, mVidrio);
    });
    box(G, 0.5, 2 * HW, HM, x1b - 0.25, 0, zP + HM / 2, cBlanco);
    box(G, 0.54, 2 * HW, 0.45, x1b - 0.25, 0, zP + 0.225, cAzul, { noShadow: true });
    box(G, 0.12, 2 * HW, HC - HM, x1b - 0.25, 0, zP + HM + (HC - HM) / 2, mVidrio);
    // escritorio con monitor, sillas y dos guardias
    box(G, 3.2, 1.5, 1.8, xb + 0.1, -HW + 1.7, zP + 0.9, C(196, 168, 130));
    box(G, 3.4, 1.7, 0.18, xb + 0.1, -HW + 1.7, zP + 1.89, C(238, 236, 230));
    box(G, 1.2, 0.13, 0.9, xb + 0.9, -HW + 1.4, zP + 2.5, mNegro);
    [[-0.9, 0], [0.9, 1]].forEach(q => {
      const x = xb + q[0], y = -HW + 3.9;
      box(G, 1.1, 1.1, 0.18, x, y, zP + 1.25, mNegro);
      box(G, 0.18, 1.1, 1.2, x, y + 0.6, zP + 1.9, mNegro);
      const cu = new THREE.CylinderGeometry(0.54, 0.6, 1.7, 8); cu.rotateX(Math.PI / 2);
      const bm = new THREE.Mesh(cu, new THREE.MeshLambertMaterial({ color: q[1] ? C(34, 36, 44) : C(26, 28, 32) }));
      bm.position.set(x, y, zP + 2.2); bm.castShadow = true; G.add(bm);
      const hm = new THREE.Mesh(new THREE.SphereGeometry(0.48, 10, 8), new THREE.MeshLambertMaterial({ color: C(222, 180, 146) }));
      hm.position.set(x, y, zP + 3.5); hm.castShadow = true; G.add(hm);
    });
    // logos del TESJo en el vidrio
    (function () {
      const cv = document.createElement('canvas'); cv.width = 128; cv.height = 180;
      const g = cv.getContext('2d');
      g.fillStyle = 'rgba(255,255,255,0.9)'; g.beginPath(); g.ellipse(64, 64, 52, 56, 0, 0, 7); g.fill();
      g.strokeStyle = '#6a7078'; g.lineWidth = 5; g.beginPath(); g.ellipse(64, 64, 46, 50, 0, 0, 7); g.stroke();
      g.fillStyle = '#1b2a8a'; g.beginPath(); g.arc(64, 44, 9, 0, 7); g.fill();
      g.fillRect(61, 52, 6, 30); g.fillRect(34, 56, 60, 5);
      g.font = 'bold 34px Arial'; g.textAlign = 'center'; g.fillStyle = '#1b2a8a'; g.fillText('TESJo', 64, 150);
      const tx = new THREE.CanvasTexture(cv);
      [xb - 1.0, xb + 1.0].forEach(x => {
        const pg = new THREE.PlaneGeometry(1.4, 2.0); pg.rotateX(-Math.PI / 2); pg.scale(-1, 1, 1);
        const p = new THREE.Mesh(pg, new THREE.MeshBasicMaterial({ map: tx, transparent: true, side: THREE.DoubleSide, depthWrite: false }));
        p.position.set(x, HW + 0.02, zP + HM + 1.4); p.renderOrder = 4; G.add(p);
      });
    })();

    // ---- 5 torniquetes de acero con terminal de reconocimiento facial ----
    const txs = [-6.4, -3.6, -0.8];
    const rotulos = ['SALIDA', 'ENTRADA', 'ENTRADA'];
    const texRotulo = {};
    ['ENTRADA', 'SALIDA'].forEach(t => {
      const cv = document.createElement('canvas'); cv.width = 128; cv.height = 280;
      const g = cv.getContext('2d');
      const gr = g.createLinearGradient(0, 0, 128, 0); gr.addColorStop(0, '#b4bac0'); gr.addColorStop(0.5, '#d6dade'); gr.addColorStop(1, '#a8aeb4');
      g.fillStyle = gr; g.fillRect(0, 0, 128, 280);
      g.fillStyle = '#ffffff'; g.beginPath();
      g.moveTo(24, 70); g.lineTo(34, 18); g.lineTo(52, 40); g.lineTo(76, 40); g.lineTo(94, 18); g.lineTo(104, 70);
      g.lineTo(92, 84); g.lineTo(78, 110); g.lineTo(64, 120); g.lineTo(50, 110); g.lineTo(36, 84); g.closePath(); g.fill();
      g.fillStyle = '#9aa2aa'; g.beginPath(); g.moveTo(42, 64); g.lineTo(56, 70); g.lineTo(52, 76); g.closePath(); g.fill();
      g.beginPath(); g.moveTo(86, 64); g.lineTo(72, 70); g.lineTo(76, 76); g.closePath(); g.fill();
      g.beginPath(); g.moveTo(58, 100); g.lineTo(70, 100); g.lineTo(64, 110); g.closePath(); g.fill();
      g.fillStyle = '#ffffff'; g.strokeStyle = '#7a828a'; g.lineWidth = 2; g.font = 'bold 22px Arial'; g.textAlign = 'center';
      const paso = (280 - 130) / t.length;
      for (let i = 0; i < t.length; i++) { const y = 150 + paso * (i + 0.8); g.strokeText(t[i], 64, y); g.fillText(t[i], 64, y); }
      texRotulo[t] = new THREE.CanvasTexture(cv);
    });
    const barra = (x0, y0, z0, dx, dy, dz, len, rad, material) => {
      const d = new THREE.Vector3(dx, dy, dz).normalize();
      const m = new THREE.Mesh(new THREE.CylinderGeometry(rad, rad, len, 8), material);
      m.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), d);
      m.position.set(x0 + d.x * len / 2, y0 + d.y * len / 2, z0 + d.z * len / 2);
      m.castShadow = true; G.add(m); return m;
    };
    txs.forEach((tx, i) => {
      const PL = 3.2, PW = 0.95, PH = 1.9;
      box(G, 2.0, PL + 1.1, 0.12, tx, 0, zP + 0.06, cAmar, { noShadow: true });                  // placa base amarilla
      box(G, 0.4, 2 * HW - 1.2, 0.1, tx, 0, zP + 0.05, cAmar, { noShadow: true });               // franja amarilla del carril
      box(G, PW, PL, PH, tx, 0, zP + 0.12 + PH / 2, mAcero);                                      // cuerpo
      box(G, PW + 0.4, PL + 0.25, 0.25, tx, 0, zP + 0.12 + PH + 0.125, mAceroOsc);                // tapa superior
      [1, -1].forEach(sd => {                                                                      // letrero en los dos extremos
        const pg = new THREE.PlaneGeometry(PW - 0.1, PH - 0.1); pg.rotateX(sd * -Math.PI / 2); if (sd > 0) pg.scale(-1, 1, 1);
        const p = new THREE.Mesh(pg, new THREE.MeshPhongMaterial({ map: texRotulo[rotulos[i]], side: THREE.DoubleSide, shininess: 60 }));
        p.position.set(tx, sd * (PL / 2 + 0.02), zP + 0.12 + PH / 2); G.add(p);
      });
      // terminal de reconocimiento facial sobre un poste, en el extremo norte (mirando a quien llega)
      const zT = zP + 0.12 + PH + 0.25, yT = -PL / 2 + 0.8;
      const poste = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.18, 0.9, 10), mAceroOsc); poste.rotation.x = Math.PI / 2;
      poste.position.set(tx, yT, zT + 0.45); G.add(poste);
      box(G, 0.85, 0.28, 1.45, tx, yT, zT + 0.9 + 0.72, mNegro);                                  // carcasa
      box(G, 0.66, 0.06, 0.8, tx, yT + 0.16, zT + 0.9 + 0.95, mPantalla, { noShadow: true });     // pantalla
      box(G, 0.17, 0.07, 0.17, tx, yT + 0.16, zT + 0.9 + 1.33, C(170, 200, 230), { noShadow: true });   // cámara
      box(G, 0.3, 0.07, 0.26, tx, yT + 0.16, zT + 0.9 + 0.38, C(120, 220, 230), { noShadow: true });    // lector de huella
      // brazos giratorios (trípode) del lado este, hacia el siguiente carril
      const hx = tx + PW / 2 + 0.1, hy = 0.2, hz = zP + 0.12 + 1.5;
      const hub = new THREE.Mesh(new THREE.SphereGeometry(0.27, 10, 8), mAceroOsc); hub.position.set(hx, hy, hz); G.add(hub);
      barra(hx, hy, hz, 1, 0, 0, 2.0, 0.085, mAcero);
      barra(hx, hy, hz, 0.35, 0.62, -0.7, 1.6, 0.085, mAcero);
      barra(hx, hy, hz, 0.35, -0.62, -0.7, 1.6, 0.085, mAcero);
    });

    // ---- huellas azules en el piso (patas chicas con contorno blanco y rayas) ----
    const texHuella = (function () {
      const cv = document.createElement('canvas'); cv.width = cv.height = 128;
      const g = cv.getContext('2d');
      const forma = (cx, cy, rx, ry, rot) => { g.beginPath(); g.ellipse(cx, cy, rx, ry, rot, 0, Math.PI * 2); };
      const partes = [[64, 88, 27, 22, 0], [26, 58, 10, 15, -0.45], [49, 34, 11, 16, -0.15], [79, 34, 11, 16, 0.15], [102, 58, 10, 15, 0.45]];
      g.lineJoin = 'round'; g.strokeStyle = '#ffffff'; g.fillStyle = '#ffffff'; g.lineWidth = 9;
      partes.forEach(q => { forma(...q); g.stroke(); g.fill(); });
      partes.forEach(q => {
        forma(...q); g.fillStyle = '#3a3fa6'; g.fill();
        g.save(); forma(...q); g.clip(); g.strokeStyle = '#8c98e6'; g.lineWidth = 3;
        for (let k = -140; k < 160; k += 9) { g.beginPath(); g.moveTo(k, 128); g.lineTo(k + 90, 0); g.stroke(); }
        g.restore();
      });
      const t = new THREE.CanvasTexture(cv); t.anisotropy = 4; return t;
    })();
    const matHuella = new THREE.MeshLambertMaterial({ map: texHuella, transparent: true, alphaTest: 0.35, polygonOffset: true, polygonOffsetFactor: -3, polygonOffsetUnits: -3 });
    const geoHuella = new THREE.PlaneGeometry(1.5, 1.5);
    const rr = k => { const s = Math.sin(k * 91.7 + 3.1) * 43758.5; return s - Math.floor(s); };
    const aMundo = (lx, ly) => [bx + lx * Math.cos(GIRO) - ly * Math.sin(GIRO), by + lx * Math.sin(GIRO) + ly * Math.cos(GIRO)];
    const poner = (lx, ly, rot) => {
      const w = aMundo(lx, ly);
      if (Math.hypot(w[0] - dd[0], w[1] - dd[1]) > 38) return;                     // solo sobre el ladrillo de la plaza (sin tocar el muro)
      const h = new THREE.Mesh(geoHuella, matHuella);
      h.position.set(w[0], w[1], ZT + 0.07); h.rotation.z = GIRO + rot; h.receiveShadow = true; world.add(h);
    };
    let nh = 0;
    for (let c = 0; c < 2; c++) {                                                   // un rastro por cada carril, de afuera hacia la plaza
      const xc = (txs[c] + txs[c + 1]) / 2;
      for (let y = HW + 8, k = 0; y > -HW - 9; y -= 2.8, k++) {
        poner(xc + (k % 2 ? 0.6 : -0.6) + (rr(nh) - 0.5) * 0.3, y + (rr(nh + 50) - 0.5) * 0.5, Math.PI + (rr(nh + 99) - 0.5) * 0.5);
        nh++;
      }
    }
    [[-6, 12], [-7, 19], [3, 14], [4, 21], [-2, 21], [0, 24], [-7, -10], [2, -9], [-1, -12]].forEach((q, k) => poner(q[0], q[1], rr(k + 200) * 6.28));

    // ---- bodegas blancas: delgadas y curvas, siguiendo la orilla del círculo rojo de la plaza; reja entre ellas ----
    (function bodegas() {
      const cB = C(244, 244, 240), cBase = C(24, 56, 170), cVent = C(52, 62, 74), cMarco = C(26, 28, 32), cTecho = C(212, 214, 212), cGris = C(150, 154, 160);
      const cs = Math.cos(GIRO), sn = Math.sin(GIRO);
      const lc = [(dd[0] - bx) * cs + (dd[1] - by) * sn, -(dd[0] - bx) * sn + (dd[1] - by) * cs];   // centro del círculo en coordenadas locales
      const Rf = 37, Ro = 41.5;                                   // radio de la fachada y del respaldo (grosor 4.5, a la orilla del círculo)
      const phi = y => Math.PI - Math.asin((y - lc[1]) / Rf);     // ángulo (lado oeste) para una y local
      const pt = (r, y) => { const f = phi(y); return [lc[0] + r * Math.cos(f), lc[1] + r * Math.sin(f)]; };
      function sector(r0, r1, ya, yb) {                           // sector de anillo entre dos y locales
        const fa = phi(ya), fb = phi(yb), N = 20, o = [], inn = [];
        for (let k = 0; k <= N; k++) { const f = fa + (fb - fa) * k / N; o.push([lc[0] + r1 * Math.cos(f), lc[1] + r1 * Math.sin(f)]); inn.push([lc[0] + r0 * Math.cos(f), lc[1] + r0 * Math.sin(f)]); }
        return o.concat(inn.reverse()).map(q => aMundo(q[0], q[1]));
      }
      function extruir(poly, z0, h, materiales) {
        const geo = new THREE.ExtrudeGeometry(new THREE.Shape(poly.map(p => new THREE.Vector2(p[0], p[1]))), { depth: h, bevelEnabled: false });
        const m = new THREE.Mesh(geo, materiales); m.position.z = z0; m.castShadow = true; m.receiveShadow = true; world.add(m); return m;
      }
      const yB0 = -8.5, yB1 = 5.0, yA0 = 7.5, yA1 = 14.5, hB = 6.5, hA = 9;
      [[yB0, yB1, hB], [yA0, yA1, hA]].forEach(q => {
        extruir(sector(Rf, Ro, q[0], q[1]), 0.3, zP + q[2] - 0.3, [mat(cTecho), mat(cB)]);        // cuerpo (techo gris, muros blancos)
        extruir(sector(Rf - 0.12, Rf, q[0], q[1]), zP, 0.9, mat(cBase));                          // franja azul en la base
      });
      // B: parapeto de la azotea (hundida)
      extruir(sector(Rf, Rf + 0.45, yB0, yB1), zP + hB, 0.8, mat(cB));
      extruir(sector(Ro - 0.3, Ro, yB0, yB1), zP + hB, 0.7, mat(cB));
      // grupo pegado a la fachada: x = tangente, y = hacia el domo, z = altura sobre el piso
      function enFachada(y, fn) {
        const f = phi(y), g = new THREE.Group();
        g.position.set(lc[0] + Rf * Math.cos(f), lc[1] + Rf * Math.sin(f), zP); g.rotation.z = f + Math.PI / 2; G.add(g); fn(g);
      }
      // A: ranura vertical oscura con rejillas
      enFachada((yA0 + yA1) / 2, g => {
        box(g, 1.8, 0.12, 5.9, 0, 0.06, 5.2, cMarco, { noShadow: true });
        [-0.5, 0, 0.5].forEach(d => box(g, 0.3, 0.14, 5.5, d, 0.09, 5.2, cVent, { noShadow: true }));
      });
      // B: dos ventanas altas con marco negro y una ranura chica
      [-4.2, 0.6].forEach(y => enFachada(y, g => {
        box(g, 1.9, 0.12, 3.5, 0, 0.06, 3.9, cMarco, { noShadow: true });
        box(g, 1.5, 0.14, 3.1, 0, 0.09, 3.9, cVent, { noShadow: true });
        box(g, 2.1, 0.2, 0.18, 0, 0.1, 2.1, C(228, 228, 224), { noShadow: true });
      }));
      enFachada(3.3, g => box(g, 1.6, 0.12, 0.6, 0, 0.07, 3.8, cVent, { noShadow: true }));
      // B: escalera sobre la azotea y tinaco
      (function () {
        const e = pt((Rf + Ro) / 2, 0.8), fl = phi(0.8), zr = zP + hB;
        const L2 = new THREE.Group(); L2.position.set(e[0], e[1], zr); L2.rotation.z = fl; G.add(L2);
        [-0.5, 0.5].forEach(d => box(L2, 3.6, 0.1, 0.1, 0, d, 0.15, cGris, { noShadow: true }));
        for (let k = 0; k < 5; k++) box(L2, 0.1, 1.1, 0.1, -1.5 + k * 0.75, 0, 0.15, cGris, { noShadow: true });
        const t = pt((Rf + Ro) / 2, -4.2);
        const tg = new THREE.CylinderGeometry(1.2, 1.2, 2.2, 18); tg.rotateX(Math.PI / 2);
        const tm = new THREE.Mesh(tg, new THREE.MeshLambertMaterial({ color: C(214, 218, 222) }));
        tm.position.set(t[0], t[1], zr + 1.1); tm.castShadow = true; G.add(tm);
        const tp = new THREE.Mesh(new THREE.CylinderGeometry(0.9, 1.2, 0.35, 18).rotateX(Math.PI / 2), new THREE.MeshLambertMaterial({ color: C(60, 66, 74) }));
        tp.position.set(t[0], t[1], zr + 2.35); G.add(tp);
      })();

      // ---- reja blanca de tablillas entre las dos bodegas (radial, de la fachada hasta la orilla) ----
      const FH = 3.6, yG = (yB1 + yA0) / 2, fg = phi(yG), r0 = Rf - 0.3, r1 = 44.0, fLen = r1 - r0;
      const cvR = document.createElement('canvas'); cvR.width = 256; cvR.height = 288;
      const gR = cvR.getContext('2d');
      gR.fillStyle = '#e4e4de'; gR.fillRect(0, 86, 256, 14); gR.fillRect(0, 206, 256, 14);
      gR.fillStyle = '#f6f6f2';
      for (let i = 0; i < 8; i++) { const x = i * 32 + 4; gR.beginPath(); gR.moveTo(x, 288); gR.lineTo(x, 36); gR.lineTo(x + 12, 10); gR.lineTo(x + 24, 36); gR.lineTo(x + 24, 288); gR.closePath(); gR.fill(); }
      const txR = new THREE.CanvasTexture(cvR); txR.wrapS = txR.wrapT = THREE.RepeatWrapping; txR.repeat.set(fLen / 3.2, 1);
      const pgR = new THREE.PlaneGeometry(fLen, FH); pgR.rotateX(Math.PI / 2);
      const reja = new THREE.Mesh(pgR, new THREE.MeshLambertMaterial({ map: txR, transparent: true, alphaTest: 0.4, side: THREE.DoubleSide }));
      const rm = (r0 + r1) / 2; reja.position.set(lc[0] + rm * Math.cos(fg), lc[1] + rm * Math.sin(fg), zP + FH / 2 + 0.05); reja.rotation.z = fg; reja.castShadow = true; G.add(reja);
      [r0, r1].forEach(r => box(G, 0.4, 0.4, FH + 0.5, lc[0] + r * Math.cos(fg), lc[1] + r * Math.sin(fg), zP + (FH + 0.5) / 2, cB, { noShadow: true }));
    })();
  })();


  // ---------- 7) Estacionamiento de motos: asfalto oscuro, bordillo amarillo con 2 aberturas, entrada/salida de concreto ----------
  const dc = M(158, 195), R_D = 50;
  disco(dc[0], dc[1], R_D, 0.5, mat(C(78, 80, 88)));
  // aberturas del bordillo: oeste (entrada y salida hacia la calle) y noreste (camino rojo 1)
  anilloAbierto(dc[0], dc[1], R_D, R_D + 2.4, 0.9, cAmarillo, cAmarillo, [[Math.PI, 17 * Math.PI / 180], [332 * Math.PI / 180, 14 * Math.PI / 180], [130.5 * Math.PI / 180, 26 * Math.PI / 180]]);
  (function () {
    const j = [];
    for (let a = 0; a < 360; a += 12) { if (Math.abs(a - 130.5) < 27) continue; const r = a * Math.PI / 180; j.push(dc[0] + 24 * Math.cos(r), dc[1] + 24 * Math.sin(r), 0.52, dc[0] + 48 * Math.cos(r), dc[1] + 48 * Math.sin(r), 0.52); }
    lines(world, j, 0xe8e8e0, 0.8);
    const gC = new THREE.BoxGeometry(2.2, 0.55, 0.7), gA = new THREE.BoxGeometry(0.9, 0.5, 0.18), gR = new THREE.CylinderGeometry(0.42, 0.42, 0.28, 10),
          gM = new THREE.BoxGeometry(0.15, 0.95, 0.15), negro = mat(C(25, 25, 28));
    const colores = [C(200, 40, 40), C(30, 30, 34), C(40, 70, 170), C(220, 220, 220), C(230, 140, 30)].map(c => mat(c));
    function moto(x, y, ang, k) {
      const g = new THREE.Group(); g.position.set(x, y, 0.5); g.rotation.z = ang; world.add(g);
      const cu = new THREE.Mesh(gC, colores[k % 5]); cu.position.set(0, 0, 0.95); cu.castShadow = true; g.add(cu);
      const as = new THREE.Mesh(gA, negro); as.position.set(-0.3, 0, 1.4); g.add(as);
      [-0.85, 0.85].forEach(wx2 => { const w = new THREE.Mesh(gR, negro); w.position.set(wx2, 0, 0.42); g.add(w); });
      const ma = new THREE.Mesh(gM, negro); ma.position.set(0.9, 0, 1.45); g.add(ma);
    }
    const libre = a => Math.abs(a - 180) < 20 || Math.abs(a - 332) < 18 || Math.abs(a - 130.5) < 30;            // sin motos frente a las aberturas
    let k = 0;
    for (let a = 6; a < 360; a += 24) if (!libre(a)) { const r = a * Math.PI / 180; moto(dc[0] + 30 * Math.cos(r), dc[1] + 30 * Math.sin(r), r + Math.PI, k++); }
    for (let a = 6; a < 360; a += 12) if (!libre(a)) { const r = a * Math.PI / 180; moto(dc[0] + 42 * Math.cos(r), dc[1] + 42 * Math.sin(r), r + Math.PI, k++); }
  })();
  disco(dc[0], dc[1], 2.2, 0.56, mat(0xf4f1e8));
  // entrada y salida de concreto: dos carriles que cruzan la banqueta de la calle sur y bajan al asfalto del estacionamiento
  (function () {
    const x0 = glorietaPlaza.x + 4, x1 = glorietaPlaza.x + 11, x2 = glorietaPlaza.x + 16.5, x3 = dc[0] - R_D - 0.5;
    [-6.5, 6.5].forEach(dy => {
      const y = dc[1] + dy;
      addStrip(world, [[x0, y - 4, 0.25], [x1, y - 4, 1.13], [x2, y - 4, 1.13], [x3, y - 4, 0.52]],
                      [[x0, y + 4, 0.25], [x1, y + 4, 1.13], [x2, y + 4, 1.13], [x3, y + 4, 0.52]], cConc, false);
    });
  })();
  // descanso al final del andador de concreto
  box(world, 30, 12, 0.5, X_CAM, yFin - 6, 0.25, cConc, { noShadow: true });

  // ---------- 6) Árboles (copa redonda verde oscuro) ----------
  const verdesArbol = [C(34, 98, 52), C(28, 86, 48), C(40, 110, 58)];
  function arbolRedondo(x, y, r, k) {
    const g = new THREE.Group(); g.position.set(x, y, 0); world.add(g);
    box(g, r * 0.28, r * 0.28, r * 1.3, 0, 0, r * 0.65, C(112, 78, 50));
    const col = verdesArbol[k % 3];
    const a = new THREE.Mesh(new THREE.IcosahedronGeometry(r * 1.25, 1), mat(col));
    a.position.z = r * 2.1; a.castShadow = true; a.receiveShadow = true; g.add(a);
    const b = new THREE.Mesh(new THREE.IcosahedronGeometry(r * 0.8, 1), mat(col));
    b.position.set(r * 0.8, r * 0.3, r * 2.7); b.castShadow = true; g.add(b);
    balanceo.push({ g: g, fase: az() * 6.28 });
  }
    [[176,197],[190,193],[161,225],[283,211],[323,241]].forEach((q, k) => {
    if (k > 1) return;                       // solo se quedan los 2 árboles junto al andador
    const p = P(q[0], q[1]);
    p[0] = -174;                             // al este del cuadro de adoquín
    arbolRedondo(p[0], p[1], 3.6 + az() * 0.8, k);
  });

  // ---------- 7) Pinos a lo largo de la carretera y del círculo ----------
  [[197,289],[211,334],[216,344],[220,355],[204,379],[190,399],[182,424],[186,450],[188,456],[200,472],[209,480],[218,494],[318,485],[335,480]]
    .forEach((q, k) => { const p = P(q[0], q[1]); arbol(p[0], p[1], 3.2 + az() * 0.9, [0, 2, 3][k % 3] + 4 * k); });
  // Pinos en la isla de la glorieta de la curva
  const gp = glorietaPlaza;
  arbol(gp.x, gp.y, 3.6, 0);
  for (let k = 0; k < 5; k++) {
    const a = k * Math.PI * 2 / 5 + 0.3;
    arbol(gp.x + 7.8 * Math.cos(a), gp.y + 7.8 * Math.sin(a), 2.6, [2, 3, 0, 2, 3][k] + 4 * (k + 1));
  }

  // ---------- 8) Lámparas ----------
  [[300,185],[420,185],[372,398]].forEach(q => { const p = P(q[0], q[1]); lampara(p[0], p[1], 0.5, 9); });

  // ---------- 9) Peatón (mismo modelo que los corredores) que camina por el andador y cruza la calle ----------
  const peaton = new THREE.Group();
  (function () {
    const cuerpo = new THREE.CylinderGeometry(0.7, 0.8, 2.2, 8); cuerpo.rotateX(Math.PI / 2);
    const mc = new THREE.Mesh(cuerpo, new THREE.MeshLambertMaterial({ color: C(255, 200, 60) }));
    mc.position.z = 1.1; mc.castShadow = true;
    const mh = new THREE.Mesh(new THREE.SphereGeometry(0.62, 10, 8), new THREE.MeshLambertMaterial({ color: C(245, 205, 170) }));
    mh.position.z = 2.7; mh.castShadow = true;
    peaton.add(mc); peaton.add(mh);
    peaton.scale.set(1.3, 1.3, 1.3);
    world.add(peaton);
  })();
  const zSuelo = y => {
    const d = y - yR, a = Math.abs(d);
    if (a <= 10) return 0.3;
    if (a <= 11.1) return 0.3 + (a - 10) / 1.1 * 0.8;
    if (a <= 15.1) return 1.05;
    const base = d > 0 ? (y < PAD_Y1 ? 0.62 : 0.5) : 0.55, ram = d > 0 ? 21 : 17;
    return a >= ram ? base : 1.05 + (base - 1.05) * (a - 15.1) / (ram - 15.1);
  };
  const rec = { y: yR + 25, dir: 1, v: 5, y0: yR - 40, y1: yFin - 8 };
  actualizarPeatonPlaza = function (dt, t) {
      actualizarBandera(dt, tiempo);
    rec.y += rec.dir * rec.v * dt;
    if (rec.y > rec.y1) { rec.y = rec.y1; rec.dir = -1; }
    if (rec.y < rec.y0) { rec.y = rec.y0; rec.dir = 1; }
    peaton.position.set(X_CAM, rec.y, zSuelo(rec.y) + Math.abs(Math.sin(t * 7)) * 0.12);
    peaton.rotation.x = Math.sin(t * 7) * 0.06;
  };
})();
//---------------------------------------------------------------------------------------------------------------


// =====================================================================
//  RING DE BOX BAJO CARPA
// =====================================================================
(function ringBox() {
  const RING = { x: 141, y: 782, giro: 0 };
  const W = 58, D = 44;                       // tamaño de la carpa
  const ZE = 17, ZR = 24;                     // altura de aleros y de la cumbrera
  const PUERTA = 12;                          // ancho de la puerta del frente

  const gris = C(176, 182, 188), grisOsc = C(150, 156, 162);
  const blanco = C(240, 241, 236), rojo = C(205, 40, 44), azul = C(28, 80, 190);
  const lona = C(226, 228, 232), metal = C(196, 200, 204), grava = C(150, 142, 132);

  // Vidrio de la puerta 
  const vidrioPuerta = brillaDeNoche(new THREE.MeshPhongMaterial({
    color: C(120, 160, 185), transparent: true, opacity: 0.35,
    shininess: 90, specular: 0x99aabb, side: THREE.DoubleSide, depthWrite: false
  }));

  const g = new THREE.Group();
  g.position.set(RING.x, RING.y, 0);
  g.rotation.z = rad(RING.giro);
  world.add(g);

  function malla(pos, color) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(color));
    m.castShadow = true; m.receiveShadow = true;
    g.add(m);
  }
  function rod(a, b, r, color) {               // barra cilíndrica entre dos puntos
    const A = new THREE.Vector3(...a), B = new THREE.Vector3(...b), d = B.clone().sub(A);
    const m = new THREE.Mesh(new THREE.CylinderGeometry(r, r, d.length(), 8), mat(color));
    m.position.copy(A).add(B).multiplyScalar(0.5);
    m.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), d.normalize());
    m.castShadow = true;
    g.add(m);
  }

  // ---------- Piso de grava / tierra ----------
  box(g, W + 14, D + 12, 0.3, 0, 2, 0.15, grava, { noShadow: true });

  // ---------- Carpa ----------
  const hx = W / 2, hy = D / 2, ox = 2.5, oy = 2.5;       // ox, oy = volado del techo
  // Postes en las esquinas y a la mitad de los lados largos
  [[-hx, -hy], [hx, -hy], [-hx, hy], [hx, hy], [0, -hy], [0, hy]].forEach(p => {
    box(g, 1, 1, ZE, p[0], p[1], ZE / 2, metal, { edge: 0x777c82, edgeOpacity: .5 });
  });
  // Vigas de los aleros
  [-hy, hy].forEach(y => box(g, W, 0.6, 0.6, 0, y, ZE, metal));
  [-hx, hx].forEach(x => box(g, 0.6, D, 0.6, x, 0, ZE, metal));

  // Techo a dos aguas (cumbrera a lo largo de x)
  const X0 = -hx - ox, X1 = hx + ox, Y0 = -hy - oy, Y1 = hy + oy, zv = ZE - 1.2;
  malla([X0, Y0, zv, X1, Y0, zv, X1, 0, ZR,   X0, Y0, zv, X1, 0, ZR, X0, 0, ZR], gris);    // agua norte
  malla([X0, Y1, zv, X1, Y1, zv, X1, 0, ZR,   X0, Y1, zv, X1, 0, ZR, X0, 0, ZR], gris);    // agua sur
  // Faldón caído del frente
  malla([X0, Y1, zv, X1, Y1, zv, X1, Y1, zv - 2.2,  X0, Y1, zv, X1, Y1, zv - 2.2, X0, Y1, zv - 2.2], grisOsc);
  // Frontón del lado este (cerrado)
  malla([hx, -hy, ZE, hx, hy, ZE, hx, 0, ZR - 0.3], gris);

  // ---------- Paredes de lona ----------
  // Fondo (norte) y costado este
  box(g, W, 0.3, ZE, 0, -hy, ZE / 2, gris, { noShadow: true });
  box(g, 0.3, D, ZE, hx, 0, ZE / 2, gris, { noShadow: true });

  // Frente (sur): dos tramos de lona con puerta de vidrio al centro
  if (PUERTA <= 0) {
    box(g, W, 0.3, ZE, 0, hy, ZE / 2, gris, { noShadow: true });
  } else {
    const lw = hx - PUERTA / 2;                           // ancho de cada tramo de lona
    [-1, 1].forEach(s => {
      box(g, lw, 0.3, ZE, s * (hx + PUERTA / 2) / 2, hy, ZE / 2, gris, { noShadow: true });
    });
    box(g, PUERTA + 1, 0.3, 3, 0, hy, ZE - 1.5, gris, { noShadow: true });   // dintel sobre la puerta

    // Puerta de vidrio: dos hojas con marco metálico
    const zP0 = 0.3, zP1 = ZE - 3, hz = zP1 - zP0, zm = (zP0 + zP1) / 2;
    const hojaW = (PUERTA - 1.2) / 2;
    [-1, 1].forEach(s => {
      const cx = s * (hojaW / 2 + 0.3);
      box(g, hojaW, 0.2, hz, cx, hy + 0.05, zm, vidrioPuerta,
          { noShadow: true, edge: 0x2a3038, edgeOpacity: .7 });                             // vidrio
      box(g, hojaW, 0.4, 0.4, cx, hy + 0.05, zP1 - 0.2, metal, { noShadow: true });         // marco superior
      box(g, hojaW, 0.4, 0.4, cx, hy + 0.05, zP0 + 0.2, metal, { noShadow: true });         // marco inferior
      box(g, 0.4, 0.4, hz, cx - s * hojaW / 2, hy + 0.05, zm, metal, { noShadow: true });   // marco exterior
      box(g, 0.4, 0.4, hz, cx + s * hojaW / 2, hy + 0.05, zm, metal, { noShadow: true });   // marco interior
      box(g, 0.3, 0.6, 4, cx - s * 0.9, hy + 0.5, 6, metal, { noShadow: true });            // jaladera
    });
    box(g, 0.3, 0.3, hz, 0, hy + 0.05, zm, metal, { noShadow: true });                      // unión entre hojas
  }

  // Ventana en arco en la lona del costado este
  const arco = new THREE.CircleGeometry(4.2, 18, 0, Math.PI);
  arco.rotateX(Math.PI / 2); arco.rotateZ(Math.PI / 2);
  const ventana = new THREE.Mesh(arco, new THREE.MeshLambertMaterial({ color: C(236, 228, 205), side: THREE.DoubleSide }));
  ventana.position.set(hx + 0.25, 8, 5.2);
  g.add(ventana);
  box(g, 0.2, 8.4, 5.2, hx + 0.25, 8, 2.6, C(236, 228, 205), { noShadow: true });

  // ---------- Ring ----------
  const RX = -3, RY = -2, RS = 32, PH = 4.2;            // centro, lado y altura de la plataforma
  const rg = new THREE.Group();
  rg.position.set(RX, RY, 0);
  g.add(rg);

  box(rg, RS + 4, RS + 4, PH, 0, 0, PH / 2, blanco, { edge: 0x9a9ea6, edgeOpacity: .5 });    // faldón de lona
  box(rg, RS, RS, 0.4, 0, 0, PH + 0.2, lona, { edge: 0x888c94, edgeOpacity: .6 });           // lona
  // pliegues verticales del faldón (frente y fondo)
  (function () {
    const s = [], f = (RS + 4) / 2 + 0.05;
    for (let x = -RS / 2 + 2; x <= RS / 2 - 1.9; x += 6)
      s.push(x, f, 0.3, x, f, PH - 0.3,  x, -f, 0.3, x, -f, PH - 0.3);
    lines(rg, s, 0xb4b8c0, 0.8);
  })();

  // Esquineros y cuerdas
  const ZB = PH + 0.4, HP = 9;                          // base y alto de los postes
  const esq = [[-1, -1, rojo], [1, -1, azul], [1, 1, rojo], [-1, 1, azul]];
  const e = RS / 2 - 0.6;
  esq.forEach(([sx, sy, col]) => {
    box(rg, 1, 1, HP, sx * e, sy * e, ZB + HP / 2, col, { edge: 0x2a2a2a, edgeOpacity: .5 });
    box(rg, 1.9, 1.9, 1.6, sx * e, sy * e, ZB + HP * 0.55, col);                             // protectores
    box(rg, 1.9, 1.9, 1.6, sx * e, sy * e, ZB + HP * 0.3, col);
    box(rg, 1.9, 1.9, 1.6, sx * e, sy * e, ZB + HP * 0.8, col);
  });
  const cuerdas = [[ZB + HP * 0.3, blanco], [ZB + HP * 0.55, rojo], [ZB + HP * 0.8, blanco]];
  cuerdas.forEach(([z, col]) => {
    rod([-e, -e, z], [e, -e, z], 0.28, col);
    rod([e, -e, z], [e, e, z], 0.28, col);
    rod([e, e, z], [-e, e, z], 0.28, col);
    rod([-e, e, z], [-e, -e, z], 0.28, col);
  });

  // Escalones azules
  [0, 1, 2].forEach(i =>
    box(rg, 2.6, 7, PH * (3 - i) / 3.4, -RS / 2 - 3.2 - i * 2.4 + 2.4, 6, PH * (3 - i) / 6.8, azul, { edge: 0x10264f, edgeOpacity: .6 }));

  // ---------- Costal rojo colgado ----------
  box(g, 0.5, 14, 0.5, -hx + 4, -hy + 6, ZE - 1.5, metal);
  rod([-hx + 4, -hy + 6, ZE - 1.7], [-hx + 4, -hy + 6, 9], 0.12, metal);
  const costal = new THREE.Mesh(new THREE.CylinderGeometry(1.5, 1.5, 7, 12), mat(rojo));
  costal.rotation.x = Math.PI / 2;
  costal.position.set(-hx + 4, -hy + 6, 6);
  costal.castShadow = true;
  g.add(costal);

  // ---------- Sillas del costado este ----------
  [-6, 0, 6, 12].forEach(y => {
    box(g, 2.2, 2.2, 0.3, hx - 4, y, 2.4, C(150, 100, 60));
    box(g, 0.3, 2.2, 2.4, hx - 3.1, y, 3.6, C(150, 100, 60));
    [[-0.9, -0.9], [0.9, -0.9], [-0.9, 0.9], [0.9, 0.9]].forEach(p =>
      box(g, 0.25, 0.25, 2.3, hx - 4 + p[0], y + p[1], 1.2, C(90, 90, 96), { noShadow: true }));
  });

  // Barandal blanco junto a la lona este
  [1.2, 2.4].forEach(z => box(g, 0.3, D * 0.5, 0.3, hx - 1.2, 8, z + 1, blanco, { noShadow: true }));

  // ---------- Cuerdas amarillas de sujeción de la carpa ----------
  lines(g, [-hx, hy, ZE, -hx - 12, hy + 12, 0.3,
            hx, hy, ZE, hx + 12, hy + 12, 0.3,
            -hx, -hy, ZE, -hx - 12, -hy - 12, 0.3,
            hx, -hy, ZE, hx + 12, -hy - 12, 0.3], 0xe8c340, 1);

  // ---------- Etiqueta ----------
  etiqueta('Ring de box', RING.x, RING.y, ZR + 14, '#c0392b');

  // ---------- Botón en el menú de edificios ----------
  const gi = rad(RING.giro);
  EDIFICIOS.push({ nombre: 'Ring de box', x: RING.x, y: RING.y, alto: 14, color: '#d84a3a',
                   rotX: 1.0, rotZ: -gi, zoom: 2.4,
                   px: RING.x - 65 * Math.sin(gi), py: RING.y + 65 * Math.cos(gi),
                   yaw: gi });
})();

//------------------------------------------------------------------------------------------------------------------------
// =====================================================================
//  BODEGA a un lado del ring de box
// =====================================================================
class Bodega {
  constructor(o) {
    Object.assign(this, { x: 146, y: 838, giro: 0, largo: 42, ancho: 20,
                          alto: 12, bicis: true, nombre: 'Bodega' }, o || {});

    this.crema   = new THREE.MeshLambertMaterial({ color: C(236, 220, 172), emissive: C(30, 28, 20), side: THREE.DoubleSide });
    this.teja    = C(178, 88, 62);
    this.tejaOsc = C(120, 60, 46);
    this.zoclo   = C(150, 140, 120);
    this.madera  = C(120, 80, 50);
    this.metal   = C(150, 154, 160);

    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    this.g.rotation.z = rad(this.giro);
    world.add(this.g);

    this.cuerpo();
    this.techo();
    this.puertaYVentanas();
    this.tarima();
    if (this.bicis) this.bicicletas();

    etiqueta(this.nombre, this.x, this.y, this.alto + 16, '#b0643c');

    // Botón del menú: vista desde el frente (sur con giro 0)
    const gi = rad(this.giro);
    EDIFICIOS.push({ nombre: this.nombre, x: this.x, y: this.y, alto: this.alto, color: '#c98a5a',
                     rotX: 1.0, rotZ: -gi, zoom: 2.4,
                     px: this.x - 60 * Math.sin(gi), py: this.y + 60 * Math.cos(gi),
                     yaw: gi });
  }

  // ---------- muros y piso ----------
  cuerpo() {
    const g = this.g, L = this.largo, A = this.ancho, H = this.alto;
    const borde = { edge: 0x9a8a68, edgeOpacity: .3 };
    box(g, L + 2, A + 2, 0.6, 0, 0, 0.3, C(170, 168, 160), { noShadow: true });        // firme
    box(g, L, A, H, 0, 0, 0.5 + H / 2, this.crema, borde);                              // muros
    box(g, L + 0.6, A + 0.6, 1.2, 0, 0, 1.1, this.zoclo, { noShadow: true });           // zoclo
    // frontones triangulares (los extremos del techo a dos aguas)
    const RH = 5.5, z = 0.5 + H, pos = [];
    [-1, 1].forEach(s => pos.push(s * L / 2, -A / 2, z, s * L / 2, A / 2, z, s * L / 2, 0, z + RH));
    this.malla(pos, this.crema);
  }

  malla(pos, color) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, color.isMaterial ? color : new THREE.MeshLambertMaterial({ color: color, side: THREE.DoubleSide }));
    m.castShadow = true; m.receiveShadow = true;
    this.g.add(m);
    return m;
  }

  // ---------- techo a dos aguas con alero ----------
  techo() {
    const L = this.largo, A = this.ancho, H = this.alto;
    const ox = 2.5, oy = 3, RH = 5.5;                         // volado en los extremos y en los aleros
    const ze = 0.5 + H - 0.8, zr = 0.5 + H + RH + 0.4;
    const X0 = -L / 2 - ox, X1 = L / 2 + ox, Y = A / 2 + oy;

    [-1, 1].forEach(s => {
      this.malla([X0, s * Y, ze, X1, s * Y, ze, X1, 0, zr,   X0, s * Y, ze, X1, 0, zr, X0, 0, zr], this.teja);
    });
    // cumbrera y fascia oscura del alero
    box(this.g, X1 - X0, 0.9, 0.7, 0, 0, zr + 0.1, this.tejaOsc);
    [-1, 1].forEach(s => box(this.g, X1 - X0, 0.5, 0.9, 0, s * Y, ze - 0.2, C(70, 50, 44), { noShadow: true }));
    // cielo bajo el alero (se ve de abajo, oscuro)
    box(this.g, X1 - X0, 2 * Y, 0.25, 0, 0, ze - 0.55, C(96, 84, 76), { noShadow: true });
  }

  // ---------- puerta, ventanitas y escalón ----------
  puertaYVentanas() {
    const g = this.g, L = this.largo, A = this.ancho, H = this.alto, y = A / 2;
    // puerta de madera con marco (frente +y)
    const px = -L * 0.18;
    box(g, 6.4, 0.5, 9.4, px, y + 0.1, 0.5 + 4.7, C(210, 196, 150), { noShadow: true });        // marco
    box(g, 5.2, 0.6, 8.6, px, y + 0.2, 0.5 + 4.3, this.madera, { edge: 0x3b2a1a, edgeOpacity: .6, noShadow: true });
    box(g, 0.4, 0.4, 1.6, px + 1.8, y + 0.6, 4.6, this.metal, { noShadow: true });              // jaladera
    box(g, 8, 3, 0.5, px, y + 1.8, 0.75, C(170, 168, 160), { noShadow: true });                 // escalón
    // ventanas altas, chicas
    [L * 0.12, L * 0.34].forEach(x => {
      box(g, 4.2, 0.4, 2.6, x, y + 0.15, 8.6, C(36, 44, 52), { edge: 0xcfcfc4, edgeOpacity: .8, noShadow: true });
      box(g, 4.6, 0.3, 0.3, x, y + 0.3, 7.2, C(220, 214, 190), { noShadow: true });
    });
    // tubito / ducto en el muro
    box(g, 0.5, 0.5, H - 2, L / 2 - 2, -y - 0.4, 0.5 + (H - 2) / 2, this.metal, { noShadow: true });
  }

  // ---------- tarima de madera recargada en el muro (lado sur) ----------
  tarima() {
    const g = this.g, L = this.largo, A = this.ancho, y = A / 2 + 5.5;
    const tr = new THREE.Group();
    tr.position.set(-L / 2 + 5, y - 2.8, 0);
    g.add(tr);
    box(tr, 5, 0.5, 4.6, 0, 0, 2.6, C(110, 80, 52), { edge: 0x3b2a1a, edgeOpacity: .5, noShadow: true });
    for (let k = -2; k <= 2; k++) box(tr, 0.35, 0.6, 4.6, k * 1.1, 0.05, 2.6, C(80, 56, 38), { noShadow: true });
  }

  // ---------- bicicletas: fila frente al extremo oeste, apuntando al muro ----------
  bicicletas() {
    const g = this.g, L = this.largo;
    const x = -L / 2 - 5.5;                                   // distancia al muro oeste
    const colores = [C(190, 40, 40), C(40, 60, 150), C(30, 30, 34), C(220, 220, 224), C(190, 120, 30)];
    const rueda = new THREE.TorusGeometry(1.2, 0.12, 6, 16);
    const N = 7, sep = 2.4;
    for (let i = 0; i < N; i++) {
      const b = new THREE.Group();
      b.position.set(x + (i % 2) * 0.4, (i - (N - 1) / 2) * sep, 1.3);
      b.rotation.z = (i % 3 - 1) * 0.12;                      // ligeramente desalineadas
      g.add(b);
      const col = colores[i % colores.length];
      [-1.9, 1.9].forEach(dx => {
        const r = new THREE.Mesh(rueda, mat(C(40, 40, 44)));
        r.rotation.x = Math.PI / 2;
        r.position.set(dx, 0, 0);
        b.add(r);
      });
      lines(b, [-1.9, 0, 0,  0, 0, 1.6,   0, 0, 1.6,  1.9, 0, 0,   0, 0, 1.6,  -0.4, 0, 2.6,
                -0.4, 0, 2.6,  -1.4, 0, 2.6,   1.4, 0, 2.2,  1.9, 0, 0,   1.4, 0, 2.2,  1.4, 0, 3.0], col.getHex(), 1);
    }
  }
}

// En el contorno rojo: justo al sur de la carpa del ring de box.
const bodega1 = new Bodega({ x: 147, y: 824, giro: 0 });

//--------------------------------------------------------------------------------------------------------------------------

// =====================================================================
//  TALLERES (edificio largo: muros crema, techo de teja en dos alas, azotea blanca en medio)
// =====================================================================
class Talleres {
  constructor(o) {
    Object.assign(this, { x: -16, y: 864, giro: 0, largo: 280, ancho:27 , alto: 15,
                          nombre: 'Talleres' }, o || {});

    this.crema    = new THREE.MeshLambertMaterial({ color: C(232, 220, 190), emissive: C(34, 30, 22), side: THREE.DoubleSide });
    this.blanco   = new THREE.MeshLambertMaterial({ color: C(240, 240, 236), emissive: C(30, 30, 28), side: THREE.DoubleSide });
    this.teja     = C(188, 92, 64);
    this.teja2    = C(176, 82, 58);
    this.tejaOsc  = C(120, 60, 46);
    this.concreto = C(172, 171, 164);
    this.puerta   = C(214, 222, 226);
    this.metal    = C(190, 194, 198);
    this.RH = 4;                                             // altura de la cumbrera sobre el muro
    this.ON = 5.5; this.OS = 2.5;                            // alero norte (sobre el pasillo) y sur
    // Azotea blanca plana (fracción del largo, desde el oeste)
    this.fA = -this.largo / 2 + this.largo * 0.32;
    this.fB = -this.largo / 2 + this.largo * 0.54;

    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    this.g.rotation.z = rad(this.giro);
    world.add(this.g);

    this.cuerpo();
    this.techo();
    this.pasillo();
    this.fachadaNorte();
    this.fachadaSur();

    etiqueta(this.nombre, this.x, this.y, this.alto + this.RH + 14, '#c0603c');

    // Botón del menú: vista desde el sur (el lado de atrás, que da al pasto)
    const gi = rad(this.giro);
    EDIFICIOS.push({ nombre: this.nombre, x: this.x, y: this.y, alto: this.alto, color: '#c0603c',
                     rotX: 0.9, rotZ: -gi, zoom: 0.9,
                     px: this.x - 60 * Math.sin(gi), py: this.y + 60 * Math.cos(gi),
                     yaw: gi });
  }

  // ---------- utilidades ----------
  malla(pos, material) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, material.isMaterial ? material
      : new THREE.MeshLambertMaterial({ color: material, side: THREE.DoubleSide }));
    m.castShadow = true; m.receiveShadow = true;
    this.g.add(m);
    return m;
  }

  // Ventana: con reja blanca o simple (vidrio oscuro)
  texturaVentana(reja) {
    const cv = document.createElement('canvas');
    cv.width = 128; cv.height = 128;
    const c = cv.getContext('2d');
    c.fillStyle = '#f2f2ee'; c.fillRect(0, 0, 128, 128);                 // marco
    c.fillStyle = '#26323c'; c.fillRect(10, 10, 108, 108);               // vidrio
    c.fillStyle = 'rgba(255,255,255,.12)'; c.fillRect(10, 10, 108, 30);
    c.fillStyle = '#f2f2ee';
    if (reja) {
      for (let x = 30; x < 110; x += 26) c.fillRect(x - 3, 10, 6, 108);  // barrotes
      c.fillRect(10, 60, 108, 6);                                         // travesaño
    } else {
      c.fillRect(61, 10, 6, 108);                                         // parteluz
    }
    const t = new THREE.CanvasTexture(cv);
    t.anisotropy = 4;
    return t;
  }

  // Letrero "ESTUDIO X" (se dibuja volteado: el mundo está en espejo)
  texturaLetrero(letra) {
    const cv = document.createElement('canvas');
    cv.width = 256; cv.height = 128;
    const c = cv.getContext('2d');
    c.translate(256, 0); c.scale(-1, 1);
    c.fillStyle = '#e9ecee'; c.fillRect(0, 0, 256, 128);
    c.strokeStyle = '#8d949a'; c.lineWidth = 8; c.strokeRect(4, 4, 248, 120);
    c.fillStyle = '#1f3f9c'; c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = '700 40px Poppins, system-ui, sans-serif';
    c.fillText('ESTUDIO', 128, 40);
    c.font = '900 64px Poppins, system-ui, sans-serif';
    c.fillText(letra, 128, 92);
    const t = new THREE.CanvasTexture(cv);
    t.anisotropy = 4;
    return t;
  }

  // ---------- muros, firme y juntas de panel ----------
  cuerpo() {
    const g = this.g, L = this.largo, A = this.ancho, H = this.alto, hy = A / 2;
    const { fA, fB, RH } = this;
    const borde = { edge: 0x9a8a68, edgeOpacity: .25 };

    box(g, L + 1.4, A + 1.4, 0.6, 0, 0, 0.3, C(150, 148, 140), { noShadow: true });       // firme
    box(g, L, A, H, 0, 0, H / 2, this.crema, borde);                                      // muros
    // sección de azotea: muro un poco más alto
    box(g, fB - fA, A, 1.2, (fA + fB) / 2, 0, H + 0.6, this.crema, borde);

    // frontones triangulares: extremos y lados interiores de la azotea
    [-L / 2, fA, fB, L / 2].forEach(x => {
      this.malla([x, -hy, H, x, hy, H, x, 0, H + RH], this.crema);
    });

    // juntas verticales de panel (norte y sur)
    const s = [];
    for (let x = -L / 2 + 2; x < L / 2; x += 4) {
      s.push(x, -hy - 0.03, 0.6, x, -hy - 0.03, H);
      s.push(x, hy + 0.03, 0.6, x, hy + 0.03, H);
    }
    lines(g, s, 0xb4a484, 0.5);
  }

  // ---------- techo: dos alas de teja y azotea blanca plana en medio ----------
  techo() {
    const g = this.g, L = this.largo, A = this.ancho, H = this.alto, hy = A / 2;
    const { fA, fB, RH, ON, OS } = this;
    const Yn = hy + ON, Ys = hy + OS, zr = H + RH;
    const zeN = H - RH * ON / hy, zeS = H - RH * OS / hy;       // alturas de los aleros (el techo toca el muro a la altura H)
    const ox = 2.5;

    const ala = (xa, xb, col) => {
      this.malla([xa, -Yn, zeN, xb, -Yn, zeN, xb, 0, zr,   xa, -Yn, zeN, xb, 0, zr, xa, 0, zr], col);   // agua norte
      this.malla([xa, Ys, zeS, xb, Ys, zeS, xb, 0, zr,     xa, Ys, zeS, xb, 0, zr, xa, 0, zr], col);   // agua sur
      // plafón blanco inclinado bajo el alero norte (sobre el pasillo)
      this.malla([xa, -hy, H - 0.3, xb, -hy, H - 0.3, xb, -Yn, zeN - 0.3,
                  xa, -hy, H - 0.3, xb, -Yn, zeN - 0.3, xa, -Yn, zeN - 0.3], this.blanco);
      box(g, xb - xa, 0.4, 0.9, (xa + xb) / 2, -Yn, zeN, this.blanco, { noShadow: true });               // fascia blanca (norte)
      box(g, xb - xa, 0.4, 0.8, (xa + xb) / 2, Ys, zeS, C(90, 56, 44), { noShadow: true });              // fascia oscura (sur)
      box(g, xb - xa, 0.9, 0.5, (xa + xb) / 2, 0, zr + 0.15, this.tejaOsc);                              // cumbrera
    };
    ala(-L / 2 - ox, fA, this.teja);
    ala(fB, L / 2 + ox, this.teja2);

    // azotea blanca plana (con volado sobre el pasillo)
    const w = fB - fA + 1.5, zs = H + 1.5;
    box(g, w, Yn + Ys, 0.6, (fA + fB) / 2, (Ys - Yn) / 2, zs, this.blanco, { edge: 0xb0b0a8, edgeOpacity: .5 });
    box(g, w, Yn + Ys + 0.6, 0.5, (fA + fB) / 2, (Ys - Yn) / 2, zs + 0.5, C(226, 226, 222), { noShadow: true });  // pretil bajo
  }

  // ---------- pasillo de concreto entre Talleres y la Duela ----------
  pasillo() {
    const g = this.g, L = this.largo, hy = this.ancho / 2;
    box(g, L, 6, 0.6, 0, -hy - 3, 0.3, this.concreto, { noShadow: true });
    const j = [];
    for (let x = -L / 2 + 6; x < L / 2; x += 6) j.push(x, -hy - 6, 0.62, x, -hy, 0.62);
    j.push(-L / 2, -hy - 3, 0.62, L / 2, -hy - 3, 0.62);                  // junta larga al centro
    lines(g, j, 0x8c8c86, 0.7);
  }

  // ---------- lado norte: puertas Estudio A..G con letrero, ventanas con reja y horario ----------
  // ---------- lado norte: 4 ventanas en el extremo oeste + puertas Estudio A..G (A al este, G al oeste) ----------
  fachadaNorte() {
    const g = this.g, L = this.largo, hy = this.ancho / 2, yN = -hy;
    const N = 7, letras = 'ABCDEFG';
    const FRANJA = 44;                                   // ancho del extremo oeste que lleva solo ventanas
    const x0 = -L / 2 + FRANJA, S = (L / 2 - x0) / N;    // los módulos de puerta empiezan después de la franja
    const matVent = new THREE.MeshLambertMaterial({ map: this.texturaVentana(true), side: THREE.DoubleSide });
    const geoVent = new THREE.PlaneGeometry(5, 5);
    geoVent.rotateX(Math.PI / 2);
    const geoSign = new THREE.PlaneGeometry(3.8, 1.9);
    geoSign.rotateX(Math.PI / 2);

    const ventana = x => {
      box(g, 5.6, 0.3, 5.6, x, yN - 0.15, 0.6 + 6.2, this.blanco, { noShadow: true });
      const v = new THREE.Mesh(geoVent, matVent);
      v.position.set(x, yN - 0.32, 0.6 + 6.2);
      g.add(v);
    };

    // Extremo oeste: 4 ventanas con reja
    for (let k = 0; k < 4; k++) ventana(-L / 2 + 7.5 + k * 10.5);

    for (let i = 0; i < N; i++) {
      const cx = x0 + S * (i + 0.5), ux = cx - 9;

      // marco, hoja de la puerta y chapa
      box(g, 5.8, 0.5, 11.8, ux, yN - 0.25, 0.6 + 5.9, this.blanco, { noShadow: true });
      box(g, 4.6, 0.4, 11.2, ux, yN - 0.32, 0.6 + 5.6, this.puerta, { edge: 0x8a9298, edgeOpacity: .6, noShadow: true });
      box(g, 0.5, 0.5, 0.5, ux + 1.7, yN - 0.7, 5.6, this.metal, { noShadow: true });

      // letrero "ESTUDIO X" y cartelito de horario
      const sg = new THREE.Mesh(geoSign, new THREE.MeshLambertMaterial({
        map: this.texturaLetrero(letras[N - 1 - i]), emissive: C(60, 60, 60), side: THREE.DoubleSide }));
      sg.position.set(ux - 0.2, yN - 0.62, 0.6 + 8.8);
      g.add(sg);
      box(g, 1.7, 0.15, 2.6, ux + 0.1, yN - 0.5, 0.6 + 4.8, C(214, 218, 222), { noShadow: true });

      // dos ventanas con reja a la derecha de la puerta
      [7.5, 13.2].forEach(d => ventana(cx + d));
    }
  }

  // ---------- lado sur (atrás): ventanas altas y puertas ----------
  fachadaSur() {
    const g = this.g, L = this.largo, hy = this.ancho / 2, yS = hy;
    const N = 7, S = L / N;
    const matVent = new THREE.MeshLambertMaterial({ map: this.texturaVentana(false), side: THREE.DoubleSide });
    const geoVent = new THREE.PlaneGeometry(3.8, 2.8);
    geoVent.rotateX(Math.PI / 2);

    for (let i = 0; i < N; i++) {
      const cx = -L / 2 + S * (i + 0.5), ux = cx - 11;

      // puerta: blanca o abierta (oscura), alternando
      box(g, 5.4, 0.5, 8.6, ux, yS + 0.25, 0.6 + 4.3, this.blanco, { noShadow: true });
      if (i % 2) box(g, 4.2, 0.4, 8.0, ux, yS + 0.32, 0.6 + 4.0, C(20, 22, 26), { noShadow: true });
      else       box(g, 4.2, 0.4, 8.0, ux, yS + 0.32, 0.6 + 4.0, this.puerta, { edge: 0x8a9298, edgeOpacity: .6, noShadow: true });

      // cuatro ventanas altas seguidas
      [-3, 2, 7, 12].forEach(d => {
        box(g, 4.4, 0.3, 3.4, cx + d, yS + 0.15, 9.0, this.blanco, { noShadow: true });
        const v = new THREE.Mesh(geoVent, matVent);
        v.position.set(cx + d, yS + 0.32, 9.0);
        g.add(v);
      });
    }
  }
}

// Debajo de la Duela, a lo largo de todo su muro sur. A = este, G = oeste.
const talleres1 = new Talleres({ x: -16, y: 864, giro: 0 });

//--------------------------------------------------------------------------------------------------------------------------
// =====================================================================
//  BAÑOS DE LOS TALLERES 
// =====================================================================
class BañosTaller {
  constructor(o) {
    Object.assign(this, { x: -134, y: 933, giro: 90, largo: 42, ancho: 40, alto: 16, puertasX: 0,
                          nombre: 'Baños', ventanasPorLado: 3, tinaco: true, enMenu: false }, o || {});

    this.crema   = new THREE.MeshLambertMaterial({ color: C(236, 224, 184), emissive: C(34, 30, 20), side: THREE.DoubleSide });
    this.blanco  = C(244, 244, 240);
    this.teja    = C(190, 84, 58);
    this.tejaOsc = C(138, 60, 44);
    this.cafe    = C(110, 66, 42);
    this.zoclo   = C(150, 146, 134);
    this.concreto = C(172, 171, 164);
    this.puerta  = C(196, 204, 208);
    this.metal   = C(150, 154, 160);
    this.vidrio  = brillaDeNoche(new THREE.MeshPhongMaterial({
      color: C(26, 32, 40), shininess: 70, specular: 0x667788, side: THREE.DoubleSide }));
    this.RH = 4.5;                          // altura de la cumbrera sobre el muro
    this.Z0 = 0.4;                          // altura del firme

    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    this.g.rotation.z = rad(this.giro);
    world.add(this.g);

    this.cuerpo();
    this.techo();
    this.frente();
    this.trasera();
    if (this.tinaco) this.bloqueTinaco();

    etiqueta(this.nombre, this.x, this.y, this.alto + this.RH + 14, '#8a6f4e');

    // Botón del menú de edificios + punto de recorrido: de frente a las puertas
    if (!this.enMenu) return;               // enMenu: true para que vuelva a salir en la lista de Edificios
    const gi = rad(this.giro);
    EDIFICIOS.push({ nombre: this.nombre, x: this.x, y: this.y, alto: this.alto, color: '#b98a5a',
                     rotX: 1.0, rotZ: -gi, zoom: 2.6,
                     px: this.x - 55 * Math.sin(gi), py: this.y + 55 * Math.cos(gi),
                     yaw: gi });
  }

  // ---------- utilidades ----------
  malla(pos, color) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, color.isMaterial ? color
      : new THREE.MeshLambertMaterial({ color: color, side: THREE.DoubleSide }));
    m.castShadow = true; m.receiveShadow = true;
    this.g.add(m);
    return m;
  }

  // Ventana con marco blanco, vidrio oscuro y parteluz (en el muro de y = yb, mirando hacia d = +1 / -1)
  ventana(x, yb, d) {
    const g = this.g, zc = this.Z0 + this.alto * 0.6;
    box(g, 4.4, 0.4, 3.6, x, yb + d * 0.2, zc, this.blanco, { noShadow: true });
    box(g, 3.6, 0.3, 2.8, x, yb + d * 0.35, zc, this.vidrio, { noShadow: true, edge: 0x111111, edgeOpacity: .6 });
    box(g, 0.25, 0.4, 2.8, x, yb + d * 0.45, zc, this.blanco, { noShadow: true });       // parteluz vertical
    box(g, 3.6, 0.4, 0.25, x, yb + d * 0.45, zc, this.blanco, { noShadow: true });       // travesaño
  }

  // ---------- firme, muros y frontones ----------
  cuerpo() {
    const g = this.g, L = this.largo, A = this.ancho, H = this.alto, z0 = this.Z0, RH = this.RH;
    const borde = { edge: 0x9a8a68, edgeOpacity: .3 };

    box(g, L + 6, A + 6, z0, 0, 0, z0 / 2, this.concreto, { noShadow: true });              // firme
    box(g, L, A, H, 0, 0, z0 + H / 2, this.crema, borde);                                    // muros
    box(g, L + 0.6, A + 0.6, 1.4, 0, 0, z0 + 0.7, this.zoclo, { noShadow: true });           // zoclo

    // frontones triangulares de los dos extremos
    const zt = z0 + H, pos = [];
    [-1, 1].forEach(s => pos.push(s * L / 2, -A / 2, zt, s * L / 2, A / 2, zt, s * L / 2, 0, zt + RH));
    this.malla(pos, this.crema);

    // juntas verticales de panel (frente y atrás)
    const j = [];
    for (let x = -L / 2 + 3; x < L / 2; x += 3) {
      j.push(x, A / 2 + 0.03, z0 + 1.4, x, A / 2 + 0.03, zt);
      j.push(x, -A / 2 - 0.03, z0 + 1.4, x, -A / 2 - 0.03, zt);
    }
    lines(g, j, 0xb4a484, 0.4);
  }

  // ---------- techo de teja roja a dos aguas con alero y fascia café ----------
  techo() {
    const g = this.g, L = this.largo, A = this.ancho, H = this.alto, z0 = this.Z0, RH = this.RH;
    const ox = 2.2, oy = 2.6;                                // volado en los extremos y en los aleros
    const zt = z0 + H, zr = zt + RH, ze = zt - RH * oy / (A / 2);
    const X0 = -L / 2 - ox, X1 = L / 2 + ox, Y = A / 2 + oy;

    [-1, 1].forEach(s => {
      this.malla([X0, s * Y, ze, X1, s * Y, ze, X1, 0, zr,   X0, s * Y, ze, X1, 0, zr, X0, 0, zr], this.teja);
      box(g, X1 - X0, 0.5, 0.9, 0, s * Y, ze - 0.1, this.cafe, { noShadow: true });            // fascia café del alero
      // fascia café inclinada en los dos remates laterales
      const rise = zr - ze, len = Math.hypot(Y, rise), ang = -s * Math.atan2(rise, Y);
      [-1, 1].forEach(e => {
        const m = box(g, 0.5, len, 0.7, e * X1, s * Y / 2, (ze + zr) / 2, this.cafe, { noShadow: true });
        m.rotation.x = ang;
      });
    });
    box(g, X1 - X0, 1, 0.7, 0, 0, zr + 0.1, this.tejaOsc);                                      // cumbrera

    // hileras de teja (líneas que bajan por cada agua)
    const t = [];
    for (let x = X0 + 1; x < X1; x += 1.6) [-1, 1].forEach(s => t.push(x, s * Y, ze + 0.02, x, 0, zr + 0.02));
    lines(g, t, 0x8a3a28, 0.55);
    // cielo bajo el alero
    box(g, X1 - X0, 2 * Y, 0.25, 0, 0, ze - 0.6, C(96, 84, 76), { noShadow: true });
  }

  // ---------- frente (+y): 2 puertas grises juntas al centro y ventanas a los lados ----------
  frente() {
    const g = this.g, L = this.largo, A = this.ancho, z0 = this.Z0, y = A / 2;
    const HP = this.alto * 0.72, X = this.puertasX;           // alto de la hoja y posición de las puertas

    [-1, 1].forEach(s => {
      const px = X + s * 2.55;
      box(g, 4.9, 0.5, HP + 0.8, px, y + 0.25, z0 + (HP + 0.8) / 2, this.blanco, { noShadow: true });                 // marco blanco
      box(g, 4.1, 0.4, HP, px, y + 0.4, z0 + HP / 2, this.puerta, { edge: 0x7e868c, edgeOpacity: .6, noShadow: true });   // hoja gris
      box(g, 0.3, 0.3, 1.6, px - s * 1.5, y + 0.75, z0 + HP * 0.5, this.metal, { noShadow: true });                          // jaladera
      box(g, 3.2, 0.3, 0.35, px, y + 0.7, z0 + 1.6, C(170, 178, 182), { noShadow: true });                              // zoclo de la hoja
      box(g, 3.2, 0.3, 0.35, px, y + 0.7, z0 + HP - 1.6, C(170, 178, 182), { noShadow: true });
    });

    // escalón de concreto frente a las puertas
    box(g, 14, 3, 0.45, X, y + 1.6, z0 + 0.22, this.concreto, { noShadow: true });

    // ventanas a los dos lados
    const n = this.ventanasPorLado;
    for (let k = 0; k < n; k++) [-1, 1].forEach(s => {
      const vx = X + s * (13 + k * 7.5);
      if (Math.abs(vx) < L / 2 - 3.4) this.ventana(vx, y, 1);   // solo si cabe en el muro
    });
  }

  // ---------- parte trasera (-y): ventanas ----------
  trasera() {
    const A = this.ancho, n = this.ventanasPorLado + 1;
    for (let k = 0; k < n; k++) {
      this.ventana(-this.largo / 2 + 9 + k * (this.largo - 18) / (n - 1), -A / 2, -1);
    }
  }

  // ---------- bloque (tinaco) crema que sobresale atrás del techo, como en la foto real ----------
  bloqueTinaco() {
    const g = this.g, A = this.ancho, H = this.alto, z0 = this.Z0, RH = this.RH;
    const zt = z0 + H, w = 14, d = 10, alto = RH + 7, y = -A * 0.2;
    const tx = this.puertasX + 4;
    box(g, w, d, alto, tx, y, zt - 1 + alto / 2, this.crema, { edge: 0x9a8a68, edgeOpacity: .35 });
    box(g, w + 0.8, d + 0.8, 0.6, tx, y, zt - 1 + alto + 0.3, C(214, 206, 180), { noShadow: true });   // tapa
    // tubito de ventilación
    box(g, 0.5, 0.5, 4, tx + w / 2 - 2, y + d / 2 - 1.5, zt - 1 + alto + 2.6, this.metal, { noShadow: true });
  }
}

// En el rectángulo naranja: al sur de los Talleres, pegado a la izquierda. Ya sin el tramo del lado norte (el que encerraste en morado).
// Para moverlo cambia x / y · para girarlo giro (90 = el frente mira al oeste) · tamaño: largo / ancho / alto.
const banosTaller1 = new BañosTaller({ x: -134, y: 933, giro: 90 });
//--------------------------------------------------------------------------------------------------------------------------


// =====================================================================
//  BANQUETA EXTERIOR (lado de afuera de la autopista) con faroles blancos, igual que la del bulevar
// =====================================================================
(function banquetaAutopistaExterior() {
  const ANCHO = 19, LOSA = 14, cb = 1.1, W = 10, ZF = 1.0, ZL = 1.04, ZJ = 1.07, SEP_FAROL = 60;
  const tonos = [C(168, 168, 162), C(180, 179, 172), C(157, 158, 154)];
  const cJunta = C(112, 113, 108), azulF = C(24, 70, 160), blancoF = C(240, 241, 236), grisF = C(150, 156, 164);
  const q = remuestrear(rutaCarreteraOeste, 1);
  let rec = 0;
  const dist = q.map((p, i) => (i ? rec += Math.hypot(p[0] - q[i - 1][0], p[1] - q[i - 1][1]) : 0));
  const medio = dist.map(d => 4 * Math.max(0, 1 - d / 45));
  const CX = -100, CY = 450;
  const lado = (i, d) => {
    const n = normalEn(q, i), base = medio[i] + W + d;
    const a = [q[i][0] + n[0] * base, q[i][1] + n[1] * base], b = [q[i][0] - n[0] * base, q[i][1] - n[1] * base];
    const s = Math.hypot(a[0] - CX, a[1] - CY) < Math.hypot(b[0] - CX, b[1] - CY) ? -1 : 1;   // lado de AFUERA
    return [q[i][0] + n[0] * s * base, q[i][1] + n[1] * s * base];
  };
  const salta = i => {
    const p = q[i];
    return p[1] < 240
        || (Math.abs(p[0] + 204) < 22.6 && p[1] > 690)   // abertura para el adoquín / andador de la plaza
        || Math.hypot(p[0] - glorietaPlaza.x, p[1] - glorietaPlaza.y) < 42;   // glorieta de pinos de la curva
  };
  const zona = i => q[i][0] > 100 && q[i][0] < 260 && q[i][1] > 585 && q[i][1] < 715;     // curva en "S": tramitos sueltos
  let run = [];
  const cerrar = () => {
    if (run.length > 2) {
      const I = run.map(i => [...lado(i, cb), ZF]), O = run.map(i => [...lado(i, cb + ANCHO), ZF]);
      addStrip(world, I, O, cJunta, false);
      addStrip(world, O, O.map(p => [p[0], p[1], 0]), cBordillo, false);
      let k = 0, ini = 0;
      const d0 = dist[run[0]];
      for (let j = 1; j <= run.length; j++) {
        const fin = j === run.length;
        const cambia = !fin && Math.floor((dist[run[j]] - d0) / LOSA) !== Math.floor((dist[run[j - 1]] - d0) / LOSA);
        if (fin || cambia) {
          const a = ini, b = Math.min(j, run.length - 1);
          if (b - a >= 1) {
            const sub = run.slice(a, b + 1);
            const Ii = sub.map(i => [...lado(i, cb + 0.15), ZL]), Oo = sub.map(i => [...lado(i, cb + ANCHO - 0.15), ZL]);
            addStrip(world, Ii, Oo, tonos[k % 3], false);
          }
          const i = run[Math.min(j, run.length - 1)], i2 = run[Math.min(j + 1, run.length - 1)];
          if (!fin && i2 !== i) {
            const t = [q[i2][0] - q[i][0], q[i2][1] - q[i][1]], L = Math.hypot(t[0], t[1]) || 1;
            const A = lado(i, cb), B = lado(i, cb + ANCHO), e = 0.3;
            addStrip(world, [[A[0], A[1], ZJ], [B[0], B[1], ZJ]],
                            [[A[0] + t[0] / L * e, A[1] + t[1] / L * e, ZJ], [B[0] + t[0] / L * e, B[1] + t[1] / L * e, ZJ]], cJunta, false);
          }
          ini = j; k++;
        }
      }
    }
    run = [];
  };
  q.forEach((p, i) => { if (salta(i) || zona(i)) cerrar(); else run.push(i); });
  cerrar();
  for (let i = 0; i < q.length - 1; i++) {
    if (salta(i) || salta(i + 1) || !(zona(i) || zona(i + 1))) continue;
    const I = [i, i + 1].map(k => [...lado(k, cb), ZL]), O = [i, i + 1].map(k => [...lado(k, cb + ANCHO), ZL]);
    addStrip(world, I, O, tonos[1], false);
    const Of = O.map(p => [p[0], p[1], ZF]);
    addStrip(world, Of, Of.map(p => [p[0], p[1], 0]), cBordillo, false);
  }
  // faroles blancos sobre la banqueta, junto a la orilla exterior
  function farol(x, y) {
    box(world, 1.1, 1.1, 2, x, y, 2, azulF);
    box(world, 0.6, 0.6, 17, x, y, 9.5, blancoF);
    const foco = new THREE.Mesh(new THREE.SphereGeometry(1.3, 10, 8), bombillaMat);
    foco.position.set(x, y, 18.8);
    foco.scale.z = 0.75;
    world.add(foco);
    box(world, 3, 3, 0.5, x, y, 19.9, grisF);
    const luz = new THREE.Sprite(brilloMat);
    luz.position.copy(foco.position);
    luz.scale.set(16, 16, 1);
    world.add(luz);
  }
  let prox = 30;
  q.forEach((p, i) => {
    if (salta(i) || zona(i) || dist[i] < prox) return;
    const f = lado(i, cb + ANCHO - 2.5);
    farol(f[0], f[1]);
    prox = dist[i] + SEP_FAROL;
  });
})();

// Extraído de jesstesjo.html (líneas 3896–4659). Pegar en el mismo lugar del HTML, dentro del <script> principal.
// Depende de helpers ya existentes en el HTML: C, rad, box, cono, lines, addStrip, mat, world, etiqueta, balanceo, bombillaMat, brilloMat, aplicarTiempo.

// =====================================================================
//  BIBLIOTECA · EDIFICIO D  (frente al Edificio E)
//  CX / CY = centro · GIRO = hacia dónde mira el frente
//  GIRO 0 = mira al este (hacia el E) · 90 = sur · 180 = oeste · -90 = norte
//  ESCALA = tamaño general
//  Izquierda (sur, +y): ala larga, camino con barandales y botes.
//  Derecha (norte, -y): ala corta, D, jardinera y descanso.
// =====================================================================
(function biblioteca() {
  const CX = -265, CY = 327, GIRO = 0, ESCALA = 1;
  const X_PARK = -213;            // borde oeste del estacionamiento (donde termina la rampa)
  const X_CAM_TRAS = -285;        // camino trasero del gimnasio

  const blanco = C(244, 244, 240), crema2 = C(232, 232, 226);
  const gris = C(176, 178, 184), grisM = C(150, 152, 158);
  const azul = C(24, 62, 160), concreto = C(176, 175, 168), amarillo = C(232, 180, 45);
  const rejaC = C(170, 190, 218), metal = C(176, 184, 192);
  const vidrioOsc = new THREE.MeshPhongMaterial({ color: C(20, 26, 34), shininess: 90, specular: 0x8899aa });
  const vidrioG = new THREE.MeshPhongMaterial({ color: C(40, 66, 74), shininess: 90, specular: 0x99aaaa });
  const ventana = new THREE.MeshPhongMaterial({ color: C(30, 36, 44), shininess: 60, specular: 0x556677 });
  const marco = { edge: 0x14161a, edgeOpacity: .6, noShadow: true };
  const borde = { edge: 0x6a6a64, edgeOpacity: .3 };
  const bAzul = { edge: 0x10264f, edgeOpacity: .5 };
  const FUENTE = 'Poppins, system-ui, sans-serif';

  const g = new THREE.Group();
  g.position.set(CX, CY, 0);
  g.rotation.z = rad(GIRO);
  g.scale.set(ESCALA, ESCALA, ESCALA);
  world.add(g);

  // x local: adelante (+) / atrás (-) · y local: + = IZQUIERDA (sur), - = DERECHA (norte)
  const L = 100, D = 42, H = 19;                 // H = altura del edificio (antes 14)
  const EXT = 42;                   // cuánto se alarga el edificio hacia el sur
  const XF = D / 2, XB = -D / 2;
  const ZF = H - 4.4;               // parte baja de la fachada superior
  const ZP = 1.1;                   // altura de la plataforma de entrada
  const XR = X_PARK - CX;           // x local del estacionamiento

  // ---------- Rótulo (plano con texto que mira al frente) ----------
  function rotulo(y, z, w, h, dibujar, px, res) {
    const cw = res || 1024, ch = Math.round(cw * h / w);
    const cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const c2 = cv.getContext('2d');
    c2.translate(cw, 0); c2.scale(-1, 1);
    dibujar(c2, cw, ch);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(w, h);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex, transparent: true, depthWrite: false }));
    m.position.set(px, y, z);
    g.add(m);
  }
  // Bloque azul en forma de "H" sobre la fachada
  function bloqueH(y, z) {
    [-1.1, 1.1].forEach(d => box(g, 1.5, 1.5, 4.2, XF + 2, y + d, z, azul, bAzul));
    box(g, 1.3, 1.1, 1, XF + 2, y, z, azul, bAzul);
  }

  // ---------- Cuerpo, fachada superior y azotea escalonada ----------
  box(g, D, L + EXT, H, 0, EXT / 2, H / 2, blanco, borde);
  box(g, 1.2, L + EXT + 0.6, 4.4, XF + 0.6, EXT / 2, H - 2.2, crema2, borde);                    // fachada superior
  box(g, D + 1.2, L + EXT + 1.2, 0.8, 0, EXT / 2, H + 0.4, crema2, borde);                       // azotea
  box(g, 26, 70, 1.6, -9, -4, H + 1.6, blanco, borde);                               // segundo nivel
  box(g, 12, 12, 3.4, -9, -14, H + 4.1, blanco, borde);                              // caja superior
  box(g, 5, 4, 1.6, -9, -14, H + 6.6, C(160, 162, 166), borde);
  box(g, 0.3, 0.3, 10, -12, 10, H + 7.4, C(70, 70, 76));                             // antena

  // ---------- ENTRADA: pilastras, cristales, letrero ----------
  [1.2, -14, -29.2].forEach(y => box(g, 2.4, 2.4, ZF, XF + 1.1, y, ZF / 2, blanco, borde));
  [-6.4, -21.6].forEach(yc => {
    const hV = H - 6.2, zV = 1.1 + hV / 2;                 // vidrio alto: de la plataforma casi hasta el letrero
    box(g, 0.5, 11.6, hV, XF + 0.15, yc, zV, vidrioOsc, { noShadow: true });
    for (let y = yc - 5.8; y <= yc + 5.81; y += 2.9) box(g, 0.3, 0.3, hV, XF + 0.45, y, zV, C(40, 44, 50), marco);
    [3.6, 6.8, 10, 13].filter(z => z < hV + 0.5).forEach(z => box(g, 0.3, 11.6, 0.3, XF + 0.45, yc, z, C(40, 44, 50), marco));
  });
  box(g, 1, 29.6, 3.1, XF + 1.7, -14, H - 2.45, blanco, { edge: 0x1a3fa0, edgeOpacity: .7 });
  rotulo(-14, H - 2.45, 29.6, 3.1, (c, cw, ch) => {
    c.fillStyle = '#f4f5f8'; c.fillRect(0, 0, cw, ch);
    c.fillStyle = '#1f4fd8';
    const sz = ch * 0.075;
    for (let i = 0; i < 3; i++) for (let j = 0; j < 7; j++) {
      const yy = ch * 0.1 + j * (ch * 0.8 / 7);
      c.fillRect(ch * 0.12 + i * sz * 1.5, yy, sz, sz);
      c.fillRect(cw - ch * 0.12 - sz - i * sz * 1.5, yy, sz, sz);
    }
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = '900 ' + ch * 0.42 + 'px ' + FUENTE; c.fillText('BIBLIOTECA', cw / 2, ch * 0.3);
    c.font = '800 ' + ch * 0.27 + 'px ' + FUENTE; c.fillText('“Ing. Carlos Peralta Quintero”', cw / 2, ch * 0.7);
  }, XF + 2.25, 2048);

  // ---------- Plataforma, escalón, RAMPA hacia el estacionamiento ----------
  box(g, 4, 32, ZP, XF + 2, -12, ZP / 2, concreto, { noShadow: true });              // plataforma
  box(g, 0.5, 32, 0.15, XF + 4, -12, ZP + 0.03, amarillo, { noShadow: true });       // borde amarillo
  box(g, 4, 0.5, 0.15, XF + 2, 4, ZP + 0.03, amarillo, { noShadow: true });
  box(g, 4, 0.5, 0.15, XF + 2, -28, ZP + 0.03, amarillo, { noShadow: true });
  box(g, 2.2, 11, 0.75, XF + 5.1, -7, 0.375, concreto, { noShadow: true });          // escalón frente a la puerta izquierda
  box(g, 0.4, 11, 0.14, XF + 6.1, -7, 0.78, amarillo, { noShadow: true });
  // Apron de concreto
  box(g, XR - (XF + 4), 18.5, 0.4, (XR + XF + 4) / 2, -6.25, 0.2, concreto, { noShadow: true });
  box(g, XR - (XF + 4), 4.5, 0.4, (XR + XF + 4) / 2, -27.75, 0.2, concreto, { noShadow: true });
  // Rampa: baja desde la plataforma hasta el borde del estacionamiento
  const RAMPA = [[-16, -25]];
  addStrip(g, [[XF + 4, -16, ZP], [XR, -16, 0.4]], [[XF + 4, -25, ZP], [XR, -25, 0.4]], concreto, false);
  [-16, -25].forEach(y => {
    addStrip(g, [[XF + 4, y, 0], [XR, y, 0]], [[XF + 4, y, ZP], [XR, y, 0.4]], concreto, false);   // costado
    addStrip(g, [[XF + 4, y, ZP + 0.02], [XR, y, 0.42]], [[XF + 4, y + (y > -20 ? -0.6 : 0.6), ZP + 0.02], [XR, y + (y > -20 ? -0.6 : 0.6), 0.42]], amarillo, false);
  });
  // ---------- ALA IZQUIERDA (larga): base inclinada, pilastras, ventanas ----------
  box(g, 2.2, 49.7 + EXT, 3.2, XF + 1.1, 25.15 + EXT / 2, 1.6, blanco, borde);
  const alf = box(g, 2.8, 49.7 + EXT, 0.4, XF + 1.0, 25.15 + EXT / 2, 3.5, crema2, borde);
  alf.rotation.y = 0.5;
  [9.9, 18.3, 26.7, 35.1, 43.5, 49, 57.4, 65.8, 74.2, 82.6, 91].forEach(y => {
    box(g, 1.8, 1.8, ZF, XF + 0.9, y, ZF / 2, blanco, borde);
    box(g, 2.1, 2.1, 0.8, XF + 0.9, y, 1.0, azul, { noShadow: true });
  });
  [[5.55, 7.2], [14.1, 7.2], [22.5, 7.2], [30.9, 7.2], [39.3, 7.2], [47.7, 7.2], [56.1, 7.2], [64.5, 7.2], [72.9, 7.2], [81.3, 7.2], [88.2, 4.2]].forEach(([y, w]) => [7.3, 7.3 + (H - 14)].forEach(zv => {
    box(g, 0.4, w, 3.8, XF + 0.15, y, zv, ventana, marco);
    box(g, 0.2, 0.3, 3.8, XF + 0.4, y, zv, C(205, 208, 214), marco);
    box(g, 0.2, w, 0.3, XF + 0.4, y, zv, C(205, 208, 214), marco);
  }));
  [46, 35, 9, 58, 70, 82].forEach(y => bloqueH(y, H - 2.2));
  rotulo(22, H - 2.2, 11, 3, (c, cw, ch) => {                                         // banner EAC
    c.fillStyle = '#f4f4f2'; c.fillRect(0, 0, cw, ch);
    c.fillStyle = '#2a2d36'; c.fillRect(cw * 0.62, 0, cw * 0.38, ch);
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.font = '800 ' + ch * 0.2 + 'px ' + FUENTE; c.fillStyle = '#2a2d36'; c.fillText('WELCOME', cw * 0.31, ch * 0.2);
    c.font = '900 ' + ch * 0.46 + 'px ' + FUENTE; c.fillStyle = '#c0392b'; c.fillText('EAC', cw * 0.31, ch * 0.54);
    c.font = '800 ' + ch * 0.17 + 'px ' + FUENTE; c.fillStyle = '#2a2d36'; c.fillText('BIENVENIDOS', cw * 0.31, ch * 0.85);
  }, XF + 1.28);

  // Arbusto cónico junto a la entrada y arbustos bajos
  (function arbustoCono() {
    const t = new THREE.Group(); t.position.set(XF + 3.5, 6.5, 0); g.add(t);
    box(t, 0.7, 0.7, 1.2, 0, 0, 0.6, C(96, 70, 50));
    [[0.8, 3.6, 5], [3.6, 3, 4.5], [6.4, 2, 4]].forEach((c, i) => cono(t, c[0], c[1], c[2], i % 2 ? C(160, 186, 76) : C(146, 174, 64)));
    balanceo.push({ g: t, fase: 1.3 });
  })();
  [16, 24, 32, 40, 48, 56, 64, 72, 80, 88].forEach((y, i) => {
    const arb = new THREE.Mesh(new THREE.IcosahedronGeometry(1.3 + (i % 2) * 0.4, 0),
      mat([C(72, 128, 60), C(96, 150, 70), C(120, 90, 90)][i % 3]));
    arb.scale.z = 0.8; arb.position.set(XF + 3.6, y, 1.2); arb.castShadow = true; g.add(arb);
  });

  // ---------- Extremo sur (pared lateral) ----------
  [12, 0, -12].forEach(x => box(g, 8, 0.4, 3.8, x, L / 2 + EXT + 0.15, 7.3, ventana, marco));
  box(g, D, 0.4, 0.9, 0, L / 2 + EXT + 0.15, 1.2, azul, { noShadow: true });

   // ---------- ALA DERECHA (corta): como la foto 2 ----------
  box(g, 1.8, 1.8, ZF, XF + 0.9, -37.6, ZF / 2, blanco, borde);                  // pilar entre ventanas
  [[-33.5, 6.4], [-42, 7]].forEach(([y, w]) => {                                 // ventanas corridas bajo la fachada
    box(g, 0.4, w, 2.2, XF + 0.15, y, ZF - 1.4, ventana, marco);
    box(g, 0.2, 0.3, 2.2, XF + 0.4, y, ZF - 1.4, C(205, 208, 214), marco);
    box(g, 0.2, w, 0.3, XF + 0.4, y, ZF - 1.4, C(205, 208, 214), marco);
  });
  box(g, 1.4, 4.8, ZF, XF + 0.5, -48, ZF / 2, blanco, borde);                    // pilar del extremo

  // Ménsula diagonal del extremo (cuña: sale de la fachada y baja hacia el muro)
  (function mensula() {
    const pts = [[XF - 0.2, ZF - 6.4], [XF - 0.2, ZF], [XF + 4, ZF], [XF + 4, ZF - 1]];
    const y0 = -50.4, y1 = -45.6, n = pts.length, pos = [], idx = [];
    pts.forEach(p => pos.push(p[0], y0, p[1]));
    pts.forEach(p => pos.push(p[0], y1, p[1]));
    for (let i = 0; i < n; i++) { const j = (i + 1) % n; idx.push(i, j, n + j, i, n + j, n + i); }
    for (let i = 1; i < n - 1; i++) idx.push(0, i, i + 1, n, n + i, n + i + 1);
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setIndex(idx); geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(crema2));
    m.castShadow = true; m.receiveShadow = true;
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo),
          new THREE.LineBasicMaterial({ color: 0x6a6a64, transparent: true, opacity: .3 })));
    g.add(m);
  })();

  box(g, D, 0.4, 0.9, 0, -L / 2 - 0.15, 1.2, azul, { noShadow: true });          // zócalo azul del extremo
  bloqueH(-34, H - 2.2);

  // Letra D, más pequeña: panel sobre la fachada con puntitos en las esquinas
  (function letraD() {
    const S = 3.8, y = -43.5, zc = H - 2.4;
    box(g, 1.2, S, S, XF + 1.8, y, zc, C(236, 238, 242), { edge: 0x9aa0aa, edgeOpacity: .7 });
    rotulo(y, zc, S - 0.4, S - 0.4, (c, cw, ch) => {
      c.fillStyle = '#f2f4f7'; c.fillRect(0, 0, cw, ch);
      c.fillStyle = '#8f9bb5';
      for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
        if (i + j < 3) continue;
        c.beginPath(); c.arc(40 + (3 - i) * 36, ch - 40 - j * 36, 8, 0, 7); c.fill();
        c.beginPath(); c.arc(cw - 40 - (3 - i) * 36, 40 + j * 36, 8, 0, 7); c.fill();
      }
      c.fillStyle = '#1a3fa8'; c.font = '900 290px ' + FUENTE;
      c.textAlign = 'center'; c.textBaseline = 'middle'; c.fillText('D', cw * 0.5, ch * 0.54);
    }, XF + 2.45, 512);
  })();

  // Jardinera blanca con plantas y hiedra al frente del muro
  box(g, 2.6, 13, 3, XF + 2.4, -39.5, 1.5, blanco, borde);
  for (let y = -45.5; y <= -33.5; y += 2.4) {
    const k = Math.abs(Math.round(y));
    const arb = new THREE.Mesh(new THREE.IcosahedronGeometry(1.2 + (k % 3) * 0.3, 0),
      mat([C(52, 104, 56), C(70, 124, 62), C(40, 90, 52)][k % 3]));
    arb.scale.z = 0.85; arb.position.set(XF + 2.4, y, 3.9); arb.castShadow = true; g.add(arb);
    const hie = new THREE.Mesh(new THREE.IcosahedronGeometry(0.8, 0), mat(C(44, 96, 54)));
    hie.position.set(XF + 3.8, y + 0.6, 2.3); g.add(hie);
  }
  // Tótem azul "Edificio D"
  box(g, 1.2, 3.6, 9.5, XF + 4.5, -31.5, 4.75, azul, { edge: 0x10264f, edgeOpacity: .6 });
  box(g, 0.2, 2.6, 3, XF + 5.15, -31.5, 6.4, C(236, 238, 242), { noShadow: true });

  
// =====================================================================
// CAMINO CON BARANDALES + PINO + FAROL
// Camino más largo y elementos colocados del lado contrario.
// =====================================================================

const DIST = 58;
const ANCHO_C = 8.8;
const CAM_Y = L / 2 + DIST + ANCHO_C / 2;

// Inicio y final del camino
const X0C = -227 - CX;

// Aumentar longitud del camino
const LARGO_C = (-227) - (-333);          // del camino de adoquín a la puerta del auditorio
const X1C = X0C - LARGO_C;
const CC = (X0C + X1C) / 2;

const ZC = 1.0;

// Base del camino
box(g, LARGO_C, ANCHO_C, ZC, CC, CAM_Y, ZC / 2,
    C(158, 158, 154), { noShadow: true });

// Juntas del camino
(function juntasCamino() {
    const s = [];

    for (let x = X0C - 7; x > X1C; x -= 7) {
        s.push(
            x, CAM_Y - ANCHO_C / 2, ZC + 0.02,
            x, CAM_Y + ANCHO_C / 2, ZC + 0.02
        );
    }

    lines(g, s, 0x8c8c86, 0.9);
})();

// Orilla amarilla
box(g, LARGO_C, 0.5, 0.14,
    CC, CAM_Y + ANCHO_C / 2 + 0.25,
    ZC + 0.02, amarillo, { noShadow: true });

const HUECO = [
    X_CAM_TRAS - 3 - CX,
    X_CAM_TRAS + 3 - CX
];

function barandalC(y, tramos) {
    tramos.forEach(([xa, xb]) => {

        // Postes verticales
        for (let x = xa; x >= xb - 0.01; x -= 5.9) {
            box(g, 0.35, 0.35, 3.5,
                x, y, ZC + 1.75, rejaC);
        }

        // Tres barras horizontales
        [1.2, 2.3, 3.4].forEach(z => {
            box(g, xa - xb, 0.3, 0.3,
                (xa + xb) / 2, y, ZC + z, rejaC);
        });
    });
}
// Barandal norte continuo
barandalC(
    CAM_Y - ANCHO_C / 2 + 0.2,
    [[X0C, X1C]]
);
// Barandal sur continuo
barandalC(
    CAM_Y + ANCHO_C / 2 - 0.2,
    [[X0C, X1C]]
);
//pino grande al lado del camino, frente a la entrada
(function pinoGrande() {

    const t = new THREE.Group();

    // Se mueve al lado contrario del camino
    t.position.set(
        4,
        CAM_Y + ANCHO_C / 2 + 9,
        0
    );

    g.add(t);

    // Tronco
    box(t, 1.3, 1.3, 5,
        0, 0, 2.5, C(96, 70, 50));

    // Copa del pino
    [
        [2, 6.2, 7],
        [7, 5.2, 6.6],
        [12, 4.2, 6.2],
        [16.5, 3.2, 5.6],
        [20.5, 2.2, 5],
        [24, 1.2, 4]
    ].forEach((c, i) => {
        cono(
            t,
            c[0], c[1], c[2],
            i % 2
                ? C(112, 140, 52)
                : C(150, 170, 52)
        );
    });

    balanceo.push({ g: t, fase: 0.8 });

})();

farol(
    -25,
    CAM_Y + ANCHO_C / 2 + 11,
    14,
    270
);

farol(
    -50,
    CAM_Y + ANCHO_C / 2 + 11,
    14,
    270
);



  // =====================================================================
  //  PANTALLA DE ANUNCIOS Y LÁMPARAS
  // =====================================================================
    function farol(x, y, h, giro) {
    const f = new THREE.Group();
    f.position.set(x, y, 0); f.rotation.z = rad(giro); g.add(f);
    const blancoF = C(236, 238, 240);
    box(f, 0.6, 0.6, h, 0, 0, h / 2, blancoF);                                   // poste
    box(f, 1.2, 1.2, 0.4, 0, 0, 0.2, C(190, 192, 196));                          // base
    box(f, 4.4, 0.4, 0.4, 2.2, 0, h - 0.2, blancoF);                             // brazo (nace en el poste)
    box(f, 0.4, 0.4, 0.8, 4.4, 0, h - 0.6, blancoF);                             // soporte de la cabeza
    box(f, 2.8, 1.1, 0.45, 4.4, 0, h - 1.1, C(220, 222, 224), { edge: 0x888c94, edgeOpacity: .6 });  // cabeza
    const bomb = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.9, 0.15), bombillaMat);
    bomb.position.set(4.4, 0, h - 1.4); f.add(bomb);
    const sp = new THREE.Sprite(brilloMat);
    sp.position.set(4.4, 0, h - 1.7); sp.scale.set(12, 12, 1); f.add(sp);
  }
  farol(XF + 13, 27, 13, 0);
  
  (function pantalla() {
    const p = new THREE.Group(); p.position.set(XF + 13, 74, 0); g.add(p);   // y local 74 = junto al punto naranja
    box(p, 1.2, 1.2, 8, 0, 0, 4, C(236, 238, 240));
    box(p, 1.3, 1.3, 2.6, 0, 0, 1.8, azul);
    box(p, 1.4, 11.5, 6.4, 0, 0, 11.2, C(214, 218, 224), { edge: 0x7a808a, edgeOpacity: .8 });
    box(p, 0.3, 10.6, 5.5, 0.8, 0, 11.2, C(30, 34, 30), { noShadow: true });
    [-3.6, 3.6].forEach(y => box(p, 1.1, 1.8, 1.4, 0.7, y, 7.4, C(150, 154, 160)));
  })();

  

  // =====================================================================
  //  LADO DERECHO: DESCANSO antes de cruzar la calle
  // =====================================================================
  const ESC_DESC = 0.9;
  const texCelosia = (function () {
    const cv = document.createElement('canvas'); cv.width = cv.height = 128;
    const c = cv.getContext('2d');
    c.strokeStyle = '#ffffff'; c.lineWidth = 8;
    for (let i = -128; i <= 256; i += 42) {
      c.beginPath(); c.moveTo(i, 0); c.lineTo(i + 128, 128); c.stroke();
      c.beginPath(); c.moveTo(i, 128); c.lineTo(i + 128, 0); c.stroke();
    }
    c.lineWidth = 16; c.strokeRect(0, 0, 128, 128); c.fillRect(0, 60, 128, 10);
    const t = new THREE.CanvasTexture(cv); t.anisotropy = 4; return t;
  })();
  const matCelosia = new THREE.MeshLambertMaterial({ map: texCelosia, transparent: true, alphaTest: 0.4, side: THREE.DoubleSide });
  const texRayas = (function () {
    const cv = document.createElement('canvas'); cv.width = 64; cv.height = 8;
    const c = cv.getContext('2d');
    c.fillStyle = '#f4f6f8'; c.fillRect(0, 0, 32, 8);
    c.fillStyle = '#1f4fb0'; c.fillRect(32, 0, 32, 8);
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.anisotropy = 4; return t;
  })();
  const matRayas = new THREE.MeshLambertMaterial({ map: texRayas, side: THREE.DoubleSide });

  function techoRayado(w, d, z0, z1) {
    const rl = Math.max(0, (w - d) / 2), k = 1 / 3, pos = [], uv = [];
    const V = (x, y, z, u) => [x, y, z, u];
    const tri = (a, b, c) => [a, b, c].forEach(p => { pos.push(p[0], p[1], p[2]); uv.push(p[3], 0.5); });
    let a, b, c, e;
    a = V(-w / 2, -d / 2, z0, -w / 2 * k); b = V(w / 2, -d / 2, z0, w / 2 * k);
    c = V(rl, 0, z1, rl * k);              e = V(-rl, 0, z1, -rl * k);
    tri(a, b, c); tri(a, c, e);
    a = V(w / 2, d / 2, z0, w / 2 * k);    b = V(-w / 2, d / 2, z0, -w / 2 * k);
    c = V(-rl, 0, z1, -rl * k);            e = V(rl, 0, z1, rl * k);
    tri(a, b, c); tri(a, c, e);
    tri(V(-w / 2, d / 2, z0, d / 2 * k), V(-w / 2, -d / 2, z0, -d / 2 * k), V(-rl, 0, z1, 0));
    tri(V(w / 2, -d / 2, z0, -d / 2 * k), V(w / 2, d / 2, z0, d / 2 * k), V(rl, 0, z1, 0));
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    geo.computeVertexNormals();
    return geo;
  }
  function descanso(cx, cy, giro) {
    const W = 24, Dd = 14, ALTO = 10;
    const gz = new THREE.Group();
    gz.position.set(cx, cy, 0); gz.rotation.z = rad(giro);
    gz.scale.set(ESC_DESC, ESC_DESC, ESC_DESC * 1.1);
    g.add(gz);
    box(gz, W + 5, Dd + 5, 0.5, 0, 0, 0.25, C(150, 152, 150), { noShadow: true });
    [-1, 0, 1].forEach(i => [-1, 1].forEach(j => {
      const x = i * (W / 2 - 1.6), y = j * (Dd / 2 - 1.6);
      box(gz, 3, 3, ALTO, x, y, ALTO / 2 + 0.5, matCelosia, { noShadow: true });
      box(gz, 3.3, 3.3, 0.5, x, y, 0.75, blanco, { noShadow: true });
      box(gz, 3.3, 3.3, 0.5, x, y, ALTO + 0.5, blanco, { noShadow: true });
    }));
    box(gz, W + 1, Dd + 1, 0.6, 0, 0, ALTO + 0.9, blanco);
    const t = new THREE.Mesh(techoRayado(W + 4, Dd + 4, ALTO + 1.2, ALTO + 5.5), matRayas);
    t.castShadow = true; gz.add(t);
    const tg = new THREE.CylinderGeometry(3, 3, 0.35, 20); tg.rotateX(Math.PI / 2);
    const mesa = new THREE.Mesh(tg, mat(blanco)); mesa.position.z = 3.4; mesa.castShadow = true; gz.add(mesa);
    box(gz, 0.6, 0.6, 2.9, 0, 0, 2, blanco);
    box(gz, 2.4, 2.4, 0.3, 0, 0, 0.7, blanco);
    function silla(x, y, rot) {
      const s = new THREE.Group(); s.position.set(x, y, 0); s.rotation.z = rad(rot); gz.add(s);
      box(s, 1.9, 1.9, 0.3, 0, 0, 2.3, blanco);
      box(s, 1.9, 0.3, 2.4, 0, -0.8, 3.6, blanco);
      [[-0.7, -0.7], [0.7, -0.7], [-0.7, 0.7], [0.7, 0.7]].forEach(p => box(s, 0.3, 0.3, 2.1, p[0], p[1], 1.25, blanco));
    }
    silla(-5.2, 0, 90); silla(5.2, 0, -90); silla(0, -4.6, 0); silla(0, 4.6, 180);
  }
  descanso(0, -63, 0);                                                    // (x local, y local, giro)
  box(g, 10, 5, 0.5, 0, -74.4, 0.25, concreto, { noShadow: true });       // andador hacia la banqueta del bulevar

  
  const ZPO = 2.2;
  box(g, 5.5, L + EXT, 1.5, XB - 2.75, EXT / 2, H - 0.45, crema2, borde);              // volado
  box(g, 6, L + EXT, 0.4, XB - 3, EXT / 2, 0.2, concreto, { noShadow: true });        // pasillo
  box(g, 0.4, L + EXT - 1, 1, XB - 0.15, EXT / 2, 1.3, azul, { noShadow: true });     // zócalo azul
  for (let y = -50; y <= 50.01 + EXT; y += 12.5) box(g, 1.8, 2.2, H - 0.9, XB - 4.9, y, (H - 0.9) / 2, gris, borde);
  // Ventanales grandes con marco blanco (sobre el porche)
  [-43.75, -31.25, -18.75, -6.25].forEach(y => {
    box(g, 0.4, 10.4, 7.6, XB - 0.15, y, 6.4, vidrioG, { noShadow: true });
    [y - 3.5, y, y + 3.5].forEach(yy => box(g, 0.3, 0.3, 7.6, XB - 0.4, yy, 6.4, blanco, marco));
    [4.4, 7.2].forEach(z => box(g, 0.3, 10.4, 0.3, XB - 0.4, y, z, blanco, marco));
  });
  // Ventanas altas en el resto del muro
  [6.25, 18.75, 31.25, 43.75, 56.25, 68.75, 81.25].forEach(y => [-2.4, 2.4].forEach(d => [9, 9 + (H - 14)].forEach(zz =>
    box(g, 0.4, 3.8, 1.5, XB - 0.15, y + d, zz, ventana, marco))));
  [-44, -18, 6, 30, 54, 78].forEach(y => box(g, 3.2, 3, 5, XB - 5.8, y, H - 2.6, azul, bAzul));   // bloques azules

  // Porche elevado
  box(g, 5.4, 48, ZPO, XB - 2.7, -26, ZPO / 2, concreto, { noShadow: true });
  // Rampa paralela al edificio
  addStrip(g, [[XB - 0.8, 42, 0.4], [XB - 0.8, -2, ZPO]], [[XB - 5, 42, 0.4], [XB - 5, -2, ZPO]], concreto, false);
  addStrip(g, [[XB - 5, 42, 0], [XB - 5, -2, 0]], [[XB - 5, 42, 0.4], [XB - 5, -2, ZPO]], concreto, false);
  // Barandal metálico: rampa + porche
  for (let y = 42; y >= -2; y -= 5.5) {
    const z = 0.4 + (42 - y) / 44 * 1.8;
    box(g, 0.35, 0.35, 2.6, XB - 5.2, y, z + 1.3, metal);
  }
  for (let y = -2; y >= -50.01; y -= 6) box(g, 0.35, 0.35, 2.6, XB - 5.2, y, ZPO + 1.3, metal);
  lines(g, [XB - 5.2, 42, 1.6, XB - 5.2, -2, 3.4, XB - 5.2, 42, 2.8, XB - 5.2, -2, 4.6,
            XB - 5.2, -2, 3.4, XB - 5.2, -50, 3.4, XB - 5.2, -2, 4.6, XB - 5.2, -50, 4.6], 0xb8c0c8, 1);

  // Escalera marina con jaula, en el extremo norte
  (function escaleraMarina() {
    const x0 = XB + 5.3, x1 = XB + 6.7, yE = -L / 2 - 0.7, zTop = H + 1.6;
    box(g, 0.25, 0.25, zTop - 0.4, x0, yE, (zTop + 0.4) / 2, C(244, 244, 244));
    box(g, 0.25, 0.25, zTop - 0.4, x1, yE, (zTop + 0.4) / 2, C(244, 244, 244));
    const s = [];
    for (let z = 1.2; z < zTop; z += 1.1) s.push(x0, yE, z, x1, yE, z);
    for (let z = 3.5; z < H; z += 3) s.push(x0 - 0.5, yE, z, x0 - 0.5, yE - 1.6, z,
                                          x0 - 0.5, yE - 1.6, z, x1 + 0.5, yE - 1.6, z,
                                          x1 + 0.5, yE - 1.6, z, x1 + 0.5, yE, z);
    s.push(x0 - 0.5, yE - 1.6, 3.5, x0 - 0.5, yE - 1.6, H, x1 + 0.5, yE - 1.6, 3.5, x1 + 0.5, yE - 1.6, H);
    lines(g, s, 0xf4f4f4, 1);
  })();

  etiqueta('Biblioteca', CX, CY, 36, '#2a58b8');
})();

// =====================================================================
//  GIMNASIO + AUDITORIO ALFA (un solo edificio)
//  GX / GY = centro · GIRO -90 = frente de cristal al norte · ESCALA = tamaño
//  Sistema local: x = hacia el frente (norte), y positivo = este.
//  Si cambias GY, actualiza PUERTA_X = GY - 395.3
// =====================================================================
(function gimnasioAuditorio() {
  const GX = -350, GY = 395.3, GIRO = -90, ESCALA = 1;

  const muro = C(206, 204, 196), muro2 = C(214, 212, 204), crema = C(224, 220, 208);
  const gris = C(158, 160, 168), grisB = C(140, 142, 150);
  const azul = C(24, 62, 160), amarillo = C(232, 180, 45), alu = C(244, 246, 244);
  const concreto = C(176, 175, 168);
  const oscuro = new THREE.MeshPhongMaterial({ color: C(28, 34, 40), shininess: 60, specular: 0x556677 });
  // Cristal transparente (se ilumina de noche)
  const vidrioT = new THREE.MeshPhongMaterial({
    color: 0x9fd2cf, transparent: true, opacity: 0.22, shininess: 130, specular: 0xffffff,
    emissive: 0xffe6a8, emissiveIntensity: 0, side: THREE.DoubleSide, depthWrite: false
  });
  // Lámparas del techo del gimnasio (encienden de noche)
  const matLuz = new THREE.MeshPhongMaterial({ color: 0xf4f6f8, emissive: 0xfff0b8, emissiveIntensity: 0 });
  const marco = { edge: 0x14161a, edgeOpacity: .6, noShadow: true };
  const borde = { edge: 0x6a6a64, edgeOpacity: .3 };
  const ns = { noShadow: true };

  const g = new THREE.Group();
  g.position.set(GX, GY, 0);
  g.rotation.z = rad(GIRO);
  g.scale.set(ESCALA, ESCALA, ESCALA);
  world.add(g);

  const W = 34, L = 110, XF = L / 2, XB = -L / 2, YE = W / 2;
  const HG = 15, HA = 13.5;          // altura del gimnasio y del auditorio
  const XS = 17;                     // donde termina el gimnasio y empieza el auditorio
  const PUERTA_X = -44.3;            // x local de la puerta del auditorio (= GY - 395.3)
  const XM = (XF + XS) / 2, LG = XF - XS;   // centro y largo del gimnasio

  // Lámpara solar de poste guinda
  function farolSolar(parent, x, y, h, giro, tilt) {
    const f = new THREE.Group();
    f.position.set(x, y, 0); f.rotation.z = rad(giro); parent.add(f);
    const p = new THREE.Group(); p.rotation.y = tilt || 0; f.add(p);
    box(p, 0.55, 0.55, h, 0, 0, h / 2, C(112, 38, 38));
    box(p, 3.4, 1.2, 0.3, 1.8, 0, h - 0.4, C(206, 208, 212), { edge: 0x888c94, edgeOpacity: .6 });
    const bomb = new THREE.Mesh(new THREE.BoxGeometry(3, 1, 0.12), bombillaMat);
    bomb.position.set(1.8, 0, h - 0.62); p.add(bomb);
    box(p, 0.2, 0.2, 1.6, -0.2, 0, h + 0.6, C(190, 192, 196));
    const pan = box(p, 3.2, 2, 0.15, -0.4, 0, h + 1.6, C(210, 220, 235), { edge: 0x445566, edgeOpacity: .8 });
    pan.rotation.y = -0.5;
    const sp = new THREE.Sprite(brilloMat);
    sp.position.set(1.8, 0, h - 1); sp.scale.set(12, 12, 1); p.add(sp);
  }

  // Prisma extruido a lo largo de x con perfil [y, z] (ménsulas)
  function prismaX(x0, x1, pts, color) {
    const pos = [], idx = [], n = pts.length;
    pts.forEach(p => pos.push(x0, p[0], p[1]));
    pts.forEach(p => pos.push(x1, p[0], p[1]));
    for (let i = 0; i < n; i++) { const j = (i + 1) % n; idx.push(i, j, n + j, i, n + j, n + i); }
    for (let i = 1; i < n - 1; i++) idx.push(0, i, i + 1, n, n + i, n + i + 1);
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setIndex(idx); geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(color));
    m.castShadow = true; m.receiveShadow = true;
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo),
          new THREE.LineBasicMaterial({ color: 0x6a6a64, transparent: true, opacity: .3 })));
    g.add(m);
  }

  // =====================================================================
  //  GIMNASIO: cascarón (piso, techo, muro del fondo, muros bajos y cristales)
  // =====================================================================
  box(g, LG, W, 0.4, XM, 0, 0.2, C(46, 54, 58), ns);                                 // piso de hule
  box(g, 0.6, W, HG, XS + 0.3, 0, HG / 2, muro, borde);                              // muro del fondo
  box(g, 0.2, W - 6, 3.2, XS + 0.7, 0, 3.4, C(150, 188, 198), ns);                   // espejo
  const xr0 = XS - 0.8, xr1 = XF + 3.4;
  box(g, xr1 - xr0, W + 1.6, 1.2, (xr0 + xr1) / 2, 0, HG + 0.6, muro2, borde);       // losa del techo
  box(g, 4.4, W + 1.6, 3.2, XF + 1.2, 0, HG - 1.6, muro2, borde);                    // fachada gruesa del frente
  [-1, 1].forEach(s => box(g, 36, 4.4, 1.2, 34, s * (YE + 2.2), HG - 0.6, muro2, borde));   // volados laterales (ambos lados)

  // Lámparas del techo
  [24, 33, 42, 50].forEach(x => box(g, 0.9, 24, 0.2, x, 0, HG - 0.1, matLuz, ns));
  const luces = [[30, 0], [46, 0]].map(([x, y]) => {
    const l = new THREE.PointLight(0xfff0cc, 0, 42, 1.4);
    l.position.set(x, y, HG - 2); g.add(l); return l;
  });

  // ---------- FRENTE: cristalera transparente, puerta al centro ----------
  const YG = 12.7, ZT = HG - 3.4, HC = ZT - 1.6, ZC = 1.6 + HC / 2;     // ZT = tope de todos los cristales                                                                    // medio ancho del cristal
  box(g, 0.8, YG * 2, 1.6, XF, 0, 0.8, muro, borde);                                  // muro bajo
  box(g, 0.9, YG * 2, 0.4, XF + 0.05, 0, 1.2, azul, ns);                              // franja azul
  box(g, 0.3, YG * 2, HC, XF, 0, ZC, vidrioT, ns);                                    // cristal
  [-YG, -8.4, -5.25, -2.1, 2.1, 5.25, 8.4, YG].forEach(y => box(g, 0.45, 0.4, HC, XF + 0.1, y, ZC, alu, ns));
  [1.6, ZT, 6.8].forEach(z => box(g, 0.45, YG * 2, 0.4, XF + 0.1, 0, z, alu, ns));
  [2.4, 4.6, 9.2].forEach(z => [-1, 1].forEach(s => box(g, 0.4, YG - 2.1, 0.3, XF + 0.1, s * (2.1 + (YG - 2.1) / 2), z, alu, ns)));
  [-1, 1].forEach(s => box(g, 0.6, 0.5, 8.6, XF + 0.25, s * 2.1, 5.9, alu, ns));      // marco de la puerta (alto)
  box(g, 0.6, 4.2, 0.5, XF + 0.25, 0, 10.2, alu, ns);
  box(g, 0.5, 3.8, 0.9, XF + 0.3, 0, 2.1, alu, ns);                                   // placa inferior de la puerta
  [-1, 1].forEach(s => box(g, 0.3, 0.3, 1.4, XF + 0.7, s * 1.3, 3.8, C(120, 124, 130), ns));   // jaladeras

  // ---------- ESQUINAS (círculo verde): pilar delgado + cabeza + ménsula, ambos lados ----------
  [-1, 1].forEach(s => {
    const yc = s * (YE - 2.1), zP = HG - 3.2;
    box(g, 3.4, 4.2, zP, XF - 1.9, yc, zP / 2, gris, borde);                          // pilar
    box(g, 3.8, 4.6, 1.7, XF - 1.9, yc, 0.85, grisB, borde);                          // base oscura
    box(g, 3.9, 4.7, 0.35, XF - 1.9, yc, 1.9, azul, ns);                              // franja azul
    box(g, 3.4, 6.0, 2.6, XF - 1.9, s * (YE - 0.4), HG - 1.7, gris, borde);           // cabeza gris
    prismaX(XF - 3.6, XF - 0.2, [[s * (YE - 0.2), zP - 4], [s * (YE - 0.2), zP], [s * (YE + 3.6), zP], [s * (YE + 3.6), zP - 0.8]], crema);
  });

  // ---------- PLATAFORMA CON BORDE AMARILLO ----------
  box(g, 7.5, 32, 0.5, XF + 3.75, 0, 0.25, C(140, 128, 118), ns);
  box(g, 0.5, 32, 0.15, XF + 7.5, 0, 0.58, amarillo, ns);
  [16, -16].forEach(y => box(g, 7.5, 0.5, 0.15, XF + 3.75, y, 0.58, amarillo, ns));
  box(g, 2.6, 18, 0.3, XF + 8.8, 0, 0.15, C(140, 128, 118), ns);
  box(g, 0.4, 18, 0.12, XF + 10.1, 0, 0.34, amarillo, ns);

  // ---------- COSTADOS IGUALES (este y oeste) ----------
  function ventanaLado(s, x, w) {
    const y = s * YE;
    box(g, w, 0.3, HC, x, y, ZC, vidrioT, ns);
    [1, 2].forEach(i => box(g, 0.4, 0.45, HC, x - w / 2 + w * i / 3, y, ZC, alu, ns));
    [2.4, 4.6, 6.8, 9.2].forEach(z => box(g, w, 0.45, 0.3, x, y, z, alu, ns));
    [1.6, ZT].forEach(z => box(g, w + 0.2, 0.5, 0.35, x, y, z, alu, ns));
  }
  [-1, 1].forEach(s => {
    box(g, LG, 0.8, 1.6, XM, s * YE, 0.8, muro, borde);                               // muro bajo
    box(g, LG, 0.8, HG - ZT, XM, s * YE, ZT + (HG - ZT) / 2, muro, borde);         // muro alto (empieza donde terminan los cristales)
    box(g, LG, 0.9, 0.4, XM, s * YE, 1.2, azul, ns);                                  // franja azul
    [28.6, 40.4].forEach(x => box(g, 2.2, 2, HG - 0.9, x, s * (YE + 0.6), (HG - 0.9) / 2, gris, borde));
    [[23.05, 8.8], [34.5, 9.6], [46.4, 9.0]].forEach(([x, w]) => ventanaLado(s, x, w));
  });

  // =====================================================================
  //  MÁQUINAS DE GIMNASIO (se ven a través del cristal)
  // =====================================================================
  const mNegro = C(34, 36, 42), mGris = C(120, 124, 132), mRojo = C(190, 50, 44);
  const mAzul = C(40, 90, 170), mMetal = C(190, 194, 200);
  function trotadora(x, y) {
    box(g, 6, 2.4, 0.5, x, y, 0.65, mNegro, ns);
    box(g, 4.6, 1.7, 0.12, x - 0.4, y, 0.97, C(18, 18, 22), ns);
    [-1, 1].forEach(s => {
      box(g, 4.2, 0.3, 0.4, x - 0.4, y + s * 1.1, 1.25, mGris, ns);
      box(g, 0.3, 0.3, 3.4, x + 2.2, y + s * 1.1, 2.4, mMetal, ns);
    });
    box(g, 0.9, 2.4, 0.9, x + 2.3, y, 4.1, mNegro, ns);
    box(g, 0.1, 1.8, 0.5, x + 2.78, y, 4.1, mAzul, ns);
  }
  function eliptica(x, y) {
    box(g, 5.4, 1.9, 0.5, x, y, 0.65, mNegro, ns);
    box(g, 1.6, 1.9, 2.2, x - 2.1, y, 1.9, mGris, ns);
    box(g, 0.5, 0.5, 4.4, x + 1.8, y, 2.8, mMetal, ns);
    [-1, 1].forEach(s => {
      box(g, 0.3, 0.3, 3.2, x + 1.4, y + s * 0.9, 3.6, mGris, ns);
      box(g, 3, 0.3, 0.3, x - 0.2, y + s * 0.8, 1.3, mMetal, ns);
    });
    box(g, 0.8, 1.8, 0.8, x + 1.9, y, 5.2, mNegro, ns);
  }
  function banca(x, y) {
    box(g, 5, 1.5, 0.5, x, y, 1.1, mNegro, ns);
    box(g, 0.5, 1.5, 1.0, x - 1.8, y, 0.7, mNegro, ns);
    [-1, 1].forEach(s => box(g, 0.4, 0.4, 3, x - 1.5, y + s * 2.2, 1.9, mMetal, ns));
    box(g, 0.25, 6.4, 0.25, x - 1.5, y, 3.4, mMetal, ns);
    [-1, 1].forEach(s => box(g, 1.8, 0.5, 1.8, x - 1.5, y + s * 2.9, 3.4, mNegro, ns));
  }
  function rackM(x, y, largo) {
    [1.2, 2.5].forEach(z => box(g, 1.6, largo, 0.3, x, y, z, mGris, ns));
    [-1, 1].forEach(s => box(g, 0.3, 0.3, 2.8, x + 0.6, y + s * largo / 2, 1.8, mMetal, ns));
    for (let k = 0; k < 7; k++) {
      const yy = y - largo / 2 + 1 + k * (largo - 2) / 6;
      box(g, 0.9, 0.5, 0.5, x, yy, 1.55, mNegro, ns);
      box(g, 0.9, 0.5, 0.5, x, yy, 2.85, mRojo, ns);
    }
  }
  [-11, -6.2, 6.2, 11].forEach(y => trotadora(47, y));       // junto al cristal (el centro queda libre)
  [-11, -6, 6, 11].forEach(y => eliptica(36, y));
  [-10, 10].forEach(y => banca(26, y));
  rackM(19.4, -9, 12); rackM(19.4, 9, 12);
  (function poleas() {
    [-3, 3].forEach(y => box(g, 0.8, 0.8, 7.4, 22, y, 4.1, mGris, ns));
    box(g, 0.8, 6.8, 0.6, 22, 0, 7.8, mGris, ns);
    box(g, 1.4, 1.4, 4.4, 22, 0, 2.6, mNegro, ns);
  })();
  box(g, 4, 5, 0.15, 31, 0, 0.48, mAzul, ns);                 // tapetes
  box(g, 4, 5, 0.15, 31, -6, 0.48, mRojo, ns);
  box(g, 3, 1.8, 1.6, 30, 7, 1.2, mRojo, ns);                 // cajón pliométrico

  // =====================================================================
  //  AUDITORIO (se conserva)
  // =====================================================================
  box(g, XS - XB, W, HA, (XS + XB) / 2, 0, HA / 2, muro, borde);
  box(g, XS - XB + 1.6, W + 1.6, 1.0, (XS + XB) / 2, 0, HA + 0.5, muro2, borde);
  box(g, 12, 14, 3.6, -25, -2, HA + 1 + 1.8, C(196, 180, 184), borde);
  box(g, 12.2, 14.2, 0.5, -25, -2, HA + 1.25, azul, ns);
  lines(g, [-21, -9, HA + 4.6, -21, -9, HA + 9, -21, -9, HA + 9, -21, 5, HA + 9], 0xb8c0c8, 1);

  box(g, 57, 4.4, 1.0, -11.5, YE + 2.2, HA - 0.5, muro2, borde);
  box(g, 15, 1.4, 3.4, -47.5, YE + 0.7, HA - 1.7, muro2, borde);
  [17.5].concat([8, -1, -10, -19, -28, -37.5]).forEach(x => box(g, 2.2, 2, HA - 0.9, x, YE + 0.6, (HA - 0.9) / 2, gris, borde));
  [12.75, 3.5, -5.5, -14.5, -23.5, -32.75].forEach(x => {
    box(g, 6.4, 0.4, 3.2, x, YE + 0.15, 5.7, oscuro, marco);
    box(g, 0.25, 0.3, 3.2, x, YE + 0.4, 5.7, alu, marco);
    box(g, 6.4, 0.4, 3.2, x, -YE - 0.15, 5.7, oscuro, marco);
  });
  box(g, L - 3 - LG, 0.4, 0.7, (XS + XB) / 2, YE + 0.15, 1.6, azul, ns);
  box(g, 87, 1.4, 0.9, 6.5, YE + 0.7, 0.45, concreto, ns);
  box(g, L - 3 - LG, 0.4, 0.7, (XS + XB) / 2, -YE - 0.15, 1.6, azul, ns);
  box(g, 0.4, W, 0.7, XB - 0.15, 0, 1.6, azul, ns);
  box(g, 0.4, W - 4, 5, XB - 0.15, 0, 3, muro2, ns);

  // Entrada del auditorio: pilar con ménsula, tablero eléctrico, puerta
  box(g, 3.2, 2.4, HA - 1, PUERTA_X - 7.7, YE + 0.8, (HA - 1) / 2, gris, borde);
  prismaX(PUERTA_X - 9.3, PUERTA_X - 6.1, [[YE + 0.1, HA - 3.4 - 4.4], [YE + 0.1, HA - 0.4], [YE + 5, HA - 0.4], [YE + 5, HA - 3.4 - 0.8]], gris);
  box(g, 1.6, 0.4, 2.2, PUERTA_X - 4.6, YE + 0.15, 4, gris, marco);
  box(g, 4.8, 0.5, 9.6, PUERTA_X, YE + 0.15, 5.1, oscuro, marco);
  box(g, 0.3, 0.3, 9.6, PUERTA_X, YE + 0.45, 5.1, C(60, 64, 70), marco);
  box(g, 3, 0.3, 0.5, PUERTA_X, YE + 0.45, 10.1, alu, marco);
 
  //almacen con ventana y escalera, al lado del auditorio
  const ALM_DX = 55;                 // + = hacia el frente · - = hacia atrás
  const ALM_DY = 15;                 // + = hacia el este (lado del camino) · - = hacia el oeste
  const ALM_P = 8;                   // profundidad del almacén (14 = completo, menos = más recortado)

  const almGrupo = new THREE.Group();
  almGrupo.position.set(ALM_DX, ALM_DY, 0);
  g.add(almGrupo);

  const almCara = YE;                // cara de la ventana y la escalera (y = 17)
  const almY = almCara - ALM_P / 2;  // el recorte se hace del lado opuesto a la ventana
  box(almGrupo, 14, ALM_P, 8.5, -62, almY, 4.25, muro, borde);
  box(almGrupo, 14.2, ALM_P + 0.2, 0.7, -62, almY, 7.9, azul, ns);
  box(almGrupo, 14.8, ALM_P + 0.8, 0.5, -62, almY, 8.75, muro2, borde);
  box(almGrupo, 4, 0.4, 2.2, -62, almCara + 0.15, 5, oscuro, marco);                // ventana

  // Escalera apoyada en la cara de la ventana
  const almEsc = [];
  [-65.5, -64.3].forEach(x => almEsc.push(x, almCara + 3.4, 0.3, x, almCara + 0.4, 9.6));
  for (let k = 1; k < 9; k++) {
    const t = k / 9, y = almCara + 3.4 - 3 * t, z = 0.3 + 9.3 * t;
    almEsc.push(-65.5, y, z, -64.3, y, z);
  }
  lines(almGrupo, almEsc, 0xc8ced4, 1);

  /*farolSolar(g, -53, 25, 14, 0, 0.07);        // junto a la puerta, con el brazo hacia el camino*/
  farolSolar(g, 66, -14, 14, 180, -0.06);     // frente al gimnasio

  // ---------- Iluminación nocturna del gimnasio ----------
  const _aplicarTiempo = aplicarTiempo;
  aplicarTiempo = function (t) {
    _aplicarTiempo(t);
    matLuz.emissiveIntensity = t * 1.4;
    vidrioT.emissiveIntensity = t * 0.3;
    luces.forEach(l => { l.intensity = t * 0.9; });
  };

  etiqueta('Gimnasio / Auditorio', GX, GY, 32, '#2a58b8');
})();


// =====================================================================
//  EDIFICIO C (frente al este, como la biblioteca)
//  SEPARACION = distancia al auditorio/gimnasio · Y_REF = su extremo sur
//  CX / CY = centro · GIRO · ESCALA · L, D, H = largo, fondo y altura
// =====================================================================
(function edificioC() {
  const SEPARACION = 20;                       // distancia a la biblioteca y al auditorio/gimnasio
  const Y_REF = 450;                           // extremo sur del auditorio/gimnasio (GY + 55)
  const L = 120, D = 60, H = 24;               // D = fondo (antes 80) · H = diseño base del cuerpo
  const ALTO_B = 34;                           // altura final: la del Edificio B (todo el cuerpo se estira en z, ventanas incluidas)
  const CX = -260 - D / 2, CY = Y_REF + SEPARACION + L / 2, GIRO = 0, ESCALA = 1;

  const blanco = C(240, 240, 236), crema2 = C(228, 228, 222), cremaB = C(226, 214, 184);
  const grisP = C(146, 154, 172), grisM = C(142, 144, 150);
  const azul = C(24, 62, 160), concreto = C(176, 175, 168), ladrillo = C(150, 112, 104);
  const fr = C(38, 42, 50);
  // Vidrio con luz propia (de noche se enciende) y vidrio apagado
  const vidrioOn = new THREE.MeshPhongMaterial({ color: C(22, 30, 42), shininess: 90, specular: 0x7788aa, emissive: 0xffd88a, emissiveIntensity: 0 });
  const vidrioOff = new THREE.MeshPhongMaterial({ color: C(20, 27, 38), shininess: 90, specular: 0x7788aa });
  const borde = { edge: 0x6a6a64, edgeOpacity: .3 };
  const ns = { noShadow: true };
  const FUENTE = 'Poppins, system-ui, sans-serif';

  const g = new THREE.Group();
  g.position.set(CX, CY, 0);
  g.rotation.z = rad(GIRO);
  g.scale.set(ESCALA, ESCALA, ESCALA);
  world.add(g);
  const gb = new THREE.Group();                // el cuerpo del edificio (se estira en z)
  gb.scale.set(1, 1, ALTO_B / H);
  g.add(gb);

  // Sistema local: x = hacia el frente (este), y positivo = izquierda (sur)
  const HG = 11, SL = 1.8, ZU = HG + SL;       // planta baja, losa entre pisos, inicio de la planta alta
  const PASO = 9.4, N = 12;                    // separación entre pilastras y número de tramos
  const YP = [], YB = [];
  for (let k = 0; k <= N; k++) YP.push(-N * PASO / 2 + k * PASO);                 // pilastras
  for (let k = 0; k < N; k++) YB.push(-N * PASO / 2 + PASO / 2 + k * PASO);       // centros de cada tramo
  const FIN = 3.2;                             // grosor del muro de cada extremo (a ras en los dos pisos)

  // ---------- Cuerpo ----------
  box(gb, D - 6, L - FIN * 2, HG, 0, 0, HG / 2, blanco, borde);                      // planta baja (remetida en frente y atrás)
  [-1, 1].forEach(s => box(gb, D, FIN, HG, 0, s * (L / 2 - FIN / 2), HG / 2, blanco, borde));   // extremos a ras con la planta alta
  box(gb, D, L, H - HG, 0, 0, HG + (H - HG) / 2, blanco, borde);                     // planta alta
  box(gb, D + 4.8, L - FIN * 2, SL, 0, 0, HG + SL / 2, crema2, borde);               // losa entre pisos (no llega a los extremos)
  box(gb, D + 1.2, L + 1.2, 0.8, 0, 0, H + 0.4, crema2, borde);                      // azotea
  [-1, 1].forEach(s => box(gb, 1.4, L + 0.6, 3.6, s * (D / 2 + 0.7), 0, H - 1.8, crema2, borde));   // pretiles

  // Ventana con marcos y parteluz (cara frontal/trasera)
  function ventana(x, y, z, w, h, mt, s) {
    box(gb, 0.4, w, h, x, y, z, mt, ns);
    box(gb, 0.3, 0.3, h, x + s * 0.3, y, z, fr, ns);
    box(gb, 0.3, w, 0.3, x + s * 0.3, y, z, fr, ns);
    [-1, 1].forEach(a => box(gb, 0.35, w + 0.3, 0.35, x + s * 0.3, y, z + a * h / 2, fr, ns));
    [-1, 1].forEach(a => box(gb, 0.35, 0.35, h, x + s * 0.3, y + a * w / 2, z, fr, ns));
  }
  // Ventana con marcos (paredes de los extremos)
  function ventanaY(sy, y, x, z, w, h, mt) {
    box(gb, w, 0.4, h, x, y, z, mt, ns);
    box(gb, 0.3, 0.3, h, x, y + sy * 0.3, z, fr, ns);
    box(gb, w, 0.3, 0.3, x, y + sy * 0.3, z, fr, ns);
    [-1, 1].forEach(a => box(gb, w + 0.3, 0.35, 0.35, x, y + sy * 0.3, z + a * h / 2, fr, ns));
    [-1, 1].forEach(a => box(gb, 0.35, 0.35, h, x + a * w / 2, y + sy * 0.3, z, fr, ns));
  }

  // =====================================================================
  //  FRENTE (s = 1, foto 1) Y PARTE TRASERA (s = -1, foto 4)
  // =====================================================================
  function fachada(s) {
    const xF = s * D / 2, xW = s * (D / 2 - 3);
    // Planta alta: pilastras grises, ventanas con repisa inclinada
    YP.forEach(y => box(gb, 2.0, 2.4, 7.6, s * (D / 2 + 1.0), y, ZU + 3.8, grisP, borde));
    YB.forEach((y, k) => {
      ventana(xF + s * 0.15, y, ZU + 3.6, 7.0, 5.6, ((k * 5 + (s > 0 ? 1 : 3)) % 4) ? vidrioOn : vidrioOff, s);
      const sil = box(gb, 2.4, 7.0, 0.5, s * (D / 2 + 1.1), y, ZU + 0.5, blanco, borde);
      sil.rotation.y = 0.55 * s;
    });
    // Planta baja: pilastras, zócalo azul, ventanas, puertas
    YP.forEach(y => box(gb, 2.2, 2.4, HG, s * (D / 2 - 1.9), y, HG / 2, grisP, borde));
    box(gb, 0.5, L - FIN * 2, 0.6, xW + s * 0.1, 0, 0.5, azul, ns);
    YB.forEach((y, k) => {
      const on = ((k * 3 + (s > 0 ? 2 : 1)) % 4) ? vidrioOn : vidrioOff;
      if (s > 0 && (k === 6 || k === 7)) {                            // puertas con reja
        ventana(xW + 0.2, y, 5.0, 7.0, 9.2, vidrioOff, 1);
        const b = [];
        for (let i = -3; i <= 3; i += 1) b.push(xW + 0.9, y + i, 0.4, xW + 0.9, y + i, 9.6);
        lines(gb, b, 0x14161a, 1);
      } else if (s > 0 && k < 6) ventana(xW + 0.2, y, 7.2, 7.0, 5.0, on, 1);
      else ventana(xW + s * 0.2, y, 6.6, 7.0, 6.2, on, s);
    });
    // Aires acondicionados
    (s > 0 ? [9, 10] : [1, 3, 5, 7, 9, 11]).forEach(k => {
      box(gb, 1.6, 2.2, 1.5, xW + s * 1.0, YB[k] + 1.5, 1.2, C(238, 240, 242), { edge: 0x888c94, edgeOpacity: .5, noShadow: true });
      box(gb, 0.15, 1.5, 1.0, xW + s * 1.85, YB[k] + 1.5, 1.2, C(60, 64, 70), ns);
    });
    box(gb, 5.4, L - FIN * 2, 0.35, s * (D / 2 - 0.3), 0, 0.17, concreto, ns);        // banqueta bajo la losa
    // Bloques azules (H) sobre el pretil
    (s > 0 ? [46, 22, -36] : [44, 4, -44]).forEach(y =>
      [-1.1, 1.1].forEach(d => box(gb, 1.6, 1.5, 4.2, s * (D / 2 + 2.2), y + d, H - 1.8, azul, { edge: 0x10264f, edgeOpacity: .5 })));
  }
  fachada(1);
  fachada(-1);

  // ---------- Panel con la letra C (arriba a la derecha, foto 1) ----------
  (function panelC() {
    const S = 4.5, y = -(L / 2 - 7), zc = H - 2.0;
    box(gb, 1.0, S, S, D / 2 + 1.9, y, zc, C(236, 238, 242), { edge: 0x9aa0aa, edgeOpacity: .7 });
    const cw = 512, ch = 512, cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);
    c.fillStyle = '#f2f4f7'; c.fillRect(0, 0, cw, ch);
    c.fillStyle = '#8f9bb5';
    for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
      if (i + j < 3) continue;
      c.beginPath(); c.arc(cw * 0.66 + i * 36, 40 + j * 36, 8, 0, 7); c.fill();
      c.beginPath(); c.arc(40 + (3 - i) * 36, ch - 40 - j * 36, 8, 0, 7); c.fill();
    }
    c.fillStyle = '#1a3fa8'; c.font = '900 380px ' + FUENTE;
    c.textAlign = 'center'; c.textBaseline = 'middle'; c.fillText('C', cw * 0.5, ch * 0.54);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(S - 0.7, S - 0.7);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex }));
    m.position.set(D / 2 + 2.45, y, zc);
    gb.add(m);
  })();

  // =====================================================================
  //  LADO IZQUIERDO (foto 3, sur) Y LADO DERECHO (foto 2, norte)
  //  Los dos pisos quedan a ras, en un solo plano (como la foto 2)
  // =====================================================================
  [1, -1].forEach(s => {                                                  // juntas horizontales y zócalo
    const yy = s * (L / 2 + 0.05), q = [];
    [4, 8, 12, 16, 20].forEach(z => q.push(-D / 2, yy, z, D / 2, yy, z));
    lines(gb, q, 0xa9a99e, 0.9);
    box(gb, D, 0.4, 0.6, 0, s * (L / 2 + 0.15), 0.5, azul, ns);
  });

  (function ladoSur() {                                                   // foto 3
    const yS = L / 2;
    ventanaY(1, yS + 0.15, 0, 5.0, 9.6, 9.2, vidrioOff);                  // puerta con reja
    const b = [];
    for (let x = -4.2; x <= 4.21; x += 0.9) b.push(x, yS + 0.5, 0.4, x, yS + 0.5, 9.6);
    lines(gb, b, 0x14161a, 1);
    box(gb, 13, 1.2, SL, 0, yS + 0.6, HG + SL / 2, grisM, borde);          // banda gris
    ventanaY(1, yS + 0.15, 0, ZU + 3.6, 9.6, 5.6, vidrioOn);              // ventana alta
    box(gb, 13, 1.8, 4.4, 0, yS + 0.9, H - 2.2, grisM, borde);             // bloque gris superior
  })();

  (function ladoNorte() {                                                 // foto 2
    const yN = -L / 2;
    box(gb, 13, 3.2, 20.4, 0, yN - 1.6, 13.2, grisM, borde);                // módulo de granito
    box(gb, 13, 3.2, 3.0, 0, yN - 1.6, 1.5, cremaB, borde);                 // base crema
    ventanaY(-1, yN - 3.35, 0, 13.7, 9.2, 11.4, vidrioOn);                 // gran ventanal
    [-3.0, 3.0].forEach(x => box(gb, 0.3, 0.3, 11.4, x, yN - 3.65, 13.7, fr, ns));
    [10.9, 13.7, 16.5].forEach(z => box(gb, 9.2, 0.3, 0.3, 0, yN - 3.65, z, fr, ns));
    box(gb, 14.2, 3.8, 4.2, 0, yN - 1.9, H - 1.9, grisM, borde);            // bloque gris superior
  })();

  // ---------- Antena en la azotea ----------
  (function antena() {
    const x = -6, y = -42, h = 28, zb = H + 0.8, s = [];
    box(gb, 0.5, 0.5, h, x, y, zb + h / 2, C(200, 202, 206));
    box(gb, 1.6, 1.6, 0.6, x, y, zb + 0.3, C(150, 154, 160));
    for (let z = zb + 1; z < zb + h; z += 1.6) s.push(x - 0.45, y, z, x + 0.45, y, z + 0.8, x + 0.45, y, z, x - 0.45, y, z + 0.8);
    lines(gb, s, 0xd8dce0, 1);
    lines(gb, [x, y, zb + h, x + 11, y + 11, zb, x, y, zb + h, x - 11, y + 11, zb,
              x, y, zb + h, x + 11, y - 11, zb, x, y, zb + h, x - 11, y - 11, zb], 0x8a8f98, 0.7);
  })();

  // =====================================================================
  //  EXTERIOR: plaza de adoquín, tótem, setos, árbol, farolas
  // =====================================================================
  box(g, 12, L + 6, 0.3, D / 2 + 8.4, 0, 0.15, ladrillo, ns);                        // plaza de adoquín
  (function juntasPlaza() {
    const q = [], x0 = D / 2 + 2.4, x1 = D / 2 + 14.4;
    for (let x = x0; x <= x1 + 0.01; x += 2) q.push(x, -L / 2 - 3, 0.33, x, L / 2 + 3, 0.33);
    for (let y = -L / 2 - 3; y <= L / 2 + 3.01; y += 2) q.push(x0, y, 0.33, x1, y, 0.33);
    lines(g, q, 0x6e4e48, 0.6);
  })();
  box(g, 1.2, 3.2, 8.4, D / 2 + 4.6, -3.5, 4.2, azul, { edge: 0x10264f, edgeOpacity: .6 });    // tótem
  box(g, 0.2, 2.4, 3, D / 2 + 5.25, -3.5, 6.0, C(236, 238, 242), ns);
  for (let y = -52; y <= -4; y += 4.4) {                                              // setos
    const h = new THREE.Mesh(new THREE.IcosahedronGeometry(1.7, 0), mat([C(52, 104, 56), C(70, 124, 62)][Math.round(Math.abs(y)) % 2]));
    h.scale.z = 0.75; h.position.set(D / 2 + 16, y, 1.2); h.castShadow = true; g.add(h);
  }
  [22, 32, 42, 52].forEach(y => {          // (se quitó el arbustito de y = 12, que quedaba sobre el camino)
    const h = new THREE.Mesh(new THREE.IcosahedronGeometry(1.5, 0), mat(C(70, 124, 62)));
    h.scale.z = 0.75; h.position.set(D / 2 + 16, y, 1.1); h.castShadow = true; g.add(h);
  });
  (function arbol() {                                                                 // árbol de copa redonda
    const t = new THREE.Group(); t.position.set(D / 2 + 12, L / 2 + 10, 0); g.add(t);
    box(t, 0.9, 0.9, 6, 0, 0, 3, C(96, 70, 50));
    [[0, 0, 9.5, 5.5], [1.6, 1, 12.5, 3.8]].forEach(([x, y, z, r]) => {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(r, 1), mat(C(60, 118, 58)));
      m.position.set(x, y, z); m.scale.z = 0.9; m.castShadow = true; t.add(m);
    });
    balanceo.push({ g: t, fase: 1.1 });
  })();
  [[-(D / 2 + 8), 46, 2.2], [-(D / 2 + 9), 52, 1.7], [-(D / 2 + 8), -8, 2.0]].forEach(([x, y, r]) => {
    const m = new THREE.Mesh(new THREE.IcosahedronGeometry(r, 1), mat(C(70, 124, 62)));
    m.position.set(x, y, r * 0.7); m.scale.z = 0.8; m.castShadow = true; g.add(m);
  });

  function farolC(x, y, h, giro, col) {
    const f = new THREE.Group(); f.position.set(x, y, 0); f.rotation.z = rad(giro); g.add(f);
    box(f, 0.6, 0.6, h, 0, 0, h / 2, col);
    box(f, 1.2, 1.2, 0.4, 0, 0, 0.2, C(190, 192, 196));
    box(f, 4.4, 0.4, 0.4, 2.2, 0, h, col);                                            // brazo (nace en el poste)
    box(f, 0.3, 0.3, 1.6, 1.6, 0, h - 0.8, col);                                      // refuerzo
    box(f, 2.8, 1.1, 0.45, 4.4, 0, h - 0.3, C(220, 222, 224), { edge: 0x888c94, edgeOpacity: .6 });   // cabeza
    const bomb = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.9, 0.15), bombillaMat);
    bomb.position.set(4.4, 0, h - 0.62); f.add(bomb);
    const sp = new THREE.Sprite(brilloMat);
    sp.position.set(4.4, 0, h - 0.9); sp.scale.set(12, 12, 1); f.add(sp);
  }
  farolC(D / 2 + 13, -9, 16, 0, C(236, 238, 240));            // frente (foto 1)
  farolC(-(D / 2 + 14), 50, 14, 180, C(60, 44, 44));          // atrás (foto 4)

  // ---------- Luz propia de noche ----------
  const luces = [[D / 2 + 8, 34], [D / 2 + 8, -24], [-(D / 2 + 8), 0]].map(([x, y]) => {
    const l = new THREE.PointLight(0xffe2a8, 0, 64, 1.4);
    l.position.set(x, y, 10); g.add(l); return l;
  });
  const _aplicarTiempoC = aplicarTiempo;
  aplicarTiempo = function (t) {
    _aplicarTiempoC(t);
    vidrioOn.emissiveIntensity = t * 1.0;
    luces.forEach(l => { l.intensity = t * 0.8; });
  };

  etiqueta('Edificio C', CX, CY, 52, '#2a7a58');
    // =====================================================================
  //  CAMINO DE CONCRETO frente a las dos puertas (une la plaza con ambas)
  // =====================================================================
  (function caminoPuertas() {
    const yC = (YB[6] + YB[7]) / 2;                  // centro entre las dos puertas
    const ANCHO = 22;                                // ancho del camino (cubre las dos puertas)
    const x0 = D / 2 - 3.2, x1 = -226.5 - CX;         // de la pared de la planta baja hasta el pasillo de adoquín (x global -226)
    const ZP = 0.42;                                 // altura del camino (sobre el adoquín y la banqueta)
    const tonos = [C(190, 190, 184), C(178, 178, 172), C(184, 183, 176)];
    const claro = C(206, 204, 196);

    // Base con color de junta y losas encima (2 columnas)
    box(g, x1 - x0, ANCHO, ZP, (x0 + x1) / 2, yC, ZP / 2, C(120, 120, 114), ns);
    const n = Math.round((x1 - x0) / 5.8), p = (x1 - x0) / n;
    for (let i = 0; i < n; i++)
      [-1, 1].forEach((sj, j) =>
        box(g, p - 0.3, ANCHO / 2 - 0.3, 0.1, x0 + p * (i + 0.5), yC + sj * ANCHO / 4, ZP + 0.05, tonos[(i + j) % 3], ns));

    // Bordillos a los dos lados del camino
    [-1, 1].forEach(sj => box(g, x1 - x0, 0.6, 0.6, (x0 + x1) / 2, yC + sj * (ANCHO / 2 + 0.3), 0.3, claro, borde));
    // Remate del lado de la plaza
    box(g, 0.6, ANCHO + 1.2, 0.6, x1 + 0.3, yC, 0.3, claro, borde);
    // Umbral frente a cada puerta
    [YB[6], YB[7]].forEach(y => box(g, 1.4, 7.4, 0.62, x0 + 0.7, y, 0.31, claro, borde));
  })();

})();

// =====================================================================
//  CAMINO DEL GIMNASIO: de la plataforma de la puerta hasta la banqueta del norte
//  CAM_X = centro · ANCHO · Y_N = orilla de la banqueta · Y_S = orilla de la plataforma del gimnasio
// =====================================================================
(function caminoGimnasio() {
  const CAM_X = -349, ANCHO = 16, Y_N = 250.1, Y_S = 330.4, ZP = 0.62, ZB = 1.0;
  const tonos = [C(190, 190, 184), C(178, 178, 172), C(184, 183, 176)];
  const cJ = C(120, 120, 114), claro = C(206, 204, 196);
  const RAMPA = 6;                                         // últimos metros: sube hasta la banqueta
  const yR = Y_N + RAMPA, L = Y_S - yR, n = Math.max(1, Math.round(L / 10)), p = L / n;
  box(world, ANCHO, L, ZP, CAM_X, (yR + Y_S) / 2, ZP / 2, cJ, { noShadow: true });
  for (let i = 0; i < n; i++)
    box(world, ANCHO - 0.4, p - 0.3, 0.06, CAM_X, yR + p * (i + 0.5), ZP + 0.03, tonos[i % 3], { noShadow: true });
  // rampa de unión con la banqueta
  const X0 = CAM_X - ANCHO / 2, X1 = CAM_X + ANCHO / 2;
  addStrip(world, [[X0, yR, ZP], [X0, Y_N, ZB]], [[X1, yR, ZP], [X1, Y_N, ZB]], tonos[1], false);
  [X0, X1].forEach(x => addStrip(world, [[x, yR, 0], [x, Y_N, 0]], [[x, yR, ZP], [x, Y_N, ZB]], tonos[1], false));
  // filos amarillos a los lados
  [-1, 1].forEach(sg => box(world, 0.5, L, 0.14, CAM_X + sg * (ANCHO / 2 + 0.25), (yR + Y_S) / 2, ZP + 0.04, cAmarillo, { noShadow: true }));
})();

// =====================================================================
//  MURO DE PALITOS 
// =====================================================================
class MuroPalitos {
  constructor(o) {
    Object.assign(this, { puntos: [[-544, 1091], [-544, -89]],
                          altura: 14, muroAlto: 2.4, grosorMuro: 1.4, separacion: 2.4, ancho: 0.7,
                          postesCada: 24, cipreses: false, lado: 1, separacionCipreses: 11, tamanoCipres: 0.4,
                          portones: [{ punto: [-544, 212], ancho: 16, largo: 23, rampa: 3, anchoFin: 26, afuera: 5 }] }, o || {});

    this.concreto = C(170, 172, 174);
    this.piso     = C(172, 171, 164);
    this.azul     = C(40, 84, 170);
    this.blanco   = new THREE.MeshLambertMaterial({ color: C(244, 245, 240), emissive: C(30, 30, 28), side: THREE.DoubleSide });
    this.metal    = C(214, 216, 214);
    this.tubo     = new THREE.MeshLambertMaterial({ color: C(238, 240, 238), emissive: C(26, 26, 24), side: THREE.DoubleSide });

    this.g = new THREE.Group();
    world.add(this.g);

    this.segmentos();
    this.base();
    this.palitos();
    if (this.cipreses) this.arbustos();
    this.gates.forEach(gt => { this.caminoZaguan(gt); this.zaguan(gt); });
  }

  // número "al azar" pero siempre igual
  al(v) { const s = Math.sin(v * 91.7 + 13.3) * 43758.5; return s - Math.floor(s); }

  // ---------- tramos de barda (se corta donde hay zaguán) ----------
  segmentos() {
    const p = this.puntos, orig = [];
    for (let i = 0; i < p.length - 1; i++) {
      const a = p[i], b = p[i + 1], dx = b[0] - a[0], dy = b[1] - a[1], L = Math.hypot(dx, dy);
      if (L < 0.01) continue;
      orig.push({ a: a, dx: dx / L, dy: dy / L, nx: -dy / L, ny: dx / L, L: L, ang: Math.atan2(dy, dx) });
    }
    this.segs = [];
    this.gates = [];
    orig.forEach(s => {
      const huecos = [];
      this.portones.forEach(po => {
        const rx = po.punto[0] - s.a[0], ry = po.punto[1] - s.a[1];
        const t = rx * s.dx + ry * s.dy, d = Math.abs(rx * s.nx + ry * s.ny);
        if (d > 1.5 || t < 0 || t > s.L) return;
        const h = po.ancho / 2 + 1.3;                       // medio ancho de la abertura + pilar
        huecos.push([Math.max(0, t - h), Math.min(s.L, t + h)]);
        this.gates.push(Object.assign({ largo: 23, rampa: 3, anchoFin: 26, afuera: 5 }, po,
          { cx: s.a[0] + s.dx * t, cy: s.a[1] + s.dy * t, s: s, h: h }));
      });
      huecos.sort((u, v) => u[0] - v[0]);
      const pieza = (t0, t1) => {
        if (t1 - t0 > 0.5) this.segs.push(Object.assign({}, s, {
          a: [s.a[0] + s.dx * t0, s.a[1] + s.dy * t0], L: t1 - t0, n: Math.floor((t1 - t0) / this.separacion) }));
      };
      let t0 = 0;
      huecos.forEach(h => { pieza(t0, h[0]); t0 = h[1]; });
      pieza(t0, s.L);
    });
  }

  // ---------- base de concreto, franja azul, pilares y travesaños ----------
  base() {
    const g = this.g, MA = this.muroAlto, T = this.grosorMuro, H = this.altura;
    this.segs.forEach(s => {
      const mx = s.a[0] + s.dx * s.L / 2, my = s.a[1] + s.dy * s.L / 2;
      box(g, s.L, T, MA, mx, my, MA / 2, this.concreto, { rot: s.ang });                    // muro bajo

      [-1, 1].forEach(k => {                                                                 // franja azul en las dos caras
        const off = k * (T / 2 + 0.05);
        box(g, s.L, 0.12, 0.7, mx + s.nx * off, my + s.ny * off, 0.9, this.azul, { rot: s.ang, noShadow: true });
      });

      box(g, s.L, 0.35, 0.4, mx, my, MA + 1.4, this.metal, { rot: s.ang, noShadow: true });   // travesaño de abajo

      // alambres de arriba (dos líneas finas)
      const z = MA + H - 1.6, q = [];
      [0, 0.5].forEach(d => q.push(s.a[0] + s.nx * d, s.a[1] + s.ny * d, z - d * 0.3,
                                    s.a[0] + s.dx * s.L + s.nx * d, s.a[1] + s.dy * s.L + s.ny * d, z - d * 0.3));
      lines(g, q, 0xe8eaea, 0.9);

      // pilares de concreto a lo largo
      const n = Math.max(1, Math.round(s.L / this.postesCada));
      for (let i = 0; i <= n; i++) {
        const t = s.L * i / n;
        box(g, 2, 2, MA + 3, s.a[0] + s.dx * t, s.a[1] + s.dy * t, (MA + 3) / 2, this.concreto, { rot: s.ang });
      }
    });
  }

  // ---------- los palitos blancos (una sola pieza instanciada: son cientos) ----------
  palitos() {
    const MA = this.muroAlto, H = this.altura, w = this.ancho;
    let total = 0;
    this.segs.forEach(s => total += s.n);
    if (!total) return;

    const im = new THREE.InstancedMesh(new THREE.BoxGeometry(w, w, 1), this.blanco, total);
    im.frustumCulled = false;
    im.receiveShadow = true;
    const d = new THREE.Object3D();

    let k = 0, grupo = 0, enGrupo = 0, hg = H;
    this.segs.forEach(s => {
      for (let i = 0; i < s.n; i++, k++) {
        if (enGrupo <= 0) {                                      // cada grupo de 2 a 5 palitos tiene su propia altura
          grupo++;
          enGrupo = 2 + Math.floor(this.al(grupo) * 4);
          hg = H + [-1.4, 0, 1.6][Math.floor(this.al(grupo + 7) * 3)];
        }
        enGrupo--;
        const t = (i + 0.5) * this.separacion;
        d.position.set(s.a[0] + s.dx * t, s.a[1] + s.dy * t, MA + hg / 2);
        d.rotation.set(0, 0, s.ang);
        d.scale.set(1, 1, hg);
        d.updateMatrix();
        im.setMatrixAt(k, d.matrix);
      }
    });
    this.g.add(im);
  }

  // ---------- cipreses chicos pegados a la base (sin tapar el camino del zaguán) ----------
  arbustos() {
    const T = this.grosorMuro;
    const libre = (x, y) => this.gates.every(gt => Math.hypot(x - gt.cx, y - gt.cy) > gt.ancho / 2 + 6);
    let k = 0;
    this.segs.forEach(s => {
      for (let t = 5; t < s.L - 3; t += this.separacionCipreses * (0.6 + this.al(k + 3) * 0.8), k++) {
        const off = this.lado * (T / 2 + 3.2 + this.al(k + 11) * 2.2);
        const x = s.a[0] + s.dx * t + s.nx * off, y = s.a[1] + s.dy * t + s.ny * off;
        if (libre(x, y)) cipres(x, y, 0, this.tamanoCipres * (0.85 + this.al(k + 5) * 0.4));
        if (this.al(k + 21) > 0.6) {                              // a veces dos juntos, como en las fotos
          const x2 = s.a[0] + s.dx * (t + 2.4) + s.nx * (off + this.lado * 0.8);
          const y2 = s.a[1] + s.dy * (t + 2.4) + s.ny * (off + this.lado * 0.8);
          if (libre(x2, y2)) cipres(x2, y2, 0, this.tamanoCipres * 0.8);
        }
      }
    });
  }

  // ---------- camino de concreto: de la reja a la glorieta (se abre en trapecio y baja en rampa) ----------
  caminoZaguan(gt) {
    const g = this.g, e = [gt.s.nx * this.lado, gt.s.ny * this.lado], al = [gt.s.dx, gt.s.dy];
    const zT = 0.78, zR = 0.3, fin = gt.largo + gt.rampa;
    const us = [-gt.afuera, 0, gt.largo / 2, gt.largo, fin];
    const punto = (u, k) => {                                    // k = -1 lado izquierdo, 1 lado derecho
      const f = Math.max(0, u) / fin, hw = (gt.ancho + (gt.anchoFin - gt.ancho) * f) / 2;
      const z = u <= gt.largo ? zT : zT - (zT - zR) * (u - gt.largo) / gt.rampa;
      return [gt.cx + e[0] * u + al[0] * hw * k, gt.cy + e[1] * u + al[1] * hw * k, z];
    };
    const L = us.map(u => punto(u, -1)), R = us.map(u => punto(u, 1));
    addStrip(g, L, R, this.piso, false);                                                         // losa
    [L, R].forEach(E => addStrip(g, E, E.map(p => [p[0], p[1], 0]), C(150, 150, 144), false));    // costados

    // guarnición amarilla a los lados
    const dentro = (p, k) => [p[0] - al[0] * 0.8 * k, p[1] - al[1] * 0.8 * k, p[2] + 0.14];
    [[L, -1], [R, 1]].forEach(([E, k]) => {
      addStrip(g, E.map(p => [p[0], p[1], p[2] + 0.14]), E.map(p => dentro(p, k)), cAmarillo, false);
      addStrip(g, E, E.map(p => [p[0], p[1], p[2] + 0.14]), cAmarillo, false);
    });

    // juntas de las losas
    const j = [];
    for (let u = -gt.afuera + 4; u < gt.largo; u += 6) {
      const a = punto(u, -1), b = punto(u, 1);
      j.push(a[0], a[1], zT + 0.03, b[0], b[1], zT + 0.03);
    }
    lines(g, j, 0x8c8c86, 0.7);
  }

  // ---------- zaguán: pilares altos y reja de tubitos en dos hojas ----------
  zaguan(gt) {
    const MA = this.muroAlto, H = this.altura, W = gt.ancho, zb = 0.78;
    const gp = new THREE.Group();
    gp.position.set(gt.cx, gt.cy, zb);
    gp.rotation.z = gt.s.ang;                                    // x local = a lo largo de la barda
    this.g.add(gp);

    // pilares de concreto con remate y franja azul
    const alto = MA + H + 1.5;
    [-1, 1].forEach(k => {
      const px = k * gt.h;
      box(gp, 2.6, 2.6, alto, px, 0, alto / 2 - zb / 2, this.concreto);
      box(gp, 3.2, 3.2, 0.5, px, 0, alto - zb / 2 + 0.25, C(190, 192, 194));
      box(gp, 2.7, 2.7, 0.7, px, 0, 1.1, this.azul, { noShadow: true });
    });

    // reja: rieles azules y tubitos blancos
    const GH = H - 0.6, rieles = [1.2, GH * 0.55, GH];
    const azul = this.azul;
    [[-1], [1]].forEach(([k]) => {
      const cx = k * (W / 4 + 0.1), ancho = W / 2 - 0.2;
      rieles.forEach(z => box(gp, ancho, 0.5, 0.5, cx, 0, z, azul, { edge: 0x10264f, edgeOpacity: .4 }));
      box(gp, 0.5, 0.5, GH, k * (W / 2 - 0.35), 0, GH / 2 + 0.2, azul);                 // marco de la hoja
      box(gp, 0.5, 0.5, GH, k * 0.45, 0, GH / 2 + 0.2, azul);
    });
    const geo = new THREE.CylinderGeometry(0.24, 0.24, 1, 8);
    geo.rotateX(Math.PI / 2);                                    // tubitos parados
    const sep = 1.4, n = Math.floor((W - 1.4) / sep);
    for (let i = 0; i <= n; i++) {
      const x = -W / 2 + 0.7 + i * (W - 1.4) / n;
      if (Math.abs(x) < 0.8) continue;                           // el centro lo cierran los marcos de las hojas
      const m = new THREE.Mesh(geo, this.tubo);
      m.position.set(x, 0, GH / 2 + 0.2 + 0.4);
      m.scale.set(1, 1, GH + 0.8);
      m.castShadow = true;
      gp.add(m);
    }
    // candado y manijas al centro
    box(gp, 0.5, 0.7, 1.4, 0, 0.5, GH * 0.5 + 0.6, C(60, 64, 70), { noShadow: true });
    [-1, 1].forEach(k => box(gp, 0.3, 0.4, 2.2, k * 1.3, 0.55, GH * 0.5 + 0.6, this.metal, { noShadow: true }));
  }
}
// La entrada principal, el paso peatonal y la glorieta se recorrieron juntos hacia el este (hasta que el paso toca la plaza de la entrada).
// Cambia estos dos números para volver a recorrer todo el conjunto.
const ENTRADA_DESP = [37.2, -21.5];
const ENTRADA_X = -544 + ENTRADA_DESP[0], ENTRADA_Y = 1062 + ENTRADA_DESP[1];       // origen de la entrada principal (del muro y del estacionamiento)
// La torre, la caseta y la plaza de la entrada se recorrieron esta cantidad hacia el sur (a la derecha vista desde afuera), para que
// el muro de palitos ya no atraviese la jardinera ni la torre. Cámbiala para recorrerlas más o menos.
const ENTRADA_SUR = 10;
// El muro de palitos cierra el estacionamiento por el sur y termina en la esquina noroeste de la torre (ya no llega hasta el letrero).
const Y_MURO_S = ENTRADA_Y + ENTRADA_SUR - 24.6;
// El muro baja por x = -544, dobla hacia el este y termina en la cara oeste de la torre (antes llegaba recto hasta y = 1091)
const muroPalitos1 = new MuroPalitos({ puntos: [[ENTRADA_X - 5, Y_MURO_S], [-544, Y_MURO_S], [-544, -89]] });

// =====================================================================
//  ENTRADA PRINCIPAL + ESTACIONAMIENTO DE AUTOS + CARRETERAS + PEATÓN
//  (recreado del croquis: ilustraciones 1, 2, 3 y 4)
//   · Estacionamiento de autos (negro) entre la carretera oeste y el muro de palitos, con cajones en diagonal y pinos.
//   · Carretera que sale del estacionamiento de motos (amarillo) y se une a la carretera oeste.
//   · Carretera oeste prolongada hasta la entrada (ver circuitoVial).
//   · Peatón (azul): andador + paso peatonal amarillo/blanco hasta la entrada.
//   · Glorieta pequeña con vegetación junto al peatón (punto verde).
//   · Entrada principal (naranja): torre del TESJo, techo blanco con palitos y caseta; el muro de palitos llega hasta ella.
//   · Señales blancas pintadas en el piso.
//  Todo está en coordenadas del mapa (x → este, y → sur). Cambia las constantes de abajo para mover cosas.
// =====================================================================
(function entradaYEstacionamiento() {
  const MURO_X = -544;                       // eje del muro de palitos
  const DX = ENTRADA_DESP[0], DY = ENTRADA_DESP[1];   // cuánto se recorrió la entrada (junto con el peatón y la glorieta)
  const GX = ENTRADA_X, GY = ENTRADA_Y + ENTRADA_SUR;      // origen de la entrada principal
  const Z_ASF = 0.24;                        // altura del asfalto del estacionamiento / explanada
  const cAsfOsc = C(84, 86, 94);             // mismo tono oscuro que el estacionamiento de motos
  const BLANCO = 0xf4f4f0, AMARILLO_P = 0xf2c500;
  const gc = glorietaPlaza;
  const dc = [-215 + (158 - 492) / 2.12, 809 + (195 - 125) / 2.12];   // centro del estacionamiento de motos (igual que en plazaAndadores)
  const R_MOTOS = 50;

  const cxSur = y => { let b = rutaSur[0]; for (const p of rutaSur) if (Math.abs(p[1] - y) < Math.abs(b[1] - y)) b = p; return b[0]; };
  const suaveP = (pts, n) => new THREE.CatmullRomCurve3(pts.map(p => new THREE.Vector3(p[0], p[1], 0)), false, 'centripetal')
    .getSpacedPoints(n).map(v => [v.x, v.y]);
  function relleno(pts, z, color) {
    const m = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(pts.map(p => new THREE.Vector2(p[0], p[1])))), mat(color));
    m.position.z = z; m.receiveShadow = true; world.add(m); return m;
  }
  // pintura en el piso: muchas cintas/polígonos en una sola malla por color
  function pintura(color) {
    const pos = [], idx = [];
    return {
      cinta(x0, y0, x1, y1, w, z) {
        const dx = x1 - x0, dy = y1 - y0, l = Math.hypot(dx, dy) || 1, nx = -dy / l * w / 2, ny = dx / l * w / 2, b = pos.length / 3;
        pos.push(x0 + nx, y0 + ny, z, x0 - nx, y0 - ny, z, x1 + nx, y1 + ny, z, x1 - nx, y1 - ny, z);
        idx.push(b, b + 1, b + 2, b + 1, b + 3, b + 2);
      },
      fin() {
        if (!idx.length) return;
        const g = new THREE.BufferGeometry();
        g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
        g.setIndex(idx); g.computeVertexNormals();
        const m = new THREE.Mesh(g, mat(color)); m.receiveShadow = true; world.add(m);
      }
    };
  }

  // ------------------------------------------------------------------
  // 1) ESTACIONAMIENTO DE AUTOS (forma de la ilustración 4: franja larga junto al muro que se ensancha hacia la entrada)
  // ------------------------------------------------------------------
  const LOT = [[-541, 772], [-482, 772], [-482, 930], [-470, 955], [-448, 978], [-447, 1034], [-456, 1066 + ENTRADA_SUR],
               [-503, 1070 + ENTRADA_SUR], [-503, Y_MURO_S], [-541, Y_MURO_S]];
  relleno(LOT, Z_ASF, cAsfOsc);

  // guarnición amarilla del lado de la carretera (norte-sur)
  box(world, 0.7, 158, 0.4, -482.35, 851, Z_ASF + 0.2, cAmarillo, { noShadow: true });

  // cajones en diagonal pegados al muro (señales blancas)
  const pB = pintura(BLANCO), pA = pintura(AMARILLO_P);
  for (let y = 782; y < 1006; y += 5.8) pB.cinta(-540.6, y, -525.8, y + 8.5, 0.5, Z_ASF + 0.04);
  pB.cinta(-525.8, 790.5, -525.8, 1014.5, 0.35, Z_ASF + 0.04);          // línea de fondo de los cajones

  // pinos a lo largo del estacionamiento (puntos verdes del croquis)
  for (let k = 0; k < 13; k++) arbol(-478.5, 782 + k * 12.3, 3.3 + (k % 3) * 0.15, [0, 2, 3][k % 3] + 4 * k);

  // ------------------------------------------------------------------
  // 2) CAMINOS (imagen de referencia): camino 1 (gris claro, la calle sur que se abre en embudo) y camino 2 (gris oscuro,
  //    sale del estacionamiento de motos), más la explanada de asfalto oscuro frente a la plaza y la entrada.
  //    Todo en coordenadas del mapa; cambia las constantes de abajo para mover cosas.
  // ------------------------------------------------------------------
  const X2_IZQ = -418, X2_DER = -386;            // bordes del camino 2 (gris oscuro)
  const X2_MED = (X2_IZQ + X2_DER) / 2;
  const Y_EMB = 872;                              // donde empieza a abrirse el camino 1
  const cL = cxSur(893) - 10, cR = cxSur(Y_EMB) + 10;   // bordes izquierdo y derecho reales de la calle sur
  const Z_C = Z_ASF + 0.03;                       // los caminos van un poco arriba de la explanada
  const cAsfOscuro = cAsfOsc;

  // explanada de asfalto oscuro (zona rayada en rojo): une el estacionamiento, el camino 2 y el frente de la plaza
  const X_BARDA_E = -245, Y_BARDA_S = 1060.4;       // la barda de concreto cierra la explanada por el este y por el sur
  relleno([[-474, 950], [-448, 943], [-430, 958], [-386, 975], [-343, 1000], [-304, 994], [-245, 996], [X_BARDA_E + 0.5, Y_BARDA_S],
           [-432, Y_BARDA_S], [-456, 1066], [-462, 1060], [-462, 962]], Z_ASF, cAsfOscuro);

  // camino 2: gris oscuro igual que el estacionamiento, del estacionamiento de motos hacia la plaza / entrada
  relleno([[X2_IZQ, 866], [X2_DER, 866], [X2_DER, 1000], [X2_IZQ, 1000]], Z_C, cAsfOscuro);
  // rampa del asfalto del círculo (z 0.5) al camino 2 (misma tonalidad oscura)
  (function () {
    const arco = (r, z) => { const o = []; for (let a = 104; a <= 157; a += 1.5) { const t = a * Math.PI / 180; o.push([dc[0] + r * Math.cos(t), dc[1] + r * Math.sin(t), z]); } return o; };
    addStrip(world, arco(R_MOTOS - 0.5, 0.5), arco(R_MOTOS + 9, Z_C), cAsfOscuro, false);
  })();

  // camino 1: gris claro, igual que la calle sur. Los bordes siguen el trazo rojo: el izquierdo baja recto y se curva hacia
  // la entrada; el derecho se abre hacia el camino 2 y se unen.
  const curvaIzq = remuestrear(suaveP([[cL, Y_EMB], [cL, 893], [cL + 0.3, 912], [cL + 9, 938], [cL + 21, 957], [X2_IZQ, 970]], 60), 1);
  const curvaDer = remuestrear(suaveP([[cR, Y_EMB], [cR + 0.6, 882], [cR + 8, 895], [X2_IZQ, 906]], 40), 1);
  relleno([[cL, Y_EMB], [cR, Y_EMB]].concat(curvaDer, [[X2_IZQ, 970]], curvaIzq.slice().reverse()), Z_C, cConcreto);

  // bordillos amarillos pintados en los bordes (isla de pasto entre los dos caminos incluida)
  [curvaIzq, curvaDer, [[X2_IZQ, 866], [X2_IZQ, 906]], [[X2_DER, 888], [X2_DER, 962]]].forEach(c => cinta(remuestrear(c, 1), 0.9, Z_C + 0.08, cAmarillo));

  // raya blanca discontinua al centro: sigue la calle sur, se curva y se junta con el centro del camino 2
  rayas(remuestrear(suaveP([[cxSur(Y_EMB - 14), Y_EMB - 14], [cxSur(Y_EMB) + 0.3, Y_EMB], [cxSur(Y_EMB) + 3, 900], [-425, 935], [X2_MED, 962], [X2_MED, 990]], 70), 1),
        0, 0.5, Z_C + 0.1, 5, 3, 0xffffff);

  // ------------------------------------------------------------------
  // 3) PEATÓN (azul del croquis): andador de concreto + paso peatonal amarillo/blanco hasta la entrada
  // ------------------------------------------------------------------
  // (se quitó el andador de concreto gris y su rampa)
  // El paso peatonal se recorrió "hacia atrás" (al sur, hacia la entrada): sigue mirando a la plaza de la entrada por el lado
  // noreste y termina en la abertura de la entrada principal. Es más corto que antes (≈110 en vez de ≈118).
  const PEATON_ORIG = [[-427, 1003], [-446, 1014], [-476, 1031.4], [-504, 1047.6], [-522, 1058]].map(p => [p[0] + DX, p[1] + DY]);
  const cebraOrig = remuestrear(suaveP(PEATON_ORIG, 80), 1);      // recorrido anterior (la glorieta pequeña sigue colocada con este)
  // Solo se movió el extremo del lado de la plaza (marcado en rojo): ahora entra más a la plaza de ladrillo. El extremo de la entrada no cambia.
  const PEATON_INI = [PEATON_ORIG[0][0] + 15, PEATON_ORIG[0][1] + 19];
  const PEATON_FIN = [PEATON_ORIG[4][0], PEATON_ORIG[4][1] + ENTRADA_SUR];     // sigue la abertura de la entrada
  const PEATON = [0, 0.25, 0.5, 0.75, 1].map(t => [PEATON_INI[0] + (PEATON_FIN[0] - PEATON_INI[0]) * t, PEATON_INI[1] + (PEATON_FIN[1] - PEATON_INI[1]) * t]);
  const cebra = remuestrear(suaveP(PEATON, 80), 1);
  addStrip(world, offsetPts(cebra, -4.5, 0.25), offsetPts(cebra, 4.5, 0.25), cAsfOsc, false);   // base de asfalto (el paso ahora cruza un pedazo de pasto)
  for (let s = 0, k = 0; s + 2 < cebra.length; s += 2, k++) {
    const a = cebra[s], b = cebra[s + 2];
    (k % 2 ? pB : pA).cinta(a[0], a[1], b[0], b[1], 9, 0.37);
  }

  // ------------------------------------------------------------------
  // 4) GLORIETA PEQUEÑA CON VEGETACIÓN (punto verde del croquis) — junto al peatón
  // ------------------------------------------------------------------
  (function () {
    // al "otro lado": del lado noroeste del paso peatonal (antes estaba del lado sureste), junto a él y frente a la entrada
    const kc = Math.floor(cebraOrig.length * 0.66), cc = cebraOrig[kc], nn = normalEn(cebraOrig, kc);
    const RC = [cc[0] + nn[0] * 16, cc[1] + nn[1] * 16], R = 7, zI = 0.62;
    addStrip(world, circ(RC[0], RC[1], R, zI, 40), circ(RC[0], RC[1], R + 0.9, zI, 40), cAmarillo, true);           // guarnición amarilla
    addStrip(world, circ(RC[0], RC[1], R + 0.9, zI, 40), circ(RC[0], RC[1], R + 0.9, Z_ASF, 40), cAmarillo, true);
    // piedra de río (textura de piedritas grises)
    const cv = document.createElement('canvas'); cv.width = cv.height = 256;
    const g2 = cv.getContext('2d'); g2.fillStyle = '#6f7378'; g2.fillRect(0, 0, 256, 256);
    let sem = 11; const rnd = () => { sem = (sem * 16807) % 2147483647; return sem / 2147483647; };
    for (let i = 0; i < 900; i++) {
      const t = 80 + Math.floor(rnd() * 90); g2.fillStyle = 'rgb(' + t + ',' + (t + 2) + ',' + (t + 6) + ')';
      g2.beginPath(); g2.ellipse(rnd() * 256, rnd() * 256, 3 + rnd() * 5, 2 + rnd() * 3.5, rnd() * 3, 0, 7); g2.fill();
    }
    const tex = new THREE.CanvasTexture(cv); tex.wrapS = tex.wrapT = THREE.RepeatWrapping; tex.repeat.set(0.16, 0.16);
    const piedra = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(circ(RC[0], RC[1], R, 0, 40).map(p => new THREE.Vector2(p[0], p[1])))),
                                  new THREE.MeshLambertMaterial({ map: tex, side: THREE.DoubleSide }));
    piedra.position.z = zI - 0.04; piedra.receiveShadow = true; world.add(piedra);
    // arbustos grandes: amarillo-verdosos (variegados) y verdes, como en la foto
    const cols = [C(148, 160, 60), C(84, 132, 62), C(160, 166, 66), C(70, 120, 58), C(132, 152, 60)];
    function mata(x, y, r, k, alto) {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(r, 1), mat(cols[k % cols.length]));
      m.scale.z = alto; m.position.set(x, y, zI + r * alto * 0.8); m.castShadow = true; m.receiveShadow = true; world.add(m);
    }
    [[-3.4, -1.2, 3.3, 1.15], [0.4, -1.6, 3.0, 1.0], [3.5, -0.6, 2.9, 1.1], [-1.4, 2.8, 2.5, 0.95], [2.0, 3.0, 2.3, 0.9]]
      .forEach((a, k) => mata(RC[0] + a[0], RC[1] + a[1], a[2], k, a[3]));
    // olla de barro entre los arbustos
    const olla = new THREE.Mesh(new THREE.SphereGeometry(1.5, 12, 9), new THREE.MeshLambertMaterial({ color: C(186, 98, 58) }));
    olla.scale.set(1.25, 1.0, 0.9); olla.position.set(RC[0] + 0.5, RC[1] + 0.2, zI + 0.9); olla.rotation.z = 0.5; olla.castShadow = true; world.add(olla);
    // piedras sueltas al frente
    for (let i = 0; i < 7; i++) {
      const a = Math.PI * 0.2 + i * 0.35, st = new THREE.Mesh(new THREE.SphereGeometry(0.45, 6, 5), mat(C(110, 112, 118)));
      st.scale.z = 0.6; st.position.set(RC[0] + 5.2 * Math.cos(a), RC[1] + 5.2 * Math.sin(a), zI + 0.2); world.add(st);
    }
  })();

  // ------------------------------------------------------------------
  // 5) SEÑALES BLANCAS EN EL PISO (ilustración 4): ceda el paso, flechas y rayas
  // ------------------------------------------------------------------
  (function () {
    const z = Z_ASF + 0.05, w = 0.8;
    const tri = [[-472, 960], [-500, 978], [-500, 952]];                        // triángulo de "ceda el paso"
    for (let i = 0; i < 3; i++) { const a = tri[i], b = tri[(i + 1) % 3]; pB.cinta(a[0], a[1], b[0], b[1], w, z); }
    function flecha(x, y, ang, L) {                                             // flecha pintada
      const c = Math.cos(ang), s = Math.sin(ang), hx = x + c * L, hy = y + s * L;
      pB.cinta(x, y, hx, hy, 1.1, z);
      pB.cinta(hx, hy, hx - c * 3.2 - s * 2.4, hy - s * 3.2 + c * 2.4, 1.0, z);
      pB.cinta(hx, hy, hx - c * 3.2 + s * 2.4, hy - s * 3.2 - c * 2.4, 1.0, z);
    }
    flecha(-514, 938, Math.PI / 2, 12);        // sentido de circulación hacia la entrada
    flecha(-496, 1000, 0.55, 10);
  })();
  pB.fin(); pA.fin();

  // ------------------------------------------------------------------
  // 6) ENTRADA PRINCIPAL (ilustración 1): torre de piedra con el logo, techo blanco con palitos y caseta
  //    Marco local: u = a lo largo del muro (+ hacia el sur), w = hacia adentro del campus (+ hacia el este)
  // ------------------------------------------------------------------
  const G = new THREE.Group(); G.position.set(GX, GY, 0); G.rotation.z = -Math.PI / 2; world.add(G);
  const B = (u0, u1, w0, w1, z0, z1, color, opt) => box(G, u1 - u0, w1 - w0, z1 - z0, -(u0 + u1) / 2, (w0 + w1) / 2, (z0 + z1) / 2, color, opt);
  const cBl = C(246, 246, 242), cAz = C(40, 84, 170);

  // plaza de concreto de la entrada (dentro y fuera del campus)
  B(-24.6, 22, -34, 24, 0, 0.45, C(180, 180, 174), { noShadow: true });
  B(-24.6, 22, -34, -33.2, 0, 0.55, cAmarillo, { noShadow: true });

  // torre de piedra gris oscura
  const texPiedra = (function () {
    const cv = document.createElement('canvas'); cv.width = cv.height = 128;
    const g = cv.getContext('2d'); g.fillStyle = '#3c4046'; g.fillRect(0, 0, 128, 128);
    for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
      const t = 60 + ((i * 7 + j * 13) % 5) * 5; g.fillStyle = 'rgb(' + t + ',' + (t + 3) + ',' + (t + 8) + ')'; g.fillRect(i * 32 + 2, j * 32 + 2, 28, 28);
    }
    const t = new THREE.CanvasTexture(cv); t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(3, 7); return t;
  })();
  const torre = new THREE.Mesh(new THREE.BoxGeometry(10, 10, 26), new THREE.MeshLambertMaterial({ map: texPiedra }));
  torre.position.set(19, 0, 13); torre.castShadow = true; torre.receiveShadow = true; G.add(torre);

  // letrero blanco con el logo del TESJo (cara hacia afuera y cara hacia la abertura)
  const texLogo = (function () {
    const W = 512, H = 640, cv = document.createElement('canvas'); cv.width = W; cv.height = H;
    const g = cv.getContext('2d'); g.fillStyle = '#f6f6f2'; g.fillRect(0, 0, W, H);
    g.fillStyle = '#d9dcdf'; g.fillRect(0, 0, W, 10); g.fillRect(0, H - 10, W, 10);
    const azul = '#1d3a8a', cx = W / 2, cy = 190;
    g.strokeStyle = azul; g.lineWidth = 12; g.beginPath(); g.arc(cx, cy, 128, 0, Math.PI * 2); g.stroke();       // aro
    g.lineWidth = 7; [0, Math.PI / 3, 2 * Math.PI / 3].forEach(a => { g.beginPath(); g.ellipse(cx, cy - 40, 74, 26, a, 0, Math.PI * 2); g.stroke(); });   // átomo
    g.fillStyle = azul; g.beginPath(); g.arc(cx, cy - 40, 9, 0, Math.PI * 2); g.fill();
    g.lineWidth = 11; g.lineCap = 'round'; g.beginPath(); g.moveTo(cx, cy + 4); g.lineTo(cx, cy + 62); g.moveTo(cx, cy + 20); g.lineTo(cx - 46, cy - 12); g.moveTo(cx, cy + 20); g.lineTo(cx + 46, cy - 12); g.stroke();   // figura con brazos abiertos
    g.beginPath(); g.arc(cx, cy - 4, 14, 0, Math.PI * 2); g.fill();
    g.beginPath(); g.moveTo(cx - 100, cy + 100); g.lineTo(cx, cy + 66); g.lineTo(cx + 100, cy + 100); g.lineTo(cx + 60, cy + 116); g.lineTo(cx, cy + 96); g.lineTo(cx - 60, cy + 116); g.closePath(); g.fill();   // base
    g.font = 'bold 128px Arial'; g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillStyle = azul; g.fillText('TESJo', cx, 430);
    g.fillStyle = '#2b2f36'; g.font = 'bold 30px Arial'; g.fillText('TECNOLÓGICO DE ESTUDIOS', cx, 510); g.fillText('SUPERIORES DE JOCOTITLÁN', cx, 548);
    return new THREE.CanvasTexture(cv);
  })();
  const matLogo = new THREE.MeshLambertMaterial({ map: texLogo, side: THREE.DoubleSide });
  const pF = new THREE.PlaneGeometry(8.6, 10.8); pF.rotateX(Math.PI / 2);                  // cara hacia afuera (normal -w)
  const panelF = new THREE.Mesh(pF, matLogo); panelF.scale.x = -1; panelF.position.set(19, -5.06, 15.4); G.add(panelF);
  const pS = new THREE.PlaneGeometry(8.6, 10.8); pS.rotateX(Math.PI / 2); pS.rotateZ(-Math.PI / 2);   // cara hacia la abertura (sur)
  const panelS = new THREE.Mesh(pS, matLogo); panelS.scale.y = -1; panelS.position.set(13.94, 0, 15.4); G.add(panelS);
  [-3.4, 3.4].forEach(w => {                                                                // reflectores arriba de la torre
    box(G, 1.7, 1.3, 1.0, 19, w, 26.6, C(40, 42, 46), { noShadow: true });
    box(G, 1.2, 1.0, 0.25, 19, w, 27.2, C(255, 245, 200), { noShadow: true });
  });

  // techo blanco largo (entre la torre y la caseta) con palitos blancos y un lado cerrado
  B(-17.4, 14, -6.4, 9, 10.3, 11.2, cBl);                                                   // losa del techo
  B(-17.4, 14, -6.4, -6.0, 9.4, 10.3, cBl, { noShadow: true });                             // faldón frontal
  const palitosEntrada = (u0, n) => {
    for (let i = 0; i < n; i++) { const u = u0 + i * 0.85; B(u - 0.17, u + 0.17, -5.9, -5.5, 0.45, 10.3, cBl, { noShadow: true }); }
    B(u0 - 0.3, u0 + (n - 1) * 0.85 + 0.3, -5.95, -5.45, 9.9, 10.3, cBl, { noShadow: true });   // travesaño de arriba
    B(u0 - 0.3, u0 + (n - 1) * 0.85 + 0.3, -5.95, -5.45, 0.45, 0.9, cBl, { noShadow: true });   // travesaño de abajo
  };
  palitosEntrada(-13.2, 6);                      // grupo de palitos junto a la torre
  B(-0.3, 5.1, -5.9, -4.7, 0.45, 10.3, cBl);     // muro blanco liso
  palitosEntrada(5.7, 5);                        // grupo de palitos junto a la caseta
  // caseta blanca con ventana
  B(9.8, 17.4, -5.6, 4.6, 0.45, 8.6, cBl);
  B(9.5, 17.7, -6.2, 5.2, 8.6, 9.2, cBl);
  const vidrio = new THREE.MeshPhongMaterial({ color: 0x7ea3bb, transparent: true, opacity: 0.8, shininess: 100, specular: 0xffffff });
  B(11.2, 15.9, -5.75, -5.5, 3.5, 7.2, vidrio, { noShadow: true });
  B(11.0, 16.1, -5.8, -5.45, 3.3, 3.55, C(210, 214, 216), { noShadow: true });
  B(11.0, 16.1, -5.8, -5.45, 7.15, 7.4, C(210, 214, 216), { noShadow: true });
  [11.0, 13.55, 16.0].forEach(u => B(u - 0.12, u + 0.12, -5.8, -5.45, 3.3, 7.4, C(210, 214, 216), { noShadow: true }));
  // jardineras blancas con borde azul y arbustos (a los lados de la plaza)
  [[-19, -10], [12, 22]].forEach((r, k) => {
    B(r[0], r[1], -19, -14, 0.45, 1.7, cBl); B(r[0], r[1], -19.3, -13.7, 1.7, 2.0, cAz, { noShadow: true });
    for (let i = 0; i < 4; i++) {
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(1.5, 1), mat(C(60 + 12 * i, 126 + 8 * i, 62)));
      m.scale.z = 0.8; m.position.set(-(r[0] + 1.6 + i * 2.4), -16.5, 3.0); m.castShadow = true; G.add(m);
    }
  });

  // el camino del peatón entra a la plaza por la abertura (concreto de unión con el asfalto)
  B(-9.4, -0.3, 8, 24, 0.45, 0.5, C(170, 170, 164), { noShadow: true });

  // quita los árboles viejos que quedaban encima de los nuevos caminos (sin tocar las motos del círculo)
  world.children.slice().forEach(o => {
    if (!o.isGroup || o === G) return;
    const x = o.position.x, y = o.position.y;
    if (Math.hypot(x - dc[0], y - dc[1]) < R_MOTOS + 3) return;
    if ((x > X2_IZQ - 2 && x < X2_DER + 2 && y > 866 && y < 1000) || (x > cL - 3 && x < X2_IZQ && y > Y_EMB && y < 975)) world.remove(o);
  });

  // ------------------------------------------------------------------
  // 7) BARDAS (foto de referencia): barda blanca con pilares y ventanas de barrotes, alrededor de la explanada
  //    (este y sur). Entre el muro de palitos blancos de la entrada y la barda queda un hueco: es una entrada.
  // ------------------------------------------------------------------
  const cBarda = C(246, 246, 242), cBardaSombra = C(206, 208, 208);
  function barda(x0, y0, x1, y1) {
    const gB = new THREE.Group(); world.add(gB);
    const Lg = Math.hypot(x1 - x0, y1 - y0), ang = Math.atan2(y1 - y0, x1 - x0), ux = Math.cos(ang), uy = Math.sin(ang);
    const n = Math.max(1, Math.round(Lg / 15)), mod = Lg / n;
    const H = 6.2, T = 1.0, Z0 = 0.3;                                           // alto del muro, grosor y nivel del suelo
    const en = (u, w, z0, z1, color, grosor) =>                                // caja a lo largo de la barda (u = distancia, w = largo)
      box(gB, w, grosor || T, z1 - z0, x0 + ux * u, y0 + uy * u, Z0 + (z0 + z1) / 2, color, { rot: ang });
    for (let i = 0; i <= n; i++) {                                              // pilares
      en(i * mod, 1.5, 0, H + 1.3, cBarda, 1.5);
      en(i * mod, 1.9, H + 1.3, H + 1.7, cBardaSombra, 1.9);
    }
    for (let i = 0; i < n; i++) {                                               // tramos entre pilares: muro con ventana de barrotes
      const c = (i + 0.5) * mod, w = mod - 1.5, wv = Math.min(7.6, w - 3);
      en(c, w, 0, 1.9, cBarda);                                                 // parte baja
      en(c, w, 4.7, H, cBarda);                                                 // viga de arriba
      en(c, w + 0.2, H, H + 0.3, cBardaSombra, T + 0.4);                        // remate
      [-1, 1].forEach(k => en(c + k * (wv / 2 + (w - wv) / 4), (w - wv) / 2, 1.9, 4.7, cBarda));   // lados de la ventana
      en(c, wv, 1.9, 2.15, cBardaSombra, T + 0.3);                              // alféizar
      en(c, wv, 3.2, 3.4, cBarda, 0.35);                                        // travesaño del medio
      for (let b = 0; b <= Math.floor(wv / 0.95); b++) en(c - wv / 2 + 0.2 + b * 0.95, 0.22, 2.15, 4.7, cBarda, 0.35);   // barrotes
    }
  }
  barda(-432, Y_BARDA_S, X_BARDA_E, Y_BARDA_S);          // lado sur (marcado en naranja)
  barda(X_BARDA_E, Y_BARDA_S, X_BARDA_E, 1001);          // lado este (marcado en naranja)

  // muro de palitos blancos (marcado en azul): del borde de la plaza de la entrada hacia el este; termina donde empieza la entrada
  function muroPalitosBlanco(pts) {
    const gP = new THREE.Group(); world.add(gP);
    for (let k = 0; k < pts.length - 1; k++) {
      const a = pts[k], b = pts[k + 1], Lg = Math.hypot(b[0] - a[0], b[1] - a[1]), ang = Math.atan2(b[1] - a[1], b[0] - a[0]);
      const ux = Math.cos(ang), uy = Math.sin(ang), n = Math.max(1, Math.floor(Lg / 0.85));
      const en = (u, w, z0, z1, g) => box(gP, w, g, z1 - z0, a[0] + ux * u, a[1] + uy * u, 0.3 + (z0 + z1) / 2, cBarda, { rot: ang, noShadow: g < 0.5 });
      for (let i = 0; i <= n; i++) en(Math.min(Lg, i * Lg / n), 0.34, 0.45, 10.3, 0.4);   // palitos
      en(Lg / 2, Lg + 0.6, 9.9, 10.3, 0.5);                                                  // travesaño de arriba
      en(Lg / 2, Lg + 0.6, 0.45, 0.9, 0.5);                                                  // travesaño de abajo
      en(Lg / 2, Lg + 0.6, 0, 0.45, 0.9);                                                    // zoclo
    }
    pts.forEach(q => { box(gP, 1.2, 1.2, 10.8, q[0], q[1], 0.3 + 5.4, cBarda); });          // pilares en las esquinas
  }
  muroPalitosBlanco([[-505, 1062.8 + ENTRADA_SUR], [-505, 1068 + ENTRADA_SUR], [-477, 1067.4 + ENTRADA_SUR]]);

  // quita árboles que queden dentro de la explanada
  world.children.slice().forEach(o => {
    if (!o.isGroup || o === G) return;
    const x = o.position.x, y = o.position.y;
    if (x > -440 && x < X_BARDA_E + 3 && y > 1000 && y < Y_BARDA_S + 3 && o.children.length) world.remove(o);
  });

  etiqueta('Entrada principal', GX + 3, GY - 3, 34, '#2a6fd6');
  etiqueta('Estacionamiento', -512, 900, 22, '#6b7280');
})();

// =====================================================================
//  CAFETERÍA  (basada en las fotos reales y en la vista aérea)
//   · Cuerpo de un nivel con ventanales de vidrio y marcos blancos, zócalo con franja azul.
//   · Parte central elevada con el letrero "TECNOLOGICO DE ESTUDIOS SUPERIORES DE JOCOTITLAN" y el logo H.
//   · Alas laterales más bajas, techos de teja (la vista aérea muestra 3 franjas: ala, núcleo, ala).
//   · Anexo trasero más bajo con jardineras (los patios chicos de la vista aérea).
//   · Interior visible a través del vidrio: mesas, sillas de colores y barra de servicio.
//   · Plaza de concreto en forma de "flecha" con guarniciones amarillas, jardinera con lámpara al centro
//     y andador que sube hasta la banqueta del norte.
//
//  Uso:  new Cafeteria({ x: 253.5, y: 486, giro: 0 });
//   (x, y) = centro del FRENTE del edificio (ahí está el letrero y la puerta).
//   giro = 0 → el frente mira al norte (hacia la banqueta grande).  giro en grados.
//   Los demás parámetros (ancho, fondo, anexo, mesas) se pueden cambiar al crear la clase.
// =====================================================================
class Cafeteria {
  constructor(o) {
    Object.assign(this, { x: 253.5, y: 486, giro: 0, ancho: 92, fondo: 60, anexo: 16,
                          nucleo: 56, mesas: true, nombre: 'Cafetería', escalaAlto: 1.45 }, o || {});
    const k = this.escalaAlto;
    this.Z_ZOC = 1.2 * k;
    this.Z_V0  = 1.7 * k;
    this.Z_V1  = 7.6 * k;
    this.Z_ALA = 10.0 * k;
    this.Z_NUC = 12.8 * k;

    this.g = new THREE.Group();
    this.g.position.set(this.x, this.y, 0);
    this.g.rotation.z = rad(this.giro);
    world.add(this.g);

    this.crearMateriales();
    this.base();
    this.ventanales();
    this.faldones();
    this.cartel();
    this.techos();
    this.anexoTrasero();
    if (this.mesas) this.mobiliario();
    this.plaza();

    const gi = rad(this.giro), vc = this.fondo / 2;
    this.cx = this.x - vc * Math.sin(gi);
    this.cy = this.y + vc * Math.cos(gi);
    etiqueta(this.nombre, this.cx, this.cy, 34, '#e08a2c');

    EDIFICIOS.push({ nombre: this.nombre, x: this.cx, y: this.cy, alto: 16 * k, color: '#e0a030',
                     rotX: 1.0, rotZ: Math.PI - gi, zoom: 2.1,
                     px: this.x + 70 * Math.sin(gi), py: this.y - 70 * Math.cos(gi),
                     yaw: gi + Math.PI });
  }

  caja(u0, u1, v0, v1, z0, z1, color, opt) {
    return box(this.g, u1 - u0, v1 - v0, z1 - z0, (u0 + u1) / 2, (v0 + v1) / 2, (z0 + z1) / 2, color, opt);
  }

  fusionar(lista, color) {
    const pos = [], nor = [], idx = [], base = new THREE.BoxGeometry(1, 1, 1);
    const P = base.attributes.position, N = base.attributes.normal, I = base.index;
    const m = new THREE.Matrix4(), q = new THREE.Quaternion(), e = new THREE.Euler(), p = new THREE.Vector3(), s = new THREE.Vector3(), v = new THREE.Vector3();
    lista.forEach(b => {
      e.set(0, 0, b[6] || 0); q.setFromEuler(e); p.set(b[0], b[1], b[2]); s.set(b[3], b[4], b[5]); m.compose(p, q, s);
      const off = pos.length / 3;
      for (let i = 0; i < P.count; i++) {
        v.set(P.getX(i), P.getY(i), P.getZ(i)).applyMatrix4(m); pos.push(v.x, v.y, v.z);
        v.set(N.getX(i), N.getY(i), N.getZ(i)).applyQuaternion(q); nor.push(v.x, v.y, v.z);
      }
      for (let i = 0; i < I.count; i++) idx.push(off + I.getX(i));
    });
    const g = new THREE.BufferGeometry();
    g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    g.setAttribute('normal', new THREE.Float32BufferAttribute(nor, 3));
    g.setIndex(idx);
    const mesh = new THREE.Mesh(g, mat(color)); mesh.castShadow = true; mesh.receiveShadow = true;
    this.g.add(mesh); return mesh;
  }

  instancias(geo, lista) {
    const im = new THREE.InstancedMesh(geo, new THREE.MeshLambertMaterial({ color: 0xffffff }), lista.length);
    const m4 = new THREE.Matrix4(), q = new THREE.Quaternion(), p = new THREE.Vector3(), s = new THREE.Vector3(1, 1, 1), ejeZ = new THREE.Vector3(0, 0, 1);
    lista.forEach((e, i) => {
      q.setFromAxisAngle(ejeZ, e[3] || 0); p.set(e[0], e[1], e[2]); m4.compose(p, q, s);
      im.setMatrixAt(i, m4); if (e[4]) im.setColorAt(i, e[4]);
    });
    im.castShadow = true; im.receiveShadow = true; this.g.add(im); return im;
  }

  crearMateriales() {
    this.cBlanco = C(241, 241, 237);
    this.cGris   = C(196, 198, 198);
    this.cZoc    = C(206, 205, 199);
    this.cAzul   = C(34, 70, 150);
    this.cTeja   = C(170, 86, 62);
    this.cTejaOs = 0x7c3524;
    this.cMarco  = C(250, 250, 248);
    this.vidrio  = new THREE.MeshPhongMaterial({ color: 0x8fd0c4, transparent: true, opacity: 0.38, shininess: 90,
                                                 specular: 0xffffff, side: THREE.DoubleSide, depthWrite: false });
    this.vidrioO = new THREE.MeshPhongMaterial({ color: 0x5f9e98, transparent: true, opacity: 0.55, shininess: 90,
                                                 specular: 0xffffff, side: THREE.DoubleSide, depthWrite: false });
  }

  base() {
    const W = this.ancho, D = this.fondo, NW = this.nucleo, k = this.escalaAlto;
    this.caja(-W / 2, W / 2, 0, D, 0, this.Z_ZOC, this.cZoc);
    this.caja(-W / 2 - 0.25, W / 2 + 0.25, -0.25, D + 0.25, this.Z_ZOC, this.Z_V0, this.cAzul, { noShadow: true });
    this.caja(-W / 2 + 0.3, W / 2 - 0.3, 0.3, D - 0.3, this.Z_ZOC, this.Z_ZOC + 0.08, C(214, 214, 208), { noShadow: true });
    this.caja(-W / 2, W / 2, 0, D, this.Z_V1 - 0.1, this.Z_V1 + 0.1, C(232, 232, 228), { noShadow: true });
    this.caja(-NW / 2, NW / 2, 0, D, this.Z_V1, this.Z_NUC, this.cGris);
    this.caja(-6.5, 6.5, -2.2, 0, 0, 0.5 * k, this.cZoc);
    this.caja(-6.5, 6.5, -1.1, 0, 0.5 * k, 1.0 * k, this.cZoc);
  }

  ventanales() {
    const W = this.ancho, D = this.fondo, k = this.escalaAlto, marcos = [], zc = (this.Z_V0 + this.Z_V1) / 2, hV = this.Z_V1 - this.Z_V0;
    const paredes = [
      { u: -W / 2, v: 0, ang: 0,           L: W, puerta: true },
      { u: -W / 2, v: D, ang: 0,           L: W },
      { u: -W / 2, v: 0, ang: Math.PI / 2, L: D },
      { u:  W / 2, v: 0, ang: Math.PI / 2, L: D }
    ];
    paredes.forEach((p, idxP) => {
      const c = Math.cos(p.ang), s = Math.sin(p.ang), n = Math.max(2, Math.round(p.L / 4.6)), mod = p.L / n;
      const P = t => [p.u + c * t, p.v + s * t];
      const cv = P(p.L / 2);
      const vid = new THREE.Mesh(new THREE.BoxGeometry(p.L, 0.2, hV), this.vidrio);
      vid.position.set(cv[0], cv[1], zc); vid.rotation.z = p.ang; vid.renderOrder = 2; this.g.add(vid);
      const tramos = p.puerta ? [[0, p.L / 2 - 4.8], [p.L / 2 + 4.8, p.L]] : [[0, p.L]];
      [this.Z_V0 + 0.15, 5.0 * k, this.Z_V1 - 0.15].forEach(z => tramos.forEach(tr => {
        const m = P((tr[0] + tr[1]) / 2); marcos.push([m[0], m[1], z, tr[1] - tr[0], 0.5, 0.36, p.ang]);
      }));
      for (let i = 0; i <= n; i++) {
        const t = i * mod;
        if (p.puerta && Math.abs(t - p.L / 2) < 4.7) continue;
        const m = P(t); marcos.push([m[0], m[1], zc, 0.45, 0.55, hV, p.ang]);
      }
      for (let i = 0; i < n; i++) {
        const t = (i + 0.5) * mod;
        if (p.puerta && Math.abs(t - p.L / 2) < 6) continue;
        if (((i * 5 + idxP * 3) % 4) !== 1) continue;
        const w = mod - 1.0, m = P(t);
        marcos.push([m[0], m[1], 6.95 * k, w, 0.5, 0.3, p.ang], [m[0], m[1], 5.15 * k, w, 0.5, 0.3, p.ang]);
        [-w / 2, 0, w / 2].forEach(d => { const q = P(t + d); marcos.push([q[0], q[1], 6.05 * k, 0.3, 0.5, 1.9 * k, p.ang]); });
        const pv = new THREE.Mesh(new THREE.BoxGeometry(w - 0.4, 0.28, 1.6 * k), this.vidrioO);
        pv.position.set(m[0], m[1], 6.05 * k); pv.rotation.z = p.ang; pv.renderOrder = 3; this.g.add(pv);
      }
      if (p.puerta) {
        const m = P(p.L / 2);
        const pv = new THREE.Mesh(new THREE.BoxGeometry(9.2, 0.3, 5.0 * k), this.vidrioO);
        pv.position.set(m[0], m[1] - 0.05, 4.4 * k); pv.renderOrder = 3; this.g.add(pv);
        [-4.8, 0, 4.8].forEach(d => { const q = P(p.L / 2 + d); marcos.push([q[0], q[1], zc, 0.6, 0.7, hV, 0]); });
        marcos.push([m[0], m[1], 6.9 * k, 10, 0.7, 0.5, 0], [m[0], m[1], this.Z_V0 + 0.3, 10, 0.7, 0.5, 0]);
      }
    });
    this.fusionar(marcos, this.cMarco);
  }

  faldones() {
    const W = this.ancho, D = this.fondo, NW = this.nucleo, a = this.Z_V1, b = this.Z_ALA;
    [-1, 1].forEach(s => {
      const u0 = s * NW / 2, u1 = s * W / 2, lo = Math.min(u0, u1), hi = Math.max(u0, u1);
      this.caja(lo, hi, -0.3, 0.6, a, b, this.cGris);
      this.caja(lo, hi, D - 0.6, D + 0.3, a, b, this.cGris);
      this.caja(s > 0 ? W / 2 - 0.8 : -W / 2 - 0.3, s > 0 ? W / 2 + 0.3 : -W / 2 + 0.8, -0.3, D + 0.3, a, b, this.cGris);
      this.caja(lo, hi, -0.35, 0.65, b, b + 0.35, this.cAzul, { noShadow: true });
      this.caja(lo, hi, D - 0.65, D + 0.35, b, b + 0.35, this.cAzul, { noShadow: true });
      this.caja(s > 0 ? W / 2 - 0.85 : -W / 2 - 0.35, s > 0 ? W / 2 + 0.35 : -W / 2 + 0.85, -0.35, D + 0.35, b, b + 0.35, this.cAzul, { noShadow: true });
    });
    this.caja(-NW / 2 - 0.1, NW / 2 + 0.1, -0.4, 0.8, this.Z_NUC, this.Z_NUC + 0.4, this.cAzul, { noShadow: true });
    this.caja(-NW / 2 - 0.1, NW / 2 + 0.1, D - 0.8, D + 0.4, this.Z_NUC, this.Z_NUC + 0.4, this.cAzul, { noShadow: true });
  }

  cartel() {
    const NW = this.nucleo, H = this.Z_NUC - this.Z_V1;
    const cw = 2240, ch = Math.round(cw * H / NW), cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const g = cv.getContext('2d');
    g.fillStyle = '#e6e8e8'; g.fillRect(0, 0, cw, ch);
    g.fillStyle = '#1f3f96'; g.fillRect(0, ch - 16, cw, 16); g.fillRect(0, 0, cw, 6);
    const L = ch * 0.62, lx = cw - L - 60, ly = (ch - L) / 2 - 4;
    g.fillStyle = '#1b4fa8'; g.fillRect(lx, ly, L, L);
    g.fillStyle = '#ffffff'; g.font = 'bold ' + Math.round(L * 0.82) + 'px Arial'; g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillText('H', lx + L / 2, ly + L / 2 + 4);
    for (let i = 0; i < 3; i++) for (let j = 0; j < 3; j++) { g.beginPath(); g.arc(lx + 12 + i * 10, ly + L - 34 + j * 9, 3, 0, 7); g.fill(); }
    const txt = 'TECNOLOGICO DE ESTUDIOS SUPERIORES DE JOCOTITLAN';
    let fs = ch * 0.5; g.font = 'bold ' + fs + 'px Arial';
    const maxW = lx - 120; const mw = g.measureText(txt).width; if (mw > maxW) { fs *= maxW / mw; g.font = 'bold ' + fs + 'px Arial'; }
    g.textAlign = 'left'; g.fillStyle = '#1f3f96'; g.fillText(txt, 70, ch / 2 - 6);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(NW, H); geo.rotateX(Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshLambertMaterial({ map: tex, side: THREE.DoubleSide }));
    m.scale.x = -1; m.position.set(0, -0.45, (this.Z_V1 + this.Z_NUC) / 2); this.g.add(m);
  }

  techos() {
    const W = this.ancho, D = this.fondo, NW = this.nucleo, k = this.escalaAlto, v0 = -0.5, v1 = D + 0.5;
    const eA = W / 2 + 0.5, zE = this.Z_ALA, zA = 11.6 * k;
    const eN = NW / 2 + 0.4, zN = this.Z_NUC, zR = 13.7 * k;
    const plano = (ua, za, ub, zb) => addStrip(this.g, [[ua, v0, za], [ua, v1, za]], [[ub, v0, zb], [ub, v1, zb]], this.cTeja, false);
    plano(-eA, zE, -NW / 2, zA);  plano(eA, zE, NW / 2, zA);
    plano(-eN, zN, 0, zR);        plano(eN, zN, 0, zR);
    [-0.35, D + 0.35].forEach(v => addStrip(this.g, [[-eN, v, zN], [eN, v, zN]], [[0, v, zR], [0, v, zR]], this.cGris, false));
    const zAla = u => zE + (Math.abs(u) - eA * 1) / ((NW / 2) - eA) * (zA - zE);
    const zNuc = u => zN + (1 - Math.abs(u) / eN) * (zR - zN);
    const seg = [];
    for (let u = -eA; u <= eA + 0.01; u += 1.5) {
      const au = Math.abs(u), z = (au <= eN - 0.05) ? zNuc(u) : (au >= NW / 2 ? zAla(u) : zNuc(u));
      if (au < NW / 2 - 0.2 || au > NW / 2 + 0.2) seg.push(u, v0, z + 0.04, u, v1, z + 0.04);
    }
    lines(this.g, seg, this.cTejaOs, 0.5);
  }

  anexoTrasero() {
    const D = this.fondo, A = this.anexo, W = this.ancho, k = this.escalaAlto, u0 = -W / 2 + 6, u1 = 18, z1 = 8.0 * k;
    this.caja(u0, u1, D, D + A, 0, z1, C(238, 236, 230));
    this.caja(u0 - 0.2, u1 + 0.2, D - 0.2, D + A + 0.2, this.Z_ZOC, this.Z_V0, this.cAzul, { noShadow: true });
    this.caja(u0 - 0.2, u1 + 0.2, D + A - 0.4, D + A + 0.3, z1 - 0.2, z1 + 0.35, this.cAzul, { noShadow: true });
    for (let u = u0 + 6; u < u1 - 4; u += 9) this.caja(u - 2, u + 2, D + A - 0.05, D + A + 0.25, 3.6 * k, 6.2 * k, C(96, 130, 150), { noShadow: true });
    const vm = D + A / 2, zr = 10.4 * k;
    addStrip(this.g, [[u0 - 0.4, D - 0.4, z1], [u1 + 0.4, D - 0.4, z1]], [[u0 - 0.4, vm, zr], [u1 + 0.4, vm, zr]], this.cTeja, false);
    addStrip(this.g, [[u0 - 0.4, D + A + 0.4, z1], [u1 + 0.4, D + A + 0.4, z1]], [[u0 - 0.4, vm, zr], [u1 + 0.4, vm, zr]], this.cTeja, false);
    [u0 - 0.4, u1 + 0.4].forEach(u => addStrip(this.g, [[u, D - 0.4, z1], [u, D + A + 0.4, z1]], [[u, vm, zr], [u, vm, zr]], this.cGris, false));
    [[u0 - 7, D + 1.5], [u0 - 7, D + 9], [u1 + 1.5, D + 4]].forEach((p, idxJ) => {
      this.caja(p[0], p[0] + 5.5, p[1], p[1] + 5.5, 0, 1.6, C(238, 238, 234));
      this.caja(p[0] - 0.2, p[0] + 5.7, p[1] - 0.2, p[1] + 5.7, 1.6, 1.9, this.cAzul, { noShadow: true });
      const m = new THREE.Mesh(new THREE.IcosahedronGeometry(2.0, 1), mat(C(60 + 10 * idxJ, 130, 64)));
      m.scale.z = 0.8; m.position.set(p[0] + 2.75, p[1] + 2.75, 3.2); m.castShadow = true; this.g.add(m);
    });
  }

  mobiliario() {
    const W = this.ancho, D = this.fondo, z0 = this.Z_ZOC + 0.08;
    const col = [C(210, 52, 46), C(242, 200, 40), C(46, 112, 202), C(62, 172, 92), C(236, 122, 42), C(246, 246, 244)];
    const tapas = [], patas = [], asientos = [], respaldos = [];
    let k = 0;
    for (let r = 0; r < 3; r++) for (let i = 0; i < 6; i++) {
      const u = -35 + i * 14, v = 12 + r * 13;
      if (r === 0 && Math.abs(u) < 10) continue;
      tapas.push([u, v, z0 + 2.5, 0, C(228, 238, 232)]);
      patas.push([u, v, z0 + 1.25, 0]);
      [[0, -1], [0, 1], [-1, 0], [1, 0]].forEach((d, j) => {
        const c = col[(k + j) % col.length], px = u + d[0] * 3.3, py = v + d[1] * 3.3, rot = d[0] ? Math.PI / 2 : 0;
        asientos.push([px, py, z0 + 1.5, rot, c]);
        respaldos.push([px + d[0] * 0.85, py + d[1] * 0.85, z0 + 2.4, rot, c]);
      });
      k++;
    }
    this.instancias(new THREE.BoxGeometry(4.4, 4.4, 0.3), tapas);
    this.instancias(new THREE.BoxGeometry(0.5, 0.5, 2.5), patas.map(p => p.concat([C(120, 124, 130)])));
    this.instancias(new THREE.BoxGeometry(1.8, 1.8, 0.25), asientos);
    this.instancias(new THREE.BoxGeometry(1.8, 0.25, 1.6), respaldos);
    this.caja(6, 40, D - 9, D - 6, z0, z0 + 3.4, C(226, 140, 48));
    this.caja(5.6, 40.4, D - 9.4, D - 5.6, z0 + 3.4, z0 + 3.7, this.cBlanco);
    this.caja(8, 38, D - 1.1, D - 0.7, z0 + 2.9, z0 + 5.3, C(40, 44, 50), { noShadow: true });
    [10, 17, 24, 31, 38].forEach(u => this.caja(u - 0.9, u + 0.9, D - 8.4, D - 7.4, z0 + 3.7, z0 + 4.2, C(246, 246, 244), { noShadow: true }));
  }

  plaza() {
    const pts = [[-30, -2.5], [30, -2.5], [34, -9], [8, -15], [8, -66], [-8, -66], [-8, -15], [-34, -9]];
    const m = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(pts.map(p => new THREE.Vector2(p[0], p[1])))), mat(C(182, 181, 175)));
    m.position.z = 0.28; m.receiveShadow = true; this.g.add(m);
    for (let i = 0; i < pts.length; i++) {
      const a = pts[i], c = pts[(i + 1) % pts.length];
      if ((a[1] === -66 && c[1] === -66) || (a[1] === -2.5 && c[1] === -2.5)) continue;
      const dx = c[0] - a[0], dy = c[1] - a[1], l = Math.hypot(dx, dy);
      box(this.g, l, 0.8, 0.45, (a[0] + c[0]) / 2, (a[1] + c[1]) / 2, 0.5, cAmarillo, { noShadow: true, rot: Math.atan2(dy, dx) });
    }
    this.caja(-4.5, 4.5, -14.5, -5.5, 0.28, 2.1, C(236, 236, 232));
    this.caja(-4.8, 4.8, -14.8, -5.2, 2.1, 2.4, this.cAzul, { noShadow: true });
    this.caja(-4.2, 4.2, -14.2, -5.8, 2.1, 2.2, C(92, 70, 48), { noShadow: true });
    [[-2.2, -8.2, 1.7], [2.3, -8.5, 1.6], [-2.4, -12, 1.5], [2.4, -12, 1.8], [0, -10, 1.4]].forEach((a, i) => {
      const s = new THREE.Mesh(new THREE.IcosahedronGeometry(a[2], 1), mat(i % 2 ? C(70, 140, 70) : C(54, 112, 60)));
      s.scale.z = 0.85; s.position.set(a[0], a[1], 2.4 + a[2] * 0.6); s.castShadow = true; this.g.add(s);
    });
    [[-1, -7.4], [1.4, -12.6], [-3.1, -10.4]].forEach(a => {
      const f = new THREE.Mesh(new THREE.SphereGeometry(0.4, 6, 5), mat(C(214, 64, 70))); f.position.set(a[0], a[1], 4.6); this.g.add(f);
    });
    const poste = (x, y, h, r) => { const geo = new THREE.CylinderGeometry(r, r, h, 8); geo.rotateX(Math.PI / 2);
      const p = new THREE.Mesh(geo, mat(C(214, 218, 222))); p.position.set(x, y, h / 2); p.castShadow = true; this.g.add(p); };
    poste(0, -10, 15, 0.35);
    this.caja(-1.5, 1.5, -10.5, -9.5, 15.2, 16.6, C(60, 64, 72), { noShadow: true });
    this.caja(-1.3, 1.3, -10.6, -10.3, 15.3, 16.5, C(250, 244, 210), { noShadow: true });
    poste(31, -13.5, 11, 0.28);
    const gl = new THREE.Mesh(new THREE.SphereGeometry(1.3, 10, 8), new THREE.MeshLambertMaterial({ color: 0xffffff, emissive: 0x555555 }));
    gl.position.set(31, -13.5, 11.8); this.g.add(gl);
    this.caja(-43, -37, -9, -5, 0, 1.0, this.cAzul);
    this.caja(-42.8, -37.2, -8.8, -5.2, 1.0, 4.4, C(240, 240, 236));
    this.caja(-42.4, -37.6, -9.05, -8.8, 1.8, 3.8, C(34, 38, 44), { noShadow: true });
    [-26, -20, 20, 26].forEach((u, i) => {
      const s = new THREE.Mesh(new THREE.IcosahedronGeometry(1.1, 0), mat(C(86, 128, 96))); s.scale.set(1.4, 1.4, 0.8);
      s.position.set(u, -4.2 - (i % 2) * 0.8, 1.1); this.g.add(s);
    });
  }
}

const cafeteria = new Cafeteria({ x: 253.5, y: 486, giro: 0 });
//--------------------------------------------------------------------------------------------------------------------------


(function campanario() {
  // ---------- Posición ----------
  const PX = -95, PY = 373;          // centro del campanario (esquina entre el camino azul y el camino en "L")
  const GIRO = -45;                   // hacia dónde mira la FRENTE (foto 3): 0 = este · 45 = sureste (hacia el concreto) · 90 = sur · 180 = oeste · -90 = norte
  const ESCALA = 1;                  // tamaño del arco
  const R = 7;                       // radio de la plataforma
  const ANCHO_C = 4.5;               // ancho de las rampas de mosaico
  const X_CONC = -86;                // borde oeste del concreto del camino azul (lado este)
  const Y_CONC = 385.5;              // borde norte del camino en "L" (lado sur)
  const Z_CONC_E = 0.7, Z_CONC_S = 1.0;   // altura de cada concreto

  // Rampas: ang = ángulo donde nacen en la plataforma (grados) · giro = sentido de salida
  // fin = punto donde topan con el concreto · dir = dirección con que llegan · zFin = altura del concreto
  const RAMPAS = [
    { ang: -115, giro: 1.5,  fin: [X_CONC + 0.3, PY - 8], dir: [1, 0], zFin: Z_CONC_E, interior: 1 },    // hacia el concreto del este
    { ang: 175,  giro: -1.5, fin: [PX - 8, Y_CONC + 0.3],    dir: [0, 1], zFin: Z_CONC_S, interior: -1 }    // hacia el camino en "L" (sur)
  ];

  const azul = C(24, 70, 160), amarillo = C(232, 180, 45), negro = C(26, 26, 30);
  const blanco = C(244, 244, 240);

  // ---------- Texturas ----------
  const rngSeed = (() => { let s = 7; return () => { s = (s * 16807) % 2147483647; return s / 2147483647; }; })();
  const texMosaico = (function () {                                  // mosaico de piezas angulares (rampas y plataforma)
    const cv = document.createElement('canvas'); cv.width = cv.height = 256;
    const c = cv.getContext('2d'), r = rngSeed;
    c.fillStyle = '#b8a58c'; c.fillRect(0, 0, 256, 256);
    const pal = ['#a89479', '#8c7b69', '#6d6a73', '#c8b490', '#5e5e68', '#9f8870', '#d4c4a4', '#7d7068'];
    for (let i = 0; i < 80; i++) {
      const cx = r() * 256, cy = r() * 256, n = 3 + Math.floor(r() * 2), R0 = 16 + r() * 26, a0 = r() * 6.28;
      c.fillStyle = pal[Math.floor(r() * pal.length)];
      c.beginPath();
      for (let k = 0; k < n; k++) {
        const a = a0 + k * 6.28 / n + (r() - 0.5) * 0.6, rr = R0 * (0.7 + r() * 0.5);
        const px = cx + Math.cos(a) * rr, py = cy + Math.sin(a) * rr;
        if (k) c.lineTo(px, py); else c.moveTo(px, py);
      }
      c.closePath(); c.fill();
      c.strokeStyle = 'rgba(70,64,60,.45)'; c.lineWidth = 1.2; c.stroke();
    }
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.anisotropy = 4;
    return t;
  })();
  const matMosaico = new THREE.MeshLambertMaterial({ map: texMosaico, side: THREE.DoubleSide });

  const texPiedra = (function () {                                   // piedra café con juntas de placas
    const cv = document.createElement('canvas'); cv.width = cv.height = 128;
    const c = cv.getContext('2d'), r = rngSeed;
    c.fillStyle = '#98705e'; c.fillRect(0, 0, 128, 128);
    for (let i = 0; i < 360; i++) {
      c.fillStyle = r() < 0.5 ? 'rgba(60,36,30,.18)' : 'rgba(220,190,170,.16)';
      c.fillRect(r() * 128, r() * 128, 1 + r() * 2, 1 + r() * 2);
    }
    c.strokeStyle = 'rgba(58,38,32,.6)'; c.lineWidth = 2; c.strokeRect(0, 0, 128, 128);
    const t = new THREE.CanvasTexture(cv);
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.anisotropy = 4;
    t.repeat.set(1 / 2.8, 1 / 2.9);                                  // cada placa mide 2.8 x 2.9
    return t;
  })();

  // ---------- Grupo base (no gira con el arco) ----------
  const g = new THREE.Group();
  g.position.set(PX, PY, 0);
  world.add(g);

  // ---------- Plataforma circular (muro blanco-gris, borde azul, piso de mosaico) ----------
  const alto = 1.8;
  const cil = new THREE.CylinderGeometry(R, R, alto, 48); cil.rotateX(Math.PI / 2);
  const muroP = new THREE.Mesh(cil, mat(C(196, 204, 216)));
  muroP.position.z = alto / 2; muroP.castShadow = true; muroP.receiveShadow = true; g.add(muroP);
  // Borde azul: en arcos, abierto donde nacen las rampas
  const TWO = Math.PI * 2, nrm = v => ((v % TWO) + TWO) % TWO;
  const huecos = RAMPAS.map(r => [nrm((r.ang - 21) * Math.PI / 180), nrm((r.ang + 21) * Math.PI / 180)]).sort((p, q) => p[0] - q[0]);
  huecos.forEach((h, i) => {
    const a0 = h[1], a1 = i < huecos.length - 1 ? huecos[i + 1][0] : huecos[0][0] + TWO, len = a1 - a0;
    const lw = new THREE.CylinderGeometry(R + 0.35, R + 0.35, 0.5, 28, 1, true, a0 + Math.PI / 2, len);   // el cilindro usa otro origen de ángulo
    lw.rotateX(Math.PI / 2);
    const labioM = new THREE.Mesh(lw, mat(azul)); labioM.position.z = alto + 0.25; labioM.castShadow = true; g.add(labioM);
    const lt = new THREE.Mesh(new THREE.RingGeometry(R, R + 0.35, 28, 1, a0, len), mat(azul));
    lt.position.z = alto + 0.5; g.add(lt);
  });
  const discoG = new THREE.CircleGeometry(R + 0.2, 48);
  const dUv = discoG.attributes.uv, dPos = discoG.attributes.position;
  for (let i = 0; i < dUv.count; i++) dUv.setXY(i, dPos.getX(i) / 12, dPos.getY(i) / 12);
  const disco = new THREE.Mesh(discoG, matMosaico);
  disco.position.z = alto + 0.52; disco.receiveShadow = true; g.add(disco);
  const ZA = alto + 0.52;                                            // altura donde se para el arco

  // ---------- Rampas de mosaico: parten de la altura de la plataforma y bajan hasta el concreto ----------
  const normal = (pts, i) => {
    const p = pts[Math.max(0, i - 1)], q = pts[Math.min(pts.length - 1, i + 1)];
    let dx = q.x - p.x, dy = q.y - p.y; const l = Math.hypot(dx, dy) || 1;
    return [-dy / l, dx / l];
  };
  function malla(pos, idx, uv, material, sombra) {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    if (uv) geo.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
    geo.setIndex(idx); geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, material); m.receiveShadow = true; m.castShadow = !!sombra; g.add(m);
  }
  function tira(pts, ancho, zf, material, off) {                    // franja plana (cubierta) con altura zf(t)
    const pos = [], uv = [], idx = [], n = pts.length;
    for (let i = 0; i < n; i++) {
      const nv = normal(pts, i), z = zf(i / (n - 1));
      [-1, 1].forEach(s => {
        const o = off + s * ancho / 2, px = pts[i].x + nv[0] * o, py = pts[i].y + nv[1] * o;
        pos.push(px, py, z); uv.push(px / 12, py / 12);
      });
    }
    for (let i = 0; i < n - 1; i++) { const a = 2 * i; idx.push(a, a + 1, a + 3, a, a + 3, a + 2); }
    malla(pos, idx, uv, material, false);
  }
  function pared(pts, off, lo, hi, material) {                      // muro vertical entre lo(t) y hi(t)
    const pos = [], idx = [], n = pts.length;
    for (let i = 0; i < n; i++) {
      const nv = normal(pts, i), t = i / (n - 1), px = pts[i].x + nv[0] * off, py = pts[i].y + nv[1] * off;
      pos.push(px, py, lo(t), px, py, hi(t));
    }
    for (let i = 0; i < n - 1; i++) { const a = 2 * i; idx.push(a, a + 1, a + 3, a, a + 3, a + 2); }
    malla(pos, idx, null, material, true);
  }
  const muroC = mat(C(196, 204, 216));
  function rampa(r) {
    const rc = R + 0.35 + ANCHO_C / 2 - 0.4, a = r.ang * Math.PI / 180;       // nace pegada al borde de la plataforma
    const p0 = new THREE.Vector2(rc * Math.cos(a), rc * Math.sin(a));
    const tg = new THREE.Vector2(-Math.sin(a) * r.giro, Math.cos(a) * r.giro);  // sale tangente a la plataforma
    const p3 = new THREE.Vector2(r.fin[0] - PX, r.fin[1] - PY);
    const p1 = p0.clone().add(tg.clone().multiplyScalar(4));
    const p2 = p3.clone().sub(new THREE.Vector2(r.dir[0], r.dir[1]).multiplyScalar(4));
    const pts = new THREE.CubicBezierCurve(p0, p1, p2, p3).getPoints(60);
    const z0 = ZA + 0.03, z1 = r.zFin + 0.03;
    const zf = t => z0 + (z1 - z0) * Math.min(1, Math.max(0, (t - 0.1) / 0.9));   // primero plana, luego baja
    const h = ANCHO_C / 2, ia = r.interior;
    tira(pts, ANCHO_C, zf, matMosaico, 0);                                          // cubierta de mosaico
    pared(pts, ia * h, () => 0, zf, muroC);                                         // muro del lado de la plataforma
    pared(pts, -ia * h, () => 0, zf, muroC);                                        // muro del lado exterior
    }
  RAMPAS.forEach(rampa);

  // =====================================================================
  //  EL CAMPANARIO (arco de piedra café, campana dorada y herrajes negros)
  //  Frente (foto 3) hacia +x local · parte de atrás (foto 2) hacia -x
  // =====================================================================
  const arco = new THREE.Group();
  arco.position.z = ZA;
  arco.rotation.z = rad(GIRO);
  arco.scale.set(ESCALA, ESCALA, ESCALA);
  g.add(arco);

  function prismaX(x0, x1, pts, color) {                              // prisma con perfil [y, z] extruido a lo largo de x
    const pos = [], idx = [], n = pts.length;
    pts.forEach(p => pos.push(x0, p[0], p[1]));
    pts.forEach(p => pos.push(x1, p[0], p[1]));
    for (let i = 0; i < n; i++) { const j = (i + 1) % n; idx.push(i, j, n + j, i, n + j, n + i); }
    for (let i = 1; i < n - 1; i++) idx.push(0, i, i + 1, n, n + i, n + i + 1);
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setIndex(idx); geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(color)); m.castShadow = true; arco.add(m);
  }

  // u0 negativo: el pilar ancho queda a la IZQUIERDA vista de frente (como en la foto 3)
  const W = 11, Hm = 14.5, T = 2.0, a = 2.5, zs = 6.5, u0 = -0.6;
  const sh = new THREE.Shape();
  sh.moveTo(-W / 2, 0); sh.lineTo(u0 - a, 0); sh.lineTo(u0 - a, zs);
  sh.absarc(u0, zs, a, Math.PI, 0, true);
  sh.lineTo(u0 + a, 0); sh.lineTo(W / 2, 0); sh.lineTo(W / 2, Hm); sh.lineTo(-W / 2, Hm); sh.lineTo(-W / 2, 0);
  const geoP = new THREE.ExtrudeGeometry(sh, { depth: T, bevelEnabled: false, curveSegments: 28 });
  geoP.applyMatrix4(new THREE.Matrix4().set(0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1));   // (u, z, grueso) -> (x grueso, y ancho, z alto)
  geoP.translate(-T / 2, 0, 0);
  const piedra = new THREE.Mesh(geoP, new THREE.MeshLambertMaterial({ map: texPiedra }));
  piedra.castShadow = true; piedra.receiveShadow = true; arco.add(piedra);

  // Zoclo claro al pie de los pilares (como en la foto 3)
  [[-W / 2, u0 - a], [u0 + a, W / 2]].forEach(([y0, y1]) =>
    box(arco, T + 0.5, y1 - y0 + 0.3, 0.3, 0, (y0 + y1) / 2, 0.15, C(196, 192, 184)));

  // Moldura blanca del arco (en las dos caras) y su interior
  [T + 0.03, -0.03].forEach(zc => {
    const ring = new THREE.RingGeometry(a, a + 0.55, 36, 1, 0, Math.PI);
    ring.translate(u0, zs, zc);
    ring.applyMatrix4(new THREE.Matrix4().set(0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1));
    ring.translate(-T / 2, 0, 0);
    arco.add(new THREE.Mesh(ring, mat(blanco)));
  });
  const intra = new THREE.CylinderGeometry(a - 0.01, a - 0.01, T + 0.04, 32, 1, true, -Math.PI / 2, Math.PI);
  intra.rotateZ(Math.PI / 2);
  const intrados = new THREE.Mesh(intra, mat(blanco));
  intrados.position.set(0, u0, zs); arco.add(intrados);

  // Herrajes negros: dos alas en los pilares, viga horizontal y viga vertical (cruz)
  const zb = 5.5;                                                      // altura del centro de las alas
  [-1, 1].forEach(s => {                                               // ala trapezoidal pegada a cada pilar
    const yb = u0 + s * a;
    prismaX(-0.35, 0.35, [[yb, zb - 0.9], [yb, zb + 0.9], [yb - s * 1.0, zb + 0.45], [yb - s * 1.0, zb - 0.45]], negro);
  });
  box(arco, 0.5, a * 2 - 1.8, 0.4, 0, u0, zb + 0.35, negro);                                  // viga horizontal
  const zBellTop = zb + 0.3, zPostTop = zs + a - 0.1;
  box(arco, 0.5, 0.7, zPostTop - zBellTop, 0, u0, (zPostTop + zBellTop) / 2, negro);          // viga vertical
  box(arco, 0.9, 0.9, 0.9, 0, u0, zb + 0.35, negro);                                          // nudo de la cruz

  // Campana dorada (pequeña, como en las fotos: ~1.1 de alto)
  const k = 0.46;                                                      // escala de la campana
  const perfil = [[0.01, 2.4], [0.35, 2.4], [0.5, 2.1], [0.75, 1.3], [0.95, 0.6], [1.25, 0.15], [1.3, 0]]
    .map(p => new THREE.Vector2(p[0] * k, p[1] * k));
  const bg = new THREE.LatheGeometry(perfil, 24); bg.rotateX(Math.PI / 2);
  const campana = new THREE.Mesh(bg, new THREE.MeshPhongMaterial({ color: C(218, 170, 52), shininess: 90, specular: 0xffeeaa, side: THREE.DoubleSide }));
  campana.position.set(0, u0, zBellTop - 2.4 * k); campana.castShadow = true; arco.add(campana);
  const badajo = new THREE.Mesh(new THREE.SphereGeometry(0.14, 10, 8), new THREE.MeshPhongMaterial({ color: C(170, 126, 40) }));
  badajo.position.set(0, u0, zBellTop - 2.4 * k - 0.05); arco.add(badajo);

  etiqueta('Campanario', PX, PY, 28, '#a0644a');
})();
//----------------------------------------------------------------------------------------------------------------------

//======================================================================
//  CENTRO CAI
// =====================================================================
(function centroCAI() {
  // ---------- Parámetros ----------
  const CX = 440;                        // X del edificio CAI (izquierda/derecha en el mapa)
  const GIRO = -Math.PI / 2;             // el frente mira al norte (hacia el pasillo)
  const W = 46;                          // ANCHO del frente
  const L = 140;                          // LARGO (fondo) del edificio  ← antes 64
  const H = 34;                          // ALTO
  const Y_PASILLO = 420.5;               // orilla sur del pasillo de concreto
  const FRENTE_Y = 455;                  // Y donde queda el frente (no se mueve al alargar)
  const CY = FRENTE_Y + L / 2;           // el edificio crece hacia atrás (sur)

  // ---------- Colores y materiales ----------
  const crema = C(230, 222, 204), blanco = C(238, 237, 230), tan = C(186, 172, 130);
  const olivo = C(190, 182, 138), oscuro = C(48, 52, 60), azulCAI = '#1f4fb0';
  const vidrio = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(24, 30, 38), shininess: 80, specular: 0x778899 }));
  const borde = { edge: 0x8a8472, edgeOpacity: .3 };
  const marco = { edge: 0x14161a, edgeOpacity: .6, noShadow: true };
  const FUENTE = 'Poppins, system-ui, sans-serif';

  // números "al azar" repetibles
  let sem = 7;
  const rnd = () => { sem = (sem * 16807) % 2147483647; return sem / 2147483647; };

  // local del edificio (x = hacia el frente, y = derecha del frente) -> mapa
  const aMundo = (lx, ly) => [
    CX + lx * Math.cos(GIRO) - ly * Math.sin(GIRO),
    CY + lx * Math.sin(GIRO) + ly * Math.cos(GIRO)
  ];

  // ---------- Utilidades ----------
  // Plano con textura. dir = 1 mira a +x local (frente), dir = -1 mira a -x (parte trasera)
  function plano(parent, w, h, px, py, pz, dir, dibujar) {
    const cv = document.createElement('canvas');
    cv.width = 256; cv.height = Math.round(256 * h / w);
    const c0 = cv.getContext('2d');
    c0.translate(cv.width, 0); c0.scale(-1, 1);      // en este mundo el plano sale de espejo
    dibujar(c0, cv.width, cv.height);
    const tex = new THREE.CanvasTexture(cv);
    tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(w, h);
    const m4 = new THREE.Matrix4();
    if (dir > 0) m4.makeBasis(new THREE.Vector3(0, 1, 0), new THREE.Vector3(0, 0, 1), new THREE.Vector3(1, 0, 0));
    else         m4.makeBasis(new THREE.Vector3(0, -1, 0), new THREE.Vector3(0, 0, 1), new THREE.Vector3(-1, 0, 0));
    geo.applyMatrix4(m4);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({
      map: tex, transparent: true, depthWrite: false, side: THREE.DoubleSide }));
    m.position.set(px, py, pz);
    parent.add(m);
    return m;
  }
  // Parteluces de una ventana vertical (plano x = const)
  function reja(parent, x, y0, y1, z0, z1, nv, nh) {
    const s = [];
    for (let i = 0; i <= nv; i++) { const y = y0 + (y1 - y0) * i / nv; s.push(x, y, z0, x, y, z1); }
    for (let j = 0; j <= nh; j++) { const z = z0 + (z1 - z0) * j / nh; s.push(x, y0, z, x, y1, z); }
    lines(parent, s, 0x1a1d22, 0.9);
  }
  function puntosSensor(c, cw, ch) {            // los puntitos grises de los letreros
    c.fillStyle = '#9aa6bd';
    for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
      if (i + j < 3) continue;
      c.beginPath(); c.arc(cw - 14 - i * 12, 14 + j * 12, 3, 0, 7); c.fill();
      c.beginPath(); c.arc(14 + (3 - i) * 12, ch - 14 - j * 12, 3, 0, 7); c.fill();
    }
  }

  // =====================================================================
  //  1) EDIFICIO
  // =====================================================================
  const g = new THREE.Group();
  g.position.set(CX, CY, 0);
  g.rotation.z = GIRO;
  world.add(g);

  const XF = L / 2, XB = -L / 2;

  // Cuerpo y losa de azotea
  box(g, L, W, H, 0, 0, H / 2, crema, borde);
  box(g, L + 1.6, W + 1.6, 1.2, 0, 0, H + 0.6, blanco, borde);

  // ---------- FRENTE (foto "Centro CAI") ----------
  // Torre de cristal: pilares color arena + vidrio
  [-1, 1].forEach(s => box(g, 3.2, 2.4, 26, XF + 1.6, s * 6.2, 13, tan, borde));
  box(g, 0.6, 10, 18, XF + 0.3, 0, 12, vidrio, marco);                    // vidrio bajo
  reja(g, XF + 0.65, -5, 5, 3, 21, 4, 6);
  box(g, 0.6, 16, 9, XF + 2.3, 0, 25.5, vidrio, marco);                   // bloque de vidrio alto
  reja(g, XF + 2.65, -8, 8, 21, 30, 6, 3);
  [-1, 1].forEach(s => box(g, 4.4, 2, 9, XF + 2.2, s * 9, 25.5, tan, borde));
  box(g, 5, 20, 5.6, XF + 2.5, 0, 32.8, tan, borde);                      // remate que sobresale

  // Puerta y marquesina oscura
  box(g, 0.5, 6.6, 7.5, XF + 0.3, 0, 3.75, C(18, 20, 24), marco);
  const marq = box(g, 6, 14, 0.35, XF + 3.5, 0, 9.5, oscuro, { edge: 0x222222, edgeOpacity: .5 });
  marq.rotation.y = 0.3;
  [-1, 1].forEach(s => box(g, 0.25, 0.25, 9, XF + 5.6, s * 6.5, 4.6, oscuro, { noShadow: true }));

  // Dos ventanales grandes del piso alto
  [-1, 1].forEach(s => {
    box(g, 0.5, 8, 8, XF + 0.25, s * 14.2, 24.5, vidrio, marco);
    reja(g, XF + 0.55, s * 14.2 - 4, s * 14.2 + 4, 20.5, 28.5, 4, 3);
  });

  // Letreros "Centro" (izquierda) y "CAI" (derecha)
  box(g, 0.3, 4.2, 14.4, XF + 1.15, 21, 25, blanco, { edge: 0x9aa0aa, edgeOpacity: .7 });
  plano(g, 3.8, 14, XF + 1.35, 21, 25, 1, (c, cw, ch) => {
    c.fillStyle = '#f3f5f8'; c.fillRect(0, 0, cw, ch);
    puntosSensor(c, cw, ch);
    c.fillStyle = azulCAI;
    c.save(); c.translate(cw / 2, ch / 2); c.rotate(Math.PI / 2);
    c.font = '800 ' + (cw * 0.66) + 'px ' + FUENTE;
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.fillText('Centro', 0, 0);
    c.restore();
  });
  box(g, 0.3, 4.2, 11.4, XF + 1.15, -21, 25, blanco, { edge: 0x9aa0aa, edgeOpacity: .7 });
  plano(g, 3.8, 11, XF + 1.35, -21, 25, 1, (c, cw, ch) => {
    c.fillStyle = '#f3f5f8'; c.fillRect(0, 0, cw, ch);
    puntosSensor(c, cw, ch);
    c.fillStyle = azulCAI;
    c.font = '800 ' + (cw * 0.82) + 'px ' + FUENTE;
    c.textAlign = 'center'; c.textBaseline = 'middle';
    ['C', 'A', 'I'].forEach((t, i) => c.fillText(t, cw / 2, ch * (0.2 + i * 0.3)));
  });

  // ---------- LADOS LARGOS Y AZOTEA (foto lateral) ----------
  // Tres hileras de ventanas con pretiles blancos, columnas color arena,
  // losa blanca arriba, torres en las esquinas y techo de arco translúcido.
  const HILERAS = [[2, 9], [12, 19], [22, 27.5]];      // [z abajo, z arriba] de cada hilera
  const metal = C(150, 156, 162);
  function rejaY(parent, y, x0, x1, z0, z1, nv, nh) {    // parteluces en plano y = const
    const sg = [];
    for (let i = 0; i <= nv; i++) { const x = x0 + (x1 - x0) * i / nv; sg.push(x, y, z0, x, y, z1); }
    for (let j = 0; j <= nh; j++) { const z = z0 + (z1 - z0) * j / nh; sg.push(x0, y, z, x1, y, z); }
    lines(parent, sg, 0x1a1d22, 0.9);
  }
  [-1, 1].forEach(s => {
    const yw = s * W / 2;
    // pretiles blancos (zócalo y entre hileras)
    box(g, L - 6, 0.4, 2, 0, yw + s * 0.2, 1, blanco, { noShadow: true });
    [[9, 12], [19, 22]].forEach(([a, b]) =>
      box(g, L - 6, 0.4, b - a, 0, yw + s * 0.2, (a + b) / 2, blanco, { noShadow: true }));
    // ventanas oscuras con parteluces (2 vidrios por tramo)
    HILERAS.forEach(([a, b]) => {
      box(g, L - 8, 0.3, b - a, 0, yw + s * 0.3, (a + b) / 2, vidrio, marco);
      rejaY(g, yw + s * 0.5, -(L - 8) / 2, (L - 8) / 2, a, b, 16, 2);
    });
    // columnas color arena
    for (let i = 0; i < 9; i++) {
      const x = XB + 6 + i * (L - 12) / 8;
      box(g, 2.4, 2.8, 27.5, x, yw + s * 1.4, 13.75, olivo, { edge: 0x6f684a, edgeOpacity: .4 });
    }
    // losa blanca que sobresale
    box(g, L - 4, 4.6, 6.5, 0, yw + s * 2.3, 30.75, blanco, borde);
    // barandal metálico al pie del edificio
    const yr = yw + s * 6.5;
    box(g, L - 6, 0.25, 0.25, 0, yr, 3.0, metal, { noShadow: true });
    box(g, L - 6, 0.25, 0.25, 0, yr, 1.6, metal, { noShadow: true });
    for (let x = XB + 4; x <= XF - 4 + 0.01; x += 5) box(g, 0.3, 0.3, 3.2, x, yr, 1.6, metal, { noShadow: true });
  });

  // Torres blancas en las esquinas (las de adelante llevan los letreros)
  [-1, 1].forEach(s => {
    box(g, 6, 4.8, H + 4.5, XF - 2, s * (W / 2 - 2.4), (H + 4.5) / 2, blanco, borde);
    box(g, 6, 4.8, H + 5.5, XB + 2.7, s * (W / 2 - 2.4), (H + 5.5) / 2, blanco, borde);
    // ventanita en la cara lateral de la torre
    box(g, 2.6, 0.3, 1.8, XB + 2.7, s * (W / 2 + 0.1), H + 2.5, vidrio, marco);
  });

  // Techo de arco translúcido a lo largo de la azotea
  (function arcoAzotea() {
    const x0 = XB + 10, x1 = XF - 10, wv = 15, hv = 3.6, zv = H + 1.2, N = 14, arc = [];
    for (let i = 0; i <= N; i++) {
      const y = -wv + 2 * wv * i / N;
      arc.push([y, zv + hv * (1 - (y / wv) * (y / wv))]);
    }
    const va = arc.map(p => [x0, p[0], p[1]]), vb = arc.map(p => [x1, p[0], p[1]]);
    const arco = new THREE.Mesh(strip(va, vb, false), new THREE.MeshPhongMaterial({
      color: C(128, 110, 84), shininess: 60, specular: 0x998877, side: THREE.DoubleSide }));
    arco.castShadow = true;
    g.add(arco);
    const rb = [];
    for (let x = x0; x <= x1 + 0.01; x += 6)
      for (let i = 0; i < N; i++) rb.push(x, arc[i][0], arc[i][1] + 0.05, x, arc[i + 1][0], arc[i + 1][1] + 0.05);
    for (let i = 0; i <= N; i += 2) rb.push(x0, arc[i][0], arc[i][1] + 0.06, x1, arc[i][0], arc[i][1] + 0.06);
    lines(g, rb, 0xd8caa4, 0.8);
    [-1, 1].forEach(s => box(g, x1 - x0, 0.6, 1.2, (x0 + x1) / 2, s * wv, zv + 0.6, blanco, { noShadow: true }));
  })();

  // Poste con lámpara solar junto al lado este (como en la foto)
  (function posteSolar() {
    const px = XF - 15, py = W / 2 + 9;
    box(g, 0.5, 0.5, 18, px, py, 9, C(235, 236, 232));
    const pn = box(g, 3.2, 1.6, 0.2, px, py, 18.4, C(40, 50, 90), { edge: 0xc8ccd4, edgeOpacity: .8 });
    pn.rotation.y = -0.25;
  })();

  // ---------- PARTE TRASERA (foto de los tres logos) ----------
  // Columna central: placa del Gobierno, ventana con logo TESJo y ventanales abajo
  box(g, 4, 11, 31, XB - 2, 0, 15.5, blanco, borde);                        // columna (z 0..31)
  box(g, 4.6, 11.6, 3.6, XB - 2.3, 0, 32.8, C(214, 212, 204), borde);        // placa de piedra
  box(g, 4.4, 11.4, 2.4, XB - 2.2, 0, 20.7, C(222, 220, 212), borde);        // franja de concreto
  box(g, 0.4, 9, 8.6, XB - 4.1, 0, 26.6, vidrio, marco);                     // ventana del logo
  reja(g, XB - 4.35, -4.5, 4.5, 22.3, 30.9, 5, 3);
  box(g, 0.4, 9, 15.5, XB - 4.1, 0, 11.2, vidrio, marco);                    // ventanales de abajo
  reja(g, XB - 4.35, -4.5, 4.5, 3.5, 18.95, 5, 4);
  box(g, 0.4, 7, 3, XB - 4.1, 0, 1.6, C(14, 16, 20), marco);                 // acceso oscuro

  // Igual que plano(), pero con textura de 1024 px para que los logos se vean nítidos
  function planoHD(parent, w, h, px, py, pz, dir, dibujar, res) {
    const cw = res || 1024, ch = Math.round(cw * h / w);
    const cv = document.createElement('canvas');
    cv.width = cw; cv.height = ch;
    const c = cv.getContext('2d');
    c.translate(cw, 0); c.scale(-1, 1);            // en este mundo el plano sale de espejo
    dibujar(c, cw, ch);
    const tex = new THREE.CanvasTexture(cv);
    tex.anisotropy = 8;
    const geo = new THREE.PlaneGeometry(w, h);
    const m4 = new THREE.Matrix4();
    if (dir > 0) m4.makeBasis(new THREE.Vector3(0, 1, 0), new THREE.Vector3(0, 0, 1), new THREE.Vector3(1, 0, 0));
    else         m4.makeBasis(new THREE.Vector3(0, -1, 0), new THREE.Vector3(0, 0, 1), new THREE.Vector3(-1, 0, 0));
    geo.applyMatrix4(m4);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({
      map: tex, transparent: true, depthWrite: false, side: THREE.DoubleSide }));
    m.position.set(px, py, pz);
    parent.add(m);
    return m;
  }

  // ---------------------------------------------------------------------
  //  1) ESCUDO NACIONAL con "ESTADOS UNIDOS MEXICANOS" (oro envejecido)
  // ---------------------------------------------------------------------
  function dibujaEscudo(c, S, H) {
    const cx = S / 2, cy = H * 0.5;
    const claro = '#ecca86', oro = '#d3a456', osc = '#8a561f', rust = '#b2652a';
    c.lineJoin = 'round'; c.lineCap = 'round';

    const lg = (x0, y0, x1, y1) => {
      const q = c.createLinearGradient(x0, y0, x1, y1);
      q.addColorStop(0, claro); q.addColorStop(0.5, oro); q.addColorStop(1, rust);
      return q;
    };
    const trazo = ancho => { c.lineWidth = S * ancho; c.strokeStyle = osc; c.stroke(); };

    // pluma con nervadura central
    const pluma = (x, y, ang, len, w) => {
      c.save(); c.translate(x, y); c.rotate(ang);
      c.beginPath(); c.moveTo(0, 0);
      c.bezierCurveTo(len * 0.25, -w, len * 0.8, -w * 0.9, len, 0);
      c.bezierCurveTo(len * 0.8, w * 0.9, len * 0.25, w, 0, 0);
      c.closePath();
      c.fillStyle = lg(0, -w, len, w); c.fill(); trazo(0.004);
      c.beginPath(); c.moveTo(len * 0.12, 0); c.lineTo(len * 0.86, 0); trazo(0.003);
      c.restore();
    };
    // hoja (redonda = encino, puntiaguda = laurel)
    const hoja = (x, y, ang, len, w, redonda) => {
      c.save(); c.translate(x, y); c.rotate(ang);
      c.beginPath(); c.moveTo(0, 0);
      if (redonda) {
        c.bezierCurveTo(len * 0.2, -w * 1.4, len * 0.8, -w * 1.4, len, 0);
        c.bezierCurveTo(len * 0.8, w * 1.4, len * 0.2, w * 1.4, 0, 0);
      } else {
        c.quadraticCurveTo(len * 0.5, -w, len, 0);
        c.quadraticCurveTo(len * 0.5, w, 0, 0);
      }
      c.closePath();
      c.fillStyle = lg(0, -w, len, w); c.fill(); trazo(0.003);
      c.restore();
    };

    // --- título en arco ---
    const txt = 'ESTADOS UNIDOS MEXICANOS', R = S * 0.45;
    c.font = '800 ' + (S * 0.056) + 'px Georgia, "Times New Roman", serif';
    c.textAlign = 'center'; c.textBaseline = 'middle';
    for (let i = 0; i < txt.length; i++) {
      const a = Math.PI * (1.06 + 0.88 * i / (txt.length - 1));
      c.save();
      c.translate(cx + Math.cos(a) * R, cy + Math.sin(a) * R);
      c.rotate(a + Math.PI / 2);
      c.lineWidth = S * 0.006; c.strokeStyle = osc; c.strokeText(txt[i], 0, 0);
      c.fillStyle = '#dbb066'; c.fillText(txt[i], 0, 0);
      c.restore();
    }

    // --- alas abiertas (3 capas de plumas) ---
    [[0.30, 0.038, 8, -1.45, 0.16], [0.22, 0.036, 7, -1.30, 0.15], [0.13, 0.032, 6, -1.10, 0.14]]
      .forEach(([len, w, n, a0, da]) => {
        [-1, 1].forEach(s => {
          const x = cx + s * S * 0.075, y = cy - S * 0.07;
          for (let k = 0; k < n; k++) {
            let a = a0 + k * da;
            if (s < 0) a = Math.PI - a;
            pluma(x, y, a, S * len, S * w);
          }
        });
      });

    // --- cola ---
    for (let k = 0; k < 5; k++) pluma(cx + S * 0.01, cy + S * 0.12, Math.PI / 2 + (k - 2) * 0.17, S * 0.2, S * 0.03);

    // --- cuerpo y plumaje del pecho ---
    c.beginPath(); c.ellipse(cx, cy + S * 0.02, S * 0.085, S * 0.15, 0.1, 0, 7);
    c.fillStyle = lg(cx - S * 0.1, cy - S * 0.1, cx + S * 0.1, cy + S * 0.15); c.fill(); trazo(0.005);
    for (let r = 0; r < 6; r++) for (let k = -2; k <= 2; k++) {
      const x = cx + k * S * 0.03 + (r % 2) * S * 0.015, y = cy - S * 0.05 + r * S * 0.032;
      const q = Math.pow((x - cx) / (S * 0.085), 2) + Math.pow((y - (cy + S * 0.02)) / (S * 0.15), 2);
      if (q > 0.7) continue;
      c.beginPath(); c.arc(x, y, S * 0.017, 0.1, Math.PI - 0.1); trazo(0.003);
    }

    // --- cabeza, cresta, pico y ojo ---
    for (let k = 0; k < 4; k++) pluma(cx - S * 0.02, cy - S * 0.18, -0.2 + k * 0.28, S * 0.06, S * 0.012);
    c.beginPath(); c.ellipse(cx - S * 0.05, cy - S * 0.16, S * 0.05, S * 0.045, -0.2, 0, 7);
    c.fillStyle = lg(cx - S * 0.1, cy - S * 0.2, cx, cy - S * 0.12); c.fill(); trazo(0.005);
    c.beginPath(); c.moveTo(cx - S * 0.085, cy - S * 0.18);
    c.quadraticCurveTo(cx - S * 0.155, cy - S * 0.17, cx - S * 0.16, cy - S * 0.12);
    c.quadraticCurveTo(cx - S * 0.13, cy - S * 0.14, cx - S * 0.09, cy - S * 0.13);
    c.closePath(); c.fillStyle = lg(cx - S * 0.16, cy - S * 0.18, cx - S * 0.09, cy - S * 0.12); c.fill(); trazo(0.005);
    c.fillStyle = osc; c.beginPath(); c.arc(cx - S * 0.062, cy - S * 0.172, S * 0.008, 0, 7); c.fill();

    // --- serpiente en el pico ---
    const serp = () => {
      c.beginPath(); c.moveTo(cx - S * 0.15, cy - S * 0.125);
      c.bezierCurveTo(cx - S * 0.24, cy - S * 0.1, cx - S * 0.18, cy - S * 0.03, cx - S * 0.25, cy + S * 0.0);
      c.bezierCurveTo(cx - S * 0.31, cy + S * 0.03, cx - S * 0.2, cy + S * 0.09, cx - S * 0.24, cy + S * 0.13);
    };
    serp(); c.lineWidth = S * 0.02; c.strokeStyle = osc; c.stroke();
    serp(); c.lineWidth = S * 0.013; c.strokeStyle = oro; c.stroke();

    // --- garras ---
    [-0.05, 0.035].forEach(dx => {
      c.beginPath(); c.ellipse(cx + dx * S, cy + S * 0.19, S * 0.03, S * 0.014, 0.4, 0, 7);
      c.fillStyle = lg(0, cy + S * 0.17, 0, cy + S * 0.21); c.fill(); trazo(0.004);
    });

    // --- nopal con tunas ---
    [[-0.03, 0.245, 0.07, 0.045, -0.2], [0.07, 0.225, 0.05, 0.034, 0.5], [-0.12, 0.215, 0.05, 0.034, -0.6]]
      .forEach(([dx, dy, rx, ry, rot]) => {
        c.beginPath(); c.ellipse(cx + dx * S, cy + dy * S, rx * S, ry * S, rot, 0, 7);
        c.fillStyle = lg(cx, cy + S * 0.2, cx, cy + S * 0.3); c.fill(); trazo(0.004);
        for (let i = 0; i < 5; i++) {
          c.fillStyle = osc; c.beginPath();
          c.arc(cx + dx * S + (i - 2) * S * 0.014, cy + dy * S + ((i * 7) % 3 - 1) * S * 0.01, S * 0.003, 0, 7); c.fill();
        }
      });
    [[-0.16, 0.2], [0.125, 0.195], [0.02, 0.205]].forEach(([dx, dy]) => {
      c.beginPath(); c.arc(cx + dx * S, cy + dy * S, S * 0.017, 0, 7);
      c.fillStyle = rust; c.fill(); trazo(0.004);
    });

    // --- ramas: encino (izq.) y laurel (der.) ---
    const R2 = S * 0.31, y0 = cy + S * 0.02;
    [-1, 1].forEach(s => {
      c.beginPath();
      for (let i = 0; i <= 20; i++) {
        const u = 0.15 + 1.45 * i / 20;
        const x = cx + s * R2 * Math.sin(u), y = y0 + R2 * Math.cos(u);
        if (i) c.lineTo(x, y); else c.moveTo(x, y);
      }
      trazo(0.008);
      for (let i = 1; i <= 12; i++) {
        const u = 0.2 + 1.35 * i / 12;
        const x = cx + s * R2 * Math.sin(u), y = y0 + R2 * Math.cos(u);
        const tg = Math.atan2(-Math.sin(u), s * Math.cos(u));
        [1, -1].forEach(d => hoja(x, y, tg + d * 0.85, S * 0.055, S * 0.017, s < 0));
        if (s < 0 && (i === 4 || i === 8 || i === 11)) {            // bellotas del encino
          c.beginPath(); c.arc(x - S * 0.01, y + S * 0.012, S * 0.011, 0, 7);
          c.fillStyle = rust; c.fill(); trazo(0.003);
        }
      }
    });

    // --- listón abajo ---
    const lx = cx, ly = y0 + R2 * Math.cos(0.15) + S * 0.015;
    [-1, 1].forEach(s => {
      c.beginPath(); c.moveTo(lx, ly);
      c.quadraticCurveTo(lx + s * S * 0.06, ly + S * 0.045, lx + s * S * 0.12, ly + S * 0.02);
      c.lineTo(lx + s * S * 0.1, ly + S * 0.045);
      c.quadraticCurveTo(lx + s * S * 0.05, ly + S * 0.075, lx, ly + S * 0.02);
      c.closePath(); c.fillStyle = lg(lx, ly, lx + s * S * 0.1, ly); c.fill(); trazo(0.003);
    });
    c.beginPath(); c.ellipse(lx, ly + S * 0.012, S * 0.02, S * 0.015, 0, 0, 7);
    c.fillStyle = oro; c.fill(); trazo(0.003);

    // --- manchas de desgaste (solo sobre lo ya dibujado) ---
    c.globalCompositeOperation = 'source-atop';
    let sd = 5;
    const rnd = () => (sd = (sd * 16807) % 2147483647) / 2147483647;
    for (let i = 0; i < 45; i++) {
      const x = cx + (rnd() - 0.5) * S * 0.85, y = cy + (rnd() - 0.45) * S * 0.85, rr = S * (0.02 + rnd() * 0.05);
      const gr = c.createRadialGradient(x, y, 0, x, y, rr);
      gr.addColorStop(0, 'rgba(150,80,30,.28)'); gr.addColorStop(1, 'rgba(150,80,30,0)');
      c.fillStyle = gr; c.fillRect(x - rr, y - rr, rr * 2, rr * 2);
    }
    c.globalCompositeOperation = 'source-over';
  }

  // ---------------------------------------------------------------------
  //  2) GOBIERNO DEL ESTADO DE MÉXICO (placa de piedra con relieve)
  // ---------------------------------------------------------------------
  function dibujaGobierno(c, W, H) {
    const fondo = c.createLinearGradient(0, 0, 0, H);
    fondo.addColorStop(0, '#e6e4dc'); fondo.addColorStop(1, '#cfcdc4');
    c.fillStyle = fondo; c.fillRect(0, 0, W, H);
    c.strokeStyle = '#b6b4aa'; c.lineWidth = H * 0.03;
    c.strokeRect(H * 0.05, H * 0.05, W - H * 0.1, H - H * 0.1);
    let sd = 3;
    const rnd = () => (sd = (sd * 16807) % 2147483647) / 2147483647;
    for (let i = 0; i < 1800; i++) {                       // granulado de la piedra
      c.fillStyle = 'rgba(110,108,100,' + (0.05 + rnd() * 0.12) + ')';
      c.fillRect(rnd() * W, rnd() * H, 2, 2);
    }
    // relieve: luz arriba-izquierda, sombra abajo-derecha
    const relieve = dibuja => {
      c.save(); c.translate(-H * 0.012, -H * 0.012);
      c.fillStyle = c.strokeStyle = 'rgba(255,255,255,.95)'; dibuja(); c.restore();
      c.save(); c.translate(H * 0.015, H * 0.015);
      c.fillStyle = c.strokeStyle = 'rgba(80,78,70,.55)'; dibuja(); c.restore();
      c.fillStyle = c.strokeStyle = '#908e86'; dibuja();
    };
    const sx = W * 0.1, sy = H * 0.5, a = H * 0.36;
    relieve(() => {                                       // escudo
      c.beginPath();
      c.moveTo(sx - a * 0.8, sy - a * 0.9); c.lineTo(sx + a * 0.8, sy - a * 0.9);
      c.lineTo(sx + a * 0.8, sy + a * 0.1);
      c.quadraticCurveTo(sx + a * 0.8, sy + a * 0.8, sx, sy + a * 1.0);
      c.quadraticCurveTo(sx - a * 0.8, sy + a * 0.8, sx - a * 0.8, sy + a * 0.1);
      c.closePath(); c.fill();
    });
    // grabados dentro del escudo
    c.strokeStyle = '#dedcd4'; c.lineWidth = H * 0.022;
    c.beginPath(); c.moveTo(sx - a * 0.8, sy - a * 0.05); c.lineTo(sx + a * 0.8, sy - a * 0.05);
    c.moveTo(sx, sy - a * 0.05); c.lineTo(sx, sy + a * 1.0); c.stroke();
    c.beginPath(); c.arc(sx, sy - a * 0.5, a * 0.22, 0, 7); c.stroke();
    for (let i = 0; i < 8; i++) {                         // rayos del sol
      const t = i * Math.PI / 4;
      c.beginPath(); c.moveTo(sx + Math.cos(t) * a * 0.3, sy - a * 0.5 + Math.sin(t) * a * 0.3);
      c.lineTo(sx + Math.cos(t) * a * 0.46, sy - a * 0.5 + Math.sin(t) * a * 0.46); c.stroke();
    }
    c.beginPath(); c.moveTo(sx - a * 0.6, sy + a * 0.35);
    c.quadraticCurveTo(sx - a * 0.3, sy + a * 0.2, sx, sy + a * 0.35);
    c.quadraticCurveTo(sx + a * 0.3, sy + a * 0.5, sx + a * 0.6, sy + a * 0.35); c.stroke();

    // texto con relieve
    [['GOBIERNO DEL', 0.34], ['ESTADO DE MÉXICO', 0.7]].forEach(([t, f]) => {
      let tam = H * 0.3;
      c.font = '700 ' + tam + 'px ' + FUENTE;
      const mw = c.measureText(t).width, maxw = W * 0.66;
      if (mw > maxw) tam *= maxw / mw;
      relieve(() => {
        c.font = '700 ' + tam + 'px ' + FUENTE;
        c.textAlign = 'left'; c.textBaseline = 'middle';
        c.fillText(t, W * 0.22, H * f);
      });
    });
  }

  // ---------------------------------------------------------------------
  //  3) TESJo (engrane, figura azul y nombre completo)
  // ---------------------------------------------------------------------
  function dibujaTESJo(c, W, H) {
    const cx = W / 2, cy = H * 0.3, R = W * 0.27;
    const metal = c.createLinearGradient(cx - R, cy - R, cx + R, cy + R);
    metal.addColorStop(0, '#f6f8fb'); metal.addColorStop(0.5, '#c3cad6'); metal.addColorStop(1, '#8d97a8');
    c.fillStyle = metal; c.strokeStyle = '#6b7486'; c.lineWidth = W * 0.006; c.lineJoin = 'round';
    for (let i = 0; i < 14; i++) {                         // dientes del engrane
      const a = i * 2 * Math.PI / 14;
      c.save(); c.translate(cx + Math.cos(a) * R * 1.04, cy + Math.sin(a) * R * 1.04); c.rotate(a);
      c.fillRect(-R * 0.14, -R * 0.13, R * 0.3, R * 0.26);
      c.strokeRect(-R * 0.14, -R * 0.13, R * 0.3, R * 0.26);
      c.restore();
    }
    c.beginPath(); c.arc(cx, cy, R, 0, 7); c.fill(); c.stroke();
    c.fillStyle = '#14306f'; c.beginPath(); c.arc(cx, cy, R * 0.74, 0, 7); c.fill();

    // libro abierto
    c.fillStyle = '#f2f5fb';
    [-1, 1].forEach(s => {
      c.beginPath(); c.moveTo(cx, cy + R * 0.38);
      c.quadraticCurveTo(cx + s * R * 0.3, cy + R * 0.15, cx + s * R * 0.58, cy + R * 0.3);
      c.lineTo(cx + s * R * 0.58, cy - R * 0.02);
      c.quadraticCurveTo(cx + s * R * 0.3, cy - R * 0.12, cx, cy + R * 0.1);
      c.closePath(); c.fill();
    });
    // llama
    c.fillStyle = '#6fb3ff';
    c.beginPath(); c.moveTo(cx, cy - R * 0.52);
    c.quadraticCurveTo(cx + R * 0.24, cy - R * 0.2, cx, cy + R * 0.02);
    c.quadraticCurveTo(cx - R * 0.24, cy - R * 0.2, cx, cy - R * 0.52); c.fill();

    // nombre
    c.textAlign = 'center'; c.textBaseline = 'middle'; c.lineJoin = 'round';
    c.font = '800 ' + (W * 0.26) + 'px ' + FUENTE;
    c.lineWidth = W * 0.03; c.strokeStyle = '#ffffff'; c.strokeText('TESJo', cx, H * 0.68);
    c.fillStyle = '#2b6fe0'; c.fillText('TESJo', cx, H * 0.68);
    c.fillStyle = '#e6ebf5'; c.font = '600 ' + (W * 0.042) + 'px ' + FUENTE;
    c.fillText('TECNOLÓGICO DE ESTUDIOS', cx, H * 0.79);
    c.fillText('SUPERIORES DE JOCOTITLÁN', cx, H * 0.84);
  }

  // ---------------------------------------------------------------------
  //  4) BANDERA: taegeuk rojo y azul con trigramas dorados
  // ---------------------------------------------------------------------
  function dibujaBandera(c, W, H) {
    const cx = W / 2, cy = H / 2, R = W * 0.2;
    // sombra del disco sobre la pared
    c.save();
    c.shadowColor = 'rgba(30,30,40,.45)'; c.shadowBlur = W * 0.03;
    c.shadowOffsetX = W * 0.012; c.shadowOffsetY = W * 0.02;
    c.fillStyle = '#b81d2c'; c.beginPath(); c.arc(cx, cy, R, 0, 7); c.fill();
    c.restore();

    c.save(); c.translate(cx, cy); c.rotate(-0.25);
    const rojo = c.createLinearGradient(0, -R, 0, 0);
    rojo.addColorStop(0, '#dc3441'); rojo.addColorStop(1, '#a81a27');
    const azul = c.createLinearGradient(0, 0, 0, R);
    azul.addColorStop(0, '#4a74c0'); azul.addColorStop(1, '#bccfee');
    c.fillStyle = rojo; c.beginPath(); c.arc(0, 0, R, Math.PI, 0); c.fill();
    c.fillStyle = azul; c.beginPath(); c.arc(0, 0, R, 0, Math.PI); c.fill();
    c.fillStyle = rojo; c.beginPath(); c.arc(-R / 2, 0, R / 2, 0, 7); c.fill();
    c.fillStyle = azul; c.beginPath(); c.arc(R / 2, 0, R / 2, 0, 7); c.fill();
    c.restore();

    // trigramas con volumen: ☰ arriba-izq., ☵ arriba-der., ☲ abajo-izq., ☷ abajo-der.
    const L = W * 0.17, T = W * 0.034;
    const barra = partida => {
      const seg = (x0, w) => {
        c.fillStyle = 'rgba(0,0,0,.25)'; c.fillRect(x0 + T * 0.3, -T / 2 + T * 0.4, w, T);
        c.fillStyle = '#d9b77e'; c.fillRect(x0, -T / 2, w, T);
        c.fillStyle = '#f0d9a8'; c.fillRect(x0, -T / 2, w, T * 0.3);
        c.strokeStyle = '#7a5a2e'; c.lineWidth = W * 0.0025; c.strokeRect(x0, -T / 2, w, T);
      };
      if (partida) { seg(-L / 2, L * 0.43); seg(L * 0.07, L * 0.43); } else seg(-L / 2, L);
    };
    [[225, [0, 0, 0]], [315, [1, 0, 1]], [135, [0, 1, 0]], [45, [1, 1, 1]]].forEach(([deg, patron]) => {
      const an = deg * Math.PI / 180, d = W * 0.4;
      c.save(); c.translate(cx + Math.cos(an) * d, cy + Math.sin(an) * d); c.rotate(an + Math.PI / 2);
      patron.forEach((p, k) => { c.save(); c.translate(0, (k - 1) * W * 0.058); barra(!!p); c.restore(); });
      c.restore();
    });
  }

  // ---------------------------------------------------------------------
  //  Colocación en la parte trasera (mismas posiciones de antes)
  // ---------------------------------------------------------------------
  planoHD(g, 11, 3.6, XB - 4.65, 0, 32.8, -1, dibujaGobierno);      // placa sobre la columna
  planoHD(g, 5.6, 7, XB - 4.4, 0, 26.6, -1, dibujaTESJo);           // ventana central
  planoHD(g, 9.4, 9.8, XB - 0.15, -13.5, 21, -1, dibujaEscudo);     // izquierda vista desde atrás
  planoHD(g, 9, 9, XB - 0.15, 13.5, 21, -1, dibujaBandera);         // derecha vista desde atrás


  // ---------- Plaza de adoquín al frente, unida al pasillo ----------
  const X1P = XF + (CY - L / 2 - Y_PASILLO);          // llega justo al pasillo
  const lonP = X1P - XF, anchoP = 52;
  (function plaza() {
    const cv = document.createElement('canvas');
    cv.width = cv.height = 128;
    const c = cv.getContext('2d');
    c.fillStyle = 'rgb(112,100,96)'; c.fillRect(0, 0, 128, 128);
    for (let r = 0; r < 16; r++) for (let q = -1; q < 8; q++) {
      const t = 0.5 + Math.random() * 0.5, x = q * 16 + (r % 2) * 8;
      c.fillStyle = 'rgb(' + Math.round(150 * t + 40) + ',' + Math.round(98 * t + 36) + ',' + Math.round(88 * t + 32) + ')';
      c.fillRect(x + 1, r * 8 + 1, 14, 6);
    }
    const tex = new THREE.CanvasTexture(cv);
    tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
    tex.repeat.set(lonP / 12, anchoP / 12);
    tex.anisotropy = 4;
    const m = new THREE.Mesh(new THREE.PlaneGeometry(lonP, anchoP),
      new THREE.MeshLambertMaterial({ map: tex, side: THREE.DoubleSide }));
    m.position.set(XF + lonP / 2, 0, 0.6);
    m.receiveShadow = true;
    g.add(m);
    // base bajo el adoquín
    box(g, lonP, anchoP, 0.5, XF + lonP / 2, 0, 0.25, C(150, 148, 140), { noShadow: true });
    // guarnición amarilla del lado del pasillo, con paso al centro
    [-1, 1].forEach(s => box(g, 1.2, 19, 0.9, X1P - 0.6, s * 16.5, 0.45, cAmarillo));
    // unión de concreto con el pasillo
    box(g, 4, 14, 0.8, X1P - 1.6, 0, 0.4, C(184, 183, 176), { noShadow: true });
  })();

  // Cipreses y arbustos al frente (como en la foto)
  [[XF + 8, 6], [XF + 6, -21], [XF + 6, 24]].forEach(p => {
    const q = aMundo(p[0], p[1]);
    cipres(q[0], q[1], 0.6, 1.15);
  });
  [[XF + 3, -12], [XF + 3, 12], [XF + 3, -3.5], [XF + 3, 3.5], [XF + 12, -16]].forEach(p => {
    const q = aMundo(p[0], p[1]);
    arbusto(q[0], q[1], 0.6);
  });
  [[XF + 22, -24], [XF + 22, 24]].forEach(p => {
    const q = aMundo(p[0], p[1]);
    lampara(q[0], q[1], 0.6, 16);
  });

  etiqueta('Centro CAI', CX, CY, H + 22, '#2a58b8');
})();

// =====================================================================
//  BOSQUECITO CERCA DEL CAI
// =====================================================================
(function bosque() {
  const BOSQUE = { x0: 370, x1: 400, y0: 440, y1: 580 };

  // números "al azar" repetibles
  let sem = 7;
  const rnd = () => { sem = (sem * 16807) % 2147483647; return sem / 2147483647; };

  const mg = 4, sep = 8, pts = [];
  for (let i = 0; i < 500 && pts.length < 30; i++) {
    const x = BOSQUE.x0 + mg + rnd() * (BOSQUE.x1 - BOSQUE.x0 - mg * 2);
    const y = BOSQUE.y0 + mg + rnd() * (BOSQUE.y1 - BOSQUE.y0 - mg * 2);
    if (pts.every(q => Math.hypot(q[0] - x, q[1] - y) > sep)) pts.push([x, y]);
  }
  pts.forEach((q, k) => {
    if (k % 5 === 0) cipres(q[0], q[1], 0, 1 + rnd() * 0.4);
    else arbol(q[0], q[1], 3.4 + rnd() * 1.6, [0, 2, 3][k % 3] + 4 * k);   // pinos
  });
  etiqueta('Bosque', (BOSQUE.x0 + BOSQUE.x1) / 2, (BOSQUE.y0 + BOSQUE.y1) / 2, 30, '#3f8a46');
})();
//---------------------------------------------------------------------------------------------------------------------
// =====================================================================
//  ESTACIONAMIENTO
// =====================================================================
try {
(function estacionamiento() {
  const GRUPOS_PARK = 2;
  const PARK_CX = 335;
  const PARK_ANCHO = 6 + GRUPOS_PARK * 10.4 + (GRUPOS_PARK - 1) * 8;
  const Y_NORTE = 420.5;
  const PARK = { x0: PARK_CX - PARK_ANCHO / 2, x1: PARK_CX + PARK_ANCHO / 2 };

  const R_EXT = 15.1;
  const Y_FALLA = 678;

  const cAsf = C(76, 78, 86);

  const ruta = (typeof rutaCarreteraOeste !== 'undefined') ? rutaCarreteraOeste : [];
  function bordeNorte(d) {
    const out = [];
    for (let i = 0; i < ruta.length; i++) {
      const p = ruta[i];
      if (p[0] < PARK.x0 - 40 || p[0] > PARK.x1 + 40 || p[1] < 560) continue;
      const n = normalEn(ruta, i), s = n[1] < 0 ? 1 : -1;
      out.push([p[0] + n[0] * s * d, p[1] + n[1] * s * d]);
    }
    return out;
  }
  function yEn(linea, x, falla) {
    for (let i = 1; i < linea.length; i++) {
      const a = linea[i - 1], b = linea[i];
      if (a[0] !== b[0] && (a[0] - x) * (b[0] - x) <= 0) return a[1] + (b[1] - a[1]) * (x - a[0]) / (b[0] - a[0]);
    }
    return falla;
  }
  const lineaExt = bordeNorte(R_EXT);
  const ySur = x => yEn(lineaExt, x, Y_FALLA);
  const ySur0 = ySur(PARK.x0), ySur1 = ySur(PARK.x1);

  const pcx = (PARK.x0 + PARK.x1) / 2, pcy = (Y_NORTE + (ySur0 + ySur1) / 2) / 2;

  const forma = new THREE.Shape([
    new THREE.Vector2(PARK.x0, Y_NORTE),
    new THREE.Vector2(PARK.x1, Y_NORTE),
    new THREE.Vector2(PARK.x1, ySur1 + 0.6),
    new THREE.Vector2(PARK.x0, ySur0 + 0.6)
  ]);
  const suelo = new THREE.Mesh(new THREE.ShapeGeometry(forma),
    new THREE.MeshLambertMaterial({ color: cAsf, side: THREE.DoubleSide }));
  suelo.position.z = 0.4;
  suelo.receiveShadow = true;
  world.add(suelo);

  [[PARK.x0 - 0.6, ySur0], [PARK.x1 + 0.6, ySur1]].forEach(([x, ys]) => {
    const largo = ys + 0.6 - Y_NORTE;
    box(world, 1.2, largo, 0.9, x, Y_NORTE + largo / 2, 0.45, cAmarillo);
  });

  addStrip(world,
    [[PARK.x0, Y_NORTE, 1.0], [PARK.x0, Y_NORTE + 3.5, 0.42]],
    [[PARK.x1, Y_NORTE, 1.0], [PARK.x1, Y_NORTE + 3.5, 0.42]], cAsf, false);

  const PERFIL_ENTRADA = [[R_EXT, 0.42], [R_EXT - 2.5, 1.12], [10.6, 1.12], [7.6, 0.3]];
  const colEntrada = x => PERFIL_ENTRADA.map(([d, z]) =>
    [x, yEn(d === R_EXT ? lineaExt : bordeNorte(d), x, Y_FALLA + (R_EXT - d)), z]);
  addStrip(world, colEntrada(PARK.x0), colEntrada(PARK.x1), cAsf, false);

  const SD = 5.2, SW = 2.6, AISLE = 8;
  const filas = [], pasillos = [];
  let xx = PARK.x0 + 3;
  for (let b = 0; b < GRUPOS_PARK; b++) {
    filas.push({ x0: xx, x1: xx + SD, dir: Math.PI }); xx += SD;
    filas.push({ x0: xx, x1: xx + SD, dir: 0 });       xx += SD;
    if (b < GRUPOS_PARK - 1) { pasillos.push([xx, xx + AISLE]); xx += AISLE; }
  }

  const ys0 = Y_NORTE + 5.5;
  const yFin = Math.min(ySur0, ySur1) - 9;
  const nS = Math.max(1, Math.floor((yFin - ys0) / SW));

  const rayas = [];
  filas.forEach(f => {
    for (let k = 0; k <= nS; k++) rayas.push(f.x0, ys0 + k * SW, 0.45, f.x1, ys0 + k * SW, 0.45);
  });
  lines(world, rayas, 0xffffff, 0.9);

  const dis = [];
  pasillos.forEach(([a0, a1]) => {
    const x = (a0 + a1) / 2;
    for (let y = ys0; y < ys0 + nS * SW - 3; y += 6) dis.push(x, y, 0.45, x, y + 3, 0.45);
  });
  lines(world, dis, 0xffffff, 0.8);

  filas.filter((f, i) => i % 2 === 0).map(f => f.x1).forEach(x => {
    for (let k = 10; k < nS; k += 16) lampara(x, ys0 + k * SW, 0.4, 10);
  });

  etiqueta('Estacionamiento', pcx, pcy, 24, '#6b7280');
})();
} catch (e) { console.error('Error en el bloque estacionamiento:', e); }

// =====================================================================
//  EDIFICIO ARQUITECTURA (réplica del diseño del F, a la medida de arqui)
//  Para reubicarlo cambia AX, AY y GIRO.
//  GIRO: 0 = frente al este · Math.PI/2 = sur · Math.PI = oeste · -Math.PI/2 = norte
// =====================================================================
(function edificioArqui() {
  const AX = 424 + IZQUIERDA, AY = 355 - ATRAS, GIRO = Math.PI;
  const SX = 50 / 40, SY = 100 / 130, SZ = 35 / 30;   // fondo, largo, alto
  const TEXTO = 'TECNOLOGICO DE ESTUDIOS SUPERIORES DE JOCOTITLAN', LETRA = 'I', NOMBRE = 'Arquitectura';

  const beige = C(234, 208, 180), beigeClaro = C(244, 226, 202), beigeOsc = C(218, 190, 160);
  const cafe = C(160, 98, 70);
  const concreto = C(184, 183, 176), amarillo = C(232, 180, 45);
  const blanco = C(240, 241, 236);
  const vidrio = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(18, 24, 32), shininess: 90, specular: 0x8899aa }));
  const ventanaMat = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(26, 30, 36), shininess: 60, specular: 0x556677 }));
  const marco = { edge: 0x14161a, edgeOpacity: .7, noShadow: true };
  const borde = { edge: 0x6a5a48, edgeOpacity: .3 };
  const colEdge = { edge: 0x4a2e22, edgeOpacity: .5 };
  const parteluz = C(70, 74, 80);
  const FUENTE = 'Poppins, system-ui, sans-serif';

  const g = new THREE.Group();
  g.position.set(AX, AY, 0);
  g.rotation.z = GIRO;
  g.scale.set(SX, SY, SZ);
  world.add(g);

  const L = 130, D = 40, H1 = 15, H2 = 15;
  const XF = D / 2;
  const zTecho = H1 + H2;

  // ---------- Cuerpo ----------
  box(g, D, L, zTecho, 0, 0, zTecho / 2, beige, borde);
  box(g, D + 1.6, L + 1.6, 1.2, 0, 0, zTecho + 0.6, beigeClaro, borde);
  box(g, 3.2, L + 1.6, 4.5, XF + 1, 0, zTecho - 1.25, beige, borde);
  [-1, 1].forEach(s => box(g, D + 3, 6, zTecho, 1.5, s * 62, zTecho / 2, beige, borde));

  (function juntas() {
    const sg = [];
    [-1, 1].forEach(s => [8, 16, 23].forEach(z => {
      sg.push(-D / 2, s * (L / 2 + 0.05), z, XF + 3, s * (L / 2 + 0.05), z);
      sg.push(XF + 3.05, s * 59, z, XF + 3.05, s * 65, z);
    }));
    lines(g, sg, 0xa88c70, 0.9);
  })();

  // ---------- Volado inclinado entre pisos ----------
  function cuna(y0, y1, pts, color) {
    const pos = [], idx = [], n = pts.length;
    pts.forEach(p => pos.push(p[0], y0, p[1]));
    pts.forEach(p => pos.push(p[0], y1, p[1]));
    for (let i = 0; i < n; i++) { const j = (i + 1) % n; idx.push(i, j, n + j, i, n + j, n + i); }
    for (let i = 1; i < n - 1; i++) idx.push(0, i, i + 1, n, n + i, n + i + 1);
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
    geo.setIndex(idx);
    geo.computeVertexNormals();
    const m = new THREE.Mesh(geo, mat(color));
    m.castShadow = true; m.receiveShadow = true;
    m.add(new THREE.LineSegments(new THREE.EdgesGeometry(geo),
          new THREE.LineBasicMaterial({ color: 0x6a5a48, transparent: true, opacity: .3 })));
    g.add(m);
  }
  const perfil = [[XF, H1 - 0.8], [XF + 5.2, H1 - 0.8], [XF + 5.2, H1 + 0.6], [XF, H1 + 2.5]];
  cuna(21, 59, perfil, beigeOsc);
  cuna(-59, -21, perfil, beigeOsc);

  // ---------- Alas frente ----------
  [-1, 1].forEach(s => {
    [22, 31, 40, 49, 58].forEach(y => {
      box(g, 2.8, 3, 14, XF + 0.7, s * y, 7.5, cafe, colEdge);
      box(g, 2.8, 3, 10, XF + 0.7, s * y, 21.5, cafe, colEdge);
    });
    [26.5, 35.5, 44.5, 53.5].forEach(y => {
      [[7.8, 7.5], [22.5, 8]].forEach(([z, h]) => {
        box(g, 0.5, 6, h, XF + 0.15, s * y, z, ventanaMat, marco);
        box(g, 0.25, 0.3, h, XF + 0.5, s * y, z, parteluz, marco);
        box(g, 0.25, 6, 0.3, XF + 0.5, s * y, z + h * 0.18, parteluz, marco);
      });
    });
  });

  // ---------- Entrada central de vidrio ----------
  [-1, 1].forEach(s => box(g, 5, 6.6, 26.5, XF + 0.5, s * 17.3, 13.25, beige, borde));
  box(g, 0.5, 28, 25.5, XF + 0.1, 0, 13.25, vidrio, { noShadow: true });
  for (let y = -14; y <= 14.01; y += 2.8)
    box(g, 0.3, 0.3, 25.5, XF + 0.45, y, 13.25, C(40, 44, 50), { noShadow: true });
  [2, 14.5, 25].forEach(z => box(g, 0.3, 28, 0.35, XF + 0.45, 0, z, C(40, 44, 50), { noShadow: true }));

  // ---------- Fachada trasera ----------
  const XT = -D / 2;
  const perfilT = perfil.map(p => [-p[0], p[1]]).reverse();
  cuna(21, 59, perfilT, beigeOsc);
  cuna(-59, -21, perfilT, beigeOsc);

  [-1, 1].forEach(s => {
    [22, 31, 40, 49, 58].forEach(y => {
      box(g, 2.8, 3, 14, XT - 0.7, s * y, 7.5, cafe, colEdge);
      box(g, 2.8, 3, 10, XT - 0.7, s * y, 21.5, cafe, colEdge);
    });
    [26.5, 35.5, 44.5, 53.5].forEach(y => {
      [[7.8, 7.5], [22.5, 8]].forEach(([z, h]) => {
        box(g, 0.5, 6, h, XT - 0.15, s * y, z, ventanaMat, marco);
        box(g, 0.25, 0.3, h, XT - 0.5, s * y, z, parteluz, marco);
        box(g, 0.25, 6, 0.3, XT - 0.5, s * y, z + h * 0.18, parteluz, marco);
      });
    });
  });
  [-1, 1].forEach(s => box(g, 5, 6.6, 26.5, XT - 0.5, s * 17.3, 13.25, beige, borde));
  box(g, 0.5, 28, 25.5, XT - 0.1, 0, 13.25, vidrio, { noShadow: true });
  for (let y = -14; y <= 14.01; y += 2.8)
    box(g, 0.3, 0.3, 25.5, XT - 0.45, y, 13.25, C(40, 44, 50), { noShadow: true });
  [2, 14.5, 25].forEach(z => box(g, 0.3, 28, 0.35, XT - 0.45, 0, z, C(40, 44, 50), { noShadow: true }));

  // ---------- Laterales ----------
  [-1, 1].forEach(s => {

      // Camino de concreto de un acceso lateral, con largo propio.
  // s = -1 derecho, s = 1 izquierdo · largo = cuánto se extiende desde el edificio
  function caminoLateral(s, largo, ancho) {
    const yE = s * L / 2, out = 5, xb = 4;
    ancho = ancho || 9;
    box(g, ancho, largo, 0.4, xb, yE + s * (out + largo / 2), 0.2, concreto, { noShadow: true });
  }

  caminoLateral(-1, 30);   //salida que conecta con estacionamiento 
  

    const yE = s * L / 2, out = 5, xb = 4, hB = zTecho - 1.5;
    box(g, 13.8, out, hB, xb, yE + s * out / 2, hB / 2, beige, borde); // facha de acceso lateral
    [-1, 1].forEach(a => box(g, 2.6, out + 0.8, hB, xb + a * 8.2, yE + s * (out + 0.8) / 2, hB / 2, cafe, colEdge)); //postes de fachada de acceso lateral
    const yF = yE + s * (out + 0.1);
    box(g, 9.5, 0.4, 7, xb, yF, 21.5, ventanaMat, marco); //ventana planta alta 
    box(g, 0.3, 0.3, 7, xb, yF + s * 0.25, 21.5, parteluz, marco); //cristal segunda planta
    box(g, 9.5, 0.3, 0.3, xb, yF + s * 0.25, 22.8, parteluz, marco); //marco horixontal de la venta segunda planta 
    box(g, 14, 2.4, 1.6, xb, yE + s * (out + 1.2), H1 - 0.2, beigeOsc, borde); // plafon del segundo nivel 
    box(g, 9.5, 0.4, 11.5, xb, yF, 6.5, vidrio, marco); //cristan ahumado ventanas
    box(g, 0.3, 0.3, 11.5, xb, yF + s * 0.25, 6.5, parteluz, marco); // cristal ahumado ventanas
    box(g, 9.5, 0.3, 0.3, xb, yF + s * 0.25, 9.5, parteluz, marco); //marco de la ventans horizontal
  });

  // ---------- Rótulos ----------
  function rotulo(v, z, w, h, dibujar, px, res) {
    const cw = res || 2048, ch = Math.round(cw * h / w);
    const cv = document.createElement('canvas'); cv.width = cw; cv.height = ch;
    const c2 = cv.getContext('2d');
    c2.translate(cw, 0); c2.scale(-1, 1);
    dibujar(c2, cw, ch);
    const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
    const geo = new THREE.PlaneGeometry(w, h);
    geo.rotateX(Math.PI / 2); geo.rotateZ(Math.PI / 2);
    const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex, transparent: true, depthWrite: false }));
    m.position.set(px, -v, z);
    m.scale.set(1, SZ / SY, 1);      // evita que el texto se estire
    g.add(m);
  }
  const zR = zTecho - 1.25;

    rotulo(0, zR, 60, 3.2, (c, cw, ch) => {
    const txt = TEXTO;
    let tam = ch * 0.78;
    c.font = '700 ' + tam + 'px ' + FUENTE;
    const w = c.measureText(txt).width;
    if (w > cw * 0.97) { tam *= cw * 0.97 / w; c.font = '700 ' + tam + 'px ' + FUENTE; }
    c.textAlign = 'center'; c.textBaseline = 'middle';
    c.fillStyle = 'rgba(70,60,50,.55)'; c.fillText(txt, cw / 2 + 4, ch / 2 + 5);
    c.fillStyle = '#e8e8e4'; c.fillText(txt, cw / 2, ch / 2);
  }, XF + 2.7);

 

  rotulo(-48, zR, 18, 4, (c, cw, ch) => {
    const sw = ch * 0.62, x0 = 30, y0 = ch * 0.1;
    c.fillStyle = '#c9a85a'; c.strokeStyle = '#8c7236'; c.lineWidth = 6;
    c.beginPath(); c.moveTo(x0, y0); c.lineTo(x0 + sw, y0); c.lineTo(x0 + sw, y0 + sw * 0.8);
    c.quadraticCurveTo(x0 + sw / 2, y0 + sw * 1.35, x0, y0 + sw * 0.8); c.closePath(); c.fill(); c.stroke();
    c.fillStyle = '#a8883f'; c.beginPath(); c.arc(x0 + sw / 2, y0 + sw * 0.45, sw * 0.28, 0, 7); c.fill();
    c.fillStyle = '#6e5a2a'; c.font = '700 ' + (ch * 0.2) + 'px ' + FUENTE;
    c.textAlign = 'left'; c.textBaseline = 'middle';
   
   
  });

  // ---------- Letra de la esquina ----------
  (function letra() {
    const S = 4, vF = 54, zc = zTecho - 2.9 + S / 2;
    box(g, 2.4, S, S, XF + 1.4, -vF, zc, C(236, 238, 242), { edge: 0x9aa0aa, edgeOpacity: .7 });
    rotulo(vF, zc, S - 0.8, S - 0.8, (c, cw, ch) => {
      c.fillStyle = '#f2f4f7'; c.fillRect(0, 0, cw, ch);
      c.fillStyle = '#8f9bb5';
      for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
        if (i + j < 3) continue;
        c.beginPath(); c.arc(cw * 0.66 + i * 36, 40 + j * 36, 8, 0, 7); c.fill();
        c.beginPath(); c.arc(40 + (3 - i) * 36, ch - 40 - j * 36, 8, 0, 7); c.fill();
      }
      c.fillStyle = '#1a3fa8'; c.font = '900 380px ' + FUENTE;
      c.textAlign = 'center'; c.textBaseline = 'middle';
      c.fillText(LETRA, cw * 0.5, ch * 0.54);
    }, XF + 2.75, 512);
  })();

  // ---------- Patio y escalones ----------
  const X0P = 26, X1P = 46;
  box(g, X1P - X0P, L + 4, 0.5, (X0P + X1P) / 2, 0, 0.25, concreto, { noShadow: true });
  (function juntasPatio() {
    const sg = [];
    for (let y = -L / 2 - 2; y <= L / 2 + 2.01; y += 13.4) sg.push(X0P, y, 0.52, X1P, y, 0.52);
    sg.push((X0P + X1P) / 2, -L / 2 - 2, 0.52, (X0P + X1P) / 2, L / 2 + 2, 0.52);
    lines(g, sg, 0x8c8c86, 1);
  })();

    // Tres escalones grises con filo amarillo (el más alto queda junto a la puerta)
  const grisEsc = C(150, 152, 154);
  [
    { x0: 20.5, x1: 23.5, top: 2.9 },
    { x0: 22.7, x1: 26.9, top: 1.8},
    { x0: 26.9, x1: 29.1, top: 1.2 }
  ].forEach(e => {
    box(g, e.x1 - e.x0, 28, e.top, (e.x0 + e.x1) / 2, 0, e.top / 2, grisEsc,
        { edge: 0x6a6e72, edgeOpacity: .5, noShadow: true });
    box(g, 0.5, 28, 0.12, e.x1 - 0.25, 0, e.top + 0.06, amarillo, { noShadow: true });  // filo amarillo
  });


  [-1, 1].forEach(s => {
    box(g, 3.2, 38, 0.7, XF + 4.2, s * 40, 0.35, C(98, 132, 72), { noShadow: true });
    for (let y = 24; y <= 58; y += 6.5) {
      const arb = new THREE.Mesh(new THREE.IcosahedronGeometry(1.5 + (y % 3) * 0.3, 0),
        mat([C(88, 146, 70), C(112, 164, 78), C(70, 126, 64)][Math.floor(y) % 3]));
      arb.scale.z = 0.85;
      arb.position.set(XF + 4.2, s * y, 1.9);
      arb.castShadow = true;
      g.add(arb);
    }
  });

  etiqueta('Arquitectura', AX, AY, 64 * SZ, '#c07848');
})();

// =====================================================================
//  EDIFICIOS TRASEROS DE ARQUI 
// =====================================================================
(function edificiosTraserosArqui() {
  // Plano de la fachada trasera de Arqui (50/40 * 20 = 25 de la mitad)
  const BX = 424 + IZQUIERDA + 25, BY = 355 - ATRAS;

  const GAP = 30;          // ancho del pasillo / domo central
  const LARGO = 35;        // largo de cada edificio (GAP + 2*LARGO = 100, igual que Arqui)
  const X0 = 18, X1 = 42;  // el jardín va de 0 a X0, los edificios de X0 a X1
  const ALTO = 10;         // altura de los edificios
  const ANCHO_PAS = 8;     // ancho del pasillo lateral con domo
  const CIPRESES_FRENTE = false;   // true = pone dos cipreses al frente de cada edificio

  const salmon = C(236, 198, 172), salmonOsc = C(206, 160, 136);
  const cafe = C(128, 84, 62), gris = C(120, 126, 134);
  const concreto = C(184, 183, 176), ladrillo = C(160, 86, 70);
  const vidrio = brillaDeNoche(new THREE.MeshPhongMaterial({ color: C(24, 28, 34), shininess: 60, specular: 0x556677 }));
  const marco = { edge: 0x14161a, edgeOpacity: .7, noShadow: true };
  const borde = { edge: 0x6a5a48, edgeOpacity: .3 };

  const g = new THREE.Group();
  g.position.set(BX, BY, 0);
  world.add(g);

  // ---------- Piso: concreto junto a Arqui y adoquín entre los edificios ----------
  box(g, X0, GAP, 0.35, X0 / 2, 0, 0.17, concreto, { noShadow: true });
  box(g, X1 + 4 - X0, GAP, 0.35, (X0 + X1 + 4) / 2, 0, 0.17, ladrillo, { noShadow: true });

  // ---------- Un edificio bajo ----------
  function edificio(signo, conMural) {
    const yc = signo * (GAP / 2 + LARGO / 2), xm = (X0 + X1) / 2, prof = X1 - X0;

    box(g, prof, LARGO, ALTO, xm, yc, ALTO / 2, salmon, borde);                         // cuerpo
    box(g, prof + 1.2, LARGO + 1.2, 1.2, xm, yc, ALTO + 0.6, salmonOsc, borde);         // pretil
    box(g, prof + 1.3, LARGO + 1.3, 0.5, xm, yc, ALTO - 1.2, cafe, { noShadow: true }); // franja café

    // columnas café en la fachada al frente (este)
    for (let k = 0; k <= 5; k++) {
      const y = yc - LARGO / 2 + k * LARGO / 5;
      box(g, 1.6, 1.6, ALTO, X1 + 0.3, y, ALTO / 2, cafe, { edge: 0x4a2e22, edgeOpacity: .5 });
    }
    // ventanas oscuras del frente (este) y del lado del pasillo (oeste, con rejas)
    for (let k = 0; k < 5; k++) {
      const y = yc - LARGO / 2 + (k + 0.5) * LARGO / 5;
      box(g, 0.4, 5.2, 4.2, X1 + 0.1, y, 5.2, vidrio, marco);
      box(g, 0.4, 5.2, 4.2, X0 - 0.1, y, 5.2, vidrio, marco);
      for (let r = -2; r <= 2; r++)
        box(g, 0.2, 0.15, 4.2, X0 - 0.35, y + r, 5.2, C(60, 62, 66), { noShadow: true });
      box(g, 0.2, 5.2, 0.15, X0 - 0.35, y, 5.2, C(60, 62, 66), { noShadow: true });
    }
   }
  edificio(-1, true);    // norte (derecha vista de frente): con mural
  edificio(1, false);    // sur

  // ---------- DOMO CENTRAL: sale de la puerta de cristal de Arqui ----------
  // XA = 8 para que arranque después del volado de la fachada trasera de Arqui
  const ZS = 9, RISE = 6, XA = 8, XB = X1 + 2;
  const R = (GAP * GAP / 4 + RISE * RISE) / (2 * RISE);
  const alfa = Math.asin((GAP / 2) / R), zc = ZS + RISE - R;
  const N = 16, arco = [];
  for (let i = 0; i <= N; i++) {
    const t = -alfa + 2 * alfa * i / N;
    arco.push([R * Math.sin(t), zc + R * Math.cos(t)]);
  }
  const a = arco.map(p => [XA, p[0], p[1]]), b = arco.map(p => [XB, p[0], p[1]]);
  const domo = new THREE.Mesh(strip(a, b, false), mat(C(74, 82, 98)));
  domo.castShadow = true; domo.receiveShadow = true;
  g.add(domo);

  // nervaduras: arcos transversales y líneas longitudinales claras
  const rib = [];
  for (let x = XA; x <= XB + 0.01; x += 7)
    for (let i = 0; i < N; i++) rib.push(x, arco[i][0], arco[i][1] + 0.05, x, arco[i + 1][0], arco[i + 1][1] + 0.05);
  for (let i = 0; i <= N; i += 2) rib.push(XA, arco[i][0], arco[i][1] + 0.06, XB, arco[i][0], arco[i][1] + 0.06);
  lines(g, rib, 0xc9b98a, 0.8);

  // columnas y vigas de apoyo en los dos bordes
  [-1, 1].forEach(s => {
    for (let x = XA + 1; x <= XB; x += 10)
      box(g, 0.8, 0.8, ZS, x, s * (GAP / 2 - 0.4), ZS / 2, gris);
    box(g, XB - XA, 0.8, 0.6, (XA + XB) / 2, s * (GAP / 2 - 0.4), ZS, gris);
  });

  // bancas de concreto con madera bajo el domo central
  [[14, -1], [26, 1]].forEach(([x, s]) => {
    const y = s * (GAP / 1 - 1);
    box(g, 4, 1.4, 1.1, x - 1.6, y, 0.9, C(150, 152, 150), borde);
    box(g, 4, 1.4, 1.1, x + 1.6, y, 0.9, C(150, 152, 150), borde);
    box(g, 6.4, 1.6, 0.3, x, y, 1.6, C(176, 128, 82), { noShadow: true });
  });

  // ---------- Pasillo de concreto con bancas y domo a lo largo de cada edificio ----------
  // Va pegado a la fachada del lado de Arqui (la de las rejas), como en la foto.
  const X_PAS0 = X0 - ANCHO_PAS;             // orilla del lado del jardín

  function pasilloConDomo(signo) {
    const yc = signo * (GAP / 2 + LARGO / 2);
    const y0 = yc - LARGO / 2 + 0.5, y1 = yc + LARGO / 2 - 0.5;

    // piso de concreto con juntas
    box(g, ANCHO_PAS, LARGO, 0.4, X0 - ANCHO_PAS / 2, yc, 0.2, concreto, { noShadow: true });
    const juntas = [];
    for (let y = yc - LARGO / 2; y <= yc + LARGO / 2 + 0.01; y += 5)
      juntas.push(X_PAS0, y, 0.42, X0, y, 0.42);
    lines(g, juntas, 0x8c8c86, 1);

    // domo curvo: bajo del lado del jardín, sube hasta la pared
    const NP = 14, perfil = [];
    for (let i = 0; i <= NP; i++) {
      const t = i / NP;
      perfil.push([X_PAS0 - 0.6 + (ANCHO_PAS + 0.4) * t, 5 + 4.4 * Math.sin(t * Math.PI / 2)]);
    }
    const pa = perfil.map(p => [p[0], y0, p[1]]);
    const pb = perfil.map(p => [p[0], y1, p[1]]);
    const techo = new THREE.Mesh(strip(pa, pb, false), mat(C(74, 82, 98)));
    techo.castShadow = true; techo.receiveShadow = true;
    g.add(techo);

    // nervaduras claras (a lo largo y en arcos)
    const nerv = [];
    for (let k = 0; k <= 6; k++) {
      const y = y0 + (y1 - y0) * k / 6;
      for (let i = 0; i < NP; i++)
        nerv.push(perfil[i][0], y, perfil[i][1] + 0.05, perfil[i + 1][0], y, perfil[i + 1][1] + 0.05);
    }
    for (let i = 0; i <= NP; i += 3)
      nerv.push(perfil[i][0], y0, perfil[i][1] + 0.06, perfil[i][0], y1, perfil[i][1] + 0.06);
    lines(g, nerv, 0xc9b98a, 0.8);

    // postes del lado del jardín
    for (let k = 0; k <= 4; k++) {
      const y = y0 + (y1 - y0) * k / 4;
      box(g, 0.6, 0.6, 5, X_PAS0 - 0.3, y, 2.5, gris);
    }
    box(g, 0.5, y1 - y0, 0.5, X_PAS0 - 0.3, yc, 5, gris);

    // bancas de concreto con tablones de madera
    [-0.25, 0.25].forEach(f => {
      const y = yc + LARGO * f;
      box(g, 1.4, 0.9, 1.2, X0 - 3.2, y - 2, 0.8, C(150, 152, 150), borde); //patas
      box(g, 1.4, 0.9, 1.2, X0 - 3.2, y + 2, 0.8, C(150, 152, 150), borde); //patas
      box(g, 1.6, 6, 0.3, X0 - 3.2, y, 1.55, C(176, 128, 82), { noShadow: true }); //barra inferior
      box(g, 0.3, 6, 1.2, X0 - 3.9, y, 2.2, C(176, 128, 82), { noShadow: true }); //respaldo
    });
  }
  pasilloConDomo(-1);
  pasilloConDomo(1);


  // ---------- Guarnición amarilla y lámparas al frente ----------
  lampara(BX + X1 + 8, BY - 20, 0.4, 22);
  lampara(BX + X1 + 8, BY + 24, 0.4, 22);

  etiqueta('Edificios traseros', BX + (X0 + X1) / 2, BY, 26, '#b5651d');
})();


// =====================================================================
//  LETRAS EN LOS DEMÁS EDIFICIOS
//  letreroLetra(x, y, z, letra, cara)
//  x, y = punto de la pared donde va (coordenadas ya con IZQUIERDA y ATRAS)
//  cara = hacia dónde mira: 'sur' | 'norte' | 'este' | 'oeste'
// =====================================================================
function letreroLetra(x, y, z, letra, cara, tam) {
  const S = tam || 4;
  const FUENTE = 'Poppins, system-ui, sans-serif';
  const cv = document.createElement('canvas');
  cv.width = cv.height = 512;
  const c = cv.getContext('2d');
  c.translate(512, 0);   
  c.scale(-1, 1);        // (Evita que la letra tenga un reflejo de espejo )
  c.fillStyle = '#f2f4f7'; c.fillRect(0, 0, 512, 512);
  c.fillStyle = '#8f9bb5';
  for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) {
    if (i + j < 3) continue;
    c.beginPath(); c.arc(512 * 0.66 + i * 36, 40 + j * 36, 8, 0, 7); c.fill();
    c.beginPath(); c.arc(40 + (3 - i) * 36, 512 - 40 - j * 36, 8, 0, 7); c.fill();
  }
  c.fillStyle = '#1a3fa8'; c.font = '900 380px ' + FUENTE;
  c.textAlign = 'center'; c.textBaseline = 'middle';
  c.fillText(letra, 256, 512 * 0.54);

  const tex = new THREE.CanvasTexture(cv); tex.anisotropy = 4;
  const giro = { norte: 0, sur: Math.PI, este: Math.PI / 2, oeste: -Math.PI / 2 }[cara];

  const g = new THREE.Group();
  g.position.set(x, y, z);
  g.rotation.z = giro;
  world.add(g);

  // marco blanco
  box(g, S, 0.5, S, 0, 0, 0, C(236, 238, 242), { edge: 0x9aa0aa, edgeOpacity: .7 });
  // cara con la letra (mira hacia -y local = hacia afuera)
  const geo = new THREE.PlaneGeometry(S - 0.7, S - 0.7);
  geo.rotateX(Math.PI / 2);
  const m = new THREE.Mesh(geo, new THREE.MeshBasicMaterial({ map: tex, side: THREE.DoubleSide }));
  m.position.y = -0.3;
  g.add(m);
}

const Z_LETRA = 31.5;   // altura (entre las ventanas y la cornisa)
const OFF = 2.2;        // qué tan separada de la pared (libra las columnas)

// Sistemas y Contabilidad: pared sur
letreroLetra(460 + IZQUIERDA, 195 - ATRAS + OFF, Z_LETRA, 'N', 'sur');   // Sistemas
letreroLetra(400+ IZQUIERDA, 195 - ATRAS + OFF, Z_LETRA, 'M', 'sur');   // Contabilidad

// Mecatrónica y Electromecánica: pared sur
letreroLetra(425 + IZQUIERDA, 80 - ATRAS + OFF, Z_LETRA, 'Q', 'sur');    // Mecatrónica
letreroLetra(300 + IZQUIERDA, 80 - ATRAS + OFF, Z_LETRA, 'G', 'sur');    // Electromecánica

// =====================================================================
//  DÍA / NOCHE
// =====================================================================
const PAL = {
  dia: {
    top: C(84, 166, 240),
    bot: C(126, 190, 244),
    hemiS: C(190, 215, 255),
    hemiG: C(130, 160, 110),
    hemiI: 0.65,
    sun: C(255, 236, 208),
    sunI: 0.9,
    mesa: C(207, 217, 230),
    nube: C(255, 255, 255),
    pos: new THREE.Vector3(-250, 380, 220)
  },
  noche: {
    top: C(6, 10, 34),
    bot: C(38, 48, 98),
    hemiS: C(100, 120, 200),
    hemiG: C(36, 42, 70),
    hemiI: 0.55,
    sun: C(150, 170, 255),
    sunI: 0.42,
    mesa: C(12, 17, 34),
    nube: C(74, 84, 124),
    pos: new THREE.Vector3(320, 360, -120)
  }
};

const lampaApagada = new THREE.Color(0xb8bcc8);
const lampaEncendida = new THREE.Color(0xffe6a0);
let tNoche = 0, tObj = 0, primerFrame = true;

const panel = document.getElementById('panel');
const panelEd = document.getElementById('edificios');

function aplicarTiempo(t) {
  const D = PAL.dia, N = PAL.noche;
  const top = D.top.clone().lerp(N.top, t);
  const bot = D.bot.clone().lerp(N.bot, t);

  document.body.style.background =
    'linear-gradient(180deg,' + top.getStyle() + ' 0%,' +
    bot.getStyle() + ' 55%,' + bot.getStyle() + ' 100%)';

  scene.fog.color.copy(bot);
  hemi.color.copy(D.hemiS).lerp(N.hemiS, t);
  hemi.groundColor.copy(D.hemiG).lerp(N.hemiG, t);
  hemi.intensity = D.hemiI + (N.hemiI - D.hemiI) * t;
  sol.color.copy(D.sun).lerp(N.sun, t);
  sol.intensity = D.sunI + (N.sunI - D.sunI) * t;
  sol.position.copy(D.pos).lerp(N.pos, t);
  mesaMat.color.copy(D.mesa).lerp(N.mesa, t);
  nubeMat.color.copy(D.nube).lerp(N.nube, t);
  winMat.emissiveIntensity = t * 1.15;
  vidriosNoche.forEach(m => m.emissiveIntensity = t * 1.15);   // edificios K y F
  bombillaMat.color.copy(lampaApagada).lerp(lampaEncendida, t);
  brilloMat.opacity = t * 0.9;
  estrellasMat.opacity = t;
}

// =====================================================================
//  CÁMARA Y CONTROLES
// =====================================================================
const BASE_DIST = 480;

let rotX = 0.9, rotZ = 0.45;
let zoom = 0.55, zoomObj = 1;
let orbita = false, vuelo = null;

// ============================================================
//  DESPLAZAMIENTO DEL CAMPUS
//  X = mueve los edificios hacia la derecha.
//  Y = mueve los edificios hacia el fondo.
//  El suelo NO se desplaza.
// ============================================================

const DESPLAZAMIENTO_X = 600;
const DESPLAZAMIENTO_Y = -650;

const target = new THREE.Vector3(
  DESPLAZAMIENTO_X,
  0,
  DESPLAZAMIENTO_Y
);

// Estado del modo recorrido
let caminando = false;
let wx = 420, wy = 300;
let yaw = 0, pitch = 0;
let avance = 0, distCaminada = 0;

let etiquetasOn = true;

const ALTURA_OJOS = 6.5;
const ultPos = new THREE.Vector3();
const ultQuat = new THREE.Quaternion();
const dPos = new THREE.Vector3();
const dQuat = new THREE.Quaternion();

let transicion = 0;

function actualizarCamara(dt) {

  if (caminando) {

    const bob = Math.sin(distCaminada * 0.55) * 0.22;
    const cp = Math.cos(pitch);

    camera.position.set(
      wx - 395 + DESPLAZAMIENTO_X,
      ALTURA_OJOS + bob,
      wy - 264.5 + DESPLAZAMIENTO_Y
    );

    camera.lookAt(
      camera.position.x + Math.sin(yaw) * cp,
      camera.position.y + Math.sin(pitch),
      camera.position.z - Math.cos(yaw) * cp
    );

  } else {

    zoom += (zoomObj - zoom) * 0.12;

    const d = BASE_DIST / zoom;
    const s = Math.sin(rotX);

    camera.position.set(
      target.x + d * s * Math.sin(rotZ),
      target.y + d * Math.cos(rotX),
      target.z + d * s * Math.cos(rotZ)
    );

    camera.lookAt(target);
  }

  if (transicion > 0) {

    transicion -= dt;

    dPos.copy(camera.position);
    dQuat.copy(camera.quaternion);

    const a = 1 - Math.exp(-dt * 6);

    camera.position.copy(ultPos).lerp(dPos, a);
    camera.quaternion.copy(ultQuat).slerp(dQuat, a);
  }

  camera.updateMatrixWorld();

  ultPos.copy(camera.position);
  ultQuat.copy(camera.quaternion);
}

function rotar(dx, dy) {
  rotZ += dx * 0.01;
  rotX = clamp(rotX + dy * 0.01, 0.0005, 1.5);
}

function mover(dx, dy) {

  const d = BASE_DIST / zoom;

  const unidad =
    2 * d * Math.tan(FOV * Math.PI / 360) /
    window.innerHeight;

  const der = new THREE.Vector3()
    .setFromMatrixColumn(camera.matrix, 0);

  const arr = new THREE.Vector3()
    .setFromMatrixColumn(camera.matrix, 1);

  target.addScaledVector(der, -dx * unidad);
  target.addScaledVector(arr, dy * unidad);
}

const punteros = new Map();

let ultDist = 0;
let ultMid = null;
let presion = null;

canvas.addEventListener('contextmenu', e => e.preventDefault());

canvas.addEventListener('pointerdown', e => {

  cancelarVuelo();

  canvas.setPointerCapture(e.pointerId);

  punteros.set(e.pointerId, {
    x: e.clientX,
    y: e.clientY,
    boton: e.button
  });

  if (caminando && punteros.size === 1) {

    presion = {
      id: e.pointerId,
      x0: e.clientX,
      y0: e.clientY,
      t0: performance.now(),
      moved: false,
      mantiene: false
    };
  }

  ultDist = 0;
  ultMid = null;
});

canvas.addEventListener('pointermove', e => {

  const p = punteros.get(e.pointerId);

  if (!p) return;

  const dx = e.clientX - p.x;
  const dy = e.clientY - p.y;

  p.x = e.clientX;
  p.y = e.clientY;

  if (caminando) {

    if (presion && presion.id === e.pointerId) {

      if (!presion.moved && !presion.mantiene &&
          Math.hypot(
            e.clientX - presion.x0,
            e.clientY - presion.y0
          ) > 6) {
        presion.moved = true;
      }

      if (presion.moved || presion.mantiene) {
        yaw -= dx * 0.004;
        pitch = clamp(pitch + dy * 0.004, -1.2, 1.2);
      }
    }

    return;
  }

  if (punteros.size === 1) {

    if (p.boton === 2 || e.shiftKey) {
      mover(dx, dy);
    } else {
      rotar(dx, dy);
    }

  } else if (punteros.size === 2) {

    const [a, b] = Array.from(punteros.values());

    const dist = Math.hypot(a.x - b.x, a.y - b.y);

    const mid = {
      x: (a.x + b.x) / 2,
      y: (a.y + b.y) / 2
    };

    if (ultDist > 0) {

      zoomObj = clamp(
        zoomObj * dist / ultDist,
        0.3,
        5
      );

      mover(
        mid.x - ultMid.x,
        mid.y - ultMid.y
      );
    }

    ultDist = dist;
    ultMid = mid;
  }
});

function soltar(e) {

  if (presion && presion.id === e.pointerId) {

    if (e.type === 'pointerup' &&
        !presion.moved &&
        !presion.mantiene) {

      avance = clamp(avance + 50, -120, 120);
    }

    presion = null;
  }

  punteros.delete(e.pointerId);

  ultDist = 0;
  ultMid = null;
}

canvas.addEventListener('pointerup', soltar);
canvas.addEventListener('pointercancel', soltar);

canvas.addEventListener('wheel', e => {

  e.preventDefault();

  if (caminando) {
    avance = clamp(avance - e.deltaY * 0.15, -120, 120);
    return;
  }

  zoomObj = clamp(
    zoomObj * Math.exp(-e.deltaY * 0.0004),
    0.3,
    5
  );

}, { passive: false });

// =====================================================================
//  TECLAS Y BOTONES
// =====================================================================
let mapaTex = null;
let usarMapa = false;

const aviso = document.getElementById('aviso');

function mostrarAviso(txt) {

  aviso.textContent = txt;
  aviso.style.display = 'block';

  clearTimeout(mostrarAviso.t);

  mostrarAviso.t = setTimeout(() => {
    aviso.style.display = 'none';
  }, 3500);
}

function aplicarTextura() {

  terrenoMat.map =
    (usarMapa && mapaTex) ? mapaTex : pastoTex;

  terrenoMat.needsUpdate = true;
}

function alternarTextura() {

  if (mapaTex) {

    usarMapa = !usarMapa;
    aplicarTextura();
    return;
  }

  new THREE.TextureLoader().load(
    'mapa.png',

    t => {
      mapaTex = t;
      usarMapa = true;
      aplicarTextura();
    },

    undefined,

    () => mostrarAviso(
      'No se encontró mapa.png junto a este archivo HTML'
    )
  );
}

const vistaCenital = () => {
  salirCaminar();
  cancelarVuelo();
  rotX = 0.0005;
  rotZ = 0;
};

const vista3D = () => {
  salirCaminar();
  cancelarVuelo();
  rotX = 0.9;
  rotZ = 0.45;
};

// =====================================================================
//  IR AL FRENTE DE UN EDIFICIO
// =====================================================================
const botonesEd = [];

function marcarEdificio(i) {
  botonesEd.forEach((el, k) =>
    el.classList.toggle('activo', k === i)
  );
}

function cancelarVuelo() {
  vuelo = null;
  marcarEdificio(-1);
}

function irA(destino) {

  vuelo = destino;
  zoomObj = destino.zoom;

  if (orbita) alternarOrbita();
}

function irAEdificio(i) {

  const b = EDIFICIOS[i];

  if (caminando) {

    wx = b.px;
    wy = b.py;

    yaw = b.yaw;
    pitch = 0;
    avance = 0;

    transicion = 1.1;

    marcarEdificio(i);
    return;
  }

  // Coordenadas ajustadas para la nueva posición del campus.
  irA({

    tx: b.x - 395 + DESPLAZAMIENTO_X,

    ty: b.alto * 0.45,

    tz: b.y - 264.5 + DESPLAZAMIENTO_Y,

    rotX: b.rotX,
    rotZ: b.rotZ,
    zoom: b.zoom

  });

  marcarEdificio(i);
}

function reset() {
  salirCaminar();
  irA({

    tx: DESPLAZAMIENTO_X,
    ty: 0,
    tz: DESPLAZAMIENTO_Y,

    rotX: 0.9,
    rotZ: 0.45,
    zoom: 1

  });
  marcarEdificio(-1);
}

// Al presionar "Edificios" se ocultan los nombres; al volver a presionar, salen otra vez
document.getElementById('tituloEdificios').onclick = () => panelEd.classList.toggle('cerrado');
document.getElementById('tituloPanel').onclick = () => panel.classList.toggle('cerrado');

(function menuEdificios() {
  const cont = document.getElementById('listaEdificios');
  EDIFICIOS.forEach((b, i) => {
    const el = document.createElement('button');

    el.innerHTML =
      '<span class="punto" style="background:' +
      b.color + '"></span>' +
      b.nombre +
      (i + 3 <= 9 ? '<span class="tecla">' + (i + 3) + '</span>' : '');

    el.onclick = () => irAEdificio(i);

    cont.appendChild(el);

    botonesEd.push(el);
  });

})();

// =====================================================================
//  MODO RECORRIDO: CAMINAR POR EL CAMPUS
// =====================================================================
// Huellas reales de los edificios: [centro x, centro y, medio ancho x, medio ancho y]
const OBSTACULOS = [
  [450, 120, 15, 45],   // Sistemas
  [390, 120, 15, 45],   // Contabilidad
  [425, 35, 45, 15],    // Mecatrónica
  [310, 35, 55, 15]     // Electromecánica
];

const guiaEl = document.getElementById('guiaCaminar');
const miraEl = document.getElementById('mira');
const bCaminar = document.getElementById('bCaminar');

const teclas = new Set();

function bloqueado(x, y) {

  if (
    Math.abs(x - 395) > 940 ||
    Math.abs(y - 264.5) > 940
  ) return true;

  for (let i = 0; i < OBSTACULOS.length; i++) {

    const o = OBSTACULOS[i];

    if (
      Math.abs(x - o[0]) < o[2] + 3 &&
      Math.abs(y - o[1]) < o[3] + 3
    ) return true;
  }

  return false;
}

function pasoCaminar(dx, dy) {

  if (!bloqueado(wx + dx, wy)) wx += dx;

  if (!bloqueado(wx, wy + dy)) wy += dy;
}

function entrarCaminar() {

  if (caminando) return;

  if (orbita) alternarOrbita();

  cancelarVuelo();

  caminando = true;

wx = -190;     // sobre el andador que va a la Duela, junto a la unión
wy = 809;      // eje del andador de la Duela

yaw = Math.PI / 2;   // mirando hacia el este (la Duela)
pitch = 0.05;

  avance = 0;
  distCaminada = 0;

  camera.near = 1;
  camera.updateProjectionMatrix();

  transicion = 1.1;

  bCaminar.classList.add('activo');

  guiaEl.style.display = 'block';
  miraEl.style.display = 'block';
}

function salirCaminar() {

  if (!caminando) return;

  caminando = false;
  presion = null;

  // Cámara ajustada al campus desplazado.
  target.set(
    wx - 395 + DESPLAZAMIENTO_X,
    0,
    wy - 264.5 + DESPLAZAMIENTO_Y
  );

  rotX = 0.9;
  rotZ = yaw + Math.PI;

  zoomObj = zoom = 1.4;

  camera.near = 5;
  camera.updateProjectionMatrix();

  transicion = 1.1;

  bCaminar.classList.remove('activo');

  guiaEl.style.display = 'none';
  miraEl.style.display = 'none';
}

function alternarCaminar() {

  if (caminando) {
    salirCaminar();
  } else {
    entrarCaminar();
  }
}

function actualizarCaminar(dt) {

  const rapido = teclas.has('shift') ? 2 : 1;
  const v = 70 * rapido;

  let adel = 0;
  let lado = 0;

  if (teclas.has('w') || teclas.has('arrowup')) adel += 1;
  if (teclas.has('s') || teclas.has('arrowdown')) adel -= 1;

  if (teclas.has('d')) lado += 1;
  if (teclas.has('a')) lado -= 1;

  if (teclas.has('arrowleft')) yaw -= dt * 1.8;
  if (teclas.has('arrowright')) yaw += dt * 1.8;

  if (
    presion &&
    !presion.moved &&
    !presion.mantiene &&
    performance.now() - presion.t0 > 250
  ) {
    presion.mantiene = true;
  }

  if (presion && presion.mantiene) adel += 1;

  adel = clamp(adel, -1, 1);

  const fx = Math.sin(yaw);
  const fy = -Math.cos(yaw);

  const rx = Math.cos(yaw);
  const ry = Math.sin(yaw);

  const paso = avance * (1 - Math.exp(-dt * 5));

  avance -= paso;

  const mx =
    fx * (adel * v * dt + paso) +
    rx * lado * v * dt;

  const my =
    fy * (adel * v * dt + paso) +
    ry * lado * v * dt;

  const x0 = wx;
  const y0 = wy;

  pasoCaminar(mx, my);

  distCaminada += Math.hypot(
    wx - x0,
    wy - y0
  );
}

// =====================================================================
//  MOVER EL MAPA CON LAS FLECHAS (vista cenital / 3D, fuera del recorrido)
//  Las flechas desplazan el mapa; Shift = más rápido.
//  La velocidad se ajusta sola según el zoom.
// =====================================================================
function panFlechas(dt) {
  let dx = 0, dz = 0;                         // dx: derecha/izquierda · dz: adelante/atrás
  if (teclas.has('arrowright')) dx += 1;
  if (teclas.has('arrowleft'))  dx -= 1;
  if (teclas.has('arrowup'))    dz += 1;
  if (teclas.has('arrowdown'))  dz -= 1;
  if (!dx && !dz) return;

  cancelarVuelo();                            // si venía volando a un edificio, se detiene

  const d = BASE_DIST / zoom;
  const v = d * 0.8 * (teclas.has('shift') ? 2.5 : 1);
  const sz = Math.sin(rotZ), cz = Math.cos(rotZ);
  const len = Math.hypot(dx, dz);

  // direcciones sobre el suelo, relativas a hacia dónde mira la cámara
  target.x += ((cz * dx - sz * dz) / len) * v * dt;
  target.z += ((-sz * dx - cz * dz) / len) * v * dt;
}

// =====================================================================
//  DÍA / NOCHE Y OPCIONES
// =====================================================================
const bNoche = document.getElementById('bNoche');

function alternarNoche() {

  tObj = tObj > 0.5 ? 0 : 1;

  bNoche.textContent =
    tObj ? '☀️ Día (N)' : '🌙 Noche (N)';

  bNoche.classList.toggle('activo', !!tObj);

  panel.classList.toggle('noche', !!tObj);
  panelEd.classList.toggle('noche', !!tObj);
}

function alternarEtiquetas() {

  etiquetasOn = !etiquetasOn;

  document.getElementById('bEtq')
    .classList.toggle('activo', etiquetasOn);
}

function alternarNubes() {

  nubes.visible = !nubes.visible;

  document.getElementById('bNubes')
    .classList.toggle('activo', nubes.visible);
}

function alternarOrbita() {

  if (!orbita && caminando) salirCaminar();

  orbita = !orbita;

  document.getElementById('bOrbita')
    .classList.toggle('activo', orbita);
}

// =====================================================================
//  EVENTOS DEL TECLADO
// =====================================================================
window.addEventListener('keyup', e => {
  teclas.delete(e.key.toLowerCase());
});

window.addEventListener('blur', () => {
  teclas.clear();
});

window.addEventListener('keydown', e => {

  const k = e.key.toLowerCase();

  teclas.add(k);

  if (k.startsWith('arrow')) e.preventDefault();

  if (k === 'v') alternarCaminar();
  if (k === 'escape') salirCaminar();
  if (k === 'r') reset();

  if (k === '1') vistaCenital();
  if (k === '2') vista3D();

  if (k === 't') alternarTextura();
  if (k === 'n') alternarNoche();

  if (k === 'l') alternarEtiquetas();
  if (k === 'c') alternarNubes();
  if (k === 'o') alternarOrbita();

  if (/^[3-9]$/.test(k) && Number(k) - 3 < EDIFICIOS.length) {
    irAEdificio(Number(k) - 3);
  }
});

// =====================================================================
//  EVENTOS DE LOS BOTONES
// =====================================================================
document.getElementById('bCenital').onclick = vistaCenital;
document.getElementById('bReset').onclick = reset;

bNoche.onclick = alternarNoche;

document.getElementById('bEtq').onclick = alternarEtiquetas;
document.getElementById('bNubes').onclick = alternarNubes;
document.getElementById('bOrbita').onclick = alternarOrbita;

bCaminar.onclick = alternarCaminar;

// =====================================================================
//  AJUSTAR TAMAÑO DE VENTANA
// =====================================================================
window.addEventListener('resize', () => {

  renderer.setSize(
    window.innerWidth,
    window.innerHeight
  );

  camera.aspect =
    window.innerWidth / window.innerHeight;

  camera.updateProjectionMatrix();
});


(function reubicarCampus() {

  const zonaCampus = new THREE.Group();

  // Los primeros cinco elementos son el terreno y la base.
  const elementosCampus = world.children.slice(5);

  elementosCampus.forEach(obj => {
    zonaCampus.add(obj);
  });

  // Desplazamiento hacia la esquina señalada.
  zonaCampus.position.set(
    DESPLAZAMIENTO_X,
    DESPLAZAMIENTO_Y,
    0
  );

  world.add(zonaCampus);

})();

// =====================================================================
//  LOOP PRINCIPAL
// =====================================================================
const reloj = new THREE.Clock();

let tiempo = 0;

function animar() {

  requestAnimationFrame(animar);

  const dt = Math.min(reloj.getDelta(), 0.05);

  tiempo += dt;

  // Transición día y noche
  if (
    primerFrame ||
    Math.abs(tObj - tNoche) > 0.0005
  ) {

    tNoche +=
      (tObj - tNoche) * Math.min(1, dt * 3);

    aplicarTiempo(tNoche);

    primerFrame = false;
  }

  // Órbita automática
  if (orbita && punteros.size === 0) {
    rotZ += dt * 0.15;
  }

  // Movimiento de nubes
  nubesLista.forEach(n => {

    n.g.position.x += n.v * dt;

    if (n.g.position.x > 900) {
      n.g.position.x = -900;
    }
  });

  const objOp = camera.position.y > 190 ? 0.28 : 0.9;

  nubeMat.opacity +=
    (objOp - nubeMat.opacity) * 0.08;

  // Movimiento de árboles
  balanceo.forEach(b => {

    b.g.rotation.x =
      Math.sin(tiempo * 1.2 + b.fase) * 0.02;

    b.g.rotation.y =
      Math.cos(tiempo * 0.9 + b.fase) * 0.02;
  });

  // Corredores de la pista
  actualizarCorredores(dt, tiempo);
  actualizarPeatonPlaza(dt, tiempo);

  // Vuelo suave hacia los edificios
  if (vuelo) {

    const k = 1 - Math.exp(-dt * 4.5);

    target.x += (vuelo.tx - target.x) * k;
    target.y += (vuelo.ty - target.y) * k;
    target.z += (vuelo.tz - target.z) * k;

    rotX += (vuelo.rotX - rotX) * k;

    let dz = vuelo.rotZ - rotZ;

    dz = Math.atan2(
      Math.sin(dz),
      Math.cos(dz)
    );

    rotZ += dz * k;

    if (
      Math.abs(vuelo.tx - target.x) +
      Math.abs(vuelo.ty - target.y) +
      Math.abs(vuelo.tz - target.z) < 0.3 &&

      Math.abs(dz) < 0.002 &&
      Math.abs(vuelo.rotX - rotX) < 0.002
    ) {
      vuelo = null;
    }
  }

  if (caminando) {
    actualizarCaminar(dt);
  } else {
    panFlechas(dt);
  }

  etiquetas.visible =
    etiquetasOn && !caminando;

  actualizarCamara(dt);

  renderer.render(scene, camera);
}

animar();

})();
</script>
</body>
</html>
