

This error doesn't always occur, and most often it is not so noticeable (with the exception of some cases). This error can be seen, for example, in the Open computers mod ([with shaders fix](https://github.com/kotmatross28729/0/releases/tag/2)).


In Open computers this is a problem with the screen block.
![OC2](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/f2563efa-d4f7-4835-a73e-47fe54d3db61)

![OC1](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/ae6b1e26-f61f-49c2-95a0-c51bbebdaf46)



According to the screenshots above, you can see that when the player looks at the screen and there are no entities in the field of view, the screen appears dark, some letters are not legible, etc. And when the player looks at the screen and there are entities in the field of view, the screen returns to its normal color.


### "Symptoms":
1) Render changes brightness depending on whether there are entities in view or not

### How to fix it (from this mod's side):

The fix is ​​actually terrible, but it works - when the player enters the world, we create an entity in place of the player that has no gravity, no HP, no AI, no hitbox, and when rendering it uses a transparent texture, so it's not even visible. The thing is that this entity uses `ignoreFrustumCheck`, which is why it is “rendered” even if it is not in view. Another feature of it is that it will be rendered as long as the chunk in which this entity is located is rendered (and not like other entities - stops rendering after a certain distance). The most important thing is that this entity is in fact considered as if there is an entity in the player’s view, and accordingly, a bug with brightness (or lighting) will not occur. 

One note though: this bug doesn't occur as long as the entity that was there before this render started, is visible on the player's screen. For example, if I place a screen block from open computers, and only then spawn an entity, the bug will still occur.


* with fix

![OC3](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/330803f6-8524-4a21-b042-8901888fe884)

![OC4](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/000bb2a8-cdc4-496e-b133-a6db506f4aca)



According to the screenshots above, you can see that without a mob, that with a mob, the screen has normal brightness
