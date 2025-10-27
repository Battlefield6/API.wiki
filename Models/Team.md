---

**Author:** Adrian Preuß

**Since:** 1.0.0

## Constructor

`new Team(teamId, capacity)`


###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>teamId</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top">The team ID. (default: <code>0</code>)</td></tr><tr><td valign="top"><b>capacity</b> <i>(optional)</i></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top">The team capacity. (default: <code>0</code>)</td></tr></tr></tbody></table>

## Methods

<details><summary>Gets the team ID.<pre lang="typescript">getId(): number</pre></summary>

###### Returns

<pre lang="typescript">number</pre>

-----

</details><details><summary>Sets the team ID.<pre lang="typescript">setId(teamId): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>teamId</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top">The team ID.</td></tr></tr></tbody></table>

-----

</details><details><summary>Gets the team capacity.<pre lang="typescript">getCapacity(): number</pre></summary>

###### Returns

<pre lang="typescript">number</pre>

-----

</details><details><summary>Sets the team capacity.<pre lang="typescript">setCapacity(capacity): void</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>capacity</b></td><td valign="top"><pre copy="false" lang="typescript">number</pre></td><td valign="top">The team capacity.</td></tr></tr></tbody></table>

-----

</details><details><summary>Populates the team from a JSON object.<pre lang="typescript">fromJSON(team): Team</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>team</b></td><td valign="top"><pre copy="false" lang="typescript">any</pre></td><td valign="top">The JSON object.</td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Team</pre>

-----

</details><details><summary>Converts the team to a JSON object.<pre lang="typescript">toJSON(): any</pre></summary>

###### Returns

<pre lang="typescript">any</pre>

-----

</details>