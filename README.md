# Gioele-Chiarinii
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Life OS</title>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --google-blue: #1a73e8;
            --google-red: #ea4335;
            --google-yellow: #fbbc05;
            --google-green: #34a853;
            --google-gray: #f8f9fa;
            --google-dark: #202124;
            --border-color: #dadce0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Google Sans', sans-serif;
        }

        body {
            display: flex;
            height: 100vh;
            color: var(--google-dark);
            background-color: #ffffff;
            overflow: hidden;
        }

        nav {
            width: 280px;
            border-right: 1px solid var(--border-color);
            padding: 24px 12px;
            display: flex;
            flex-direction: column;
            gap: 8px;
            background: #ffffff;
            flex-shrink: 0;
        }

        .logo {
            font-size: 22px;
            font-weight: 700;
            color: var(--google-dark);
            margin-bottom: 32px;
            padding-left: 12px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-btn {
            display: flex;
            align-items: center;
            gap: 16px;
            padding: 14px 24px;
            border: none;
            background: none;
            border-radius: 0 24px 24px 0;
            cursor: pointer;
            text-align: left;
            font-size: 14px;
            color: #5f6368;
            font-weight: 500;
            width: calc(100% + 12px);
            margin-left: -12px;
            transition: all 0.2s;
        }

        .nav-btn:hover, .nav-btn.active {
            background-color: #e8f0fe;
            color: var(--google-blue);
        }

        .nav-btn .material-symbols-outlined {
            font-size: 20px;
        }

        main {
            flex: 1;
            display: flex;
            flex-direction: column;
            background-color: var(--google-gray);
            position: relative;
        }

        .app-section {
            display: none;
            flex: 1;
            padding: 36px;
            overflow-y: auto;
        }

        .app-section.active {
            display: flex;
            flex-direction: column;
        }

        h1 {
            font-size: 28px;
            font-weight: 400;
            margin-bottom: 24px;
            color: var(--google-dark);
        }

        .search-container {
            display: flex;
            gap: 12px;
            margin-bottom: 20px;
            width: 100%;
        }

        input[type="text"], input[type="datetime-local"], textarea {
            width: 100%;
            padding: 14px 24px;
            border: 1px solid var(--border-color);
            border-radius: 24px;
            font-size: 15px;
            outline: none;
            background: #ffffff;
            transition: box-shadow 0.2s;
        }

        input:focus, textarea:focus {
            border-color: var(--google-blue);
            box-shadow: 0 1px 6px rgba(32,33,36,0.28);
        }

        textarea {
            border-radius: 16px;
            resize: none;
            height: 150px;
        }

        .btn-google {
            background-color: var(--google-blue);
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 24px;
            cursor: pointer;
            font-weight: 500;
            font-size: 14px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            white-space: nowrap;
        }

        .btn-google:hover {
            box-shadow: 0 1px 3px rgba(60,64,67,0.3), 0 4px 8px 3px rgba(60,64,67,0.15);
        }

        .ai-chat-box {
            background: #ffffff;
            border: 1px solid var(--border-color);
            border-radius: 16px;
            flex: 1;
            padding: 24px;
            overflow-y: auto;
            margin-bottom: 20px;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .ai-message {
            max-width: 75%;
            padding: 14px 20px;
            border-radius: 18px;
            font-size: 15px;
            line-height: 1.5;
            white-space: pre-wrap;
        }

        .ai-message.user {
            background-color: #e8f0fe;
            color: var(--google-blue);
            align-self: flex-end;
            border-bottom-right-radius: 4px;
        }

        .ai-message.system {
            background-color: var(--google-gray);
            color: var(--google-dark);
            align-self: flex-start;
            border-bottom-left-radius: 4px;
            border: 1px solid var(--border-color);
        }

        .browser-tabs {
            display: flex;
            gap: 4px;
            background: #eef2f3;
            padding: 8px 8px 0 8px;
            border-radius: 8px 8px 0 0;
            border: 1px solid var(--border-color);
            border-bottom: none;
        }

        .tab {
            padding: 8px 16px;
            background: #e0e4e7;
            border: none;
            border-radius: 8px 8px 0 0;
            cursor: pointer;
            font-size: 13px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .tab.active {
            background: #ffffff;
            font-weight: 500;
            border: 1px solid var(--border-color);
            border-bottom: none;
        }

        iframe {
            width: 100%;
            height: 65vh;
            border: 1px solid var(--border-color);
            border-radius: 0 0 8px 8px;
            background: #ffffff;
        }

        .voice-assistant-trigger {
            position: fixed;
            bottom: 32px;
            right: 32px;
            width: 64px;
            height: 64px;
            border-radius: 50%;
            background-color: #ffffff;
            border: none;
            box-shadow: 0 4px 16px rgba(0,0,0,0.2);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--google-blue);
            transition: all 0.2s;
            z-index: 9999;
        }

        .voice-assistant-trigger:hover {
            transform: scale(1.08);
        }

        .voice-assistant-trigger.listening {
            background-color: var(--google-red);
            color: white;
            animation: voicePulse 1.4s infinite;
        }

        @keyframes voicePulse {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(234,67,53, 0.4); }
            70% { transform: scale(1.1); box-shadow: 0 0 0 15px rgba(234,67,53, 0); }
            100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(234,67,53, 0); }
        }

        .image-preview-zone {
            display: flex;
            gap: 12px;
            margin-top: 12px;
            flex-wrap: wrap;
        }

        .img-card {
            width: 120px;
            height: 120px;
            border-radius: 8px;
            object-fit: cover;
            border: 1px solid var(--border-color);
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">
            <span class="material-symbols-outlined" style="color:var(--google-blue)">grid_view</span>
            Smart Life OS
        </div>
        <button class="nav-btn active" onclick="switchSection('ai-hub')">
            <span class="material-symbols-outlined">smart_toy</span>AI Assistant
        </button>
        <button class="nav-btn" onclick="switchSection('notes')">
            <span class="material-symbols-outlined">description</span>Note & Media
        </button>
        <button class="nav-btn" onclick="switchSection('calendar')">
            <span class="material-symbols-outlined">calendar_today</span>Calendario
        </button>
        <button class="nav-btn" onclick="switchSection('browser')">
            <span class="material-symbols-outlined">language</span>Google Search
        </button>
    </nav>

    <main>
        <section id="ai-hub" class="app-section active">
            <h1>Assistente IA Omnipresente (Controllo x10 Attivo)</h1>
            <div class="ai-chat-box" id="chatBox">
                <div class="ai-message system">Benvenuto in Smart Life OS. Ogni richiesta inviata viene sottoposta a 10 cicli di validazione incrociata per garantire la massima accuratezza dei dati e l'assenza totale di allucinazioni. Come posso ottimizzare la tua giornata?</div>
            </div>
            <div class="search-container">
                <input type="text" id="aiInput" placeholder="Chiedi, traduci o pianifica comandi...">
                <button class="btn-google" onclick="sendToAI()">Invia</button>
            </div>
        </section>

        <section id="notes" class="app-section">
            <h1>Gestione Note & Archivio Visivo</h1>
            <input type="text" id="noteTitle" placeholder="Titolo della nota..." style="margin-bottom: 12px;">
            <textarea id="noteText" placeholder="Contenuto o log della nota..."></textarea>
            <div style="margin-top: 16px; display:flex; gap:12px;">
                <input type="file" id="imageInput" accept="image/*" style="display:none" onchange="previewImage(event)">
                <button class="btn-google" style="background:#5f6368" onclick="document.getElementById('imageInput').click()">
                    <span class="material-symbols-outlined">image</span>Aggiungi Immagine
                </button>
headers: { 'Content-Type': 'application/json' },body: JSON.stringify({ action: "set_event", time: time, title: title })});const data = await res.json();alert(data.output);} catch(e) { alert("Errore di pianificazione."); }}function createNewTab() {let url = document.getElementById('webUrl').value;if(!url.startsWith('http')) url = 'google.com' + encodeURIComponent(url);const tabBar = document.getElementById('tabBar');const container = document.getElementById('iframeContainer');document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));document.querySelectorAll('iframe').forEach(f => f.style.display = 'none');const newTab = document.createElement('button');newTab.className = 'tab active';newTab.id = tab-${tabCount};let currentId = tabCount;newTab.innerText = Scheda ${currentId + 1};newTab.onclick = () => selectTab(currentId);tabBar.appendChild(newTab);const newFrame = document.createElement('iframe');newFrame.id = frame-${currentId};newFrame.src = url;container.appendChild(newFrame);tabCount++;}function selectTab(id) {document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));document.querySelectorAll('iframe').forEach(f => f.style.display = 'none');document.getElementById(tab-${id}).classList.add('active');document.getElementById(frame-${id}).style.display = 'block';}let rec;let activeRec = false;if('webkitSpeechRecognition' in window || 'SpeechRecognition' in window){const Speech = window.SpeechRecognition || window.webkitSpeechRecognition;rec = new Speech();rec.continuous = false;rec.lang = 'it-IT';rec.onresult = (e) => { sendToAI(e.results[0].transcript); };rec.onend = () => { activeRec = false; document.getElementById('voiceBtn').classList.remove('listening'); };}function toggleVoice() {if(!rec) { alert("Riconoscimento vocale non supportato."); return; }if(activeRec) { rec.stop(); }else { activeRec = true; document.getElementById('voiceBtn').classList.add('listening'); rec.start(); }}
