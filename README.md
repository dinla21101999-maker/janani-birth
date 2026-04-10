# janani-birth
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday!</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&family=Great+Vibes&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary-gold: #d4af37;
            --dark-bg: #1a1a1a;
            --text-light: #f4f4f4;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--text-light);
            font-family: 'Poppins', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow: hidden;
            text-align: center;
        }

        .container {
            padding: 20px;
            z-index: 1;
            width: 90%;
            max-width: 500px;
        }

        .photo-frame {
            width: 250px;
            height: 250px;
            margin: 0 auto 20px;
            border: 5px solid var(--primary-gold);
            border-radius: 50%;
            overflow: hidden;
            box-shadow: 0 0 25px rgba(212, 175, 55, 0.4);
            background: #333; /* Placeholder color */
        }

        .photo-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        h1 {
            font-family: 'Great Vibes', cursive;
            font-size: 3.5rem;
            color: var(--primary-gold);
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        p {
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 30px;
            opacity: 0.9;
        }

        .wish-btn {
            background: var(--primary-gold);
            color: black;
            border: none;
            padding: 15px 40px;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
        }

        .wish-btn:active {
            transform: scale(0.95);
        }

        /* Responsive Adjustments */
        @media (max-width: 480px) {
            h1 { font-size: 2.8rem; }
            .photo-frame { width: 200px; height: 200px; }
            p { font-size: 1rem; }
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="photo-frame">
            <img src="janani.jpg">
        </div>

        <h1>Happy Birthday!</h1>
        
        <p>Wishing you a day filled with joy, laughter, and endless prosperity. May this year be your best one yet!</p>

        <button class="wish-btn" onclick="celebrate()">TAP FOR SURPRISE! 🎊</button>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        // Automatic celebration on load
        window.onload = () => {
            celebrate();
        };

        function celebrate() {
            var duration = 3 * 1000;
            var end = Date.now() + duration;

            (function frame() {
                confetti({
                    particleCount: 5,
                    angle: 60,
                    spread: 55,
                    origin: { x: 0 },
                    colors: ['#d4af37', '#ffffff', '#f4f4f4']
                });
                confetti({
                    particleCount: 5,
                    angle: 120,
                    spread: 55,
                    origin: { x: 1 },
                    colors: ['#d4af37', '#ffffff', '#f4f4f4']
                });

                if (Date.now() < end) {
                    requestAnimationFrame(frame);
                }
            }());
        }
    </script>
</body>
</html>
