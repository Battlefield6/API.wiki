<details><summary><code class="language-typescript">list(publishStates?, includeDenied?): PlayElement[] | null</code></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement[] | null>`

-----

</details><details><summary><code class="language-typescript">listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</code></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<GetOwnedPlayElementsResponseV2 | null>`

-----

</details><details><summary><code class="language-typescript">delete(playElementId): DeletePlayElementResponse | null</code></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | `string | PlayElement` |  |


**Returns:** `Promise<DeletePlayElementResponse | null>`

-----

</details><details><summary><code class="language-typescript">create(data): PlayElementResponse | null</code></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **data** | `any` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary><code class="language-typescript">update(playElement): PlayElementResponse | null</code></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElement** | `PlayElement` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary><code class="language-typescript">get(id, includeDenied?): PlayElement | null</code></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **id** | `string` |  |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement | null>`

-----

</details>