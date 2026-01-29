<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ekin's Cooking Guide</title>
    <style>
        /* Basic Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }

        /* Body Styling */
        body {
            background-color: #fdf9f0; /* beige */
            color: #333;
            overflow-x: hidden;
        }

        /* Header */
        header {
            background-color: #b8e0d2; /* baby green */
            padding: 40px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        header h1 {
            font-size: 3em;
            color: white;
            text-shadow: 2px 2px #c9c9c9;
            animation: fadeInDown 2s ease;
        }

        @keyframes fadeInDown {
            0% { opacity: 0; transform: translateY(-50px); }
            100% { opacity: 1; transform: translateY(0); }
        }

        /* Scrolling Image Container */
        .scrolling-images {
            position: absolute;
            top: 0;
            right: -300px;
            width: 250px;
            animation: scrollDown 20s linear infinite;
        }

        .scrolling-images img {
            width: 100%;
            margin-bottom: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        @keyframes scrollDown {
            0% { top: -100%; }
            100% { top: 100%; }
        }

        /* Recipes Section */
        section {
            padding: 50px 20px;
        }

        section h2 {
            text-align: center;
            margin-bottom: 30px;
            font-size: 2.5em;
            color: #b8e0d2;
            position: relative;
        }

        section h2::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background-color: #b8e0d2;
            margin: 10px auto 0;
            border-radius: 2px;
        }

        .recipe {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
        }

        .recipe-card {
            background-color: white;
            width: 300px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .recipe-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 25px rgba(0,0,0,0.2);
        }

        .recipe-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .recipe-card .content {
            padding: 20px;
        }

        .recipe-card h3 {
            color: #b8e0d2;
            margin-bottom: 10px;
        }

        .recipe-card p {
            color: #555;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 20px;
            background-color: #b8e0d2;
            color: white;
            font-weight: bold;
        }

        /* Dynamic background animation (optional subtle effect) */
        body::before {
            content: '';
            position: fixed;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle at center, #b8e0d2 0%, #fdf9f0 50%, #fdf9f0 100%);
            z-index: -1;
            animation: rotateBG 60s linear infinite;
        }

        @keyframes rotateBG {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

    </style>
</head>
<body>

    <header>
        <h1>Ekin's Cooking Guide</h1>
        <!-- Scrolling images -->
        <div class="scrolling-images">
            <img src="images/pasta.jpg" alt="Pasta">
            <img src="images/burger.jpg" alt="Burger">
            <img src="images/cesar-salad.jpg" alt="Cesar Salad">
        </div>
    </header>

    <section id="pasta">
        <h2>Pasta</h2>
        <div class="recipe">
            <div class="recipe-card">
                <img src="images/pasta.jpg" alt="Pasta">
                <div class="content">
                    <h3>Pasta Recipe 1</h3>
                    <p>Placeholder for your pasta recipe description. You can edit this later with your own details.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="burger">
        <h2>Burger</h2>
        <div class="recipe">
            <div class="recipe-card">
                <img src="images/burger.jpg" alt="Burger">
                <div class="content">
                    <h3>Burger Recipe 1</h3>
                    <p>Placeholder for your burger recipe description. You can edit this later with your own details.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="cesar-salad">
        <h2>Cesar Salad</h2>
        <div class="recipe">
            <div class="recipe-card">
                <img src="images/cesar-salad.jpg" alt="Cesar Salad">
                <div class="content">
                    <h3>Cesar Salad Recipe 1</h3>
                    <p>Placeholder for your cesar salad recipe description. You can edit this later with your own details.</p>
                </div>
            </div>
        </div>
    </section>

    <footer>
        &copy; 2026 Ekin's Cooking Guide. All Rights Reserved.
    </footer>

</body>
</html>
