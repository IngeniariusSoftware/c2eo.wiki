<table>
<tr>
<th>C</th>
<th>EO v1.</th>
<th>EO v2.</th>
<th>EO v3.</th>
</tr>
<tr>
<td><pre lang="c"><code>
int a[5];
int b[5] = { 1, 2, 3, 4, 5 };
int c[] = { 1, 2, 3, 4, 5 };
int d[5] = { 1, 2, 3 };
<code></pre></td>
<td><pre lang="java"><code>
arr 5 > a
arr 5 1 2 3 4 5 > b
arr 5 1 2 3 4 5 > c
arr 5 1 2 3 > d
<code></pre></td>
<td><pre lang="java"><code>
arr 5 0 0 0 0 0 > a
arr 5 1 2 3 4 5 > b
arr 5 1 2 3 4 5 > c
arr 5 1 2 3 0 0 > d
<code></pre></td>
<td><pre lang="java"\><code>
arr 5 > a
arr 5 > b
arr 5 > c
arr 5 > d
&nbsp;
seq > @
  b.write 1 2 3 4 5
  c.write 1 2 3 4 5
  d.write 1 2 3
<code></pre></td>
</tr>
</table>
