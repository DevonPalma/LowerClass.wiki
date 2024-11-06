# Creating a class
```lua
-- Base class creation
local Animal = LowerClass("Animal")

-- Adding functions
function Animal:__init(sound)
  self.sound = sound
end

function Animal:makeSound()
  print("Animal goes '" .. self.sound .. "'")
end

-- Creating an object
dog = Animal:new("Bark!")
dog:makeSound()
```

# Inheritance
```lua
-- Single Inheritance
local Dog = LowerClass("Dog", Animal)

-- Multi Inheritance
local FurBaby = LowerClass("FurBaby")
local Dog = LowerClass("Dog", Animal, FurBaby)

-- "Super" does not exist in LowerClass, here is how you would imitate it though:
function Dog:__init()
  Animal.__init(self, "Bark!")
end
```

### - is() - Checks if an object/class inherits a class
```lua

local Dog = LowerClass("Dog", Animal)

print(Dog:is(Animal)) -- True
print(Animal:is(Dog)) -- False

local myDog = Dog()
print(myDog:is(Animal)) -- true
```



# Custom type function
```lua
function type(obj)
  if type(obj) ~= "table" then
    return type(obj)
  end

  -- For an instance, obj.class is a pointer to it's class.
  if obj.class then
    return obj.class.name
  end

  -- For a class, the class name is stored under `class.name`.
  if obj.name then
    return "Class"
  end

  return "table"
end
```

# Note on "Static"
Unlike MiddleClass, LowerClass does not support the idea of "static" methods. Simply put when you define a function for a class, it is immediately accessible by both the class, inheriting classes, and any objects inheriting this class.


```lua
local Dog = LowerClass("Dog")

function Dog:walk()
  if type(self) == "Dog" then
    print("An instance of Dog is walking!")
  else
    print("The class 'Dog' has called walk')
  end
end

Dog:walk() -- The class 'Dog' has called walk
Dog.walk() -- The class 'Dog' has called walk

local myDog = Dog:new()
myDog.walk() -- The class 'Dog' has called walk
myDog:walk() -- An instance of Dog is walking!
```

# Mixins
Mixins are simply tables that will have all their functions added to an object.

```lua
-- Simple mixin declaration
local WalkMixin = {
  walk = function(self)
    print("This object is walking")
  end
}

-- Adding the mixin
local Dog = LowerClass("Dog", WalkMixin)

-- Using the mixin
Dog:walk()
-- or
local myDog = Dog()
myDog:walk()
```

### Functional Mixins
```lua
-- Mixins can be a function, the only arg passed to them will be the object mixing in. 
-- The return value does have to be a proper table mixin though.

local function WalkMixin(cls)
  if cls.name == "Dog" then
    return {
      walk = function()
        print("A dog is walking")
      end
    }
  else
    return {
      walk = function()
        print("Something is walking")
      end
    }
  end
end

local Dog = LowerClass("Dog", WalkMixin)
```

# Include
Include is the foundation for Mixins and Inheritance

For example: when you call LowerClass(<name>, ...), all args outside of name are simply passed to Include.

```lua
-- Class Include() can include both other classes and "mixins"
local FourLegged = LowerClass("FourLegged")
Dog:include(FourLegged)

local WalkMixin = {
  walk = function(self)
    print("I am walking!")
  end
}
Dog:include(WalkMixin)

-- Object Include() can only include "mixins"
local myDog = Dog()
myDog:include(WalkMixin)
```

