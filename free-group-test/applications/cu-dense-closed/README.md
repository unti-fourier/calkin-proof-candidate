# A Cuntz semigroup test for nuclearity using the reduced free group algebra

Hikaru Awazu · December 2, 2026

Write $\operatorname{Cu}(B)$ for the Cuntz semigroup of $B$ and fix $D=C_r^*(\mathbb F_2)$. When the closed points are dense in the primitive ideal space of a complex C*-algebra $A$, each of the following characterizes nuclearity of $A$.

- The Cuntz semigroups of $A\otimes_{\max}D$ and $A\otimes_{\min}D$ are abstractly isomorphic.
- The lattices of all closed two-sided ideals of the two tensor products are order-isomorphic.

The result applies to nonunital and nonseparable algebras and requires no exactness hypothesis on $A$. The proof identifies the kernel of the comparison map as the intersection of the maximal proper closed ideals of the maximal tensor product. In the spatial tensor product that intersection is zero. The final implication uses the [fixed free-group nuclearity test](../../manuscript.pdf).

| Document | PDF | Source |
| --- | --- | --- |
| English paper | [Read the paper](manuscript-en.pdf) | [LaTeX](manuscript-en.tex) |
| 日本語の短い解説 | [Cuntz semigroup による核性判定](kaisetsu-ja.pdf) | [LuaLaTeX](kaisetsu-ja.tex) |
| Lean 4.27.0 formalization | | [Pinned sources, manifest and reproduction instructions](lean-source.zip) |

Each PDF carries its own TeX source as a standard file attachment. To recover it, run `pdfdetach -savefile manuscript-en.tex -o extracted-en.tex manuscript-en.pdf` or the corresponding command for `kaisetsu-ja.tex`. Compare the extracted file with the separate TeX download. The [SHA-256 manifest](SHA256SUMS) covers both PDFs, both TeX sources, this guide and the Lean archive.

## Formal verification

The main declaration is `Calkin.CuFixedTestApplication.nuclearAt_iff_cuIso`. The all-ideals correspondence is `Calkin.CuFixedTestApplication.closedIdealsEquiv`. The classes are positive Cuntz classes of the compact stabilization. Their addition is the block sum. The formal isomorphism preserves zero, addition and order, and hence all existing increasing sequential suprema. The usual Cuntz semigroup has suprema for every increasing sequence. An independent general construction of those suprema (axiom O1) is outside the scope of this verification.

For reproduction, extract the Lean ZIP into an empty directory, run `python3 verify_sources.py`, then follow its README to build the pinned sources and check the types and transitive axioms. The final application layer was recompiled in a fresh output directory against its checked dependencies. Its audit covered 412 declarations in 22 modules. The archive was checked against those sources and their import closure. A combined rebuild of the entire distributed archive was not repeated during packaging.

The English paper compares this single-factor criterion with Ivanescu and Kučerovský’s [2019 Question 6.3](https://nyjm.albany.edu/j/2019/25-20.html) and their [2021 weak Cu-nuclearity condition](https://nyjm.albany.edu/j/2021/27-36.html). The literature and catalogue checks establish the scope of that comparison. Priority for this formulation is unconfirmed.

The work and accompanying exposition were developed with GPT-6. The paper has not been peer reviewed.
