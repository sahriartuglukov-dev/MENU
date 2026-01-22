<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Академия Героев: REBORN</title>
    <style>
        /* Шрифты */
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Exo+2:wght@400;600;800&family=Share+Tech+Mono&display=swap');

        :root {
            --glass: rgba(13, 17, 23, 0.85);
            --accent: #00f2ff;
            --danger: #ff003c;
            --success: #00ff9d;
            --gold: #ffcc00;
            --font-head: 'Orbitron', sans-serif;
            --font-body: 'Exo 2', sans-serif;
            --font-mono: 'Share Tech Mono', monospace;
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

        body {
            font-family: var(--font-body);
            margin: 0; padding: 0;
            color: #e0e6ed;
            min-height: 100vh;
            background-color: #000;
            overflow-x: hidden;
            transition: background 0.5s ease;
        }

        /* --- КАНВАС (Зеленый код для АГЕНТА) --- */
        #hacker-bg {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1;
            display: none;
        }

        /* --- ФОН ОШИБКИ (Для МАСТЕРА) --- */
        #error-bg {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1;
            display: none;
            background: #0a0000;
            overflow: hidden;
            opacity: 0.8;
        }
        .error-line {
            white-space: nowrap;
            font-family: var(--font-mono);
            color: rgba(255, 0, 60, 0.3);
            font-size: 1.5rem;
            transform: translateX(-10%);
            animation: glitchText 0.2s infinite;
        }
        @keyframes glitchText {
            0% { transform: translateX(-10%) skewX(0deg); opacity: 0.3; }
            20% { transform: translateX(-11%) skewX(-10deg); opacity: 0.5; }
            40% { transform: translateX(-9%) skewX(10deg); opacity: 0.2; }
            60% { transform: translateX(-10%) skewX(0deg); opacity: 0.3; }
            80% { transform: translateX(-10.5%) skewX(5deg); opacity: 0.6; }
            100% { transform: translateX(-10%) skewX(0deg); opacity: 0.3; }
        }

        /* --- СТИЛИ ТЕМ --- */
        /* 1. РЕКРУТ */
        body.theme-newbie {
            background-color: #050a10;
            background-image: 
                linear-gradient(rgba(0, 242, 255, 0.1) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 242, 255, 0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: gridMove 20s linear infinite;
        }
        @keyframes gridMove { 0% { background-position: 0 0; } 100% { background-position: 50px 50px; } }

        /* 2. АГЕНТ */
        body.theme-agent { background-color: #000; }
        body.theme-agent #hacker-bg { display: block; }

        /* 3. МАСТЕР */
        body.theme-master { background-color: #110000; }
        body.theme-master #error-bg { display: flex; flex-direction: column; justify-content: space-around; }

        /* UI Стили */
        .glass-panel {
            background: rgba(10, 15, 20, 0.7);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.6);
            position: relative;
        }

        header {
            padding: 15px 20px; display: flex; justify-content: space-between; align-items: center;
            position: sticky; top: 0; z-index: 100; background: rgba(0, 0, 0, 0.9);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .stats-box { 
            font-family: var(--font-mono); background: #000; padding: 8px 16px; border-radius: 2px; 
            border: 1px solid #333; display: flex; align-items: center; gap: 8px; font-size: 1rem; color: #fff;
        }

        .hero-section { text-align: center; padding: 40px 20px; animation: fadeIn 1s; }
        .hero-title { font-family: var(--font-head); font-size: 2.5rem; text-transform: uppercase; margin: 0 0 10px 0; color: white; }
        .hero-desc { color: #8899a6; font-size: 1.1rem; max-width: 600px; margin: 0 auto; font-family: var(--font-mono); }

        .grid {
            display: grid; grid
