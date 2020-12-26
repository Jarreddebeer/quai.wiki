Previously we created a Quad and animated it. Now we'll look into the animation API by creating our own animation. We'll start small and build up as we go.

## Keyframes

Replace the `setInterval` block with the following:

```javascript
import { Keyframe, Animation, Transition } from 'quai/animation';

// ...

const k1 = new Keyframe(0,    -50); 
const k2 = new Keyframe(1000,  50); 
const k3 = new Keyframe(2000, -50); 
const t = new Transition(quadObject.translate, 'x', k1, k2, k3);

setInterval(_ => {
    Animation.schedule(0, t);
}, 2000);
```

### Result

![Animate Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-01.gif?raw=true "Animate Quad")

The common denominator is the `Keyframe` object which is nothing more than a tuple of `(time_ms, value)`. `time_ms` is the millisecond offset the keyframe will occur after being scheduled in the animation system. A `Transition` is a sequence of keyframes applied to a property on a 3D object. `Animation` schedules a sequence of transitions on the animation system, with a delay_ms that's applied to `time_ms` on all the transitions' keyframes.

## Transitions

Lets use multiple transitions now. We'll reuse the existing keyframes

### Code

```javascript
const k1 = new Keyframe(0,    -50); 
const k2 = new Keyframe(1000,  50); 
const k3 = new Keyframe(2000, -50); 
const t1 = new Transition(quadObject.translate, 'x', k1, k2, k3);
const t2 = new Transition(quadObject.translate, 'y', k1, k2, k3);

setInterval(_ => {
    Animation.schedule(0, t1, t2);
}, 2000);
```

### Result

![Animate Quad 2](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-02.gif?raw=true "Animate Quad 2")

## Schedule Transitions

Schedule the transitions separately with different offsets. Create extra keyframes for something more elaborate and reuse them. Use `setTimeout` instead of `setInterval` so it starts after 1s and runs once.

### Code

```javascript
quadObject.translate.x = -50;
quadObject.translate.y = -50;

const k1 = new Keyframe(0,    -50); 
const k2 = new Keyframe(1000,  0); 
const k3 = new Keyframe(2000,  0); 
const k4 = new Keyframe(3000,  50); 
const k5 = new Keyframe(4000,  50); 
const k6 = new Keyframe(5000,  0); 
const k7 = new Keyframe(6000,  0); 
const k8 = new Keyframe(7000,  -50); 
const k9 = new Keyframe(8000,  -50); 
const t1 = new Transition(quadObject.translate, 'x', k1, k2, k3, k4, k5, k6, k7, k8, k9);
const t2 = new Transition(quadObject.translate, 'y', k1, k2, k3, k4, k5, k6, k7, k8, k9);

setTimeout(_ => {
    Animation.schedule(0,    t1);
    Animation.schedule(1000, t2);
}, 1000);
```

### Result

![Animate Quad 3](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-03.gif?raw=true "Animate Quad 3")

## Squash and Stretch

Let's apply animation principles and make the quad bounce with squash and stretch. We're going to move the pivot of the quad to its bottom edge so scaling works as if it's bouncing from the ground. We're also going to move the camera up so the quad is composited nicely on the canvas.

Orchestrating the animation by manually instantiating keyframes becomes tedious. Instead use a shorthand to express curves with two arrays, corresponding to time and value:

```javascript
app.camera.translate.y = 80;
app.camera.lookAt.y = 80;

// position
const posy   = [0,            0,   30,  60,  70,  65,   35,  0   ];
const post   = [0,            345, 375, 525, 675, 825,  945, 1035]
// scale
const scaley = [1, 1.05, 0.9, 0.8, 1.4, 0.9, 1.02, 0.97, 1, 1.6,  0.5, 1.05, 0.95, 1.02];
const scalex = [1, 0.95, 1.1, 1.2, 0.7, 1.1, 0.9,  1.02, 1, 0.8,  1.5, 0.95, 1.05, 0.98];
const scalet = [0, 45,   300, 345, 375, 525, 675, 825, 945, 1035, 1080, 1230, 1380, 1530];

const c1 = new Curve(post,   posy);
const c2 = new Curve(scalet, scalex);
const c3 = new Curve(scalet, scaley);

const anim = new Animation();
anim.link(quadObject.translate, 'y', c1);
anim.link(quadObject.scale,     'x', c2);
anim.link(quadObject.scale,     'y', c3);

setInterval(_ => {
    anim.schedule(0);
}, 1500);
```

### Result

![Animate Quad 4](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-04.gif?raw=true "Animate Quad 4")

## Adding Rotation

We'll make the quad rotate 90 degrees in mid air (like doing a summersault). When the quad is on the ground its pivot is on the lower edge to push from the ground. In mid air, however, rotation and scaling occurs about its centre of mass. The object's pivot therefore needs to change twice (once in the air and once back on ground).

```javascript
quadObject.pivot = new XYZ(0, -50, 0);

app.camera.translate.y = 80;
app.camera.lookAt.y = 80;

// position
const posy   = [0,            0,   30,  60,  70,  65,   35,  0   ];
const post   = [0,            345, 375, 525, 675, 825,  945, 1035]
// scale
const scaley = [1, 1.05, 0.9, 0.8, 1.5, 0.7, 1.1, 0.95, 1.1, 1.7,  0.5, 1.05, 0.95, 1.02];
const scalex = [1, 0.95, 1.1, 1.2, 0.7, 1.0, 0.9, 1.0,  0.9, 0.8,  1.5, 0.95, 1.05, 0.98];
const scalet = [0, 45, 300, 345, 375, 525, 675, 825, 945, 1035, 1080, 1230, 1380, 1530];
// rotation
const rotz   = [0,                 0,                   -Math.PI/2, 0              ];
const rott   = [0,                 375,                 945,        946];
// pivot
const piv    = [                   new XYZ(0,50,0),                 new XYZ(0,0,0) ];
const pivt   = [                   375,                             947            ];

const t1 = new Curve(post,   posy);
const t2 = new Curve(scalet, scalex);
const t3 = new Curve(scalet, scaley);
const t4 = new Curve(rott,   rotz);
const t5 = new StepCurve(pivt, piv);

const anim = new Animation();
anim.link(quadObject.translate, 'y',     t1);
anim.link(quadObject.scale,     'x',     t2);
anim.link(quadObject.scale,     'y',     t3);
anim.link(quadObject.rotate,    'z',     t4);
anim.link(quadObject,           'pivot', t5);

setInterval(_ => {
    anim.schedule(0);
}, 1500);
```

### Result

![Animate Quad 05](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-05.gif?raw=true "Animate Quad 05")

## Final touch

Add a splash of color change

```javascript
// color
const m_rgba = quadObject.mesh.color;
const m_red  = new RGBA(1.0, 0.8, 0.8);
const col    = [m_red, m_rgba, m_red, m_rgba ];
const colt   = [250,   375,    1035,  1235   ];

// ...
const t6 = new StepCurve(colt, col);

// ...
anim.link(quadObject, 'color', t6);
```

### Result

![Animate Quad 06](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-06.gif?raw=true "Animate Quad 06")
