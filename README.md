<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Message For You</title>
    <style>
        body {
            background: #ffeff2;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: 'Arial', sans-serif;
            overflow: hidden;
        }
        .container {
            text-align: center;
            cursor: pointer;
        }
        .heart {
            font-size: 100px;
            color: #e91e63;
            animation: beat 1s infinite alternate;
            transition: 0.5s;
        }
        @keyframes beat {
            to { transform: scale(1.2); }
        }
        .message {
            display: none;
            color: #d81b60;
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            animation: fadeIn 1.5s;
        }
        h1 { margin-bottom: 10px; }
        p { font-size: 18px; line-height: 1.6; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<div class="container" onclick="revealMessage()">
    <div id="heartIcon" class="heart">❤️</div>
    <div id="mainMessage" class="message">
        <h1>আমার প্রিয় [বাবুই পাখি],</h1>
        <p>কিছু কথা মুখে বলা সহজ নয়, তাই এই ছোট চেষ্টা।<br>
        তুমি কি আমার জীবনের রঙিন গল্পগুলোর স্থায়ী সঙ্গী হবে?</p>
        <h2 style="color: #e91e63;">I Love You! ❤️</h2>
        <p>উত্তরটা কি 'হ্যাঁ' হবে? 😊</p>
    </div>
</div>

<script>
    function revealMessage(love you darling) {
        document.getElementById('heartIcon').style.display = 'none';
        document.getElementById('mainMessage').style.display = 'block';
        
        // ব্যাকগ্রাউন্ডে কিছু হার্ট রেইন হবে (❤️)
        document.body.style.backgroundColor = "#ffcdd2";
    }
</script>

</body>
</html># special-message
