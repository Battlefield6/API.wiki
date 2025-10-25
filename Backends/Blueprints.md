<details><summary>`list(): Blueprint[] | null`</summary>

> List all available blueprints.



**Returns:** `Promise<Blueprint[] | null>`

---

**Example:**

```typescript
import { Blueprints } from 'battlefield6-api';

const blueprints = await Blueprints.list();

console.log('Blueprints:', blueprints);
```


-----

</details><details><summary>`get(ids): Blueprint[] | null`</summary>

> Get all blueprints by given id's.



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **ids** | `BlueprintId[]` | Array of blueprint ids. |


**Returns:** `Promise<Blueprint[] | null>`

---

**Example:**

```typescript
import { Blueprints } from 'battlefield6-api';

const blueprints = await Blueprints.get([{
    id:         '1234567890',
    version:    'abcdefghijklmnopqrstuvwxyz'
}]);

console.log('Blueprints:', blueprints);
```


-----

</details>