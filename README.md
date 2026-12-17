# EX-07 JavaScript Drawing Application

## AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

##  DESIGN STEPS:

### Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the shapes.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EX-07 Drawing Application</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="app">
    <h1>Sketchpad</h1>

    <div class="toolbar">
        <div class="group">
            <button class="tool active" data-tool="pen">Pen</button>
            <button class="tool" data-tool="line">Line</button>
            <button class="tool" data-tool="rect">Rectangle</button>
            <button class="tool" data-tool="circle">Circle</button>
            <button class="tool" data-tool="eraser">Erase</button>
        </div>
        <div class="group">
            <label>Color <input type="color" id="color" value="#1d3557"></label>
            <label>Width <input type="range" id="width" min="1" max="30" value="4">
                <span id="widthValue">4</span></label>
        </div>
        <button id="clear" class="clear">Clear Canvas</button>
    </div>

    <!-- Step 1 and Step 2: Canvas element with width and height -->
    <canvas id="board" width="900" height="520"></canvas>
</div>

<script src="script.js"></script>
</body>
</html>
```
```css
/* Step 5: CSS to make the page attractive and align the canvas */
* { margin: 0; padding: 0; box-sizing: border-box; }
body { min-height: 100vh; padding: 16px; background: #1f2a37; color: #e6ebf0;
       font-family: "Trebuchet MS", Arial, sans-serif; }
.app { max-width: 940px; margin: 0 auto; }
h1 { font-size: 26px; margin-bottom: 12px; }
.toolbar { display: flex; flex-wrap: wrap; align-items: center; gap: 14px;
           padding: 12px; margin-bottom: 12px; background: #2b394a; border-radius: 12px; }
.group { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
button { padding: 9px 14px; border: none; border-radius: 8px; background: #3b4d63;
         color: #e6ebf0; font-size: 14px; font-family: inherit; cursor: pointer; }
button:hover { background: #4a5f78; }
button.active { background: #f2b84b; color: #1f2a37; font-weight: bold; }
.clear { margin-left: auto; background: #b5483a; }
.clear:hover { background: #cf5a4a; }
label { display: flex; align-items: center; gap: 6px; font-size: 14px; }
input[type="color"] { width: 38px; height: 32px; border: none; background: none; cursor: pointer; }
#board { display: block; width: 100%; height: auto; background: #fff; border-radius: 10px;
         cursor: crosshair; touch-action: none; box-shadow: 0 10px 24px rgba(0,0,0,.35); }
```
```javascript
// Step 3: Get the canvas and its context
const canvas = document.getElementById("board");
const ctx = canvas.getContext("2d");
const colorInput = document.getElementById("color");
const widthInput = document.getElementById("width");
const widthValue = document.getElementById("widthValue");

let tool = "pen", drawing = false, startX = 0, startY = 0, snapshot = null;

// Clear Canvas: fill the whole canvas with white
function clearCanvas() {
    ctx.fillStyle = "#ffffff";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
}

// Step 3 and Step 4: draw the smiley face using arc() and other methods
function drawFace() {
    const cx = canvas.width / 2;   // centre of the face (x)
    const cy = 230;                // centre of the face (y)

    // Face - circle using arc()
    ctx.beginPath();
    ctx.arc(cx, cy, 150, 0, Math.PI * 2);
    ctx.fillStyle = "#ffd93d";
    ctx.fill();
    ctx.lineWidth = 6;
    ctx.strokeStyle = "#e6a800";
    ctx.stroke();

    // Eyes - circles using arc()
    ctx.lineWidth = 4;
    ctx.strokeStyle = "#333333";
    [-50, 50].forEach((dx) => {
        ctx.beginPath();
        ctx.arc(cx + dx, cy - 40, 20, 0, Math.PI * 2);
        ctx.fillStyle = "#ffffff";
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(cx + dx, cy - 35, 8, 0, Math.PI * 2);
        ctx.fillStyle = "#222222";
        ctx.fill();
    });

    // Nose - triangle using lines
    ctx.beginPath();
    ctx.moveTo(cx, cy - 20);
    ctx.lineTo(cx - 15, cy + 20);
    ctx.lineTo(cx + 15, cy + 20);
    ctx.closePath();
    ctx.fillStyle = "#ff9f1c";
    ctx.fill();

    // Smile - half circle using arc()
    ctx.beginPath();
    ctx.arc(cx, cy + 35, 70, 0.15 * Math.PI, 0.85 * Math.PI);
    ctx.strokeStyle = "#b03a2e";
    ctx.lineWidth = 8;
    ctx.lineCap = "round";
    ctx.stroke();

    // Text below the face
    ctx.textAlign = "center";
    ctx.font = "bold 30px Arial";
    ctx.fillStyle = "#1d3557";
    ctx.fillText("Have a nice day!", cx, 445);
    ctx.font = "16px Arial";
    ctx.fillStyle = "#3b4d63";
    ctx.fillText("Designed by PRAVEEN KUMAR M (26018091)", cx, 480);
}

clearCanvas();
drawFace();

// Mouse / touch position, adjusted for the canvas being resized by CSS
function getPos(e) {
    const r = canvas.getBoundingClientRect();
    return { x: (e.clientX - r.left) * canvas.width / r.width,
             y: (e.clientY - r.top) * canvas.height / r.height };
}

function setStyle() {
    ctx.strokeStyle = tool === "eraser" ? "#ffffff" : colorInput.value;
    ctx.lineWidth = tool === "eraser" ? widthInput.value * 3 : widthInput.value;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
}

canvas.addEventListener("pointerdown", (e) => {
    canvas.setPointerCapture(e.pointerId);
    drawing = true;
    const p = getPos(e);
    startX = p.x; startY = p.y;
    snapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);
    setStyle();
    ctx.beginPath();
    ctx.moveTo(startX, startY);
    if (tool === "pen" || tool === "eraser") { ctx.lineTo(startX, startY); ctx.stroke(); }
});

canvas.addEventListener("pointermove", (e) => {
    if (!drawing) return;
    const p = getPos(e);
    if (tool === "pen" || tool === "eraser") { ctx.lineTo(p.x, p.y); ctx.stroke(); return; }

    // Shapes: restore the saved image, then draw the preview
    ctx.putImageData(snapshot, 0, 0);
    ctx.beginPath();
    if (tool === "line") { ctx.moveTo(startX, startY); ctx.lineTo(p.x, p.y); }
    else if (tool === "rect") { ctx.rect(startX, startY, p.x - startX, p.y - startY); }
    else if (tool === "circle") { ctx.arc(startX, startY, Math.hypot(p.x - startX, p.y - startY), 0, Math.PI * 2); }
    ctx.stroke();
});

canvas.addEventListener("pointerup", () => (drawing = false));
canvas.addEventListener("pointercancel", () => (drawing = false));

// Tool buttons
document.querySelectorAll(".tool").forEach((btn) => {
    btn.addEventListener("click", () => {
        document.querySelector(".tool.active").classList.remove("active");
        btn.classList.add("active");
        tool = btn.dataset.tool;
    });
});

widthInput.addEventListener("input", () => (widthValue.textContent = widthInput.value));
document.getElementById("clear").addEventListener("click", clearCanvas);
```

## OUTPUT

<img width="1490" height="973" alt="Screenshot 2026-12-17 172937" src="https://github.com/user-attachments/assets/d8349819-e4f0-476f-a1e6-76429ff9cf37" />

## RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
