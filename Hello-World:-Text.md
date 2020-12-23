Text is fundamental to UI so the best way to introduce `quai` is with `Hello World!`

### Preamble

Start with any workflow you like. Ideally a simple one.

```html
<body>
    <canvas id="canvas" />
    <script src="assets/js/bundle.js"></script>
</body>
```

### Code
In an `index.js` file select the canvas element, bootstrap the app and write some text: 

```javascript
import Pen from 'quai/pen'; 
import Bootstrap from 'quai/bootstrap';
import RobotoMonoRegular from 'quai/fonts/robotoMono/RobotoMonoRegular';

const canvas = document.getElementById('canvas');
canvas.width = 200; canvas.height = 200;

const pen = new Pen();
const app = new Bootstrap(canvas);
const robotoMonoRegular = new RobotoMonoRegular(app.gl);

app.program = robotoMonoRegular.program;
pen.font    = robotoMonoRegular.font;

const texts = [];
pen.writeTo(texts);
pen.write("Hello World!");

app.addObject(texts);
app.run();
```

### Result

![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-text.png?raw=true "Simple Quad")

### Description

The code should subtly highlight frontend facing and backend facing objects. `RobotoMonoRegular` contains two properties: `program` and `font`. `program` is compiled glsl with a vertex, fragment shader and image texture of characters. `font` on the other hand is json describing character dimensions. The `app` is backend facing and uses `program` to render to canvas in the same manner as a game. The `font` is given to the frontend facing `pen` that converts Strings into 3D objects. The 3D objects are given to `app` where in the backend they become vertex buffers and rendered by the `program`.