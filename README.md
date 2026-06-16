# sustentabilidade-em-acao-
sustentabilidade-site/
├── index.html
├── style.css
└── script.js
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sustentabilidade 🌱</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🌱 Sustentabilidade</h1>
  <p>Cuidar do planeta é cuidar do futuro</p>
</header>

<main>

  <section class="card">
    <h2>🌍 O que é sustentabilidade?</h2>
    <p>
      Sustentabilidade é usar os recursos naturais de forma consciente,
      garantindo que as futuras gerações também possam viver bem.
    </p>
  </section>

  <section class="card">
    <h2>♻️ Pilares da sustentabilidade</h2>

    <ul>
      <li>🌿 Ambiental: proteção da natureza</li>
      <li>👥 Social: qualidade de vida para todos</li>
      <li>💰 Econômico: uso responsável dos recursos</li>
    </ul>
  </section>

  <section class="card">
    <h2>🌎 Exemplos no dia a dia</h2>

    <ul>
      <li>🚲 Usar bicicleta ou transporte público</li>
      <li>💡 Economizar energia elétrica</li>
      <li>💧 Evitar desperdício de água</li>
      <li>♻️ Reciclar o lixo corretamente</li>
      <li>🥦 Consumir de forma consciente</li>
    </ul>
  </section>

  <section class="card">
    <h2>🌟 Por que é importante?</h2>
    <p>
      A sustentabilidade ajuda a preservar o meio ambiente,
      melhora a qualidade de vida e combate as mudanças climáticas.
    </p>
  </section>

  <button onclick="mensagem()">💬 Clique para reflexão</button>

  <p id="msg"></p>

</main>

<script src="script.js"></script>
</body>
</html>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #e8f5e9;
  color: #1b5e20;
}

header {
  background: #1b5e20;
  color: white;
  text-align: center;
  padding: 30px;
}

main {
  max-width: 800px;
  margin: auto;
  padding: 20px;
}

.card {
  background: white;
  margin: 20px 0;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

ul {
  padding-left: 20px;
}

button {
  width: 100%;
  padding: 15px;
  background: #2e7d32;
  color: white;
  border: none;
  cursor: pointer;
  font-size: 16px;
  margin-top: 20px;
}

button:hover {
  background: #1b5e20;
}

#msg {
  text-align: center;
  margin-top: 15px;
  font-weight: bold;
}
function mensagem() {
  const mensagens = [
    "🌍 Pequenas atitudes mudam o mundo!",
    "♻️ Reduzir, reutilizar e reciclar faz diferença!",
    "🌱 O futuro depende das nossas escolhas hoje!",
    "💧 Economizar água é cuidar da vida!",
    "🌿 Cada ação sustentável importa!"
  ];

  const aleatoria = mensagens[Math.floor(Math.random() * mensagens.length)];

  document.getElementById("msg").innerText = aleatoria;
