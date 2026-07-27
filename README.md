<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will you be mine? ❤️</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff9a9e, #fad0c4);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            transition: background 1s ease;
        }

        body.show-heart {
            background: #0a0a0f;
        }

        /* ===== QUESTION SECTION ===== */
        #question-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            z-index: 10;
            padding: 0 20px;
        }

        h1 {
            font-size: 1.6rem;
            color: #fff;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.2);
            margin-bottom: 40px;
            text-align: center;
            line-height: 1.5;
            max-width: 90%;
        }

        .buttons {
            display: flex;
            gap: 30px;
            position: relative;
        }

        button {
            padding: 14px 40px;
            font-size: 1.3rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
            box-shadow: 0 6px 15px rgba(0,0,0,0.15);
        }

        #yes {
            background: #4CAF50;
            color: white;
        }

        #yes:hover {
            background: #45a049;
            transform: scale(1.08);
        }

        #no {
            background: #f44336;
            color: white;
            position: absolute;
        }

        #no:hover {
            background: #d32f2f;
        }

        /* ===== HEART SECTION (hidden initially) ===== */
        #heart-section {
            display: none;
            position: absolute;
            inset: 0;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            z-index: 5;
            padding: 20px;
        }

        #heart-section.active {
            display: flex;
        }

        /* Neon Heart */
        .neon-heart {
            position: relative;
            width: 180px;
            height: 160px;
            animation: beat 1.2s infinite ease-in-out;
            flex-shrink: 0;
        }

        .neon-heart::before,
        .neon-heart::after {
            content: "";
            position: absolute;
            top: 0;
            width: 90px;
            height: 140px;
            border-radius: 90px 90px 0 0;
            background: #ff2d75;
            box-shadow:
                0 0 10px #ff2d75,
                0 0 20px #ff2d75,
                0 0 40px #ff2d75,
                0 0 80px #ff2d75,
                0 0 120px #ff0066;
        }

        .neon-heart::before {
            left: 90px;
            transform: rotate(-45deg);
            transform-origin: 0 100%;
        }

        .neon-heart::after {
            left: 0;
            transform: rotate(45deg);
            transform-origin: 100% 100%;
        }

        @keyframes beat {
            0%, 100% { transform: scale(1); }
            15% { transform: scale(1.15); }
            30% { transform: scale(1); }
            45% { transform: scale(1.1); }
            60% { transform: scale(1); }
        }

        /* Glow pulse around heart */
        .glow {
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(255,45,117,0.35) 0%, transparent 70%);
            animation: pulse-glow 2s infinite ease-in-out;
            z-index: -1;
        }

        @keyframes pulse-glow {
            0%, 100% { transform: scale(0.9); opacity: 0.6; }
            50% { transform: scale(1.2); opacity: 1; }
        }

        /* Success message */
        .message {
            margin-top: 40px;
            font-size: 1.4rem;
            color: #fff;
            text-align: center;
            max-width: 90%;
            line-height: 1.6;
            text-shadow:
                0 0 10px #ff2d75,
                0 0 20px #ff2d75,
                0 0 40px #ff0066;
            animation: fadeIn 1s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Floating particles */
        .particle {
            position: absolute;
            width: 6px;
            height: 6px;
            background: #ff2d75;
            border-radius: 50%;
            box-shadow: 0 0 10px #ff2d75;
            pointer-events: none;
            animation: float-up 4s linear infinite;
        }

        @keyframes float-up {
            0% {
                transform: translateY(100vh) scale(0);
                opacity: 0;
            }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% {
                transform: translateY(-20vh) scale(1);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <!-- ===== QUESTION PART ===== -->
    <div id="question-section">
        <h1>ইতি জান পাখি, তুমি আমাকে বিশ্বাস করোতো? আমার উপরে বিশ্বাস রাখো আমি চেষ্টা করবো অনেক জান পাখি 🥰😘</h1>

        <div class="buttons">
            <button id="yes">Yes</button>
            <button id="no">No</button>
        </div>
    </div>

    <!-- ===== NEON HEART PART ===== -->
    <div id="heart-section">
        <div class="glow"></div>
        <div class="neon-heart"></div>
        <div class="message">ইতি জান পাখি আমি তোমাকে অনেক ভালোবাসি আর আমি তোমাকে আমার বউ বানানোর জন্য সর্বোচ্চ চেষ্টা করবো জান, উম্মাহ উম্মাহ উম্মাহ জান পাখি কলিজা পাখি আমার সোনা বউজান লক্ষ্মী বউজান উম্মাহ🥰😘😘</div>
    </div>

    <script>
        const noBtn = document.getElementById('no');
        const yesBtn = document.getElementById('yes');
        const questionSection = document.getElementById('question-section');
        const heartSection = document.getElementById('heart-section');

        function moveNoButton() {
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 20);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 20);

            noBtn.style.left = `${x}px`;
            noBtn.style.top = `${y}px`;
        }

        noBtn.addEventListener('mouseenter', moveNoButton);
        noBtn.addEventListener('click', moveNoButton);
        noBtn.addEventListener('touchstart', moveNoButton);

        yesBtn.addEventListener('click', () => {
            questionSection.style.display = 'none';
            document.body.classList.add('show-heart');
            heartSection.classList.add('active');
            createParticles();
        });

        function createParticles() {
            for (let i = 0; i < 25; i++) {
                const p = document.createElement('div');
                p.classList.add('particle');
                p.style.left = Math.random() * 100 + 'vw';
                p.style.animationDelay = Math.random() * 4 + 's';
                p.style.animationDuration = (3 + Math.random() * 3) + 's';
                p.style.width = p.style.height = (4 + Math.random() * 6) + 'px';
                document.body.appendChild(p);
            }
        }
    </script>
</body>
</html>
