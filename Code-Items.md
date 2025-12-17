This page contains documentation for all code items.

### Text

Represents a DiamondFire text item:

```py
Text('hello %default.')
```

If a regular string is passed to a method as a chest parameter, it will automatically be converted to a text object:

```py
# These do the same thing:
player_action('SendMessage', Text('%default joined.'))
player_action('SendMessage', '%default joined.')
```

### Number

Alias: `Num`

Represents a DiamondFire number item:

```py
Number(5)
Number(3.14)
```

If a regular integer or float is passed to a method as a chest parameter, it will automatically be converted to a num object:

```py
# These do the same thing:
set_variable('=', Variable('number'), Number(10))
set_variable('=', Variable('number'), 10)
```

### Variable

Alias: `Var`

Represents a DiamondFire variable item:

```py
Variable('num')
Variable('text1')
```

You can set variable values by using the `set_variable` method:

```py
set_variable('=', Variable('num'), 12)  # sets 'num' to 12
set_variable('x', Variable('doubled'), Variable('num'), 2)  # sets 'doubled' to 24
```

You can set the scope of the variable using the `scope` argument:

```py
set_variable('=', Variable('num1', scope='unsaved'), 12)  # `unsaved` is the same as a game variable.
set_variable('=', Variable('num2', scope='saved'), 12)
set_variable('=', Variable('num3', scope='local'), 12)
```

### Location

Alias: `Loc`

Represents a DiamondFire location item:

```py
Location(x=25.5, y=50, z=25.5, pitch=0, yaw=-90)
```

Example:

```py
# Teleport player on join
from dfpyre import *

player_event('Join', [
  player_action('Teleport', Location(10, 50, 10))
])
```

### Item

Represents a minecraft item:

```py
Item('stick', count=5)
Item('stone', 64)
```

To add extra data to an item, you can use any methods from the [mcitemlib](https://github.com/Amp63/mcitemlib) library

### Sound

Alias: `Snd`

Represents a DiamondFire sound item:

```py
Sound('Wood Break', pitch=1.5, vol=2.0)
```

Example:

```py
# Plays 'Grass Place' sound on join
from dfpyre import *

player_event('Join', [
  player_action('PlaySound', Sound('Grass Place'))
])
```

### Particle

Represents a DiamondFire particle item:

```py
Particle({'particle':'Cloud','cluster':{'amount':1,'horizontal':0.0,'vertical':0.0},'data':{'x':1.0,'y':0.0,'z':0.0,'motionVariation':100}})
```

Example:

```py
# Plays a white cloud particle effect at 5, 50, 5
from dfpyre import *

part = Particle({'particle':'Cloud','cluster':{'amount':1,'horizontal':0.0,'vertical':0.0},'data':{'x':1.0,'y':0.0,'z':0.0,'motionVariation':100}})
player_event('Join', [
  player_action('Particle', part, Location(5, 50, 5))
])
```

Currently, the particle object does not support colors.

### Potion

Alias: `Pot`

Represents a DiamondFire potion item:

```py
# Gives speed 1 for 1 minute
Potion('Speed', dur=1200, amp=0)
```

Example:

```py
# Gives the player infinite saturation 10
from dfpyre import *

player_event('Join', [
  player_action('GivePotion', Potion('Saturation', amp=10))
])
```

### Game Value

Represents a DiamondFire game value item:

```py
GameValue('Player Count')
GameValue('Location' target='Selection')
```

Example:

```py
# Function that prints player count and CPU usage
from dfpyre import *

function('printData', [
  player_action('SendMessage', GameValue('Player Count'), GameValue('CPU Usage'))
])
```

### Vector

Alias: `Vec`

Represents a DiamondFire vector item:

```py
Vector(x=1.1, y=0.0, z=0.5)
```

Example:

```py
# Sets the player's x velocity to 1.0 on join
from dfpyre import *

player_event('Join', [
  player_action('SetVelocity', Vector(x=1.0, y=0.0, z=0.0))
])
```

### Parameter

Represents a DiamondFire parameter item:

```py
Parameter('text', ParameterType.STRING)
```

Example:

```py
# Builds a function that says "Hello, [name]" where `name` is the inputted parameter.
from dfpyre import *

name_parameter = parameter('name', ParameterType.TEXT)
function('SayHi', name_parameter, codeblocks=[
  player_action('SendMessage', 'Hello, ', Variable('name', 'line'))
])
```