There are 3 steps *(1 of them optional)* that need to take place in order to get Animation Flags working:

1. Set up `AnimationManager` and add `AnimationFlag`
2. Run `AnimationManager`
3. Draw sprites
4. Set up Clean Up Event *(not needed to run `AnimationManager`, but prevents memory leaks)*

## 1. Set up `AnimationManager` and add `AnimationFlag`

In most situations, the `AnimationManager` should be initiated on the object that will be responsible for running the manager and drawing the sprites.

**Create Event:**

```js
animator = new AnimationManager("Player", spr_pixel_platformer_player);

animator.add_flag(new AnimationFlag("idle", 1, 7, 0.15));
animator.add_flag(new AnimationFlag("run", 10, 17, 0.15));

animator.set_flag("idle");
```

### Create the manager

Create a new [`AnimationManager`](https://github.com/bfrymire/gml-animation-flags/wiki/AnimationManager#animationmanagername-sprite) struct and assign it to the `animator` variable. During the creation, required parameters are being passed to it. "Player" is the `name`, and `spr_pixel_platformer_player` is the `sprite`.

### Add the flags

Using the `add_flag()` method of the `AnimationManager`, the [`AnimationFlag`](https://github.com/bfrymire/gml-animation-flags/wiki/AnimationFlag)s are added to the manager.

`AnimationFlag(name, start, stop, speed)`

An idle and run [`AnimationFlag`](https://github.com/bfrymire/gml-animation-flags/wiki/AnimationFlag) are being created and added to the `AnimationManager`.

### Add the flags

### Set the active flag