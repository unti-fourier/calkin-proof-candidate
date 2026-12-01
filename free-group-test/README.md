# The Reduced Free Group Algebra as a Test for Nuclearity

Hikaru Awazu · December 1, 2026

A complex C*-algebra is nuclear if and only if its maximal and minimal tensor products with the reduced C*-algebra of the free group on two generators agree under the canonical comparison. No exactness, unit, or separability assumption is imposed on the left algebra. The proof uses exactness of the fixed right algebra to transport the comparison to left-normal representations of the bidual.

[Read the paper (PDF)](manuscript.pdf) · [Read the LaTeX source](manuscript.tex) · [Lean sources (ZIP)](free-group-test-lean-4.27.0.zip)

The PDF embeds the exact TeX and Lean source archive. The earlier criterion assuming exactness of the left algebra has been checked in Lean. The fixed free-group criterion for arbitrary complex C*-algebras was rebuilt from source with Lean 4.27.0. An independent import checked its statement and transitive axioms. It uses `propext`, `Classical.choice` and `Quot.sound`. The ZIP includes the dependency pins and steps to reproduce the check. The work was developed with GPT-6 and has not been peer reviewed.
