# 04 Riecoin Science · Tuple Lens

Particular views on the tuples your miners found and, if you want, on every block of the Riecoin chain.
Every computation and every null model is labelled.

![04 Riecoin Science](images/04-science.png)

## Two sources

The two buttons at the top choose what the lens reads:

- **My data**: only the tuples journaled by the devices of this computer. Nothing leaves the computer.
- **My data + network**: the same, plus every block of the Riecoin chain. The lens downloads the block headers
  from the public Riecoin network (peer-to-peer, port 28333; about 300 MB the first time, then a few kilobytes per
  block) and recomputes the prime constellation of each block from its header. The chain then appears as one more
  device, **Riecoin network**, in the device list, and in the views that read remainders and bits.

On a home connection the first download takes about a minute, then computing the chain's constellations a few
minutes; the result is kept, so later starts only read the new blocks. The choice is remembered. The network mode only reads public headers: it never mines, never sends a share and
needs no wallet. The headers are kept in your private profile (`riecoin-network`); delete that folder to free the
space.

Every Riecoin block since height 1,482,768 is a certified prime 7-tuple (before that, 6-tuples). Each header must
chain to the previous one, and the lens tests all seven members of every 1000th block and of the newest blocks
(Fermat test); a failure stops the network view with an error rather than showing wrong data.

## Start here

The start page shows the best tuple so far, your counts (and the number of chain blocks in network mode), and
**Distance from chance**: for each tool with a null model, how many standard deviations the data sit from it.
With this many tests at once, one beyond 2σ is ordinary.

## The tools

| Tool | What it shows | Network mode |
|---|---|---|
| Tuple classes | 5/7, 6/7 and 7/7 counts against an independence null | your tuples only |
| Hole map | which member is composite in a 5/7 or 6/7 tuple | your tuples only |
| Waiting times | seconds between tuples of a run, against the exponential law | your tuples only |
| Numerical and arrival order | each tuple by when it was found and where it sits in its job | your tuples only |
| Residue map | the first member modulo every prime up to 1021; left of the orange wall the primorials in use fix the remainder | adds the chain |
| Residue ring | one prime as a clock of remainders, with the even null | adds the chain |
| Bit profile | how often each bit of the candidates is 1 | adds the chain |
| The network | the chain block by block (below) | chain only |
| Journal and constellations | the previous science tab, kept whole: every tuple with its provenance and the density chart | your tuples only |

Pattern 1 tuples (0, 2, 8, 12, 14, 18, 20) are drawn as their mirror −(n+20), so that both Riecoin patterns share
one set of forbidden remainders.

![Residue map with the chain](images/04-residues.png)

## The network

Four plates, with the arrows:

1. **Size of the numbers**: bit length of each block's first member along the chain; orange is the size the
   difficulty asks for.
2. **Time between blocks**: against the exponential law of a steady random process (the chain aims at 150 s).
3. **How far the winners walked**: bit length of the primorial factor, a fingerprint of how miners search.
4. **Primorials of the winners**: the primorial number each block used.

The aside gives the chain height, the septuplet blocks, the Fermat checks, the share of each pattern, the mean
block time and its spread. **Export CSV** writes one row per block.

![The network](images/04-network.png)

## Reading the counts

5/7 or 6/7 tuples are not Q5/Q6 validations, and a pool acknowledgement is not a Q7. A 7/7 of yours is a block
candidate: the pool or the chain confirms it separately. Block times on the chain are the miners' own timestamps;
the lens clamps the ones that go backwards to zero.
