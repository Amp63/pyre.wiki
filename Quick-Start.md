To get started with pyre, install the module with pip:

```sh
pip install dfpyre
```

I also highly recommend you install CodeClient and enable `CodeClient API` in its General config tab. This will allow you to quickly send your templates to DiamondFire. [You can download it here on Modrinth.](https://modrinth.com/mod/codeclient)

## Template Layout

To create a template, use the `player_event`, `entity_event`, `function`, or `process` functions to start a template. From there, you can use the `codeblocks` parameter to add codeblocks to the template.

```py
from dfpyre import *

player_event('Join', codeblocks=[
    player_action('SendMessage', Text('%default has joined!'), target=Target.ALL_PLAYERS),
    player_action('GiveItems', Item('diamond_sword'), Item('steak', 10))
])
```

## Building Templates

If you've installed CodeClient, use the `build_and_send` method to build the template and send it to DiamondFire.

```py
from dfpyre import *

player_event('Join', codeblocks=[
    player_action('SendMessage', Text('%default has joined!'), target=Target.ALL_PLAYERS),
    player_action('GiveItems', Item('diamond_sword'), Item('steak', 10))
]).build_and_send()
```

Remember to put commas between each function call in `codeblocks`.