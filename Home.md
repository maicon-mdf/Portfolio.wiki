<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfólio - Maicon Designer</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #4a148c;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        nav {
            display: flex;
            justify-content: center;
            background-color: #6a1b9a;
            padding: 10px;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 15px;
            font-size: 18px;
        }
        nav a:hover {
            text-decoration: underline;
        }
        section {
            padding: 20px;
            max-width: 1200px;
            margin: auto;
        }
        .project {
            background: #fff;
            border-radius: 8px;
            margin: 20px 0;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }
        .project img {
            width: 100%;
            display: block;
        }
        .project-content {
            padding: 20px;
        }
        .project-content h2 {
            margin-top: 0;
            color: #4a148c;
        }
        footer {
            background-color: #4a148c;
            color: #fff;
            text-align: center;
            padding: 10px 0;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Maicon Designer</h1>
        <p>Especialista em Identidade Visual</p>
    </header>
    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#portfolio">Portfólio</a>
        <a href="#contato">Contato</a>
    </nav>

    <section id="sobre">
        <h2>Sobre</h2>
        <p>Sou Maicon Designer, especializado em criar identidades visuais que conectam marcas ao seu público. Cada projeto é uma oportunidade de transformar ideias em designs impactantes e memoráveis.</p>
    </section>

    <section id="portfolio">
        <h2>Portfólio</h2>

        <div class="project">
            <img src="/mnt/data/110.png" alt="Carolina Resina">
            <div class="project-content">
                <h2>Carolina Resina</h2>
                <p><strong>Cliente:</strong> Carolina Bertolis<br>
                <strong>Empresa:</strong> Carolina Resina<br>
                <strong>Nicho:</strong> Decoração em resina</p>
                <p>História: Carolina iniciou seu trabalho com incentivo de amigos e família, criando objetos de resina que trazem memórias especiais, como chaveiros personalizados e marcadores de páginas.</p>
            </div>
        </div>

        <div class="project">
            <img src="/mnt/data/caixa-resina.png" alt="Mockup Carolina Resina">
            <div class="project-content">
                <h2>Mockup - Carolina Resina</h2>
                <p>Aplicação da marca em embalagens exclusivas para reforçar a identidade visual.</p>
            </div>
        </div>

        <div class="project">
            <img src="/mnt/data/frente.png" alt="Logo Carolina Resina">
            <div class="project-content">
                <h2>Logo Atualizada</h2>
                <p>Apresentação da identidade renovada, destacando o conceito de memórias e personalização.</p>
            </div>
        </div>

    </section>

    <section id="contato">
        <h2>Contato</h2>
        <p>Interessado em trabalhar comigo? Entre em contato!</p>
        <p>Email: <a href="mailto:maicondesigner@example.com">maicondesigner@example.com</a></p>
        <p>Telefone: (31) 9 8765-4321</p>
    </section>

    <footer>
        <p>&copy; 2025 Maicon Designer. Todos os direitos reservados.</p>
    </footer>
</body>
</html>
