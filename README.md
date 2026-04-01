<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Text to Command Assistant</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #4361ee;
            --primary-dark: #3a56d4;
            --secondary: #7209b7;
            --success: #4cc9f0;
            --danger: #f72585;
            --warning: #f8961e;
            --light: #f8f9fa;
            --dark: #212529;
            --gray: #6c757d;
            --card-bg: #ffffff;
            --body-bg: #f5f7ff;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            --radius: 12px;
        }

        .dark-mode {
            --card-bg: #2d3748;
            --body-bg: #1a202c;
            --light: #2d3748;
            --dark: #f8f9fa;
            --gray: #a0aec0;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: var(--body-bg);
            color: var(--dark);
            transition: all 0.3s ease;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            padding: 15px 0;
            border-bottom: 1px solid rgba(0, 0, 0, 0.1);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo i {
            font-size: 28px;
            color: var(--primary);
        }

        .logo h1 {
            font-size: 24px;
            font-weight: 700;
        }

        .header-controls {
            display: flex;
            gap: 15px;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: var(--radius);
            cursor: pointer;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s ease;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }

        .btn-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            background: var(--light);
            color: var(--dark);
            border: none;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .btn-icon:hover {
            background: var(--primary);
            color: white;
        }

        .status-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 20px;
            margin-bottom: 30px;
            box-shadow: var(--shadow);
            transition: all 0.3s ease;
        }

        .status-text {
            font-size: 16px;
            margin-bottom: 15px;
            line-height: 1.5;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .feature-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 25px;
            box-shadow: var(--shadow);
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            cursor: pointer;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
        }

        .feature-icon {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background: rgba(67, 97, 238, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
        }

        .feature-icon i {
            font-size: 30px;
            color: var(--primary);
        }

        .feature-card h3 {
            margin-bottom: 10px;
            font-size: 18px;
        }

        .feature-card p {
            color: var(--gray);
            font-size: 14px;
        }

        .chat-container {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            overflow: hidden;
            margin-bottom: 30px;
            display: none;
        }

        .chat-header {
            padding: 15px 20px;
            background: var(--primary);
            color: white;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .chat-messages {
            height: 300px;
            overflow-y: auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .message {
            max-width: 80%;
            padding: 12px 16px;
            border-radius: 18px;
            line-height: 1.4;
        }

        .user-message {
            align-self: flex-end;
            background: var(--primary);
            color: white;
            border-bottom-right-radius: 4px;
        }

        .ai-message {
            align-self: flex-start;
            background: var(--light);
            color: var(--dark);
            border-bottom-left-radius: 4px;
        }

        .chat-input {
            display: flex;
            padding: 15px;
            border-top: 1px solid rgba(0, 0, 0, 0.1);
        }

        .chat-input input {
            flex: 1;
            padding: 12px 15px;
            border: 1px solid rgba(0, 0, 0, 0.1);
            border-radius: 30px;
            outline: none;
            font-size: 16px;
        }

        .chat-input button {
            margin-left: 10px;
            background: var(--primary);
            color: white;
            border: none;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .command-history {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 20px;
            box-shadow: var(--shadow);
            display: none;
        }

        .history-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .history-list {
            max-height: 300px;
            overflow-y: auto;
        }

        .history-item {
            padding: 12px 15px;
            border-bottom: 1px solid rgba(0, 0, 0, 0.1);
            display: flex;
            justify-content: space-between;
        }

        .history-item:last-child {
            border-bottom: none;
        }

        .history-command {
            font-weight: 500;
        }

        .history-response {
            color: var(--gray);
            font-size: 14px;
        }

        .toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            padding: 12px 20px;
            background: var(--dark);
            color: white;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.3s ease;
            z-index: 1000;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .pulse {
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        @media (max-width: 768px) {
            .features-grid {
                grid-template-columns: 1fr;
            }
            
            header {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }
            
            .message {
                max-width: 90%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">
                <i class="fas fa-robot"></i>
                <h1>AI Command Assistant</h1>
            </div>
            <div class="header-controls">
                <button class="btn btn-outline" id="historyBtn">
                    <i class="fas fa-history"></i> History
                </button>
                <button class="btn btn-primary" id="voiceBtn">
                    <i class="fas fa-microphone"></i> Voice Command
                </button>
                <button class="btn-icon" id="themeToggle">
                    <i class="fas fa-moon"></i>
                </button>
            </div>
        </header>

        <div class="status-card">
            <p class="status-text" id="statusText">Ready to assist you! Choose a command method below or try voice input.</p>
            <button class="btn btn-primary pulse" id="speakBtn">
                <i class="fas fa-microphone-alt"></i> Speak Command
            </button>
        </div>

        <div class="features-grid">
            <div class="feature-card" id="textCommandCard">
                <div class="feature-icon">
                    <i class="fas fa-keyboard"></i>
                </div>
                <h3>Text Command</h3>
                <p>Type your commands and let AI execute them</p>
            </div>
            <div class="feature-card" id="voiceCommandCard">
                <div class="feature-icon">
                    <i class="fas fa-microphone"></i>
                </div>
                <h3>Voice Command</h3>
                <p>Use your voice to control the assistant</p>
            </div>
            <div class="feature-card" id="aiChatCard">
                <div class="feature-icon">
                    <i class="fas fa-comments"></i>
                </div>
                <h3>AI Chat</h3>
                <p>Have a conversation with the AI assistant</p>
            </div>
            <div class="feature-card" id="settingsCard">
                <div class="feature-icon">
                    <i class="fas fa-cog"></i>
                </div>
                <h3>Settings</h3>
                <p>Customize your AI assistant experience</p>
            </div>
        </div>

        <div class="chat-container" id="chatContainer">
            <div class="chat-header">
                <h3>AI Assistant</h3>
                <button class="btn-icon" id="closeChat">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <div class="chat-messages" id="chatMessages">
                <div class="message ai-message">
                    Hello! I'm your AI assistant. How can I help you today?
                </div>
            </div>
            <div class="chat-input">
                <input type="text" id="chatInput" placeholder="Type your message...">
                <button id="sendMessage">
                    <i class="fas fa-paper-plane"></i>
                </button>
            </div>
        </div>

        <div class="command-history" id="commandHistory">
            <div class="history-header">
                <h3>Command History</h3>
                <button class="btn-icon" id="closeHistory">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <div class="history-list" id="historyList">
                <!-- History items will be added here -->
            </div>
        </div>

        <div class="toast" id="toast"></div>
    </div>

    <script>
        // DOM Elements
        const statusText = document.getElementById('statusText');
        const speakBtn = document.getElementById('speakBtn');
        const voiceBtn = document.getElementById('voiceBtn');
        const themeToggle = document.getElementById('themeToggle');
        const historyBtn = document.getElementById('historyBtn');
        const textCommandCard = document.getElementById('textCommandCard');
        const voiceCommandCard = document.getElementById('voiceCommandCard');
        const aiChatCard = document.getElementById('aiChatCard');
        const settingsCard = document.getElementById('settingsCard');
        const chatContainer = document.getElementById('chatContainer');
        const chatMessages = document.getElementById('chatMessages');
        const chatInput = document.getElementById('chatInput');
        const sendMessage = document.getElementById('sendMessage');
        const closeChat = document.getElementById('closeChat');
        const commandHistory = document.getElementById('commandHistory');
        const historyList = document.getElementById('historyList');
        const closeHistory = document.getElementById('closeHistory');
        const toast = document.getElementById('toast');

        // App State
        let isListening = false;
        let recognition = null;
        let commandHistoryData = JSON.parse(localStorage.getItem('commandHistory')) || [];
        let isDarkMode = localStorage.getItem('darkMode') === 'true';

        // Initialize the app
        function init() {
            // Set initial theme
            if (isDarkMode) {
                document.body.classList.add('dark-mode');
                themeToggle.innerHTML = '<i class="fas fa-sun"></i>';
            }
            
            // Initialize speech recognition if available
            initSpeechRecognition();
            
            // Load command history
            renderCommandHistory();
            
            // Set up event listeners
            setupEventListeners();
        }

        // Set up event listeners
        function setupEventListeners() {
            speakBtn.addEventListener('click', toggleSpeechRecognition);
            voiceBtn.addEventListener('click', toggleSpeechRecognition);
            themeToggle.addEventListener('click', toggleTheme);
            historyBtn.addEventListener('click', showCommandHistory);
            
            textCommandCard.addEventListener('click', () => {
                showToast('Text command feature activated!');
                statusText.textContent = 'Type your command in the chat below.';
                showChat();
            });
            
            voiceCommandCard.addEventListener('click', () => {
                showToast('Voice command feature activated!');
                toggleSpeechRecognition();
            });
            
            aiChatCard.addEventListener('click', () => {
                showToast('AI Chat opened!');
                statusText.textContent = 'Chat with your AI assistant.';
                showChat();
            });
            
            settingsCard.addEventListener('click', () => {
                showToast('Settings panel coming soon!');
            });
            
            sendMessage.addEventListener('click', sendChatMessage);
            chatInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') sendChatMessage();
            });
            
            closeChat.addEventListener('click', hideChat);
            closeHistory.addEventListener('click', hideCommandHistory);
        }

        // Initialize speech recognition
        function initSpeechRecognition() {
            if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
                const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
                recognition = new SpeechRecognition();
                recognition.continuous = false;
                recognition.interimResults = false;
                recognition.lang = 'en-US';
                
                recognition.onstart = () => {
                    isListening = true;
                    speakBtn.classList.add('pulse');
                    statusText.innerHTML = '<span class="loading"></span> Listening... Speak now!';
                    showToast('Listening... Speak your command');
                };
                
                recognition.onresult = (event) => {
                    const transcript = event.results[0][0].transcript;
                    processVoiceCommand(transcript);
                };
                
                recognition.onerror = (event) => {
                    console.error('Speech recognition error', event.error);
                    statusText.textContent = 'Error: ' + event.error;
                    showToast('Error with speech recognition');
                    resetListeningState();
                };
                
                recognition.onend = () => {
                    resetListeningState();
                };
            } else {
                speakBtn.disabled = true;
                voiceBtn.disabled = true;
                statusText.textContent = 'Speech recognition not supported in your browser';
                showToast('Speech recognition not supported');
            }
        }

        // Toggle speech recognition
        function toggleSpeechRecognition() {
            if (!recognition) {
                showToast('Speech recognition not available');
                return;
            }
            
            if (isListening) {
                recognition.stop();
            } else {
                recognition.start();
            }
        }

        // Reset listening state
        function resetListeningState() {
            isListening = false;
            speakBtn.classList.remove('pulse');
        }

        // Process voice command
        function processVoiceCommand(command) {
            statusText.textContent = `You said: "${command}"`;
            showToast(`Processing: "${command}"`);
            
            // Simulate AI processing
            setTimeout(() => {
                const response = generateAIResponse(command);
                statusText.textContent = response;
                showToast('Command processed successfully');
                
                // Add to history
                addToHistory(command, response);
                
                // Speak the response if possible
                speakResponse(response);
            }, 1500);
        }

        // Generate AI response
        function generateAIResponse(command) {
            const lowerCommand = command.toLowerCase();
            
            if (lowerCommand.includes('weather')) {
                return "I can check the weather. Please enable location services for accurate results.";
            } else if (lowerCommand.includes('time')) {
                return `The current time is ${new Date().toLocaleTimeString()}.`;
            } else if (lowerCommand.includes('remind') || lowerCommand.includes('remember')) {
                return "I'll help you set a reminder. What time should I remind you?";
            } else if (lowerCommand.includes('joke') || lowerCommand.includes('funny')) {
                const jokes = [
                    "Why don't scientists trust atoms? Because they make up everything!",
                    "Why did the scarecrow win an award? He was outstanding in his field!",
                    "Why don't skeletons fight each other? They don't have the guts!"
                ];
                return jokes[Math.floor(Math.random() * jokes.length)];
            } else if (lowerCommand.includes('light') || lowerCommand.includes('lamp')) {
                if (lowerCommand.includes('on')) {
                    return "Turning on the lights for you.";
                } else if (lowerCommand.includes('off')) {
                    return "Turning off the lights for you.";
                }
            } else if (lowerCommand.includes('music') || lowerCommand.includes('song')) {
                if (lowerCommand.includes('play')) {
                    return "Playing your favorite music now.";
                } else if (lowerCommand.includes('stop')) {
                    return "Stopping the music.";
                }
            }
            
            return `I understand you want: "${command}". I can help with that!`;
        }

        // Speak response using speech synthesis
        function speakResponse(text) {
            if ('speechSynthesis' in window) {
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.rate = 0.9;
                utterance.pitch = 1;
                speechSynthesis.speak(utterance);
            }
        }

        // Show chat interface
        function showChat() {
            chatContainer.style.display = 'block';
            commandHistory.style.display = 'none';
        }

        // Hide chat interface
        function hideChat() {
            chatContainer.style.display = 'none';
        }

        // Send chat message
        function sendChatMessage() {
            const message = chatInput.value.trim();
            if (!message) return;
            
            // Add user message
            addChatMessage(message, 'user');
            chatInput.value = '';
            
            // Simulate AI response
            setTimeout(() => {
                const response = generateAIResponse(message);
                addChatMessage(response, 'ai');
                
                // Add to history if it's a command
                if (message.length < 100) { // Simple heuristic to identify commands
                    addToHistory(message, response);
                }
                
                // Scroll to bottom
                chatMessages.scrollTop = chatMessages.scrollHeight;
            }, 1000);
        }

        // Add message to chat
        function addChatMessage(text, sender) {
            const messageEl = document.createElement('div');
            messageEl.classList.add('message');
            messageEl.classList.add(sender === 'user' ? 'user-message' : 'ai-message');
            messageEl.textContent = text;
            chatMessages.appendChild(messageEl);
            
            // Scroll to bottom
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        // Show command history
        function showCommandHistory() {
            commandHistory.style.display = 'block';
            chatContainer.style.display = 'none';
        }

        // Hide command history
        function hideCommandHistory() {
            commandHistory.style.display = 'none';
        }

        // Add command to history
        function addToHistory(command, response) {
            const historyItem = {
                command,
                response,
                timestamp: new Date().toLocaleString()
            };
            
            commandHistoryData.unshift(historyItem);
            if (commandHistoryData.length > 20) {
                commandHistoryData = commandHistoryData.slice(0, 20);
            }
            
            localStorage.setItem('commandHistory', JSON.stringify(commandHistoryData));
            renderCommandHistory();
        }

        // Render command history
        function renderCommandHistory() {
            historyList.innerHTML = '';
            
            if (commandHistoryData.length === 0) {
                historyList.innerHTML = '<p style="text-align: center; padding: 20px; color: var(--gray);">No command history yet</p>';
                return;
            }
            
            commandHistoryData.forEach(item => {
                const historyItem = document.createElement('div');
                historyItem.classList.add('history-item');
                
                historyItem.innerHTML = `
                    <div>
                        <div class="history-command">${item.command}</div>
                        <div class="history-response">${item.response}</div>
                    </div>
                    <div style="color: var(--gray); font-size: 12px;">${item.timestamp}</div>
                `;
                
                historyList.appendChild(historyItem);
            });
        }

        // Toggle theme
        function toggleTheme() {
            isDarkMode = !isDarkMode;
            document.body.classList.toggle('dark-mode', isDarkMode);
            
            if (isDarkMode) {
                themeToggle.innerHTML = '<i class="fas fa-sun"></i>';
            } else {
                themeToggle.innerHTML = '<i class="fas fa-moon"></i>';
            }
            
            localStorage.setItem('darkMode', isDarkMode);
        }

        // Show toast message
        function showToast(message) {
            toast.textContent = message;
            toast.classList.add('show');
            
            setTimeout(() => {
                toast.classList.remove('show');
            }, 3000);
        }

        // Initialize the app when DOM is loaded
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
