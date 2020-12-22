`quai` allows you to build your own animations. For now we'll use a standard one with the the following added to the code:

```javascript
import { /* ... */, Cleanser } from 'quai/objects'
import { animationTick, BobbingInMotion } from 'quai/animation';

// ...

setInterval(_ => {
    BobbingInMotion.animate(quadObject, 1000, 1000);
}, 2000);

// ...

function run(now) {
    animationTick(now);
    Cleanser.process(r_context);
    // the previous two lines are new
    renderer.render(gl);
    requestAnimationFrame(run);
}
```

### Result
![Simple Quad](https://github.com/jarreddebeer/quai/blob/wiki/docs/img/hello-world-animation.gif?raw=true "Quad Animation")
 
`BobbingInMotion.animate` adds keyframes to the animation system. `animationTick(now)` interpolates the keyframe values and sets object properties, making them dirty. `Cleanser.process(r_context)` cleans dirty objects by baking properties into transformation matrices used by the renderer. No logic is needed to find stale or dirty objects in your application, `Cleanser` will handle that for you.

### Animating Objects

Let's take a look at `Object3d`:

```javascript
export class Object3d {

    constructor(mesh) {
        this.translate = new Attribute3d(0, 0, 0);
        this.rotate    = new Attribute3d(0, 0, 0);
        this.scale     = new Attribute3d(1, 1, 1);
        this.transform = mat4.create();
        this.opacity = 1;
        // ...
```
The `Attribute3d` is a wrapper for a triplet of data, typically an (x,y,z). The `Cleanser` is built into `Attribute3d`:

```javascript
class Attribute3d {
    
    constructor(x=0, y=0, z=0) {
        this._xyz    = new XYZ(x, y, z); 
        this._offset = new XYZ(0, 0, 0);
        Cleanser.attributes.add(this);
    }

    // ...
```

This means an `Attribute3d` can be animated. In particular `translate`, `rotate`, `scale` on an `Object3d` can be animated. It also implies their state is baked to some other structure, like the `this.transform` `mat4`.