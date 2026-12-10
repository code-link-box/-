<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CRITICAL SYSTEM FAILURE</title>
    <style>
        body {
            background-color: #030303;
            color: #ffffff;
            font-family: 'Courier New', Courier, monospace;
            overflow: hidden;
            margin: 0;
            height: 100vh;
        }

        /* --- 背景の後ろの正面でコード構築（白色で見やすい） --- */
        #hacker-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 70%;
            height: 100%;
            padding: 20px;
            box-sizing: border-box;
            font-size: 11px;
            color: #ffffff;
            z-index: 1;
            overflow: hidden;
            opacity: 0.8;
            pointer-events: none;
            line-height: 1.3;
        }

        /* --- 右上の通知 (Apple / Google 規制警告) --- */
        #top-right-notification {
            position: absolute;
            top: 15px;
            right: 15px;
            width: 320px;
            background: rgba(30, 0, 0, 0.9);
            border: 1px solid #ff0000;
            padding: 12px;
            z-index: 200;
            font-size: 11px;
            box-shadow: 0 0 15px rgba(255,0,0,0.5);
        }

        /* --- 右下の通知 (ウイルスバスター作動) --- */
        #bottom-right-notification {
            position: absolute;
            bottom: 15px;
            right: 15px;
            width: 320px;
            background: rgba(0, 0, 40, 0.9);
            border: 1px solid #0055ff;
            padding: 12px;
            z-index: 200;
            font-size: 11px;
            box-shadow: 0 0 15px rgba(0,85,255,0.5);
        }

        /* --- データセンター通信パネル --- */
        #data-transfer-panel {
            position: absolute;
            top: 150px;
            right: 15px;
            width: 320px;
            background: rgba(0, 20, 0, 0.8);
            border: 1px solid #ffffff;
            padding: 10px;
            z-index: 2;
            font-size: 10px;
            opacity: 0.7;
            pointer-events: none;
        }
        .transfer-row {
            display: flex;
            justify-content: space-between;
            margin: 5px 0;
        }
        .packet-bar {
            width: 100%;
            background: #222;
            height: 6px;
            margin-top: 3px;
            border: 1px solid #fff;
            position: relative;
            overflow: hidden;
        }
        .packet-progress {
            width: 0%;
            height: 100%;
            background: #fff;
            animation: upload-packet 2s infinite linear;
        }
        @keyframes upload-packet {
            0% { width: 0%; }
            100% { width: 100%; }
        }

        /* --- 通常の偽ウィンドウ --- */
        .fake-window {
            position: absolute;
            width: 280px;
            box-shadow: 5px 5px 20px rgba(0,0,0,0.8);
            z-index: 10;
            text-align: left;
            font-family: sans-serif;
            font-size: 11px;
        }
        .win-blue { background: #ece9d8; border: 2px solid #000080; }
        .win-blue .header { background: linear-gradient(to right, #000080, #1084d0); color: white; }
        
        .win-red { background: #ffe6e6; border: 2px solid #cc0000; }
        .win-red .header { background: #cc0000; color: white; }

        .win-dark { background: #111; border: 2px solid #ffffff; color: #ffffff; font-family: monospace; }
        .win-dark .header { background: #333; color: #ffffff; border-bottom: 1px solid #ffffff; }

        .header {
            padding: 3px 6px;
            font-weight: bold;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .close-btn {
            background: #c0c0c0;
            color: black;
            border: 1px solid #fff;
            padding: 0 4px;
            font-weight: bold;
            cursor: pointer;
        }
        .win-body {
            padding: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        /* --- 左下から出る特大のセキュリティ警告ウィンドウ（高さ4倍） --- */
        #giant-alert-window {
            position: absolute;
            bottom: 20px;
            left: 20px;
            width: 360px;
            height: 380px;
            background: #200000;
            border: 4px solid #ff0000;
            box-shadow: 0 0 40px rgba(255,0,0,0.8);
            z-index: 500;
            text-align: left;
            font-family: 'Courier New', Courier, monospace;
            color: #ffffff;
            display: flex;
            flex-direction: column;
        }
        .giant-header {
            background: #ff0000;
            color: white;
            padding: 8px 12px;
            font-weight: bold;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 14px;
        }
        .giant-body {
            padding: 20px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            font-size: 14px;
            line-height: 1.6;
        }

        /* --- 一番手前のメイン警告モーダル --- */
        #main-modal {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(20, 0, 0, 0.95);
            border: 4px solid #ff0000;
            width: 90%;
            max-width: 500px;
            padding: 20px;
            box-shadow: 0 0 50px rgba(255, 0, 0, 0.8);
            z-index: 1000;
            text-align: center;
            color: #fff;
        }
        #main-modal h1 {
            color: #ff0000;
            font-size: 1.8em;
            margin-top: 0;
            text-shadow: 0 0 10px #ff0000;
            animation: blink 0.5s infinite alternate;
        }
        .btn-group {
            margin-top: 20px;
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        .action-btn {
            padding: 10px 15px;
            font-weight: bold;
            cursor: pointer;
            border: none;
            font-family: 'Courier New', Courier, monospace;
        }
        .btn-danger { background: #ff0000; color: white; }
        .btn-danger:hover { background: #cc0000; }
        .btn-support { background: #0055ff; color: white; }
        .btn-support:hover { background: #0033cc; }

        @keyframes blink {
            from { opacity: 1; }
            to { opacity: 0.3; }
        }
    </style>
</head>
<body>

    <!-- 隠しコマンド判定（URLに #stop が含まれていればすべて無効化する） -->
    <script>
        if (window.location.hash === "#stop") {
            alert("[OK] Safe mode activated via #stop. Joke halted.");
            document.write("<h1 style='color:white;text-align:center;margin-top:20vh;'>[!] STOPPED BY USER COMMAND [#stop]</h1>");
            throw new Error("Stopped");
        }
    </script>

    <!-- 1. 背景のハッカーコンソール -->
    <div id="hacker-bg"></div>

    <!-- 右上の通知 -->
    <div id="top-right-notification">
        <b style="color: #ff5555;">[SYSTEM NOTICE]</b><br>
        Apple and Google Security Services have detected an unauthorized payload execution. Access is restricted.
    </div>

    <!-- 右下の通知 -->
    <div id="bottom-right-notification">
        <b style="color: #5555ff;">[ANTIVIRUS ENGINE]</b><br>
        Trend Micro / VirusBuster protection module activated. Kernel override in progress.
    </div>

    <!-- データセンター通信パネル -->
    <div id="data-transfer-panel">
        <div>[DATA EXFILTRATION TO SERVER]</div>
        <div class="transfer-row">
            <span>Node: 185.220.101.5</span>
            <span style="color:yellow;">ACTIVE</span>
        </div>
        <div>[Photos / Keychain -> Cloud]</div>
        <div class="packet-bar"><div class="packet-progress"></div></div>
        <div style="margin-top: 8px;">[Browser Cookies -> Remote DB]</div>
        <div class="packet-bar"><div class="packet-progress" style="animation-duration: 1.2s;"></div></div>
    </div>

    <!-- 左下の特大セキュリティ警告ウィンドウ -->
    <div id="giant-alert-window">
        <div class="giant-header">
            <span>[!] 総合セキュリティ警告 [!]</span>
            <span class="close-btn" onclick="this.closest('#giant-alert-window').remove();">[X]</span>
        </div>
        <div class="giant-body">
            <div id="giant-text">
                <b>[!] ウイルスを検出しました！</b><br><br>
                ウイルスの種類: トロイの木馬プログラム<br><br>
                ただいまプログラムを解除中です...
            </div>
            <div style="font-size: 11px; color: #ffaaaa; border-top: 1px solid #550000; padding-top: 10px;">
                STATUS: CRITICAL THREAT ACTIVE<br>DO NOT CLOSE THIS WINDOW
            </div>
        </div>
    </div>

    <!-- 2. 一番手前のメイン警告ダイアログ -->
    <div id="main-modal">
        <h1>[!] CRITICAL SECURITY ALERT [!]</h1>
        <p style="font-size: 1.1em; color: #ffcccc;">Your device has been infected with a <b>Trojan.Win32.Generic</b> virus!</p>
        <p style="font-size: 0.9em; color: #aaa;">All personal data, browser histories, and photos are currently being exfiltrated to a remote server.</p>
        <hr style="border-color: #550000;">
        <p>System Lockdown Countdown: <span id="timer" style="color: yellow; font-weight: bold; font-size: 1.2em;">00:30</span></p>
        
        <div class="btn-group">
            <button class="action-btn btn-danger" onclick="alert('Nice try! But this is just a harmless joke XD'); location.reload();">Quarantine Virus (FAKE)</button>
            <button class="action-btn btn-support" onclick="triggerSupportCall();">Contact Support</button>
        </div>
    </div>

    <script>
        // 問い合わせボタンの架空請求風アラート
        function triggerSupportCall() {
            let confirmCall = confirm("[!] WARNING: High call charges will apply. Do you wish to proceed with the premium support connection?");
            if (confirmCall) {
                alert("Connecting to scam support center... (Just kidding!)");
            }
        }

        // 左下の特大ウィンドウのテキストを5秒後に変更
        setTimeout(() => {
            const giantText = document.getElementById('giant-text');
            if (giantText) {
                giantText.innerHTML = "<b style='color: #ff5555;'>[X] プログラムの解除に失敗しました！</b><br><br>致命的なシステムエラーが発生しました。ファイルが暗号化されています。";
            }
        }, 5000);

        // 背景のハッカー風コンソール
        const bgConsole = document.getElementById('hacker-bg');
        const hackerTexts = [
            "void* payload_exec(void *arg) { asm volatile(\"mov $0x55, %rax\"); }",
            "EXC_BAD_ACCESS (SIGSEGV) at address 0x000000000000",
            "Injecting shellcode into dyld shared cache...",
            "Bypassing sandbox restrictions via CVE-2024-XXXX...",
            "Dumping Keychain items -> Base64 encoded payload...",
            "Connection established with 185.220.101.5:443 [ESTABLISHED]",
            "Cryptographic signature check bypassed successfully.",
            "Writing malicious block to /dev/disk0s1...",
            "WARNING: Kernel panic anticipated in 30 seconds..."
        ];

        setInterval(() => {
            const randomLine = hackerTexts[Math.floor(Math.random() * hackerTexts.length)];
            bgConsole.innerHTML += "[" + new Date().toLocaleTimeString() + "] " + randomLine + "<br>";
            bgConsole.scrollTop = bgConsole.scrollHeight;
            if(bgConsole.childElementCount > 60) {
                bgConsole.innerHTML = bgConsole.innerHTML.split('<br>').slice(-40).join('<br>');
            }
        }, 100);

        // 通常ウィンドウの自動増殖システム
        const windowStyles = ['win-blue', 'win-red', 'win-dark'];
        const windowMessages = [
            { title: "Security Warning", text: "Trojan detected in memory space!" },
            { title: "FATAL EXCEPTION", text: "Exception 0xC0000005 at 0x7FFE0000." },
            { title: "Firewall Breach", text: "Unauthorized remote access from IP: 45.33.22.11" },
            { title: "Memory Corruption", text: "Virtual memory exhausted by process." },
            { title: "Data Leak", text: "Private files are being uploaded to cloud!" }
        ];

        function spawnDiverseWindow(customX, customY) {
            const win = document.createElement('div');
            const styleClass = windowStyles[Math.floor(Math.random() * windowStyles.length)];
            win.className = `fake-window ${styleClass}`;

            const randomX = customX !== undefined ? customX + (Math.random() * 80 - 40) : Math.random() * (window.innerWidth - 320);
            const randomY = customY !== undefined ? customY + (Math.random() * 80 - 40) : Math.random() * (window.innerHeight - 180);
            
            win.style.left = Math.max(0, Math.min(window.innerWidth - 280, randomX)) + 'px';
            win.style.top = Math.max(0, Math.min(window.innerHeight - 120, randomY)) + 'px';

            const msg = windowMessages[Math.floor(Math.random() * windowMessages.length)];

            win.innerHTML = `
                <div class="header">
                    <span>[!] ${msg.title}</span>
                    <span class="close-btn" onclick="
                        const rect = this.closest('.fake-window').getBoundingClientRect();
                        this.closest('.fake-window').remove();
                        setTimeout(() => spawnDiverseWindow(rect.left, rect.top), 150);
                        setTimeout(() => spawnDiverseWindow(rect.left, rect.top), 300);
                    ">[X]</span>
                </div>
                <div class="win-body">
                    <div>[X]</div>
                    <div>${msg.text}</div>
                </div>
            `;

            document.body.appendChild(win);
        }

        setTimeout(() => spawnDiverseWindow(), 1000);
        setTimeout(() => spawnDiverseWindow(), 2000);

        setInterval(() => {
            spawnDiverseWindow();
        }, 1800);

        // 更新してもタイマーが減らないようにするギミック (localStorage使用)
        let timeLeft = localStorage.getItem('virus_timer');
        if (timeLeft === null) {
            timeLeft = 30;
        } else {
            timeLeft = parseInt(timeLeft, 10);
        }

        let timerElement = document.getElementById('timer');
        
        let countdown = setInterval(() => {
            timeLeft--;
            localStorage.setItem('virus_timer', timeLeft);
            
            let seconds = timeLeft < 10 ? "0" + timeLeft : timeLeft;
            timerElement.innerHTML = "00:" + seconds;
            
            if (timeLeft <= 0) {
                clearInterval(countdown);
                localStorage.removeItem('virus_timer');
                timerElement.innerHTML = "SYSTEM LOCKED";
                timerElement.style.color = "red";

                // 30秒経過したら無限アラートで画面操作を完全ブロック
                setTimeout(() => {
                    while(true) {
                        alert("[!] iPadはロックされました [!]\n\nAll system files are encrypted. Tap OK to continue.");
                    }
                }, 500);
            }
        }, 1000);
    </script>
</body>
</html>
