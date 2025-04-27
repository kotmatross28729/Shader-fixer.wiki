# DOESN'T WORK WITH ANGELICA!

This error doesn't always occur, and most often it is not so noticeable (with the exception of some cases). This error can be seen, for example, in the Open computers mod


In Open computers this is a problem with the screen block.
![OC2](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/f2563efa-d4f7-4835-a73e-47fe54d3db61)

![OC1](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/ae6b1e26-f61f-49c2-95a0-c51bbebdaf46)



According to the screenshots above, you can see that when the player looks at the screen and there are no entities in the field of view, the screen appears dark, some letters are not legible, etc. And when the player looks at the screen and there are entities in the field of view, the screen returns to its normal color.


### "Symptoms":
1) Render changes brightness depending on whether there are entities in view or not






### How to fix it :

~~Update 06/30/2024: The fix provided from version 2.3 to current (2.4) is not valid. During extensive testing, it turned out that the fix doesn't work after re-entering the world. Also, as it turns out, the cause of this error doesn't entirely depend on when the entity was created (one of the factors, others are unknown)~~

Update 09/15/2024: Fix found for OC!
In fact, it is the same as avaritia-like errors (I’ll write an article later... or I’ll forget).
However, this fix is ​​slightly different from avaritia-like

Here's a good™ example:
![explain](https://github.com/user-attachments/assets/9a540319-1704-4249-bcb9-4395264333d6)



Explanation: the error occurs due to the fact that shaders are superimposed on the OC screen rendering. 
The fix is ​​that before we render the screen, we save the current GL program (shader), then, right before rendering, we use vanilla render (that is, minecraft without shaders), and after the screen is rendered, we return the saved shader back

This way, the screen is rendered as if we had shaders turned off, without any third-party shader interaction on the screen