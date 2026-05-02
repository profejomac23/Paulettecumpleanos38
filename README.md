<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Feliz Cumpleaños Paulette 💖</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --insta-gradient: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            --netflix-red: #E50914;
        }

        body, html {
            margin: 0; padding: 0;
            width: 100%; height: 100%;
            background-color: #000;
            color: white; font-family: 'Roboto', sans-serif;
            overflow: hidden;
            display: flex; justify-content: center; align-items: center;
        }

        /* --- Pantalla de Cuenta Regresiva --- */
        #countdown-screen {
            position: fixed; z-index: 100;
            width: 100%; height: 100%;
            background: black;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            text-align: center;
        }

        .timer { font-size: 5rem; font-weight: bold; color: var(--netflix-red); }

        /* --- Estilo Instagram --- */
        #story-container {
            display: none;
            width: 100%; max-width: 450px; height: 100vh;
            position: relative; overflow: hidden;
            background: #111;
        }

        .story-slide {
            width: 100%; height: 100%;
            display: none; position: absolute;
            background-size: cover; background-position: center;
        }

        .active { display: block; }

        /* Barra de progreso superior */
        .progress-container {
            position: absolute; top: 10px; width: 95%;
            display: flex; gap: 5px; left: 2.5%; z-index: 10;
        }

        .progress-bar {
            height: 2px; background: rgba(255,255,255,0.3);
            flex-grow: 1; border-radius: 2px; overflow: hidden;
        }

        .progress-fill { height: 100%; background: #fff; width: 0%; }

        /* Capas de interacción */
        .tap-area {
            position: absolute; width: 50%; height: 80%; top: 10%; z-index: 5;
        }
        .tap-right { right: 0; }
        .tap-left { left: 0; }

        /* Corazones animados */
        .heart {
            position: absolute; color: red;
            font-size: 20px; animation: float 3s linear forwards;
            z-index: 20; pointer-events: none;
        }

        @keyframes float {
            0% { transform: translateY(100vh) scale(0); opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }
        }

        /* --- Carta Romántica --- */
        #romantic-letter {
            display: none;
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.9);
            z-index: 50; padding: 20px; box-sizing: border-box;
            display: flex; flex-direction: column; justify-content: center;
            text-align: center; font-family: 'Dancing Script', cursive;
            font-size: 1.4rem; opacity: 0; transition: opacity 1s;
        }

        /* --- Final Estilo Netflix --- */
        #netflix-final {
            display: none;
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: #000; z-index: 200;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
        }

        .netflix-logo { color: var(--netflix-red); font-size: 3rem; font-weight: 900; margin-bottom: 20px; }
        
        .btn-container { display: flex; gap: 20px; margin-top: 30px; position: relative; width: 300px; justify-content: center; }
        
        button {
            padding: 10px 30px; border: none; border-radius: 4px;
            cursor: pointer; font-weight: bold; font-size: 1.2rem;
        }

        #btn-si { background: var(--netflix-red); color: white; transition: 0.3s transform; }
        #btn-no { background: white; color: black; position: absolute; }

        #final-message { display: none; font-size: 2rem; color: gold; text-shadow: 0 0 10px yellow; }

    </style>
</head>
<body>

    <audio id="bg-music" loop>
        <source src="feliz_cumpleaños.mp3" type="audio/mpeg">
    </audio>

    <div id="countdown-screen">
        <h2 id="cd-text">¿Lista para tu sorpresa, Paulette?</h2>
        <div id="timer" class="timer">3</div>
    </div>

    <div id="story-container">
        <div class="progress-container" id="progress-container"></div>
        <div class="tap-area tap-left" onclick="prevStory()"></div>
        <div class="tap-area tap-right" onclick="nextStory()"></div>
        <div id="slides"></div>
    </div>

    <div id="romantic-letter" style="display: none;">
        <div id="letter-content"></div>
        <button onclick="goToNetflix()" style="margin-top: 20px; font-family: sans-serif; font-size: 0.9rem;">Continuar...</button>
    </div>

    <div id="netflix-final" style="display: none;">
        <div class="netflix-logo">¿QUIERES VER?</div>
        <h2 style="text-align: center; padding: 20px;">¿Quieres seguir escribiendo esta historia conmigo? 💘</h2>
        <div class="btn-container">
            <button id="btn-si" onclick="celebrate()">SÍ</button>
            <button id="btn-no" onmouseover="moveNo()">NO</button>
        </div>
        <div id="final-message">
            ¡SABÍA QUE DIRÍAS QUE SÍ! <br> 💖 Eres mi vida entera 💖
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    <script>
        // --- CONFIGURACIÓN ---
        const images = [
            'IMG_1996.jpeg', '42ce2afb-d720-4c6c-9d2a-8157a2b13ec4.jpeg', 
            'IMG_3636.jpeg', '84a40c26-b1bc-483d-9c39-2f85fff3bce2.jpeg',
            '02b38cf9-bd5b-4a29-9580-750ebfd8b281.jpeg', '2da187b1-7609-414d-ac19-2db4a0235e96.jpeg',
            '4fbfc32c-b64f-47ac-acbf-8af178524155.jpeg', 'fcc8cf6f-41a8-4a81-a0f6-3de4ec386cea.jpeg'
        ];

        let currentStory = 0;
        const storyDuration = 5000; // 5 segundos por foto
        let progressInterval;

        // --- INICIO: CUENTA REGRESIVA ---
        let count = 3;
        const cdTimer = setInterval(() => {
            count--;
            if (count > 0) {
                document.getElementById('timer').innerText = count;
            } else {
                clearInterval(cdTimer);
                startStories();
            }
        }, 1000);

        function startStories() {
            document.getElementById('countdown-screen').style.display = 'none';
            document.getElementById('story-container').style.display = 'block';
            document.getElementById('bg-music').play();
            setupStories();
            showStory(0);
            createHearts();
        }

        // --- LÓGICA DE HISTORIAS ---
        function setupStories() {
            const slidesDiv = document.getElementById('slides');
            const progDiv = document.getElementById('progress-container');
            
            images.forEach((img, i) => {
                const slide = document.createElement('div');
                slide.className = 'story-slide';
                slide.style.backgroundImage = `url(${img})`;
                slidesDiv.appendChild(slide);

                const progBar = document.createElement('div');
                progBar.className = 'progress-bar';
                progBar.innerHTML = `<div class="progress-fill" id="fill-${i}"></div>`;
                progDiv.appendChild(progBar);
            });
        }

        function showStory(index) {
            if (index >= images.length) {
                showLetter();
                return;
            }
            
            const slides = document.querySelectorAll('.story-slide');
            slides.forEach(s => s.classList.remove('active'));
            slides[index].classList.add('active');
            
            currentStory = index;
            animateProgress(index);
        }

        function animateProgress(index) {
            clearInterval(progressInterval);
            const fill = document.getElementById(`fill-${index}`);
            let width = 0;
            progressInterval = setInterval(() => {
                if (width >= 100) {
                    clearInterval(progressInterval);
                    nextStory();
                } else {
                    width += 1;
                    fill.style.width = width + '%';
                }
            }, storyDuration / 100);
        }

        function nextStory() {
            if (currentStory < images.length - 1) {
                document.getElementById(`fill-${currentStory}`).style.width = '100%';
                showStory(currentStory + 1);
            } else {
                showLetter();
            }
        }

        function prevStory() {
            if (currentStory > 0) {
                document.getElementById(`fill-${currentStory}`).style.width = '0%';
                showStory(currentStory - 1);
            }
        }

        // --- CORAZONES FLOTANTES ---
        function createHearts() {
            setInterval(() => {
                const heart = document.createElement('div');
                heart.className = 'heart';
                heart.innerHTML = '💖';
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.animationDuration = (Math.random() * 2 + 3) + 's';
                document.body.appendChild(heart);
                setTimeout(() => heart.remove(), 4000);
            }, 300);
        }

        // --- CARTA ROMÁNTICA ---
        function showLetter() {
            document.getElementById('story-container').style.display = 'none';
            const letter = document.getElementById('romantic-letter');
            letter.style.display = 'flex';
            setTimeout(() => letter.style.opacity = '1', 100);
            
            const text = `Hoy no es un día cualquiera… hoy nació alguien que hace que todo sea más bonito 💖<br><br>Paulette… mi reina, mi vida, mi amor… <br>no sé cómo explicarlo, pero desde que estás, todo se siente diferente ✨<br><br>Eres esa persona que ilumina con solo existir, esa sonrisa que no se olvida, esa mirada que se queda 🌹<br><br>Mamazota hermosa, preciosa… eres el sueño que nunca quiero dejar de vivir 💕<br><br>No eres solo especial… eres única, de esas personas que llegan y dejan huella para siempre 💫<br><br>Hoy quiero que sonrías más que nunca, que sientas lo increíble que eres y lo mucho que vales 🎂<br><br>Feliz cumpleaños, Paulette… y ojalá la vida me siga dando el privilegio de compartir momentos contigo 💖`;
            
            document.getElementById('letter-content').innerHTML = text;
        }

        // --- FINAL NETFLIX ---
        function goToNetflix() {
            document.getElementById('romantic-letter').style.display = 'none';
            document.getElementById('netflix-final').style.display = 'flex';
            // Cambiar a música más emocional si se desea aquí
        }

        function moveNo() {
            const btnNo = document.getElementById('btn-no');
            const x = Math.random() * (window.innerWidth - 100);
            const y = Math.random() * (window.innerHeight - 50);
            btnNo.style.left = x + 'px';
            btnNo.style.top = y + 'px';
        }

        let siScale = 1;
        function celebrate() {
            siScale += 0.5;
            document.getElementById('btn-si').style.transform = `scale(${siScale})`;
            
            if (siScale > 2) {
                document.querySelector('.btn-container').style.display = 'none';
                document.querySelector('h2').style.display = 'none';
                document.getElementById('final-message').style.display = 'block';
                
                // Confeti
                var duration = 15 * 1000;
                var animationEnd = Date.now() + duration;
                var defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 0 };

                var interval = setInterval(function() {
                    var timeLeft = animationEnd - Date.now();
                    if (timeLeft <= 0) return clearInterval(interval);
                    var particleCount = 50 * (timeLeft / duration);
                    confetti(Object.assign({}, defaults, { particleCount, origin: { x: Math.random(), y: Math.random() - 0.2 } }));
                }, 250);
            }
        }
    </script>
</body>
</html>