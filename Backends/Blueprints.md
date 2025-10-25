<details><summary>List all available blueprints.<pre lang="typescript">list(): Blueprint[] | null</pre></summary><br /><p>List all available blueprints.</p>



**Returns:** `Promise<Blueprint[] | null>`

---

**Example:**

```typescript copy
import { Blueprints } from 'battlefield6-api';

const blueprints = await Blueprints.list();

console.log('Blueprints:', blueprints);
```


-----

</details><details><summary>Get all blueprints by given id's.<pre lang="typescript">get(ids): Blueprint[] | null</pre></summary><br /><p>Get all blueprints by given id's.</p>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **ids** | `BlueprintId[]` | Array of blueprint ids. |


**Returns:** `Promise<Blueprint[] | null>`

---

**Example:**

```typescript copy
import { Blueprints } from 'battlefield6-api';

const blueprints = await Blueprints.get([{
    id:         '1234567890',
    version:    'abcdefghijklmnopqrstuvwxyz'
}]);

console.log('Blueprints:', blueprints);
```


-----

</details>