<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For My Rose</title>

<!-- Elegant Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Cormorant+Garamond:ital,wght@1,500&display=swap" rel="stylesheet">

<style>
    body {
        margin: 0;
        height: 100vh;
        background:
            radial-gradient(circle at top left, rgba(255,255,255,0.06), transparent 60%),
            radial-gradient(circle at bottom right, rgba(255,255,255,0.05), transparent 55%),
            linear-gradient(160deg, #2a0f14, #4d1c2a, #7a2e3d);
        display: flex;
        justify-content: center;
        align-items: center;
        overflow: hidden;
        color: #2b1a1a;
    }

    /* Paper */
    .page {
        display: none;
        max-width: 760px;
        padding: 70px 80px;
        background:
            linear-gradient(0deg, rgba(255,255,255,0.96), rgba(255,255,255,0.96)),
            repeating-linear-gradient(
                0deg,
                rgba(0,0,0,0.015),
                rgba(0,0,0,0.015) 1px,
                transparent 1px,
                transparent 3px
            );
        border-radius: 8px;
        box-shadow:
            0 30px 60px rgba(0,0,0,0.25),
            inset 0 0 40px rgba(255,255,255,0.6);
        text-align: center;
        animation: fade 1s ease;
        position: relative;
        z-index: 2;
    }

    .page.active {
        display: block;
    }

    h1 {
        font-family: 'Playfair Display', serif;
        font-size: 2.3rem;
        font-weight: 500;
        margin-bottom: 45px;
        color: #4b1f2a;
    }

    .handwritten {
        font-family: 'Cormorant Garamond', serif;
        font-size: 1.35rem;
        line-height: 2;
        letter-spacing: 0.4px;
        white-space: pre-line;
        min-height: 200px;
        color: #3b1c24;
    }

    .cursor {
        display: inline-block;
        width: 2px;
        height: 1.3em;
        background: rgba(0,0,0,0.35);
        margin-left: 3px;
        animation: blink 1.6s infinite;
    }

    @keyframes blink {
        50% { opacity: 0; }
    }

    .choice, .next {
        margin-top: 50px;
        font-size: 26px;
        cursor: pointer;
        opacity: 0.7;
        transition: opacity 0.3s ease;
        color: #7a2e3d;
    }

    .choice span {
        margin: 0 20px;
    }

    .choice span:hover,
    .next:hover {
        opacity: 1;
    }

    @keyframes fade {
        from { opacity: 0; transform: translateY(14px); }
        to { opacity: 1; transform: translateY(0); }
    }

    /* Subtle petals */
    .petal {
        position: absolute;
        top: -40px;
        font-size: 15px;
        opacity: 0.18;
        animation: fall linear infinite;
        z-index: 1;
    }

    @keyframes fall {
        to {
            transform: translateY(110vh) translateX(25px) rotate(150deg);
        }
    }
</style>
</head>

<body>

<script>
    function createPetal() {
        const p = document.createElement("span");
        p.className = "petal";
        p.innerText = "🌹";
        p.style.left = Math.random() * 100 + "vw";
        p.style.animationDuration = (16 + Math.random() * 10) + "s";
        document.body.appendChild(p);
        setTimeout(() => p.remove(), 30000);
    }
    setInterval(createPetal, 1800);
</script>

<!-- PAGE 1 -->
<div class="page active" id="p1">
    <h1>For my rose</h1>
    <div class="handwritten" id="t1"></div>
    <div class="choice">
        <span onclick="show('p2')">💔</span>
        <span onclick="show('p3')">♥️</span>
    </div>
</div>

<!-- PAGE 2 -->
<div class="page" id="p2">
    <div class="handwritten">
        Some paths are never meant to be chosen.<br>
        Go back — and choose gently.
    </div>
    <div class="next" onclick="show('p1')">←</div>
</div>

<!-- PAGE 3 -->
<div class="page" id="p3">
    <div class="handwritten" id="t3"></div>
    <div class="next" onclick="show('p4')">♥️</div>
</div>

<!-- PAGE 4 -->
<div class="page" id="p4">
    <div class="handwritten" id="t4"></div>
    <div class="next" onclick="show('p5')">♥️</div>
</div>

<!-- PAGE 5 -->
<div class="page" id="p5">
    <div class="handwritten" id="t5"></div>
</div>

<script>
const texts = {
    t1: "Gunu gunu gunuuuuuu,\nFor my rose — it’s your day.",
    t3: "Four months of choosing each other.\nUnderstanding.\nPatience.\nA quiet, beautiful love.",
    t4: "You are the moon — I remain the sky.\nYou are the sun — I become the day.\n\nIt’s impossible to say my name\nwithout thinking of you.\n\nMy favourite.\nMy comfort.\nMy Gunu.",
    t5: "I love you — deeply.\n\nBahut bhal pau tuk.\nJeneke buji ahiso, eneke buji jabii.\nA little imperfect, a little immature,\nbut always choosing you.\n\nMy ardhangini,\nHappy four months\nand a gentle Rose Day."
};

function typeText(el, text, speed = 80) {
    let i = 0;
    el.innerHTML = "";
    const cursor = document.createElement("span");
    cursor.className = "cursor";
    el.appendChild(cursor);

    function typing() {
        if (i < text.length) {
            cursor.insertAdjacentText("beforebegin", text.charAt(i));
            i++;
            setTimeout(typing, speed + Math.random() * 50);
        } else {
            cursor.remove();
        }
    }
    typing();
}

function show(id) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    const page = document.getElementById(id);
    page.classList.add('active');

    const hw = page.querySelector('.handwritten[id]');
    if (hw && texts[hw.id]) {
        typeText(hw, texts[hw.id]);
    }
}

typeText(document.getElementById("t1"), texts.t1);
</script>

</body>
</html>
