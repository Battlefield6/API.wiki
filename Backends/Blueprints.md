<details><summary>List all available blueprints.<pre lang="typescript">list(): Blueprint[] | null</pre></summary>

**Returns:**

<pre lang="typescript">Promise&lt;Blueprint[] | null&gt;</pre>

---

**Example:**

```typescript copy
import { Blueprints } from 'battlefield6-api';

const blueprints = await Blueprints.list();

console.log('Blueprints:', blueprints);
```


-----

</details><details><summary>Get all blueprints by given id's.<pre lang="typescript">get(ids): Blueprint[] | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **ids** | <pre copy="false" lang="typescript">BlueprintId[]</pre> | Array of blueprint ids. |


**Returns:**

<pre lang="typescript">Promise&lt;Blueprint[] | null&gt;</pre>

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