code of small chatybot ai by js 




 this is naruto created by Hariom



<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>मेरा चैटबॉट (English & Hindi)</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #9caf6c; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; }
        .chat-container { width: 400px; background: white; border-radius: 10px; box-shadow: 0 0 10px rgba(0,0,0,0.1); padding: 20px; }
        .chat-box { height: 300px; overflow-y: auto; border: 1px solid #ccc; padding: 10px; margin-bottom: 10px; }
        input { width: 80%; padding: 10px; }
        button { padding: 10px; background: #007bff; color: white; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <div class="chat-container">
        <h2>Naruto</h2>
        <div id="chat-box" class="chat-box"></div>
        <input type="text" id="user-input" placeholder="Type your message...">
        <button onclick="sendMessage()">Send</button>
    </div>

    <script>
         responses = {
            // English responses
            "hello": "Hello! How can I help?",
            "hi": "Hi! What can I do for you?",
            "how are you": "I'm good, thanks! How about you?",
            "bye": "Goodbye! Have a great day.",
            "owner":"Hari Om ",
            // Hindi responses
            "हैलो": "नमस्ते! कैसे मदद कर सकता हूँ?",
            "नमस्ते": "नमस्ते! आप क्या पूछना चाहते हैं?",
            "क्या हाल है": "मैं ठीक हूँ, धन्यवाद! आप कैसे हैं?",
            "अलविदा": "अलविदा! अच्छा दिन रहे।",
            // Default (Hindi)
            "default": "क्षमा करें, मैं समझ नहीं पाया।"
        };

        function detectLanguage(message) {
            // Simple check: if message contains Hindi characters, assume Hindi
            const hindiRegex = /[\u0900-\u097F]/;
            return hindiRegex.test(message) ? "hindi" : "english";
        }

        function sendMessage() {
            const input = document.getElementById('user-input');
            const chatBox = document.getElementById('chat-box');
            const userMessage = input.value.trim();
            if (userMessage === '') return;

            // Display user message
            chatBox.innerHTML += `<p><strong>You:</strong> ${userMessage}</p>`;
            input.value = '';

            // Detect language and get response
            const lang = detectLanguage(userMessage);
            let botResponse = responses[userMessage.toLowerCase()] || responses["default"];

            // If no exact match, use default in detected language
            if (!responses[userMessage.toLowerCase()]) {
                botResponse = lang === "hindi" ? "क्षमा करें, मैं समझ नहीं पाया।" : "Sorry, I didn't understand.";
            }

            setTimeout(() => {
                chatBox.innerHTML += `<p><strong>Naruto</strong> ${botResponse}</p>`;
                chatBox.scrollTop = chatBox.scrollHeight;
            }, 500);
        }

        // Send on Enter key
        document.getElementById('user-input').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') sendMessage();
        });
    </script>
</body>
</html>

