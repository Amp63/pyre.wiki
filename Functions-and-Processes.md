## Creating Functions and Processes

To create a function or process, start the template with `function` or `process`:

```py
# Function that gives a player 64 golden apples
from dfpyre import *

function('giveApples', codeblocks=[
    player_action('GiveItems', Item('golden_apple', 64))
])
```

## Calling Functions and Processes

To call a function or process, use the `call_function` or `start_process` functions with the name of the function or process:

```py
from dfpyre import *

player_event('Join', [
    call_function('giveApples'),
    start_process('playerLoop')
])
```