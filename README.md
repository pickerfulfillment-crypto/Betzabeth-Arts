<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Arte de Betza</title>
  <style>
    body {
      margin: 0;
      font-family: 'Helvetica Neue', sans-serif;
      background-color: #f5f5f5;
      color: #333;
    }
    header {
      background-color: #fff;
      padding: 20px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      position: sticky;
      top: 0;
      z-index: 1000;
    }
    nav ul {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      gap: 20px;
    }
    nav a {
      text-decoration: none;
      color: #333;
      font-weight: bold;
    }
    .hero {
      text-align: center;
      padding: 80px 20px;
      background: #eaeaea;
    }
    .hero h1 {
      font-size: 2.5em;
      margin-bottom: 10px;
    }
    .btn {
      display: inline-block;
      padding: 12px 25px;
      margin-top: 20px;
      background: #333;
      color: #fff;
      border-radius: 25px;
      text-decoration: none;
      transition: 0.3s;
    }
    .btn:hover {
      background: #555;
    }
    .section {
      padding: 60px 20px;
      max-width: 1000px;
      margin: auto;
      text-align: center;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }
    .gallery img {
      width: 100%;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #fff;
      margin-top: 40px;
    }
    footer a {
      margin: 0 10px;
      text-decoration: none;
      color: #333;
    }
  </style>
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="#inicio">Inicio</a></li>
        <li><a href="#galeria">Galería</a></li>
        <li><a href="#sobre">Sobre mí</a></li>
        <li><a href="#contacto">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <section id="inicio" class="hero">
    <h1>Arte de Betza</h1>
    <p>Pinturas y dibujos que nacen desde el alma.</p>
    <a href="#contacto" class="btn">Encarga tu obra</a>
  </section>

  <section id="galeria" class="section">
    <h2>Galería</h2>
    <div class="gallery">
      <img src="https://via.placeholder.com/400x400" alt="Obra 1">
      <img src="https://via.placeholder.com/400x400" alt="Obra 2">
      <img src="https://via.placeholder.com/400x400" alt="Obra 3">
      <img src="https://via.placeholder.com/400x400" alt="Obra 4">
    </div>
  </section>

  <section id="sobre" class="section">
    <h2>Sobre mí</h2>
    <p>Hola, soy Betzabeth, artista apasionada por la pintura y el dibujo. Amo crear obras que transmitan emociones y cuenten historias, explorando el color, la textura y la luz. Mi arte es mi voz, mi escape y mi forma de compartir belleza con el mundo. Mi inspiración nace de la naturaleza, la magia y los sentimientos que nos conectan con lo más profundo de nuestra esencia.</p>
  </section>

  <section id="contacto" class="section">
    <h2>Contacto</h2>
    <p>¿Quieres una obra personalizada o colaborar conmigo?</p>
    <a href="mailto:reyes.betza1995@gmail.com" class="btn">Escríbeme</a>
    <div style="margin-top:20px;">
      <a href="https://www.instagram.com/Reyes.betzabeth" target="_blank">Instagram</a> |
      <a href="https://www.facebook.com/karenbetzabeth.reyeschavez" target="_blank">Facebook</a> |
      <a href="https://www.tiktok.com/@peachy0931" target="_blank">TikTok</a>
    </div>
  </section>

  <footer>
    <p>© 2025 Arte de Betza. Todos los derechos reservados.</p>
  </footer>
</body>
</html>
