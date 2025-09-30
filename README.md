<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Documentos Escolares</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      margin: 0;
      padding: 0;
    }
    header {
      background: #003366;
      color: white;
      padding: 15px;
      text-align: center;
    }
    .contenedor {
      max-width: 800px;
      margin: 20px auto;
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    h2 {
      color: #003366;
    }
    .documento {
      margin-bottom: 30px;
    }
    iframe {
      width: 100%;
      height: 500px;
      border: none;
    }
  </style>
</head>
<body>
  <header>
    <h1>Documentos Escolares</h1>
  </header>

  <div class="contenedor">
    <h2>Lista de Documentos</h2>

    <!-- Documento 1 -->
    <div class="documento">
      <h3>Trabajo 1 - Matemáticas</h3>
      <iframe src="documentos/trabajo1.pdf"></iframe>
    </div>

    <!-- Documento 2 -->
    <div class="documento">
      <h3>Ensayo - Historia</h3>
      <iframe src="documentos/ensayo_historia.pdf"></iframe>
    </div>

    <!-- Documento 3 -->
    <div class="documento">
      <h3>Guía de Física</h3>
      <iframe src="documentos/guia_fisica.pdf"></iframe>
    </div>

  </div>
</body>
</html>
