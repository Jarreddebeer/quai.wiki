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

`BobbingInMotion.animate(...)` generates some keyframes and adds them to the animation system. The keyframes are processed by `animationTick(now)` where `now` is the time in ms elapsed since the app started (given to us by `requestAnimationFrame`). `animationTick` interpolates the values in the keyframes and sets them on the object's property. This puts the object in a dirty state because the property is different from the value in its transformation matrix. The `Cleanser` serves to bake the transformation matrices, cleaning the object of this inconsistent state. Only one bake is needed for multiple property updates.
 
In summary, `BobbingInMotion.animate` adds keyframes to the animation system. `animationTick(now)` interpolates the keyframe values making objects dirty. `Cleanser.process(r_context)` cleans dirty objects by re-baking transformation matrices. No logic is needed to find stale or dirty objects in your application, `Cleanser` will handle that for you.

