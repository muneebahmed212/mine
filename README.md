<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Good Morning My Love</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(to bottom, #ff9a9e, #fad0c4);
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            overflow: hidden;
            color: #4a4a4a;
        }

        .container {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 450px;
            z-index: 10;
            position: relative;
        }

        h1 { color: #d63384; font-size: 2.2rem; margin-bottom: 10px; }
        .sun { font-size: 50px; animation: glow 2s infinite alternate; }
        
        @keyframes glow {
            from { text-shadow: 0 0 10px #ffd700; }
            to { text-shadow: 0 0 30px #ff8c00; }
        }

        .message { font-size: 1.1rem; line-height: 1.6; margin: 20px 0; }
        .hidden { display: none; }
        
        button {
            padding: 12px 30px;
            font-size: 1.1rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 10px;
            font-weight: bold;
        }

        .primary-btn { background-color: #ff4d6d; color: white; box-shadow: 0 4px 15px rgba(255, 77, 109, 0.3); }
        .secondary-btn { background-color: #f8f9fa; color: #6c757d; border: 1px solid #ddd; }
        button:hover { transform: scale(1.1); }

        .floating-icon {
            position: absolute;
            bottom: -50px;
            font-size: 24px;
            animation: floatUp 4s linear forwards;
            pointer-events: none;
        }

        @keyframes floatUp {
            to {
                transform: translateY(-110vh) translateX(calc(var(--random-x) * 100px));
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <div id="step1">
            <div class="sun">☀️</div>
            <h1>Good Morning, My Sunshine!</h1>
            <div class="message">
                <p>To my love, my wife, and my happiness: You are the light of my life. <b>I love you so much.</b> ❤️</p>
                <p>I am always with you, and I am so excited for your special day on <b>Feb 24th!</b></p>
            </div>
            <button class="primary-btn" onclick="showQuestion()">Click me, baby!</button>
        </div>

        <div id="step2" class="hidden">
            <h1>Wait...</h1>
            <div class="message">
                <p>Can I ask you a question?</p>
            </div>
            <button class="primary-btn" onclick="showProposal()">Yes!</button>
            <button class="secondary-btn" onclick="alert('Oh come on! Please say yes? ❤️')">No</button>
        </div>

        <div id="step3" class="hidden">
            <h1 style="color: #ff4d6d;">💍 Will You Marry Me?</h1>
            <div class="message">
                <p>I want to spend every single morning of my life waking up next to you.</p>
            </div>
            <button class="primary-btn" onclick="spawnIcons('❤️')">YES! 😍</button>
            <button class="secondary-btn" onclick="spawnIcons('💔')">No 🥺</button>
        </div>
    </div>

    <script>
        function showQuestion() {
            document.getElementById('step1').classList.add('hidden');
            document.getElementById('step2').classList.remove('hidden');
        }

        function showProposal() {
            document.getElementById('step2').classList.add('hidden');
            document.getElementById('step3').classList.remove('hidden');
        }

        function spawnIcons(icon) {
            for (let i = 0; i < 40; i++) {
                setTimeout(() => {
                    const el = document.createElement('div');
                    el.innerText = icon;
                    el.className = 'floating-icon';
                    el.style.left = Math.random() * 100 + "vw";
                    el.style.setProperty('--random-x', (Math.random() - 0.5) * 6);
                    el.style.fontSize = (Math.random() * 20 + 20) + "px";
                    document.body.appendChild(el);
                    
                    setTimeout(() => el.remove(), 4000);
                }, i * 100);
            }
            if(icon === '❤️') {
                alert("She said YES! I love you forever! ❤️");
            }
        }
    </script>

</body>
</html>
