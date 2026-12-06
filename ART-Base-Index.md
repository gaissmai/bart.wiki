# 3. ART: Prefixes as a Complete Binary Tree

> **In short:** a node handles one octet of the address. The prefixes that
> end inside this octet have the lengths /0 to /7 relative to the node,
> 255 possible prefixes in total. Donald E. Knuth's Allotment Routing
> Table (ART) numbers them like the nodes of a complete binary tree, from
> 1 to 255. Every prefix gets exactly one number, its **base index**, and
> the numbers encode the tree: parent, children and ancestors are simple
> bit operations. That is the foundation of everything that follows.

## The prefixes inside one node

In the last chapter, `10.1.2.0/23` didn't fit into the slots of a node: its
first 16 bits lead to the node at depth 2, and the remaining 7 bits cover
two slots there. Let's look at it from the node's point of view.

The node at depth 2 has the base `10.1.0.0/16`: all addresses below it
start with `10.1`. It decides on the third octet. A prefix that ends in this
octet has between 0 and 7 bits in it:

| prefix | bits in the third octet | relative length |
|---|---|---|
| `10.1.0.0/16` | none | /0 |
| `10.1.0.0/17` | `0` | /1 |
| `10.1.128.0/17` | `1` | /1 |
| `10.1.2.0/23` | `0000001` | /7 |
| `10.1.2.0/24` | `00000010`, all 8 | not in this node: slot 2 |

A prefix with all 8 bits of the octet is no longer "inside" the node: it is
one of the 256 slots, which lead to the next level. So the node holds
**prefixes of the relative lengths /0 to /7**, which we write as
`octet/length` within the stride, e.g. `2/7` for `10.1.2.0/23`. In binary
we write only the prefix bits and the length, and where both appear the
base as subscript: `2₁₀/7 = 0000001₂/7`, the 7 bits that matter.

How many such prefixes are there? One of length 0, two of length 1, four of
length 2, and so on: 1 + 2 + 4 + … + 128 = **255**.

## The stride as a complete binary tree

These 255 prefixes form a binary trie of their own, like the one in
chapter 2, but only 8 bits deep and complete: every prefix of length L
has its two longer prefixes of length L+1 as children. Knuth's idea is to
**number this tree like a binary heap**: the root is 1, and the children of
the node *i* are *2i* and *2i+1*.

![The prefixes of a stride as a complete binary tree](images/stride-tree.svg)

The number of a prefix is its **base index**. Reading the picture:

- `0/0`, the whole octet, is index 1, the root.
- The two halves `0₁₀/1 = 0₂/1` and `128₁₀/1 = 1₂/1` are the indices 2 and 3.
- `160₁₀/3 = 101₂/3`. **Each bit is a step down: 0 goes left, 1 goes
  right.** `101₂` is right, left, right.
- The numbers on that way are **array indices**, as in a binary heap that
  stores a complete binary tree in an array: the left child of index *i* is
  *2i*, the right child *2i+1*. So the walk for `101₂` visits the indices
  1 → 2·1+1 = 3 → 2·3 = 6 → 2·6+1 = 13.
- The /7 prefixes, the longest ones in a node, have the indices 128 to 255.
- Below them would be the octets themselves, 256 to 511, but those are not
  prefixes of the node, they are its slots.

### The formula

The index can be computed directly, without walking the tree:

```text
idx = 1<<len | octet>>(8-len)
```

![The base index of 160/3 is 13](images/base-index.svg)

`octet>>(8-len)` keeps the prefix bits, `1<<len` puts a marker bit above
them. **The position of the marker bit encodes the length, the bits below it
the prefix.** In BART this is `art.PfxToIdx`, and `art.IdxToPfx` is the
inverse: the length is the position of the highest set bit, the prefix
bits are the rest.

The example from above: `10.1.2.0/23` is `2₁₀/7 = 0000001₂/7` in the node
at depth 2, so its index is `1<<7 | 2>>1` = 128 + 1 =
**129₁₀ = 10000001₂**: the marker bit, then the 7 prefix bits.

### What the numbering gives us for free

Because the numbers encode the tree, the relations between prefixes are
bit operations:

- **Parent** of *i*, the prefix with one bit less: `i >> 1`
- **Children** of *i*, the two prefixes with one bit more: `2i` and `2i+1`
- **Ancestors** of *i*, all shorter prefixes that cover it:
  `i>>1, i>>2, …, 1`
- **Length** of *i*: the position of its highest set bit
- **Ordering:** an ancestor always has a smaller index than its
  descendants. **A longer prefix always has a larger index than every
  prefix that covers it.**

The last property will be the key to the next chapter.

### Octets are indices too

An address doesn't end inside a node, it continues with a full octet. In
the tree, the octet `o` would be the index `256 + o` on the level below the
/7 prefixes. Its parent is `(256+o) >> 1 = 128 + o>>1`, the /7 prefix that
contains the octet. **So the prefixes covering an octet are the /7 prefix
`128 + o>>1` and its ancestors.** In BART this is `art.OctetToIdx`.

### What the CPU executes

Both functions are a few bit operations, and the machine code shows it.
Compiled for amd64 with `GOAMD64=v3`, the Go assembler syntax puts the
destination last; the arguments arrive in registers, `octet` in `AL`,
`pfxLen` in `BL`:

<table>
<tr><th>Go</th><th>machine code</th></tr>
<tr><td>

```go
func OctetToIdx(octet uint8) uint8 {
	return octet>>1 | 128
}
```

</td><td>

```text
SHRB  $1, AL      // octet >> 1
ORL   $-128, AX   // | 128 (0x80)
RET
```

</td></tr>
<tr><td>

```go
func PfxToIdx(octet, pfxLen uint8) uint8 {
	return octet>>(8-pfxLen) | 1<<pfxLen
}
```

</td><td>

```text
LEAL   -8(BX), CX   // pfxLen - 8
NEGL   CX           // 8 - pfxLen
SHRB   CL, AL       // octet >> (8-pfxLen)
MOVL   $1, DX
SHLXL  BX, DX, DX   // 1 << pfxLen
CMPB   CL, $8       // Go: a shift by the width
SBBL   SI, SI       // or more gives 0, here
ANDL   SI, AX       // without a branch
CMPB   BL, $32      // the same for
SBBL   BX, BX       // 1 << pfxLen
ANDL   BX, DX
ORL    DX, AX       // |
RET
```

</td></tr>
</table>

`OctetToIdx` is two instructions, 6 bytes of code. `PfxToIdx` is twelve,
half of them only because Go defines a shift by the full width or more as
0, and the compiler checks that with compare, subtract-with-borrow and
mask instead of a branch. **No branch, no memory access, no table:** a
few cycles. Both functions are inlined at every call, the `RET` disappears
there too.

## One place per prefix

With the base index every prefix of a node has exactly one place: a number
from 1 to 255. There is no prefix expansion: `10.1.2.0/23` is stored once,
as index 129, not in two slots. A /17 is one index, not 128 slots.

A node therefore has two parts:

- the **prefix table**: which of the 255 possible prefixes are stored, and
  their values;
- the **slots**: which of the 256 octets lead somewhere, and where.

Both are just sets of small numbers, 1 to 255 and 0 to 255. Chapter 5 shows
how BART stores them compactly. But first the question that makes a
routing table: which stored prefix of a node is the longest one that covers
a given octet?

---

Previous: [2. From Tries to Multibit Tries](From-Tries-to-Multibit-Tries) ·
Next: [4. The Bitset Trick](The-Bitset-Trick)
