## Logging

There is a centralised logging system, which can be used by requiring the **core/logging** module from the repo.
```
var log = require('../../core/logging')('qotd')
```

To use it
```
log.info('User started game.')
```