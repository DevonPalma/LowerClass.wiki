## Simple Builder Pattern

The builder pattern is a pretty neat concept, and originally, I tried making a rather convoluted mixin but quickly realized it was unnecessary, here is how to make it easily without any Mixins.

```lua
local MyBuilderClass = LowerClass("MyBuilderClass")

function MyBuilderClass:position(x, y)
  self.x = x
  self.y = y
  return self
end

local myObj = MyBuilderClass:new()
  :position(5, 10)

print(myObj.x, myObj.y) -- 5   10
```

Similarly, you can set it up like so, which is closer to how a class will behave.
```lua
local MyBuilderClass = LowerClass("MyBuilderClass")

function MyBuilderClass:position(x, y)
  self.position = {x = x, y = y}
  return self
end

local myObj = MyBuilderClass:new()
  :position(5, 10)

print(myObj.position.x, myObj.position.y) -- 5   10
```

The primary problem here is 



## [ReInitMixin.lua](https://github.com/DevonPalma/LowerClass/blob/main/mixins/ReInitMixin.lua)

In the majority of cases, the above builder will do all you need, but in my usage, I found occasionally it wasn't enough for my specific needs. Hence the ReInit mixin was developed. The primary benefit of having the ReInit mixin is allowing you to setup variables in your init function so they exist, and you don't need to have a nil checker.

```lua
--- Set up the class that will be using ReInitMixin
local BuildableClass = LowerClass("BuildableClass", ReInitMixin)
function BuildableClass:__init(x, y)
    self.x = x
    self.y = y
end

--- Set up the class that will utilize the mixin class
local MainClass = LowerClass("MainClass")
function MainClass:__init()
    self.vector = BuildableClass:new(0, 0)
end

--- The powah:
local myObj = MainClass:new()
    :vector(3, 3)           -- Using the ReInit as a builder
print(myObj.vector.x, myObj.vector.y) -- 3, 3

myObj:vector(5, 4)
print(myObj.vector.x, myObj.vector.y) -- 5, 4
```