# 11. Frozen Tables

> **In short:** `Table.Freeze` and `Lite.Freeze` make an immutable copy of a
> table that can only answer `Lookup` and `Contains`, but faster and with
> less memory. It is the same trie, compiled into a few flat arrays
> without pointers; the first two octets of an address are resolved by
> one array access, *direct pointing*, and a bit in each slot tells
> whether the node holds a match, so a lookup never backtracks. Freezing
> is optional: a `Table` or `Lite` does everything on its own, a frozen
> copy pays off only for large tables that are read far more often than
> they change. This chapter explains how a frozen table is built, as a
> guide to `frozen.go`.

## Why a second structure

A lookup in BART descends the trie level by level, and an IPv4 lookup in
the full Internet table passes about three levels. The time goes into the
change from one level to the next: where the next node is in memory is
only known after the current node has been read, the bit of the slot
tested, the rank counted and the slot loaded. Only then can the CPU fetch
the next node. These loads depend on each other, the CPU cannot overlap
them, so every level costs at least one full memory access, and the work
inside a node sits on that critical path.

My first guess was that the pointers make it worse: every slot of a
`Table` node is an interface value, and every fringe and leaf is an
object of its own on the heap, so each level needs more than one
dependent load. I tested that guess with a prototype that removes all of
it, a flat layout with indices instead of pointers. The result on an AMD
EPYC: 3% faster, but only a third of the memory. The extra loads inside a
level were cheap, the change of level stayed, now through an index
instead of a pointer.

The second prototype removed level changes: an array over the first 16
bits of the address, built once, resolves the root and the node at depth
1 with one access. That made the IPv4 lookup about 30% faster.

The third step removed reads of nodes that hold no match. When the
descent of `Table.Lookup` ends, it walks back up the nodes it passed and
reads the prefixes of each one, until one of them matches
([chapter 8](A-Lookup-Step-by-Step)). For an address without a match it
reads them all, for nothing. A frozen table knows on the way down which
nodes hold a match: one bit in each slot, computed once by `Freeze`, see
[the covered bit](#the-covered-bit). That made a lookup without a match
another 20% faster, a lookup in IPv6 host routes 42%.

Why not put that array into `Table` itself? A `Table` is mutable and
persistent. A persistent update copies the path it changes; with a direct
pointing array it would have to copy 512 KiB on every update, and every
function that changes the trie, from `Insert` to `Union` and
`AggregatePersist`, would have to keep the array in sync. Frozen, the
array is built once and never changes.

For such a table the work can be split, as in a router. The control
plane keeps the routing table, the RIB: complete, updated whenever a
route changes, with all the information. The data plane forwards with
the forwarding table, the FIB: compiled from the RIB for fast lookups,
read for every packet, and replaced as a whole when the RIB has changed.
In that role a `Table` is the RIB, a `Frozen` the FIB, and `Freeze` the
compilation. But the split is a choice, not a requirement: most programs
need no FIB, a `Table` alone is fast, can be updated at any time and has
the full API. Unlike a classic FIB, a
frozen table keeps every prefix and any value `T`; `AggregatePersist`
before `Freeze` does what FIB compression does in a router, it removes
the prefixes that change no lookup and merges neighbors with the same
value.

## The same trie, flat

A frozen table holds exactly the trie of the table: the same nodes, the
same slots with nodes, fringes, leaves and jumps, the same prefixes in the
same nodes. Only the representation is different.

![A Table node with pointers and the same node in the flat arrays of a frozen table](images/frozen-layout.svg)

There are six arrays:

| array | element | what it holds |
|---|---|---|
| `hot` | 64 bytes per node | what the descent reads: the slot bitset, where the slots are, the number of prefixes |
| `cold` | 48 bytes per node | the prefix bitset and where the prefix values are, read only at the end of a lookup, for at most two nodes |
| `entries` | `uint32` per slot | the slot entries of all nodes, see below |
| `values` | `T` | the values of all prefixes and fringes |
| `leaves` | prefix and `T` | the leaves |
| `skips` | 32 bytes | the jumps of path compression: base, depth, target node |

A node is not a struct somewhere on the heap, it is an index `n`: its hot
part is `hot[n]`, its cold part `cold[n]`. The split into hot and cold is
for the cache: the descent reads only `hot[n]`, exactly one cache line,
and the prefix bitset, which is only needed when the descent ends, does
not take space in that line.

The names come from *hot/cold splitting* (Chilimbi, Davidson and Larus,
1999), also called structure splitting: the fields read on every access
are hot and packed into as few cache lines as possible, the rarely read
fields are cold and kept apart, so that they take no space in the cache.
With [the covered bit](#the-covered-bit) the cold part got colder still,
a lookup reads it for at most two nodes.

## A slot in three steps

In a `Table` node, a slot is found in a sparse array: the bitset says
whether the slot is used, the rank, the number of set bits below it, is
the position in the dense `items` slice
([chapter 5](Popcount-Compression)). A rank cache stores for each of the 4
bitset words the number of bits in the words below.

The frozen node goes one step further. All slot entries of a node are a
contiguous run in the one big `entries` array, so the node does not need
a slice of its own: it stores for each bitset word the **absolute index**
in `entries` of its first element, `slotIdx[w]`. The rank cache and the
start of the run are added up once, when the table is frozen. The index
of slot `i` is then

```
slotIdx[i >> 6] + popcount(slots[i >> 6] & (1 << (i & 63) - 1))
```

one load of a bitset word, one popcount, one add.

An example. A node uses the slots 3, 70, 71 and 200, and its run in
`entries` starts at index 100:

| word `w` | slots in the word | bits set | `slotIdx[w]` |
|---|---|---|---|
| 0 (slots 0..63) | 3 | 1 | 100 |
| 1 (slots 64..127) | 70, 71 | 2 | 101 |
| 2 (slots 128..191) | none | 0 | 103 |
| 3 (slots 192..255) | 200 | 1 | 103 |

Where is slot 71? Word 71 >> 6 = 1, bit 71 & 63 = 7. Word 1 has the bits
6 and 7 set (slots 70 and 71), the bits below bit 7 are 01000000₂, the
popcount is 1. So slot 71 is `entries[101 + 1]` = `entries[102]`, the
third element of the run: slot 3 is at 100, slot 70 at 101, slot 71 at 102,
slot 200 at 103.

The prefixes work the same way, with `cold[n].prefixes` and
`cold[n].pfxIdx` pointing into `values`.

## The slot entry

A slot of a `Table` node is an interface value, and the lookup asks for
its type. In a frozen table a slot entry is an `uint32`: the **kind** in
the top 2 bits, the **covered bit**, and an **index** in the other 29.

![The bit layout of a slot entry and of a direct pointing entry](images/frozen-entry.svg)

| kind | the index points into | the lookup |
|---|---|---|
| node | `hot` and `cold` | continues at that node, one level deeper |
| fringe | `values` | is done, the fringe is the match |
| leaf | `leaves` | checks the prefix of the leaf against the address |
| skip | `skips` | checks the base of the jump and continues at its target |

A fringe in a `Table` is a heap object that holds only a value. Frozen, it
is just the index of its value in `values`: a fringe match is one load,
and 70% of the IPv4 lookups in the full table end at a fringe.

## The covered bit

The covered bit of a slot is set if a prefix of the node covers the octet
of the slot. It is the test `Table.Contains` makes in every node it
passes: intersect the prefix bitset with the precomputed ancestors of the
octet ([chapter 4](The-Bitset-Trick)), any common bit is a match. A frozen
table never changes, so `Freeze` makes that test once for every slot and
stores the answer in the entry.

The descent reads the slot entry anyway, to know where to go next. With
the bit it also learns, for free, whether the node it is leaving holds a
match for the address, without reading the prefixes in `cold`. Only an
empty slot has no entry and no bit; there the descent ends, and the
prefixes of that one node are read.

The index loses a bit for it, 29 instead of 30, as many as a direct
pointing entry has anyway: `Freeze` already checked every index against
that limit.

## Direct pointing

Direct pointing is common ground in IP lookup, not my idea. DIR-24-8
(Gupta, Lin and McKeown, 1998) resolves the first 24 bits of an IPv4
address with one access into a table of 16 million entries, and DPDK's
LPM library is built on it. DXR (Zec, Rizzo and Mikuc, 2012) starts with
an array over the first 16 to 20 bits, Poptrie with 18 bits. BART uses 16
bits, two octets: with a stride of 8 the array ends exactly at a node
boundary, at depth 2, and the rest of the trie stays as it is. The papers
are listed in the [references](The-Idea-Behind-BART#references) of The
Idea Behind BART.

The root and the nodes at depth 1 are the same for every lookup of the
same first two octets. So `Freeze` does the walk through depth 0 and 1
once, for all 65,536 combinations of the first two octets, and stores the
result in two arrays:

- `dir[key]`, with `key = octet0 · 256 + octet1`: how the walk through
  depth 0 and 1 ends. An entry has the kind in its top 3 bits: no match at
  all (`dirMiss`), a final value (`dirValue`), the node at depth 2 to
  continue with (`dirNode`), or a leaf or jump that has to be checked
  against the whole address first (`dirLeaf`, `dirSkip`).
- `fallback[key]`: the longest match among the prefixes of the root and of
  the node at depth 1, as index into `values` plus one, 0 for none. When
  the walk goes on at depth 2 and finds nothing there, this is the answer.

![Direct pointing over the first two octets of an address](images/frozen-dir.svg)

To compute an entry, `directPointing` does exactly what a lookup would do:

1. In the root, slot `octet0`. An empty slot: the answer is the longest
   root prefix that covers `octet0`, or a miss. A fringe: that is the
   match. A leaf: it must be checked against the whole address, the root
   prefix becomes the fallback.
2. A node in the root slot: in that node, slot `octet1`, and its prefixes
   are longer than those of the root, so its longest match covering
   `octet1` replaces the root match as the fallback. Then the same cases
   for its slot, and a node there becomes `dirNode`.
3. A jump in the root slot is the subtle case. It leads past depth 1
   without a node. Only the keys whose `octet1` equals the second octet of
   the base of the jump can be below its target; for all others the walk
   ends with the root match. A jump to a node at depth 2 needs no check
   at all, the key already fixes both octets of its base, so it becomes a
   plain `dirNode`.

The two arrays cost 512 KiB per IP version. For a table of ten prefixes
that would be absurd, and a small trie is shallow and in the cache anyway.
So `Freeze` builds them only for an IP version with at least 1,024
prefixes (`frozenDirMin`); below, the lookup starts at the root like in a
`Table`.

## A lookup, frozen

`Frozen.Lookup` descends like `Table.Lookup`
([chapter 8](A-Lookup-Step-by-Step)) and returns at a fringe or a
matching leaf. But it keeps no stack of the nodes it passed and does not
backtrack through them. It keeps only one node, `best`: the deepest node
passed whose slot entry has the covered bit. With direct pointing it
starts at depth 2, or at the target of a jump:

1. `key` from the first two octets, `e = dir[key]`.
2. `dirMiss`: no match. `dirValue`: the value, done. `dirLeaf`: if the
   leaf matches, its value, else the fallback. `dirSkip`: if the address
   is below the jump, continue at its target, else the fallback.
   `dirNode`: continue at that node, depth 2. For the last three,
   `fallback[key]` is read now, before the descent, and used only at the
   end.
3. The descent: in node `n`, the slot of the octet of this depth, in three
   steps as above. If the entry has the covered bit, `n` becomes `best`.
   A node: one level deeper. A fringe: done. A leaf: check it, then stop.
   A jump: check it and continue at its target, or stop.
4. An empty slot ends the descent in a node whose prefixes have no covered
   bit to tell about them. If it has prefixes (`hot[n].npfx`), intersect
   its prefix bitset with the ancestors of the octet, as in
   [chapter 4](The-Bitset-Trick); the highest bit is the longest match.
   This node is deeper than `best`, its match wins.
5. Otherwise the longest match is in `best`: the same intersection, and it
   always hits.
6. No `best`: `fallback[key]`, the match of depth 0 and 1, or no match.

So `cold` is read for at most two nodes: the end node, which may miss,
and `best`, which always hits. `best` is node index and octet packed into one `uint64`: the loop
is on the critical path of every level, and with one more live variable
the Go compiler ran out of registers and sent the next node index through
the stack, which cost 2.5 ns per level on a long path.

## Contains

`Contains` only needs to know whether any prefix matches, not which one is
the longest. It stops at the first slot entry with the covered bit, and
when the descent ends in an empty slot it tests the prefixes of that last
node: the only read of `cold`, where `Table.Contains` tests the prefixes
of every node on the way down. With
direct pointing there is a shortcut that pays for ACLs: if `fallback[key]`
is not 0, a prefix of depth 0 or 1 matches, and the answer is `true` after
a single array access. An ACL with many short prefixes, /8, /12, /16,
hits that case most of the time.

`Lite.Freeze` freezes the `Table[struct{}]` inside a `Lite` and wraps it as
a `LiteFrozen`, which has only `Contains`. Its `values` is a slice of empty
structs, it takes no memory.

## Freezing

`freezeNode` appends a node and, recursively, everything below it:

1. The index of the node first, `self = len(hot)`, and an empty element is
   appended to `hot` and `cold`. The nodes below get the following
   indices.
2. The prefixes: the bitset unchanged, `pfxIdx` counted from the current
   end of `values`, then the prefix values are appended, in bitset order.
3. The slots: the whole run of the node is reserved in `entries` before
   the recursion, so that it stays contiguous; the nodes below append
   their own runs behind it. Then each slot is filled: a node recursively,
   a fringe as the index of its value, a leaf and a jump as entries in
   `leaves` and `skips`; and the covered bit, from the prefixes of this
   node and the octet of the slot.
4. The hot and cold part are assembled in local variables and stored at
   the end, by index, because the recursion may have reallocated the
   arrays.

After the trie, `directPointing` builds `dir` and `fallback`, and all
arrays are copied to their exact length: `append` leaves up to a quarter
of spare capacity, and a frozen table never grows.

Two details guard the encoding. Every index must fit into the 29 bits of
a direct pointing entry; `idx` converts every length and checks it, and
`run` checks the last index of a run too, not only the first. A table
with more than 2²⁹ elements in one array, about 32 GiB of nodes, makes
`Freeze` panic instead of writing an index into the kind bits.

## What it costs, what it gives

Measured on the Tier-1 table of the benchmarks, on an AMD EPYC 9275F,
`Table[*T]` (the cache sweep with `Table[int]`):

| | IPv4 | IPv6 |
|---|---|---|
| `Lookup`, `Table` → `Frozen` | −36 to −40% | −23 to −33% |
| `Lookup` over the whole table ([cache sweep](Performance-Engineering-in-Go#what-the-numbers-mean-caches)), throughput / latency | −39% / −44% | |
| `Contains`, `Lite` → `LiteFrozen` | −24% | −16% |
| bytes per prefix, `Table` → `Frozen` | 27.8 → 13.9 | 45.9 → 30.7 |
| bytes per prefix, `Lite` → `LiteFrozen` | 18.6 → 5.9 | 36.7 → 23.1 |

Freezing the full IPv4 table takes about 50 ms with pointer values, 14 ms
for a `Lite`; with pointers every value stored costs a write barrier of
the garbage collector. IPv6 gains less: an IPv4
prefix is mostly at most /24 long, after the first 16 bits at most one
level is left; IPv6 prefixes are mostly /32 to /48, two to four levels
remain after direct pointing.

The gap to a pure forwarding structure like Poptrie gets smaller, but does
not close: Poptrie resolves 18 bits instead of 16 and has 16-bit leaves
instead of an arbitrary `T`. In exchange, a frozen
BART table keeps path compression, so long IPv6 host routes stay cheap,
and it needs no separate routing table beside it for updates.

## Using it

A frozen table has a much smaller API than a `Table`: `Frozen` has only
`Lookup` and `Contains`, `LiteFrozen` only `Contains`. No updates, no
`LookupPrefix`, no `Supernets` or `Subnets`, no `Overlaps`, no iteration,
no `Equal`, no `Fprint`. Everything else stays with the `Table`, which
the program keeps anyway.

When freezing pays off, the pattern is the one of
[chapter 10](Persistence-and-Transactions): the writer keeps the `Table`,
applies the updates, freezes a snapshot and publishes it; the readers load
the current frozen table without any lock.

```go
var fib atomic.Pointer[bart.Frozen[*Route]]

// writer, after a batch of updates
fib.Store(rib.Freeze())

// readers
route, ok := fib.Load().Lookup(ip)
```

With `rib.AggregatePersist().Freeze()` the frozen table gets smaller
again, every lookup gives the same result, up to values equal by an
`Equal` method of `T`.

One thing to keep in mind: the frozen table has its own trie, but the
values are copied by assignment, as by every method except `Table.Clone`.
With `Table[*Route]` the table and the frozen copy point to the same
routes. Don't change a route in place; store a new one and freeze again.

---

Previous: [10. Persistence and Transactions](Persistence-and-Transactions) ·
Next: [12. Performance Engineering in Go](Performance-Engineering-in-Go)
