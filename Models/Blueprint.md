Represents the basic information (blueprints) of the entire game, the possible settings, and the predefined and configured options.

## Methods

<details><summary>Returns the ID of the blueprint.<pre lang="typescript">getId(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary>Set the ID of the blueprint.<pre lang="typescript">setId(id): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>id</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top">The ID of the blueprint.</td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the version (`SHA-256` commit version) of the blueprint.<pre lang="typescript">getVersion(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary>Set the version of the blueprint.<pre lang="typescript">setVersion(commit): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>commit</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top">The version (`SHA-256` commit version) of the blueprint.</td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the name of the blueprint.<pre lang="typescript">getName(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary>Set the name of the blueprint.<pre lang="typescript">setName(name): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>name</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top">The name of the blueprint.</td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the list of available thumbnails.<pre lang="typescript">getThumbnails(): string[]</pre></summary>

###### Returns

<pre lang="typescript">string[]</pre>

-----

</details><details><summary>Sets the list of available thumbnails.<pre lang="typescript">setThumbnails(thumbnails): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>thumbnails</b></td><td valign="top"><pre copy="false" lang="typescript">string[]</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary>Get a stored thumbnail by index.<pre lang="typescript">getThumbnail(index): string</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>index</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary>Adds a new thumbnail to the list of available thumbnails.<pre lang="typescript">addThumbnail(url): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>url</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top">The URL of the thumbnail to add.</td></tr></tr></tbody></table>

-----

</details><details><summary>Deletes an assigned thumbnail.<pre lang="typescript">removeThumbnail(index): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>index</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top">The index of the thumbnail to delete.</td></tr></tr></tbody></table>

-----

</details><details><summary>Returns all tags.<pre lang="typescript">getTags(): Tag[]</pre></summary>

###### Returns

<pre lang="typescript">Tag[]</pre>

-----

</details><details><summary>Sets the tags.<pre lang="typescript">setTags(tags): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>tags</b></td><td valign="top"><pre copy="false" lang="typescript">Tag[]</pre></td><td valign="top">Array of tags</td></tr></tr></tbody></table>

-----

</details><details><summary>Adds a tag to the list of tags.<pre lang="typescript">addTag(tag): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>tag</b></td><td valign="top"><pre copy="false" lang="typescript">Tag</pre></td><td valign="top">The tag to add</td></tr></tr></tbody></table>

-----

</details><details><summary>Removes a tag from the list of tags.<pre lang="typescript">removeTag(index): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>index</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top">The index of the tag to remove</td></tr></tr></tbody></table>

-----

</details><details><summary>Returns all unique categories from all settings/options.<pre lang="typescript">getCategories(): string[]</pre></summary>

###### Returns

<pre lang="typescript">string[]</pre>

-----

</details><details><summary>Returns all options, optionally filtered by category.<pre lang="typescript">getOptions(category?): Option[]</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>category</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">string | undefined</pre></td><td valign="top">Optional category name to filter by. If not provided, returns all options.</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Option[]</pre>

-----

</details><details><summary>Checks if a specific category exists in any of the options.<pre lang="typescript">hasCategory(category): boolean</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>category</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top">The category name to check</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">boolean</pre>

-----

</details><details><summary>Converts the received JSON data into a Blueprint object.<pre lang="typescript">fromJSON(json): Blueprint</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>json</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top">The JSON data to convert.</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Blueprint</pre>

-----

</details><details><summary>Converts the blueprint object to valid JSON data.<pre lang="typescript">toJSON(): any</pre></summary>

###### Returns

<pre lang="typescript">any</pre>

-----

</details>