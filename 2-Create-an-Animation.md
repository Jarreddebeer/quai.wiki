Previously we created a Quad and animated it. Now we'll look into the animation API by creating our own animation. We'll start small and build up as we go.

## Keyframes

Replace the `setInterval` block with the following:

```javascript
import { Keyframe, Animation, Transition } from 'quai/animation';

// ...

setInterval(_ => {
    const k1 = new Keyframe(0,    -50); 
    const k2 = new Keyframe(1000,  50); 
    const k3 = new Keyframe(2000, -50); 
    const t = new Transition(quadObject.translate, 'x', k1, k2, k3);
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
setInterval(_ => {
    const k1 = new Keyframe(0,    -50); 
    const k2 = new Keyframe(1000,  50); 
    const k3 = new Keyframe(2000, -50); 
    const t1 = new Transition(quadObject.translate, 'x', k1, k2, k3);
    const t2 = new Transition(quadObject.translate, 'y', k1, k2, k3);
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

setTimeout(_ => {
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
    Animation.schedule(0,    t1);
    Animation.schedule(1000, t2);
}, 1000);
```

### Result

![Animate Quad 3](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-03.gif?raw=true "Animate Quad 3")

## Squash and Stretch

Let's apply some animation principles and make the quad bounce with squash and stretch. We're going to move the pivot of the quad to its bottom edge so the scaling works as if it's bouncing off the ground. We're also going to move the camera up so the quad is still composited nicely on the canvas.

The columns of keyframes are for `translate.y`, `scale.x` and `scale.y` respectively:

```javascript
quadObject.pivot = new XYZ(0, -50, 0);

app.camera.translate.y = 80;
app.camera.lookAt.y = 80;

setInterval(_ => {

    const k0 = new Keyframe(0   , 0); const x0 = new Keyframe(0   , 1);    const y0 = new Keyframe(0   , 1);   
    const k1 = new Keyframe(30  , 0); const x1 = new Keyframe(30  , 0.95); const y1 = new Keyframe(30  , 1.05);   
    const k2 = new Keyframe(200 , 0); const x2 = new Keyframe(200 , 1.1);  const y2 = new Keyframe(200 , 0.9); 
    const k3 = new Keyframe(230 , 0); const x3 = new Keyframe(230 , 1.2);  const y3 = new Keyframe(230 , 0.8); 
    const k4 = new Keyframe(250, 30); const x4 = new Keyframe(250 , 0.8);  const y4 = new Keyframe(250 , 1.3); 
    const k5 = new Keyframe(350, 60); const x5 = new Keyframe(350 , 0.9);  const y5 = new Keyframe(350 , 1.1); 
    const k6 = new Keyframe(450, 70); const x6 = new Keyframe(450 , 1.05); const y6 = new Keyframe(450 , 0.9); 
    const k7 = new Keyframe(550, 65); const x7 = new Keyframe(550 , 0.95); const y7 = new Keyframe(550 , 1.1); 
    const k8 = new Keyframe(580, 25); const x8 = new Keyframe(580 , 0.8);  const y8 = new Keyframe(580 , 1.5); 
    const k9 = new Keyframe(610, 0);  const x9 = new Keyframe(610 , 0.75); const y9 = new Keyframe(610 , 1.7); 
    const k10= new Keyframe(640, 0);  const x10= new Keyframe(640 , 1.5);  const y10= new Keyframe(640 , 0.5); 
    const k11= new Keyframe(740, 0);  const x11= new Keyframe(740 , 0.95); const y11= new Keyframe(740 , 1.05); 
    const k12= new Keyframe(840, 0);  const x12= new Keyframe(840 , 1.05); const y12= new Keyframe(840 , 0.95); 
    const k13= new Keyframe(940, 0);  const x13= new Keyframe(940 , 0.98); const y13= new Keyframe(940 , 1.02); 

    const t1 = new Transition(quadObject.translate, 'y', k0, k1, k2, k3, k4, k5, k6, k7, k8, k9, k10, k11, k12, k13);
    const t2 = new Transition(quadObject.scale, 'x', x0, x1, x2, x3, x4, x5, x6, x7, x8, x9, x10, x11, x12, x13);
    const t3 = new Transition(quadObject.scale, 'y', y0, y1, y2, y3, y4, y5, y6, y7, y8, y9, y10, y11, y12, y13);

    Animation.schedule(0, t1, t2, t3);
}, 1500);
```

### Result

![Animate Quad 4](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/2-animate-quad-04.gif?raw=true "Animate Quad 4")