<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Investidor Estratégico 2026</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background-color: #000;
    color: #fff;
}

.hero {
    text-align: center;
    padding: 100px 20px;
    background: radial-gradient(circle at top, #1a1a1a 0%, #000 70%);
}

.hero h1 {
    font-size: 52px;
    color: #FFD700;
    font-weight: 800;
}

.hero p {
    font-size: 20px;
    max-width: 700px;
    margin: 20px auto;
    color: #ccc;
}

.section {
    padding: 80px 20px;
    max-width: 1100px;
    margin: auto;
}

.section-dark {
    background: #0d0d0d;
}

h2 {
    color: #FFD700;
    text-align: center;
    margin-bottom: 40px;
}

.card {
    background: #111;
    padding: 30px;
    border-radius: 15px;
    margin-top: 20px;
    box-shadow: 0 0 30px rgba(255,215,0,0.08);
}

.button {
    display: inline-block;
    padding: 18px 45px;
    margin-top: 30px;
    background: linear-gradient(45deg, #FFD700, #ffcc00);
    color: #000;
    font-size: 20px;
    font-weight: 800;
    text-decoration: none;
    border-radius: 50px;
    box-shadow: 0 10px 30px rgba(255,215,0,0.6);
    transition: 0.3s;
}

.button:hover {
    transform: scale(1.05);
}

.price-box {
    text-align: center;
    background: #111;
    padding: 50px;
    border-radius: 20px;
    box-shadow: 0 0 40px rgba(255,215,0,0.2);
}

.old-price { color: #888; font-size: 22px; }
.price { font-size: 42px; color: #FFD700; font-weight: 800; }

.timer {
    font-size: 28px;
    color: red;
    font-weight: bold;
    margin: 20px 0;
}

.security {
    margin-top: 20px;
    color: #4CAF50;
}

.floating-button {
    position: fixed;
    bottom: 25px;
    right: 25px;
    background: linear-gradient(45deg, #FFD700, #ffcc00);
    color: #000;
    padding: 18px 35px;
    border-radius: 50px;
    font-weight: bold;
    text-decoration: none;
    box-shadow: 0 10px 35px rgba(255,215,0,0.7);
}

footer {
    text-align: center;
    padding: 50px;
    background: #000;
    color: #777;
}
</style>
</head>

<body>

<section class="hero">
    <h1>INVESTIDOR ESTRATÉGICO 2026</h1>
    <p>Aprenda a transformar seu dinheiro em patrimônio sólido com estratégia e visão de longo prazo.</p>
    <a href="https://pay.kiwify.com.br/qr44Rqo" class="button" target="_blank">
        QUERO ACESSO IMEDIATO
    </a>
</section>

<section class="section section-dark">
    <h2>Baseado em Estratégias Utilizadas por Investidores Experientes</h2>
    <div class="card">
        Método estruturado com foco em controle de risco, diversificação internacional e crescimento composto.
    </div>
</section>

<section class="section">
    <h2>O Que Você Vai Dominar</h2>
    <div class="card">
        ✔ Controle de risco profissional<br><br>
        ✔ Estratégias inteligentes de investimento<br><br>
        ✔ Crescimento com juros compostos<br><br>
        ✔ Proteção contra inflação e crises
    </div>
</section>

<section class="section section-dark">
    <h2>Resultados Reais</h2>
    <div class="card">
        "Comecei do zero e hoje invisto com segurança." – Carlos M.
    </div>
    <div class="card">
        "Aprendi a proteger meu dinheiro e organizar minha carteira." – Juliana R.
    </div>
</section>

<section class="section">
    <div class="card" style="border:1px solid #FFD700;">
        <h2>⚠️ Condição Especial de Lançamento</h2>
        Valor promocional disponível por tempo limitado.
    </div>
</section>

<section class="section section-dark">
    <div class="card">
        <h2>O Custo de Não Agir</h2>
        Cada mês sem estratégia pode significar oportunidades perdidas.
        <br><br>
        <strong>O melhor momento para estruturar seus investimentos é agora.</strong>
    </div>
</section>

<section class="section">
    <div class="card" style="text-align:center;">
        <h2>Garantia de 7 Dias</h2>
        Você pode acessar o conteúdo e avaliar com tranquilidade.
    </div>
</section>

<section class="section section-dark">
    <div class="price-box">
        <h2>Oferta Especial</h2>
        <p class="old-price">De <s>R$25,67</s></p>
        <p class="price">Por apenas R$15,34</p>

        <div class="timer" id="countdown">05:00</div>

        <p><strong>Restam poucas horas para garantir o desconto.</strong></p>

        <a href="https://pay.kiwify.com.br/qr44Rqo" class="button" target="_blank">
            GARANTIR MINHA VAGA
        </a>

        <div class="security">
            ✔ Pagamento 100% Seguro | ✔ Acesso imediato
        </div>
    </div>
</section>

<footer>
    © 2026 Investidor Estratégico - Todos os direitos reservados
</footer>

<a href="https://pay.kiwify.com.br/qr44Rqo" class="floating-button" target="_blank">
    COMPRAR AGORA
</a>

<script>
var time = 300;
var countdown = document.getElementById("countdown");

var timer = setInterval(function() {
    var minutes = Math.floor(time / 60);
    var seconds = time % 60;
    seconds = seconds < 10 ? "0" + seconds : seconds;
    countdown.innerHTML = minutes + ":" + seconds;
    time--;

    if (time < 0) {
        clearInterval(timer);
        countdown.innerHTML = "OFERTA ENCERRADA!";
    }
}, 1000);
</script>

</body>
</html>
