<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal de Juegos Pro</title>
    <style>
        :root {
            --primary: #e94560;
            --secondary: #0f3460;
            --bg: #1a1a2e;
            --sidebar-bg: #16213e;
            --card-bg: #0f3460;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', sans-serif;
            background-color: var(--bg);
            color: white;
            display: flex;
            flex-direction: column;
            height: 100vh;
        }

        header {
            text-align: center;
            padding: 1rem;
            background: var(--sidebar-bg);
            border-bottom: 3px solid var(--primary);
            box-shadow: 0 4px 10px rgba(0,0,0,0.5);
        }

        .main-container {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        /* Barras laterales */
        .sidebar {
            width: 250px;
            background-color: var(--sidebar-bg);
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
            overflow-y: auto;
            border-right: 1px solid #333;
        }

        /* Ajustes específicos para la columna DERECHA (Más jugados) */
        .sidebar-right {
            border-right: none;
            border-left: 1px solid #333;
            background: linear-gradient(to bottom, #16213e, #1a1a2e);
        }

        .section-title {
            font-size: 1.2rem;
            color: var(--primary);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 10px;
            border-bottom: 1px solid #333;
            padding-bottom: 5px;
        }

        /* Tarjetas de juegos */
        .game-card {
            position: relative;
            width: 100%;
            padding: 15px;
            background: var(--card-bg);
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-sizing: border-box;
            border: 1px solid transparent;
        }

        .game-card:hover {
            transform: translateX(-5px);
            border-color: var(--primary);
            background: #1b497d;
        }

        /* Ranking para los más jugados */
        .rank {
            position: absolute;
            top: -10px;
            left: -10px;
            background: var(--primary);
            width: 25px;
            height: 25px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 0.8rem;
        }

        .popularity-bar {
            height: 4px;
            background: #333;
            margin-top: 8px;
            border-radius: 2px;
        }

        .popularity-fill {
            height: 100%;
            background: var(--primary);
            border-radius: 2px;
        }

        /* Área central */
        .content {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: #000;
            padding: 20px;
        }

        canvas {
            width: 100%;
            max-width: 800px;
            aspect-ratio: 16/9;
            background: #050505;
            border: 2px solid #333;
            border-radius: 5px;
        }
    </style>
</head>
<body>

<header>
    <h1>GAME HUB</h1>
</header>

<div class="main-container">
    <!-- Columna Izquierda: Categorías o Recientes -->
    <aside class="sidebar">
        <div class="section-title">Explorar</div>
        <div class="game-card">Aventura RPG</div>
        <div class="game-card">Carreras 3D</div>
        <div class="game-card">Survival Voxel</div>
    </aside>

    <!-- Contenido Principal -->
    <main class="content">
        <canvas id="mainCanvas"></canvas>
        <div style="margin-top: 20px; text-align: center;">
            <p>Usa las flechas para moverte en este entorno</p>
        </div>
    </main>

    <!-- Columna Derecha: MÁS JUGADOS -->
    <aside class="sidebar sidebar-right">
        <div class="section-title">Más Jugados 🔥</div>

        <div class="game-card">
            <div class="rank">1</div>
            <strong>Voxel Craft</strong>
            <div class="popularity-bar"><div class="popularity-fill" style="width: 95%;"></div></div>
        </div>

        <div class="game-card">
            <div class="rank">2</div>
            <strong>City Driver</strong>
            <div class="popularity-bar"><div class="popularity-fill" style="width: 80%;"></div></div>
        </div>

        <div class="game-card">
            <div class="rank">3</div>
            <strong>Galaxy War</strong>
            <div class="popularity-bar"><div class="popularity-fill" style="width: 65%;"></div></div>
        </div>

        <div class="game-card">
            <div class="rank">4</div>
            <strong>Dungeon Escape</strong>
            <div class="popularity-bar"><div class="popularity-fill" style="width: 40%;"></div></div>
        </div>
    </aside>
</div>

<script>
    const canvas = document.getElementById('mainCanvas');
    const ctx = canvas.getContext('2d');

    // Ajustar resolución del canvas
    function resize() {
        canvas.width = canvas.offsetWidth;
        canvas.height = canvas.offsetHeight;
    }
    window.onresize = resize;
    resize();

    // Pequeño efecto visual en el centro
    function animate() {
        ctx.fillStyle = 'rgba(0,0,0,0.05)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        const time = Date.now() * 0.002;
        const x = canvas.width/2 + Math.cos(time) * 100;
        const y = canvas.height/2 + Math.sin(time) * 100;

        ctx.fillStyle = '#e94560';
        ctx.beginPath();
        ctx.arc(x, y, 10, 0, Math.PI * 2);
        ctx.fill();

        requestAnimationFrame(animate);
    }
    animate();
</script>

</body>
</html>
