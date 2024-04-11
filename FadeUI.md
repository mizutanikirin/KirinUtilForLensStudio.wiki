# Overview
This script is for fading the UI (Image, Text) in and out.

# Usage
1. Attach this script to the SceneObject you want to fade.
2. Write the code as below. (Basically, please use the function via global.KirinUtil.media.)
```
// @input SceneObject fadeUI
global.KirinUtil.media.FadeOutUI(script.fadeUI, 3, 5);
```

# Methods
### SetAlphaObj(SceneObject object, float alpha) : `void`
UI alpha settings.  
- object: Specify the object whose alpha value you want to change
- alpha: Alpha value (0~1)

### SetAlphaChildren(SceneObject parentObj, float alpha) : `void`
Sets the alpha value of the specified object and all of its children to alpha.
- parentObj: Specify the object whose alpha value you want to change
- alpha: Alpha value (0~1)

### FadeInUI(SceneObject obj, float time, float delay) : `void`
UI fade in. 
- obj: Specify the object whose alpha value you want to change
- time: fade time
- delay: Wait time before fading

### FadeOutUI(SceneObject obj, float time, float delay) : `void`
UI fade out. 
- obj: Specify the object whose alpha value you want to change
- time: fade time
- delay: Wait time before fading