<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Meu Site</title>

    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;

            /* IMAGEM DE FUNDO (troque se quiser) */
            background-image: url('https://wallpapers.com/images/high/meme-laptop-f0kencbc6gl00m7d.webp');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
        }

        .btn-youtube {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 15px 25px;
            font-size: 18px;
            font-weight: bold;
            color: white;
            background: #ff0000;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn-youtube:hover {
            background: #cc0000;
            transform: scale(1.1);
        }

        .btn-youtube img {
            width: 24px;
            height: 24px;
        }
    </style>
</head>
<body>

    <button class="btn-youtube" onclick="irYoutube()">
        <img src="https://cdn-icons-png.flaticon.com/512/1384/1384060.png">
        YouTube
    </button>

    <script>
        function irYoutube() {
            window.open("https://www.youtube.com/@SlowTnnkk1533", "_blank");
        }
    </script>

</body>
</html>
