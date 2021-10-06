There are 3 steps *(1 of them optional)* that need to take place in order to get Animation Flags working:

1. Set up `AnimationManager` and add `AnimationFlag`
2. Run `AnimationManager`
3. Draw sprite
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

```js
animator = new AnimationManager("Player", spr_pixel_platformer_player);
```

Create a new [`AnimationManager`](https://github.com/bfrymire/gml-animation-flags/wiki/AnimationManager#animationmanagername-sprite) struct and assign it to the `animator` variable. During the creation, required parameters are being passed to it. "Player" is the `name`, and `spr_pixel_platformer_player` is the `sprite`.

### Add the flags

```js
animator.add_flag(new AnimationFlag("idle", 1, 7, 0.15));
animator.add_flag(new AnimationFlag("run", 10, 17, 0.15));
```

Using the `add_flag()` method of the `AnimationManager`, the [`AnimationFlag`](https://github.com/bfrymire/gml-animation-flags/wiki/AnimationFlag)s are added to the manager.

`AnimationFlag(name, start, stop, speed)`

An idle and run [`AnimationFlag`](https://github.com/bfrymire/gml-animation-flags/wiki/AnimationFlag) are being created and added to the `AnimationManager`.

### Set the active flag

```js
animator.set_flag("idle");
```

## 2. Run `AnimationManager`

```js
animator.run();
```

## 3. Draw sprite

```js
draw_sprite(animator.sprite, animator.get_active_flag().get());
```

## 4. Set up Clean Up Event

```js
animator.destroy();
```

Although it was mentioned earlier that setting up the Clean Up Event is optional, the `AnimationManager` will cause memory leaks if not handled properly.

The `flags` variable for `AnimationManager` is a [`DS Map`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Data_Structures/DS_Maps/DS_Maps.htm), which will persist in memory until destroyed. Running the `destroy()` method will destroy `flags`. This will cause the library to break, so only run it once you're done with the manager.