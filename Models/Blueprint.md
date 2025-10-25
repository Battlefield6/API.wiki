Represents the basic information (blueprints) of the entire game, the possible settings, and the predefined and configured options.

## Methods

<details><summary><pre lang="typescript">getId(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary><pre lang="typescript">setId(id): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>id</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary><pre lang="typescript">getVersion(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary><pre lang="typescript">setVersion(commit): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>commit</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary><pre lang="typescript">getName(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary><pre lang="typescript">setName(name): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>name</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary><pre lang="typescript">getThumbnails(): string[]</pre></summary>

###### Returns

<pre lang="typescript">string[]</pre>

-----

</details><details><summary><pre lang="typescript">setThumbnails(thumbnails): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>thumbnails</b></td><td valign="top"><pre copy="false" lang="typescript">string[]</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary><pre lang="typescript">getThumbnail(index): string</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>index</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary><pre lang="typescript">addThumbnail(url): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>url</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary><pre lang="typescript">removeThumbnail(index): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>index</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary><pre lang="typescript">fromJSON(print): Blueprint</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>print</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Blueprint</pre>

-----

</details><details><summary><pre lang="typescript">toJSON(): any</pre></summary>

###### Returns

<pre lang="typescript">any</pre>

-----

</details>