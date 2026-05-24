<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>圈內人：可視聲響 - 聲紋採集端</title>
    <!-- 引入 p5.js 核心庫與音訊庫 -->
    <script src="https://cloudflare.com"></script>
    <script src="https://cloudflare.com"></script>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #0A0B0D; /* 視覺規範：絕對數據黑 */
            overflow: hidden;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
        }
        #canvas-container {
            width: 100vw;
            height: 65vh;
            position: relative;
        }
        /* 關鍵：讓生成的圖片100%覆蓋在畫布上，方便觀眾長按儲存 */
        #save-image {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: contain;
            display: none; /* 初始隱藏，生成後顯示 */
            z-index: 10;
        }
        .ui-container {
            height: 35vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #FFFFFF;
            text-align: center;
            padding: 0 20px;
            box-sizing: border-box;
        }
        h1 {
            font-size: 18px;
            letter-spacing: 4px;
            color: #00FFF0; /* 視覺規範：訊號螢光青 */
            margin: 0 0 8px 0;
        }
        p {
            font-size: 11px;
            color: #888888;
            margin: 0 0 24px 0;
            letter-spacing: 1px;
            line-height: 1.6;
        }
        .btn {
            background-color: transparent;
            border: 2px solid #00FFF0;
            color: #00FFF0;
            padding: 12px 35px;
            font-size: 13px;
            border-radius: 25px;
            cursor: pointer;
            letter-spacing: 2px;
            transition: all 0.3s ease;
            box-shadow: 0 0 10px rgba(0, 255, 240, 0.2);
            font-weight: bold;
        }
        .btn.recording {
            border-color: #FF0055;
            color: #FF0055;
            box-shadow: 0 0 15px rgba(255, 0, 85, 0.4);
        }
        .btn.done {
            border-color: #00FF66;
            color: #00FF66;
            box-shadow: 0 0 15px rgba(0, 255, 102, 0.4);
        }
    </style>
</head>
<body>

    <div id="canvas-container">
        <!-- 這裡會由 p5.js 自動插入畫布 -->
        <!-- 下方 img 用於接收截圖，供觀眾長按相簿儲存 -->
        <img id="save-image" alt="專屬聲紋圖章">
    </div>

    <div class="ui-container">
        <h1>THE INSIDERS : VISIBLE SOUND</h1>
        <p id="status-text">點擊下方按鈕並開始說話<br>即可採集您與集體的專屬水波紋圖章</p>
        <button class="btn" id="action-btn" onclick="handleInteraction()">開啟麥克風</button>
    </div>

    <script>
        let mic, fft;
        let currentState = "INIT"; // 狀態機：INIT (初始), RECORDING (錄音中), DONE (完成)
        let waveRadius = 90; 

        function setup() {
            let canvas = createCanvas(windowWidth, windowHeight * 0.65);
            canvas.parent('canvas-container');
            noFill();
            strokeWeight(2); // 視覺規範：維持精緻線條
            
            mic = new p5.AudioIn();
            fft = new p5.FFT(0.8, 128); 
            fft.setInput(mic);
        }

        function draw() {
            background(10, 11, 13); // 視覺規範：絕對數據黑 (#0A0B0D)

            if (currentState === "INIT") {
                stroke(0, 255, 240, 100); 
                drawBaseCircles(); // 靜態呼吸微動
            } 
            else if (currentState === "RECORDING") {
                let spectrum = fft.analyze();
                let volume = mic.getLevel();

                // 渲染四層動態水波紋
                for (let i = 0; i < 4; i++) {
                    let currentRadius = waveRadius * (i + 1) * 0.7 + (volume * 180);
                    stroke(0, 255, 240, 255 - (i * 50)); 
                    
                    beginShape();
                    for (let a = 0; a < TWO_PI; a += 0.05) {
                        let index = Math.floor(map(a, 0, TWO_PI, 0, spectrum.length / 2));
                        let amp = spectrum[index];
                        
                        // 規範限制：形變不超過半徑的 35%
                        let offset = map(amp, 0, 255, 0, currentRadius * 0.35);
                        let n = noise(cos(a) + 1, sin(a) + 1, frameCount * 0.03) * (volume * 60);
                        
                        let r = currentRadius + offset + n;
                        let x = width / 2 + r * cos(a);
                        let y = height / 2 + r * sin(a);
                        vertex(x, y);
                    }
                    endShape(CLOSE);
                }
            }
            // DONE 狀態下停止 draw() 運算，保留最後一幀畫面
        }

        // 靜態基礎同心圓美學
        function drawBaseCircles() {
            for (let i = 0; i < 4; i++) {
                let r = waveRadius * (i + 1) * 0.7;
                beginShape();
                for(let a = 0; a < TWO_PI; a += 0.1){
                    let n = noise(cos(a) + i, sin(a) + i, frameCount * 0.01) * 3;
                    let x = width / 2 + (r + n) * cos(a);
                    let y = height / 2 + (r + n) * sin(a);
                    vertex(x, y);
                }
                endShape(CLOSE);
            }
        }

        // 核心三階段狀態機控制
        function handleInteraction() {
            let btn = document.getElementById('action-btn');
            let txt = document.getElementById('status-text');
            let img = document.getElementById('save-image');

            if (currentState === "INIT") {
                // 1. 進入錄音狀態
                userStartAudio().then(() => {
                    mic.start();
                    currentState = "RECORDING";
                    btn.innerText = "停止並生成圖章";
                    btn.classList.add("recording");
                    txt.innerHTML = "正在即時轉譯您的聲聲波動...<br>請持續對著手機說話。";
                });
            } 
            else if (currentState === "RECORDING") {
                // 2. 停止錄音，凍結最後一幀，並將畫布轉為圖片
                mic.stop();
                currentState = "DONE";
                noLoop(); // 停止 p5.js 的 draw 循環

                // 將 p5 的 HTML5 Canvas 內容轉為 Base64 圖片網址
                let canvasEl = document.getElementById('defaultCanvas0');
                let dataURL = canvasEl.toDataURL('image/png');
                
                // 顯示 img 標籤並把圖片塞進去
                img.src = dataURL;
                img.style.display = "block"; 

                btn.innerText = "重新採集";
                btn.classList.remove("recording");
                btn.classList.add("done");
                txt.innerHTML = "<strong style='color:#00FF66;'>圖章生成成功！</strong><br>上方圖卡已轉為實體圖片，請【長按畫面】儲存至相簿。";
            } 
            else if (currentState === "DONE") {
                // 3. 重設回初始狀態
                img.style.display = "none";
                img.src = "";
                btn.innerText = "開啟麥克風";
                btn.classList.remove("done");
                txt.innerHTML = "點擊下方按鈕並開始說話<br>即可採集您與集體的專屬水波紋圖章";
                currentState = "INIT";
                loop(); // 重新啟動 p5.js 的 draw 循環
            }
        }

        function windowResized() {
            if (currentState !== "DONE") {
                resizeCanvas(windowWidth, windowHeight * 0.65);
            }
        }
    </script>
</body>
</html>
