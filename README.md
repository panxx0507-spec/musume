<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>万象野长 - 线上美术馆</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #0a1510; font-family: 'PingFang SC', sans-serif; }
        #canvas-container { width: 100vw; height: 100vh; display: block; }
        #ui-layer { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; }
        #instructions {
            position: absolute; bottom: 30px; left: 30px; color: #d4af37;
            font-size: 14px; opacity: 0.9; pointer-events: none; text-shadow: 1px 1px 3px #000;
            background: rgba(0,0,0,0.5); padding: 10px 20px; border-radius: 20px; border: 1px solid #4a6b5d;
        }
        #back-btn {
            position: absolute; top: 20px; left: 20px; padding: 10px 20px;
            background: rgba(30, 50, 40, 0.8); border: 1px solid #d4af37; color: #d4af37;
            border-radius: 20px; cursor: pointer; pointer-events: auto; font-size: 14px;
            backdrop-filter: blur(5px); transition: all 0.3s; z-index: 10;
        }
        #back-btn:hover { background: #d4af37; color: #111; }
        #modal {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            width: 320px; background: rgba(15, 25, 20, 0.95); border: 1px solid #4a6b5d;
            border-radius: 12px; padding: 25px; color: #e0e0e0; display: none;
            flex-direction: column; gap: 15px; pointer-events: auto; box-shadow: 0 10px 30px rgba(0,0,0,0.8);
            backdrop-filter: blur(10px); z-index: 20;
        }
        #modal h2 { margin: 0 0 10px 0; font-size: 20px; color: #d4af37; text-align: center; font-weight: 300; letter-spacing: 2px;}
        #modal label { font-size: 12px; color: #8c9c95; }
        #modal input, #modal textarea {
            width: 100%; box-sizing: border-box; background: rgba(0,0,0,0.3); border: 1px solid #3a4b43;
            color: #fff; padding: 10px; border-radius: 6px; outline: none; font-family: inherit;
        }
        #modal input:focus, #modal textarea:focus { border-color: #d4af37; }
        #modal textarea { resize: none; height: 60px; }
        #modal button {
            padding: 12px; background: #d4af37; color: #111; border: none; border-radius: 6px;
            font-weight: bold; cursor: pointer; letter-spacing: 1px; transition: all 0.3s;
        }
        #modal button:hover { background: #fce28b; }
        #modal .close-btn { background: transparent; color: #888; border: none; padding: 5px; margin-top: -10px;}
        #crosshair {
            position: absolute; top: 50%; left: 50%; width: 8px; height: 8px;
            background: rgba(212, 175, 55, 0.6); border-radius: 50%; transform: translate(-50%, -50%);
            pointer-events: none; transition: transform 0.2s, background 0.2s; z-index: 5;
        }
        #crosshair.active { transform: translate(-50%, -50%) scale(1.5); background: #d4af37; box-shadow: 0 0 10px #d4af37;}
    </style>
    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
                "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
            }
        }
    </script>
</head>
<body>
    <div id="canvas-container"></div>
    <div id="ui-layer">
        <div id="back-btn" onclick="location.reload()">↩ 返回入口</div>
        <div id="instructions">点击画面锁定视角 | W/A/S/D 或 方向键移动 | 鼠标对准画框点击挂画</div>
        <div id="crosshair"></div>
        
        <div id="modal">
            <button class="close-btn" id="modal-close">✕ 关闭</button>
            <h2>添加画作</h2>
            <div>
                <label>艺术家姓名</label>
                <input type="text" id="input-name" value="佚名" placeholder="请输入姓名">
            </div>
            <div>
                <label>作品简介</label>
                <textarea id="input-desc" placeholder="这幅作品讲述了什么？"></textarea>
            </div>
            <div style="font-size: 12px; color:#aaa; padding: 5px 0; border-top: 1px solid #333; margin-top:5px;">本轮演示作品：《万物生》</div>
            <button id="btn-hang">确认挂入</button>
        </div>
    </div>

    <script type="module">
        import * as THREE from 'three';
        import { PointerLockControls } from 'three/addons/controls/PointerLockControls.js';

        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0a1510);
        scene.fog = new THREE.FogExp2(0x0a1510, 0.015);

        const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
        
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // 限制最大像素比，防卡顿
        renderer.shadowMap.enabled = true;
        container.appendChild(renderer.domElement);

        const controls = new PointerLockControls(camera, document.body);
        scene.add(controls.getObject());

        // ================= 灯光强化 =================
        const ambientLight = new THREE.AmbientLight(0x446655, 2.5); // 提亮环境光，看清环境
        scene.add(ambientLight);

        const hemiLight = new THREE.HemisphereLight(0xffffff, 0x221100, 1.5);
        scene.add(hemiLight);

        // 跟随玩家的暖光
        const playerLight = new THREE.PointLight(0xffcc66, 3, 20, 1.5);
        playerLight.position.set(0, 3, 2);
        controls.getObject().add(playerLight);

        // ================= 纹理生成 =================
        function createTexture(type) {
            const canvas = document.createElement('canvas');
            canvas.width = 512; canvas.height = 512;
            const ctx = canvas.getContext('2d');

            if (type === 'floor') {
                ctx.fillStyle = '#1a2b22'; ctx.fillRect(0,0,512,512);
                ctx.strokeStyle = `rgba(180, 100, 60, 0.4)`; // 陶土色纹理
                ctx.lineWidth = 4;
                for(let i=0; i<20; i++) {
                    ctx.beginPath();
                    ctx.moveTo(Math.random()*512, 0);
                    ctx.lineTo(Math.random()*512, 512);
                    ctx.stroke();
                }
            } else if (type === 'wall') {
                ctx.fillStyle = '#183028'; ctx.fillRect(0,0,512,512); // 墨绿偏亮
                ctx.strokeStyle = 'rgba(80, 150, 110, 0.4)';
                ctx.lineWidth = 8;
                for(let i=0; i<10; i++) {
                    ctx.beginPath();
                    ctx.moveTo(0, Math.random()*512);
                    ctx.bezierCurveTo(256, Math.random()*512, 256, Math.random()*512, 512, Math.random()*512);
                    ctx.stroke();
                }
            } else if (type === 'art') {
                ctx.fillStyle = '#2a2218'; ctx.fillRect(0,0,512,512);
                ctx.strokeStyle = '#d4af37'; ctx.lineWidth = 15; ctx.strokeRect(10,10,492,492);
                ctx.fillStyle = '#4a6b5d'; ctx.beginPath(); ctx.ellipse(256, 300, 120, 160, 0, 0, Math.PI*2); ctx.fill();
                ctx.fillStyle = '#b4643c'; ctx.beginPath(); ctx.arc(200, 200, 70, 0, Math.PI*2); ctx.fill();
                ctx.fillStyle = '#d4af37'; ctx.beginPath(); ctx.arc(320, 180, 40, 0, Math.PI*2); ctx.fill();
                ctx.strokeStyle = '#8c6b3c'; ctx.lineWidth = 8;
                ctx.beginPath(); ctx.moveTo(100, 100); ctx.quadraticCurveTo(250, 150, 400, 100); ctx.stroke();
            }

            const texture = new THREE.CanvasTexture(canvas);
            texture.wrapS = THREE.RepeatWrapping;
            texture.wrapT = THREE.RepeatWrapping;
            texture.repeat.set(type === 'floor' ? 4 : 1, type === 'floor' ? 8 : 1);
            return texture;
        }

        const floorTex = createTexture('floor');
        const wallTex = createTexture('wall');
        const artTex = createTexture('art');

        const wallMat = new THREE.MeshStandardMaterial({ map: wallTex, roughness: 0.9 });
        const floorMat = new THREE.MeshStandardMaterial({ map: floorTex, roughness: 0.8 });
        const darkWoodMat = new THREE.MeshStandardMaterial({ color: 0x2c1e16, roughness: 0.7 });
        const goldMat = new THREE.MeshStandardMaterial({ color: 0xd4af37, metalness: 0.8, roughness: 0.2 });
        const terracottaMat = new THREE.MeshStandardMaterial({ color: 0xb4643c, roughness: 0.9 });
        const emptyArtMat = new THREE.MeshStandardMaterial({ color: 0x0a0a0a, roughness: 0.5 });

        let currentRoomIndex = 0;
        let frames = []; 
        let filledCount = 0;
        const totalFramesPerRoom = 6;
        let portal = null;
        let activeFrame = null;
        let isModalOpen = false;

        function buildCorridor() {
            const corridorLength = 40;
            const startZ = currentRoomIndex * -50;
            const endZ = startZ - corridorLength;

            const floor = new THREE.Mesh(new THREE.PlaneGeometry(12, corridorLength + 10), floorMat);
            floor.rotation.x = -Math.PI / 2;
            floor.position.set(0, 0, startZ - corridorLength/2);
            floor.receiveShadow = true;
            scene.add(floor);

            const wallGeo = new THREE.PlaneGeometry(corridorLength + 10, 8);
            const leftWall = new THREE.Mesh(wallGeo, wallMat);
            leftWall.rotation.y = Math.PI / 2;
            leftWall.position.set(-6, 4, startZ - corridorLength/2);
            scene.add(leftWall);

            const rightWall = new THREE.Mesh(wallGeo, wallMat);
            rightWall.rotation.y = -Math.PI / 2;
            rightWall.position.set(6, 4, startZ - corridorLength/2);
            scene.add(rightWall);

            const ceiling = new THREE.Mesh(new THREE.PlaneGeometry(12, corridorLength + 10), new THREE.MeshStandardMaterial({color: 0x0a1510}));
            ceiling.rotation.x = Math.PI / 2;
            ceiling.position.set(0, 8, startZ - corridorLength/2);
            scene.add(ceiling);

            const endWall = new THREE.Mesh(new THREE.PlaneGeometry(12, 8), wallMat);
            endWall.position.set(0, 4, endZ);
            scene.add(endWall);

            // 飘浮的光点
            for(let i=0; i<50; i++) {
                const lightMat = new THREE.MeshBasicMaterial({ color: 0xffcc66, transparent:true, opacity: 0.6 });
                const light = new THREE.Mesh(new THREE.SphereGeometry(0.08, 4, 4), lightMat);
                light.position.set(
                    (Math.random() - 0.5) * 10,
                    Math.random() * 6 + 1,
                    startZ - Math.random() * corridorLength
                );
                scene.add(light);
            }
        }

        function buildEmptyFrame(type, x, z, rotationY) {
            const group = new THREE.Group();
            group.position.set(x, 3.5, z);
            group.rotation.y = rotationY;

            const innerMesh = new THREE.Mesh(new THREE.PlaneGeometry(2.5, 3.5), emptyArtMat);
            innerMesh.position.z = -0.05;
            group.add(innerMesh);

            let frameMesh;
            if (type === 'vine') {
                const curve = new THREE.EllipseCurve(0, 0, 1.5, 2.1, 0, 2 * Math.PI, false, 0);
                const shape = new THREE.Shape(curve.getPoints(50));
                frameMesh = new THREE.Mesh(new THREE.ExtrudeGeometry(shape, { depth: 0.15, bevelEnabled: true, bevelSegments: 2, steps: 2, bevelSize: 0.05, bevelThickness: 0.05 }), darkWoodMat);
            } else if (type === 'skew') {
                frameMesh = new THREE.Mesh(new THREE.BoxGeometry(3, 4, 0.2), darkWoodMat);
                group.rotation.z = 0.05; group.rotation.x = -0.05;
            } else if (type === 'shell') {
                frameMesh = new THREE.Mesh(new THREE.CylinderGeometry(2.1, 2.1, 0.2, 32, 1, false, 0, Math.PI), terracottaMat);
                frameMesh.rotation.x = Math.PI / 2;
            } else if (type === 'arch') {
                const shape = new THREE.Shape();
                shape.moveTo(-1.6, -2); shape.lineTo(1.6, -2); shape.lineTo(1.6, 1); shape.absarc(0, 1, 1.6, 0, Math.PI, false); shape.lineTo(-1.6, -2);
                frameMesh = new THREE.Mesh(new THREE.ExtrudeGeometry(shape, { depth: 0.15 }), terracottaMat);
            } else if (type === 'cloud') {
                frameMesh = new THREE.Group();
                const positions = [[-1, 1, 0], [1, 1, 0], [0, 2, 0], [-0.8, -1.2, 0], [0.8, -1.2, 0], [0, -2, 0]];
                positions.forEach(pos => {
                    const sphere = new THREE.Mesh(new THREE.SphereGeometry(0.9, 16, 16), new THREE.MeshStandardMaterial({ color: 0x557766, roughness: 1 }));
                    sphere.position.set(pos[0], pos[1], pos[2]);
                    frameMesh.add(sphere);
                });
            } else if (type === 'crescent') {
                const shape = new THREE.Shape();
                shape.absarc(0, 0, 2.1, 0, Math.PI * 2, false);
                const hole = new THREE.Path();
                hole.absarc(0.7, 0, 1.9, 0, Math.PI * 2, true);
                shape.holes.push(hole);
                frameMesh = new THREE.Mesh(new THREE.ExtrudeGeometry(shape, { depth: 0.15 }), darkWoodMat);
            }

            group.add(frameMesh);
            group.userData = { type, isFilled: false, innerMesh };
            
            const hitBox = new THREE.Mesh(new THREE.BoxGeometry(3.5, 4.5, 0.5), new THREE.MeshBasicMaterial({ visible: false }));
            group.add(hitBox);
            hitBox.userData.frameGroup = group;

            scene.add(group);
            return group;
        }

        function createPortal() {
            const portalGroup = new THREE.Group();
            portalGroup.position.set(0, 0, currentRoomIndex * -50 - 40);

            const shape = new THREE.Shape();
            shape.moveTo(-2, 0); shape.lineTo(2, 0); shape.lineTo(2, 4); shape.absarc(0, 4, 2, 0, Math.PI, false); shape.lineTo(-2, 0);
            const portalMesh = new THREE.Mesh(new THREE.ExtrudeGeometry(shape, { depth: 0.5 }), new THREE.MeshStandardMaterial({ color: 0xffcc66, emissive: 0xd4af37, emissiveIntensity: 2, transparent: true, opacity: 0.9 }));
            portalGroup.add(portalMesh);

            const light = new THREE.PointLight(0xffcc66, 4, 15);
            light.position.set(0, 3, 1);
            portalGroup.add(light);

            const hitBox = new THREE.Mesh(new THREE.BoxGeometry(4.5, 6, 1), new THREE.MeshBasicMaterial({visible: false}));
            hitBox.position.set(0, 3, 0.5);
            portalGroup.add(hitBox);
            hitBox.userData.isPortal = true;

            portalGroup.visible = false;
            scene.add(portalGroup);
            portal = portalGroup;
        }

        function initRoom() {
            filledCount = 0;
            frames.forEach(f => scene.remove(f));
            frames = [];
            if (portal) portal.visible = false;

            const startZ = currentRoomIndex * -50;
            buildCorridor();

            const typesLeft = ['vine', 'arch', 'crescent'];
            const typesRight = ['skew', 'shell', 'cloud'];

            for (let i = 0; i < 3; i++) {
                const zPos = startZ - 10 - i * 8;
                frames.push(buildEmptyFrame(typesLeft[i], -5.8, zPos, Math.PI / 2));
                frames.push(buildEmptyFrame(typesRight[i], 5.8, zPos, -Math.PI / 2));
            }

            createPortal();
            controls.getObject().position.set(0, 2, startZ + 5);
            camera.rotation.set(0, 0, 0);
        }

        const raycaster = new THREE.Raycaster();
        const crosshair = document.getElementById('crosshair');

        function checkIntersection() {
            raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
            const intersects = raycaster.intersectObjects(scene.children, true);
            let hovered = false;
            for (let i = 0; i < intersects.length; i++) {
                const obj = intersects[i].object;
                if (obj.parent && obj.parent.userData.type && !obj.parent.userData.isFilled) { hovered = true; break; }
                if (obj.userData.isPortal && portal && portal.visible) { hovered = true; break; }
            }
            if (hovered && !isModalOpen) crosshair.classList.add('active');
            else crosshair.classList.remove('active');
        }

        window.addEventListener('click', () => {
            if (isModalOpen || !controls.isLocked) return;
            raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
            const intersects = raycaster.intersectObjects(scene.children, true);

            for (let i = 0; i < intersects.length; i++) {
                const obj = intersects[i].object;
                if (obj.parent && obj.parent.userData.type && !obj.parent.userData.isFilled) {
                    activeFrame = obj.parent; openModal(); break;
                }
                if (obj.userData.isPortal && portal && portal.visible) {
                    currentRoomIndex++; initRoom(); break;
                }
            }
        });

        container.addEventListener('click', () => { if (!isModalOpen) controls.lock(); });

        const modal = document.getElementById('modal');
        const closeBtn = document.getElementById('modal-close');
        const hangBtn = document.getElementById('btn-hang');

        function openModal() {
            isModalOpen = true; modal.style.display = 'flex';
            controls.unlock(); crosshair.classList.remove('active');
        }

        function closeModal() {
            isModalOpen = false; modal.style.display = 'none'; activeFrame = null;
        }

        closeBtn.addEventListener('click', closeModal);

        hangBtn.addEventListener('click', () => {
            if (activeFrame) {
                activeFrame.userData.innerMesh.material = new THREE.MeshStandardMaterial({ map: artTex, roughness: 0.4, metalness: 0.1, emissive: new THREE.Color(0x222200), emissiveIntensity: 0.5 });
                activeFrame.userData.isFilled = true;
                filledCount++;
                if (filledCount >= totalFramesPerRoom && portal) portal.visible = true;
            }
            closeModal(); controls.lock();
        });

        const keys = { w: false, a: false, s: false, d: false, ArrowUp: false, ArrowDown: false, ArrowLeft: false, ArrowRight: false };
        document.addEventListener('keydown', (e) => { if (e.key in keys) keys[e.key] = true; });
        document.addEventListener('keyup', (e) => { if (e.key in keys) keys[e.key] = false; });

        function updateMovement() {
            if (!controls.isLocked) return;
            const obj = controls.getObject();
            const speed = 0.15;
            if (keys.w || keys.ArrowUp) controls.moveForward(speed);
            if (keys.s || keys.ArrowDown) controls.moveForward(-speed);
            if (keys.a) controls.moveRight(-speed);
            if (keys.d) controls.moveRight(speed);
            if (keys.ArrowLeft) obj.rotation.y += 0.03;
            if (keys.ArrowRight) obj.rotation.y -= 0.03;

            obj.position.y = 2;
            const startZ = currentRoomIndex * -50;
            const endZ = startZ - 40;
            if (obj.position.z > startZ + 5) obj.position.z = startZ + 5;
            if (obj.position.z < endZ + 2) obj.position.z = endZ + 2;
            if (obj.position.x < -4.5) obj.position.x = -4.5;
            if (obj.position.x > 4.5) obj.position.x = 4.5;
        }

        function animate() {
            requestAnimationFrame(animate);
            updateMovement();
            checkIntersection();
            if (portal && portal.visible) {
                const pLight = portal.children.find(c => c.isPointLight);
                if (pLight) pLight.intensity = 3 + Math.sin(Date.now() * 0.003) * 2;
            }
            renderer.render(scene, camera);
        }

        initRoom();
        animate();

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
