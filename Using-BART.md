# 14. Using BART

> **In short:** `bart.Table[T]` for routing tables with a payload,
> `bart.Lite` for ACLs and prefix sets. The zero value is ready to use.
> Readers that run while the table changes get a lock-free design with
> persistent updates and transactions. This chapter shows which method
> answers which question, how to choose the payload, how to update a table
> that is read concurrently, the rules that keep this safe, and what to
> expect in memory and time.

## Getting started

```text
go get github.com/gaissmai/bart
```

BART needs Go 1.24 or later and has no dependencies outside the standard
library. A small routing table:

```go
package main

import (
	"fmt"
	"net/netip"

	"github.com/gaissmai/bart"
)

var p = netip.MustParsePrefix

func main() {
	rt := new(bart.Table[string])
	rt.Insert(p("0.0.0.0/0"), "upstream")
	rt.Insert(p("10.0.0.0/8"), "core")
	rt.Insert(p("10.1.0.0/16"), "site A")
	rt.Insert(p("2001:db8::/32"), "lab")

	nh, ok := rt.Lookup(netip.MustParseAddr("10.1.2.3"))
	fmt.Println(nh, ok) // site A true

	lpm, nh, ok := rt.LookupPrefixLPM(p("10.1.2.0/24"))
	fmt.Println(lpm, nh, ok) // 10.1.0.0/16 site A true

	for super, nh := range rt.Supernets(p("10.1.2.0/24")) {
		fmt.Println(super, nh)
	}
	// 10.1.0.0/16 site A
	// 10.0.0.0/8 core
	// 0.0.0.0/0 upstream
}
```

One table holds IPv4 and IPv6. Prefixes with host bits set are masked on
insert, invalid prefixes are ignored. A table is always used through its
pointer: never copy a `Table` or a `Lite` by value.

## Table or Lite

| you need | use |
|---|---|
| a value per prefix: next hop, route, policy | `Table[T]` |
| only yes or no: ACLs, block lists, sets of networks | `Lite` |
| to compact a set of prefixes | `Lite.AggregatePersist` |

`Lite` is a thin wrapper around `Table[struct{}]`. It has the same trie and
the same speed, with an API without values, and it is the only one with
`AggregatePersist`: aggregation drops the values, so it only makes sense
for sets.

## Choosing the payload

The value `T` is stored in every leaf and every fringe (see
[6. Leaves and Fringes](Leaves-and-Fringes)). Its size counts once per
prefix. Measured with the heap after building the Tier-1 tables:

| `T` | IPv4, bytes per prefix | IPv6, bytes per prefix |
|---|---:|---:|
| `struct{}`, i.e. `Lite` | 18 | 39 |
| `int` | 28 | 48 |
| `*Route`, one shared route | 28 | 48 |
| `Route`, a struct of 40 bytes | 70 | 88 |

So:

- **Small values** (`int`, `netip.Addr`, an index into a slice) cost
  little and need no care: they are copied on every store.
- **Large values** cost in every leaf and fringe. If many prefixes share
  the same few routes, as in practice with next hops, **store a pointer**
  or an index: the table holds 8 bytes per prefix, the routes exist once.
- **Values with pointers are shared** between versions of the table. Never
  change a stored value in place; store a new one instead, see
  [the rules](#rules).

## Which method answers which question

| question | method |
|---|---|
| Is this address covered by any prefix? | `Contains` |
| Which route does this address take? | `Lookup` |
| Which route covers this prefix, and which prefix is it? | `LookupPrefix`, `LookupPrefixLPM` |
| Is exactly this prefix stored? | `Get` |
| Which prefixes are inside this one? | `Subnets`, in CIDR order |
| Which prefixes cover this one? | `Supernets`, most specific first |
| Does anything overlap this prefix, or that table? | `OverlapsPrefix`, `Overlaps` |
| All prefixes, e.g. to export them | `All` (fast), `AllSorted` (in CIDR order) |
| A readable dump | `Fprint`, `String` |

`Contains` is faster than `Lookup`: any covering prefix will do, the first
one found ends the search, see [8. A Lookup, Step by Step](A-Lookup-Step-by-Step#contains-one-phase). If the
value is not needed, use `Contains`.

Addresses with an IPv6 zone are looked up without it. IPv4-mapped IPv6
addresses like `::ffff:192.0.2.1` are IPv6 for the table and don't match
IPv4 prefixes; call `Unmap` first if they should.

## Updating a table that is read

As long as nobody reads while the table changes, the in-place methods
`Insert`, `Delete`, `Modify` and `Union` are all you need. With concurrent
readers, the question is how they should see the changes:

![Choosing the kind of update](images/update-modes.svg)

The usual design for a routing daemon: **readers never lock**, one writer
at a time builds the next version and publishes it through an
`atomic.Pointer`. For single updates the writer uses the persistent
methods, for batches a transaction, see
[10. Persistence and Transactions](Persistence-and-Transactions):

```go
type daemon struct {
	mu      sync.Mutex // serializes the writers
	current atomic.Pointer[bart.Table[*Route]]
}

func newDaemon() *daemon {
	d := new(daemon)
	d.current.Store(new(bart.Table[*Route]))
	return d
}

// lookup runs in any number of goroutines, without locks.
func (d *daemon) lookup(ip netip.Addr) (*Route, bool) {
	return d.current.Load().Lookup(ip)
}

// apply publishes a batch of updates as one new version.
func (d *daemon) apply(updates []update) {
	d.mu.Lock()
	defer d.mu.Unlock()

	tx := d.current.Load().Txn()
	for _, u := range updates {
		if u.withdraw {
			tx.Delete(u.pfx)
		} else {
			tx.Insert(u.pfx, u.route)
		}
	}
	d.current.Store(tx.Commit())
}
```

A reader that loaded a version keeps using it, even while newer versions
are published. Old versions stay valid as long as someone holds them, the
garbage collector frees them afterwards. Readers see either the whole batch
or none of it.

The package examples `ExampleTable_concurrent` and `ExampleLite_concurrent`
show the same pattern as complete programs.

For a large table that is read much more often than it changes, the
writer can publish a frozen copy instead: `d.current` becomes an
`atomic.Pointer[bart.Frozen[*Route]]`, the writer keeps the `Table` for
itself and stores `tbl.Freeze()` after each batch. Lookups get 15 to 30%
faster and the frozen copy needs about half the memory; freezing the full
Internet table takes about 15 ms. `Lite.Freeze` does the same for ACLs,
see [11. Frozen Tables](Frozen-Tables).

## Rules

Most of these follow from the design, and all of them are in the API
documentation. Collected in one place:

1. **Pass tables by pointer.** A copied `Table` shares its nodes with the
   original, and the next in-place update of one damages the other.
2. **Don't change shared versions in place.** Versions from persistent
   updates and transactions share nodes. An in-place `Insert` on one of
   them changes the others too. To work in place on a version, decouple it
   with `Clone` first.
3. **Never change a stored value in place** if `T` is or contains a
   pointer, slice or map: not one returned by `Get` or `Lookup`, not the
   old value in a `Modify` callback. All versions share the value. Store a
   new one instead.
4. **Don't change a table while iterating over it,** with `All`,
   `AllSorted`, `Subnets` or `Supernets`. Collect first, change afterwards,
   or iterate over a version and change the next one.
5. **One goroutine per transaction.** After `Commit`, the transaction is
   finished, any further use panics. To discard a transaction, just drop
   it.
6. **Serialize the writers.** Persistent updates make readers safe, not
   concurrent writers: two writers that load the same version and publish
   their results lose one of the updates. A mutex around load, update and
   store is enough.

## What to expect

From the measurements in this wiki, for the full Tier-1 tables:

| | IPv4 | IPv6 |
|---|---:|---:|
| prefixes | 901,899 | 160,147 |
| memory, `Lite` / `Table[*T]` | 16 / 24 MiB | 6 / 7 MiB |
| `Contains`, warm | 9 ns | 15 ns |
| `Lookup`, warm | 15 ns | 24 ns |
| `Lookup`, random addresses over the whole table | about 35 ns | |
| one persistent update | 3.9 µs | 2.3 µs |
| 1,000 neighboring updates in one transaction | 47 µs | 100 µs |

The times are from an AMD EPYC 9275F, see [Home](Home) and
[12. Performance Engineering in Go](Performance-Engineering-in-Go#what-the-numbers-mean-caches)
for what "warm" means. The whole IPv4 table fits into the L3 cache of a
server CPU. On a laptop with a small L3, lookups over the whole table take
about four times as long.

Build with `GOAMD64=v3` or higher on amd64: the rank computation then uses
the `POPCNT` instruction directly.

## Where to go from here

- The API documentation on [pkg.go.dev](https://pkg.go.dev/github.com/gaissmai/bart)
  describes every method, with examples.
- The [Changelog](https://github.com/gaissmai/bart/blob/main/Changelog.md)
  lists the changes between versions.
- Questions, ideas and bugs: [issues](https://github.com/gaissmai/bart/issues).
  Please open an issue before sending a pull request.

And if you want to know why a lookup takes 9 nanoseconds, start at
[1. Longest Prefix Match](Longest-Prefix-Match).

---

Previous: [13. Testing a Trie](Testing-a-Trie) · Back to [Home](Home)
