# Linux hints

## Sublime cursor movement on alt + home row

```javascript
[
    { "keys": ["alt+n"      ], "command": "move", "args": {"by": "characters", "forward": false} },
    { "keys": ["alt+e"      ], "command": "move", "args": {"by": "lines"     , "forward": true } },
    { "keys": ["alt+o"      ], "command": "move", "args": {"by": "lines"     , "forward": false} },
    { "keys": ["alt+i"      ], "command": "move", "args": {"by": "characters", "forward": true } }
]
```