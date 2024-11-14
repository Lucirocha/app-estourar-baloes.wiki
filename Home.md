Welcome to the app-estourar-baloes wiki!<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Estoure os Balões</title>
<link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Estoure os Balões!</h1>
    <p id="timer">Tempo: 30s</p>
    <p id="score">Pontuação: 0</p>
    <p id="high-score">Recorde: 0</p>
    <div id="game-container"></div>
    <button id="start-button">Iniciar Jogo</button>

    <audio id="pop-sound" src="pop.mp3"></audio>

    <script src="script.js"></script>
</body>
</html>
body {
    display: flex;
    flex-direction: column;
    align-items: center;
    background-color: #87CEEB;
    font-family: Arial, sans-serif;
}

#game-container {
    width: 100%;
    height: 500px;
    position: relative;
    border: 2px solid #333;
    overflow: hidden;
}

.balloon {
    position: absolute;
    width: 50px;
    height: 70px;
    background-color: red;
    border-radius: 50%;
    cursor: pointer;
    transition: transform 0.1s;
}

.balloon:hover {
    transform: scale(1.1);
}

#timer, #score, #high-score {
    font-size: 20px;
    margin: 10px;
}

#start-button {
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
}

const gameContainer = document.getElementById('game-container');
const scoreDisplay = document.getElementById('score');
const highScoreDisplay = document.getElementById('high-score');
const timerDisplay = document.getElementById('timer');
const startButton = document.getElementById('start-button');
const popSound = document.getElementById('pop-sound');

let score = 0;
let highScore = 0;
let gameTime = 30; // Tempo em segundos
let gameInterval;
let balloonInterval;

// Função para criar um balão
function createBalloon() {
    const balloon = document.createElement('div');
    balloon.classList.add('balloon');

    // Posição aleatória
    const x = Math.random() * (gameContainer.clientWidth - 50);
    const y = Math.random() * (gameContainer.clientHeight - 70);
    balloon.style.left = `${x}px`;
    balloon.style.top = `${y}px`;

    // Evento de clique para estourar o balão
    balloon.addEventListener('click', () => {
        score++;
        scoreDisplay.textContent = `Pontuação: ${score}`;
        popSound.play();
        balloon.remove();

        // Aumentar a dificuldade
        if (score % 5 === 0) {
            clearInterval(balloonInterval);
            balloonInterval = setInterval(createBalloon, Math.max(300, 1000 - score * 50));
        }
    });

    gameContainer.appendChild(balloon);
}

// Função para iniciar o jogo
function startGame() {
    score = 0;
    gameTime = 30;
    scoreDisplay.textContent = `Pontuação: ${score}`;
    timerDisplay.textContent = `Tempo: ${gameTime}s`;

    clearInterval(gameInterval);
    clearInterval(balloonInterval);

    gameInterval = setInterval(updateTimer, 1000);
    balloonInterval = setInterval(createBalloon, 1000);

    startButton.disabled = true;
}

// Função para atualizar o temporizador
function updateTimer() {
    gameTime--;
    timerDisplay.textContent = `Tempo: ${gameTime}s`;

    if (gameTime <= 0) {
        endGame();
    }
}

// Função para finalizar o jogo
function endGame() {
    clearInterval(gameInterval);
    clearInterval(balloonInterval);
    startButton.disabled = false;

    if (score > highScore) {
        highScore = score;
        highScoreDisplay.textContent = `Recorde: ${highScore}`;
    }

    alert(`Fim de jogo! Sua pontuação foi: ${score}`);
}

// Adiciona evento de clique ao botão de iniciar
startButton.addEventListener('click', startGame);
<iframe src="caminho/para/o/index.html" width="600" height="600"></iframe>
