```javascript
import { WebglRenderer } from 'quai/backend/renderer';
import { Camera, RGBA, Cleanser } from 'quai/objects';
import Pen from 'quai/pen'; 
import RobotoMonoRegular from 'quai/fonts/robotoMono/RobotoMonoRegular';
import { OnscreenFramebuffer } from 'quai/backend/framebuffers';
import { animationTick } from 'quai/animation';

const canvas = document.getElementById('canvas');
canvas.width = 200; canvas.height = 200;

const gl = WebglRenderer.createContext(canvas);

const mainCamera = new Camera(gl);
mainCamera.ortho = true;

const robotoMonoRegular = new RobotoMonoRegular(gl);

const heading = [];

const pen = new Pen();
pen.font = robotoMonoRegular.font;
pen.style.color = new RGBA(252/255, 246/255, 245/255);
pen.writeTo(heading);
pen.write("Hello World!");

const onscreenFramebuffer = new OnscreenFramebuffer();

const r_context = {
    framebuffers: {
        'onscreen': onscreenFramebuffer
    },
    cameras: {
        'main': mainCamera 
    },
    programs: {
        'headingFont': robotoMonoRegular.program
    },
    objects: {
        'heading': heading
    }
};

const r_layers = [{
    framebuffer: 'onscreen',
    frames: [{
        camera: 'main',
        passes: [{
            program: 'headingFont',
            objects: ['heading']
        }]
    }]
}];

const renderer = new WebglRenderer(gl, r_context, r_layers);
renderer.background = new RGBA(137/255, 171/255, 227/255);

function run(now) {
    animationTick(now);
    Cleanser.process(r_context);
    renderer.render(gl);
    requestAnimationFrame(run);
}

run();
```

![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-text.png?raw=true "Simple Quad")