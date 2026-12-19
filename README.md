
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JARVIS AI</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #050d18;
  color: #00d9ff;
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 35px 18px;
}
h1 {
  letter-spacing: 8px;
  margin-top: 35px;
}
.circle {
  width: 190px;
  height: 190px;
  border: 3px solid #00d9ff;
  border-radius: 50%;
  margin: 55px auto 30px;
  display: grid;
  place-items: center;
  box-shadow: 0 0 30px #00aaff;
  font-size: 48px;
}
button {
  background: transparent;
  color: #00d9ff;
  border: 1px solid #00d9ff;
  padding: 15px 25px;
  border-radius: 8px;
  margin: 8px;
  font-size: 16px;
}
#output {
  margin: 30px auto;
  max-width: 500px;
  color: white;
  min-height: 50px;
}
</style>
</head>
<body>

<h1>J.A.R.V.I.S.</h1>
<p>PERSONAL AI ASSISTANT</p>

<div class="circle">J</div>

<p id="status">SYSTEM ONLINE</p>

<button onclick="startListening()">🎤 SPEAK</button>
<button onclick="speak('I am ready, sir.')">TEST VOICE</button>

<div id="output">Waiting for command...</div>

<script>
const output = document.getElementById("output");
const status = document.getElementById("status");

function speak(text) {
  speechSynthesis.cancel();
  const voice = new SpeechSynthesisUtterance(text);
  voice.lang = "ru-RU";
  voice.rate = 0.95;
  speechSynthesis.speak(voice);
  output.innerText = "JARVIS: " + text;
}

function startListening() {
  const Recognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!Recognition) {
    speak("Speech recognition is not supported in this browser.");
    return;
  }

  const recognition = new Recognition();
  recognition.lang = "ru-RU";
  recognition.onstart = () => {
    status.innerText = "LISTENING...";
  };

  recognition.onresult = (event) => {
    const command = event.results[0][0].transcript.toLowerCase();
    output.innerText = "YOU: " + command;
    processCommand(command);
  };

  recognition.onerror = () => {
    status.innerText = "SYSTEM ONLINE";
    output.innerText = "Microphone error.";
  };

  recognition.onend = () => {
    status.innerText = "SYSTEM ONLINE";
  };

  recognition.start();
}

function processCommand(command) {
  if (command.includes("привет")) {
    speak("Здравствуйте. Я Джарвис. Чем могу помочь?");
  }
  else if (command.includes("время")) {
    speak("Сейчас " + new Date().toLocaleTimeString("ru-RU"));
  }
  else if (command.includes("ютуб")) {
    speak("Открываю YouTube.");
    window.open("https://youtube.com", "_blank");
  }
  else if (command.includes("гугл")) {
    speak("Открываю Google.");
    window.open("https://google.com", "_blank");
  }
  else if (command.includes("кто ты")) {
    speak("Я Джарвис, ваш персональный помощник.");
  }
  else {
    speak("Я пока не знаю эту команду.");
  }
}
</script>

</body>
</html>
