Represents an settings elemet.

## Methods

<details><summary>Returns the ID of the option.<pre lang="typescript">getId(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary>Set the ID of the option.<pre lang="typescript">setId(id): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>id</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top">The ID of the option.</td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the name of the option.<pre lang="typescript">getName(): string</pre></summary>

###### Returns

<pre lang="typescript">string</pre>

-----

</details><details><summary>Set the name of the option.<pre lang="typescript">setName(name): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>name</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the type of the option.<pre lang="typescript">getType(): OptionType</pre></summary>

###### Returns

<pre lang="typescript">OptionType</pre>

-----

</details><details><summary>Set the type of the option.<pre lang="typescript">setType(type): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>type</b></td><td valign="top"><pre copy="false" lang="typescript">OptionType</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the value of the option.<pre lang="typescript">getValue(): null</pre></summary>

###### Returns

<pre lang="typescript">null</pre>

-----

</details><details><summary>Set the value of the option.<pre lang="typescript">setValue(value): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>value</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary>Returns the default value of the option.<pre lang="typescript">getDefault(): null</pre></summary>

###### Returns

<pre lang="typescript">null</pre>

-----

</details><details><summary>Returns the categories of the option.<pre lang="typescript">getCategories(): string[]</pre></summary>

###### Returns

<pre lang="typescript">string[]</pre>

-----

</details><details><summary>Set the default value of the option.<pre lang="typescript">setDefault(value): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>value</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top"></td></tr></tr></tbody></table>

-----

</details><details><summary>Returns true if the option is a boolean.<pre lang="typescript">isBoolean(): boolean</pre></summary>

###### Returns

<pre lang="typescript">boolean</pre>

-----

</details><details><summary>Returns true if the option is a string.<pre lang="typescript">isString(): boolean</pre></summary>

###### Returns

<pre lang="typescript">boolean</pre>

-----

</details><details><summary>Returns true if the option is a float.<pre lang="typescript">isFloat(): boolean</pre></summary>

###### Returns

<pre lang="typescript">boolean</pre>

-----

</details><details><summary>Returns true if the option is an integer.<pre lang="typescript">isInt(): boolean</pre></summary>

###### Returns

<pre lang="typescript">boolean</pre>

-----

</details><details><summary>Converts the received JSON data into a Option object.<pre lang="typescript">fromJSON(json): Option</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>json</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Option</pre>

-----

</details><details><summary>Converts the options object to valid JSON data.<pre lang="typescript">toJSON(): any</pre></summary>

###### Returns

<pre lang="typescript">any</pre>

-----

</details>