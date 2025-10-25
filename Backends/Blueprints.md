<details><summary><code lang="typescript">list(): Blueprint[] | null</code></summary>

<p padding-top="20px">List all available blueprints.</p>



**Returns:** `Promise<Blueprint[] | null>`

---

**Example:**

```typescript
import { Blueprints } from 'battlefield6-api';

const blueprints = await Blueprints.list();

console.log('Blueprints:', blueprints);
```


-----

</details><details><summary><code lang="typescript">get(ids): Blueprint[] | null</code></summary>

<p padding-top="20px">Get all blueprints by given id's.</p>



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