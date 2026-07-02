DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy 6 Months, My Love!</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #ffe3e3 0%, #ffd1d1 100%);
            color: #4a4a4a;
            text-align: center;
            padding: 20px;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }
        .container {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 500px;
            width: 100%;
            box-sizing: border-box;
        }
        h1 { color: #ff4d6d; margin-bottom: 10px; font-size: 1.8rem; }
        p { font-size: 1.05rem; line-height: 1.6; }
        
        /* Counter Styling */
        .counter-box {
            background: #fff0f3;
            padding: 15px;
            border-radius: 12px;
            margin: 20px 0;
            border: 1px dashed #ff4d6d;
        }
        .counter-title { font-weight: bold; color: #ff4d6d; margin-bottom: 5px; }
        #timer { font-size: 1.1rem; font-weight: 600; color: #555; }

        .gift-box {
            font-size: 80px;
            cursor: pointer;
            transition: transform 0.3s;
            margin: 20px 0;
            display: inline-block;
        }
        .gift-box:hover { transform: scale(1.1) rotate(5deg); }
        .hidden-surprise { display: none; margin-top: 20px; animation: fadeIn 1.2s ease-in-out; }
        
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>

<div class="container">
    <h1>Happy 6-Month Anniversary! ❤️</h1>
    
    <!-- Relationship Counter -->
    <div class="counter-box">
        <div class="counter-title">Time spent loving you:</div>
        <div id="timer">Calculating our love...</div>
    </div>

    <p>Every single day of these past 6 months has been brighter because of you. I made this tiny space just for us.</p>
    
    <div class="gift-box" id="gift" onclick="revealSurprise()">🎁</div>
    <p id="instruction">Tap the gift box to unlock your surprise!</p>

    <div class="hidden-surprise" id="surprise">
        <h2>Surprise! ✨</h2>
        <!-- Replace the URL below with a link to your favorite couple photo later -->
        <img src="https://unsplash.com" alt="Us" style="width:100%; border-radius:10px; box-shadow: 0 4px 15px rgba(0,0,0,0.1);">
        <p style="font-style: italic; color: #777; margin-top: 15px;">"I love you not only for what you are, but for what I am when I am with you."</p>
        <p>❤️ Looking forward to many more months of laughter, late-night talks, and adventures with you! ❤️</p>
    </div>
</div>

<script>
    // 1. CHANGE THIS DATE to the exact day you started dating (Format: YYYY-MM-DD)
    const startDate = new Date("2026-01-02T00:00:00"); 

    function updateCounter() {
        const now = new Date();
        const difference = now - startDate;

        const days = Math.floor(difference / (1000 * 60 * 60 * 24));
        const hours = Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
        const minutes = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
        const seconds = Math.floor((difference % (1000 * 60)) / 1000);

        document.getElementById("timer").innerHTML = 
            days + " Days, " + hours + " Hours, " + minutes + " Mins, " + seconds + " Secs";
    }
    
    setInterval(updateCounter, 1000);
    updateCounter();

    function revealSurprise() {
        document.getElementById('surprise').style.display = 'block';
        document.getElementById('gift').style.display = 'none';
        document.getElementById('instruction').style.display = 'none';
    }
</script>
</body>
</html>
