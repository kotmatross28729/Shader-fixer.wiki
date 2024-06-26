If you have used shaders and several forge mods, you have definitely encountered this problem. Is the most common of all (because there are only 2 of them, lol).

### "Symptoms":
1) Distortion of colors
2) Ripples on the model
3) Disappearance/appearance of the model at a certain angle (the most obvious - common)

### How to fix it (from this mod's side):

Fixing this error is actually the simplest: using mixins, we make an Inject into the desired class, and using `Minecraft.getMinecraft().renderEngine.bindTexture()` we apply the most common white texture to the desired render. As the name suggests, this problem occurs when using a Tessellator, specifically `Tessellator.startDrawing()` and `Tessellator.startDrawingQuads()`, usually using `GL11.glDisable(GL11.GL_TEXTURE_2D);`
 It is not known exactly why, but when a certain renderer uses the simplest teselator render without using a texture, obvious visual errors appear with shaders

While this fix always works well, there is one drawback - these fixes require manually create a patch for each mod that has this bug. (By the way, in 2.5 there will be an “aggressive tesselator” function, although it is STRONGLY NOT RECOMMENDED TO USE, it can fix some errors without patches, since it will modify the tessellator methods directly. This will definitely break something, so the function is just to... I don't know.)

### Examples of errors with "symptoms" and their fixed versions:

1) Distortion of colors: 

* not fixed

https://github.com/kotmatross28729/Shader-fixer/assets/110309314/2f27969a-ba20-4eac-9d01-d55eccfd714b


* fixed


https://github.com/kotmatross28729/Shader-fixer/assets/110309314/b772eb83-97d1-41bf-9188-12f77f4b20d9


2) Ripples on the model:

* not fixed

![Ripples](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/8b9d3d92-cbb0-445a-9150-9100281840d9)



* fixed

![Ripples2](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/11f13705-39a0-4ca3-ac2e-74b086069bf4)



3) Disappearance/appearance of the model at a certain angle:


* not fixed

![Disappearance](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/5c29b5a7-4875-4b23-a8f5-31edb16e9b8f)



* fixed

![Disappearance2](https://github.com/kotmatross28729/Shader-fixer/assets/110309314/90b2f2a5-6004-4a14-bf7e-e52b3931bd78)
