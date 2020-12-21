`quai` provides a library for you to build your own animations. For now we'll use a default one, add the the following to your code:

```javascript
import { /* ... */, Cleanser } from 'quai/objects'
import { animationTick, RotateXYScaleY } from 'quai/animation';

// ...

RotateXYScaleY.animate(quadObject, 1000, 1000); // (object, delay_ms, duration_ms)

// ...

function run(now) {
    animationTick(now);
    Cleanser.process(r_context);
    // the previous two lines are new
    renderer.render(gl);
    requestAnimationFrame(run);
}
```

`RotateXYScaleY.animate(...)` generates a few keyframes and adds them to the animation system. They keyframes are processed in `animationTick(now)` where `now` is the time in ms elapsed since the app started (given to us by `requestAnimationFrame`). `animationTick` interpolates the values in the keyframes and sets them on the object's property. This puts the object in a dirty state because the property is different from the value in its transformation matrix. The `Cleanser` serves to bake the transformation matrices, cleaning the object of this inconsistent state. Only one bake is needed for multiple property updates.
 
In summary, `RotateXYScaleY.animate` adds keyframes to the animation system. `animationTick(now)` interpolates the keyframe values making objects dirty. `Cleanser.process(r_context)` cleans dirty objects by re-baking transformation matrices. You don't need logic to find stale or dirty objects in your application, then `Cleanser` will handle that for you.