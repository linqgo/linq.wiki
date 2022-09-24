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

#### Query methods

- `Enumerator`
- `OneShot`

#### Construct

- `From[ByteReader,Channel,Map,RuneReader,[Scanner][String]]`
- `Iota[1,2,3]` (equivalent to `Enumerable.Range`)
- `NewQuery`
- `None`
- `Pipe`
- `Repeat[Forever⁺]`

#### Convert to Go types

- `[Must]ToMap[KV⁺]`
- `Ⓜ️ToSlice`
- `ToString⁺`

#### Aggregation

- `Ⓜ️Aggregate[Else⁺,Seed],Ⓜ️MustAggregate`
- `Ⓜ️Count[Limit],Ⓜ️[Must]FastCount⁺`
- `Max[By,Else⁺,OrNaN⁺],MustMax[By]`
- `Min[By,Else⁺,OrNaN⁺],MustMin[By]`

#### Math aggregation

- `Average[Else⁺,OrNaN⁺],MustAverage⁺`
- `GeometricMean[Else,OrNaN]⁺,MustGeometricMean⁺`
- `HarmonicMean[Else,OrNaN]⁺,MustHarmonicMean⁺`
- `Product⁺`
- `Sum`

#### Element access

- `Ⓜ️ElementAt[Else],Ⓜ️MustElementAt`
- `Ⓜ️First[Else],Ⓜ️MustFirst`
- `Ⓜ️Last[Else],Ⓜ️MustLast`

#### Predicate

- `Ⓜ️All`
- `Ⓜ️Any`
- `Contains`
- `Ⓜ️Empty`
- `Sequence{Equal,Greater⁺,Less⁺}`
- `Longer⁺,Shorter⁺`

#### Compose

- `Ⓜ️Append,Prepend`
- `Ⓜ️Concat`

#### Transform

- `Index[From]⁺`
- `Select[Keys⁺,Many,Values⁺]`
- `Unzip[KV]⁺`
- `Zip[KV⁺]`

#### Filter

- `Distinct[By]`
- `Ⓜ️Every[From]⁺`
- `OfType`
- `Ⓜ️Sample[Seed]⁺`
- `Ⓜ️Skip[Last,While]`
- `Ⓜ️Take[Last,While]`
- `Ⓜ️Where`

#### Rearrange

- `Ⓜ️Reverse`
- `Order[By,Comp][Desc]`
- `Then[By,Comp][Desc]`

#### Group and ungroup

- `Chunk[Slices]`
- `Flatten[Slices]⁺`
- `GroupBy[Select][Slices]`
- `GroupJoin`
- `SelectMany`

#### Set and relational operations

- `Except[By]`
- `Join`
- `Intersect[By]`
- `PowerSet⁺`
- `Union`

#### Helper functions for predicates, keys and transforms

- `False⁺,True⁺`
- `Identity⁺`
- `Less⁺,Greater⁺`
- `{Longer,Shorter}{Slice,Map}⁺`
- `Pointer⁺,Deref⁺`
- `Zero⁺`

#### Miscellaneous

- `Ⓜ️DefaultIfEmpty`
- `Ⓜ️Memoize⁺`
- `NewKV`
