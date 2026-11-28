# Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
## Date:
## AIM

To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

## ALGORITHM

1. Create an HTML page.
2. Add a `<canvas>` element to create the drawing area.
3. Add a drop-down list to select the shape (Line, Rectangle, or Circle).
4. Obtain the canvas context using `getContext("2d")`.
5. Capture the starting coordinates when the mouse button is pressed (`mousedown`).
6. Capture the ending coordinates when the mouse button is released (`mouseup`).
7. Determine the selected shape from the drop-down list.
8. Draw the selected shape:
   - Use `moveTo()` and `lineTo()` for a line.
   - Use `strokeRect()` for a rectangle.
   - Use `arc()` for a circle.
9. Display the drawn shape on the canvas.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>JavaScript Drawing Application</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="app-container">
    <header>
      <h1>JS Canvas Drawing App</h1>
    </header>

    <div class="toolbar">
      <!-- Shape Selection -->
      <div class="tool-group">
        <label>Tool:</label>
        <button class="tool-btn active" data-tool="brush">Freehand</button>
        <button class="tool-btn" data-tool="line">Line</button>
        <button class="tool-btn" data-tool="rectangle">Rectangle</button>
        <button class="tool-btn" data-tool="circle">Circle</button>
        <button class="tool-btn" data-tool="eraser">Eraser</button>
      </div>

      <!-- Color & Line Width -->
      <div class="tool-group">
        <label for="colorPicker">Color:</label>
        <input type="color" id="colorPicker" value="#000000" />

        <label for="lineWidth">Size:</label>
        <input type="range" id="lineWidth" min="1" max="30" value="4" />
        <span id="sizeValue">4px</span>
      </div>

      <!-- Canvas Actions -->
      <div class="tool-group">
        <button id="clearBtn" class="action-btn">Clear Canvas</button>
      </div>
    </div>

    <div class="canvas-wrapper">
      <canvas id="drawingCanvas" width="900" height="500"></canvas>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
```


## OUTPUT

<img width="1920" height="1080" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/12150fd0-34d3-4d9e-832f-bb9c421852f8" />


## RESULT

A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.

