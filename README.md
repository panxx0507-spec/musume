<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>万象野长 - 线上美术馆</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #1a2b22; font-family: sans-serif; }
        #canvas-container { width: 100vw; height: 100vh; display: block; position: absolute; top: 0; left: 0; }
        #ui-layer { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; }
        
        #modal {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            width: 300px; background: rgba(10, 20, 15, 0.95); border: 2px solid #d4af37;
            border-radius: 10px; padding: 20px; color: #fff; display: none;
            flex-direction: column; gap: 15px; pointer-events: auto; z-index: 10;
        }
        #modal h2 { margin: 0; font-size: 18px; color: #d4af37; text-align: center; }
        #modal input, #modal textarea { width: 100%; padding: 8px; border-radius: 4px; border: 1px solid #555; background: #000; color: #fff; box-sizing: border-box;}
        #modal button { padding: 10px; background: #d4af37; color: #000; border: none; font-weight: bold; cursor: pointer; border-radius: 4px; }
        
        #crosshair {
            position: absolute; top: 50%; left: 50%; width: 10px; height: 10px;
            border: 2px solid #d4af37; border-radius: 50%; transform: translate(-50%, -50%);
            pointer-events: none; z-index: 5;
        }
    </style>
    <!-- 使用稳定 CDN 引入 Three.js -->
    <script type="importmap">
        { "imports": { "three": "https://unpkg.com/three@0.160.0/build/three.module.js", "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/" } }
    </script>
</head>
<body>
    <div id="canvas-container"></div>
    <div id="ui-layer">
        <div id="crosshair"></div>
        <div id="modal">
            <h2>添加画作</h2>
            <div><label>姓名</label><input type="text" id="input-name" value="佚名"></div>
            <div><label>作品简介</label><textarea id="input-desc"></textarea></div>
            <button id="btn-hang">确认挂入</button>
            <button id="btn-close" style="background:transparent; color:#aaa; border:1px solid #555;">关闭</button>
        </div>
    </div>

    <script type="module">
        import * as THREE from 'three';
        import { PointerLockControls } from 'three/addons/controls/PointerLockControls.js';

        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x2a4035); // 明亮的墨绿色，确保你能看到物体
        scene.fog = new THREE.Fog(0x2a4035, 10, 50);

        const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.getElementById('canvas-container').appendChild(renderer.domElement);

        const controls = new PointerLockControls(camera, document.body);
        scene.add(controls.getObject());

        // === 超强照明，绝对不黑 ===
        scene.add(new THREE.AmbientLight(0xffffff, 2.0)); // 环境光
        const dirLight = new THREE.DirectionalLight(0xffddaa, 3.0); // 暖色主光
        dirLight.position.set(0, 10, 10);
        scene.add(dirLight);

        // === 构建极简走廊与画框 ===
        // 地面
        const floor = new THREE.Mesh(new THREE.PlaneGeometry(10, 50), new THREE.MeshBasicMaterial({ color: 0xb4643c })); // 陶土色
        floor.rotation.x = -Math.PI / 2;
        floor.position.z = -20;
        scene.add(floor);

        // 左右墙壁
        const wallMat = new THREE.MeshBasicMaterial({ color: 0x1a2b22 }); // 墨绿
        const leftWall = new THREE.Mesh(new THREE.PlaneGeometry(50, 8), wallMat);
        leftWall.rotation.y = Math.PI / 2;
        leftWall.position.set(-5, 4, -20);
        scene.add(leftWall);

        const rightWall = new THREE.Mesh(new THREE.PlaneGeometry(50, 8), wallMat);
        rightWall.rotation.y = -Math.PI / 2;
        rightWall.position.set(5, 4, -20);
        scene.add(rightWall);

        // 画框数据
        let frames = [];
        let filledCount = 0;
        let activeFrame = null;
        let isModalOpen = false;

        // 生成 6 个画框 (为了简单直观，用不同颜色的边框代替异形)
        const colors = [0xd4af37, 0xffcc66, 0x8b5a2b, 0xd4af37, 0xffcc66, 0x8b5a2b];
        for (let i = 0; i < 3; i++) {
            // 左侧
            let zPos = -10 - i * 8;
            let frameL = new THREE.Mesh(new THREE.BoxGeometry(0.2, 4, 3), new THREE.MeshBasicMaterial({ color: colors[i] }));
            frameL.position.set(-4.8, 3.5, zPos);
            scene.add(frameL);
            // 内部黑色画板
            let boardL = new THREE.Mesh(new THREE.PlaneGeometry(2.6, 3.6), new THREE.MeshBasicMaterial({ color: 0x111111 }));
            boardL.rotation.y = Math.PI / 2;
            boardL.position.set(-4.69, 3.5, zPos);
            scene.add(boardL);
            frames.push({ mesh: frameL, board: boardL, filled: false });

            // 右侧
            let frameR = new THREE.Mesh(new THREE.BoxGeometry(0.2, 4, 3), new THREE.MeshBasicMaterial({ color: colors[i+3] }));
            frameR.position.set(4.8, 3.5, zPos);
            scene.add(frameR);
            let boardR = new THREE.Mesh(new THREE.PlaneGeometry(2.6, 3.6), new THREE.MeshBasicMaterial({ color: 0x111111 }));
            boardR.rotation.y = -Math.PI / 2;
            boardR.position.set(4.69, 3.5, zPos);
            scene.add(boardR);
            frames.push({ mesh: frameR, board: boardR, filled: false });
        }

        // === 射线点击 ===
        const raycaster = new THREE.Raycaster();
        const crosshair = document.getElementById('crosshair');
        const modal = document.getElementById('modal');
        const btnHang = document.getElementById('btn-hang');
        const btnClose = document.getElementById('btn-close');

        window.addEventListener('click', () => {
            if (!controls.isLocked) { controls.lock(); return; }
            if (isModalOpen) return;

            raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
            const intersects = raycaster.intersectObjects(scene.children);

            for (let i = 0; i < intersects.length; i++) {
                const hit = intersects[i].object;
                // 检查是否点中画框边框
                const targetFrame = frames.find(f => f.mesh === hit && !f.filled);
                if (targetFrame) {
                    activeFrame = targetFrame;
                    isModalOpen = true;
                    modal.style.display = 'flex';
                    controls.unlock();
                    break;
                }
            }
        });

        btnClose.onclick = () => { modal.style.display = 'none'; isModalOpen = false; activeFrame = null; controls.lock(); };
        
        btnHang.onclick = () => {
            if (activeFrame) {
                // 挂上一张随机颜色的画
                activeFrame.board.material.color.setHex(Math.random() * 0xffffff);
                activeFrame.filled = true;
                filledCount++;
            }
            modal.style.display = 'none';
            isModalOpen = false;
            activeFrame = null;
            controls.lock();
        };

        // === 移动 ===
        const keys = { w: false, a: false, s: false, d: false };
        document.addEventListener('keydown', (e) => { if (e.key.toLowerCase() in keys) keys[e.key.toLowerCase()] = true; });
        document.addEventListener('keyup', (e) => { if (e.key.toLowerCase() in keys) keys[e.key.toLowerCase()] = false; });

        function move() {
            if (!controls.isLocked) return;
            const obj = controls.getObject();
            if (keys.w) controls.moveForward(0.2);
            if (keys.s) controls.moveForward(-0.2);
            if (keys.a) controls.moveRight(-0.2);
            if (keys.d) controls.moveRight(0.2);
            obj.position.y = 2; // 锁定高度
        }

        // 初始化视角
        controls.getObject().position.set(0, 2, 5);

        function animate() {
            requestAnimationFrame(animate);
            move();
            renderer.render(scene, camera);
        }
        animate();

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
