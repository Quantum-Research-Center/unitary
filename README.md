# Unitary operations

An interactive map of **how unitary operations are built from simple ones**: what is settled, what is partly settled, and what is still open.

Three questions run through it:

1. How does a unitary decompose into gates, and what do the different decompositions have in common?
2. Which sets of gates are universal, and what do the others generate?
3. What does the geometry of the unitary group say about the size of a circuit?

They meet in the Lie algebra of the group: it decides what can be reached, and a metric on it measures how far away it is.

Live site: https://quantumresearch.center/unitary/

The repository is arranged like [quantumexperiments](https://github.com/Quantum-Research-Center/quantumexperiments).

## Branches

| Branch | What it covers |
| --- | --- |
| **Decompositions** | Two-level, cosine-sine and canonical two-qubit forms, recursive Cartan decompositions, multi-controlled gates, polynomial blocks, product formulas |
| **Universality** | Generic gates, entangling gates, deciding universality, classification of gate sets, matchgates, symmetric and transversal gates |
| **Approximation and exact synthesis** | Solovay–Kitaev, spectral gaps, inverse-free sets, exact Clifford+T synthesis, optimal and randomised methods, catalysts |
| **Size and depth of circuits** | Controlled-NOT counts, depth with ancillas, T-count, the unitary synthesis problem, explicit hard unitaries |
| **Geometry of the unitary group** | The Weyl chamber, Nielsen's geometry, equivalent metrics, curvature, cut points, growth of complexity, time-optimal control, Riemannian optimisation |
| **Lie algebras and randomness** | The Lie-algebra rank condition, classification of dynamical Lie algebras, barren plateaus, bosonic algebras, designs, pseudorandom unitaries, learning |

The [roadmap](roadmap.json) puts nine questions in order of work, from checks of recent claims to universality, geometry and cost.

## Statuses

| Mark | Status | Meaning |
| --- | --- | --- |
| ● | Established | Proved, derived or demonstrated, with a source |
| ◐ | Partial | Settled in some cases only |
| ◌ | Conjectured | Stated as a conjecture, not proved in general |
| ○ | Open | Posed as an unresolved question |
| ◇ | Claimed | A proposal or recent result, not yet independently confirmed |
| ✕ | No-go | Shown impossible, or the naive statement is false |

## How far the content has been checked

- Titles, authors and references come from Crossref and arXiv records, apart from a few old works whose entries were completed by hand.
- Recent and technical sources were read at the level of their abstracts, not in full. An evidence line marked "(Abstract)" rests on the abstract.
- Summaries of older works are from general knowledge of the literature.
- No proofs were re-derived. Preprints from 2026 are marked as claimed or described as preprints.
- Research directions are suggestions. Check for recent work before starting on one.

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | The two maps. The data line is written by `build_problems.py`; the rest is edited by hand |
| `claims.json` | The sources, and one claim or question per node with its status, limits and links |
| `trajectories.json` | For each node: overview, dated steps and outlook |
| `directions.json` | For each node: research directions |
| `roadmap.json` | The questions in order of work |
| `problems/` | One page per node, generated. Do not edit |
| `branches/` | `index.html` and `roadmap.html` are generated; pages of git branch X go in `branches/X/` |
| `project.json` | What this project says about itself on the center's research pages |
| `assets/` | Logo, icon and font |

## Building

Python 3 only, no dependencies:

```bash
python3 build_problems.py    # checks the data, then rebuilds problems/ and the data in index.html
python3 build_branches.py    # rebuilds branches/ (reads the branch list from origin)
```

Open `index.html` in a browser, or run `python3 -m http.server`.

## Adding a node

1. Add new sources to `papers` in `claims.json`.
2. Add the node to `claims` with a unique `id`, one of the branch keys `decompositions`, `universality`, `synthesis`, `cost`, `geometry` or `algebra`, a status and at least one paper.
3. Add its entries to `trajectories.json` and `directions.json` under the same id.
4. Run `python3 build_problems.py` and commit the data with the generated files.

## Licence

See [LICENSE](LICENSE).
