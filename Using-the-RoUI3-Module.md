# Introduction
The RoUI3 animation module provides users the ability to manipulate the animations they export directly from the RoUI3 plugin. It has an extensive feature list and is extremely user-friendly. This page will run you through the steps needed to start using the module and playing your animations.

# Playing an Animation
## 1. Downloading the module
The RoUI3 plugin itself comes with a button you can find on the toolbar used to download the module's latest version directly from GitHub. This will place it into whatever directory you have selected in the Roblox explorer.

## 2. Creating your controller & loading an animation
Once you have the module downloaded you'll need to `require()` it like any other module. The first step in using your RoUI3 animations is to create an animation controller. The controller will act as a sort of "container" or "group" for your animations.

```lua
local RoUI3 = require(script.RoUI3)

local controller = RoUI3.new() -- Here we create a new controller
```

Let's load an animation into the controller. To do this we use the controller's `:LoadAnimation()` method. The method takes two parameters: the animation RoUI3 generated when you exported it and the target instance the animation should be played on.

```lua
-- We first pass in the RoUI3 animation then the frame we'll be animating
local myAnimation = controller:LoadAnimation(script.MyAnimation, script.Parent.Frame)
```

Great now our animation is loaded into the controller and ready to be used.

## 3. Playing an animation
You'll notice that when we called `:LoadAnimation()` the method returned an animation we can use and we stored it in the `myAnimation` variable. This animation has a lot of useful methods we can call. The most basic one and the one you'll call most often is simply `:Play()`.

```lua
myAnimation:Play() -- Plays our animation
```

The `:Play()` method will not yield the current thread. If you would like to yield until the animation completes after playing you can call the `:Wait()` method. The `:Play()` method accepts an optional parameter: a list of options. In the following example we pass the options list and set `TimeScale` to `0.5` which completes the animation in half the time meaning its speed is doubled when played.

```lua
myAnimation:Play({
    TimeScale = 0.5
})
```

# More About Animations
## Pausing an animation
If you're currently playing an animation and want to pause it for whatever reason you can call the `:Pause()` method. This will pause the animation and it can be resumed by calling `:Play()` again. In the following example we play the animation then 2 seconds later pause it and then 1 second later resume it.
```lua
myAnimation:Play() -- Plays the animation
task.wait(2)
myAnimation:Pause() -- Pauses the animation
task.wait(1)
myAnimation:Play() -- Resumes the animation
```

## Finishing an animation
If you would like to skip an actively playing animation to the end you can use the `:Finish()` method. This will cancel the animation then instantly skip to its end.

## Cancelling an animation
If for some reason you want to cancel an animation while it is playing you can call `:Cancel()`. It's worth noting this method doesn't reset the position of the instance being animated it simply cancels the current animation and resets its internal state. Calling `:Play()` again on the animation will resume as if the animation hadn't been played before but the animation will begin from wherever the instance was when it was cancelled.

## Playing all animations in a controller
If you have many animations in a controller that you would like to be play in parallel to each other you don't have to individually call `:Play()` on each animation. Controllers have a useful method built-in called `:PlayAll(options: AnimationOptions?)` that will play all animations loaded into that controller. It's worth noting that the options passed are passed to all the animations played.