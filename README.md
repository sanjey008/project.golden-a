<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sanjey's Golden AI Assistant</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      flex-direction: column;
      background: linear-gradient(135deg, #ffd700, #ffffff);
      font-family: Arial, sans-serif;
      color: #333;
    }

    /* Top Bar */
    header {
      text-align: center;
      padding: 20px;
      font-size: 28px;
      font-weight: bold;
      color: #8b7500;
      background: linear-gradient(to right, #ffd700, white);
      border-bottom: 4px solid #ffd700;
      box-shadow: 0px 2px 8px rgba(0,0,0,0.2);
    }

    /* Layout with Sidebar */
    .container {
      flex: 1;
      display: flex;
    }

    /* Sidebar */
    .sidebar {
      width: 200px;
      background: linear-gradient(to bottom, white, #ffd700);
      padding: 20px;
      border-right: 3px solid #ffd700;
      box-shadow: 2px 0 8px rgba(0,0,0,0.15);
    }

    .sidebar h3 {
      color: #8b7500;
      margin-bottom: 15px;
      text-align: center;
    }

    .sidebar button {
      display: block;
      width: 100%;
      margin: 10px 0;
      padding: 10px;
      border: none;
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.7);
      cursor: pointer;
      font-weight: bold;
      font-size: 16px;
      color: #8b7500;
      transition: 0.3s;
    }

    .sidebar button:hover {
      background: #ffd700;
      color: white;
    }

    /* Chat Section */
    .chat-section {
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    #chat-box {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
      background: rgba(255, 255, 255, 0.5);
      border-radius: 10px;
      margin: 10px;
    }

    .message {
      margin: 10px 0;
      padding: 10px 15px;
      border-radius: 15px;
      max-width: 70%;
    }

    .user {
      background: #ffd700;
      align-self: flex-end;
      margin-left: auto;
    }

    .bot {
      background: white;
      border: 1px solid #ffd700;
      margin-right: auto;
    }

    #input-area {
      display: flex;
      padding: 10px;
      background: rgba(255, 255, 255, 0.7);
      border-top: 3px solid #ffd700;
    }

    #input {
      flex: 1;
      padding: 10px;
      border: 2px solid #ffd700;
      border-radius: 10px;
      font-size: 16px;
    }

    button.send-btn {
      margin-left: 10px;
      padding: 10px 20px;
      font-size: 16px;
      border: none;
      border-radius: 10px;
      background: #ffd700;
      color: white;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0px 2px 6px rgba(0,0,0,0.2);
    }

    button.send-btn:hover {
      background: #e6c200;
    }

    /* Footer Bar */
    footer {
      text-align: center;
      padding: 10px;
      font-size: 14px;
      background: linear-gradient(to right, white, #ffd700);
      border-top: 4px solid #ffd700;
      color: #8b7500;
      box-shadow: 0px -2px 8px rgba(0,0,0,0.2);
    }

    /* Popup Modal */
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.5);
      justify-content: center;
      align-items: center;
    }

    .modal-content {
      background: white;
      padding: 20px;
      border-radius: 15px;
      text-align: center;
      border: 3px solid #ffd700;
      box-shadow: 0px 4px 12px rgba(0,0,0,0.3);
      position: relative;
    }

    .modal-content h2 {
      color: #8b7500;
      margin-bottom: 15px;
    }

    .modal-content ul {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .modal-content ul li {
      margin: 8px 0;
      font-weight: bold;
      color: #555;
    }

    .close-btn {
      margin-top: 15px;
      padding: 8px 15px;
      background: #ffd700;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
    }

    .close-btn:hover {
      background: #e6c200;
    }

    /* Bulb Icon */
    .bulb {
      font-size: 50px;
      color: #ffd700;
      margin-bottom: 10px;
      animation: glow 1.5s infinite alternate;
    }

    @keyframes glow {
      from { text-shadow: 0 0 5px #ffd700; }
      to { text-shadow: 0 0 20px #ffea00, 0 0 30px #ffd700; }
    }
  </style>
</head>
<body>
  <!-- Top Bar -->
  <header>🌟 Welcome Sanjey! Your Golden AI Assistant 🌟</header>

  <!-- Layout -->
  <div class="container">
    <!-- Sidebar -->
    <div class="sidebar">
      <h3>✨ Menu</h3>
      <button>💬 Chat</button>
      <button onclick="showTips()">⚡ Quick Tips</button>
      <button onclick="showAbout()">🌟 About You</button>
      <button>🎯 More</button>
    </div>

    <!-- Chat Section -->
    <div class="chat-section">
      <div id="chat-box"></div>

      <div id="input-area">
        <input type="text" id="input" placeholder="Ask me anything gently..." />
        <button class="send-btn" onclick="sendMessage()">Send</button>
      </div>
    </div>
  </div>

  <!-- Bottom Bar -->
  <footer>✨ Powered by Sanjey’s Golden World ✨</footer>

  <!-- About You Modal -->
  <div id="aboutModal" class="modal">
    <div class="modal-content">
      <h2>🌟 About You 🌟</h2>
      <p><strong>Name:</strong> D. Sanjey</p>
      <p>💡 He was the creator of this AI Website!</p>
      <button class="close-btn" onclick="closeAbout()">Close</button>
    </div>
  </div>

  <!-- Tips Modal -->
  <div id="tipsModal" class="modal">
    <div class="modal-content">
      <div class="bulb">💡</div>
      <h2>Golden Tips</h2>
      <ul>
        <li>✨ Stay positive, shine like gold!</li>
        <li>📚 Learn something new every day.</li>
        <li>💪 Hard work brings success.</li>
        <li>🌟 Believe in yourself, Sanjey!</li>
      </ul>
      <button class="close-btn" onclick="closeTips()">Close</button>
    </div>
  </div>

  <script>
    const chatBox = document.getElementById("chat-box");

    function addMessage(text, sender) {
      const msg = document.createElement("div");
      msg.classList.add("message", sender);
      msg.innerText = text;
      chatBox.appendChild(msg);
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    function sendMessage() {
      const input = document.getElementById("input");
      const text = input.value.trim();
      if (!text) return;

      addMessage(text, "user");
      input.value = "";

      // Simple AI responses
      let response = "I’m here, Sanjey!";
      if (text.toLowerCase().includes("hello")) {
        response = "Hello Sanjey! How can I help you today?";
      } else if (text.toLowerCase().includes("your name")) {
        response = "I’m your golden AI assistant 🌟";
      } else if (text.toLowerCase().includes("how are you")) {
        response = "I’m shining bright, just like gold! ✨";
      } else {
        response = "That’s a wonderful question, Sanjey! 🌼";
      }

      setTimeout(() => addMessage(response, "bot"), 600);
    }

    // About You Modal functions
    function showAbout() {
      document.getElementById("aboutModal").style.display = "flex";
    }
    function closeAbout() {
      document.getElementById("aboutModal").style.display = "none";
    }

    // Tips Modal functions
    function showTips() {
      document.getElementById("tipsModal").style.display = "flex";
    }
    function closeTips() {
      document.getElementById("tipsModal").style.display = "none";
    }
  </script>
</body>
</html>
