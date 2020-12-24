Previously we created text with the frontend facing `pen`. Now we create the 3D object and mesh ourselves (a simple quad). We need to use a `program` that renders flat colour instead of a font texture image with transparency.

The name `quai` comes from `quad UI` because UI elements tend to be simple quads, particularly text.

## Code

Notice we're beginning to import named exports (```import {...} from 'quai/...'```). We're starting to use `quai`'s objects directly rather than indirectly from conveniences like `Bootstrap`. 

```javascript
import Bootstrap from 'quai/bootstrap';
import BlandProgram from 'quai/backend/programs/bland';
import { Quad3d, Object3d, XY } from 'quai/objects';
import { Mesh } from 'quai/meshes';

const canvas = document.getElementById('canvas');
canvas.width = 200; canvas.height = 200;

const app = new Bootstrap(canvas);
app.program = new BlandProgram(app.gl);

// ...
```

A quad is defined by its top-left and bottom-right positions:

```javascript
// ...

const tl = new XY(-50, 50);
const br = new XY(50, -50);
const quad = new Quad3d(tl, br);
const mesh = new Mesh(quad);
const quadObject = new Object3d(mesh);

app.addObject(quadObject);
app.run();
```

### Result

![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/01-rendering-a-quad.png?raw=true "Rendering a quad")

## Animating the Quad

Let's animate this like we did previously

```javascript
import { BobbingInMotion } from 'quai/animation';

// ...

setInterval(_ => {
    BobbingInMotion.animate(quadObject);
}, 2000);

app.addObject(quadObject);
app.useCleanser = true;
app.useAnimation = true;
app.run();
```

### Result

![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/01-rendering-a-quad-animation.gif?raw=true "Animating a quad")