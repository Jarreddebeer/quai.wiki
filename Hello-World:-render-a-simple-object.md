## Intro
This article details the simplest example to render with `quai`. It also highlights some of the key features which we build upon in more intricate examples.

## Sample program
Start with a canvas element and any workflow you like:

```html
<body>
    <canvas id="canvas" />
    <script src="assets/js/bundle.js"></script>
</body>
```

First create the webgl context from the canvas:

```javascript
import { WebglRenderer } from 'quai/backend/renderer';

const canvas = document.getElementById('canvas');
canvas.width = 200; canvas.height = 200;

const gl = WebglRenderer.createContext(canvas);
```

We need a camera to provide the view and projection. The width and height of the camera is taken from the canvas context, unless explicitly provided in the constructor. The camera Z-position will be set automatically such that the z-plane at (x, y, 0) is the identity plane, meaning orthographic and perspective views are the same for objects on (x, y, 0) and parallel with it.

```javascript
import { Camera } from 'quai/objects';
// ...
const mainCamera = new Camera(gl);
mainCamera.ortho = true;
```

Next create an object to render. Here we create a simple quad. The quad is defined by its top-left and bottom-right positions. The name `quai` comes from `quad UI` because the UI elements are almost exclusively comprised of quads. The Mesh constructor therefore caters for this by accepting a quad, the mesh in turn is given to the object constructor:
```javascript
import { Quad3d, Object3d, XY, RGBA } from 'quai/objects';
import { Mesh } from 'quai/meshes';
// ...
const tl = new XY(-50, 50);
const br = new XY(50, -50);
const quad = new Quad3d(tl, br);
const mesh = new Mesh(quad);
const quadObject = new Object3d(mesh);
// make it white
quadObject.color = new RGBA(252/255, 246/255, 245/255);
```

Next create a glsl program. Here we use a BlandProgram whose fragment shader simply renders flat color from the vertex color attribute:
```javascript
import BlandProgram from 'quai/backend/programs/bland';
// ...
const blandProgram = new BlandProgram(gl);
```

Also create a framebuffer object. There are only two types: onscreen and offscreen framebuffers. For now we render onscreen:
```javascript
import { OnscreenFramebuffer } from 'quai/backend/framebuffers';
// ...
const onscreenFramebuffer = new OnscreenFramebuffer();
```

The next bit is the heart of quai. The render-context and render-layers define the pipeline that will be used by the renderer. Essentially, there is one render-context and it can be used by one or more render-layers. Render-layers define the sequence of draw calls that result in the effect you wish to create (think render pipeline) and they can be switched out dynamically during run time.

```javascript
const r_context = {
    framebuffers: {
        'onscreen': onscreenFramebuffer
    },
    cameras: {
        'main': mainCamera 
    },
    programs: {
        'bland': blandProgram
    },
    objects: {
        'quad': quadObject
    }
};

const r_layers = [{
    framebuffer: 'onscreen',
    frames: [{
        camera: 'main',
        passes: [{
            program: 'bland',
            objects: ['quad']
        }]
    }]
}];
```
Each object added to objects results in a draw call. GPU state updates are efficient. Most frequently the model matrix uniform and vbos from the object are bound and buffered, then the view and projection matrix uniforms from the camera, the active glsl program, and finally the active framebuffer (whether rendering to an offscreen texture or to the screen).

Finally, create the renderer. Here we set the background color (actually the gl clear color), and start the render loop:

```javascript
import { WebglRenderer } from 'quai/backend/renderer';
import { RGBA } from 'quai/objects';
// ...
const renderer = new WebglRenderer(gl, r_context, r_layers);
renderer.background = new RGBA(137/255, 171/255, 227/255);

function run() {
    renderer.render(gl);
    requestAnimationFrame(run);
}

run();
```

### The result
![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-simple-quad.png?raw=true "Simple Quad")

Notice that the quad is 100x100 px in size. This is because the object is at Z=0 and the camera automatically positioned itself so that objects on Z=0 have world-units mapped exactly to screen-space. In this case the camera is at position (0, 0, Z) and is looking down at (0, 0, 0) so it is perpendicular to the (x, y, 0) plane and centred on the quad.