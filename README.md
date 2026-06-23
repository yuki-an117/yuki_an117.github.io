# yuki_an117.github.io
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>メスガキわからせバトルじゃんけん</title>
    <!-- Google Fonts: DotGothic16, M PLUS Rounded 1c -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=DotGothic16&family=M+PLUS+Rounded+1c:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        /* 全体スタイル定義 & 変数 */
:root {
    --bg-dark: #0a0813;
    --bg-panel: rgba(20, 16, 38, 0.85);
    --border-color: #2b254a;
    
    /* ネオンカラー */
    --neon-pink: #ff007f;
    --neon-pink-glow: rgba(255, 0, 127, 0.4);
    --neon-blue: #00f0ff;
    --neon-blue-glow: rgba(0, 240, 255, 0.4);
    --neon-yellow: #ffee00;
    --neon-yellow-glow: rgba(255, 238, 0, 0.4);
    --neon-green: #39ff14;
    --neon-green-glow: rgba(57, 255, 20, 0.4);
    
    /* フォント */
    --font-rounded: 'M PLUS Rounded 1c', sans-serif;
    --font-pixel: 'DotGothic16', sans-serif;
    
    --transition-speed: 0.25s;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    user-select: none;
    -webkit-user-select: none;
}

body {
    background-color: var(--bg-dark);
    color: #e2e8f0;
    font-family: var(--font-rounded);
    overflow: hidden;
    height: 100vh;
    width: 100vw;
    display: flex;
    justify-content: center;
    align-items: center;
    background-image: 
        radial-gradient(circle at 20% 30%, rgba(255, 0, 127, 0.08) 0%, transparent 40%),
        radial-gradient(circle at 80% 70%, rgba(0, 240, 255, 0.08) 0%, transparent 40%);
}

/* ゲームの親コンテナ (サイバー筐体風) */
.cyber-container {
    width: 100%;
    max-width: 500px; /* スマートフォンに最適な縦型レイアウト */
    height: 100vh;
    max-height: 850px;
    background-color: rgba(10, 8, 19, 0.95);
    border: 3px solid var(--neon-blue);
    border-radius: 20px;
    box-shadow: 
        0 0 20px var(--neon-blue-glow),
        inset 0 0 15px rgba(0, 240, 255, 0.1);
    position: relative;
    overflow: hidden;
}

@media (max-width: 520px) {
    .cyber-container {
        border-radius: 0;
        border: none;
        height: 100vh;
        max-height: 100vh;
    }
}

/* 画面揺れ用の中間ラッパー */
#game-viewport {
    width: 100%;
    height: 100%;
    position: relative;
}

/* スクリーン管理 */
.screen {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    opacity: 0;
    visibility: hidden;
    transition: opacity var(--transition-speed) ease, visibility var(--transition-speed) ease;
    display: flex;
    flex-direction: column;
    padding: 20px;
}

.screen.active {
    opacity: 1;
    visibility: visible;
}

/* ========================================================
   1. タイトル＆キャラクターセレクト画面
   ======================================================== */
#title-screen {
    justify-content: space-around;
    align-items: center;
    overflow-y: auto;
}

.logo-area {
    text-align: center;
    margin-top: 10px;
}

.game-title {
    font-family: var(--font-pixel);
    font-size: 2.2rem;
    font-weight: 900;
    line-height: 1.2;
    color: #fff;
    text-shadow: 
        0 0 5px #fff,
        0 0 10px var(--neon-blue),
        0 0 20px var(--neon-blue);
    animation: titlePulse 2s infinite alternate;
}

.neon-text-red {
    color: var(--neon-pink);
    text-shadow: 
        0 0 5px #fff,
        0 0 10px var(--neon-pink),
        0 0 20px var(--neon-pink);
}

.subtitle {
    font-size: 0.85rem;
    color: var(--neon-yellow);
    margin-top: 5px;
    letter-spacing: 2px;
    text-shadow: 0 0 5px var(--neon-yellow-glow);
}

.character-select-area {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.section-title {
    font-family: var(--font-pixel);
    font-size: 1.1rem;
    color: #fff;
    border-bottom: 2px dashed var(--border-color);
    padding-bottom: 5px;
    margin-bottom: 5px;
    text-align: center;
}

.character-cards {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.char-card {
    display: flex;
    align-items: center;
    background: var(--bg-panel);
    border: 2px solid var(--border-color);
    border-radius: 12px;
    padding: 10px 15px;
    cursor: pointer;
    transition: all var(--transition-speed) ease;
    gap: 15px;
}

.char-card:hover {
    border-color: var(--neon-pink);
    box-shadow: 0 0 10px var(--neon-pink-glow);
    transform: translateY(-2px);
}

.char-avatar {
    width: 70px;
    height: 70px;
    border-radius: 50%;
    background-size: cover;
    background-position: center;
    border: 2px solid var(--border-color);
    flex-shrink: 0;
    transition: border-color var(--transition-speed);
}

.char-card:hover .char-avatar {
    border-color: var(--neon-pink);
}

/* アバター画像 */
#avatar-ruri {
    background-image: url('assets/ruri_normal.png');
    background-position: top center;
}
#avatar-elena {
    background-image: url('assets/elena_normal.png');
    background-position: top center;
}
#avatar-akari {
    background-image: url('assets/akari_normal.png');
    background-position: top center;
}

.char-info {
    flex-grow: 1;
}

.char-name {
    font-size: 1.1rem;
    font-weight: 700;
    color: #fff;
    display: flex;
    align-items: baseline;
    gap: 5px;
}

.char-age {
    font-size: 0.75rem;
    color: #a0aec0;
}

.char-type {
    font-size: 0.75rem;
    color: var(--neon-blue);
    font-weight: bold;
    margin-bottom: 4px;
}

.char-desc {
    font-size: 0.75rem;
    color: #a0aec0;
    line-height: 1.3;
}

.start-instruction {
    font-size: 0.8rem;
    color: #718096;
    text-align: center;
    animation: blink 1.5s infinite;
}

/* ========================================================
   2. バトルメイン画面
   ======================================================== */
#battle-screen {
    justify-content: space-between;
}

.battle-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: rgba(15, 11, 30, 0.8);
    border: 1px solid var(--border-color);
    border-radius: 12px;
    padding: 8px 12px;
    margin-bottom: 10px;
}

.status-panel {
    display: flex;
    flex-direction: column;
    width: 42%;
}

.player-status {
    align-items: flex-start;
}

.enemy-status {
    align-items: flex-end;
}

.status-label {
    font-family: var(--font-pixel);
    font-size: 0.8rem;
    font-weight: bold;
    color: #a0aec0;
    margin-bottom: 3px;
}

.player-status .status-label {
    color: var(--neon-blue);
}

.enemy-status .status-label {
    color: var(--neon-pink);
    text-align: right;
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.heart-container {
    display: flex;
    gap: 4px;
}

.heart {
    font-size: 1.1rem;
    color: var(--neon-pink);
    text-shadow: 0 0 5px var(--neon-pink-glow);
    transition: transform 0.3s ease;
}

.heart.lost {
    color: #2d264f;
    text-shadow: none;
    transform: scale(0.8);
}

.vs-badge {
    font-family: var(--font-pixel);
    font-size: 1rem;
    font-weight: bold;
    color: var(--neon-yellow);
    text-shadow: 0 0 8px var(--neon-yellow-glow);
}

/* バトルメインエリア */
.battle-main-area {
    flex-grow: 1;
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    align-items: center;
    margin-bottom: 15px;
    border-radius: 12px;
    background: radial-gradient(circle, rgba(43, 37, 74, 0.3) 0%, rgba(10, 8, 19, 0) 70%);
}

/* 特殊状態バッジ */
.effect-badge {
    position: absolute;
    top: 10px;
    background: rgba(255, 0, 127, 0.2);
    border: 1px solid var(--neon-pink);
    border-radius: 20px;
    padding: 4px 12px;
    font-size: 0.75rem;
    color: #fff;
    display: flex;
    align-items: center;
    gap: 5px;
    box-shadow: 0 0 8px var(--neon-pink-glow);
    z-index: 10;
    animation: pulse 1s infinite alternate;
}

.effect-badge.hidden {
    display: none;
}

/* メスガキ画像コンテナ */
.enemy-visual-container {
    width: 100%;
    height: 300px;
    display: flex;
    justify-content: center;
    align-items: flex-end;
    position: relative;
    overflow: hidden;
}

.enemy-image-element {
    width: 260px;
    height: 100%;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: bottom center;
    transition: transform 0.2s ease, filter 0.2s ease;
    animation: float 4s ease-in-out infinite;
    /* デフォルトのフォールバック用グラデーション */
    border-radius: 10px 10px 0 0;
}

/* アクションカットイン用フラッシュ */
.action-flash {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    background: transparent;
    z-index: 5;
    transition: background-color 0.1s ease;
}

.action-flash.flash-white {
    background-color: rgba(255, 255, 255, 0.8);
}
.action-flash.flash-red {
    background-color: rgba(255, 0, 85, 0.6);
}

/* ダイアログボックス */
.dialogue-box {
    width: 100%;
    background: var(--bg-panel);
    border: 2px solid var(--border-color);
    border-radius: 12px;
    padding: 12px 15px;
    position: relative;
    min-height: 85px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
    z-index: 8;
}

.dialogue-speaker {
    position: absolute;
    top: -12px;
    left: 15px;
    background: var(--neon-pink);
    color: #fff;
    font-size: 0.75rem;
    font-weight: bold;
    padding: 2px 10px;
    border-radius: 4px;
    font-family: var(--font-pixel);
    box-shadow: 0 0 5px var(--neon-pink-glow);
}

.dialogue-text {
    font-size: 0.85rem;
    line-height: 1.4;
    color: #fff;
    word-break: break-all;
}

/* 操作パネル */
.battle-control-panel {
    background: var(--bg-panel);
    border: 2px solid var(--border-color);
    border-radius: 15px;
    padding: 12px;
    box-shadow: inset 0 0 10px rgba(0, 240, 255, 0.05);
}

.phase-title {
    font-family: var(--font-pixel);
    font-size: 0.8rem;
    color: var(--neon-blue);
    letter-spacing: 1px;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 5px;
    margin-bottom: 10px;
    text-transform: uppercase;
}

.control-sub-panel {
    display: none;
}

.control-sub-panel.active {
    display: block;
}

.phase-desc {
    font-size: 0.75rem;
    color: #a0aec0;
    margin-bottom: 10px;
    text-align: center;
}

/* 言葉責め選択肢 */
.choices-container {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.choice-btn {
    background: rgba(20, 16, 38, 0.7);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    padding: 10px 12px;
    color: #e2e8f0;
    font-family: var(--font-rounded);
    font-size: 0.8rem;
    text-align: left;
    cursor: pointer;
    transition: all 0.2s ease;
    width: 100%;
}

.choice-btn:hover {
    border-color: var(--neon-blue);
    background: rgba(0, 240, 255, 0.1);
    transform: translateX(3px);
}

.choice-btn:active {
    transform: scale(0.98);
}

/* おじさん構文用の絵文字フォントサイズ補正 */
.ojisan-choice {
    font-size: 0.78rem;
    line-height: 1.3;
}

/* じゃんけんボタン */
.janken-container {
    display: flex;
    justify-content: space-around;
    gap: 10px;
    padding: 5px 0;
}

.janken-btn {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(20, 16, 38, 0.9);
    border: 2px solid var(--border-color);
    border-radius: 12px;
    padding: 12px 5px;
    cursor: pointer;
    transition: all 0.2s ease;
}

.janken-btn:hover:not(:disabled) {
    border-color: var(--neon-blue);
    box-shadow: 0 0 10px var(--neon-blue-glow);
    transform: translateY(-3px);
}

.janken-btn:active:not(:disabled) {
    transform: translateY(1px);
}

.janken-btn:disabled {
    opacity: 0.2;
    cursor: not-allowed;
    border-color: #221d3a;
    filter: grayscale(1);
}

.janken-icon {
    font-size: 1.8rem;
    margin-bottom: 5px;
}

.janken-label {
    font-size: 0.75rem;
    font-weight: bold;
    color: #fff;
}

/* 次へ進むなどのアクションボタン */
.action-btn-primary {
    width: 100%;
    background: var(--neon-blue);
    border: none;
    border-radius: 10px;
    padding: 12px;
    color: #0a0813;
    font-family: var(--font-pixel);
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 0 10px var(--neon-blue-glow);
    transition: all 0.2s ease;
}

.action-btn-primary:hover {
    background: #5cf8ff;
    box-shadow: 0 0 15px var(--neon-blue);
    transform: translateY(-1px);
}

.action-btn-primary:active {
    transform: translateY(1px);
}

.action-btn-secondary {
    width: 100%;
    background: transparent;
    border: 1px solid var(--border-color);
    border-radius: 10px;
    padding: 12px;
    color: #a0aec0;
    font-family: var(--font-pixel);
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.2s ease;
    margin-top: 8px;
}

.action-btn-secondary:hover {
    border-color: #fff;
    color: #fff;
}

/* ========================================================
   3. リザルト画面
   ======================================================== */
#result-screen {
    justify-content: center;
    align-items: center;
    background: radial-gradient(circle, rgba(15, 11, 30, 0.95) 0%, rgba(5, 4, 10, 0.98) 100%);
}

.result-box {
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 15px;
    text-align: center;
}

.result-title {
    font-family: var(--font-pixel);
    font-size: 2.5rem;
    font-weight: 900;
    letter-spacing: 2px;
    animation: titlePulse 1.5s infinite alternate;
}

.win-title {
    color: var(--neon-green);
    text-shadow: 0 0 15px var(--neon-green-glow);
}

.lose-title {
    color: var(--neon-pink);
    text-shadow: 0 0 15px var(--neon-pink-glow);
}

.result-subtitle {
    font-size: 0.9rem;
    color: #cbd5e1;
}

.result-visual-container {
    width: 100%;
    height: 250px;
    display: flex;
    justify-content: center;
    align-items: flex-end;
    overflow: hidden;
    position: relative;
    border-radius: 10px;
    background: radial-gradient(circle, rgba(43, 37, 74, 0.2) 0%, rgba(10, 8, 19, 0) 80%);
}

.result-image-element {
    width: 220px;
    height: 100%;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: bottom center;
}

.result-commentary-box {
    width: 100%;
    background: rgba(20, 16, 38, 0.8);
    border: 1px solid var(--border-color);
    border-radius: 10px;
    padding: 10px 15px;
    min-height: 60px;
    display: flex;
    align-items: center;
    justify-content: center;
}

#result-commentary {
    font-size: 0.85rem;
    line-height: 1.4;
    color: #fff;
    font-style: italic;
}

.result-actions {
    width: 100%;
    margin-top: 10px;
}

/* ========================================================
   アニメーション & エフェクト定義
   ======================================================== */

/* タイトルの明滅 */
@keyframes titlePulse {
    0% { transform: scale(1); filter: brightness(1); }
    100% { transform: scale(1.02); filter: brightness(1.2); }
}

/* キャラクターの浮遊 */
@keyframes float {
    0% { transform: translateY(0); }
    50% { transform: translateY(-8px); }
    100% { transform: translateY(0); }
}

/* キャラクターの震え（動揺中） */
.shiver {
    animation: shiverAnim 0.15s infinite;
}

@keyframes shiverAnim {
    0% { transform: translate(1px, 1px) rotate(0deg); }
    10% { transform: translate(-1px, -1px) rotate(-1deg); }
    20% { transform: translate(-2px, 0px) rotate(1deg); }
    30% { transform: translate(1px, 2px) rotate(0deg); }
    40% { transform: translate(1px, -1px) rotate(1deg); }
    50% { transform: translate(-1px, 1px) rotate(-1deg); }
    60% { transform: translate(-2px, 1px) rotate(0deg); }
    70% { transform: translate(2px, 1px) rotate(-1deg); }
    80% { transform: translate(-1px, -1px) rotate(1deg); }
    90% { transform: translate(2px, 1px) rotate(0deg); }
    100% { transform: translate(1px, -2px) rotate(-1deg); }
}

/* 画面揺れ (被弾・攻撃) */
.shake-damage {
    animation: shakeDamageAnim 0.4s ease-out;
}

@keyframes shakeDamageAnim {
    0%, 100% { transform: translate3d(0, 0, 0); }
    10%, 90% { transform: translate3d(-6px, 0, 0); }
    20%, 80% { transform: translate3d(8px, 0, 0); }
    30%, 50%, 70% { transform: translate3d(-10px, 0, 0); }
    40%, 60% { transform: translate3d(10px, 0, 0); }
}

/* 点滅 */
@keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
}

@keyframes pulse {
    0% { transform: scale(1); box-shadow: 0 0 5px var(--neon-pink-glow); }
    100% { transform: scale(1.05); box-shadow: 0 0 12px var(--neon-pink); }
}

    </style>
</head>
<body>
    <div id="game-container" class="cyber-container">
        <!-- 画面揺れ用ラッパー -->
        <div id="game-viewport">
            
            <!-- 1. タイトル＆キャラクターセレクト画面 -->
            <section id="title-screen" class="screen active">
                <div class="logo-area">
                    <h1 class="game-title">メスガキわからせ<br><span class="neon-text-red">BATTLE</span>じゃんけん</h1>
                    <p class="subtitle">〜言葉で崩し、拳でわからせろ〜</p>
                </div>
                
                <div class="character-select-area">
                    <h2 class="section-title">ターゲットを選択せよ</h2>
                    <div class="character-cards">
                        <!-- ルリ -->
                        <div class="char-card" data-char="ruri">
                            <div class="char-avatar" id="avatar-ruri"></div>
                            <div class="char-info">
                                <h3 class="char-name">ルリ <span class="char-age"> (12)</span></h3>
                                <p class="char-type">王道ロリ煽り系</p>
                                <p class="char-desc">「ざぁこ♡ よわよわおじさん♡ じゃんけんのルール知ってるぅ？」</p>
                            </div>
                        </div>
                        <!-- エレナ -->
                        <div class="char-card" data-char="elena">
                            <div class="char-avatar" id="avatar-elena"></div>
                            <div class="char-info">
                                <h3 class="char-name">エレナ <span class="char-age"> (15)</span></h3>
                                <p class="char-type">お嬢様プライド系</p>
                                <p class="char-desc">「庶民の分際で私に勝とうなど、身の程をわきまえなさい！」</p>
                            </div>
                        </div>
                        <!-- アカリ -->
                        <div class="char-card" data-char="akari">
                            <div class="char-avatar" id="avatar-akari"></div>
                            <div class="char-info">
                                <h3 class="char-name">アカリ <span class="char-age"> (16)</span></h3>
                                <p class="char-type">ギャル煽り系</p>
                                <p class="char-desc">「ちょw おじさん弱すぎワロタw 画面見えてる？w」</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="start-instruction">
                    <p>※キャラクターをクリックしてバトル開始！</p>
                </div>
            </section>

            <!-- 2. バトルメイン画面 -->
            <section id="battle-screen" class="screen">
                <!-- ヘッダー（ライフ表示） -->
                <div class="battle-header">
                    <div class="status-panel player-status">
                        <div class="status-label">PLAYER</div>
                        <div class="heart-container" id="player-hearts">
                            <!-- JSでハートを生成 -->
                        </div>
                    </div>
                    
                    <div class="vs-badge">VS</div>
                    
                    <div class="status-panel enemy-status">
                        <div class="status-label" id="enemy-name-label">MESUGAKI</div>
                        <div class="heart-container" id="enemy-hearts">
                            <!-- JSでハートを生成 -->
                        </div>
                    </div>
                </div>

                <!-- メイン対峙エリア -->
                <div class="battle-main-area">
                    <!-- ヒントインジケーター（動揺状態などを表示） -->
                    <div id="status-effect-badge" class="effect-badge hidden">
                        <span class="badge-icon">🌀</span> <span id="status-effect-text">動揺中：相手はチョキを出せない！</span>
                    </div>

                    <!-- メスガキ立ち絵表示エリア -->
                    <div class="enemy-visual-container">
                        <div id="enemy-image" class="enemy-image-element"></div>
                        <!-- 特殊エフェクト用（光り、斬撃など） -->
                        <div id="action-flash" class="action-flash"></div>
                    </div>

                    <!-- セリフ吹き出し -->
                    <div class="dialogue-box">
                        <div class="dialogue-speaker" id="dialogue-speaker-name">ルリ</div>
                        <div class="dialogue-text" id="dialogue-content">
                            「いよいよ本気出しちゃうぞ〜？ 準備はいい？ ざーこ♡」
                        </div>
                    </div>
                </div>

                <!-- 操作パネル（言葉責め or じゃんけん） -->
                <div class="battle-control-panel">
                    <!-- フェーズインジケーター -->
                    <div class="phase-title" id="current-phase-title">PHASE: 言葉責め</div>

                    <!-- 言葉責めフェーズUI -->
                    <div id="words-phase-ui" class="control-sub-panel active">
                        <p class="phase-desc">相手のタイプに合わせた言葉を選び、動揺を誘え！</p>
                        <div class="choices-container" id="words-choices">
                            <!-- JSで選択肢を生成 -->
                            <button class="choice-btn">選択肢1</button>
                            <button class="choice-btn">選択肢2</button>
                            <button class="choice-btn">選択肢3</button>
                        </div>
                    </div>

                    <!-- じゃんけんフェーズUI -->
                    <div id="janken-phase-ui" class="control-sub-panel">
                        <p class="phase-desc">じゃんけんの手を選択しろ！</p>
                        <div class="janken-container">
                            <button class="janken-btn" id="btn-rock" data-hand="0">
                                <span class="janken-icon">✊</span><span class="janken-label">グー</span>
                            </button>
                            <button class="janken-btn" id="btn-scissors" data-hand="1">
                                <span class="janken-icon">✌️</span><span class="janken-label">チョキ</span>
                            </button>
                            <button class="janken-btn" id="btn-paper" data-hand="2">
                                <span class="janken-icon">🖐️</span><span class="janken-label">パー</span>
                            </button>
                        </div>
                    </div>

                    <!-- メッセージ送りUI (結果確認など) -->
                    <div id="next-phase-ui" class="control-sub-panel">
                        <button class="action-btn-primary" id="btn-next">次へ進む</button>
                    </div>
                </div>
            </section>

            <!-- 3. リザルト画面 -->
            <section id="result-screen" class="screen">
                <div class="result-box">
                    <h2 id="result-title" class="result-title">VICTORY</h2>
                    <p id="result-subtitle" class="result-subtitle">見事にメスガキをわからせた！</p>
                    
                    <div class="result-visual-container">
                        <div id="result-enemy-image" class="result-image-element"></div>
                    </div>

                    <div class="result-commentary-box">
                        <p id="result-commentary">「うぅ…ごめんなさい…おじさん強すぎだよぉ……」</p>
                    </div>

                    <div class="result-actions">
                        <button class="action-btn-primary" id="btn-retry">もう一度戦う</button>
                        <button class="action-btn-secondary" id="btn-back-to-select">キャラクター選択に戻る</button>
                    </div>
                </div>
            </section>

        </div>
    </div>

    <!-- 効果音再生のための要素 (Web Audio API を優先するがフォールバックも考慮) -->
    <div id="audio-pool"></div>

<script>
// ==========================================
// 1. サウンドエフェクトジェネレーター (Web Audio API)
// ==========================================
class SoundEffects {
    constructor() {
        this.ctx = null;
    }

    init() {
        if (!this.ctx) {
            this.ctx = new (window.AudioContext || window.webkitAudioContext)();
        }
    }

    play(type) {
        this.init();
        if (!this.ctx) return;
        
        // ブラウザの自動再生ブロック回避のため、オーディオコンテキストをアクティブにする
        if (this.ctx.state === 'suspended') {
            this.ctx.resume();
        }

        const now = this.ctx.currentTime;
        
        switch (type) {
            case 'select': // カーソル選択 (ピコッ)
                this.tone(600, 0.05, 'square');
                setTimeout(() => this.tone(800, 0.08, 'square'), 50);
                break;
            case 'great': // 言葉責め成功 (キラーン＋動揺)
                this.tone(523.25, 0.1, 'sine'); // C5
                setTimeout(() => this.tone(659.25, 0.1, 'sine'), 80); // E5
                setTimeout(() => this.tone(783.99, 0.1, 'sine'), 160); // G5
                setTimeout(() => this.tone(1046.5, 0.2, 'sine'), 240); // C6
                break;
            case 'bad': // 言葉責め失敗 (ドゥーン...)
                this.glide(300, 100, 0.4, 'sawtooth');
                break;
            case 'janken_win': // じゃんけん勝利 (バシィッ！攻撃音)
                this.noise(0.2, 800);
                this.tone(150, 0.15, 'triangle');
                break;
            case 'janken_lose': // じゃんけん敗北 (ズドォン！被ダメージ音)
                this.noise(0.3, 300);
                this.glide(200, 80, 0.25, 'sawtooth');
                break;
            case 'draw': // あいこ (カーン)
                this.tone(900, 0.15, 'triangle');
                break;
            case 'victory': // 完全勝利 (ピコピコファンファーレ)
                const notes = [523, 587, 659, 698, 783, 880, 987, 1046];
                notes.forEach((freq, idx) => {
                    setTimeout(() => {
                        this.tone(freq, 0.12, 'square');
                    }, idx * 100);
                });
                break;
            case 'defeat': // 完全敗北 (ゲームオーバー)
                const dNotes = [392, 349, 311, 261];
                dNotes.forEach((freq, idx) => {
                    setTimeout(() => {
                        this.glide(freq, freq - 30, 0.2, 'sawtooth');
                    }, idx * 180);
                });
                break;
        }
    }

    tone(freq, duration, type = 'sine') {
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.type = type;
        osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
        
        gain.gain.setValueAtTime(0.15, this.ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

        osc.start();
        osc.stop(this.ctx.currentTime + duration);
    }

    glide(startFreq, endFreq, duration, type = 'sine') {
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.type = type;
        osc.frequency.setValueAtTime(startFreq, this.ctx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(endFreq, this.ctx.currentTime + duration);

        gain.gain.setValueAtTime(0.2, this.ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

        osc.start();
        osc.stop(this.ctx.currentTime + duration);
    }

    noise(duration, lowpassFreq = 1000) {
        const bufferSize = this.ctx.sampleRate * duration;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
            data[i] = Math.random() * 2 - 1;
        }

        const noiseNode = this.ctx.createBufferSource();
        noiseNode.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(lowpassFreq, this.ctx.currentTime);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.2, this.ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

        noiseNode.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);

        noiseNode.start();
    }
}

const SFX = new SoundEffects();

// ==========================================
// 2. キャラクターおよびダイアログデータ
// ==========================================
const CHARACTER_DATA = {
    ruri: {
        id: 'ruri',
        name: 'ルリ',
        age: 12,
        type: '王道ロリ煽り系',
        baseColor: '#ff9dcc',
        phrases: {
            normal: [
                'ざぁこ♡ よわよわおじさん♡ じゃんけんのルール知ってるぅ？',
                'おじさん、また負けるの？ 弱すぎてお話にならないんだけどぉ〜？',
                'ほーら、次は何出すか教えてあげよっかぁ？ 嘘だけどぉ〜！'
            ],
            shiver: [
                'な、なによそれ…！褒めたって何も出ないんだからね！///',
                'あ、頭撫でるの禁止！子供扱いしないでよねっ！///',
                'う、うぅ…おじさん変なこと言わないでよぉ……///'
            ],
            win: [
                'はい私の勝ち〜！ざぁこ！よわよわ！一生勝てないねぇ〜♡',
                'あーあ、おじさんダサすぎ！じゃんけんの才能ゼロだねぇ！'
            ],
            lose: [
                'う、うわぁぁん！おじさんのくせに生意気だよぉぉ…！泣',
                'わ、わかりました！私がざこですぅ…許してくださいぃ……'
            ]
        },
        wordsChoices: [
            [
                { text: '「ルリちゃんは実はすごく頑張り屋さんでえらいね」', score: 'great', comment: '（ルリは予想外の褒め言葉に赤面し、動揺した！）' },
                { text: '「俺が勝ったら、言うこと何でも聞いてもらうからな」', score: 'good', comment: '「ふーん、勝てると思ってんだぁ？ ばーか！」' },
                { text: '「このガキ！生意気言ってるとお仕置きだぞ！」', score: 'bad', comment: '「あはは！怒ったぁ〜！おじさんの顔真っ赤〜！ダッサ！」' }
            ],
            [
                { text: '「そのツインテール、すごく似合ってて可愛いよ」', score: 'great', comment: '（ルリは髪をいじりながら照れ隠ししている！）' },
                { text: '「絶対にグーを出すからな。男の約束だ」', score: 'good', comment: '「そんな嘘に引っかかるわけないじゃん！」' },
                { text: '「お母さんに言いつけてやるからな！」', score: 'bad', comment: '「ママだってぇ！おじさんのくせにマザコンなの？キモぉ〜！」' }
            ],
            [
                { text: '「一生懸命じゃんけんしてくれて嬉しいな、ありがとう」', score: 'great', comment: '（ルリは純粋な感謝に言葉を失っている！）' },
                { text: '「じゃんけんポン！って言うタイミング合わせような」', score: 'good', comment: '「そんなことどうでもいいから早く出しなよ！」' },
                { text: '「ガキは早く家に帰って宿題でもしてろ！」', score: 'bad', comment: '「おじさんこそ早くハローワーク行きなよぉ〜？」' }
            ]
        ]
    },
    elena: {
        id: 'elena',
        name: 'エレナ',
        age: 15,
        type: 'お嬢様プライド系',
        baseColor: '#ffd875',
        phrases: {
            normal: [
                '庶民の分際で私に勝とうなど、身の程をわきまえなさい！',
                'これが格式高き我が家のじゃんけん戦術ですわ！',
                'ひれ伏しなさい！あなたの敗北は決定していますのよ！'
            ],
            shiver: [
                'な、なんですって！？ し、しまむら？ 私のドレスは特注品ですわよ！',
                'お、お嬢様なのにじゃんけん弱いだなんて、誰が言いましたの！？',
                'くっ…庶民のくせに、私にこんな口を利くなんて…！'
            ],
            win: [
                'オーホッホッホ！当然の結果ですわ！庶民はひれ伏していなさい！',
                '私の勝ちですわ！あなたには一生お似合いの泥水をすすらせてあげます！'
            ],
            lose: [
                'こ、この私が…庶民なんかに負けるだなんて…あり得ませんわ…！',
                'う、うぅ…おじ様、どうかお許しになって…私の負けですわ……'
            ]
        },
        wordsChoices: [
            [
                { text: '「そのドレス、もしかして『しまむら』のセール品？」', score: 'great', comment: '（エレナはお嬢様としてのプライドを傷つけられ、激怒し動揺した！）' },
                { text: '「お嬢様、私のような庶民と戦っていただき光栄です」', score: 'bad', comment: '「ふふん、その従順な態度は嫌いではありませんわ！」' },
                { text: '「お嬢様が負けたら、紅茶を一杯淹れてもらおうかな」', score: 'good', comment: '「いいでしょう、私が負けるはずありませんけれど！」' }
            ],
            [
                { text: '「お嬢様なのに、じゃんけんすら勝てないなんてダサいね」', score: 'great', comment: '（エレナはムキになって顔を真っ赤にしている！）' },
                { text: '「勝負は時の運、お嬢様でも容赦はしませんよ」', score: 'good', comment: '「手加減など不要ですわ！全力で潰して差し上げます！」' },
                { text: '「執事のセバスチャンに言いつけるぞ」', score: 'bad', comment: '「セバスチャンは私の味方ですわ！痛い目を見ますわよ？」' }
            ],
            [
                { text: '「じっくり観察すると、案外庶民的な顔立ちをしてるよね」', score: 'great', comment: '（エレナは庶民扱いされたことに我を忘れて憤慨している！）' },
                { text: '「勝ったらお嬢様の秘密を一つ教えてもらうよ」', score: 'good', comment: '「な、何を言ってますの！そんなものありませんわ！」' },
                { text: '「お嬢様のお小遣いを賭けて勝負しましょう！」', score: 'bad', comment: '「お金でしか物事を考えられないなんて、やはり卑しい庶民ですわね！」' }
            ]
        ]
    },
    akari: {
        id: 'akari',
        name: 'アカリ',
        age: 16,
        type: 'ギャル煽り系',
        baseColor: '#8cffd6',
        phrases: {
            normal: [
                'ちょw おじさん弱すぎワロタw 画面見えてる？w',
                'うわぁ〜今のマジでダサいって！ウケるんだけどw',
                'ギャルにじゃんけんで負けるおじさん、マジウケる〜☆'
            ],
            shiver: [
                'ゲッ…おじさん構文ヤバすぎ…マジで鳥肌立ったんだけど……',
                'ちょ、マジで引く…絡み方キツすぎなんだけど……',
                'ヤバ、おじさんリアルに距離感バグってて草も生えない……'
            ],
            win: [
                'ヨシャ！アカリの勝ち〜！おじさんマジ弱くて草ァ！',
                'どんまいw おじさん、じゃんけんの勉強からやり直した方がいいよw'
            ],
            lose: [
                'え、マジ？負けたの…？ちょ、アカリの黒歴史確定じゃん……泣',
                'わかった、アカリの負け！もうおじさん構文は勘弁して〜！泣'
            ]
        },
        wordsChoices: [
            [
                { text: '「アカリちゃん、今日も激マブだネ‼️😃💦おじさん、ドキドキしちゃうナ〜🎵ナンチャッテ（笑）」', score: 'great', comment: '（アカリは強烈なおじさん構文に戦慄し、リアルに引いて動揺した！）' },
                { text: '「ギャルだからって舐めないよ。本気で勝負するからな」', score: 'good', comment: '「おー、マジ？受けて立つし！」' },
                { text: '「最近の若者の言葉はよく分からんなあ」', score: 'bad', comment: '「でたw おじさん世代のお気持ち表明w 時代遅れ乙〜w」' }
            ],
            [
                { text: '「アカリたんはおじさんの天使（エンジェル）ダヨ👼✨今度一緒にカラオケでもどうカナ⁉️🎤（爆）」', score: 'great', comment: '（アカリは古のネットスラング攻撃に深刻な精神的ダメージを負った！）' },
                { text: '「負けたらタピオカ奢ってね！」', score: 'good', comment: '「いーよ！おじさんが負けたらスタバね！」' },
                { text: '「ギャルならもっと真面目に戦いなさい！」', score: 'bad', comment: '「説教うざw おじさん学校の先生かなにかなの？w」' }
            ],
            [
                { text: '「オイオイ、アカリちん可愛すぎでしょカナ⁉️😍💦おじさんと秘密のデートシヨウヨ（ウィンク）」', score: 'great', comment: '（アカリはおじさんの生々しい距離感にドン引きし、手元が狂っている！）' },
                { text: '「じゃんけん勝ったらSNSでフォローしてね」', score: 'good', comment: '「フォロバするかは気分次第だけどね〜！」' },
                { text: '「君、メイクがちょっと濃いんじゃない？」', score: 'bad', comment: '「は？余計なお世話だし。自分の白髪の心配でもしてれば？w」' }
            ]
        ]
    }
};

// ==========================================
// 3. ゲーム管理クラス
// ==========================================
class Game {
    constructor() {
        this.resetState();
        this.cacheDOM();
        this.bindEvents();
    }

    resetState() {
        this.character = null;
        this.playerLife = 3;
        this.enemyLife = 3;
        this.turn = 0;
        this.phase = 'select'; // 'select' | 'words' | 'janken' | 'next' | 'result'
        
        this.enemyHandRestriction = null; // null | { denied: number[] } or { forced: number }
        this.playerHandRestriction = null; // null | { denied: number[] }
        this.damageMultiplier = 1; // 1 | 2
        this.wordsResult = null; // 'great' | 'good' | 'bad'
    }

    cacheDOM() {
        // スクリーン
        this.screens = {
            title: document.getElementById('title-screen'),
            battle: document.getElementById('battle-screen'),
            result: document.getElementById('result-screen')
        };

        // キャラクター選択
        this.charCards = document.querySelectorAll('.char-card');

        // バトル画面UI
        this.playerHearts = document.getElementById('player-hearts');
        this.enemyHearts = document.getElementById('enemy-hearts');
        this.enemyNameLabel = document.getElementById('enemy-name-label');
        this.statusEffectBadge = document.getElementById('status-effect-badge');
        this.statusEffectText = document.getElementById('status-effect-text');
        this.enemyImage = document.getElementById('enemy-image');
        this.actionFlash = document.getElementById('action-flash');
        
        this.dialogueSpeakerName = document.getElementById('dialogue-speaker-name');
        this.dialogueContent = document.getElementById('dialogue-content');
        
        this.currentPhaseTitle = document.getElementById('current-phase-title');
        
        // 操作パネル
        this.panels = {
            words: document.getElementById('words-phase-ui'),
            janken: document.getElementById('janken-phase-ui'),
            next: document.getElementById('next-phase-ui')
        };

        this.wordsChoicesContainer = document.getElementById('words-choices');
        
        // じゃんけんボタン
        this.jankenButtons = {
            rock: document.getElementById('btn-rock'),
            scissors: document.getElementById('btn-scissors'),
            paper: document.getElementById('btn-paper')
        };

        // アクションボタン
        this.btnNext = document.getElementById('btn-next');
        this.btnRetry = document.getElementById('btn-retry');
        this.btnBackToSelect = document.getElementById('btn-back-to-select');

        // リザルト画面UI
        this.resultTitle = document.getElementById('result-title');
        this.resultSubtitle = document.getElementById('result-subtitle');
        this.resultEnemyImage = document.getElementById('result-enemy-image');
        this.resultCommentary = document.getElementById('result-commentary');
        
        // 画面揺れ用
        this.gameViewport = document.getElementById('game-viewport');
    }

    bindEvents() {
        // キャラクターカード選択
        this.charCards.forEach(card => {
            card.addEventListener('click', () => {
                const charId = card.getAttribute('data-char');
                this.selectCharacter(charId);
            });
        });

        // じゃんけんボタン
        Object.values(this.jankenButtons).forEach(btn => {
            btn.addEventListener('click', (e) => {
                const hand = parseInt(btn.getAttribute('data-hand'), 10);
                this.playJanken(hand);
            });
        });

        // 「次へ」ボタン
        this.btnNext.addEventListener('click', () => {
            SFX.play('select');
            this.progressPhase();
        });

        // リザルトアクション
        this.btnRetry.addEventListener('click', () => {
            SFX.play('select');
            this.restartGame();
        });

        this.btnBackToSelect.addEventListener('click', () => {
            SFX.play('select');
            this.goBackToSelect();
        });
    }

    // 画面切り替え
    showScreen(screenKey) {
        Object.entries(this.screens).forEach(([key, element]) => {
            if (key === screenKey) {
                element.classList.add('active');
            } else {
                element.classList.remove('active');
            }
        });
    }

    // キャラクター選択時
    selectCharacter(charId) {
        SFX.play('select');
        this.character = CHARACTER_DATA[charId];
        this.resetState();
        this.character = CHARACTER_DATA[charId]; // 状態リセットで消えるので再代入
        
        this.playerLife = 3;
        this.enemyLife = 3;
        this.turn = 0;
        
        this.enemyNameLabel.textContent = this.character.name.toUpperCase();
        
        this.updateHearts(this.playerHearts, this.playerLife);
        this.updateHearts(this.enemyHearts, this.enemyLife);
        
        // 初期表情設定
        this.setEnemyExpression('normal');
        
        this.dialogueSpeakerName.textContent = this.character.name;
        this.dialogueContent.textContent = this.getRandomPhrase('normal');

        this.showScreen('battle');
        this.startTurn();
    }

    // ターン開始
    startTurn() {
        this.phase = 'words';
        this.currentPhaseTitle.textContent = 'PHASE: 言葉責め';
        this.statusEffectBadge.classList.add('hidden');
        
        // 制限解除
        this.enemyHandRestriction = null;
        this.playerHandRestriction = null;
        this.damageMultiplier = 1;
        
        this.showPanel('words');
        this.generateWordsChoices();
    }

    // パネル表示切り替え
    showPanel(panelKey) {
        Object.entries(this.panels).forEach(([key, element]) => {
            if (key === panelKey) {
                element.classList.add('active');
            } else {
                element.classList.remove('active');
            }
        });
    }

    // 言葉責め選択肢の生成
    generateWordsChoices() {
        this.wordsChoicesContainer.innerHTML = '';
        
        // キャラクター毎のターン進行に合わせた選択肢インデックスを取得 (循環)
        const choicesIndex = this.turn % this.character.wordsChoices.length;
        const choices = this.character.wordsChoices[choicesIndex];

        // 選択肢の順序をシャッフル
        const shuffledChoices = [...choices].sort(() => Math.random() - 0.5);

        shuffledChoices.forEach(choice => {
            const btn = document.createElement('button');
            btn.className = 'choice-btn';
            
            // ギャル（アカリ）かつ Great の場合はおじさん構文用のスタイルクラスを追加
            if (this.character.id === 'akari' && choice.score === 'great') {
                btn.classList.add('ojisan-choice');
            }
            
            btn.textContent = choice.text;
            btn.addEventListener('click', () => this.selectWordsChoice(choice));
            this.wordsChoicesContainer.appendChild(btn);
        });
    }

    // 言葉責め選択肢が選ばれた時
    selectWordsChoice(choice) {
        this.wordsResult = choice.score;
        this.turn++; // ターンを進める（選択肢切り替え用）
        
        // 対話欄更新
        this.dialogueSpeakerName.textContent = 'SYSTEM';
        this.dialogueContent.innerHTML = `<strong>${choice.comment}</strong>`;
        
        // 敵のセリフリアクションと表情変化
        setTimeout(() => {
            this.dialogueSpeakerName.textContent = this.character.name;
            
            if (choice.score === 'great') {
                SFX.play('great');
                this.setEnemyExpression('damaged');
                this.dialogueContent.textContent = this.getRandomPhrase('shiver');
                this.enemyImage.classList.add('shiver');
                
                // 動揺補正：相手の出す手が1つに制限される、または1つ出せなくなる
                // 1つ出せなくする
                const deniedHand = Math.floor(Math.random() * 3); // 0:グー, 1:チョキ, 2:パー
                const handNames = ['✊グー', '✌️チョキ', '🖐️パー'];
                this.enemyHandRestriction = { denied: [deniedHand] };
                
                this.statusEffectText.textContent = `動揺中：相手は ${handNames[deniedHand]} を出せない！`;
                this.statusEffectBadge.classList.remove('hidden');
                
            } else if (choice.score === 'bad') {
                SFX.play('bad');
                this.setEnemyExpression('normal');
                this.dialogueContent.textContent = this.getRandomPhrase('normal'); // 調子づく
                this.enemyImage.classList.remove('shiver');
                
                // プレイヤー不利補正：被ダメージが2倍
                this.damageMultiplier = 2;
                
                this.statusEffectText.textContent = `メスガキ優勢：プレイヤー被ダメージ2倍！`;
                this.statusEffectBadge.classList.remove('hidden');
            } else {
                SFX.play('select');
                this.setEnemyExpression('normal');
                this.dialogueContent.textContent = choice.comment.includes('「') ? choice.comment : '「…別に。」';
                this.enemyImage.classList.remove('shiver');
            }
            
            // 「次へ」を表示してじゃんけんフェーズに移行させる
            this.phase = 'janken_transition';
            this.btnNext.textContent = 'じゃんけん勝負へ';
            this.showPanel('next');
        }, 1200);
    }

    // じゃんけんフェーズへの移行
    setupJankenPhase() {
        this.phase = 'janken';
        this.currentPhaseTitle.textContent = 'PHASE: じゃんけん';
        this.showPanel('janken');
        
        // プレイヤーの出す手を有効化（制限があれば無効化するが、今回はなし）
        this.jankenButtons.rock.disabled = false;
        this.jankenButtons.scissors.disabled = false;
        this.jankenButtons.paper.disabled = false;
    }

    // じゃんけん実行
    playJanken(playerHand) {
        // 敵の手の決定 (制限を考慮)
        let possibleEnemyHands = [0, 1, 2];
        if (this.enemyHandRestriction && this.enemyHandRestriction.denied) {
            possibleEnemyHands = possibleEnemyHands.filter(h => !this.enemyHandRestriction.denied.includes(h));
        }
        
        const enemyHand = possibleEnemyHands[Math.floor(Math.random() * possibleEnemyHands.length)];
        
        // 勝敗判定 (0: グー, 1: チョキ, 2: パー)
        // 0 > 1, 1 > 2, 2 > 0
        let result = ''; // 'win', 'lose', 'draw'
        if (playerHand === enemyHand) {
            result = 'draw';
        } else if (
            (playerHand === 0 && enemyHand === 1) ||
            (playerHand === 1 && enemyHand === 2) ||
            (playerHand === 2 && enemyHand === 0)
        ) {
            result = 'win';
        } else {
            result = 'lose';
        }

        const handIcons = ['✊', '✌️', '🖐️'];
        this.dialogueSpeakerName.textContent = 'SYSTEM';
        this.dialogueContent.innerHTML = `プレイヤー: ${handIcons[playerHand]}  VS  ${this.character.name}: ${handIcons[enemyHand]}<br>`;

        // 結果に応じた処理
        if (result === 'win') {
            SFX.play('janken_win');
            this.enemyLife--;
            this.updateHearts(this.enemyHearts, this.enemyLife);
            
            this.flashScreen('white');
            this.dialogueContent.innerHTML += `<span class="neon-text-red">じゃんけん勝利！ メスガキに 1 ダメージ！</span>`;
            
            if (this.enemyLife <= 0) {
                this.setEnemyExpression('lose');
            } else {
                this.setEnemyExpression('damaged');
            }
            
        } else if (result === 'lose') {
            SFX.play('janken_lose');
            const damage = this.damageMultiplier;
            this.playerLife -= damage;
            this.updateHearts(this.playerHearts, this.playerLife);
            
            this.flashScreen('red');
            this.triggerDamageShake();
            this.dialogueContent.innerHTML += `<span style="color: var(--neon-pink)">じゃんけん敗北… プレイヤーに ${damage} ダメージ！</span>`;
            
            if (this.playerLife <= 0) {
                // 敗北時は表情を normal / win に
                this.setEnemyExpression('win');
            } else {
                this.setEnemyExpression('win');
            }
            
        } else {
            SFX.play('draw');
            this.dialogueContent.innerHTML += `<span>あいこ！ 睨み合っている…！</span>`;
            this.enemyImage.classList.remove('shiver');
        }

        // キャラクターの発言
        setTimeout(() => {
            this.dialogueSpeakerName.textContent = this.character.name;
            if (result === 'win') {
                this.dialogueContent.textContent = this.enemyLife <= 0 ? this.getRandomPhrase('lose') : '「うぅっ！たまたま運が良かっただけだしっ！」';
            } else if (result === 'lose') {
                this.dialogueContent.textContent = this.getRandomPhrase('win');
            } else {
                this.dialogueContent.textContent = '「ちっ、あいこか。次は負かしてあげるから！」';
            }

            // 次の移行処理
            this.phase = 'next_transition';
            this.btnNext.textContent = '次のターンへ';
            this.showPanel('next');
        }, 1500);
    }

    // フェーズ進行管理
    progressPhase() {
        if (this.phase === 'janken_transition') {
            this.setupJankenPhase();
        } else if (this.phase === 'next_transition') {
            // 勝敗判定
            if (this.enemyLife <= 0) {
                this.endGame('victory');
            } else if (this.playerLife <= 0) {
                this.endGame('defeat');
            } else {
                this.startTurn();
            }
        }
    }

    // ゲーム終了 (リザルトへ)
    endGame(outcome) {
        this.phase = 'result';
        this.enemyImage.classList.remove('shiver');
        
        if (outcome === 'victory') {
            SFX.play('victory');
            this.resultTitle.textContent = 'VICTORY';
            this.resultTitle.className = 'result-title win-title';
            this.resultSubtitle.textContent = 'お見事！ メスガキを完全にわからせました！';
            
            // 涙目デレ表情
            this.setResultEnemyImage('lose');
            
            // コメント
            this.resultCommentary.textContent = this.character.phrases.lose[1] || '「うぅ…ごめんなさい……おじさん強すぎだよ……」';
        } else {
            SFX.play('defeat');
            this.resultTitle.textContent = 'DEFEAT';
            this.resultTitle.className = 'result-title lose-title';
            this.resultSubtitle.textContent = '敗北… メスガキにわからせられてしまいました。';
            
            // 勝ち誇り表情
            this.setResultEnemyImage('win');
            
            // コメント
            this.resultCommentary.textContent = '「あはは！雑魚おじさん乙！一生私のパシリ決定〜♡」';
        }

        this.showScreen('result');
    }

    // リトライ
    restartGame() {
        this.selectCharacter(this.character.id);
    }

    // キャラクターセレクトに戻る
    goBackToSelect() {
        this.showScreen('title');
    }

    // ハート描画更新
    updateHearts(container, life) {
        container.innerHTML = '';
        for (let i = 0; i < 3; i++) {
            const span = document.createElement('span');
            span.className = 'heart';
            if (i < life) {
                span.textContent = '❤️';
            } else {
                span.textContent = '🖤';
                span.classList.add('lost');
            }
            container.appendChild(span);
        }
    }

    // 敵の表情を変更
    setEnemyExpression(type) {
        const charId = this.character.id;
        // 画像読み込みフォールバック
        this.enemyImage.style.backgroundImage = `url('assets/${charId}_${type}.png')`;
        
        // フォールバック用のカラー背景も設定
        this.enemyImage.style.backgroundColor = this.character.baseColor;
    }

    // リザルト用画像変更
    setResultEnemyImage(type) {
        const charId = this.character.id;
        this.resultEnemyImage.style.backgroundImage = `url('assets/${charId}_${type}.png')`;
        this.resultEnemyImage.style.backgroundColor = this.character.baseColor;
    }

    // ランダムフレーズ取得
    getRandomPhrase(type) {
        const phrases = this.character.phrases[type];
        return phrases[Math.floor(Math.random() * phrases.length)];
    }

    // 画面揺れ演出
    triggerDamageShake() {
        this.gameViewport.classList.add('shake-damage');
        setTimeout(() => {
            this.gameViewport.classList.remove('shake-damage');
        }, 400);
    }

    // フラッシュ演出
    flashScreen(colorType) {
        const flashClass = colorType === 'red' ? 'flash-red' : 'flash-white';
        this.actionFlash.classList.add(flashClass);
        setTimeout(() => {
            this.actionFlash.classList.remove(flashClass);
        }, 150);
    }
}

// ページロード時にゲーム初期化
window.addEventListener('DOMContentLoaded', () => {
    window.game = new Game();
});

</script>
</body>
</html>
