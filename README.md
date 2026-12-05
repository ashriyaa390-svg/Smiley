# Ex07 Smiley Drawing using HTML5 Canvas
## Date:05-12-26
## Ref no: 26019087
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
<title>Smiley Drawing - HTML5 Canvas</title>
<style>
body{text-align:center;font-family:Arial;background:#fef9e7}
canvas{border:2px solid #333;border-radius:15px;background:white;margin-top:20px}
button{padding:10px 20px;margin:5px;font-size:16px;border:none;border-radius:8px;cursor:pointer;background:#f1c40f}
</style>
</head>
<body>

<h2>😊 Smiley Drawing using HTML5 Canvas</h2>
<canvas id="myCanvas" width="400" height="400"></canvas>
<br>
<button onclick="drawSmiley('happy')">Happy</button>
<button onclick="drawSmiley('sad')">Sad</button>
<button onclick="drawSmiley('wink')">Wink</button>

<script>
let canvas = document.getElementById('myCanvas');
let ctx = canvas.getContext('2d');

function drawSmiley(mood){
  ctx.clearRect(0,0,400,400);

  // Face - Manjal Circle
  ctx.beginPath();
  ctx.arc(200,200,150,0,Math.PI*2);
  ctx.fillStyle = 'yellow';
  ctx.fill();
  ctx.strokeStyle = 'black';
  ctx.lineWidth = 3;
  ctx.stroke();

  // Left Eye
  ctx.beginPath();
  ctx.arc(150,160,20,0,Math.PI*2);
  ctx.fillStyle = 'black';
  ctx.fill();

  // Right Eye - Wink na line, illa na circle
  if(mood === 'wink'){
    ctx.beginPath();
    ctx.moveTo(230,160);
    ctx.lineTo(270,160);
    ctx.strokeStyle = 'black';
    ctx.lineWidth = 4;
    ctx.stroke();
  } else {
    ctx.beginPath();
    ctx.arc(250,160,20,0,Math.PI*2);
    ctx.fillStyle = 'black';
    ctx.fill();
  }

  // Mouth
  ctx.beginPath();
  if(mood === 'sad'){
    // Sad - Thala keela arc
    ctx.arc(200,280,70,Math.PI*1.15,Math.PI*1.85);
  } else {
    // Happy / Wink - Sirippu
    ctx.arc(200,220,70,0,Math.PI);
  }
  ctx.strokeStyle = 'black';
  ctx.lineWidth = 5;
  ctx.stroke();
}

// First la Happy smiley varum
drawSmiley('happy');
</script>

</body>
</html>
```


## OUTPUT
![alt text](<../Screenshot 2026-12-05 233541.png>)

![alt text](<../Screenshot 2026-12-05 233622.png>)

![alt text](<../Screenshot 2026-12-05 233642.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
