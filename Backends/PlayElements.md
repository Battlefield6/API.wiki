<details><summary><pre lang="typescript">list(publishStates?, includeDenied?): PlayElement[] | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | <pre copy="false" lang="typescript">PublishState[]</pre> |  (default: `[ PublishState.ARCHIVED, PublishState.DRAFT, PublishState.PUBLISHED ]`) |
| **includeDenied** *(optional)* | <pre copy="false" lang="typescript">boolean</pre> |  (default: `false`) |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElement[] | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">listV2(publishStates?, includeDenied?): GetOwnedPlayElementsResponseV2 | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **publishStates** *(optional)* | <pre copy="false" lang="typescript">PublishState[]</pre> |  (default: `[]`) |
| **includeDenied** *(optional)* | <pre copy="false" lang="typescript">boolean</pre> |  (default: `false`) |


**Returns:**

<pre lang="typescript">Promise&lt;GetOwnedPlayElementsResponseV2 | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">delete(playElementId): DeletePlayElementResponse | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **playElementId** | <pre copy="false" lang="typescript">string | PlayElement</pre> |  |


**Returns:**

<pre lang="typescript">Promise&lt;DeletePlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">create(data): PlayElementResponse | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **data** | <pre copy="false" lang="typescript">any</pre> |  |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">update(playElement): PlayElementResponse | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **playElement** | <pre copy="false" lang="typescript">PlayElement</pre> |  |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElementResponse | null&gt;</pre>

-----

</details><details><summary><pre lang="typescript">get(id, includeDenied?): PlayElement | null</pre></summary>

**Parameters:**

<table>  <thead>    <tr>      <th width="500px">Name</th>
      <th width="500px">Type</th>
      <th width="500px">Description</th>
    </tr>  </thead>  <tbody>  <tr width="600px"">      <td>


</td>
<td>


</td>
</tr>

  </tbody>
</table>

| Name | Type | Description |
|------|------|-------------|
| **id** | <pre copy="false" lang="typescript">string</pre> |  |
| **includeDenied** *(optional)* | <pre copy="false" lang="typescript">boolean</pre> |  (default: `false`) |


**Returns:**

<pre lang="typescript">Promise&lt;PlayElement | null&gt;</pre>

-----

</details>