<details><summary><pre lang="typescript">list(publishStates?, includeDenied?): PlayElement[] | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>publishStates</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">PublishState[]</pre></td><td valign="top"> (default: <code>[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]</code>)</td></tr><tr><td valign="top"><b>includeDenied</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">boolean</pre></td><td valign="top"> (default: <code>false</code>)</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;PlayElement[] | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>publishStates</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">PublishState[]</pre></td><td valign="top"> (default: <code>[]</code>)</td></tr><tr><td valign="top"><b>includeDenied</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">boolean</pre></td><td valign="top"> (default: <code>false</code>)</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;GetOwnedPlayElementsResponseV2 | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">delete(playElementId): DeletePlayElementResponse | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>playElementId</b></td><td valign="top"><pre copy="false" lang="typescript">string | PlayElement</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;DeletePlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">create(data): PlayElementResponse | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>data</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">update(playElement): PlayElementResponse | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>playElement</b></td><td valign="top"><pre copy="false" lang="typescript">PlayElement</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">get(id, includeDenied?): PlayElement | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>id</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr><tr><td valign="top"><b>includeDenied</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">boolean</pre></td><td valign="top"> (default: <code>false</code>)</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;PlayElement | null&gt;</pre>

-----

</details>