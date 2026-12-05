<!DOCTYPE html>
if (
    text.includes("ben kimim") ||
    text.includes("ben kim")
) {
    return "Sen bir kullanıcısın, bro! 😎";
}
<!DOCTYPE html>
if (
    text.includes("ben kimim") ||
    text.includes("ben kim")
) {
    return "Sen bir kullanıcısın, bro! 😎";
}
function gameAIResponse(message) {
    let text = message.toLowerCase();

    if (text.includes("valorant")) {
        return "Evet bro! Hatta beni yapan kişi Mekaedgar efendi bu oyunu çok sever!";
    }

    if (text.includes("kim yaptı") || text.includes("yapımcın kim")) {
        return "Beni yapan kişi Mekaedgar efendi, bro!";
    }

    return "Tabii bro! Sana nasıl yardımcı olabilirim?";
}
function gameAIResponse(message) {
    message = message.toLowerCase();

    if (message.includes("kim yaptı") || message.includes("yapımcın kim")) {
        return "Beni yapan kişi Mekaedgar efendi, bro! 😎";
    }

    return "Tabii bro! Sana nasıl yardımcı olabilirim?";
}

<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GAMEAI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #050914;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #0b1830;
  padding: 24px;
  text-align: center;
  border-bottom: 2px solid #function gameAIResponse(message) {
    let text = message.toLowerCase();

    if (text.includes("valorant")) {
        return "Evet bro! Hatta beni yapan kişi Mekaedgar efendi bu oyunu çok sever!";
    }

    if (text.includes("kim yaptı") || text.includes("yapımcın kim")) {
        return "Beni yapan kişi Mekaedgar efendi, bro!";
    }

    return "Tabii bro! Sana nasıl yardımcı olabilirim?";
}

header h1 {
  margin: 0;
  color: #25aaff;
  font-size: 34px;
  letter-spacing: 4px;
}

header p {
  color: #8baaca;
}

main {
  width: 100%;
  max-width: 650px;
  margin: auto;
  padding: 18px;
}

.welcome {
  background: #10213b;
  padding: 20px;
  border-radius: 15px;
  border: 1px solid #168cff;
  margin-bottom: 25px;
}

h2 {
  color: #36baff;
}

.categories {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

button {
  border: none;
  background: #087dce;
  color: white;
  padding: 12px 16px;
  border-radius: 10px;
  font-size: 14px;
  cursor: pointer;
}

button:hover {
  background: #159eff;
}

#chat {
  height: 320px;
  overflow-y: auto;
  background: #091326;
  border: 1px solid #18395e;
  padding: 12px;
  border-radius: 13px;
  margin: 15px 0;
}

.msg {
  padding: 12px;
  margin: 10px 0;
  border-radius: 10px;
  line-height: 1.5;
  white-space: pre-wrap;
}

.ai {
  background: #132846;
  border-left: 3px solid #36baff;
}

.user {
  background: #103c65;
  border-left: 3px solid #168cff;
}

.input-area {
  display: flex;
  gap: 8px;
}

input {
  flex: 1;
  min-width: 0;
  padding: 14px;
  border-radius: 10px;
  border: 1px solid #168cff;
  background: #101e35;
  color: white;
  font-size: 16px;
}

footer {
  text-align: center;
  padding: 25px;
  color: #7186a5;
}
</style>
</head>

<body>

<header>
  <h1>GAMEAI</h1>
  <p>YOUR ULTIMATE GAMING AI</p>
</header>

<main>

  <div class="welcome">
    <h2>Merhaba oyuncu!</h2>
    Ben GameAI. Oyunlar hakkında konuşabilir,
    öneriler alabilir ve yeni oyunlar keşfedebilirsin.
  </div>

  <h2>Oyun kategorileri</h2>

  <div class="categories">
    <button onclick="ask('PS5 oyunları öner')">PS5</button>
    <button onclick="ask('Ücretsiz oyunlar öner')">Ücretsiz</button>
    <button onclick="ask('Eğitici oyunlar öner')">Eğitici</button>
    <button onclick="ask('Co-op oyunlar öner')">Co-op</button>
    <button onclick="ask('Yarış oyunları öner')">Yarış</button>
  </div>

  <h2>GameAI ile sohbet</h2>

  <div id="chat">
    <div class="msg ai">
      Merhaba! Ben GameAI.
      Bana oyunlarla ilgili istediğini sorabilirsin!
    </div>
  </div>

  <div class="input-area">
    <input
      id="question"
      type="text"
      placeholder="Bir şey sor..."
      autocomplete="off"
    >
    <button onclick="send()">Gönder</button>
  </div>

</main>

<footer>
  GAMEAI © 2026
</footer>

<script>
function ask(text) {
  document.getElementById("question").value = text;
  send();
}

function addMessage(text, type) {
  const chat = document.getElementById("chat");
  const message = document.createElement("div");

  message.className = "msg " + type;
  message.textContent = text;

  chat.appendChild(message);
  chat.scrollTop = chat.scrollHeight;
}

function getAnswer(question) {
  const q = question.toLocaleLowerCase("tr");

  if (q.includes("merhaba") || q.includes("selam")) {
    return "Merhaba! Ben GameAI. Bugün hangi oyunları keşfediyoruz?";
  }

  if (q.includes("ücretsiz")) {
    return "Ücretsiz oyunları PlayStation Store üzerinden inceleyebilirsin. Bazı çevrimiçi özellikler PS Plus gerektirebilir.";
  }

  if (q.includes("ps5")) {
    return "PS5 için Astro's Playroom, Rocket League ve Fall Guys oyunlarını inceleyebilirsin.";
  }

  if (q.includes("eğitici") || q.includes("matematik")) {
    return "Matematik, mantık ve bulmaca oyunlarını deneyebilirsin. Öğrenirken eğlenmek güzel!";
  }

  if (q.includes("co-op")) {
    return "Co-op oyunlar arkadaşlarınla birlikte oynamanı sağlar. Birlikte oynayabileceğin oyunları araştırabiliriz.";
  }

  if (q.includes("yarış")) {
    return "Yarış oyunlarında Rocket League gibi farklı seçenekleri inceleyebilirsin.";
  }

  if (q.includes("fortnite")) {
    return "Fortnite farklı oyun modlarına sahip bir oyundur. Hangi modu hakkında bilgi istiyorsun?";
  }

  return "Güzel soru! Ben şu anda temel cevaplar verebilen GameAI prototipiyim. Gerçek yapay zekâ bağlantısını sonraki aşamada kuracağız.";
}

function send() {
  const input = document.getElementById("question");
  const question = input.value.trim();

  if (!question) return;

  addMessage(question, "user");

  const answer = getAnswer(question);
  addMessage(answer, "ai");

  input.value = "";
  input.focus();
}

document.addEventListener("DOMContentLoaded", function() {
  const input = document.getElementById("question");

  input.addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
      send();
    }
  });
});
</script>

</body>
</html>
<footer>
  <p>© 2026 GAMEAI</p>
  <p>Developed by <strong>MEKAEDGAR</strong></p>
</footer>
function gameAIResponse(message) {
    message = message.toLowerCase();

    if (message.includes("kim yaptı") || message.includes("yapımcın kim")) {
        return "Beni yapan kişi Mekaedgar efendi, bro! 😎";
    }

    if (message.includes("valorant")) {
        return "Evet bro! Hatta beni yapan kişi Mekaedgar efendi bu oyunu çok sever! 🎮";
    }

    return "Tabii bro! Sana nasıl yardımcı olabilirim?";
}