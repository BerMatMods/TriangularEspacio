
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Túnel de Amor Infinito – Colores Vibrantes</title>
  
  <!-- Fuente Pacifico desde Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">
  
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: #000;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    #credits {
      position: fixed;
      bottom: 20px;
      width: 100%;
      text-align: center;
      font-family: 'Pacifico', cursive;
      font-size: 24px;
      color: white;
      text-shadow: 
        0 0 10px #ff00cc,
        0 0 20px #00ffff,
        0 0 30px #ff00ff,
        0 0 40px #ff66ff,
        0 0 70px #00ffff;
      z-index: 10;
      pointer-events: none;
      transition: text-shadow 0.3s ease;
    }

    /* Menú hamburguesa */
    #menu-toggle {
      position: fixed;
      top: 20px;
      left: 20px;
      background: rgba(15, 0, 30, 0.88);
      color: white;
      border: 2px solid #ff00cc;
      border-radius: 8px;
      padding: 10px 16px;
      font-size: 24px;
      cursor: pointer;
      z-index: 30;
      box-shadow: 0 0 15px rgba(255, 0, 204, 0.8);
      user-select: none;
      font-weight: bold;
    }

    #menu-toggle:hover {
      background: rgba(255, 0, 204, 0.25);
    }

    /* Panel de configuración */
    #config-panel {
      position: fixed;
      top: 70px;
      left: 20px;
      background: rgba(8, 0, 20, 0.95);
      color: #ff66ff;
      padding: 18px;
      border-radius: 12px;
      width: 320px;
      box-shadow: 0 0 20px rgba(255, 0, 255, 0.6);
      z-index: 25;
      display: none;
      border: 1px solid #ff00cc;
      max-height: 85vh;
      overflow-y: auto;
    }

    #config-panel h3 {
      margin-top: 0;
      margin-bottom: 16px;
      color: #ff00ff;
      text-align: center;
      text-shadow: 0 0 10px #ff00ff;
      font-size: 20px;
    }

    .control-group {
      margin-bottom: 16px;
    }

    label {
      display: block;
      margin-bottom: 6px;
      color: white;
      font-size: 14px;
    }

    input[type="range"], input[type="color"] {
      width: 100%;
      margin-top: 4px;
      cursor: pointer;
    }

    button {
      background: rgba(25, 0, 40, 0.85);
      color: #ff99ff;
      border: 1px solid #ff00cc;
      padding: 9px;
      margin-top: 10px;
      cursor: pointer;
      width: 100%;
      font-size: 14px;
      border-radius: 6px;
      transition: all 0.2s;
    }

    button:hover {
      background: rgba(120, 0, 80, 0.7);
      transform: scale(1.02);
    }

    .section-title {
      margin-top: 20px;
      padding-top: 12px;
      border-top: 1px solid #ff00cc;
      color: #ffccff;
      font-size: 16px;
    }
  </style>
</head>
<body>

  <div id="credits">By: AnthZz Berrocal BerMatMods</div>
  <div id="menu-toggle">☰</div>

  <div id="config-panel">
    <h3>💖 Configuraciónes BerMatMods</h3>
    
    <div class="control-group">
      <label for="tunnel-speed">Velocidad del partículas</label>
      <input type="range" id="tunnel-speed" min="0" max="20" step="0.5" value="6">
    </div>

    <div class="control-group">
      <label for="word-rotation-speed">Velocidad de rotación de palabras</label>
      <input type="range" id="word-rotation-speed" min="0" max="2" step="0.1" value="0.4">
    </div>

    <div class="control-group">
      <label for="word-size">Tamaño de las palabras</label>
      <input type="range" id="word-size" min="16" max="48" step="2" value="30">
    </div>

    <div class="control-group">
      <label for="neon-intensity">Intensidad del neón (palabras)</label>
      <input type="range" id="neon-intensity" min="0" max="1" step="0.1" value="1">
    </div>

    <div class="control-group">
      <label>
        <input type="checkbox" id="show-words" checked> Mostrar palabras de amor
      </label>
    </div>

    <div class="section-title">🎨 Colores del Túnel</div>
    <div class="control-group">
      <label for="color-near">Partículas cercanas</label>
      <input type="color" id="color-near" value="#ff00cc">
    </div>
    <div class="control-group">
      <label for="color-far">Partículas lejanas</label>
      <input type="color" id="color-far" value="#00ffff">
    </div>

    <div class="section-title">💗 Colores de las Palabras</div>
    <div class="control-group">
      <label for="word-color">Color principal</label>
      <input type="color" id="word-color" value="#ffffff">
    </div>
    <div class="control-group">
      <label for="neon-color">Color del neón</label>
      <input type="color" id="neon-color" value="#ff00ff">
    </div>

    <button id="reset-btn">🔄 Restablecer todo</button>
    <button id="info-btn">👑BERMATMODS👑</button>
  </div>

  <script type="module">
    console.clear();
    
    import * as THREE from 'https://cdn.skypack.dev/three@0.132.2';
    import { OrbitControls } from 'https://cdn.skypack.dev/three@0.132.2/examples/jsm/controls/OrbitControls';
    import { CSS2DRenderer, CSS2DObject } from 'https://cdn.skypack.dev/three@0.132.2/examples/jsm/renderers/CSS2DRenderer';

    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 1, 1000);
    camera.position.set(0, 0, 50);
    
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(window.devicePixelRatio);
    document.body.appendChild(renderer.domElement);

    const labelRenderer = new CSS2DRenderer();
    labelRenderer.setSize(window.innerWidth, window.innerHeight);
    labelRenderer.domElement.style.position = 'absolute';
    labelRenderer.domElement.style.top = '0px';
    labelRenderer.domElement.style.pointerEvents = 'none';
    document.body.appendChild(labelRenderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.05;

    const geometry = new THREE.BufferGeometry().setFromPoints(
      new Array(12000).fill().map(() => {
        return new THREE.Vector3().random().subScalar(0.5).multiplyScalar(220);
      })
    );

    const params = {
      tunnelSpeed: 6,
      wordRotationSpeed: 0.4,
      wordSize: 30,
      neonIntensity: 1,
      showWords: true,
      colorNear: new THREE.Color(0xff00cc),   // Rosa neón
      colorFar: new THREE.Color(0x00ffff),    // Cian brillante
      wordColor: '#ffffff',
      neonColor: '#ff00ff',                   // Magenta puro
      neonCredits: true
    };

    const uniforms = {
      time: { value: 0 },
      speed: { value: params.tunnelSpeed },
      colorNear: { value: params.colorNear },
      colorFar: { value: params.colorFar }
    };

    const material = new THREE.PointsMaterial({
      transparent: true,
      depthWrite: false,
      size: 0.5,
      onBeforeCompile: (shader) => {
        shader.uniforms.time = uniforms.time;
        shader.uniforms.speed = uniforms.speed;
        shader.uniforms.colorNear = uniforms.colorNear;
        shader.uniforms.colorFar = uniforms.colorFar;

        shader.vertexShader = `
          uniform float time;
          uniform float speed;
          varying float distRatio;
          ${shader.vertexShader}
        `.replace(
          `#include <begin_vertex>`,
          `#include <begin_vertex>
          transformed.z = -110.0 + mod(transformed.z + time * speed + 110.0, 220.0);
          `
        ).replace(
          `gl_PointSize = size;`,
          `
          distRatio = smoothstep(25.0, 75.0, -mvPosition.z);
          gl_PointSize = size * (1.0 + (1.0 - distRatio) * 5.0);
          `
        );

        shader.fragmentShader = `
          uniform vec3 colorNear;
          uniform vec3 colorFar;
          varying float distRatio;
          ${shader.fragmentShader}
        `.replace(
          `#include <clipping_planes_fragment>`,
          `#include <clipping_planes_fragment>
          vec2 uv = gl_PointCoord - 0.5;
          float a = atan(uv.x, uv.y);
          float r = 6.28318530718 / 3.0;
          float d1 = cos(floor(0.5 + a / r) * r - a) * length(uv) * 2.0;
          float d2 = length(uv);
          float d = mix(d1, d2, distRatio);
          if (d > 0.5) discard;
          `
        ).replace(
          `vec4 diffuseColor = vec4( diffuse, opacity );`,
          `
          vec3 col = mix(colorNear, colorFar, clamp(d1 * 2.0, 0.0, 1.0));
          col = mix(col, diffuse, distRatio);
          vec4 diffuseColor = vec4(col, opacity);
          `
        );
      }
    });

    const points = new THREE.Points(geometry, material);
    scene.add(points);

    const lovePhrases = [
      "Te Amo", "Mi Amor", "Mi Reina", "Mi Corazón", "Eres Todo",
      "Para Siempre", "Mi Vida", "Mi Alma", "Mi Universo", "Mi Sol",
      "Mi Luz", "Mi Sueño", "Mi Tesoro", "Mi Bendición", "Mi Paz",
      "Mi Alegría", "Mi Razón", "Mi Todo", "Eres Única", "Te Adoro",
      "Eres Hermosa", "Mi Princesa", "Mi Estrella", "Mi Cielo"
    ];

    const loveObjects = [];

    lovePhrases.forEach((phrase, i) => {
      const div = document.createElement('div');
      div.className = 'love-word';
      div.textContent = phrase;
      div.style.fontFamily = "'Pacifico', cursive";
      div.style.fontSize = `${params.wordSize}px`;
      div.style.color = params.wordColor;
      div.style.textShadow = getNeonTextShadow(params.neonColor, params.neonIntensity);
      div.style.padding = '8px 16px';
      div.style.borderRadius = '14px';
      div.style.background = 'rgba(0, 0, 0, 0.35)';
      div.style.whiteSpace = 'nowrap';
      div.style.pointerEvents = 'none';
      div.style.opacity = params.showWords ? '1' : '0';
      div.style.transition = 'opacity 0.5s';

      const label = new CSS2DObject(div);
      
      const angle = (i / lovePhrases.length) * Math.PI * 2;
      const radius = 28 + (i % 3) * 8;
      label.position.set(
        Math.cos(angle) * radius,
        Math.sin(angle) * radius,
        (i % 2 === 0 ? 1 : -1) * 5
      );
      
      scene.add(label);
      loveObjects.push({ label, angle, radius, div });
    });

    function getNeonTextShadow(color, intensity) {
      if (intensity <= 0) return 'none';
      const r = parseInt(color.slice(1, 3), 16);
      const g = parseInt(color.slice(3, 5), 16);
      const b = parseInt(color.slice(5, 7), 16);
      const base = `rgba(${r}, ${g}, ${b}, ${intensity})`;
      return `
        0 0 ${10 * intensity}px ${base},
        0 0 ${20 * intensity}px ${base},
        0 0 ${30 * intensity}px ${base},
        0 0 ${40 * intensity}px ${base}
      `;
    }

    // === CONTROLES ===
    const menuToggle = document.getElementById('menu-toggle');
    const configPanel = document.getElementById('config-panel');
    const tunnelSpeedInput = document.getElementById('tunnel-speed');
    const wordRotationSpeedInput = document.getElementById('word-rotation-speed');
    const wordSizeInput = document.getElementById('word-size');
    const neonIntensityInput = document.getElementById('neon-intensity');
    const showWordsCheckbox = document.getElementById('show-words');
    const colorNearInput = document.getElementById('color-near');
    const colorFarInput = document.getElementById('color-far');
    const wordColorInput = document.getElementById('word-color');
    const neonColorInput = document.getElementById('neon-color');
    const resetBtn = document.getElementById('reset-btn');
    const infoBtn = document.getElementById('info-btn');
    const creditsEl = document.getElementById('credits');

    menuToggle.addEventListener('click', () => {
      configPanel.style.display = configPanel.style.display === 'block' ? 'none' : 'block';
    });

    tunnelSpeedInput.addEventListener('input', (e) => {
      params.tunnelSpeed = parseFloat(e.target.value);
      uniforms.speed.value = params.tunnelSpeed;
    });

    wordRotationSpeedInput.addEventListener('input', (e) => {
      params.wordRotationSpeed = parseFloat(e.target.value);
    });

    wordSizeInput.addEventListener('input', (e) => {
      params.wordSize = parseInt(e.target.value);
      loveObjects.forEach(obj => {
        obj.div.style.fontSize = `${params.wordSize}px`;
      });
    });

    neonIntensityInput.addEventListener('input', (e) => {
      params.neonIntensity = parseFloat(e.target.value);
      loveObjects.forEach(obj => {
        obj.div.style.textShadow = getNeonTextShadow(params.neonColor, params.neonIntensity);
      });
    });

    showWordsCheckbox.addEventListener('change', (e) => {
      params.showWords = e.target.checked;
      loveObjects.forEach(obj => {
        obj.div.style.opacity = params.showWords ? '1' : '0';
      });
    });

    colorNearInput.addEventListener('input', (e) => {
      params.colorNear.set(e.target.value);
      uniforms.colorNear.value.copy(params.colorNear);
    });

    colorFarInput.addEventListener('input', (e) => {
      params.colorFar.set(e.target.value);
      uniforms.colorFar.value.copy(params.colorFar);
    });

    wordColorInput.addEventListener('input', (e) => {
      params.wordColor = e.target.value;
      loveObjects.forEach(obj => {
        obj.div.style.color = params.wordColor;
      });
    });

    neonColorInput.addEventListener('input', (e) => {
      params.neonColor = e.target.value;
      loveObjects.forEach(obj => {
        obj.div.style.textShadow = getNeonTextShadow(params.neonColor, params.neonIntensity);
      });
    });

    resetBtn.addEventListener('click', () => {
      tunnelSpeedInput.value = 6;
      wordRotationSpeedInput.value = 0.4;
      wordSizeInput.value = 30;
      neonIntensityInput.value = 1;
      showWordsCheckbox.checked = true;
      colorNearInput.value = '#ff00cc';
      colorFarInput.value = '#00ffff';
      wordColorInput.value = '#ffffff';
      neonColorInput.value = '#ff00ff';

      params.tunnelSpeed = 6;
      params.wordRotationSpeed = 0.4;
      params.wordSize = 30;
      params.neonIntensity = 1;
      params.showWords = true;
      params.colorNear.set(0xff00cc);
      params.colorFar.set(0x00ffff);
      params.wordColor = '#ffffff';
      params.neonColor = '#ff00ff';

      uniforms.speed.value = 6;
      uniforms.colorNear.value.copy(params.colorNear);
      uniforms.colorFar.value.copy(params.colorFar);

      loveObjects.forEach(obj => {
        obj.div.style.fontSize = '30px';
        obj.div.style.color = '#ffffff';
        obj.div.style.textShadow = getNeonTextShadow('#ff00ff', 1);
        obj.div.style.opacity = '1';
      });

      creditsEl.style.textShadow = `
        0 0 10px #ff00cc,
        0 0 20px #00ffff,
        0 0 30px #ff00ff,
        0 0 40px #ff66ff,
        0 0 70px #00ffff
      `;
    });

    infoBtn.addEventListener('click', () => {
      alert(`💖 Túnel de Amor Infinito – Edición Vibrante

✨ Colores por defecto:
• Partículas: rosa neón (#ff00cc) → cian eléctrico (#00ffff)
• Palabras: blanco con neón magenta (#ff00ff)
• Créditos: mezcla arcoíris de rosa, cian y morado

❤️ Diseñado para impactar visualmente y transmitir amor con cada pixel.

¡Dedícalo a quien ilumina tu vida! 🌌`);
    });

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
      labelRenderer.setSize(window.innerWidth, window.innerHeight);
    });

    const clock = new THREE.Clock();
    renderer.setAnimationLoop(() => {
      const time = clock.getElapsedTime();
      uniforms.time.value = time;

      loveObjects.forEach((obj, i) => {
        const offset = i * 0.1;
        obj.label.rotation.y = time * params.wordRotationSpeed + offset;
        obj.label.rotation.x = Math.sin(time * 0.5 + offset) * 0.2;
      });

      controls.update();
      renderer.render(scene, camera);
      labelRenderer.render(scene, camera);
    });
  </script>
</body>
</html>
