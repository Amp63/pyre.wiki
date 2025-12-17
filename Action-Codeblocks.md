## Player Action

`player_action([action_name], (args...), (target), (tags))`

Example:
```py
# Gives the player a Diamond Pickaxe when they join the plot
from dfpyre import *

player_event('Join', [
    player_action('GiveItems', Item('diamond_pickaxe'))
])
```


## Entity Action

`entity_action([action_name], (args...), (target), (tags))`

Example:
```py
# Heals an entity for 20 HP whenever it takes damage
from dfpyre import *

entity_event('EntityDmg', [
    entity_action('Heal', 20)
])
```


## Game Action

`game_action([action_name], (args...), (tags))`

Example:
```py
# Spawns a sheep whenever a player joins the plot
from dfpyre import *

player_event('Join', [
    game_action('SpawnMob', Item('sheep_spawn_egg'), Location(10.5, 50.5, 10.5))
])
```


## Set Variable

`set_variable([action_name], (args...), (tags))`

Example:
```py
# Sets the variable `max` to either `a` or `b` depending on which is larger
from dfpyre import *

function('GetMax', [
    set_variable('MaxNumber', Variable('max'), Variable('a'), Variable('b'))
])
```


## Select Object

`select_object([action_name], (args...), (tags), (sub_action), (inverted))`

Example:
```py
# Selects all players that do not have a diamond, then gives one to them
from dfpyre import *

function('CheckDiamond', [
    select_object('PlayersCond', Item('diamond'), sub_action='HasItem', inverted=True),
    player_action('GiveItems', Item('diamond'))
])
```


## Control

`control([action_name], (args...), (tags))`

```py
# Sends a message to the player, then plays a sound 1 second later
from dfpyre import *

player_event('Join', [
    player_action('SendMessage', Text('Hello!')),
    control('Wait', 20),
    player_action('PlaySound', Sound('Harp', 1.0, 2.0))
])

```