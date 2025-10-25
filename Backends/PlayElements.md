<details><summary><pre lang="typescript"><code>list(publishStates?, includeDenied?): PlayElement[] | null</code></pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement[] | null>`

-----

</details><details><summary><pre lang="typescript"><code>listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</code></pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<GetOwnedPlayElementsResponseV2 | null>`

-----

</details><details><summary><pre lang="typescript"><code>delete(playElementId): DeletePlayElementResponse | null</code></pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | `string | PlayElement` |  |


**Returns:** `Promise<DeletePlayElementResponse | null>`

-----

</details><details><summary><pre lang="typescript"><code>create(data): PlayElementResponse | null</code></pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **data** | `any` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary><pre lang="typescript"><code>update(playElement): PlayElementResponse | null</code></pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElement** | `PlayElement` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary><pre lang="typescript"><code>get(id, includeDenied?): PlayElement | null</code></pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **id** | `string` |  |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement | null>`

-----

</details>