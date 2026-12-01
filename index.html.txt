<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MAD BGMI STRESSER • POWER UNLEASHED</title>

    <link href="tailwind.min.css" rel="stylesheet">
    <script src="three.min.js"></script>
    <script src="chart.umd.js"></script>

    <style>
        body { background-color: #070709; color: #f4f4f5; font-family: system-ui, -apple-system, sans-serif; overflow-x: hidden; }
        
        #canvas-container { position: fixed; inset: 0; pointer-events: none; z-index: 0; opacity: 0.35; }

        .artic-card {
            background: rgba(17, 17, 21, 0.75);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.8);
            transition: transform 0.3s ease, border-color 0.3s ease, background 0.3s ease;
        }
        .artic-card:hover {
            border-color: rgba(255, 255, 255, 0.25);
            background: rgba(24, 24, 30, 0.85);
            transform: translateY(-3px);
        }
        .artic-input {
            background: rgba(24, 24, 28, 0.7);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            color: #fff;
            transition: all 0.2s ease;
        }
        .artic-input:focus {
            border-color: rgba(255, 255, 255, 0.35);
            outline: none;
            background: rgba(32, 32, 40, 0.85);
        }

        @keyframes floatBtn {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-3px); }
        }
        .artic-btn {
            background: rgba(255, 255, 255, 0.08) !important;
            backdrop-filter: blur(14px) !important;
            border: 1px solid rgba(255, 255, 255, 0.2) !important;
            color: #ffffff !important;
            border-radius: 14px !important;
            font-weight: 600 !important;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255, 255, 255, 0.25) !important;
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) !important;
            cursor: pointer !important;
        }
        .artic-btn:hover {
            animation: floatBtn 2s ease-in-out infinite !important;
            background: rgba(255, 255, 255, 0.18) !important;
            border-color: rgba(255, 255, 255, 0.45) !important;
            transform: translateY(-3px) scale(1.02) !important;
            box-shadow: 0 15px 35px rgba(0,0,0,0.7), 0 0 20px rgba(255,255,255,0.15), inset 0 1px 0 rgba(255, 255, 255, 0.4) !important;
        }
        .artic-btn:active { transform: translateY(1px) !important; }

        .reveal-on-scroll {
            opacity: 0;
            transform: translateY(30px) scale(0.98);
            transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1), transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
            will-change: opacity, transform;
        }
        .reveal-on-scroll.revealed {
            opacity: 1;
            transform: translateY(0) scale(1);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-zinc-800 selection:text-white">

    <div id="canvas-container"></div>

    <header class="w-full py-4 px-6 md:px-12 flex items-center justify-between bg-[#070709]/80 backdrop-blur-md sticky top-0 z-50 border-b border-white/5">
        
        <!-- The menu button container starts empty. It is only filled by JS on internal pages. -->
        <div id="menu-btn-container" class="w-10 h-10"></div>

        <div class="w-10 h-10 rounded-xl bg-white text-black flex items-center justify-center font-black text-sm shadow-md select-none">
            M
        </div>

        <div class="relative">
            <button onclick="toggleProfileDropdown()" class="artic-btn w-10 h-10 flex items-center justify-center cursor-pointer transition text-zinc-300">
                👤
            </button>
            <div id="profile-dropdown" class="absolute right-0 mt-3 w-52 bg-[#111114] border border-white/10 rounded-2xl shadow-2xl p-2 hidden z-50 text-xs space-y-1 font-mono">
                <div class="px-3 py-2.5 border-b border-white/5 font-bold text-white flex items-center justify-between">
                    <span id="dropdown-username">Guest</span>
                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                </div>
                <div class="px-3 py-2 text-emerald-400 font-bold flex justify-between"><span>Balance:</span> <span>0.00 $</span></div>
                
                <a href="/owner" id="owner-link" class="hidden w-full text-left px-3 py-2.5 rounded-xl hover:bg-amber-500/10 text-amber-400 transition flex items-center gap-2 block"><span>👑</span> Owner Panel</a>

                <a href="/dashboard" class="w-full text-left px-3 py-2.5 rounded-xl hover:bg-white/5 text-zinc-300 transition flex items-center gap-2 block"><span>📊</span> Dashboard</a>
                <button onclick="logout(); toggleProfileDropdown();" class="w-full text-left px-3 py-2.5 rounded-xl hover:bg-rose-500/20 text-rose-400 transition flex items-center gap-2"><span>🚪</span> Log Out</button>
            </div>
        </div>
    </header>

    <div id="side-menu" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-md hidden flex">
        <div class="w-80 bg-[#0c0c10] border-r border-white/20 p-6 flex flex-col justify-between h-full shadow-[0_0_80px_rgba(0,0,0,0.9)]">
            <div class="space-y-6">
                <div class="flex items-center justify-between pb-4 border-b border-white/10">
                    <div class="font-bold text-sm text-white tracking-wider flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-white shadow-[0_0_10px_rgba(255,255,255,0.8)]"></span> MAD BGMI MENU
                    </div>
                    <button onclick="toggleMenu()" class="text-zinc-400 hover:text-white text-lg cursor-pointer">✕</button>
                </div>
                <nav class="space-y-2 text-xs font-mono">
                    <div class="text-[10px] text-zinc-500 uppercase tracking-widest px-3 pt-2">Main Navigation</div>
                    <a href="/dashboard" class="w-full text-left px-3.5 py-3 rounded-xl hover:bg-white/10 text-zinc-300 hover:text-white transition flex items-center gap-3 block"><span>📊</span> Real-Time Dashboard</a>
                    <a href="/attack" class="w-full text-left px-3.5 py-3 rounded-xl hover:bg-white/10 text-zinc-300 hover:text-white transition flex items-center gap-3 block"><span>⚡</span> Attack Command Hub</a>
                    <a href="/api" class="w-full text-left px-3.5 py-3 rounded-xl hover:bg-white/10 text-zinc-300 hover:text-white transition flex items-center gap-3 block"><span>🔌</span> API Access</a>

                    <div class="text-[10px] text-zinc-500 uppercase tracking-widest px-3 pt-4">Shop & Support</div>
                    <a href="/pricing" class="w-full text-left px-3.5 py-3 rounded-xl hover:bg-white/10 text-zinc-300 hover:text-white transition flex items-center gap-3 block"><span>💎</span> Purchase Plans</a>
                    <a href="/support" class="w-full text-left px-3.5 py-3 rounded-xl hover:bg-white/10 text-zinc-300 hover:text-white transition flex items-center gap-3 block"><span>🎧</span> Contact Support</a>
                </nav>
            </div>
            <div class="pt-4 border-t border-white/10 text-xs text-zinc-500 font-mono flex items-center justify-between">
                <span>Authenticated</span>
                <span id="menu-username" class="text-emerald-400 font-bold">Guest</span>
            </div>
        </div>
        <div class="flex-1" onclick="toggleMenu()"></div>
    </div>

    <main id="main-view" class="flex-1 flex flex-col items-center justify-start p-4 md:p-8 relative z-10 max-w-md md:max-w-xl mx-auto w-full space-y-6"></main>

    <footer class="py-6 text-center text-xs text-zinc-600 font-mono border-t border-white/5 relative z-10 bg-[#070709]/80 backdrop-blur-md">
        MadBgmi.st · MAD BGMI © 2022 - 2026
    </footer>

    <script>
        const API_URL = 'https://api.madstresser.online';
        const ATTACK_PROXY_URL = 'https://attack.madstresser.online/trigger';

        function normalizePath(p) {
            if (!p || p === '/index.html') return '/';
            return p.length > 1 && p.endsWith('/') ? p.slice(0, -1) : p;
        }

        function isAuthenticated() {
            return Boolean(currentUser && localStorage.getItem('mad_token'));
        }

        let currentView = normalizePath(window.location.pathname);
        let liveChartInstance = null;
        let statsInterval = null;
        let currentUser = '';
        let currentPlan = 'Mica Free'; // Keep track of plan
        let selectedMethod = 'UDP-MAD';
        let isGlobalAttacking = false; 

        function esc(s) {
            return String(s ?? '').replace(/[&<>"']/g, c => ({
                '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
            }[c]));
        }

        function setUserLabels(name) {
            const d = document.getElementById('dropdown-username');
            const m = document.getElementById('menu-username');
            if (d) d.innerText = name || 'Guest';
            if (m) m.innerText = name || 'Guest';
        }

        async function apiFetch(path, opts = {}, timeoutMs = 15000) {
            const ctrl = new AbortController();
            const t = setTimeout(() => ctrl.abort(), timeoutMs);
            try {
                return await fetch(`${API_URL}${path}`, { ...opts, signal: ctrl.signal });
            } finally {
                clearTimeout(t);
            }
        }

        window.addEventListener('popstate', () => {
            currentView = normalizePath(window.location.pathname);
            render();
        });

        window.addEventListener('DOMContentLoaded', () => {
            const savedToken = localStorage.getItem('mad_token');
            const savedUser  = localStorage.getItem('mad_user');
            const isOwner    = localStorage.getItem('mad_owner') === '1';
            const plan       = localStorage.getItem('mad_plan');
            
            if (savedToken && savedUser) {
                currentUser = savedUser;
                currentPlan = plan || 'Mica Free';
                setUserLabels(savedUser);
                if (isOwner) {
                    const ownerLink = document.getElementById('owner-link');
                    if (ownerLink) ownerLink.classList.remove('hidden');
                }
            }

            const container = document.getElementById('canvas-container');
            if (container && window.THREE) {
                const scene = new THREE.Scene();
                const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
                const renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true });
                renderer.setSize(window.innerWidth, window.innerHeight);
                container.appendChild(renderer.domElement);

                const geometry = new THREE.IcosahedronGeometry(3.5, 2);
                const material = new THREE.MeshBasicMaterial({ color: 0x8888aa, wireframe: true, transparent: true, opacity: 0.28 });
                const sphere = new THREE.Mesh(geometry, material);
                scene.add(sphere);

                camera.position.z = 6;
                let mouseX = 0, mouseY = 0;
                window.addEventListener('mousemove', (e) => {
                    mouseX = (e.clientX - window.innerWidth / 2) * 0.0005;
                    mouseY = (e.clientY - window.innerHeight / 2) * 0.0005;
                });

                (function animate() {
                    requestAnimationFrame(animate);
                    sphere.rotation.x += 0.0003 + (mouseY * 0.2);
                    sphere.rotation.y += 0.0005 + (mouseX * 0.2);
                    renderer.render(scene, camera);
                })();

                window.addEventListener('resize', () => {
                    camera.aspect = window.innerWidth / window.innerHeight;
                    camera.updateProjectionMatrix();
                    renderer.setSize(window.innerWidth, window.innerHeight);
                });
            }

            render();
        });

        function initScrollReveal() {
            const observer = new IntersectionObserver((entries, obs) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('revealed');
                    }
                });
            }, { threshold: 0.1 });

            document.querySelectorAll('.reveal-on-scroll').forEach(el => observer.observe(el));
        }
        function toggleMenu() { document.getElementById('side-menu').classList.toggle('hidden'); }
        function closeMenu() { document.getElementById('side-menu').classList.add('hidden'); }
        function toggleProfileDropdown() { document.getElementById('profile-dropdown').classList.toggle('hidden'); }

        const PROTECTED_ROUTES = ['/dashboard', '/attack', '/api', '/owner'];

        document.addEventListener('click', (e) => {
            const link = e.target.closest('a');
            if (link && link.getAttribute('href') && link.getAttribute('href').startsWith('/')) {
                e.preventDefault();
                let path = normalizePath(link.getAttribute('href'));
                if (PROTECTED_ROUTES.includes(path) && !isAuthenticated()) {
                    path = '/';
                }
                window.history.pushState({}, '', path);
                currentView = path;
                render();
                closeMenu();
                document.getElementById('profile-dropdown').classList.add('hidden');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }
        });

        async function handleAuth(usernameId, passwordId, action, emailId) {
            const username = document.getElementById(usernameId).value.trim();
            const password = document.getElementById(passwordId).value;
            if (!username || !password) return alert("Please enter a username and password.");

            const payload = { username, password };
            let endpoint = 'login';

            if (action === 'register') {
                const email = document.getElementById(emailId)?.value?.trim();
                if (!email) return alert("Please enter an email.");
                payload.email = email;
                endpoint = 'register';
            }

            try {
                const r = await apiFetch(`/api/${endpoint}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload),
                });
                const data = await r.json().catch(() => ({}));

                if (!r.ok) return alert(data.error || "Authentication failed.");

                if (action === 'register') {
                    alert("Account created. Please log in.");
                    window.history.pushState({}, '', '/login');
                    currentView = '/login';
                    render();
                    return;
                }

                localStorage.setItem('mad_token', data.token);
                localStorage.setItem('mad_user', data.username);
                localStorage.setItem('mad_owner', data.is_owner ? '1' : '0');
                localStorage.setItem('mad_plan', data.plan); // Save plan!
                
                currentUser = data.username;
                currentPlan = data.plan;
                setUserLabels(currentUser);
                
                if (data.is_owner) {
                    const ownerLink = document.getElementById('owner-link');
                    if (ownerLink) ownerLink.classList.remove('hidden');
                }

                alert(`Success! Welcome ${currentUser}`);
                
                window.history.pushState({}, '', '/dashboard');
                currentView = '/dashboard';
                render();
            } catch (e) {
                console.error("Backend connection failed", e);
                alert("Cannot connect to the server. Is your Cloudflare tunnel still running?");
            }
        }

        function logout() {
            localStorage.removeItem('mad_token');
            localStorage.removeItem('mad_user');
            localStorage.removeItem('mad_owner');
            localStorage.removeItem('mad_plan'); // Remove plan on logout
            currentUser = '';
            currentPlan = 'Mica Free';
            setUserLabels('');
            const ownerLink = document.getElementById('owner-link');
            if (ownerLink) ownerLink.classList.add('hidden');
            closeMenu();
            window.history.pushState({}, '', '/login');
            currentView = '/login';
            render();
        }

        function render() {
            const main = document.getElementById('main-view');
            const menuBtnContainer = document.getElementById('menu-btn-container');
            if (!main) return;

            currentView = normalizePath(currentView);
            const loggedIn = isAuthenticated();

            if (PROTECTED_ROUTES.includes(currentView) && !loggedIn) {
                currentView = '/';
                window.history.replaceState({}, '', '/');
            }

            if (currentView === '/' || currentView === '/login' || currentView === '/register' || !loggedIn) {
                menuBtnContainer.innerHTML = '';
                closeMenu();
            } else {
                menuBtnContainer.innerHTML = `
                    <button onclick="toggleMenu()" class="artic-btn w-10 h-10 flex-col items-center justify-center gap-1.5 cursor-pointer transition flex">
                        <span class="w-4 h-0.5 bg-white rounded-full"></span>
                        <span class="w-4 h-0.5 bg-white rounded-full"></span>
                        <span class="w-4 h-0.5 bg-white rounded-full"></span>
                    </button>
                `;
            }

            if (currentView === '/login') main.innerHTML = renderLogin();
            else if (currentView === '/register') main.innerHTML = renderRegister();
            else if (currentView === '/pricing') main.innerHTML = renderPricing();
            else if (currentView === '/attack') main.innerHTML = renderAttackHub();
            else if (currentView === '/support') main.innerHTML = renderSupport();
            else if (currentView === '/api') main.innerHTML = renderApiPage();
            else if (currentView === '/owner') main.innerHTML = renderOwnerPanel();
            else if (currentView === '/dashboard') main.innerHTML = renderDashboard();
            else main.innerHTML = renderHome();

            if (currentView === '/dashboard' || currentView === '/attack') {
                setTimeout(() => { 
                    if(currentView === '/dashboard') initRealtimeChart(); 
                    startStatsPolling(); 
                }, 50);
            } else {
                stopStatsPolling();
                if (liveChartInstance) { liveChartInstance.destroy(); liveChartInstance = null; }
            }
            setTimeout(initScrollReveal, 100);
        }

        function renderHome() {
            return `
                <div class="w-full space-y-16 pt-4 pb-20">
                    <div class="space-y-6 text-center reveal-on-scroll">
                        <h1 class="text-4xl md:text-5xl font-black text-white tracking-tight leading-tight">
                            MAD L4 & L7<br>machine — IP<br>Stresser & Booster<br>Panel
                        </h1>
                        <p class="text-sm md:text-base text-zinc-400 max-w-lg mx-auto leading-relaxed">
                            The ultimate IP stresser and booter panel built for authorized L4, L7, and Telegram stress testing. With 40+ battle-tested methods, one-click testing, a full-featured API, and convenient crypto payments, everything you need for controlled infrastructure testing is brought together in one streamlined platform.
                        </p>
                        <div class="pt-4">
                            <a href="/login" class="artic-btn px-8 py-4 text-sm font-extrabold tracking-wider shadow-[0_0_35px_rgba(255,255,255,0.25)] rounded-2xl bg-gradient-to-r from-white via-zinc-200 to-zinc-400 text-black hover:from-white hover:to-white transition-all transform hover:-translate-y-0.5 inline-flex items-center gap-2 border border-white/40"><span>⚡</span> <span>Unleash now</span></a>
                        </div>
                    </div>

                    <div class="grid grid-cols-2 bg-[#0a0a0c] border border-white/10 rounded-3xl overflow-hidden text-center font-mono reveal-on-scroll">
                        <div class="p-8 border-b border-r border-white/10 space-y-2">
                            <div class="text-3xl font-black text-white">40+</div>
                            <div class="text-[10px] text-zinc-500 tracking-widest uppercase">Stress Methods</div>
                        </div>
                        <div class="p-8 border-b border-white/10 space-y-2">
                            <div class="text-3xl font-black text-white">3</div>
                            <div class="text-[10px] text-zinc-500 tracking-widest uppercase">Vectors · L4 / L7 / Bot</div>
                        </div>
                        <div class="p-8 border-r border-white/10 space-y-2">
                            <div class="text-3xl font-black text-white">&lt;1s</div>
                            <div class="text-[10px] text-zinc-500 tracking-widest uppercase">Launch Time</div>
                        </div>
                        <div class="p-8 space-y-2">
                            <div class="text-3xl font-black text-white">24/7</div>
                            <div class="text-[10px] text-zinc-500 tracking-widest uppercase">Network Uptime</div>
                        </div>
                    </div>

                    <div class="text-center space-y-3 pt-6 reveal-on-scroll">
                        <h2 class="text-3xl font-bold text-white">Why MAD BGMI?</h2>
                        <p class="text-sm text-zinc-400 max-w-xs mx-auto">Heavy hitting power, clear limits, and a panel that gets out of your way.</p>
                    </div>

                    <div class="space-y-6">
                        <div class="artic-card p-8 text-center space-y-6 reveal-on-scroll">
                            <div class="w-16 h-16 bg-white/5 border border-white/10 rounded-2xl mx-auto flex items-center justify-center text-2xl">⚡</div>
                            <div class="space-y-3">
                                <h3 class="text-xl font-bold text-white">Ever-evolving L7</h3>
                                <p class="text-xs text-zinc-400 leading-relaxed max-w-sm mx-auto">Layer 7 with rate, HTTP verbs, GEO proxies, and method list with descriptions — tuned to your plan.</p>
                            </div>
                        </div>

                        <div class="artic-card p-8 text-center space-y-6 reveal-on-scroll">
                            <div class="w-16 h-16 bg-white/5 border border-white/10 rounded-2xl mx-auto flex items-center justify-center text-2xl">⚙️</div>
                            <div class="space-y-3">
                                <h3 class="text-xl font-bold text-white">Precision L4</h3>
                                <p class="text-xs text-zinc-400 leading-relaxed max-w-sm mx-auto">Host/port stress with concurrents and duration caps enforced server-side — no guesswork.</p>
                            </div>
                        </div>

                        <div class="artic-card p-8 text-center space-y-6 reveal-on-scroll">
                            <div class="w-16 h-16 bg-white/5 border border-white/10 rounded-2xl mx-auto flex items-center justify-center text-2xl">🛡️</div>
                            <div class="space-y-3">
                                <h3 class="text-xl font-bold text-white">Bypass & Shield Test</h3>
                                <p class="text-xs text-zinc-400 leading-relaxed max-w-sm mx-auto">Evaluate anti-DDoS mitigation defenses with custom HTTP headers, user-agents, and TCP handshake adjustments.</p>
                            </div>
                        </div>

                        <div class="artic-card p-8 text-center space-y-6 reveal-on-scroll">
                            <div class="w-16 h-16 bg-white/5 border border-white/10 rounded-2xl mx-auto flex items-center justify-center text-2xl">⚡</div>
                            <div class="space-y-3">
                                <h3 class="text-xl font-bold text-white">UDP Blast & RakNet</h3>
                                <p class="text-xs text-zinc-400 leading-relaxed max-w-sm mx-auto">High-throughput UDP socket amplification designed for game server game-state verification and load testing.</p>
                            </div>
                        </div>
                    </div>

                    <div class="text-center space-y-3 pt-6 reveal-on-scroll">
                        <h2 class="text-3xl font-bold text-white">Subscription Pricing</h2>
                        <p class="text-sm text-zinc-400 max-w-xs mx-auto">Flexible plans engineered for every scale of testing.</p>
                    </div>

                    <div class="grid grid-cols-1 gap-6">
                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between reveal-on-scroll">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-zinc-500">MICA PLAN</div>
                                <div class="text-2xl font-bold text-white">$0 <span class="text-xs text-zinc-500 font-normal">/ lifetime</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 30s max time</li>
                                    <li>✔ 1 concurrent test</li>
                                    <li>✖ API access</li>
                                </ul>
                            </div>
                            <a href="/register" class="artic-btn w-full py-2.5 text-xs text-center block">Get Started</a>
                        </div>

                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between border-white/20 bg-zinc-900/40 reveal-on-scroll">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-emerald-400">FLAME 1</div>
                                <div class="text-2xl font-bold text-white">₹600 <span class="text-xs text-zinc-500 font-normal">/ month</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 1 Concurrent</li>
                                    <li>✔ 100s max time</li>
                                    <li>✖ No API access</li>
                                </ul>
                            </div>
                            <a href="https://t.me/MADSTRESSOR" target="_blank" class="artic-btn w-full py-3 text-xs font-semibold text-center block">Buy Plan</a>
                        </div>

                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between border-white/20 bg-zinc-900/40 reveal-on-scroll">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-emerald-400">FLAME 2</div>
                                <div class="text-2xl font-bold text-white">₹4500 <span class="text-xs text-zinc-500 font-normal">/ month</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 5 Concurrents</li>
                                    <li>✔ 200s max time</li>
                                    <li>✔ API Access</li>
                                </ul>
                            </div>
                            <a href="https://t.me/MADSTRESSOR" target="_blank" class="artic-btn w-full py-3 text-xs font-semibold text-center block">Buy Plan</a>
                        </div>
                    </div>
                </div>
            `;
        }

        function renderDashboard() {
            if (!isAuthenticated()) return renderHome();
            const displayName = currentUser ? esc(currentUser) : 'Guest';
            return `
                <div class="w-full space-y-6 py-4">
                    <div class="space-y-1">
                        <h2 class="text-2xl font-extrabold text-white">Dashboard</h2>
                        <p class="text-xs text-zinc-400">Welcome back, <span class="text-white font-bold">${displayName}</span>.</p>
                    </div>

                    <div id="stats-status" class="text-[10px] font-mono text-zinc-500">connecting…</div>

                    <div class="artic-card p-6 flex items-center justify-between">
                        <div>
                            <div id="stat-users" class="text-3xl font-black text-white">—</div>
                            <div class="text-xs text-zinc-500 font-mono pt-1">Total Users</div>
                        </div>
                        <div class="w-12 h-12 rounded-xl bg-zinc-900 border border-white/10 flex items-center justify-center text-xl">👤</div>
                    </div>

                    <div class="artic-card p-6 flex items-center justify-between">
                        <div>
                            <div id="stat-running" class="text-3xl font-black text-white">—</div>
                            <div class="text-xs text-zinc-500 font-mono pt-1">Running Attacks</div>
                        </div>
                        <div class="w-12 h-12 rounded-xl bg-zinc-900 border border-white/10 flex items-center justify-center text-xl">⚡</div>
                    </div>

                    <div class="artic-card p-6 flex items-center justify-between">
                        <div>
                            <div id="stat-total" class="text-3xl font-black text-white">—</div>
                            <div class="text-xs text-zinc-500 font-mono pt-1">Total Attacks</div>
                        </div>
                        <div class="w-12 h-12 rounded-xl bg-zinc-900 border border-white/10 flex items-center justify-center text-xl">🔥</div>
                    </div>

                    <div class="artic-card p-6 space-y-4">
                        <h3 class="text-xs font-mono text-zinc-500 tracking-wider">ACCOUNT INFO</h3>
                        <div class="space-y-3 text-xs font-mono">
                            <div class="flex justify-between py-1.5 border-b border-white/5"><span class="text-zinc-400">Plan Name</span><span class="text-white font-bold">${currentPlan}</span></div>
                            <div class="flex justify-between py-1.5 border-b border-white/5"><span class="text-zinc-400">Max Boot Time</span><span class="text-white">${currentPlan === 'Mica Free' ? '30s' : (currentPlan.includes('FLAME 1') ? '100s' : '200s')}</span></div>
                            <div class="flex justify-between py-1.5 border-b border-white/5"><span class="text-zinc-400">Concurrents</span><span class="text-white">${currentPlan === 'Mica Free' ? '1' : (currentPlan.includes('FLAME 1') ? '1' : (currentPlan.includes('FLAME 2') ? '5' : (currentPlan.includes('MAD PRO 3') ? '3' : '7')))}</span></div>
                            <div class="flex justify-between py-1.5 border-b border-white/5"><span class="text-zinc-400">API Access</span><span class="${currentPlan === 'Mica Free' || currentPlan === 'FLAME 1' ? 'text-rose-400' : 'text-emerald-400'} font-bold">${currentPlan === 'Mica Free' || currentPlan === 'FLAME 1' ? '✕' : '✓'}</span></div>
                            <div class="flex justify-between py-1.5"><span class="text-zinc-400">Expiration</span><span class="text-white">Lifetime</span></div>
                        </div>
                    </div>

                    <div class="artic-card p-6 space-y-4">
                        <div class="flex items-center justify-between">
                            <h3 class="text-xs font-mono text-zinc-500 tracking-wider">ATTACK GRAPH</h3>
                            <span class="text-[10px] bg-white/10 text-zinc-300 px-2 py-0.5 rounded font-mono">Live</span>
                        </div>
                        <div class="h-64 bg-zinc-900/50 rounded-xl p-3 border border-white/5 relative">
                            <canvas id="realtimeChart"></canvas>
                        </div>
                    </div>
                </div>
            `;
        }

        function initRealtimeChart() {
            const ctx = document.getElementById('realtimeChart')?.getContext('2d');
            if (!ctx) return;
            if (liveChartInstance) liveChartInstance.destroy();

            liveChartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: [],
                    datasets: [{
                        label: 'Active Attacks',
                        data: [],
                        borderColor: '#ffffff',
                        backgroundColor: 'rgba(255, 255, 255, 0.08)',
                        borderWidth: 2,
                        fill: true,
                        tension: 0.4,
                        pointRadius: 3,
                        pointBackgroundColor: '#ffffff'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        x: { grid: { color: 'rgba(255, 255, 255, 0.05)' }, ticks: { color: '#a1a1aa', font: { family: 'monospace', size: 10 } } },
                        y: { grid: { color: 'rgba(255, 255, 255, 0.05)' }, ticks: { color: '#a1a1aa', font: { family: 'monospace', size: 10 } }, beginAtZero: true }
                    }
                }
            });
        }

        async function pullStats() {
            const statusEl = document.getElementById('stats-status');
            const uEl = document.getElementById('stat-users');
            const rEl = document.getElementById('stat-running');
            const tEl = document.getElementById('stat-total');
            
            try {
                const r = await apiFetch('/api/stats');
                const data = await r.json().catch(() => ({}));
                if (!r.ok) throw new Error(data.error || 'stats failed');

                const totalUsers   = data.total_users    ?? 0;
                const running      = data.running_attacks ?? 0;
                const totalAttacks = data.total_attacks  ?? 0;

                const wasAttacking = isGlobalAttacking;
                isGlobalAttacking = running > 0;

                if (wasAttacking !== isGlobalAttacking && currentView === '/attack') {
                    const launchBtn = document.getElementById('launch-btn');
                    if (launchBtn) {
                        if (isGlobalAttacking) {
                            launchBtn.disabled = true;
                            launchBtn.innerHTML = `<span>Network Under Test</span><span class="text-rose-400">⏳</span>`;
                            launchBtn.className = "w-full py-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-400 text-xs font-bold flex items-center justify-between px-5 cursor-not-allowed transition";
                        } else {
                            launchBtn.disabled = false;
                            launchBtn.innerHTML = `<span>Launch attack</span><svg class="w-4 h-4 text-indigo-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>`;
                            launchBtn.className = "w-full py-3 rounded-xl bg-[#1a1b26] border border-indigo-500/30 text-white text-xs font-bold flex items-center justify-between px-5 hover:bg-[#232533] transition";
                        }
                    }
                }

                if (statusEl) {
                    statusEl.innerText = 'live';
                    statusEl.className = 'text-[10px] font-mono text-emerald-400';
                }
                if (uEl) uEl.innerText = Number(totalUsers).toLocaleString();
                if (rEl) rEl.innerText = Number(running).toLocaleString();
                if (tEl) tEl.innerText = Number(totalAttacks).toLocaleString();

                if (liveChartInstance) {
                    const label = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
                    liveChartInstance.data.labels.push(label);
                    liveChartInstance.data.datasets[0].data.push(running);
                    if (liveChartInstance.data.labels.length > 20) {
                        liveChartInstance.data.labels.shift();
                        liveChartInstance.data.datasets[0].data.shift();
                    }
                    liveChartInstance.update('none');
                }
            } catch (e) {
                if (statusEl) {
                    statusEl.innerText = 'offline';
                    statusEl.className = 'text-[10px] font-mono text-rose-400';
                }
            }
        }

        function startStatsPolling() {
            stopStatsPolling();
            pullStats();
            statsInterval = setInterval(pullStats, 5000);
        }
        function stopStatsPolling() {
            if (statsInterval) { clearInterval(statsInterval); statsInterval = null; }
        }

        // --- ATTACK HUB LOGIC ---
        function toggleMethodMenu() {
            const menu = document.getElementById('method-list-menu');
            if (menu) menu.classList.toggle('hidden');
        }

        function selectMethod(val, name) {
            selectedMethod = val;
            document.getElementById('method-display').innerText = name;
            toggleMethodMenu();
        }

        function renderAttackHub() {
            const isDisabled = isGlobalAttacking;
            const btnClass = isDisabled 
                ? "w-full py-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-400 text-xs font-bold flex items-center justify-between px-5 cursor-not-allowed transition"
                : "w-full py-3 rounded-xl bg-[#1a1b26] border border-indigo-500/30 text-white text-xs font-bold flex items-center justify-between px-5 hover:bg-[#232533] transition";
            const btnContent = isDisabled
                ? `<span>Network Under Test</span><span class="text-rose-400">⏳</span>`
                : `<span>Launch attack</span><svg class="w-4 h-4 text-indigo-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>`;

            return `
                <div class="w-full space-y-4 py-2">
                    <div class="space-y-1">
                        <h2 class="text-xl font-extrabold text-white">Attack hub</h2>
                    </div>

                    <div class="artic-card p-4 space-y-3">
                        <div>
                            <label class="text-[10px] font-bold text-zinc-300">Target IP <span class="text-indigo-400">*</span></label>
                            <input type="text" id="dash-ip" class="artic-input w-full px-3 py-2 mt-1 text-sm placeholder-zinc-600" placeholder="198.51.100.42">
                        </div>

                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="text-[10px] font-bold text-zinc-300">Port</label>
                                <input type="number" id="dash-port" class="artic-input w-full px-3 py-2 mt-1 text-sm placeholder-zinc-600" value="80">
                            </div>
                            <div>
                                <label class="text-[10px] font-bold text-zinc-300">Method</label>
                                <div class="relative mt-1">
                                    <button onclick="toggleMethodMenu()" class="artic-input w-full px-3 py-2 flex items-center justify-between text-left h-[38px]">
                                        <span id="method-display" class="text-xs font-semibold text-white">BGMI</span>
                                        <svg class="w-3 h-3 text-zinc-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                                    </button>
                                    
                                    <div id="method-list-menu" class="hidden absolute z-50 w-[200px] right-0 mt-1 bg-[#0f0f13] border border-white/10 rounded-xl shadow-2xl overflow-hidden">
                                        <div class="p-1 space-y-0.5">
                                            <div onclick="selectMethod('BGMI', 'BGMI')" class="p-2 rounded-lg hover:bg-white/5 cursor-pointer text-xs font-semibold text-white flex justify-between">
                                                <span>BGMI</span>
                                                <span class="text-[9px] font-mono text-emerald-400 bg-emerald-400/10 px-1.5 rounded">ALL</span>
                                            </div>
                                            <div onclick="selectMethod('UDP-MAD', 'UDP-MAD')" class="p-2 rounded-lg hover:bg-white/5 cursor-pointer text-xs font-semibold text-white">UDP-MAD</div>
                                            <div onclick="selectMethod('UDP-THOR', 'UDP-THOR')" class="p-2 rounded-lg hover:bg-white/5 cursor-pointer text-xs font-semibold text-white">UDP-THOR</div>
                                            <div onclick="selectMethod('UDP-FLOODER', 'UDP-FLOODER')" class="p-2 rounded-lg hover:bg-white/5 cursor-pointer text-xs font-semibold text-white">UDP-FLOODER</div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="pt-1">
                            <label class="text-[10px] font-bold text-zinc-300 flex items-center justify-between">
                                <span>Duration (Max 30s)</span>
                                <span class="text-indigo-400 font-normal">30s</span>
                            </label>
                            <div class="flex items-center gap-3 mt-1">
                                <input type="number" id="dash-time" class="artic-input w-16 text-center px-2 py-1.5 text-xs font-bold" value="30" readonly>
                                <input type="range" min="30" max="30" value="30" class="flex-1 accent-indigo-500 cursor-not-allowed opacity-50" disabled>
                            </div>
                        </div>

                        <div class="pt-1">
                            <label class="text-[10px] font-bold text-zinc-300 flex items-center justify-between">
                                <span>Concurrents (Max 1)</span>
                                <span class="text-indigo-400 font-normal">1</span>
                            </label>
                            <div class="flex items-center gap-3 mt-1">
                                <input type="number" class="artic-input w-16 text-center px-2 py-1.5 text-xs font-bold" value="1" readonly>
                                <input type="range" min="1" max="1" value="1" class="flex-1 accent-zinc-600 cursor-not-allowed" disabled>
                            </div>
                        </div>

                        <div class="pt-2">
                            <button id="launch-btn" onclick="dispatchAttackLive()" class="${btnClass}">
                                ${btnContent}
                            </button>
                        </div>
                        
                        <div id="dash-res" class="p-2 bg-zinc-900 rounded-lg text-zinc-300 font-mono text-[10px] hidden border border-white/5"></div>
                    </div>
                </div>
            `;
        }

        function renderPricing() {
            return `
                <div class="w-full space-y-6 py-6">
                    <div class="space-y-2 text-center">
                        <h2 class="text-3xl font-bold text-white tracking-tight">Pricing Plans</h2>
                        <p class="text-xs md:text-sm text-zinc-400">Choose the concurrency and duration limits that fit your tests.</p>
                    </div>
                    <div class="grid grid-cols-1 gap-4">
                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-zinc-500">MICA PLAN</div>
                                <div class="text-2xl font-bold text-white">$0 <span class="text-xs text-zinc-500 font-normal">/ lifetime</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 30s max time</li>
                                    <li>✔ 1 concurrent test</li>
                                    <li>✖ API access</li>
                                </ul>
                            </div>
                            <a href="/register" class="artic-btn w-full py-2.5 text-xs text-center block">Get Started</a>
                        </div>
                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between border-white/20 bg-zinc-900/40">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-emerald-400">FLAME 1</div>
                                <div class="text-2xl font-bold text-white">₹600 <span class="text-xs text-zinc-500 font-normal">/ month</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 1 Concurrent</li>
                                    <li>✔ 100s max time</li>
                                    <li>✖ No API access</li>
                                </ul>
                            </div>
                            <a href="https://t.me/MADSTRESSOR" target="_blank" class="artic-btn w-full py-3 text-xs font-semibold text-center block">Buy Plan</a>
                        </div>
                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between border-white/20 bg-zinc-900/40">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-emerald-400">FLAME 2</div>
                                <div class="text-2xl font-bold text-white">₹4500 <span class="text-xs text-zinc-500 font-normal">/ month</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 5 Concurrents</li>
                                    <li>✔ 200s max time</li>
                                    <li>✔ API Access</li>
                                </ul>
                            </div>
                            <a href="https://t.me/MADSTRESSOR" target="_blank" class="artic-btn w-full py-3 text-xs font-semibold text-center block">Buy Plan</a>
                        </div>
                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between border-white/20 bg-zinc-900/40">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-emerald-400">MAD PRO 3</div>
                                <div class="text-2xl font-bold text-white">₹2000 <span class="text-xs text-zinc-500 font-normal">/ month</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 3 Concurrents</li>
                                    <li>✔ 200s max time</li>
                                    <li>✔ API Access</li>
                                </ul>
                            </div>
                            <a href="https://t.me/MADSTRESSOR" target="_blank" class="artic-btn w-full py-3 text-xs font-semibold text-center block">Buy Plan</a>
                        </div>
                        <div class="artic-card p-6 space-y-4 flex flex-col justify-between border-white/20 bg-zinc-900/40">
                            <div class="space-y-3">
                                <div class="text-[10px] font-mono text-emerald-400">MAD PRO 7</div>
                                <div class="text-2xl font-bold text-white">₹6000 <span class="text-xs text-zinc-500 font-normal">/ month</span></div>
                                <ul class="space-y-2 text-xs text-zinc-300 font-mono">
                                    <li>✔ 7 Concurrents</li>
                                    <li>✔ 200s max time</li>
                                    <li>✔ API Access</li>
                                </ul>
                            </div>
                            <a href="https://t.me/MADSTRESSOR" target="_blank" class="artic-btn w-full py-3 text-xs font-semibold text-center block">Buy Plan</a>
                        </div>
                    </div>
                </div>
            `;
        }

        function renderSupport() {
            return `
                <div class="artic-card p-6 space-y-4 max-w-md w-full my-auto text-center">
                    <h3 class="text-lg font-bold text-white">Contact & Support</h3>
                    <p class="text-xs text-zinc-400">Reach out via our official Telegram channel or directly to the owner.</p>
                    
                    <div class="p-3 bg-zinc-900 rounded-xl font-mono text-sm text-zinc-200 mt-2">
                        https://t.me/MADSTRESSOR
                    </div>
                    
                    <div class="pt-4 flex flex-col gap-3">
                        <a href="https://t.me/MADSTRESSOR" target="_blank" class="w-full py-3 rounded-xl bg-indigo-500/20 border border-indigo-500/30 text-white text-xs font-bold hover:bg-indigo-500/30 transition flex items-center justify-center gap-2">
                            <span>💬</span> Contact Support (Channel)
                        </a>
                        <a href="https://t.me/FOUNDEROFMAD" target="_blank" class="w-full py-3 rounded-xl bg-amber-500/20 border border-amber-500/30 text-white text-xs font-bold hover:bg-amber-500/30 transition flex items-center justify-center gap-2">
                            <span>👑</span> Contact Owner (@FOUNDEROFMAD)
                        </a>
                    </div>
                </div>
            `;
        }

        // --- NEW: API DOCUMENTATION PAGE ---
        function renderApiPage() {
            const hasApiAccess = currentPlan !== 'Mica Free' && currentPlan !== 'FLAME 1';
            
            return `
                <div class="w-full space-y-6 py-4">
                    <div class="space-y-1">
                        <h2 class="text-2xl font-extrabold text-white">API Access</h2>
                        <p class="text-xs text-zinc-400">Use our API to automate your testing.</p>
                    </div>

                    <div class="artic-card p-6 space-y-4 border-white/10">
                        <h3 class="text-xs font-mono text-zinc-500 tracking-wider">GENERATE TOKEN</h3>
                        ${hasApiAccess ? `
                            <p class="text-xs text-emerald-400">Your plan supports API access.</p>
                            <button onclick="generateApiKey()" class="artic-btn w-full py-2.5 text-xs font-bold text-black bg-white hover:bg-gray-200">Generate API Token</button>
                            <div id="api-key-display" class="p-3 bg-black rounded-xl font-mono text-xs text-emerald-400 border border-white/10 break-all hidden mt-2"></div>
                        ` : `
                            <p class="text-xs text-rose-400">Your current plan (${currentPlan}) does not support API access.</p>
                            <a href="/pricing" class="artic-btn w-full py-2.5 text-xs font-bold text-black bg-rose-400 hover:bg-rose-300 mt-2 inline-block text-center">Upgrade Plan to Unlock API</a>
                        `}
                    </div>

                    <div class="artic-card p-6 space-y-4">
                        <h3 class="text-xs font-mono text-zinc-500 tracking-wider">API ENDPOINTS</h3>
                        
                        <div class="space-y-4">
                            <div>
                                <span class="text-[10px] font-mono text-emerald-400 bg-emerald-400/10 px-1.5 rounded py-0.5">POST</span>
                                <code class="text-xs text-white font-bold ml-2">https://attack.madstresser.online/trigger</code>
                                <p class="text-[10px] text-zinc-400 mt-1">Launch an attack (Requires Bearer token in headers).</p>
                                <div class="code-block mt-2 text-indigo-300">{
  "target": "198.51.100.42",
  "port": 80,
  "duration": 30,
  "method": "BGMI"
}</div>
                            </div>
                            
                            <div class="pt-4 border-t border-white/5">
                                <span class="text-[10px] font-mono text-blue-400 bg-blue-400/10 px-1.5 rounded py-0.5">GET</span>
                                <code class="text-xs text-white font-bold ml-2">https://api.madstresser.online/api/stats</code>
                                <p class="text-[10px] text-zinc-400 mt-1">Check health, running attacks, and total users.</p>
                            </div>
                        </div>
                    </div>

                    <div class="artic-card p-6 space-y-4">
                        <h3 class="text-xs font-mono text-zinc-500 tracking-wider">AVAILABLE METHODS</h3>
                        <div class="grid grid-cols-2 gap-2 text-xs font-mono">
                            <div class="p-2 bg-zinc-900 rounded border border-white/5">BGMI (ALL)</div>
                            <div class="p-2 bg-zinc-900 rounded border border-white/5">UDP-MAD</div>
                            <div class="p-2 bg-zinc-900 rounded border border-white/5">UDP-THOR</div>
                            <div class="p-2 bg-zinc-900 rounded border border-white/5">UDP-FLOODER</div>
                        </div>
                    </div>
                </div>
            `;
        }

        function renderOwnerPanel() {
            const isOwner = localStorage.getItem('mad_owner') === '1';
            if (!isOwner) {
                window.history.pushState({}, '', '/dashboard');
                currentView = '/dashboard';
                render();
                return '';
            }

            return `
                <div class="w-full space-y-6 py-4">
                    <div class="space-y-1 text-center">
                        <h2 class="text-2xl font-extrabold text-amber-400 flex items-center justify-center gap-2">👑 Owner Control Panel</h2>
                        <p class="text-xs text-zinc-400">Manage your API keys and monitor the network.</p>
                    </div>

                    <div class="artic-card p-6 space-y-4 border-amber-500/20">
                        <h3 class="text-xs font-mono text-zinc-500 tracking-wider">YOUR OWNER KEY</h3>
                        <p class="text-xs text-zinc-400">Use this key to interact with the MadStress API programmatically. Do not share this.</p>
                        <div id="owner-key-display" class="p-3 bg-black rounded-xl font-mono text-xs text-amber-400 border border-white/10 break-all">
                            Click 'Generate' to create a key.
                        </div>
                        <button onclick="generateOwnerKey()" class="artic-btn w-full py-2.5 text-xs font-bold text-black bg-amber-400 hover:bg-amber-300">Generate Owner Key</button>
                    </div>
                </div>
            `;
        }

        // --- UPDATED KEY GENERATOR ---
        async function generateApiKey() {
            const token = localStorage.getItem('mad_token');
            const display = document.getElementById('api-key-display');
            if (!display) return;

            display.classList.remove('hidden');
            display.innerText = "Generating...";
            
            try {
                const r = await fetch(`${API_URL}/api/generate-key`, {
                    method: 'POST',
                    headers: { 'Authorization': `Bearer ${token}` }
                });
                const data = await r.json();
                if (r.ok) {
                    display.innerText = data.api_key;
                } else {
                    display.innerText = "Error: " + data.error;
                }
            } catch (e) {
                display.innerText = "Error connecting to server.";
            }
        }

        function renderLogin() {
            return `
                <div class="artic-card p-8 space-y-6 my-auto shadow-2xl max-w-md w-full">
                    <div class="space-y-1">
                        <div class="text-[10px] font-mono text-zinc-500 tracking-wider">AUTHENTICATION</div>
                        <h2 class="text-2xl font-bold text-white tracking-tight">Welcome back</h2>
                        <p class="text-xs text-zinc-400">Enter your username and password.</p>
                    </div>
                    <div class="space-y-4">
                        <div class="space-y-1">
                            <label class="text-[10px] font-mono text-zinc-400">USERNAME</label>
                            <input type="text" id="login-user" class="artic-input w-full px-4 py-3 text-sm" placeholder="Enter username">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-mono text-zinc-400">PASSWORD</label>
                            <input type="password" id="login-pass" class="artic-input w-full px-4 py-3 text-sm" placeholder="••••••••">
                        </div>
                        <button onclick="handleAuth('login-user','login-pass','login')" class="artic-btn w-full py-3.5 text-xs font-semibold cursor-pointer">Log in</button>
                    </div>
                    <div class="text-center text-xs text-zinc-500 font-mono pt-2">
                        Don't have an account? <a href="/register" class="text-indigo-400 hover:text-indigo-300 font-bold">Sign Up</a>
                    </div>
                </div>
            `;
        }

        function renderRegister() {
            return `
                <div class="artic-card p-8 space-y-6 my-auto shadow-2xl max-w-md w-full">
                    <div class="space-y-1">
                        <div class="text-[10px] font-mono text-zinc-500 tracking-wider">CREATE ACCOUNT</div>
                        <h2 class="text-2xl font-bold text-white tracking-tight">Sign Up</h2>
                        <p class="text-xs text-zinc-400">Join the network and start testing.</p>
                    </div>
                    <div class="space-y-4">
                        <div class="space-y-1">
                            <label class="text-[10px] font-mono text-zinc-400">USERNAME</label>
                            <input type="text" id="register-user" class="artic-input w-full px-4 py-3 text-sm" placeholder="Choose a username">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-mono text-zinc-400">EMAIL</label>
                            <input type="email" id="register-email" class="artic-input w-full px-4 py-3 text-sm" placeholder="you@example.com">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-mono text-zinc-400">PASSWORD</label>
                            <input type="password" id="register-pass" class="artic-input w-full px-4 py-3 text-sm" placeholder="••••••••">
                        </div>
                        <button onclick="handleAuth('register-user','register-pass','register','register-email')" class="artic-btn w-full py-3.5 text-xs font-semibold cursor-pointer bg-indigo-500/20 hover:bg-indigo-500/30">Create Account</button>
                    </div>
                    <div class="text-center text-xs text-zinc-500 font-mono pt-2">
                        Already have an account? <a href="/login" class="text-emerald-400 hover:text-emerald-300 font-bold">Login</a>
                    </div>
                </div>
            `;
        }

        async function dispatchAttackLive() {
            if (isGlobalAttacking) return;

            const ip = document.getElementById('dash-ip').value.trim();
            const port = document.getElementById('dash-port').value.trim();
            const time = document.getElementById('dash-time').value.trim();
            const method = selectedMethod; 
            const res = document.getElementById('dash-res');
            const btn = document.getElementById('launch-btn');

            const token = localStorage.getItem('mad_token');
            if (!token) return alert("You must be logged in to send an attack!");
            if (!ip || !port || !time) return alert("Fill target, port, and duration.");

            res.classList.remove('hidden');
            res.innerText = 'Dispatching…';

            try {
                const r = await fetch(ATTACK_PROXY_URL, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${token}`
                    },
                    body: JSON.stringify({ target: ip, port, duration: time, method })
                });
                
                const data = await r.json().catch(() => ({}));
                
                if (!r.ok) {
                    res.innerText = `❌ Error (${r.status}): ${data.error || 'failed'}`;
                    res.classList.add('text-rose-400');
                } else {
                    res.innerText = `✔ ${data.message}`;
                    res.classList.remove('text-rose-400');
                    res.classList.add('text-emerald-400');
                    
                    isGlobalAttacking = true;
                    if (btn) {
                        btn.disabled = true;
                        btn.innerHTML = `<span>Network Under Test</span><span class="text-rose-400">⏳</span>`;
                        btn.className = "w-full py-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-400 text-xs font-bold flex items-center justify-between px-5 cursor-not-allowed transition";
                    }
                }
            } catch (e) {
                res.innerText = `❌ Cannot reach the attack proxy.`;
                res.classList.add('text-rose-400');
            }
        }
    </script>
</body>
</html>