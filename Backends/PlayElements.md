<details><summary><pre lang="typescript">list(publishStates?, includeDenied?): PlayElement[] | null</pre></summary>

**Parameters:**

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td>**publishStates** *(optional)*</td><td><pre copy="false" lang="typescript">PublishState[]</pre></td><td> (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`)</td></tr><tr><td>**includeDenied** *(optional)*</td><td><pre copy="false" lang="typescript">boolean</pre></td><td> (default: `false`)</td></tr></tr></tbody></table>

**Returns:**

<pre lang="typescript">Promise&lt;PlayElement[] | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</pre></summary>

**Parameters:**

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td>**publishStates** *(optional)*</td><td><pre copy="false" lang="typescript">PublishState[]</pre></td><td> (default: `[]`)</td></tr><tr><td>**includeDenied** *(optional)*</td><td><pre copy="false" lang="typescript">boolean</pre></td><td> (default: `false`)</td></tr></tr></tbody></table>

**Returns:**

<pre lang="typescript">Promise&lt;GetOwnedPlayElementsResponseV2 | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">delete(playElementId): DeletePlayElementResponse | null</pre></summary>

**Parameters:**

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td>**playElementId**</td><td><pre copy="false" lang="typescript">string | PlayElement</pre></td><td></td></tr></tr></tbody></table>

**Returns:**

<pre lang="typescript">Promise&lt;DeletePlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">create(data): PlayElementResponse | null</pre></summary>

**Parameters:**

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td>**data**</td><td><pre copy="false" lang="typescript">any</pre></td><td></td></tr></tr></tbody></table>

**Returns:**

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">update(playElement): PlayElementResponse | null</pre></summary>

**Parameters:**

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td>**playElement**</td><td><pre copy="false" lang="typescript">PlayElement</pre></td><td></td></tr></tr></tbody></table>

**Returns:**

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">get(id, includeDenied?): PlayElement | null</pre></summary>

**Parameters:**

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td>**id**</td><td><pre copy="false" lang="typescript">string</pre></td><td></td></tr><tr><td>**includeDenied** *(optional)*</td><td><pre copy="false" lang="typescript">boolean</pre></td><td> (default: `false`)</td></tr></tr></tbody></table>

**Returns:**

<pre lang="typescript">Promise&lt;PlayElement | null&gt;</pre>

-----

</details>