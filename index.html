<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Web Provider Tycoon</title>
    <style>
        :root {
            --bg-blue: #003366;
            --glass: rgba(255, 255, 255, 0.1);
            --accent: #00d4ff;
        }

        body, html {
            margin: 0; padding: 0; width: 100%; height: 100%;
            overflow: hidden; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(180deg, #001f3f 0%, #003366 100%);
            color: white;
        }

        /* Animação das Bolhas */
        .bubble {
            position: absolute; bottom: -100px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            animation: rise 10s infinite ease-in;
            pointer-events: none;
        }

        @keyframes rise {
            0% { transform: translateY(0) scale(1); opacity: 0; }
            50% { opacity: 0.5; }
            100% { transform: translateY(-120vh) scale(1.5); opacity: 0; }
        }

        /* Container Principal (Deitado) */
        #setup-screen {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            height: 100vh; z-index: 10; position: relative;
        }

        .glass-panel {
            background: var(--glass); backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.2);
            padding: 20px; border-radius: 15px; width: 80%; max-width: 600px;
            text-align: center; box-shadow: 0 8px 32px 0 rgba(0,0,0,0.37);
        }

        input {
            width: 80%; padding: 12px; margin: 15px 0;
            background: rgba(0,0,0,0.3); border: 1px solid var(--accent);
            color: white; border-radius: 8px; text-align: center; font-size: 1.1em;
        }

        .cloud-grid {
            display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 15px;
        }

        .cloud-btn {
            background: rgba(255,255,255,0.05); border: 1px solid white;
            color: white; padding: 10px; border-radius: 8px; cursor: pointer;
            transition: all 0.3s; font-size: 0.8em;
        }

        .cloud-btn:hover { background: var(--accent); color: #001f3f; transform: translateY(-3px); }

        /* Barra de Carregamento */
        #loading-screen {
            display: none; flex-direction: column; align-items: center; justify-content: center;
            height: 100vh; width: 100%; position: absolute; top: 0; left: 0; background: #001f3f; z-index: 20;
        }

        .progress-container {
            width: 60%; height: 10px; background: rgba(255,255,255,0.1);
            border-radius: 5px; overflow: hidden; margin-top: 20px;
        }

        .progress-bar {
            width: 0%; height: 100%; background: var(--accent);
            box-shadow: 0 0 15px var(--accent); transition: width 0.1s;
        }

        .loading-text { font-family: monospace; letter-spacing: 3px; font-size: 1.2em; }
    </style>
</head>
<body>

    <div id="bubbles-container"></div>

    <div id="setup-screen">
        <div class="glass-panel">
            <h2 style="margin-top:0; color: var(--accent);">NOME DA HOLDING</h2>
            <input type="text" id="companyName" placeholder="Ex: NDJ Global" maxlength="15">
            
            <p>Selecione seu Cluster Inicial:</p>
            <div class="cloud-grid">
                <button class="cloud-btn" onclick="iniciarJogo('FireCloud')">🔥 FIRECLOUD<br><small>Velocidade++</small></button>
                <button class="cloud-btn" onclick="iniciarJogo('GolCloud')">💰 GOLCLOUD<br><small>Lucro++</small></button>
                <button class="cloud-btn" onclick="iniciarJogo('RedeCloud')">🌐 REDECLOUD<br><small>Usuários++</small></button>
            </div>
        </div>
    </div>

    <div id="loading-screen">
        <div class="loading-text">ALOCANDO RECURSOS...</div>
        <div class="progress-container">
            <div class="progress-bar" id="bar"></div>
        </div>
        <div id="percent" style="margin-top: 10px;">0%</div>
    </div>

    <script>
        // Criar bolhas dinamicamente
        const container = document.getElementById('bubbles-container');
        for(let i=0; i<20; i++) {
            let b = document.createElement('div');
            b.className = 'bubble';
            let size = Math.random() * 60 + 20 + 'px';
            b.style.width = size; b.style.height = size;
            b.style.left = Math.random() * 100 + 'vw';
            b.style.animationDuration = Math.random() * 5 + 5 + 's';
            b.style.animationDelay = Math.random() * 5 + 's';
            container.appendChild(b);
        }

        function iniciarJogo(provedor) {
            const nome = document.getElementById('companyName').value || "Nova Empresa";
            
            // Troca de tela
            document.getElementById('setup-screen').style.display = 'none';
            document.getElementById('loading-screen').style.display = 'flex';

            let width = 0;
            const bar = document.getElementById('bar');
            const perc = document.getElementById('percent');

            // Barra de carregamento "foda"
            const interval = setInterval(() => {
                if (width >= 100) {
                    clearInterval(interval);
                    localStorage.setItem('tycoon_nome', nome);
                    localStorage.setItem('tycoon_provedor', provedor);
                    // Aqui você redireciona:
                    // window.location.href = 'jogo.html'; 
                    alert('Setup Concluído! Redirecionando para o jogo principal...');
                } else {
                    // Simula um carregamento irregular (mais realista)
                    width += Math.random() * 3;
                    if(width > 100) width = 100;
                    bar.style.width = width + '%';
                    perc.innerText = Math.floor(width) + '%';
                }
            }, 50);
        }
    </script>
</body>
</html>
