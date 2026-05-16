<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Site Projeto</title>
  <style>
    body{font-family:Arial,sans-serif;margin:0;background:#0f172a;color:#fff}
    header{background:#1e293b;padding:20px;text-align:center}
    nav a{color:#38bdf8;margin:0 15px;text-decoration:none;font-weight:bold}
    section{padding:40px}
    .galeria{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
    .galeria img{width:100%;border-radius:10px}
    table{width:100%;border-collapse:collapse;margin-top:20px}
    td,th{border:1px solid #38bdf8;padding:10px}
    form{display:flex;flex-direction:column;gap:10px;max-width:400px}
    input,textarea,button{padding:10px;border-radius:8px;border:none}
    button{background:#38bdf8;color:#000;font-weight:bold}
    footer{background:#1e293b;text-align:center;padding:20px}
  </style>
</head>
<body>
<header>
<h1>Meu Site de Programação</h1>
<img src="imagenc:\Users\eduar\OneDrive\Área de Trabalho\R.jpgs/R.jpg" width="150" alt="Logo Uniube"> 
<nav>
<a href="#inicio">Início</a>
<a href="#galeria">Galeria</a>
<a href="#tabela">Tabela</a>
<a href="#contato">Contato</a>
</nav>
</header>
<section id="inicio"><h2>Bem-vindo</h2><ul><li>HTML</li><li>CSS</li><li>JavaScript</li></ul></section>
<section id="galeria"><h2>Galeria</h2><div class="galeria"><img src="https://picsum.photos/300/200?1"><img src="https://picsum.photos/300/200?2"><img src="https://picsum.photos/300/200?3"></div></section>
<section id="tabela"><h2>Tabela</h2><table><tr><th>Tecnologia</th><th>Nível</th></tr><tr><td>HTML</td><td>Intermediário</td></tr><tr><td>CSS</td><td>Intermediário</td></tr></table></section>
<section id="contato"><h2>Fale Conosco</h2><form><input placeholder="Nome"><input placeholder="Email"><textarea placeholder="Mensagem"></textarea><button>Enviar</button></form></section>
<footer>RA: 5158352 - Richard Eduardo Ferreira Rosa</footer>
</body>
</html>

