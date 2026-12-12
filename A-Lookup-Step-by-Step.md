# 8. A Lookup, Step by Step

> **In short:** this chapter puts the pieces together on one small table.
> `Lookup` walks down along the octets of the address once. In every node
> it asks, with the bitset trick, whether a prefix covers the octet, and
> keeps the deepest such node, `best`; a fringe or a matching leaf ends
> the search at once. At the end the prefixes of `best` give the longest
> match. `Contains` is the same walk, it stops at the first covering
> prefix.

## The example table

Seven prefixes, a small routing table with a value for each:

| prefix | value |
|---|---|
| `10.0.0.0/8` | core |
| `10.1.0.0/16` | site A |
| `10.1.2.0/23` | office |
| `10.1.7.0/24` | lab |
| `10.5.6.64/26` | dmz 1 |
| `10.5.6.128/26` | dmz 2 |
| `10.20.30.0/24` | branch |

`fmt.Println(tbl)` or `tbl.Fprint(os.Stdout)` shows the content as a
hierarchy: every prefix below its longest covering prefix, in CIDR order.
This is the view of the routing table, independent of how the trie is
built:

```text
IPv4 (7 prefixes)
└─ 10.0.0.0/8 → core
   ├─ 10.1.0.0/16 → site A
   │  ├─ 10.1.2.0/23 → office
   │  └─ 10.1.7.0/24 → lab
   ├─ 10.5.6.64/26 → dmz 1
   ├─ 10.5.6.128/26 → dmz 2
   └─ 10.20.30.0/24 → branch
```

And this is the trie that BART builds from these prefixes:

![The example trie of chapter 8](images/example-trie.svg)

The picture is not drawn freely, it follows BART's internal debug dump,
which the tests use to compare structures:

```text
IPv4  size 7  nodes 4  skips 1  leaves 1  fringes 1
● 0.0.0.0/0  depth 0
└─[10] node  10.0.0.0/8  depth 1
   │     10.0.0.0/8
   ├─[1] node  10.1.0.0/16  depth 2
   │  │     10.1.0.0/16
   │  │     10.1.2.0/23
   │  └─[7] fringe  10.1.7.0/24
   ├─[5] skip 6 ⇒ node  10.5.6.0/24  depth 3
   │        10.5.6.64/26
   │        10.5.6.128/26
   └─[20] leaf  10.20.30.0/24
```

How to read it:

- a line `[octet] node  base  depth d` is a slot and the node it leads to;
  the root is the line with `●`;
- the indented prefixes below a node line are the prefixes of its prefix
  table;
- `[7] fringe` and `[20] leaf` are slot contents with their prefix;
- `[5] skip 6 ⇒ node  10.5.6.0/24  depth 3` is a skip edge in slot 5: it
  jumps over the octet `6` to a node at depth 3.

Compare the two views: the hierarchy shows `10.5.6.64/26` directly below
`10.0.0.0/8`, because no prefix in between covers it. In the trie it is
two levels deeper, behind a jump, in a node of its own.

Everything from the previous chapters is in there:

- **prefix tables**: `10.0.0.0/8` is index 1, the `/0`, in the node at
  depth 1; `10.1.2.0/23` is index 129 in the node at depth 2 (chapter 3);
- a **fringe**: `10.1.7.0/24` ends exactly with octet 7 of the node at
  depth 2 (chapter 6);
- a **leaf**: `10.20.30.0/24` is the only prefix below `10.20`, it sits in
  slot 20 of the node at depth 1 (chapter 6);
- a **skip edge**: below `10.5` there are only the two `/26` prefixes, they
  share the octets `10.5.6`, so slot 5 jumps directly to a node at depth 3
  (chapter 7).

## One walk down

This is BART's `Lookup`, shortened by the IPv4/IPv6 setup and the comments:

```go
var best *nodes.Node[T] // the deepest node with a covering prefix
var bestOctet uint8     // and the octet of its depth

d := 0
LOOP:
for {
	octet := octets[d]
	// a prefix of this node covering the octet? one AND, see chapter 4
	if n.Prefixes.Len() != 0 && n.Prefixes.Overlaps(&lpm.LookupTbl[art.OctetToIdx(octet)]) {
		best, bestOctet = n, octet
	}
	kid, found := n.Children.Get(octet) // bit test and popcount
	if !found {
		break // empty slot
	}
	switch kid := kid.(type) {
	case *nodes.Node[T]:
		n, d = kid, d+1 // next octet
	case *nodes.Fringe[T]:
		return kid.Value, true // covers everything below the slot
	case *nodes.Leaf[T]:
		if kid.Prefix.Contains(ip) {
			return kid.Value, true
		}
		break LOOP // nothing else below a leaf
	case *nodes.Skip[T]:
		if !kid.Covers(nodes.OctetsToU128(octets)) {
			break LOOP // the skipped octets don't match
		}
		n, d = kid.Target(), kid.Depth() // jump
	}
}

if best == nil {
	return val, false
}
top, _ := best.Prefixes.AndTop(&lpm.LookupTbl[art.OctetToIdx(bestOctet)])
return best.Prefixes.MustGet(top), true
```

Why is `best` enough? **The longest match is the deepest one.** A prefix
in a deeper node is always longer than any prefix in a node above it on
the same path. So the last node on the way down that has a covering
prefix holds the longest match, the nodes above it don't matter anymore.
Inside that node, the bitset trick of chapter 4 picks the longest of its
prefixes: on the way down an AND only asks whether anything is covered,
at the end `AndTop` asks which one is the highest, once.

A fringe or a matching leaf found on the way down can return at once: it
is the deepest possible match on this path, nothing below it exists.

## Five lookups

### 10.1.7.9: a fringe

Root, slot 10 → node at depth 1, slot 1 → node at depth 2, slot 7: a
fringe. It covers every address below its slot, so `Lookup` returns
**lab**. On the way the nodes at depth 1 and 2 both had a covering prefix
and became `best` in turn, but the fringe is deeper than both.

### 10.20.30.40 and 10.20.31.1: a leaf

Root, slot 10 → node at depth 1, slot 20: a leaf with `10.20.30.0/24`.

- `10.20.30.40` lies in it: **branch**, done.
- `10.20.31.1` doesn't. Nothing else is below a leaf, the walk ends.
  `best` is the node at depth 1: its octet is 20, the /7 of 20 is
  `0001010₂/7` with the index 138, and the ancestors of 138 contain the
  index 1, `10.0.0.0/8`, stored in this node: **core**.

### 10.1.3.5: an empty slot

Root → depth 1 → depth 2, slot 3: empty, the walk ends. The node at
depth 2 is `best`: the octet is `3 = 00000011₂`, its /7 is `0000001₂/7`,
index 129. Its ancestors are 129, 64, 32, 16, 8, 4, 2 and 1. The node
stores 1 and 129, the AND gives both, the highest bit is **129**, that is
`10.1.2.0/23`: **office**. The `/16` with index 1 covers the address too,
but the `/23` is longer.

### 10.5.6.200: a skip edge, and best stays above

![Lookup walks down once and keeps best](images/lookup-best.svg)

Root → depth 1: the octet is 5, `10.0.0.0/8` covers it, the node becomes
`best`. Slot 5 holds a skip edge with the base `10.5.6.0/24`. The address
starts with `10.5.6`, so the lookup jumps to the node at depth 3, depth 2
is skipped.

Depth 3: the octet is `200 = 11001000₂`, its /7 has the index 228, with
the ancestors 228, 114, 57, 28, 14, 7, 3, 1. The node stores 5 and 6,
`01₂/2` and `10₂/2`, neither is an ancestor: no prefix covers 200, `best`
stays at depth 1. 200 starts with `11₂`, the two `/26` prefixes cover only
`01₂` and `10₂`. Slot 200 is empty, the walk ends.

At the end `AndTop` on `best`, the octet 5, index 130: its ancestors
contain 1, **core**.

### 10.5.6.100: inside the jump target

Like the previous lookup down to the node at depth 3. The octet is
`100 = 01100100₂`, its /7 has the index 178, with the ancestors
178, 89, 44, 22, 11, 5, 2, 1. The node stores 5 and 6, 5 is an ancestor:
the node at depth 3 becomes `best`. Slot 100 is empty, the walk ends, and
`AndTop` gives 5, `01₂/2`, that is `10.5.6.64/26`: **dmz 1**.

## `Contains`: the first match will do

`Contains` only wants to know whether *any* prefix covers the address, not
which one is the longest. It is the same walk, but it returns at the first
node with a covering prefix instead of remembering it:

```go
if n.Prefixes.Overlaps(&lpm.LookupTbl[art.OctetToIdx(octets[d])]) {
	return true
}
```

For `10.5.6.200` that is the node at depth 1: `10.0.0.0/8` covers octet 5,
`Contains` returns `true` without even looking at the skip edge. `Lookup`
has to go on from there, a deeper node could hold a longer prefix.

## What a lookup costs

An IPv4 lookup visits at most 4 nodes, an IPv6 lookup at most 16, fewer
with skip edges. Per node: a bit test, a popcount and a load to find the
slot, and for a node with prefixes four ANDs against the row of
`lpm.LookupTbl`. At the end, once, four ANDs and a leading-zero count.
`best` and its octet are two variables, **a lookup allocates no memory at
all**.

Earlier versions of BART walked down without testing the prefixes, pushed
every node on a stack of 16 pointers and walked back up until a node had a
covering prefix. That saves the ANDs on the way down when the match is
deep, but the stack has to be cleared on every call, and a lookup without
a match walks all the way back. The walk with `best` was measured against
it on the Tier-1 tables: 3 to 4% faster when an address matches, 14 to 30%
when it doesn't, 38% on long IPv6 paths. Only a constructed table with a
covering prefix on every level and the match at the bottom is slower,
there every level pays its AND.

In real tables the paths are short. In the Tier-1 IPv4 table, 1,065,889
of the 1,079,475 prefixes are held by a node two edges below the root, the
/17 to /24 routes; on average a prefix is 1.99 edges away. In the IPv6
table it is 4.41 edges, although the nodes that hold the prefixes are
4.50 octets deep on average: the skip edges save the difference. (The
numbers come from the internal statistics of the trie, `Stats` in
`internal/nodes`.)

On the full Tier-1 tables that adds up to the numbers on the
[home page](Home): about 9 ns for `Contains` and 14 ns for `Lookup` on
IPv4, 16 ns and 25 ns on IPv6, in the warm case where the touched nodes
stay in the CPU caches.

---

Previous: [7. Path Compression](Path-Compression) ·
Next: [9. Beyond Lookups: What the Bitsets Give](Beyond-Lookups)
