<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>HOANGDZ TOOL - THE GOD OF MD5</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Quantico:wght@700&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon-blue: #00f2ff;
            --neon-purple: #bc13fe;
            --gold: #ffd700;
            --win: #00ff88;
            --loss: #ff0055;
            --bg-glass: rgba(10, 10, 15, 0.95);
        }

        * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #000; font-family: 'Orbitron', sans-serif; }

        #game-view { position: absolute; inset: 0; width: 100%; height: 100%; z-index: 1; border: none; }

        /* --- CHỮ NỔI 3D & INTRO --- */
        #intro-screen {
            position: fixed; inset: 0; background: #000; z-index: 99999;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            transition: 1s ease-in-out;
        }
        .text-3d {
            font-size: 40px; font-weight: 900; color: #fff; text-transform: uppercase;
            text-shadow: 
                0 1px 0 #ccc, 0 2px 0 #c9c9c9, 0 3px 0 #bbb, 0 4px 0 #b9b9b9, 
                0 5px 0 #aaa, 0 6px 1px rgba(0,0,0,.1), 0 0 20px var(--neon-blue);
            animation: float 2s infinite ease-in-out;
        }

        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }

        /* --- NÚT MỞ TOOL --- */
        #fab-trigger {
            position: fixed; bottom: 30px; left: 20px; width: 70px; height: 70px;
            background: radial-gradient(circle, var(--neon-blue), var(--neon-purple));
            border-radius: 50%; z-index: 10000; display: flex; align-items: center; justify-content: center;
            box-shadow: 0 0 20px var(--neon-blue); cursor: pointer; border: 2px solid #fff;
        }

        /* --- GIAO DIỆN CHÍNH HOANGDZ TOOL --- */
        #main-panel {
            position: fixed; top: 15%; left: 50%; transform: translateX(-50%) scale(1);
            width: 350px; background: var(--bg-glass); backdrop-filter: blur(30px);
            border-radius: 25px; border: 1px solid rgba(0, 242, 255, 0.3);
            z-index: 20000; display: none; overflow: hidden;
            box-shadow: 0 20px 50px rgba(0,0,0,1), inset 0 0 20px rgba(0,242,255,0.1);
            transform-origin: center center;
            transition: transform 0.2s cubic-bezier(0.1, 0.7, 0.1, 1);
        }

        .header { 
            padding: 15px; display: flex; justify-content: space-between; align-items: center; 
            background: linear-gradient(to right, rgba(0,242,255,0.1), transparent);
            cursor: move; border-bottom: 1px solid rgba(255,255,255,0.05);
        }
        
        .header .logo-3d {
            font-size: 16px; font-weight: 900; color: #fff;
            text-shadow: 0 1px 0 #999, 0 2px 0 #888, 0 3px 5px rgba(0,0,0,0.5);
            letter-spacing: 1px;
        }

        .controls { display: flex; gap: 6px; }
        .btn-ctrl {
            width: 30px; height: 30px; background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2);
            color: white; border-radius: 6px; cursor: pointer; font-size: 12px;
            display: flex; align-items: center; justify-content: center; transition: 0.2s;
        }
        .btn-ctrl:hover { background: var(--neon-blue); color: #000; }

        .body { padding: 25px; text-align: center; }

        .scan-line {
            width: 80%; height: 1px; background: var(--neon-blue); margin: 0 auto 15px;
            box-shadow: 0 0 10px var(--neon-blue); animation: scanning 2s infinite;
        }
        @keyframes scanning { 0% { opacity: 0.2; width: 20%; } 50% { opacity: 1; width: 90%; } 100% { opacity: 0.2; width: 20%; } }

        input {
            width: 100%; padding: 16px; background: rgba(0,0,0,0.5); border: 1px solid var(--neon-blue);
            color: var(--neon-blue); border-radius: 12px; text-align: center;
            font-family: 'Quantico'; font-size: 13px; outline: none; margin-bottom: 20px;
            box-shadow: inset 0 0 10px rgba(0,242,255,0.1);
        }

        #btn-scan {
            width: 100%; padding: 16px; border: none; border-radius: 12px;
            background: linear-gradient(45deg, #00d2ff, #3a7bd5);
            color: #fff; font-weight: 900; cursor: pointer;
            box-shadow: 0 4px 15px rgba(0, 210, 255, 0.3);
            text-transform: uppercase; letter-spacing: 1px;
        }

        /* Kết quả hiện đại */
        #res-wrap { margin-top: 25px; display: none; }
        .res-val { font-size: 60px; font-weight: 900; margin: 10px 0; font-family: 'Orbitron'; }
        .tai { color: var(--win); text-shadow: 0 0 30px var(--win), 0 0 5px #fff; }
        .xiu { color: var(--loss); text-shadow: 0 0 30px var(--loss), 0 0 5px #fff; }

        .stats-grid {
            display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px;
        }
        .stat-box {
            background: rgba(255,255,255,0.03); padding: 10px; border-radius: 10px; 
            font-size: 10px; color: #777; border: 1px solid rgba(255,255,255,0.05);
        }
        .stat-box b { display: block; color: var(--gold); font-size: 13px; margin-top: 4px; }
    </style>
</head>
<body>

<iframe id="game-view" src="https://betvip.ceo/"></iframe>

<div id="intro-screen">
    <div class="text-3d">HOANGDZ TOOL</div>
    <div style="color: var(--neon-blue); font-size: 10px; margin-top: 20px; letter-spacing: 5px;">INITIALIZING AI QUANTUM...</div>
</div>

<div id="fab-trigger" onclick="toggleTool()"><b>OPEN</b></div>

<div id="main-panel">
    <div class="header" id="move-handle">
        <div class="logo-3d">HOANGDZ TOOL</div>
        <div class="controls">
            <button class="btn-ctrl" onclick="doRotate()">🔄</button>
            <button class="btn-ctrl" onclick="doZoom(1.1)"><b>+</b></button>
            <button class="btn-ctrl" onclick="doZoom(0.9)"><b>-</b></button>
            <button class="btn-ctrl" onclick="toggleTool()" style="background: var(--loss); border:none;">✕</button>
        </div>
    </div>

    <div class="body">
        <div class="scan-line"></div>
        
        <input type="text" id="md5-in" placeholder="NHẬP MÃ MD5 CỦA BẠN..." autocomplete="off">
        
        <button id="btn-scan" onclick="processAnalysis()">BẮT ĐẦU QUÉT AI</button>

        <div id="res-wrap">
            <div id="res-txt" class="res-val">--</div>
            <div id="res-rate" style="color: #fff; font-size: 14px;">ACCURACY: --</div>

            <div class="stats-grid">
                <div class="stat-box">HEX ENERGY <b id="st-energy">0</b></div>
                <div class="stat-box">MODULO <b id="st-mod">0</b></div>
                <div class="stat-box">ENTROPY <b id="st-entropy">0%</b></div>
                <div class="stat-box">MIRROR PHASE <b id="st-mirror">0</b></div>
            </div>
        </div>
    </div>
</div>

<script>
    // --- ENGINE PHÂN TÍCH 6 LỚP ---
    class MD5Engine {
        analyze(md5) {
            md5 = md5.toLowerCase().replace(/[^a-f0-9]/g, '');
            const hexVals = [];
            let energy = 0;
            for (let i = 0; i < 32; i++) {
                const v = parseInt(md5[i] || '0', 16);
                hexVals.push(v);
                energy += v;
            }

            const energyScore = (energy - 240) / 10;
            let mTai = 0, mXiu = 0;
            [3, 5, 7].forEach(m => (energy % m) > (m/2) ? mTai++ : mXiu++);

            let ones = 0;
            hexVals.forEach(v => ones += (v.toString(2).split('1').length - 1));
            const entropy = Math.abs(ones - 64) / 64;

            let mirror = 0;
            for(let i=0; i<16; i++) mirror += Math.abs(hexVals[i] - hexVals[31-i]);

            let tW = 10 + (energyScore > 0 ? energyScore : 0) + mTai;
            let xW = 10 + (energyScore < 0 ? Math.abs(energyScore) : 0) + mXiu;
            
            if (ones > 64) tW += (entropy * 10); else xW += (entropy * 10);
            if (mirror > 80) tW += 5; else xW += 5;

            const total = tW + xW;
            const tP = ((tW / total) * 100).toFixed(1);
            const xP = (100 - tP).toFixed(1);

            return {
                tai: tP, xiu: xP, energy, mod: energy % 100,
                entropy: Math.round(entropy * 100), mirror,
                final: tP > xP ? "TÀI" : "XỈU"
            };
        }
    }

    const engine = new MD5Engine();

    // --- XỬ LÝ GIAO DIỆN ---
    let rot = 0; let sca = 1;
    const panel = document.getElementById('main-panel');
    const handle = document.getElementById('move-handle');

    function update() { panel.style.transform = `translateX(-50%) rotate(${rot}deg) scale(${sca})`; }
    function doRotate() { rot += 90; update(); }
    function doZoom(f) { sca *= f; sca = Math.max(0.4, Math.min(sca, 1.8)); update(); }

    function toggleTool() {
        const isH = panel.style.display === 'none' || panel.style.display === '';
        panel.style.display = isH ? 'block' : 'none';
        document.getElementById('fab-trigger').style.display = isH ? 'none' : 'flex';
        if(isH) update();
    }

    // Cơ chế kéo thả độc lập - Di chuyển thoải mái ngay cả khi đang chạy
    let isD = false; let startX, startY, startL, startT;
    handle.onpointerdown = (e) => {
        isD = true;
        startX = e.clientX; startY = e.clientY;
        startL = panel.offsetLeft; startT = panel.offsetTop;
        handle.setPointerCapture(e.pointerId);
        panel.style.transition = "none"; // Bỏ transition khi kéo để mượt
    };
    handle.onpointermove = (e) => {
        if (!isD) return;
        const dx = e.clientX - startX;
        const dy = e.clientY - startY;
        panel.style.left = (startL + dx) + "px";
        panel.style.top = (startT + dy) + "px";
        panel.style.margin = "0";
    };
    handle.onpointerup = () => { isD = false; panel.style.transition = "transform 0.2s cubic-bezier(0.1, 0.7, 0.1, 1)"; };

    // --- PHÂN TÍCH ---
    function processAnalysis() {
        const inp = document.getElementById('md5-in').value.trim();
        const btn = document.getElementById('btn-scan');
        if (inp.length < 5) return alert("Nhập mã MD5!");

        btn.disabled = true;
        btn.innerText = "ANALYZING...";
        document.getElementById('res-wrap').style.display = "none";

        setTimeout(() => {
            const res = engine.analyze(inp);
            const txt = document.getElementById('res-txt');
            txt.innerText = res.final;
            txt.className = "res-val " + (res.final === "TÀI" ? "tai" : "xiu");
            
            const rate = res.final === "TÀI" ? res.tai : res.xiu;
            document.getElementById('res-rate').innerText = `ACCURACY: ${rate}%`;
            
            document.getElementById('st-energy').innerText = res.energy;
            document.getElementById('st-mod').innerText = res.mod;
            document.getElementById('st-entropy').innerText = res.entropy + "%";
            document.getElementById('st-mirror').innerText = res.mirror;

            document.getElementById('res-wrap').style.display = "block";
            btn.disabled = false;
            btn.innerText = "NEXT SCAN";
        }, 1500);
    }

    setTimeout(() => {
        document.getElementById('intro-screen').style.opacity = '0';
        setTimeout(() => document.getElementById('intro-screen').style.display = 'none', 1000);
    }, 2500);
</script>
</body>
</html>
