> [!CAUTION]
> <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Battlefield6/API/wiki/Assets/Dark/Icons/Experimental.png#gh-dark-mode-only"><img alt="" valign="middle" title="" src="https://github.com/Battlefield6/API/wiki/Assets/Light/Icons/Experimental.png"></picture> This is **Experimental**!

> [!IMPORTANT]
> This Backend requires following **Account-Status**:
> <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Battlefield6/API/wiki/Assets/Dark/Icons/VIP.png#gh-dark-mode-only"><img alt="" valign="middle" title="VIP" src="https://github.com/Battlefield6/API/wiki/Assets/Light/Icons/VIP.png"></picture>

<details><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Battlefield6/API/wiki/Assets/Dark/Icons/Experimental.png#gh-dark-mode-only"><img alt="" valign="middle" title="" src="https://github.com/Battlefield6/API/wiki/Assets/Light/Icons/Experimental.png"></picture><summary>List all available mods by given PlayElement id.<pre lang="typescript">list(playElementId): ListModDataVersionsResponse | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>playElementId</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;ListModDataVersionsResponse | null&gt;</pre>

-----

</details><details><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Battlefield6/API/wiki/Assets/Dark/Icons/Experimental.png#gh-dark-mode-only"><img alt="" valign="middle" title="" src="https://github.com/Battlefield6/API/wiki/Assets/Light/Icons/Experimental.png"></picture><summary>Create a new mod version for given PlayElement id.<pre lang="typescript">create(playElementId): CreateModDataVersionResponse | null</pre></summary>

###### Parameters

<table><thead><tr><th width="500px">Name</th><th width="500px">Type</th><th width="500px">Description</th></tr></thead><tbody><tr width="600px"><tr><td valign="top"><b>playElementId</b></td><td valign="top"><pre copy="false" lang="typescript">string</pre></td><td valign="top"></td></tr></tr></tbody></table>

###### Returns

<pre lang="typescript">Promise&lt;CreateModDataVersionResponse | null&gt;</pre>

-----

</details>