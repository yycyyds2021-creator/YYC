<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3D 粒子手势交互系统</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #000; font-family: 'Segoe UI', sans-serif; }
        #canvas-container { width: 100vw; height: 100vh; position: absolute; top: 0; left: 0; z-index: 1; }
        
        /* 摄像头预览 (用于调试，可隐藏) */
        .input_video { display: none; }
        .output_canvas { position: absolute; bottom: 20px; right: 20px; width: 200px; height: 150px; z-index: 2; border-radius: 10px; opacity: 0.7; border: 2px solid rgba(255,255,255,0.3); transform: scaleX(-1); }

        /* UI 面板 */
        #ui-panel {
            position: absolute; top: 20px; left: 20px; width: 240px;
            background: rgba(20, 20, 20, 0.6);
            backdrop-filter: blur(10px);
            padding: 20px; border-radius: 16px;
            border: 1px solid rgba(255,255,255,0.1);
            z-index: 10; color: #fff;
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
            transition: transform 0.3s ease;
        }

        h2 { margin: 0 0 15px 0; font-size: 18px; font-weight: 600; letter-spacing: 1px; }
        
        .control-group { margin-bottom: 15px; }
        label { display: block; font-size: 12px; margin-bottom: 5px; color: #aaa; }
        
        /* 按钮样式 */
        button {
            width: 100%; padding: 10px; margin-bottom: 8px;
            background: rgba(255,255,255,0.1); border: none; border-radius: 8px;
            color: #fff; cursor: pointer; transition: 0.2s; font-size: 13px;
            text-align: left; display: flex; align-items: center;
        }
        button:hover { background: rgba(255,255,255,0.2); }
        button.active { background: #6c5ce7; box-shadow: 0 0 10px rgba(108, 92, 231, 0.5); }
        
        /* 颜色选择器 */
        input[type="color"] {
            width: 100%; height: 35px; border: none; background: none; cursor: pointer;
        }

        /* 全屏按钮 */
        #fullscreen-btn {
            position: absolute; top: 20px; right: 20px;
            width: 40px; height: 40px;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(5px);
            border-radius: 50%; border: none; color: white;
            z-index: 10; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            font-size: 20px;
        }

        /* 状态指示 */
        #status {
            margin-top: 10px; font-size: 12px; color: #00b894; display: flex; align-items: center;
        }
        .dot { width: 8px; height: 8px; background: #00b894; border-radius: 50%; margin-right: 6px; animation: pulse 1.5s infinite; }
        
        @keyframes pulse { 0% { opacity: 0.5; } 50% { opacity: 1; } 100% { opacity: 0.5; } }
        
        .loading {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: #000; color: #fff; display: flex; justify-content: center; align-items: center;
            z-index: 999; transition: opacity 0.5s;
        }
    </style>
</head>
<body>

    <!-- Loading Screen -->
    <div id="loading" class="loading">正在加载模型与手势识别库...</div>

    <!-- UI -->
    <div id="canvas-container"></div>
    <button id="fullscreen-btn">⛶</button>
    
    <!-- Webcam Feed (Visual feedback) -->
    <video class="input_video"></video>
    <canvas class="output_canvas"></canvas>

    <div id="ui-panel">
        <h2>✨ 粒子交互系统</h2>
        
        <div class="control-group">
            <label>选择模型</label>
            <button class="model-btn active" data-type="heart">❤️ 爱心 (Heart)</button>
            <button class="model-btn" data-type="saturn">🪐 土星 (Saturn)</button>
            <button class="model-btn" data-type="flower">🌸 花朵 (Flower)</button>
            <button class="model-btn" data-type="knot">🧘 禅定 (Abstract)</button>
            <button class="model-btn" data-type="fireworks">🎆 烟花 (Explosion)</button>
        </div>

        <div class="control-group">
            <label>粒子颜色</label>
            <input type="color" id="color-picker" value="#ff0055">
        </div>

        <div id="status">
            <div class="dot"></div> <span id="status-text">摄像头初始化中...</span>
        </div>
        <div style="margin-top:10px; font-size: 11px; color: #666; line-height: 1.4;">
            操作指南：<br/>
            1. 双手张开距离控制大小<br/>
            2. 握拳/松手控制粒子扩散
        </div>
    </div>

    <!-- Libraries -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- MediaPipe Hands -->
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/control_utils/control_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

    <script>
        // --- 1. Three.js Setup ---
        const scene = new THREE.Scene();
        scene.fog = new THREE.FogExp2(0x000000, 0.02);
        
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.z = 30;

        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        document.getElementById('canvas-container').appendChild(renderer.domElement);

        // --- 2. Particle System ---
        const PARTICLE_COUNT = 15000;
        const geometry = new THREE.BufferGeometry();
        const positions = new Float32Array(PARTICLE_COUNT * 3);
        const targetPositions = new Float32Array(PARTICLE_COUNT * 3);
        const colors = new Float32Array(PARTICLE_COUNT * 3);

        // 初始化位置
        for(let i=0; i<PARTICLE_COUNT * 3; i++) {
            positions[i] = (Math.random() - 0.5) * 100;
            targetPositions[i] = positions[i];
        }

        geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
        
        // 材质
        const material = new THREE.PointsMaterial({
            size: 0.3,
            color: 0xff0055,
            transparent: true,
            opacity: 0.8,
            blending: THREE.AdditiveBlending,
            depthWrite: false
        });

        const particles = new THREE.Points(geometry, material);
        scene.add(particles);

        // --- 3. Shape Generators (Math) ---
        function getPointOnHeart(t) {
            t *= Math.PI * 2;
            let x = 16 * Math.pow(Math.sin(t), 3);
            let y = 13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t);
            return { x: x, y: y, z: (Math.random()-0.5)*5 };
        }

        function getPointOnSphere(u, v, r) {
            let phi = u * Math.PI * 2;
            let theta = v * Math.PI;
            return {
                x: r * Math.sin(theta) * Math.cos(phi),
                y: r * Math.sin(theta) * Math.sin(phi),
                z: r * Math.cos(theta)
            };
        }

        function getTorusKnot(u, v) {
            // 复杂的环形结，代替佛像
            const p = 3, q = 7; 
            u *= Math.PI * 2;
            const r = 8 + 3 * Math.cos(p * u);
            return {
                x: r * Math.cos(q * u),
                y: r * Math.sin(q * u),
                z: 4 * Math.sin(p * u) + (Math.random()-0.5)*2
            };
        }

        function generateShape(type) {
            const tempArray = [];
            for (let i = 0; i < PARTICLE_COUNT; i++) {
                let p = {x:0, y:0, z:0};
                const u = Math.random();
                const v = Math.random();

                if (type === 'heart') {
                    const hp = getPointOnHeart(u);
                    // Add some volume
                    p.x = hp.x + (Math.random()-0.5);
                    p.y = hp.y + (Math.random()-0.5);
                    p.z = hp.z + (Math.random()-0.5) * 8;
                } else if (type === 'saturn') {
                    // 70% Sphere, 30% Ring
                    if (Math.random() > 0.3) {
                        p = getPointOnSphere(u, v, 8);
                    } else {
                        // Ring
                        const ang = u * Math.PI * 2;
                        const rad = 12 + Math.random() * 6;
                        p.x = Math.cos(ang) * rad;
                        p.z = Math.sin(ang) * rad; // Tilted later via rotation
                        p.y = (Math.random() - 0.5) * 0.5;
                    }
                } else if (type === 'flower') {
                    const ang = u * Math.PI * 2;
                    const r = 10 * Math.sin(5 * ang) + 5; // 5 petals
                    p.x = r * Math.cos(ang);
                    p.y = r * Math.sin(ang);
                    p.z = (v - 0.5) * 5 * Math.sin(3 * ang); // depth
                } else if (type === 'knot') {
                    p = getTorusKnot(u, v);
                } else if (type === 'fireworks') {
                    const r = Math.random() * 20;
                    const theta = Math.random() * Math.PI * 2;
                    const phi = Math.acos(2 * Math.random() - 1);
                    p.x = r * Math.sin(phi) * Math.cos(theta);
                    p.y = r * Math.sin(phi) * Math.sin(theta);
                    p.z = r * Math.cos(phi);
                }
                
                tempArray.push(p.x, p.y, p.z);
            }
            return tempArray;
        }

        function morphTo(type) {
            const newPositions = generateShape(type);
            for(let i=0; i < PARTICLE_COUNT * 3; i++) {
                targetPositions[i] = newPositions[i];
            }
        }

        // 初始加载爱心
        morphTo('heart');

        // --- 4. Interaction Logic (Hand State) ---
        let handState = {
            detected: false,
            distance: 0,     // Normalised 0-1
            centerX: 0,
            centerY: 0,
            pinched: false
        };

        // MediaPipe Config
        const videoElement = document.getElementsByClassName('input_video')[0];
        const canvasElement = document.getElementsByClassName('output_canvas')[0];
        const canvasCtx = canvasElement.getContext('2d');

        function onResults(results) {
            canvasCtx.save();
            canvasCtx.clearRect(0, 0, canvasElement.width, canvasElement.height);
            canvasCtx.drawImage(results.image, 0, 0, canvasElement.width, canvasElement.height);

            if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
                handState.detected = true;
                document.getElementById('status-text').innerText = "手势已捕捉";
                document.querySelector('.dot').style.background = "#00b894";

                // 绘制骨架
                for (const landmarks of results.multiHandLandmarks) {
                    drawConnectors(canvasCtx, landmarks, HAND_CONNECTIONS, {color: '#00FF00', lineWidth: 2});
                }

                // 计算逻辑
                // 如果检测到两只手，计算手腕间距
                if (results.multiHandLandmarks.length === 2) {
                    const hand1 = results.multiHandLandmarks[0][0]; // Wrist
                    const hand2 = results.multiHandLandmarks[1][0]; // Wrist
                    
                    // 计算 3D 空间距离的大致投影
                    const dx = hand1.x - hand2.x;
                    const dy = hand1.y - hand2.y;
                    const dist = Math.sqrt(dx*dx + dy*dy);
                    
                    // 平滑过渡
                    handState.distance = handState.distance * 0.8 + dist * 0.2;
                } else {
                    // 单手操作，根据拇指和食指距离
                    const lm = results.multiHandLandmarks[0];
                    const tip1 = lm[4];
                    const tip2 = lm[8];
                    const dist = Math.sqrt(Math.pow(tip1.x-tip2.x, 2) + Math.pow(tip1.y-tip2.y, 2));
                    
                    // 映射：张开手掌 dist 约 0.2-0.3, 捏合约 0.02
                    handState.pinched = dist < 0.05;
                    
                    // 单手时 distance 默认为 0.5 (标准大小)
                    handState.distance = 0.4; 
                }

            } else {
                handState.detected = false;
                document.getElementById('status-text').innerText = "等待手势...";
                document.querySelector('.dot').style.background = "#fab1a0";
            }
            canvasCtx.restore();
        }

        const hands = new Hands({locateFile: (file) => {
            return `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`;
        }});
        
        hands.setOptions({
            maxNumHands: 2,
            modelComplexity: 1,
            minDetectionConfidence: 0.5,
            minTrackingConfidence: 0.5
        });
        hands.onResults(onResults);

        const cameraUtils = new Camera(videoElement, {
            onFrame: async () => {
                await hands.send({image: videoElement});
            },
            width: 320,
            height: 240
        });
        
        cameraUtils.start()
            .then(() => {
                document.getElementById('loading').style.opacity = 0;
                setTimeout(()=>document.getElementById('loading').style.display = 'none', 500);
            })
            .catch(err => {
                document.getElementById('loading').innerText = "无法访问摄像头，请确保允许权限且使用https/localhost";
            });


        // --- 5. Animation Loop ---
        let time = 0;
        const clock = new THREE.Clock();

        function animate() {
            requestAnimationFrame(animate);
            
            const delta = clock.getDelta();
            time += delta;

            // 1. 模型变换插值 (Morphing)
            const positionsAttr = geometry.attributes.position;
            const currentArr = positionsAttr.array;
            
            // 2. 计算交互影响
            let targetScale = 1.0;
            let noiseAmount = 0.05; // 基础噪点

            if (handState.detected) {
                // 映射：距离 0.1 -> 0.5倍缩放, 距离 0.8 -> 2.5倍缩放
                targetScale = 0.5 + (handState.distance * 3.0);
                
                // 如果单手捏合或特定姿势，增加扩散
                if (handState.pinched) {
                    noiseAmount = 0.5; // 强扩散
                }
            }

            // 平滑缩放
            particles.scale.setScalar(THREE.MathUtils.lerp(particles.scale.x, targetScale, 0.1));
            
            // 旋转
            particles.rotation.y += 0.002;
            if(handState.detected) particles.rotation.y += 0.01; // 交互时转快点

            // 更新粒子位置
            for (let i = 0; i < PARTICLE_COUNT * 3; i += 3) {
                // 原始目标位置
                const tx = targetPositions[i];
                const ty = targetPositions[i+1];
                const tz = targetPositions[i+2];

                // 当前位置趋向目标
                currentArr[i] += (tx - currentArr[i]) * 0.05;
                currentArr[i+1] += (ty - currentArr[i+1]) * 0.05;
                currentArr[i+2] += (tz - currentArr[i+2]) * 0.05;

                // 添加噪声/呼吸效果
                if(noiseAmount > 0.05) {
                    // 扩散效果
                    currentArr[i] += (Math.random() - 0.5) * noiseAmount;
                    currentArr[i+1] += (Math.random() - 0.5) * noiseAmount;
                    currentArr[i+2] += (Math.random() - 0.5) * noiseAmount;
                }
            }

            positionsAttr.needsUpdate = true;
            renderer.render(scene, camera);
        }

        animate();

        // --- 6. UI Event Listeners ---
        
        // 全屏
        document.getElementById('fullscreen-btn').addEventListener('click', () => {
            if (!document.fullscreenElement) {
                document.documentElement.requestFullscreen();
            } else {
                if (document.exitFullscreen) {
                    document.exitFullscreen();
                }
            }
        });

        // 模型切换
        const buttons = document.querySelectorAll('.model-btn');
        buttons.forEach(btn => {
            btn.addEventListener('click', (e) => {
                // Remove active class
                buttons.forEach(b => b.classList.remove('active'));
                // Add to current
                e.target.classList.add('active');
                // Trigger Morph
                const type = e.target.getAttribute('data-type');
                morphTo(type);
            });
        });

        // 颜色选择
        document.getElementById('color-picker').addEventListener('input', (e) => {
            material.color.set(e.target.value);
        });

        // 窗口大小调整
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

    </script>
</body>
