<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine? ❤️</title>
    <style>
        body { background-color: #ffeef2; display: flex; align-items: center; justify-content: center; height: 100vh; font-family: 'Comic Sans MS', cursive; margin: 0; overflow: hidden; }
        .container { text-align: center; background: white; padding: 40px; border-radius: 20px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 90%; max-width: 400px; position: relative; }
        h1 { color: #d63384; font-size: 24px; }
        .gif { width: 150px; margin-bottom: 20px; }
        .btn-group { display: flex; justify-content: center; gap: 20px; margin-top: 20px; }
        button { padding: 12px 25px; font-size: 18px; border: none; border-radius: 10px; cursor: pointer; transition: 0.3s; font-weight: bold; }
        #yesBtn { background-color: #ff4d6d; color: white; }
        #noBtn { background-color: #adb5bd; color: white; position: absolute; }
    </style>
</head>
<body>

<div class="container">
    <img class="gif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHpueXp6Z3R6Z3R6Z3R6Z3R6Z3R6Z3R6Z3R6Z3R6Z3R6Z3R6Z3MmZXA9djFfaW50ZXJuYWxfZ2lmX2J5X2lkJmN0PWc/c76IJLufpNUMo/giphy.gif" alt="Cute Panda">
    <h1>Will you be my Valentine? ❤️</h1>
    <div class="btn-group">
        <button id="yesBtn">Yes!</button>
        <button id="noBtn">No</button>
    </div>
</div>

<script>
    const yesBtn = document.getElementById('yesBtn');
    const noBtn = document.getElementById('noBtn');

    // Make the NO button run away
    noBtn.addEventListener('mouseover', () => {
        const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
        const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
        noBtn.style.left = `${x}px`;
        noBtn.style.top = `${y}px`;
    });

    // When YES is clicked, redirect to Canva memories
    yesBtn.addEventListener('click', () => {
        alert("I knew it! Let's look at some memories... 🥰");
        window.location.href = "(https://www.canva.com/design/DAHAkNeRBgY/viv3qIZ6xiky6oGWjThykA/watch?utm_content=DAHAkNeRBgY&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h241e0f15db)";
    });
</script>

</body>
</html>
