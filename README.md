<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>隐私之轮 - 体感交互版</title>
<script src="https://cdn.tailwindcss.com"></script>

<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');

body {
    font-family: 'Inter', "Microsoft YaHei", sans-serif;
    background-color: #05081a;
    color: #ffffff;
    overflow: hidden;
}

.no-select {
    -webkit-user-select: none;
    user-select: none;
    -webkit-touch-callout: none;
}
.touch-action-none { touch-action: none; }

/* Starry background */
.star {
    position: absolute;
    background: #ffffff;
    border-radius: 50%;
    animation: twinkle infinite ease-in-out;
    pointer-events: none;
}
@keyframes twinkle {
    0%, 100% { opacity: 0.1; transform: scale(0.8); }
    50% { opacity: 1; transform: scale(1.2); box-shadow: 0 0 5px #fff; }
}

/* 3D Mechanics */
.perspective-container { perspective: 1200px; }
.preserve-3d {
    transform-style: preserve-3d;
    transition: transform 0.6s cubic-bezier(0.4, 0.2, 0.2, 1);
}
.backface-hidden {
    backface-visibility: hidden;
    -webkit-backface-visibility: hidden;
}
.rotate-y-180 { transform: rotateY(180deg); }

/* Scrollbar */
.deck-scroll { touch-action: pan-x; }
.deck-scroll::-webkit-scrollbar { height: 8px; }
.deck-scroll::-webkit-scrollbar-track { background: rgba(10, 20, 50, 0.5); border-radius: 4px; }
.deck-scroll::-webkit-scrollbar-thumb { background: rgba(100, 150, 255, 0.4); border-radius: 4px; }
.deck-scroll::-webkit-scrollbar-thumb:hover { background: rgba(100, 150, 255, 0.6); }

/* Card Glow Effects */
.card-glow { box-shadow: 0 0 15px rgba(100, 150, 255, 0.2); }
.card-glow:hover { box-shadow: 0 0 25px rgba(100, 150, 255, 0.5); }
.cursor-grab { cursor: grab; }
.cursor-grab:active { cursor: grabbing; }

/* 虚拟体感光标 */
#virtualCursor {
    position: fixed;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    background: rgba(100, 150, 255, 0.8);
    border: 2px solid #fff;
    box-shadow: 0 0 15px rgba(100, 150, 255, 0.8);
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%, -50%);
    transition: background-color 0.2s, transform 0.1s, box-shadow 0.2s;
    display: none;
}
#virtualCursor.pinched {
    background: rgba(255, 100, 100, 0.9);
    box-shadow: 0 0 25px rgba(255, 50, 50, 0.9);
    transform: translate(-50%, -50%) scale(0.8);
    border-color: #ffcccc;
}
#virtualCursor.swipe-flash {
    background: rgba(100, 255, 255, 0.9);
    box-shadow: 0 0 30px rgba(100, 255, 255, 1);
    transform: translate(-50%, -50%) scale(1.2);
    border-color: #fff;
}
</style>
</head>
<body class="relative min-h-screen w-full flex flex-col items-center no-select">

<div id="starfield" class="absolute inset-0 z-0 pointer-events-none"></div>

<!-- 虚拟手势光标 -->
<div id="virtualCursor"></div>

<!-- 摄像头辅助预览小窗口 (默认隐藏，仅在开启体感时显示一点点画面以辅助对位) -->
<video id="webcamVideo" class="hidden" autoplay playsinline></video>
<canvas id="handCanvas" class="fixed top-20 right-4 w-32 h-24 bg-black/40 border border-blue-500/50 rounded-lg z-50 pointer-events-none hidden object-cover opacity-60"></canvas>

<header class="fixed top-0 left-0 w-full h-16 bg-[#000a28]/80 backdrop-blur-md flex items-center justify-between px-4 sm:px-8 z-50 border-b border-blue-500/30">
    <div class="flex gap-2 sm:gap-3">
        <button id="btnEnd" class="px-3 sm:px-4 py-1.5 bg-red-900/40 hover:bg-red-800/60 border border-red-500/50 rounded-md text-sm transition-colors backdrop-blur-sm">结束</button>
        <button id="btnFullscreen" class="hidden sm:block px-4 py-1.5 bg-blue-900/40 hover:bg-blue-800/60 border border-blue-500/50 rounded-md text-sm transition-colors backdrop-blur-sm">全屏</button>
        <!-- AI 体感开关按钮 -->
        <button id="btnGestureToggle" class="px-3 sm:px-4 py-1.5 bg-purple-900/40 hover:bg-purple-800/60 border border-purple-500/50 rounded-md text-sm transition-colors backdrop-blur-sm flex items-center gap-1">
            <span id="gestureIcon">📷</span> <span id="gestureText">启用体感</span>
        </button>
    </div>
    
    <div class="flex items-center gap-4 sm:gap-6">
        <div class="text-right hidden sm:block">
            <h1 class="text-lg font-bold tracking-wider text-blue-100">隐私之轮</h1>
            <p class="text-[11px] text-blue-400 mt-1 flex gap-1.5 items-center justify-end">
                <span class="bg-blue-900/40 px-1.5 py-0.5 rounded border border-blue-500/20">👆捏合点击/拖拽</span>
                <span class="bg-blue-900/40 px-1.5 py-0.5 rounded border border-blue-500/20">🖐️张开手划动</span>
                <span class="bg-blue-900/40 px-1.5 py-0.5 rounded border border-blue-500/20">✊握拳三秒解析</span>
            </p>
        </div>
        <div class="flex flex-col gap-1">
            <button id="btnReset" class="px-3 py-1 bg-gray-800/60 hover:bg-gray-700/80 border border-gray-500/50 rounded text-xs transition-colors">重置阵型</button>
            <button id="btnComplete" class="px-3 py-1 bg-green-900/60 hover:bg-green-800/80 border border-green-500/50 rounded text-xs transition-colors hidden">生成报告</button>
        </div>
    </div>
</header>

<main id="mainArea" class="flex-1 w-full flex flex-col items-center justify-center pt-24 pb-48 z-10 perspective-container touch-action-none">
    <div class="text-center sm:hidden mb-6 pointer-events-none">
        <h1 class="text-xl font-bold tracking-wider text-blue-100">隐私之轮</h1>
        <p class="text-[10px] text-blue-400 mt-1.5 flex justify-center gap-1 flex-wrap">
            <span class="bg-blue-900/40 px-1.5 py-0.5 rounded">张开手划动</span>
            <span class="bg-blue-900/40 px-1.5 py-0.5 rounded">握拳解析</span>
        </p>
    </div>

    <div class="flex justify-center gap-4 sm:gap-10 w-full px-4">
        <div class="flex flex-col items-center pointer-events-none">
            <div id="slot-0" class="slot-card relative w-24 h-36 sm:w-32 sm:h-48 preserve-3d cursor-pointer pointer-events-auto" data-slot="0"></div>
            <span class="mt-3 text-sm text-blue-300 font-medium tracking-widest bg-blue-900/30 px-3 py-1 rounded-full border border-blue-800/50">过去</span>
        </div>
        <div class="flex flex-col items-center pointer-events-none">
            <div id="slot-1" class="slot-card relative w-24 h-36 sm:w-32 sm:h-48 preserve-3d cursor-pointer pointer-events-auto" data-slot="1"></div>
            <span class="mt-3 text-sm text-blue-300 font-medium tracking-widest bg-blue-900/30 px-3 py-1 rounded-full border border-blue-800/50">现在</span>
        </div>
        <div class="flex flex-col items-center pointer-events-none">
            <div id="slot-2" class="slot-card relative w-24 h-36 sm:w-32 sm:h-48 preserve-3d cursor-pointer pointer-events-auto" data-slot="2"></div>
            <span class="mt-3 text-sm text-blue-300 font-medium tracking-widest bg-blue-900/30 px-3 py-1 rounded-full border border-blue-800/50">未来</span>
        </div>
    </div>
</main>

<footer class="fixed bottom-0 left-0 w-full h-40 sm:h-48 bg-gradient-to-t from-[#020513] to-transparent z-40 pb-6 flex items-end">
    <div id="deckWrap" class="w-full overflow-x-auto deck-scroll scroll-smooth px-4 pb-4 select-none">
        <div id="deckContainer" class="flex gap-3 px-8 w-max mx-auto h-24 sm:h-32 items-end pb-2"></div>
    </div>
</footer>

<div id="modal" class="fixed inset-0 bg-[#020513]/90 backdrop-blur-md z-[100] hidden items-center justify-center opacity-0 transition-opacity duration-500">
    <div class="relative bg-gradient-to-b from-[#0a1536] to-[#040817] p-1 sm:p-1.5 rounded-2xl border border-cyan-500/40 shadow-[0_0_50px_rgba(6,182,212,0.15)] max-w-2xl w-[95%] max-h-[90vh] flex flex-col transform scale-95 transition-all duration-500 overflow-hidden" id="modalBox">
        <div class="relative flex flex-col h-full bg-[#030716] rounded-xl px-5 py-6 sm:px-8 sm:py-8 overflow-hidden">
            <!-- 背景光效装饰 -->
            <div class="absolute inset-0 pointer-events-none opacity-20 bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-cyan-900/40 via-transparent to-transparent"></div>
            <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-transparent via-cyan-400 to-transparent opacity-60"></div>
            
            <div class="relative z-10 w-14 h-14 sm:w-16 sm:h-16 mx-auto mb-4 bg-cyan-950/50 rounded-full flex items-center justify-center border border-cyan-400/50 shrink-0 shadow-[0_0_20px_rgba(6,182,212,0.3)]">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 sm:h-8 sm:w-8 text-cyan-300 drop-shadow-[0_0_5px_rgba(103,232,249,0.8)]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
                </svg>
            </div>
            <h2 class="relative z-10 text-xl sm:text-2xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 to-blue-500 mb-6 text-center tracking-widest shrink-0">隐私风险评估报告</h2>
            
            <div id="interpretationContent" class="relative z-10 overflow-y-auto pr-3 deck-scroll flex-1 mb-6 space-y-6 text-left"></div>
            
            <button id="modalClose" class="relative z-10 w-full py-3 bg-cyan-900/40 hover:bg-cyan-800/60 border border-cyan-500/50 text-cyan-100 rounded-xl font-bold tracking-widest transition-all duration-300 shrink-0 overflow-hidden group">
                <span class="relative z-10 transition-colors group-hover:text-white">确认并执行防御协议</span>
                <div class="absolute inset-0 bg-gradient-to-r from-cyan-600 to-blue-600 translate-y-full group-hover:translate-y-0 transition-transform duration-300 ease-in-out"></div>
            </button>
        </div>
    </div>
</div>

<script>
const IMG_BASE_URL = "https://www.sacred-texts.com/tarot/pkt/img/";
let deck = [];
let slotCards = [null, null, null];
const maxSlot = 3;

const tarotMinorSuits = ["wa", "cu", "sw", "pe"];
const tarotMinorRanks = ["ac", "02", "03", "04", "05", "06", "07", "08", "09", "10", "pa", "kn", "qu", "ki"];

const customCardTexts = [
    {title:"当下", sub:"社交晒图行踪泄露", front:"你发朋友圈随手拍照，背景家门、宿舍全都暴露位置隐私。", back:"看得见的生活，不必全部公开。守住画面，就是守住安全边界。"},
    {title:"当下", sub:"APP强制索要权限", front:"新APP要求必须允许「全盘相册访问」，不给权限不让用。", back:"权限不是必须全开。不给算法看透你生活的资格。"},
    {title:"当下", sub:"聊天私聊被截图", front:"你的私密聊天被人截图，到处转发扩散。", back:"私密对话止于自己，人与人之间要有分寸感。"},
    {title:"当下", sub:"单据信息不销毁", front:"快递外卖面单姓名电话住址全部外露，直接丢掉。", back:"线下隐私不忽视，最小的动作，保护最大的安全。"},
    {title:"近未来", sub:"天眼人脸识别追踪", front:"城市到处摄像头，走路通勤全程人脸自动记录追踪。", back:"身在公共场所，也应拥有不被随意识别的自由。"},
    {title:"近未来", sub:"全屋智能监听", front:"家里所有家电默默录音、记录生活，一举一动全被上传。", back:"家是最后避风港，居家生活不能交给数据监视。"},
    {title:"近未来", sub:"AI情绪监测", front:"AI自动分析你的情绪、焦虑、开心，用来精准推送。", back:"心情是自己的，不让算法随意读懂你的情绪。"},
    {title:"近未来", sub:"隐私风险打分", front:"系统根据你的隐私数据给你打分，影响出行与消费权限。", back:"不需要算法定义我，我的生活由自己做主。"},
    {title:"远未来", sub:"睡眠监控梦境", front:"睡觉、做梦、心率、睡眠脑波全部被后台监控收录。", back:"睡眠是最私密的时刻，睡着以后，我只属于我自己。"},
    {title:"远未来", sub:"脑机接口读心", front:"脑机设备直接读取你的思想、记忆、心里秘密。", back:"脑袋里的世界，永远不对外开放。"},
    {title:"远未来", sub:"数字分身复刻", front:"虚拟分身模仿你的一举一动、性格习惯，数据被贩卖。", back:"虚拟世界再热闹，真我永远不被复刻。"},
    {title:"远未来", sub:"数据标价贩卖", front:"你的一生隐私数据被打包当成商品，公开买卖。", back:"数据是我的资产，隐私绝不售卖，边界永远自留。"}
];

function makeGestureArea(element, options) {
    let startX, startY, isDown = false, startTime, longPressTimer;
    
    const start = (e) => {
        if (e.type === 'mousedown' && e.button !== 0) return;
        isDown = true;
        const evt = e.touches ? e.touches[0] : (e.clientX !== undefined ? e : null);
        if(!evt) return; // For simulated events without coords
        startX = evt.clientX;
        startY = evt.clientY;
        startTime = Date.now();
        
        if (options.onLongPress) {
            longPressTimer = setTimeout(() => {
                if (isDown) {
                    options.onLongPress(e);
                    isDown = false;
                    element.classList.add("ring-4", "ring-blue-500", "ring-opacity-50");
                    setTimeout(() => element.classList.remove("ring-4", "ring-blue-500", "ring-opacity-50"), 300);
                }
            }, 700);
        }
    };
    
    const move = (e) => {
        if (!isDown) return;
        const evt = e.touches ? e.touches[0] : e;
        const dx = evt.clientX - startX;
        const dy = evt.clientY - startY;
        if (Math.abs(dx) > 15 || Math.abs(dy) > 15) clearTimeout(longPressTimer);
    };
    
    const end = (e) => {
        if (!isDown) return;
        isDown = false;
        clearTimeout(longPressTimer);
        
        const evt = e.changedTouches ? e.changedTouches[0] : e;
        const dx = evt.clientX - startX;
        const dy = evt.clientY - startY;
        const dt = Date.now() - startTime;
        
        if (dt < 600) { 
            if (Math.abs(dx) < 15 && Math.abs(dy) < 15) {
                if (options.onTap) options.onTap(e);
            } else if (Math.abs(dx) > Math.abs(dy)) {
                if (dx > 30 && options.onSwipeRight) options.onSwipeRight(e);
                if (dx < -30 && options.onSwipeLeft) options.onSwipeLeft(e);
            } else {
                if (dy > 30 && options.onSwipeDown) options.onSwipeDown(e);
                if (dy < -30 && options.onSwipeUp) options.onSwipeUp(e);
            }
        }
    };

    element.addEventListener('mousedown', start);
    element.addEventListener('mousemove', move);
    element.addEventListener('mouseup', end);
    element.addEventListener('mouseleave', end);
    element.addEventListener('touchstart', start, {passive: true});
    element.addEventListener('touchmove', move, {passive: true});
    element.addEventListener('touchend', end);
}

function cardToImgSrc(card){
    if(card.type === "major") return `${IMG_BASE_URL}ar${String(card.number).padStart(2,"0")}.jpg`;
    return `${IMG_BASE_URL}${card.suit}${card.rank}.jpg`;
}

function buildDeck(){
    deck = [];
    let id = 0;
    for(let i=0; i<=21; i++) deck.push({ id: id++, type: "major", number: i, drawn: false, customText: customCardTexts[i] ? customCardTexts[i] : customCardTexts[Math.floor(Math.random() * customCardTexts.length)] });
    for(let s=0; s<tarotMinorSuits.length; s++) {
        for(let r=0; r<tarotMinorRanks.length; r++){
            deck.push({ id: id++, type: "minor", suit: tarotMinorSuits[s], rank: tarotMinorRanks[r], drawn: false, customText: customCardTexts[Math.floor(Math.random() * customCardTexts.length)] });
        }
    }
}

function shuffleDeck(arr){
    let a = [...arr];
    for(let i = a.length - 1; i > 0; i--){
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
}

function renderDeck(){
    const container = document.getElementById("deckContainer");
    container.innerHTML = "";
    deck.forEach((card) => {
        const cardEl = document.createElement("div");
        cardEl.className = `w-16 h-24 sm:w-20 sm:h-28 rounded-md bg-[#0b132b] border-2 border-blue-500/40 cursor-pointer transition-all duration-300 flex-shrink-0 relative overflow-hidden flex items-center justify-center card-glow hover:-translate-y-4 shadow-lg touch-action-none deck-card ${card.drawn ? 'opacity-20 pointer-events-none scale-90' : 'hover:scale-105'}`;
        cardEl.dataset.id = card.id;
        
        cardEl.innerHTML = `
            <div class="absolute inset-0 opacity-20 pointer-events-none" style="background-image: radial-gradient(#60a5fa 1px, transparent 1px); background-size: 8px 8px;"></div>
            <svg viewBox="0 0 100 150" class="absolute inset-0 w-full h-full text-blue-400 z-10 pointer-events-none" fill="none">
                <rect x="4" y="4" width="92" height="142" rx="4" stroke="currentColor" stroke-width="1.5" stroke-opacity="0.8"/>
                <circle cx="50" cy="75" r="22" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" fill="#000a28" fill-opacity="0.8"/>
                <circle cx="50" cy="75" r="18" stroke="currentColor" stroke-width="1.5" stroke-opacity="0.8"/>
                <path d="M35 75 Q50 60 65 75 Q50 90 35 75 Z" fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-width="1.5"/>
                <circle cx="50" cy="75" r="5" fill="currentColor" fill-opacity="0.9" class="animate-pulse"/>
                <line x1="50" y1="4" x2="50" y2="25" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
                <line x1="50" y1="146" x2="50" y2="125" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
            </svg>
        `;
        
        makeGestureArea(cardEl, {
            onSwipeUp: () => handleDrawCard(card.id),
            onTap: () => handleDrawCard(card.id)
        });
        container.appendChild(cardEl);
    });
}

function handleDrawCard(cardId){
    const emptyIdx = slotCards.findIndex(s => !s);
    if(emptyIdx === -1) return;
    
    const card = deck.find(item => item.id === cardId);
    if(!card || card.drawn) return;

    card.drawn = true;
    slotCards[emptyIdx] = {...card, isReversed: false, flipped: false};

    renderSlot(emptyIdx);
    renderDeck();
    checkAllFlipped();
}

function renderSlot(slotIdx){
    const slotEl = document.getElementById(`slot-${slotIdx}`);
    const card = slotCards[slotIdx];
    
    if(!card){
        slotEl.innerHTML = `<div class="absolute inset-0 border-2 border-dashed border-blue-500/40 rounded-xl bg-blue-900/10 flex items-center justify-center text-blue-300/50 text-sm transition-all pointer-events-none">空</div>`;
        slotEl.className = "slot-card relative w-24 h-36 sm:w-32 sm:h-48 preserve-3d cursor-pointer pointer-events-auto";
        return;
    }

    slotEl.innerHTML = `
        <div class="absolute inset-0 w-full h-full rounded-xl backface-hidden overflow-hidden border border-blue-400 shadow-xl bg-[#101835] pointer-events-none">
            <img class="w-full h-full object-cover" src="${cardToImgSrc(card)}" alt="Tarot Card" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
            <div class="hidden w-full h-full items-center justify-center bg-gray-800 text-red-400 text-xs text-center p-2">图像加载失败</div>
        </div>
        <div class="absolute inset-0 w-full h-full rounded-xl backface-hidden overflow-hidden border-2 border-teal-400 shadow-[0_0_20px_rgba(45,212,191,0.4)] bg-gradient-to-b from-[#0f172a] to-[#020617] rotate-y-180 flex flex-col p-2 sm:p-3 pointer-events-none">
            <div class="text-[10px] sm:text-xs text-teal-300 font-bold mb-1 border-b border-teal-500/30 pb-1">${card.customText.title}</div>
            <div class="text-[10px] sm:text-xs text-white font-semibold leading-tight mb-1 sm:mb-2 flex-1 flex items-center">${card.customText.sub}</div>
            <div class="text-[9px] sm:text-[10px] text-teal-100/80 leading-snug overflow-y-auto no-scrollbar pb-1 pointer-events-auto touch-action-pan-y">${card.customText.back}</div>
        </div>
    `;
    
    updateSlotClasses(slotEl, card);
    const toggleFlip = () => {
        card.flipped = !card.flipped;
        updateSlotClasses(slotEl, card);
        checkAllFlipped();
    };
    
    makeGestureArea(slotEl, { onSwipeLeft: toggleFlip, onSwipeRight: toggleFlip, onTap: toggleFlip });
}

function updateSlotClasses(element, card) {
    element.className = "slot-card relative w-24 h-36 sm:w-32 sm:h-48 preserve-3d cursor-pointer transition-transform duration-700 pointer-events-auto touch-action-none";
    if (card.flipped) element.classList.add("rotate-y-180");
}

function checkAllFlipped() {
    const btnComplete = document.getElementById("btnComplete");
    const allFlipped = slotCards.filter(Boolean).length === maxSlot && slotCards.every(card => card && card.flipped);
    if (allFlipped) {
        btnComplete.classList.remove("hidden");
        btnComplete.classList.add("animate-pulse");
    } else {
        btnComplete.classList.add("hidden");
    }
}

function generateInterpretation() {
    const contentDiv = document.getElementById("interpretationContent");
    if (!slotCards[0] || !slotCards[1] || !slotCards[2]) return;

    let html = '<div class="space-y-6">';
    
    // 轨迹追踪头部
    html += '<div class="flex items-center gap-3"><div class="h-[1px] bg-cyan-500/40 flex-1"></div><h3 class="text-sm sm:text-base font-bold text-cyan-300 tracking-[0.2em] px-2 uppercase shadow-cyan-500/50 drop-shadow-md">捕获的数据轨迹</h3><div class="h-[1px] bg-cyan-500/40 flex-1"></div></div>';
    
    const stages = ["PAST", "PRESENT", "FUTURE"];
    const colors = [
        { border: "border-gray-500/40", bg: "bg-gray-900/40", text: "text-gray-400", accent: "bg-gray-400" },
        { border: "border-cyan-500/40", bg: "bg-cyan-900/20", text: "text-cyan-400", accent: "bg-cyan-400" },
        { border: "border-purple-500/40", bg: "bg-purple-900/20", text: "text-purple-400", accent: "bg-purple-400" }
    ];

    html += `<div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">`;
    slotCards.forEach((card, index) => {
        const c = colors[index];
        html += `
            <div class="${c.bg} border ${c.border} rounded-xl p-4 relative overflow-hidden group hover:-translate-y-1 hover:shadow-[0_5px_15px_rgba(0,0,0,0.3)] transition-all duration-300">
                <div class="absolute top-0 left-0 w-1 h-full ${c.accent} opacity-60 group-hover:opacity-100 transition-opacity shadow-[0_0_10px_currentColor]"></div>
                <div class="text-[10px] font-mono ${c.text} opacity-80 mb-2 tracking-wider">[ SYS.${stages[index]} ]</div>
                <div class="text-sm font-bold text-white mb-2 leading-tight">${card.customText.sub}</div>
                <div class="text-xs text-gray-400 leading-relaxed">${card.customText.front}</div>
            </div>`;
    });
    html += `</div>`;

    // 风险警示头部
    html += '<div class="flex items-center gap-3 mt-6"><div class="h-[1px] bg-red-500/40 flex-1"></div><h3 class="text-sm sm:text-base font-bold text-red-400 tracking-[0.2em] px-2 animate-pulse uppercase drop-shadow-[0_0_5px_rgba(248,113,113,0.8)]">系统警示与防御</h3><div class="h-[1px] bg-red-500/40 flex-1"></div></div>';
    
    // 风险警示面板
    html += `
    <div class="bg-red-950/20 border border-red-500/40 rounded-xl p-5 text-sm text-red-200/90 relative overflow-hidden group">
        <div class="absolute inset-0 pointer-events-none opacity-[0.03] group-hover:opacity-[0.08] transition-opacity duration-500" style="background-image: repeating-linear-gradient(45deg, transparent, transparent 10px, #ef4444 10px, #ef4444 20px);"></div>
        <div class="relative z-10 flex flex-col gap-4">
            <p class="font-bold text-red-300 text-sm sm:text-base flex items-center gap-2">
                <svg class="w-5 h-5 animate-bounce" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg>
                警告：生活轨迹已被算法深度渗透
            </p>
            <div class="space-y-3 pl-1 text-xs sm:text-sm">
                <div class="flex items-start gap-3">
                    <div class="mt-1 w-1.5 h-1.5 rounded-full bg-red-500 shadow-[0_0_5px_#ef4444] shrink-0"></div>
                    <p>关闭所有非必要APP的 <span class="text-white font-semibold border-b border-red-500/50">精确定位</span> 及 <span class="text-white font-semibold border-b border-red-500/50">相册访问</span> 权限。</p>
                </div>
                <div class="flex items-start gap-3">
                    <div class="mt-1 w-1.5 h-1.5 rounded-full bg-red-500 shadow-[0_0_5px_#ef4444] shrink-0"></div>
                    <p>线上分享避免透露居住地环境；线下彻底销毁带有个人信息的实体单据。</p>
                </div>
                <div class="flex items-start gap-3">
                    <div class="mt-1 w-1.5 h-1.5 rounded-full bg-red-500 shadow-[0_0_5px_#ef4444] shrink-0"></div>
                    <p>对于不可更改的生物特征（人脸、脑波、睡眠），保持最高级别的授权警惕。</p>
                </div>
            </div>
        </div>
    </div></div>`;
    contentDiv.innerHTML = html;
}

function showModal() {
    generateInterpretation();
    document.getElementById("modal").classList.replace("hidden", "flex");
    setTimeout(() => { document.getElementById("modal").classList.remove("opacity-0"); document.getElementById("modalBox").classList.remove("scale-95"); }, 10);
}
function hideModal() {
    document.getElementById("modal").classList.add("opacity-0"); document.getElementById("modalBox").classList.add("scale-95");
    setTimeout(() => document.getElementById("modal").classList.replace("flex", "hidden"), 300);
}

function resetAll(){
    slotCards = [null, null, null];
    deck.forEach(item => item.drawn = false);
    deck = shuffleDeck(deck);
    document.getElementById("btnComplete").classList.add("hidden");
    for(let i=0; i<maxSlot; i++) renderSlot(i);
    renderDeck();
    document.getElementById("deckWrap").scrollLeft = (document.getElementById("deckWrap").scrollWidth - document.getElementById("deckWrap").clientWidth) / 2;
}

let handTrackingEnabled = false;
let handsModel = null;
let camera = null;
let virtualGrabTarget = null;
let lastPinchState = false;

async function initGestureControl() {
    const btn = document.getElementById("btnGestureToggle");
    const icon = document.getElementById("gestureIcon");
    const text = document.getElementById("gestureText");
    const video = document.getElementById("webcamVideo");
    const canvas = document.getElementById("handCanvas");
    const ctx = canvas.getContext("2d");
    const cursor = document.getElementById("virtualCursor");

    if (handTrackingEnabled) {
        // Disable
        handTrackingEnabled = false;
        if (camera) camera.stop();
        cursor.style.display = "none";
        canvas.classList.add("hidden");
        text.textContent = "启用体感";
        icon.textContent = "📷";
        btn.classList.remove("bg-purple-600", "animate-pulse");
        return;
    }

    try {
        text.textContent = "正在连接AI...";
        btn.classList.add("animate-pulse");

        if (!handsModel) {
            handsModel = new window.Hands({locateFile: (file) => {
                return `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`;
            }});
            handsModel.setOptions({
                maxNumHands: 1,
                modelComplexity: 0,
                minDetectionConfidence: 0.7,
                minTrackingConfidence: 0.7
            });
            handsModel.onResults((results) => processHandResults(results, ctx, canvas, cursor));
        }

        camera = new window.Camera(video, {
            onFrame: async () => { await handsModel.send({image: video}); },
            width: 320, height: 240
        });

        await camera.start();
        handTrackingEnabled = true;
        text.textContent = "体感已开启";
        icon.textContent = "🟢";
        btn.classList.remove("animate-pulse");
        btn.classList.add("bg-purple-600");
        cursor.style.display = "block";
        canvas.classList.remove("hidden");

    } catch (err) {
        console.error("Camera error:", err);
        text.textContent = "摄像头获取失败";
        btn.classList.remove("animate-pulse");
        setTimeout(() => { text.textContent = "启用体感"; }, 3000);
    }
}

// 模拟发送鼠标事件给 DOM，实现与原有手势引擎的无缝对接
function dispatchVirtualMouse(type, target, x, y) {
    if(!target) target = document.elementFromPoint(x, y);
    if(!target) return null;
    const event = new MouseEvent(type, { view: window, bubbles: true, cancelable: true, clientX: x, clientY: y, button: 0 });
    target.dispatchEvent(event);
    return target;
}

// 平滑光标位置
let smoothX = window.innerWidth / 2;
let smoothY = window.innerHeight / 2;
let fistStartTime = null;

// 捏合拖拽卡池参数
let pinchDragStartX = null;
let pinchDragStartScroll = null;

// 手掌张开滑动追踪器
let swipeStartX = null;
let swipeStartY = null;
let swipeStartTime = 0;
let swipeTriggered = false;

function triggerOpenHandSwipe(dx, dy, x, y, cursor) {
    const target = document.elementFromPoint(x, y);
    if(!target) return;
    
    const isHorizontal = Math.abs(dx) > Math.abs(dy);
    
    // 视觉反馈：光标闪烁青色
    cursor.classList.add("swipe-flash");
    setTimeout(() => cursor.classList.remove("swipe-flash"), 300);
    
    // 1. 向上划动抽牌
    const deckCard = target.closest('.deck-card');
    if (deckCard && !isHorizontal && dy < -50) { 
        const cardId = parseInt(deckCard.dataset.id);
        handleDrawCard(cardId);
        return;
    }
    
    // 2. 左右划动翻牌
    const slotCard = target.closest('.slot-card');
    if (slotCard && isHorizontal) {
        const slotIdx = slotCard.dataset.slot;
        const card = slotCards[slotIdx];
        if (card) {
            card.flipped = !card.flipped;
            updateSlotClasses(slotCard, card);
            checkAllFlipped();
        }
        return;
    }
}

function processHandResults(results, ctx, canvas, cursor) {
    // Render Debug View
    ctx.save();
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    // 镜像绘制视频辅助
    ctx.scale(-1, 1);
    ctx.translate(-canvas.width, 0);
    if (results.image) {
        ctx.drawImage(results.image, 0, 0, canvas.width, canvas.height);
    }
    ctx.restore();

    if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
        const landmarks = results.multiHandLandmarks[0];
        
        // 提取食指和拇指位置
        const indexTip = landmarks[8];
        const thumbTip = landmarks[4];
        
        // 简单判断是否握拳：检查指尖和手指根部关节（例如指根的关节点 5, 9, 13, 17）的距离
        // 如果指尖离手腕（关节点0）比指根离手腕更近，通常表示手指弯曲了。这里用一个简单的距离判断。
        const wrist = landmarks[0];
        const indexBase = landmarks[5];
        const middleTip = landmarks[12];
        const middleBase = landmarks[9];
        const ringTip = landmarks[16];
        const pinkyTip = landmarks[20];
        
        // 计算食指中指无名指小指指尖到手腕的距离
        const distIndex = Math.hypot(indexTip.x - wrist.x, indexTip.y - wrist.y);
        const distIndexBase = Math.hypot(indexBase.x - wrist.x, indexBase.y - wrist.y);
        
        const distMiddle = Math.hypot(middleTip.x - wrist.x, middleTip.y - wrist.y);
        const distMiddleBase = Math.hypot(middleBase.x - wrist.x, middleBase.y - wrist.y);

        // 如果中指和食指的指尖距离手腕的距离，小于其根部距离手腕的距离，近似判断为弯曲/握拳
        const isFist = distIndex < distIndexBase && distMiddle < distMiddleBase;

        // 计算捏合距离判断 "Pinch/Click"
        const distance = Math.hypot(indexTip.x - thumbTip.x, indexTip.y - thumbTip.y);
        const isPinched = (distance < 0.06) && !isFist; // 阈值，可根据实际体验微调，并排除握拳状态

        // 镜像 X 坐标 (因为前置摄像头是镜像的)
        const targetX = (1 - indexTip.x) * window.innerWidth;
        const targetY = indexTip.y * window.innerHeight;

        // 缓动平滑计算光标位置
        smoothX += (targetX - smoothX) * 0.4;
        smoothY += (targetY - smoothY) * 0.4;

        cursor.style.left = `${smoothX}px`;
        cursor.style.top = `${smoothY}px`;
        
        if (isFist) {
             cursor.style.background = "rgba(255, 165, 0, 0.8)"; // 变橙色提示握拳
             cursor.style.transform = "translate(-50%, -50%) scale(1.5)";
             
             if (!fistStartTime) {
                 fistStartTime = Date.now();
             } else {
                 if (Date.now() - fistStartTime > 3000) {
                     // 握拳三秒触发解析
                     const allFlipped = slotCards.filter(Boolean).length === maxSlot && slotCards.every(card => card && card.flipped);
                     if (allFlipped) {
                         showModal();
                     }
                     fistStartTime = null; // 重置
                 }
             }
             
             // 处理从捏合直接变为握拳的状态，释放虚拟点击
             if (lastPinchState && virtualGrabTarget) {
                 dispatchVirtualMouse('mouseup', virtualGrabTarget, smoothX, smoothY);
                 virtualGrabTarget = null;
                 cursor.classList.remove("pinched");
             }
             lastPinchState = false;
             swipeStartX = null; // 重置滑动追踪
             
        } else {
             fistStartTime = null; // 如果松开手，重置计时器
             cursor.style.background = "";
             cursor.style.transform = "";

            if (isPinched) {
                cursor.classList.add("pinched");
                if (!lastPinchState) {
                    // Pinch Start -> MouseDown
                    virtualGrabTarget = document.elementFromPoint(smoothX, smoothY);
                    dispatchVirtualMouse('mousedown', virtualGrabTarget, smoothX, smoothY);
                    
                    // --- 新增：捏合拖拽卡池 ---
                    const deckWrap = document.getElementById("deckWrap");
                    if (deckWrap && smoothY > window.innerHeight - 250) {
                        pinchDragStartX = smoothX;
                        pinchDragStartScroll = deckWrap.scrollLeft;
                        cursor.classList.add("ring-4", "ring-cyan-500", "ring-opacity-50"); // 拖拽视觉反馈
                    }
                } else {
                    // Pinching & Moving -> MouseMove
                    if(virtualGrabTarget) dispatchVirtualMouse('mousemove', virtualGrabTarget, smoothX, smoothY);
                    
                    // --- 新增：跟随手势拖拽位移 ---
                    if (pinchDragStartX !== null) {
                        const deckWrap = document.getElementById("deckWrap");
                        if (deckWrap) {
                            const dx = smoothX - pinchDragStartX;
                            // 乘以1.8倍数增加灵敏度，dx移动方向与滚动方向相反
                            deckWrap.scrollLeft = pinchDragStartScroll - (dx * 1.8); 
                        }
                    }
                }
                swipeStartX = null; // 捏合时不进行张开手滑动判定
            } else {
                cursor.classList.remove("pinched");
                cursor.classList.remove("ring-4", "ring-cyan-500", "ring-opacity-50");
                
                if (lastPinchState) {
                    // Pinch End -> MouseUp
                    if(virtualGrabTarget) {
                        dispatchVirtualMouse('mouseup', virtualGrabTarget, smoothX, smoothY);
                        virtualGrabTarget = null;
                    }
                    // --- 结束拖拽清理状态 ---
                    pinchDragStartX = null;
                    pinchDragStartScroll = null;
                }
                // Optional Hover Move
                dispatchVirtualMouse('mousemove', document.elementFromPoint(smoothX, smoothY), smoothX, smoothY);
                
                // --- 手掌张开滑动判定 ---
                if (!swipeStartX) {
                    swipeStartX = smoothX;
                    swipeStartY = smoothY;
                    swipeStartTime = Date.now();
                    swipeTriggered = false;
                } else if (!swipeTriggered) {
                    let dx = smoothX - swipeStartX;
                    let dy = smoothY - swipeStartY;
                    let dt = Date.now() - swipeStartTime;
                    
                    // 速度阈值：在 400ms 内位移超过 120 像素，即判定为一次快速滑动 (Swipe)
                    if (dt < 400) {
                        if (Math.abs(dx) > 120 || Math.abs(dy) > 120) {
                            swipeTriggered = true;
                            triggerOpenHandSwipe(dx, dy, swipeStartX, swipeStartY, cursor);
                        }
                    } else {
                        // 如果手掌移动太慢，则重置起点，防止将缓慢平移误认为滑动
                        swipeStartX = smoothX;
                        swipeStartY = smoothY;
                        swipeStartTime = Date.now();
                    }
                }
            }
            lastPinchState = isPinched;
        }
        
        // 画辅助连接线
        ctx.beginPath();
        ctx.moveTo((1-indexTip.x)*canvas.width, indexTip.y*canvas.height);
        ctx.lineTo((1-thumbTip.x)*canvas.width, thumbTip.y*canvas.height);
        ctx.strokeStyle = isPinched ? "#ff4444" : "#44ff44";
        ctx.lineWidth = 3;
        ctx.stroke();
    } else {
        // Hand Lost -> Release
        if(lastPinchState && virtualGrabTarget) {
            dispatchVirtualMouse('mouseup', virtualGrabTarget, smoothX, smoothY);
            virtualGrabTarget = null;
            lastPinchState = false;
            cursor.classList.remove("pinched");
        }
    }
}

function bindEvents(){
    document.getElementById("btnReset").addEventListener("click", resetAll);
    document.getElementById("btnComplete").addEventListener("click", showModal);
    document.getElementById("modalClose").addEventListener("click", hideModal);
    document.getElementById("btnGestureToggle").addEventListener("click", initGestureControl);
    
    // 桌面端鼠标拖拽卡池
    const deckWrap = document.getElementById("deckWrap");
    let isDownDrag = false, startXDrag, scrollLeftDrag;
    deckWrap.addEventListener('mousedown', (e) => {
        if(e.target.closest('.deck-card')) return;
        isDownDrag = true; deckWrap.classList.add('cursor-grab');
        startXDrag = (e.clientX || e.pageX) - deckWrap.offsetLeft;
        scrollLeftDrag = deckWrap.scrollLeft;
    });
    const stopDrag = () => { isDownDrag = false; deckWrap.classList.remove('cursor-grab'); };
    deckWrap.addEventListener('mouseleave', stopDrag);
    deckWrap.addEventListener('mouseup', stopDrag);
    deckWrap.addEventListener('mousemove', (e) => {
        if (!isDownDrag) return;
        e.preventDefault();
        const x = (e.clientX || e.pageX) - deckWrap.offsetLeft;
        deckWrap.scrollLeft = scrollLeftDrag - (x - startXDrag) * 1.5; 
    });
}

document.addEventListener("DOMContentLoaded", function(){
    const starContainer = document.getElementById("starfield");
    for(let i=0; i<150; i++){
        const star = document.createElement("div"); star.className = "star";
        const size = Math.random() * 2 + 0.5;
        star.style.width = size + "px"; star.style.height = size + "px";
        star.style.left = Math.random() * 100 + "%"; star.style.top = Math.random() * 100 + "%";
        star.style.animationDuration = (Math.random() * 3 + 2) + "s"; star.style.animationDelay = (Math.random() * 2) + "s";
        starContainer.appendChild(star);
    }
    
    buildDeck();
    deck = shuffleDeck(deck);
    renderDeck();
    bindEvents();
    setTimeout(() => { document.getElementById("deckWrap").scrollLeft = (document.getElementById("deckWrap").scrollWidth - document.getElementById("deckWrap").clientWidth) / 2; }, 100);
});
</script>

</body>
</html>
