<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Salut Français — Курсы французского языка</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --french-blue: #1a2a6c;
            --french-red: #e63946;
            --cream: #fdfcf0;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--cream);
            color: #333;
        }

        /* Стили для Hero-секции */
        .hero-section {
            height: 100vh;
            min-height: 600px;
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), 
                        url('https://images.unsplash.com/photo-1502602898657-3e91760cbb34?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            color: white;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            margin-bottom: 1.5rem;
        }

        .btn-french {
            background-color: var(--french-red);
            color: white;
            padding: 15px 35px;
            border-radius: 50px;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: 0.3s;
            border: none;
        }

        .btn-french:hover {
            background-color: #b92e3a;
            transform: scale(1.05);
            color: white;
        }

        .navbar-brand {
            font-family: 'Playfair Display', serif;
            font-weight: bold;
            font-size: 1.5rem;
            color: white !important;
        }
    </style>
</head>
<body>

    <nav class="navbar navbar-expand-lg navbar-dark position-absolute w-100">
        <div class="container">
            <a class="navbar-brand" href="#">Salut Français</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#">Программы</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Методика</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">О нас</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <section class="hero-section">
        <div class="container text-center">
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <h1 class="display-2">Заговорите на французском так, будто вы уже в Париже</h1>
                    <p class="lead mb-5">Погружение в язык через культуру, живое общение и современные методики. От нуля до уровня B2.</p>
                    <a href="#contact" class="btn btn-french btn-lg">Записаться на пробный урок</a>
                </div>
            </div>
        </div>
    </section>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
