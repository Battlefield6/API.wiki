<details><summary><pre lang="typescript">list(publishStates?, includeDenied?): PlayElement[] | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElement[] | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | `PublishState[]` |  (default: `[]`) |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:**

<pre lang="typescript">Promise&lt;GetOwnedPlayElementsResponseV2 | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">delete(playElementId): DeletePlayElementResponse | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | `string | PlayElement` |  |


**Returns:**

<pre lang="typescript">Promise&lt;DeletePlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">create(data): PlayElementResponse | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **data** | `any` |  |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">update(playElement): PlayElementResponse | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **playElement** | `PlayElement` |  |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">get(id, includeDenied?): PlayElement | null</pre></summary>

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| **id** | `string` |  |
| **includeDenied** *(optional)* | `boolean` |  (default: `false`) |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElement | null&gt;</pre>

-----

</details>