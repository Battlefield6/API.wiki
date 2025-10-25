<details><summary style="list-style: none;"><pre lang="typescript">list(publishStates?, includeDenied?): PlayElement[] | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement[] | null>`

-----

</details><details><summary style="list-style: none;"><pre lang="typescript">listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<GetOwnedPlayElementsResponseV2 | null>`

-----

</details><details><summary style="list-style: none;"><pre lang="typescript">delete(playElementId): DeletePlayElementResponse | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | `string | PlayElement` |  |


**Returns:** `Promise<DeletePlayElementResponse | null>`

-----

</details><details><summary style="list-style: none;"><pre lang="typescript">create(data): PlayElementResponse | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **data** | `any` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary style="list-style: none;"><pre lang="typescript">update(playElement): PlayElementResponse | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElement** | `PlayElement` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary style="list-style: none;"><pre lang="typescript">get(id, includeDenied?): PlayElement | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **id** | `string` |  |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement | null>`

-----

</details>