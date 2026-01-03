<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Space Timer - Mission Control</title>
    <style>
        /* --- كود الـ CSS هنا --- */
        :root { --neon-cyan: #00f2ff; --neon-red: #ff3e3e; }
        body, html { margin: 0; padding: 0; width: 100%; height: 100vh; display: flex; justify-content: center; align-items: center; background-color: #000000; overflow: hidden; font-family: 'Segoe UI', sans-serif; }
        #space-layer { position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 1; pointer-events: none; }
        .star { position: absolute; background: white; border-radius: 50%; opacity: 0; animation: smoothTwinkle var(--d) infinite ease-in-out; }
        @keyframes smoothTwinkle { 0%, 100% { opacity: 0.1; transform: scale(0.8); } 50% { opacity: 0.9; transform: scale(1.2); box-shadow: 0 0 5px white; } }
        .shooting-star { position: absolute; height: 2px; background: linear-gradient(-45deg, var(--neon-cyan), transparent); filter: drop-shadow(0 0 10px var(--neon-cyan)); opacity: 0; border-radius: 999px; animation: shooting-fade 3s ease-out forwards; }
        @keyframes shooting-fade { 0% { transform: rotate(45deg) translateX(0); width: 0; opacity: 0; } 15% { opacity: 1; width: 150px; } 100% { transform: rotate(45deg) translateX(-1000px); width: 0; opacity: 0; } }
        .timer-card { position: relative; z-index: 10; background: rgba(255, 255, 255, 0.02); backdrop-filter: blur(25px); border: 1px solid rgba(255, 255, 255, 0.1); padding: 40px; border-radius: 40px; text-align: center; color: white; box-shadow: 0 0 40px rgba(0,0,0,1); }
        #display-container { background: rgba(0, 242, 255, 0.03); padding: 20px; border-radius: 20px; margin: 25px 0; position: relative; overflow: hidden; border: 1px solid rgba(0, 242, 255, 0.15); }
        #display { font-family: 'Courier New', monospace; font-size: 5.5rem; font-weight: 900; color: var(--neon-cyan); text-shadow: 0 0 15px var(--neon-cyan); letter-spacing: 5px; animation: digitalPulse 2s infinite; }
        @keyframes digitalPulse { 0%, 100% { filter: brightness(1); transform: scale(1); } 50% { filter: brightness(1.25); transform: scale(1.02); } }
        .actions { display: flex; gap: 10px; }
        button { flex: 1; background: transparent; border: 1px solid var(--neon-cyan); color: var(--neon-cyan); padding: 12px; border-radius: 12px; cursor: pointer; transition: 0.3s; font-weight: bold; }
        button:hover { background: var(--neon-cyan); color: black; box-shadow: 0 0 15px var(--neon-cyan); }
        .reset-btn { border-color: var(--neon-red); color: var(--neon-red); }
        .reset-btn:hover { background: var(--neon-red); color: white; box-shadow: 0 0 15px var(--neon-red); }
        .input-group { display: flex; justify-content: center; gap: 15px; margin-bottom: 10px; }
        .input-group input { width: 60px; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); color: white; padding: 10px; border-radius: 10px; text-align: center; font-size: 1.2rem; }
        small { display: block; font-size: 0.6rem; opacity: 0.5; margin-top: 5px; }
    </style>
</head>
<body>

    <div id="space-layer"></div>

    <div class="timer-card">
        <h3>DEEP SPACE TIMER</h3>
        <div class="input-group">
            <div class="field">
                <input type="number" id="minutes" placeholder="00" min="0">
                <small>MINS</small>
            </div>
            <div class="field">
                <input type="number" id="seconds" placeholder="00" min="0" max="59">
                <small>SECS</small>
            </div>
        </div>

        <div id="display-container">
            <div id="display">00:00</div>
        </div>

        <div class="actions">
            <button onclick="startTimer()">إقلاع</button>
            <button onclick="pauseTimer()">انتظار</button>
            <button class="reset-btn" onclick="resetTimer()">إعادة</button>
        </div>
    </div>

    <script>
        /* --- كود الـ JavaScript هنا --- */
        const spaceLayer = document.getElementById('space-layer');
        function initStars() {
            for (let i = 0; i < 200; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                const size = (Math.random() * 2 + 1) + 'px';
                star.style.width = size; star.style.height = size;
                star.style.top = Math.random() * 100 + '%';
                star.style.left = Math.random() * 100 + '%';
                star.style.setProperty('--d', (Math.random() * 4 + 3) + 's');
                star.style.animationDelay = Math.random() * 5 + 's';
                spaceLayer.appendChild(star);
            }
        }
        function createShootingStar() {
            const sStar = document.createElement('div');
            sStar.className = 'shooting-star';
            sStar.style.left = Math.random() * 100 + '%';
            sStar.style.top = Math.random() * 100 + '%';
            const duration = Math.random() * 2 + 2; 
            sStar.style.animationDuration = duration + 's';
            spaceLayer.appendChild(sStar);
            setTimeout(() => sStar.remove(), duration * 1000);
        }
        setInterval(createShootingStar, 2000);

        let countdownInterval; let totalSeconds = 0; let isPaused = false;
        function updateDisplay() {
            const m = Math.floor(totalSeconds / 60);
            const s = totalSeconds % 60;
            const displayEl = document.getElementById('display');
            displayEl.innerText = `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
            if (totalSeconds <= 10 && totalSeconds > 0) {
                displayEl.style.color = "var(--neon-red)";
                displayEl.style.textShadow = "0 0 20px var(--neon-red)";
            } else {
                displayEl.style.color = "var(--neon-cyan)";
                displayEl.style.textShadow = "0 0 20px var(--neon-cyan)";
            }
        }
        function startTimer() {
            if (countdownInterval && !isPaused) return;
            if (!isPaused || totalSeconds <= 0) {
                const mins = parseInt(document.getElementById('minutes').value) || 0;
                const secs = parseInt(document.getElementById('seconds').value) || 0;
                totalSeconds = mins * 60 + secs;
            }
            if (totalSeconds <= 0) return;
            isPaused = false;
            clearInterval(countdownInterval);
            countdownInterval = setInterval(() => {
                if (totalSeconds <= 0) {
                    clearInterval(countdownInterval);
                    countdownInterval = null;
                    alert("🚀 MISSION ACCOMPLISHED!");
                    return;
                }
                totalSeconds--;
                updateDisplay();
            }, 1000);
        }
        function pauseTimer() { isPaused = true; clearInterval(countdownInterval); }
        function resetTimer() {
            clearInterval(countdownInterval);
            countdownInterval = null; isPaused = false; totalSeconds = 0;
            updateDisplay();
            document.getElementById('minutes').value = '';
            document.getElementById('seconds').value = '';
        }
        initStars();
    </script>
</body>
</html>
