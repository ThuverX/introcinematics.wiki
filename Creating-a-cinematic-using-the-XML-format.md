The XML format is a new feature in Intro Cinematics 1.20. It allows a map creator to add cinematics to their map without having to know how to code. This XML is easily added to your `main.xml` file under (inside) `level`

### Note: The XML api is a simplified version of the lua api, thus it does not have every feature (Like spawning units, spawning effects or fading the screen)

Lets take a look at some example XML:
```xml
<ic_data length="20" title="Southern Branch">
    <from easing="easeOutQuad" pos="Vector3(-3086.39, -1469.57, 169.116)" rot="Rotation(-50.9922, -80, -3.4150)" />
    <to pos="Vector3(-205.843, 424.192, 836.946)" rot="Rotation(-29.9931, -16.3005, -0)" />
    <hologram size="600" start="50" pos="Vector3(-265.641, 1492.81, 720.669)" rot="Rotation(270,0,0)" />
</ic_data>
```
This is the basic structure of the XML api, it consists of these elements:

## Elements
### `ic_data`
The `ic_data` (Intro Cinematic Data) element contains the most basic data of the animation. It has 1 optional property and one required property.
* **length** : Length denotes the length of the animation **in seconds**.
* **title (optional)** : Title is an override for the heist name. Some heists may have a name too long to fit inside the hologram, use this property to shorten it.

### `from` and `to`
The `from` and `to` elements contain the actual animation path for the camera. It has 2 required property and 1 optional.
* **pos** : This denotes the position of the camera at this point. **(Tip, use the Beardlib editor to find positions using mock/ dummy units)**
* **rot** : This denotes the rotation of the camera at this point. 
* **easing (optional)** : This denotes the easing of the camera movement, effectively using math to smooth the animation out. Here is a list of possible easings: (if not set it will use the `linear` easing *(no easing)*)
![Easings from https://easings.net/](https://images.thuverx.com/uuq0xozxoezm5yrxkeo3)

### `hologram`
The `hologram` element denotes data about the hologram itself. The hologram being the in world heist title and difficulty.
* **size (optional)** : This denoted the size of the text inside the hologram, the way the hologram is set up it has a fixed size,  tweak this to where the text is visible from the current camera angle and the map name is fully visible on the hologram (keep this in a range 200 - 800, default is 400).
* **start** : This denotes the start of the hologram animation, the hologram is not visible before this time and will start its animation at this point. **The meaning of this value is not seconds but rather a percentage of total length** (range 1 - 100). For example an animation with `length` of 20, with a `hologram.start` of `80` means the hologram animation will start at 16 seconds.
* **pos** : This denotes the position of the hologram in the world.
* **Rotation (Pick one)**
* * **rot** : This denotes an actual rotation of the hologram, refer to `from.rot`.
* * **align** : This is a rotation that will align with the camera, depending on its axis. A list of axes are: `billboard_x`, `billboard_y`, `billboard_both`