from pathlib import Path

html_content = r'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mystery Gift Box</title>
<style>
    body {
        margin: 0;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #f8d7da, #fbe7c6);
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        overflow: hidden;
    }

    .container {
        text-align: center;
    }

    .box {
        width: 220px;
        height: 220px;
        background: #b22222;
        border-radius: 20px;
        position: relative;
        margin: auto;
        cursor: pointer;
        box-shadow: 0 15px 35px rgba(0,0,0,0.3);
        transition: transform 0.4s ease;
    }

    .box:hover {
        transform: scale(1.05);
    }

    .lid {
        width: 220px;
        height: 50px;
        background: #8b0000;
        border-radius: 20px 20px 10px 10px;
        position: absolute;
        top: -20px;
        left: 0;
        transition: transform 1s ease;
        transform-origin: left;
    }

    .ribbon-vertical {
        width: 30px;
        height: 220px;
        background: gold;
        position: absolute;
        left: 95px;
    }

    .ribbon-horizontal {
        width: 220px;
        height: 30px;
        background: gold;
        position: absolute;
        top: 95px;
    }

    .tap-text {
        margin-top: 25px;
        font-size: 1.4rem;
        color: #5a1a1a;
        font-weight: bold;
        animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
        0% { opacity: 1; }
        50% { opacity: 0.5; }
        100% { opacity: 1; }
    }

    .hidden {
        display: none;
    }

    .message {
        margin-top: 30px;
        font-size: 2rem;
        color: #7b1113;
        font-weight: bold;
        animation: fadeIn 2s ease;
    }

    .jewellery {
        position: absolute;
        font-size: 2rem;
        animation: float 4s infinite ease-in-out;
    }

    @keyframes float {
        0% { transform: translateY(0px) rotate(0deg); }
        50% { transform: translateY(-20px) rotate(15deg); }
        100% { transform: translateY(0px) rotate(0deg); }
    }

    @keyframes fadeIn {
        from {opacity: 0; transform: translateY(20px);}
        to {opacity: 1; transform: translateY(0);}
    }
</style>
</head>
<body>

<div class="container">
    <div class="box" onclick="openBox()">
        <div class="lid" id="lid"></div>
        <div class="ribbon-vertical"></div>
        <div class="ribbon-horizontal"></div>
    </div>

    <div class="tap-text" id="tapText">Tap to Open 🎁</div>

    <div id="surprise" class="hidden">
        <div class="message">A gift for the sweetest girl 💖</div>

        <div class="jewellery" style="top:10%; left:15%;">💍</div>
        <div class="jewellery" style="top:20%; left:75%;">✨</div>
        <div class="jewellery" style="top:70%; left:10%;">📿</div>
        <div class="jewellery" style="top:75%; left:80%;">👑</div>
        <div class="jewellery" style="top:40%; left:20%;">💎</div>
        <div class="jewellery" style="top:50%; left:70%;">🪷</div>
        <div class="jewellery" style="top:30%; left:50%;">💖</div>
    </div>
</div>

<script>
function openBox() {
    document.getElementById('lid').style.transform = 'rotate(-120deg)';
    document.getElementById('tapText').style.display = 'none';

    setTimeout(() => {
        document.getElementById('surprise').classList.remove('hidden');
    }, 800);
}
</script>

</body>
</html>
'''

path = Path("/mnt/data/mystery_gift_box.html")
path.write_text(html_content, encoding="utf-8")

print(f"Created HTML file at: {path}")
