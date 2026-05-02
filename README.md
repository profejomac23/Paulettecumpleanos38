<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para mi Reina Paulette 💖</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;600;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --insta-gradient: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);
            --netflix-red: #E50914;
            --gold: #ffd700;
        }

        body, html {
            margin: 0; padding: 0;
            width: 100%; height: 100%;
            background-color: #050505;
            color: white; font-family: 'Poppins', sans-serif;
            overflow: hidden;
        }

        /* --- Pantalla Inicial --- */
        #intro-overlay {
            position: fixed; z-index: 1000;
            width: 100%; height: 100%;
            background: black;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            transition: opacity 1s ease;
        }

        .pulse-btn {
            padding: 20px 40px; font-size: 1.5rem;
            background: var(--netflix-red); color: white;
            border: none; border-radius: 50px; cursor: pointer;
            animation: pulse 2s infinite; font-weight: bold;
        }

        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(229, 9, 20, 0.7); }
            70% { transform: scale(1.05); box-shadow: 0 0 0 20px rgba(229, 9, 20, 0); }
            100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(229, 9, 20, 0); }
        }

        /* --- Story Container --- */
        #main-content { display: none; width: 100%; height: 100vh; position: relative; }

        .story-wrapper {
            width: 100%; max-width: 450px; height: 90vh;
            margin: 5vh auto; position: relative;
            border-radius: 15px; overflow: hidden;
            box-shadow: 0 0 30px rgba(220, 39, 67, 0.5);
            border: 3px solid rgba(255,255,255,0.1);
        }

        .slide {
            width: 100%; height: 100%;
            background-size: cover; background-position: center;
            display: none; transition: transform 0.5s ease-in-out;
            filter: brightness(1.1) contrast(1.1);
        }

        .slide.active { display: block; animation: zoomIn 5s linear forwards; }

        @keyframes zoomIn { from { transform: scale(1); } to { transform: scale(1.1); } }

        /* Barras de progreso */
        .bars {
            position: absolute; top: 15px; left: 10px; right: 10px;
            display: flex; gap: 5px; z-index: 100;
        }
        .bar { height: 3px; background: rgba(255,255,255,0.3); flex: 1; border-radius: 5px; overflow: hidden; }
        .fill { height: 100%; background: white; width: 0%; }

        /* Efectos Visuales */
        .heart {
            position: absolute; pointer-events: none; z-index: 500;
            animation: floatUp 4s ease-in forwards;
        }
        @keyframes floatUp {
            0% { transform: translateY(100vh) scale(0.5); opacity: 0; }
            20% { opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5) rotate(20deg); opacity: 0; }
        }

        /* --- Carta Romántica --- */
        #letter {
            display: none; position: fixed; inset: 0;
            background: rgba(0,0,0,0.95); z-index: 800;
            padding: 40px; text-align: center;
            display: flex; flex-direction: column; justify-content: center;
            font-family: 'Dancing Script', cursive; font-size: 1.6rem; line-height: 1.4;
        }

        /* --- Netflix Final --- */
        #netflix-screen {
            display: none; position: fixed; inset: 0;
            background: #000; z-index: 900;
            flex-direction: column; justify-content: center; align-items: center;
        }

        .nt-logo { color: var(--netflix-red); font-size: 3.5rem; font-weight: 900; letter-spacing: -2px; }
        .options { display: flex; gap: 30px; margin-top: 40px; position: relative; min-width: 300px; justify-content: center;}
        
        #si { background: var(--netflix-red); color: white; padding: 15px 40px; border: none; border-radius: 5px; font-weight: bold; cursor: pointer; transition: 0.2s; }
        #no { background: white; color: black; padding: 15px 40px; border: none; border-radius: 5px; font-weight: bold; position: absolute; }

    </style>
</head>
<body>

    <audio id="musica">
        <source src="feliz-cumpleanos-feliz-.mp3" type="audio/mpeg">
    </audio>

    <div id="intro-overlay">
        <h1 style="margin-bottom: 30px; text-align: center;">¿Lista para tu sorpresa,<br><span style="color:var(--netflix-red)">Paulette</span>?</h1>
        <button class="pulse-btn" onclick="iniciarTodo()">PRESIONA AQUÍ ❤️</button>
    </div>

    <div id="main-content">
        <div class="story-wrapper">
            <div class="bars" id="bars-container"></div>
            <div id="slides-container"></div>
            <div style="position:absolute; width:40%; height:100%; left:0; z-index:200" onclick="prev()"></div>
            <div style="position:absolute; width:60%; height:100%; right:0; z-index:200" onclick="next()"></div>
        </div>
    </div>

    <div id="letter">
        <div id="letter-text"></div>
        <button onclick="irANetflix()" style="background:none; border:1px solid white; color:white; padding:10px; margin-top:20px; border-radius:5px">Continuar...</button>
    </div>

    <div id="netflix-screen">
        <div class="nt-logo">NETFLIX</div>
        <h2 style="text-align:center; padding: 0 20px">¿Quieres seguir escribiendo esta historia conmigo? 💘</h2>
        <div class="options">
            <button id="si" onclick="finalFeliz()">SÍ</button>
            <button id="no" onmouseover="escapar()">NO</button>
        </div>
        <h1 id="mensaje-final" style="display:none; color:var(--gold); text-align:center; margin-top:40px">¡SABÍA QUE DIRÍAS QUE SÍ! ❤️</h1>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    <script>
        const fotos = [
            'IMG_1996.jpeg', '42ce2afb-d720-4c6c-9d2a-8157a2b13ec4.jpeg', 
            'IMG_3636.jpeg', '84a40c26-b1bc-483d-9c39-2f85fff3bce2.jpeg',
            '02b38cf9-bd5b-4a29-9580-750ebfd8b281.jpeg', '2da187b1-7609-414d-ac19-2db4a0235e96.jpeg',
            '4fbfc32c-b64f-47ac-acbf-8af178524155.jpeg', 'fcc8cf6f-41a8-4a81-a0f6-3de4ec386cea.jpeg'
        ];

        let indexActual = 0;
        let tiempoPorSlide = 5000;
        let intervaloProgreso;

        function iniciarTodo() {
            document.getElementById('intro-overlay').style.opacity = '0';
            setTimeout(() => {
                document.getElementById('intro-overlay').style.display = 'none';
                document.getElementById('main-content').style.display = 'block';
                document.getElementById('musica').play();
                renderStory();
                lanzarCorazones();
            }, 1000);
        }

        function renderStory() {
            const container = document.getElementById('slides-container');
            const barsContainer = document.getElementById('bars-container');
            
            fotos.forEach((src, i) => {
                const s = document.createElement('div');
                s.className = `slide ${i===0?'active':''}`;
                s.style.backgroundImage = `url(${src})`;
                container.appendChild(s);

                const b = document.createElement('div');
                b.className = 'bar';
                b.innerHTML = `<div class="fill" id="fill-${i}"></div>`;
                barsContainer.appendChild(b);
            });
            iniciarBarra(0);
        }

        function iniciarBarra(n) {
            clearInterval(intervaloProgreso);
            let p = 0;
            const f = document.getElementById(`fill-${n}`);
            intervaloProgreso = setInterval(() => {
                p++;
                f.style.width = p + '%';
                if(p >= 100) next();
            }, tiempoPorSlide / 100);
        }

        function next() {
            const slides = document.querySelectorAll('.slide');
            if(indexActual < fotos.length - 1) {
                document.getElementById(`fill-${indexActual}`).style.width = '100%';
                slides[indexActual].classList.remove('active');
                indexActual++;
                slides[indexActual].classList.add('active');
                iniciarBarra(indexActual);
            } else {
                mostrarCarta();
            }
        }

        function prev() {
            if(indexActual > 0) {
                const slides = document.querySelectorAll('.slide');
                document.getElementById(`fill-${indexActual}`).style.width = '0%';
                slides[indexActual].classList.remove('active');
                indexActual--;
                slides[indexActual].classList.add('active');
                iniciarBarra(indexActual);
            }
        }

        function lanzarCorazones() {
            setInterval(() => {
                const h = document.createElement('div');
                h.className = 'heart';
                h.innerHTML = ['❤️','💖','✨','🌹'][Math.floor(Math.random()*4)];
                h.style.left = Math.random() * 100 + 'vw';
                h.style.fontSize = (Math.random() * 20 + 20) + 'px';
                document.body.appendChild(h);
                setTimeout(() => h.remove(), 4000);
            }, 400);
        }

        function mostrarCarta() {
            clearInterval(intervaloProgreso);
            document.getElementById('main-content').style.display = 'none';
            const l = document.getElementById('letter');
            l.style.display = 'flex';
            const texto = "Hoy no es un día cualquiera… hoy nació alguien que hace que todo sea más bonito 💖<br><br>Paulette… mi reina, mi vida, mi amor…<br><br>No sé cómo explicarlo, pero desde que estás, todo se siente diferente ✨<br><br>Eres esa persona que ilumina con solo existir, esa sonrisa que no se olvida, esa mirada que se queda 🌹<br><br>Mamazota hermosa, preciosa… eres el sueño que nunca quiero dejar de vivir 💕<br><br>Feliz cumpleaños, Paulette…";
            document.getElementById('letter-text').innerHTML = texto;
        }

        function irANetflix() {
            document.getElementById('letter').style.display = 'none';
            document.getElementById('netflix-screen').style.display = 'flex';
        }

        function escapar() {
            const btn = document.getElementById('no');
            btn.style.left = Math.random() * 80 + '%';
            btn.style.top = Math.random() * 80 + '%';
        }

        let sizeSi = 1;
        function finalFeliz() {
            sizeSi += 0.4;
            document.getElementById('si').style.transform = `scale(${sizeSi})`;
            if(sizeSi > 2) {
                document.querySelector('.options').style.display = 'none';
                document.getElementById('mensaje-final').style.display = 'block';
                confetti({ particleCount: 200, spread: 70, origin: { y: 0.6 } });
            }
        }
    </script>
</body>
</html>