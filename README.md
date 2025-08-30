<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Landing Page</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
        }

        header {
            background-color: #2c3e50;
            color: white;
            padding: 1rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        nav ul {
            display: flex;
            justify-content: center;
            list-style: none;
        }

        nav ul li {
            margin: 0 1rem;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 1.1rem;
        }

        nav ul li a:hover {
            color: #3498db;
        }

        #hero {
            background-color: #3498db;
            color: white;
            text-align: center;
            padding: 5rem 2rem;
            margin-top: 60px;
        }

        #hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        #hero p {
            font-size: 1.2rem;
            margin-bottom: 1.5rem;
        }

        #hero button {
            padding: 0.75rem 1.5rem;
            background-color: #e74c3c;
            border: none;
            color: white;
            cursor: pointer;
            font-size: 1rem;
            border-radius: 5px;
            transition: background-color 0.3s ease;
        }

        #hero button:hover {
            background-color: #c0392b;
        }

        #features {
            display: flex;
            justify-content: space-around;
            padding: 2rem;
            background-color: #f1f1f1;
        }

        .column {
            width: 30%;
            padding: 1rem;
            background-color: white;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            text-align: center;
            border-radius: 5px;
        }

        .column h3 {
            margin-bottom: 0.5rem;
        }

        footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 1rem;
        }

        @media (max-width: 768px) {
            #features {
                flex-direction: column;
                align-items: center;
            }

            .column {
                width: 80%;
                margin-bottom: 1rem;
            }

            #hero h1 {
                font-size: 2rem;
            }

            #hero p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    <section id="hero">
        <h1>Welcome to My Landing Page</h1>
        <p>Discover something amazing with us!</p>
        <button>Learn More</button>
    </section>
    <section id="features">
        <div class="column">
            <h3>Feature 1</h3>
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
        </div>
        <div class="column">
            <h3>Feature 2</h3>
            <p>Proin eget tortor risus. Curabitur non nulla sit amet.</p>
        </div>
        <div class="column">
            <h3>Feature 3</h3>
            <p>Vivamus magna justo, lacinia eget consectetur sed.</p>
        </div>
    </section>
    <footer>
        <p>&copy; 2025 My Landing Page</p>
    </footer>
</body>
</html># Landing-page
this is a landing page.
