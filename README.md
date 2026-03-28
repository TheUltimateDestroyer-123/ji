<head>
  <style>
    * {
    margin: 0;
    padding: 0;
    border: none;
    box-sizing: border-box;
}

body {
    background: hsl(9, 100%, 73%);
}

body::before {
    position: relative;
    width: 100px;
    height: 100px;
}
  </style>
</head>

<body>
  <!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Speed Draw</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <section id="top">
        <div id="subject">
            <p id="item">Theme:</p>
        </div>

        <div class="undo-redo">
            <button id="undo"><i class="fa-solid fa-rotate-left"></i></button>
            <button id="redo"><i class="fa-solid fa-rotate-right"></i></button>
        </div>

        <input type="submit">
        <div id="time">
            <p id="timer">Round:</p>
        </div>
    </section>

    <section id="canvas">
        <div id="canvas">
            <canvas id="canv"></canvas>
        </div>
    </section>

    <section id="drawing-material">
        <input type="color">
        <label for="brush-range">Brush</label>
        <input type="range" id="brush-range">
        <label for="eraser-range">Eraser</label>
        <input type="range" id="eraser-range">

        <div class="drawing-material-btns">
            <button><i class="fa-solid fa-paint-roller"></i></button>
            <button><i class="fa-solid fa-trash"></i></button>
            <button><i class="fa-solid fa-pen"></i><span>1</span></button>
            <button><i class="fa-solid fa-eraser"></i><span>2</span></button>
        </div>
    </section>


    <script src="script.js"></script>
    <script src="https://kit.fontawesome.com/b441afb670.js" crossorigin="anonymous"></script>
</body>

</html>
</body>
