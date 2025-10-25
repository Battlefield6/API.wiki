<details><summary>`list(publishStates?, includeDenied?): PlayElement[] | null`</summary>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement[] | null>`

-----

</details><details><summary>`listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null`</summary>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<GetOwnedPlayElementsResponseV2 | null>`

-----

</details><details><summary>`delete(playElementId): DeletePlayElementResponse | null`</summary>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | `string | PlayElement` |  |


**Returns:** `Promise<DeletePlayElementResponse | null>`

-----

</details><details><summary>`create(data): PlayElementResponse | null`</summary>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **data** | `any` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary>`update(playElement): PlayElementResponse | null`</summary>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElement** | `PlayElement` |  |


**Returns:** `Promise<PlayElementResponse | null>`

-----

</details><details><summary>`get(id, includeDenied?): PlayElement | null`</summary>



**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **id** | `string` |  |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:** `Promise<PlayElement | null>`

-----

</details>