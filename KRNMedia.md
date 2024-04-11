# Overview
This script is mainly related to SceneObject and sound.

# Methods
## SceneObject
### CreateObj(SceneObject prefab, SceneObject parentObj, string name, vec3 pos, vec3 rotate, vec3 scale) : `SceneObject`
Instantiate `prefab` into parentObj`. Transform will be world. Specify the rotate angle in degrees.

### CreateLocalObj(SceneObject prefab, SceneObject parentObj, string name, vec3 pos, vec3 rotate, vec3 scale) : `SceneObject`
Instantiate `prefab` into parentObj`. Transform will be local. Specify the rotate angle in degrees.

### GetAllObjs(SceneObject parentObj, string searchStr) : `SceneObject[]`
Get all SceneObjects under parent SceneObject.  If there is a searchStr, get all objects containing the specified name.

### GetChildObjs(SceneObject parentObj, string searchStr) : `SceneObject[]`
Get only the Object directly under parentObj.  If searchStr exists, get the Object containing the specified name.

### DeleteAllObjs(SceneObject parentObj, bool delParent) : `void`
Delete all Objects under the parent SceneObject.  If delParent is True, parentObj itself will also be deleted.

### GetObjPath(SceneObject parentObj, bool delParent) : `string`
Returns the path of the Object.

## Color
### SetAlphaUI(SceneObject targetObj, float alpha) : `void`
UI alpha settings.  
**[Condition]** FadeUI.js must be attached to targetObj  
- targetObj: Specify the object whose alpha value you want to change
- alpha: Alpha value (0~1)

### FadeInUI(SceneObject targetObj, float time, float delay) : `void`
UI fade in. 
**[Condition]** FadeUI.js must be attached to targetObj  
- targetObj: Specify the object whose alpha value you want to change
- time: fade time
- delay: Wait time before fading

### FadeOutUI(SceneObject targetObj, float time, float delay) : `void`
UI fade out.  
**[Condition]** FadeUI.js must be attached to targetObj  
- targetObj: Specify the object whose alpha value you want to change
- time: fade time
- delay: Wait time before fading

### Rgb2Hsv(float r, float g, float b) : `float[]`
Conversion from RGB(0\~255) to HSV(0\~1).
```
var hsv = global.KirinUtil.media.Rgb2Hsv(0, 0, 255);
print("H=" hsv[0] + ", S=" + hsv[1] + ", V=" + hsv[2]);
// H=0.6666666666666666, S=1, V=1
```  

### Hsv2Rgb(float h, float s, float v) : `int[]`
Conversion from HSV(0\~1) to RGB(0\~255).
```
var rgb = global.KirinUtil.media.Hsv2Rgb(0.5, 1, 1);
print("R=" rgb[0] + ", G=" + rgb[1] + ", B=" + rgb[2]);
// R=0, G=255, B=0
```


## Audio
### AudioPlay(Component.AudioComponent audio, float volume, bool isLoop) : `void`
Plays sound. You can set the volume and loop at the same time.

### AudioFadeInPlay(Component.AudioComponent audio, float lastVolume, float fadeTime, bool isLoop) : `void`
Plays while fading in at the beginning of the sound playback.
- lastVolume: final volume
- fadeTime: Fade in time [seconds]
- isLoop: Whether to loop or not

### AudioFadeOutStop(Component.AudioComponent audio, float fadeTime) : `void`
When stopping the sound, it will stop while fading out.
- fadeTime: Fade out time [seconds]
