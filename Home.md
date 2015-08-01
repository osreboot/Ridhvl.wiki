# Ridhvl (Reboot's In-Depth High Velocity Library)
Welcome to Ridhvl. The goal of this library is to provide easily accessible shortcuts and templates designed to maximize game development speed. Geared towards jams, Ridhvl adds a series of optional utilities dedicated solely to getting line counts down. 

Ridhvl makes use of and thus depends on [Lwjgl 2](http://legacy.lwjgl.org/) and [slick-util](http://slick.ninjacave.com/).

<p align="center">
  <img src="https://www.dropbox.com/s/dwnrte0b9bpzqf5/Icon.png?raw=1" alt="Ridhvl Logo"/>
</p>

As stated above, everything in Ridhvl is optional. This wiki will be divided into multiple segments that describe each utility in depth and provide example code as well as usage conventions. At the end there will be additional examples that illustrate various combinations and functions of said utilities.

***

#### 1. HvlTimer
An abstract class that manages the timing of an update loop by providing a delta argument to account for frame lag/time since last update. Supports time dilation and keeps track of the total time since start.

#### 2. HvlTemplate
An abstract class that provides a framework for combining an HvlTimer instance with background functions and processes used by other Ridhvl utilities. The most basic framework for creating a complete game powered by Ridhvl.

#### 3. HvlPainter2D
An arrangement of various static shortcuts for drawing quads, lines and managing rotations.

#### 4. HvlContentLoader
An abstract class that manages the loading of a defined type of resource and the storage of those resources in an ArrayList. Includes presets for Audio, Textures and ArrayLists of Textures (for use in an animation).

#### 5. HvlInput
Manages user input (of any type; i.e. keyboard, gamepad, etc.) and the correlation of that input to in-game actions. Designed to be flexible in situations such as control re-binding.

#### 6. HvlFontPainter2D
#### 7. HvlTileMap & HvlCamera
#### 8. HvlMenu & HvlComponent
#### 9. HvlRenderFrame & HvlShader

***

## Helpful Pages
[Issue Conventions](https://github.com/osreboot/Ridhvl/wiki/Issue-Conventions)