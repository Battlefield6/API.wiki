<details><summary>Tips for collapsed sections</summary>## `list(publishStates?, includeDenied?): PlayElement[] | null`



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement[] | null>`

-----

</details><details><summary>Tips for collapsed sections</summary>## `listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null`



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<GetOwnedPlayElementsResponseV2 | null>`

-----

</details><details><summary>Tips for collapsed sections</summary>## `delete(playElementId): DeletePlayElementResponse | null`



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | `string | PlayElement` |  |


**Returns:** `Promise<DeletePlayElementResponse | null>`

-----

</details><details><summary>Tips for collapsed sections</summary>## `create(data): PlayElementResponse | null`



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **data** | `any` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary>Tips for collapsed sections</summary>## `update(playElement): PlayElementResponse | null`



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElement** | `PlayElement` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary>Tips for collapsed sections</summary>## `get(id, includeDenied?): PlayElement | null`



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **id** | `string` |  |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement | null>`

-----

</details>