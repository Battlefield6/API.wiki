Using the API is really easy, see for yourself:

## Import
First, you need to import the API into your project. You can do this either via TypeScript or via JavaScript or Node.js:

### Via modules `import`
```typescript
import {
    // Settings and other Stuff
    Configuration,

    // Usable backends
    PlayElements,
    Blueprints,

    // Models or Enums, if you need it
    Tag,
    Mod,
    PublishState
} from 'battlefield6-api';
```

### Via `require`
```typescript
const BF6 = require('battlefield6-api');

/*
    // Settings and other Stuff
    BF6.Configuration,

    // Usable backends
    BF6.PlayElements,
    BF6.Blueprints,

    // Models or Enums, if you need it
    BF6.Tag,
    BF6.Mod,
    BF6.PublishState
*/
```

## Configuration
To connect to the portal server, you need a **valid session**.

This must be set before the first operation is performed, otherwise you will get an `SessionException`:

> [!WARNING]
> **SessionException [Error]:** The request does not have valid authentication credentials for the operation.

```typescript
Configuration.setSession('web-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx');
```

You can catch some Exceptions (see [Status](Status) for more details) with an `try/catch`-Block:
```
try {
    // Load all PlayElements without having set before Configuration.setSession
    await PlayElements.list();
} catch(error: SessionException) {
    console.error('YOU ARE NOT LOGGED IN!');
}
```