The best example of this error is [Avaritia](https://www.curseforge.com/minecraft/mc-mods/avaritia), so I decided to call this type of error like that

This error occurs due to the interaction of 2 shaders: a mod shader and a dedicated one (dedicated means supplied by the loader, for example optifine)


### "Symptoms":
Various graphic errors occur, for example, the shadow map is distorted:

![2024-09-15_16 17 01](https://github.com/user-attachments/assets/4d1e9cff-2920-4cf1-9460-aa54516514a5)



### How to fix it :
The fix is ​​the so-called "delay program"
This means that before using the mod shader, we save the dedicated shader, after which we render the mod shader WITHOUT the dedicated shader, and after rendering the mod shader, we run the dedicated shader again

![2024-09-15_16 31 18](https://github.com/user-attachments/assets/71925059-6eb1-4224-a273-2217bdfe7ec0)
