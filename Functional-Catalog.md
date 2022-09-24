The following function summary groups all functions into major categories.
Aside from the first group, **Query methods**, all functions exist as free
functions. Due to limitations in Go generics, only some functions are also
available as methods.

|Syntax guide|
|-|
|`term1,term2...` - one of|
|`[...]` - optional|
|`{...}` - non-optional (used for syntactic grouping)|
|`Ⓜ️` - implemented both as a free function and as a method of `Query[T]`|
|`⁺` - new capability, not ported from .Net|

<table>
<tbody>
<tr>
<td>
<h3>Query methods</h3>
<ul>
<li><code>Enumerator</code></li>
<li><code>OneShot</code></li>
</ul>
<h3>Construct</h3>
<ul>
<li><code>From[ByteReader,Channel,Map,RuneReader,[Scanner][String]]</code></li>
<li><code>Iota[1,2,3]` (equivalent to `Enumerable.Range`)</li>
<li><code>NewQuery</code></li>
<li><code>None</code></li>
<li><code>Pipe</code></li>
<li><code>Repeat[Forever⁺]</code></li>
</ul>
<h3>Convert to Go types</h3>
<ul>
<li><code>[Must]ToMap[KV⁺]</code></li>
<li><code>Ⓜ️ToSlice</code></li>
<li><code>ToString⁺</code></li>
</ul>
<h3>Aggregation</h3>
<ul>
<li><code>Ⓜ️Aggregate[Else⁺,Seed],Ⓜ️MustAggregate</code></li>
<li><code>Ⓜ️Count[Limit],Ⓜ️[Must]FastCount⁺</code></li>
<li><code>Max[By,Else⁺,OrNaN⁺],MustMax[By]</code></li>
<li><code>Min[By,Else⁺,OrNaN⁺],MustMin[By]</code></li>
</ul>
<h3>Math aggregation</h3>
<ul>
<li><code>Average[Else⁺,OrNaN⁺],MustAverage⁺</code></li>
<li><code>GeometricMean[Else,OrNaN]⁺,MustGeometricMean⁺</code></li>
<li><code>HarmonicMean[Else,OrNaN]⁺,MustHarmonicMean⁺</code></li>
<li><code>Product⁺</code></li>
<li><code>Sum</code></li>
</ul>
<h3>Element access</h3>
<ul>
<li><code>Ⓜ️ElementAt[Else],Ⓜ️MustElementAt</code></li>
<li><code>Ⓜ️First[Else],Ⓜ️MustFirst</code></li>
<li><code>Ⓜ️Last[Else],Ⓜ️MustLast</code></li>
</ul>
<h3>Predicate</h3>
<ul>
<li><code>Ⓜ️All</code></li>
<li><code>Ⓜ️Any</code></li>
<li><code>Contains</code></li>
<li><code>Ⓜ️Empty</code></li>
<li><code>Sequence{Equal,Greater⁺,Less⁺}</code></li>
<li><code>Longer⁺,Shorter⁺</code></li>
</ul>
<h3>Compose</h3>
<ul>
<li><code>Ⓜ️Append,Prepend</code></li>
<li><code>Ⓜ️Concat</code></li>
</ul>
</td>
<td>
<h3>Transform</h3>
<ul>
<li><code>Index[From]⁺</code></li>
<li><code>Select[Keys⁺,Many,Values⁺]</code></li>
<li><code>Unzip[KV]⁺</code></li>
<li><code>Zip[KV⁺]</code></li>
</ul>
<h3>Filter</h3>
<ul>
<li><code>Distinct[By]</code></li>
<li><code>Ⓜ️Every[From]⁺</code></li>
<li><code>OfType</code></li>
<li><code>Ⓜ️Sample[Seed]⁺</code></li>
<li><code>Ⓜ️Skip[Last,While]</code></li>
<li><code>Ⓜ️Take[Last,While]</code></li>
<li><code>Ⓜ️Where</code></li>
</ul>
<h3>Rearrange</h3>
<ul>
<li><code>Ⓜ️Reverse</code></li>
<li><code>Order[By,Comp][Desc]</code></li>
<li><code>Then[By,Comp][Desc]</code></li>
</ul>
<h3>Group and ungroup</h3>
<ul>
<li><code>Chunk[Slices]</code></li>
<li><code>Flatten[Slices]⁺</code></li>
<li><code>GroupBy[Select][Slices]</code></li>
<li><code>GroupJoin</code></li>
<li><code>SelectMany</code></li>
</ul>
<h3>Set and relational operations</h3>
<ul>
<li><code>Except[By]</code></li>
<li><code>Join</code></li>
<li><code>Intersect[By]</code></li>
<li><code>PowerSet⁺</code></li>
<li><code>Union</code></li>
</ul>
<h3>Helper functions for predicates, keys and transforms</h3>
<ul>
<li><code>False⁺,True⁺</code></li>
<li><code>Identity⁺</code></li>
<li><code>Less⁺,Greater⁺</code></li>
<li><code>{Longer,Shorter}{Slice,Map}⁺</code></li>
<li><code>Pointer⁺,Deref⁺</code></li>
<li><code>Zero⁺</code></li>
</ul>
<h3>Miscellaneous</h3>
<ul>
<li><code>Ⓜ️DefaultIfEmpty</code></li>
<li><code>Ⓜ️Memoize⁺</code></li>
<li><code>NewKV</code></li>
