<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon AI Chatbot</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            width: 90%;
            max-width: 600px;
            height: 80vh;
            background: white;
            border-radius: 10px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px 10px 0 0;
            text-align: center;
        }

        .messages {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .message {
            padding: 12px 16px;
            border-radius: 8px;
            max-width: 80%;
            word-wrap: break-word;
        }

        .user-message {
            align-self: flex-end;
            background: #667eea;
            color: white;
        }

        .bot-message {
            align-self: flex-start;
            background: #f0f0f0;
            color: #333;
        }

        .input-area {
            display: flex;
            padding: 20px;
            gap: 10px;
            border-top: 1px solid #eee;
        }

        input {
            flex: 1;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
        }

        button {
            padding: 12px 20px;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }

        button:hover {
            background: #764ba2;
        }

        button:disabled {
            background: #ccc;
            cursor: not-allowed;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🤖 Mon AI Chatbot</h1>
        </div>
        <div class="messages" id="messages"></div>
        <div class="input-area">
            <input 
                type="text" 
                id="userInput" 
                placeholder="Écrivez votre message..." 
                autocomplete="off"
            >
            <button id="sendBtn">Envoyer</button>
        </div>
    </div>

    <script>
        const messagesDiv = document.getElementById('messages');
        const userInput = document.getElementById('userInput');
        const sendBtn = document.getElementById('sendBtn');

        // Mesures de sécurité basiques
        const RATE_LIMIT = {
            maxRequests: 10,
            timeWindow: 60000 // 1 minute
        };

        let requestTimestamps = [];

        function checkRateLimit() {
            const now = Date.now();
            requestTimestamps = requestTimestamps.filter(ts => now - ts < RATE_LIMIT.timeWindow);
            
            if (requestTimestamps.length >= RATE_LIMIT.maxRequests) {
                return false;
            }
            requestTimestamps.push(now);
            return true;
        }

        function sanitizeInput(text) {
            // Nettoie l'entrée de l'utilisateur
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        async function sendMessage() {
            const message = userInput.value.trim();

            if (!message) return;

            // Vérification du rate limiting
            if (!checkRateLimit()) {
                addMessage('Bot', 'Trop de requêtes. Attendez quelques secondes...', 'bot');
                return;
            }

            // Afficher le message utilisateur
            addMessage('Vous', sanitizeInput(message), 'user');
            userInput.value = '';
            sendBtn.disabled = true;

            try {
                // Appel à votre API backend (à configurer)
                const response = await fetch('/api/chat', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({ 
                        message: message,
                        timestamp: Date.now()
                    })
                });

                if (!response.ok) {
                    throw new Error('Erreur serveur');
                }

                const data = await response.json();
                addMessage('Bot', sanitizeInput(data.reply), 'bot');

            } catch (error) {
                addMessage('Bot', 'Une erreur s\'est produite. Veuillez réessayer.', 'bot');
                console.error('Erreur:', error);
            } finally {
                sendBtn.disabled = false;
                userInput.focus();
            }
        }

        function addMessage(sender, text, type) {
            const messageEl = document.createElement('div');
            messageEl.className = `message ${type}-message`;
            messageEl.textContent = text;
            messagesDiv.appendChild(messageEl);
            messagesDiv.scrollTop = messagesDiv.scrollHeight;
        }

        // Event listeners
        sendBtn.addEventListener('click', sendMessage);
        userInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') sendMessage();
        });

        // Message de bienvenue
        addMessage('Bot', 'Bonjour! Comment puis-je vous aider?', 'bot');
    </script>
</body>
</html>
