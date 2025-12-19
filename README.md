
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3D Luxury Particle Bell | Creative Technologist</title>
    <script src="unpkg.com"></script>
    <script src="unpkg.com"></script>
    <script src="unpkg.com"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { margin: 0; overflow: hidden; background: #050505; color: white; }
        canvas { display: block; }
        .dg.main { right: 20px !important; top: 20px !important; }
    </style>
</head>
<body>
    <div id="root"></div>

    <!-- 导入 Three.js 及其插件 -->
    <script type="importmap">
        {
            "imports": {
                "three": "unpkg.com",
                "three/addons/": "unpkg.com"
            }
        }
    </script>

    <script type="babel" data-type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
        import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
        import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
        import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
        import { GUI } from 'three/addons/libs/lil-gui.module.min.js';

        const { useState, useEffect, useRef } = React;

        const App = () => {
            const containerRef = useRef();
            const stateRef = useRef({
                status: 'TREE_SHAPE', // SCATTERED or TREE_SHAPE
                transitionProgress: 1.0,
                mouse: new THREE.Vector2(-1000, -1000),
                params: {
                    particleCount: 15000,
                    rotationSpeed: 0.5,
                    bloomStrength: 1.5,
                    bloomRadius: 0.4,
                    particleColor: '#ffdf00', // 奢华金
                    scatterRadius: 20
                }
            });

            useEffect(() => {
                // --- 初始化场景 ---
                const scene = new THREE.Scene();
                const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
                camera.position.z = 25;

                const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
                renderer.setSize(window.innerWidth, window.innerHeight);
                renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
                renderer.toneMapping = THREE.ReinhardToneMapping;
                containerRef.current.appendChild(renderer.domElement);

                // --- 后期处理 (Cinema Bloom) ---
                const renderScene = new RenderPass(scene, camera);
                const bloomPass = new UnrealBloomPass(
                    new THREE.Vector2(window.innerWidth, window.innerHeight),
                    stateRef.current.params.bloomStrength,
                    stateRef.current.params.bloomRadius,
                    0.85
                );
                const composer = new EffectComposer(renderer);
                composer.addPass(renderScene);
                composer.addPass(bloomPass);

                // --- 粒子系统核心 ---
                const count = stateRef.current.params.particleCount;
                const geometry = new THREE.SphereGeometry(0.05, 6, 6);
                const material = new THREE.MeshStandardMaterial({ 
                    color: stateRef.current.params.particleColor,
                    emissive: stateRef.current.params.particleColor,
                    emissiveIntensity: 2
                });
                const mesh = new THREE.InstancedMesh(geometry, material, count);
                scene.add(mesh);

                // 双位置系统存储
                const dummy = new THREE.Object3D();
                const scatterPositions = [];
                const bellPositions = [];
                const velocities = Array.from({ length: count }, () => new THREE.Vector3());

                for (let i = 0; i < count; i++) {
                    // 1. Scatter Position (球体散射)
                    const r = stateRef.current.params.scatterRadius * Math.pow(Math.random(), 0.5);
                    const theta = Math.random() * Math.PI * 2;
                    const phi = Math.acos(2 * Math.random() - 1);
                    scatterPositions.push(new THREE.Vector3(
                        r * Math.sin(phi) * Math.cos(theta),
                        r * Math.sin(phi) * Math.sin(theta),
                        r * Math.cos(phi)
                    ));

                    // 2. Bell Shape Position (数学公式构建铃铛模型)
                    const u = Math.random() * Math.PI * 2;
                    const v = Math.random(); 
                    const height = 12;
                    const y = (v * height) - height/2;
                    // 铃铛函数：底宽口窄，中间有弧度
                    const radius = (Math.pow(v, 2) * 5) + (Math.sin(v * Math.PI) * 2) + 1;
                    bellPositions.push(new THREE.Vector3(
                        Math.cos(u) * radius,
                        -y, // 倒置
                        Math.sin(u) * radius
                    ));
                }

                // --- GUI 控制 ---
                const gui = new GUI();
                gui.addColor(stateRef.current.params, 'particleColor').onChange(v => material.color.set(v));
                gui.add(stateRef.current.params, 'rotationSpeed', 0, 2);
                gui.add(stateRef.current.params, 'bloomStrength', 0, 3).onChange(v => bloomPass.strength = v);
                gui.add(stateRef.current.params, 'scatterRadius', 5, 50);

                // --- 交互逻辑 ---
                const onMouseMove = (e) => {
                    stateRef.current.mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
                    stateRef.current.mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
                };
                window.addEventListener('mousemove', onMouseMove);

                const raycaster = new THREE.Raycaster();
                const clock = new THREE.Clock();

                // --- 动画循环 ---
                const animate = () => {
                    const delta = clock.getDelta();
                    const time = clock.getElapsedTime();
                    
                    // 状态机平滑过渡逻辑
                    const targetProgress = stateRef.current.status === 'TREE_SHAPE' ? 1 : 0;
                    stateRef.current.transitionProgress = THREE.MathUtils.lerp(
                        stateRef.current.transitionProgress, 
                        targetProgress, 
                        0.05
                    );

                    const mouseWorld = new THREE.Vector3(stateRef.current.mouse.x * 15, stateRef.current.mouse.y * 15, 0);

                    for (let i = 0; i < count; i++) {
                        const sPos = scatterPositions[i];
                        const bPos = bellPositions[i];
                        
                        // 插值计算当前基础位置
                        const currentPos = new THREE.Vector3().lerpVectors(sPos, bPos, stateRef.current.transitionProgress);
                        
                        // 注入自转动画
                        const angle = time * stateRef.current.params.rotationSpeed;
                        const x = currentPos.x * Math.cos(angle) - currentPos.z * Math.sin(angle);
                        const z = currentPos.x * Math.sin(angle) + currentPos.z * Math.cos(angle);
                        currentPos.setX(x).setZ(z);

                        // 鼠标交互：粒子避让效果
                        const dist = currentPos.distanceTo(mouseWorld);
                        if (dist < 3) {
                            const force = (3 - dist) / 3;
                            const dir = new THREE.Vector3().subVectors(currentPos, mouseWorld).normalize();
                            currentPos.addScaledVector(dir, force * 2);
                        }

                        dummy.position.copy(currentPos);
                        dummy.updateMatrix();
                        mesh.setMatrixAt(i, dummy.matrix);
                    }
                    mesh.instanceMatrix.needsUpdate = true;
                    
                    composer.render();
                    requestAnimationFrame(animate);
                };

                animate();

                // 窗口缩放适配
                const handleResize = () => {
                    camera.aspect = window.innerWidth / window.innerHeight;
                    camera.updateProjectionMatrix();
                    renderer.setSize(window.innerWidth, window.innerHeight);
                    composer.setSize(window.innerWidth, window.innerHeight);
                };
                window.addEventListener('resize', handleResize);

                return () => {
                    gui.destroy();
                    window.removeEventListener('mousemove', onMouseMove);
                    window.removeEventListener('resize', handleResize);
                };
            }, []);

            const toggleState = () => {
                stateRef.current.status = stateRef.current.status === 'SCATTERED' ? 'TREE_SHAPE' : 'SCATTERED';
            };

            return (
                <div className="relative w-full h-screen overflow-hidden bg-black font-serif">
                    <div ref={containerRef} className="absolute inset-0" />
                    
                    {/* UI Layer */}
                    <div className="absolute inset-0 flex flex-col justify-between p-12 pointer-events-none">
                        <header className="flex justify-between items-start pointer-events-auto">
                            <div>
                                <h1 className="text-4xl font-light tracking-[0.2em] text-yellow-500 uppercase">Golden Bell</h1>
                                <p className="text-yellow-700/60 mt-2 tracking-widest text-xs">A HIGH-FIDELITY PARTICLE EXPERIENCE</p>
                            </div>
                        </header>

                        <footer className="flex flex-col items-center gap-6 pointer-events-auto">
                            <button 
                                onClick={toggleState}
                                className="group relative px-8 py-3 overflow-hidden border border-yellow-600/30 rounded-full transition-all hover:border-yellow-400"
                            >
                                <span className="relative z-10 text-yellow-500 tracking-widest text-sm font-light">
                                    {stateRef.current.status === 'SCATTERED' ? '聚合形态 (MORPH)' : '散射形态 (SCATTER)'}
                                </span>
                                <div className="absolute inset-0 bg-yellow-500/10 scale-x-0 group-hover:scale-x-100 transition-transform origin-left" />
                            </button>
                            <p className="text-white/30 text-[10px] tracking-widest uppercase">Move mouse to interact • Scroll to zoom</p>
                        </footer>
                    </div>

                    {/* 暗角滤镜增强电影感 */}
                    <div className="absolute inset-0 pointer-events-none shadow-[inset_0_0_150px_rgba(0,0,0,0.9)]" />
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
