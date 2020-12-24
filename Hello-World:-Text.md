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

![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-text.png?raw=true "Hello world text")

### Description

The code should subtly highlight frontend facing and backend facing objects. `RobotoMonoRegular` contains two properties: `program` and `font`. `program` is compiled glsl with a vertex, fragment shader and image texture of characters. `font` on the other hand is json describing character dimensions. The `app` is backend facing and uses `program` to render to canvas in the same manner as a game. The `font` is given to the frontend facing `pen` that converts Strings into 3D objects. The 3D objects are given to `app` where in the backend they become vertex buffers and rendered by the `program`.

### Next steps

By default `pen` writes from the origin. Our scene has a 3D camera positioned on (0, 0, z) looking at the origin, which appears in the center of the canvas and that's why the text is to the lower right. We can either move the camera, the pen position before writing, or the text object. Let's move the text object:

```javascript
// ...

const text = text[0];
text.translate.x -= 65;
text.translate.y += 20;

app.useCleanser = true;

// ...
```
![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-text-centered.png?raw=true "Hello world text centered")

Try without `app.useCleanser` and nothing will happen. So what's going on? Earlier we mentioned 3D objects become vertex buffers (the data that's rendered). Mutating an object's properties doesn't update this data automatically, it has to be baked. Fortunately you don't have to write logic to find dirty objects and bake them, then `Cleanser` will do that for you. Dirty objects will be located by the `Cleanser` regardless of how they were updated: whether you mutated them or the animation system did, or something else.

Now that we're using the `Cleanser`, it's time to try animation.

```javascript
import { BobbingInMotion } from 'quai/animation';

// ...
// Increase the font size a bit
pen.style.size.px = 18;
pen.write("Hello World!");
// ...

setInterval(_ => {
    BobbingInMotion.animate(text);
}, 2000);

app.useAnimation = true;

// ...
```

![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-text-animation.gif?raw=true "Hello world text animation")

If we don't use `app.useAnimation` the animation system will not be active. Behind the scenes property values are updated on the object the same way we did with `text.translate.y += 20` and the `Cleanser` bakes the inconsistent state. So nothing would happen if we weren't using either `Animation` or `Cleanser`.