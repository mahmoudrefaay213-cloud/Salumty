# Salumty
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Salma ❤️</title>
    <style>
        :root {
            --primary-red: #ff0054;
            --soft-pink: #ffb3c1;
        }

        body {
            background: linear-gradient(45deg, #ff0054, #ff85a1, #f08080);
            background-size: 400% 400%;
            animation: gradientBG 10s ease infinite;
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            font-family: 'Segoe UI', sans-serif;
            overflow: hidden;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* قلوب متساقطة حمراء */
        .heart-fall {
            position: absolute;
            top: -20px;
            color: #d00000;
            font-size: 20px;
            animation: fall linear forwards;
            z-index: 1;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }

        .container {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
            text-align: center;
            z-index: 10;
            width: 90%;
            max-width: 450px;
            border: 5px solid var(--soft-pink);
        }

        /* أنيميشن الدباديب في حالة الصورة مظهرتش */
        .teddy-fallback {
            font-size: 80px;
            margin-bottom: 20px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        h1 { color: var(--primary-red); font-size: 1.6rem; margin-bottom: 20px; }

        .btns { display: flex; justify-content: center; align-items: center; gap: 15px; margin-top: 20px; }

        #yesBtn {
            background-color: var(--primary-red);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 50px;
            font-size: 1.2rem;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        #noBtn {
            background-color: var(--soft-pink);
            color: var(--primary-red);
            border: 2px solid var(--primary-red);
            padding: 12px 25px;
            border-radius: 50px;
            font-size: 1.1rem;
            cursor: pointer;
        }

        #messageSection { display: none; }

        .scroll-text {
            max-height: 40vh;
            overflow-y: auto;
            padding: 20px;
            background: #fff0f3;
            border-radius: 15px;
            font-size: 1.05rem;
            line-height: 1.8;
            color: #333;
            text-align: left;
            border-left: 5px solid var(--primary-red);
        }

        .scroll-text::-webkit-scrollbar { width: 5px; }
        .scroll-text::-webkit-scrollbar-thumb { background: var(--primary-red); border-radius: 10px; }

    </style>
</head>
<body>

    <div class="container" id="card">
        <div id="askSection">
            <div class="teddy-fallback" id="teddy">🐼❤️🐻</div>
            <h1>Will you be my Valentine, Salma?</h1>
            <div class="btns">
                <button id="yesBtn">Yes</button>
                <button id="noBtn">No</button>
            </div>
        </div>

        <div id="messageSection">
            <div class="teddy-fallback">💖💏💖</div>
            <h2 style="color: var(--primary-red);">I Love You So Much, Salma!</h2>
            <div class="scroll-text">
                <p>Happy Valentine’s Day, my love. Every year you are with me, and every Valentine’s Day we are together. This is our fifth one, and I want to tell you how much I love you and how I could never love anyone else, no matter what happens. You will stay in my heart forever, ruling over it completely. There was no one before you, and there will never be anyone after you. You are my love, my wife, my daughter, the mother of my children, and my entire world. You are the most precious and kindest person in my life.</p>
                <p>I love you so much, Salma. I could never—and will never—be able to do without you. I can’t bear a single day away from you. You’ve become everything to me; actually, you are my everything. I have nothing in this life to do but care for you. I stay alive for you; if there is one reason I wake up every morning, it is you, Salma. I love you so, so much. You are beautiful, like the moon, and there is no one in this world as beautiful as you. You are one of a kind. Every day, I thank God for your presence in my life. You are the one who makes life sweet, and without you, I couldn't survive.</p>
                <p>I love you so much. I pray that God keeps you by my side until the very end of time. I hope my day comes before yours because I will love you until my last breath. You are my first and only love. I love every single detail about you.</p>
                <p>They say a person only knows the meaning of love when they find the "right one," and I thank God I found you long ago. I’m not just in love with you; I’ve gone mad for you. They say 'Hayam' is the highest degree of love—I reached that with you a long time ago. I will stay by your side until my last day. I won't leave you for a second; we will get through everything together.</p>
                <p>You are a part of me. You complete me. You are the most important thing that ever happened to me. I love you so much, Salumty. I know we are far apart right now and can’t celebrate together, but I promise you, next year we will celebrate side-by-side, God willing. The distance doesn't matter as long as we are together.</p>
                <p>I don't want anything from this world but you. I want you to be happy and beautiful, more radiant every day. To me, no one will ever match your beauty because you are the most beautiful woman in the world. I love you so, so much, my whole life.</p>
                <p style="text-align: center; font-weight: bold; color: var(--primary-red);">I love you, Salumty.</p>
            </div>
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const teddy = document.getElementById('teddy');
        const askSection = document.getElementById('askSection');
        const messageSection = document.getElementById('messageSection');

        let noCount = 0;

        noBtn.addEventListener('click', () => {
            noCount++;
            // زرار Yes بيكبر
            const currentScale = 1 + (noCount * 0.4);
            yesBtn.style.transform = `scale(${currentScale})`;
            
            // تغيير الإيموجي لتمثيل الزعل
            const sadTeddy = ["🐼🥺", "🐼💢🐻", "😭💔", "🥀🥺"];
            teddy.innerHTML = sadTeddy[Math.min(noCount-1, sadTeddy.length-1)];

            // تغيير نص زرار No
            const messages = ["Sure?", "Salma no..", "Think again!", "You're breaking my heart!", "I'll cry!"];
            noBtn.innerText = messages[Math.min(noCount-1, messages.length-1)];
        });

        yesBtn.addEventListener('click', () => {
            askSection.style.display = 'none';
            messageSection.style.display = 'block';
            document.getElementById('card').style.maxWidth = '600px';
        });

        // قلوب بتنزل
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart-fall');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration = (Math.random() * 3 + 2) + "s";
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 5000);
        }
        setInterval(createHeart, 300);
    </script>
</body>
</html>
