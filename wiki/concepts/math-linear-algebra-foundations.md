---
type: concept
flagged-updated: true
tags: [foundations, mathematics, linear-algebra]
created: 2026-07-11
updated: 2026-07-11
sources: ["[[mml-linear-algebra-formula-sheet-2026-07-11]]"]
---

# Linear Algebra Foundations

The prerequisite linear algebra behind the vault's ML maths — vectors, projections, bases, and eigen-decomposition ([[mml-linear-algebra-formula-sheet-2026-07-11]]). Every symbol here has a spoken form in [[math-symbols-reference]]; this page is the *explanation*. Written from first principles — no assumed memory of undergraduate algebra.

## Vectors, length, and the dot product

A **vector** is a list of numbers describing a direction-and-magnitude (an arrow from the origin). Its **length** (Euclidean norm) is

$$\lVert\mathbf r\rVert = \sqrt{\textstyle\sum_i r_i^2}.$$

In words: square each component, add them up, take the square root — Pythagoras in $n$ dimensions.

The **dot product** (a.k.a. **inner product** for the standard case) multiplies two vectors into a single number:

$$\mathbf r\cdot\mathbf s = \sum_i r_i s_i = \lVert\mathbf r\rVert\,\lVert\mathbf s\rVert\cos\theta.$$

Plain reading: it is both "multiply matching components and add" *and* "the two lengths times the cosine of the angle between them." Those being equal is the workhorse fact of the subject. Consequences: it is **commutative** ($\mathbf r\cdot\mathbf s=\mathbf s\cdot\mathbf r$), **distributive** over addition, scales with a scalar, and $\mathbf r\cdot\mathbf r=\lVert\mathbf r\rVert^2$. When $\cos\theta=0$ the vectors are **orthogonal** ($\mathbf r\perp\mathbf s$) — the dot product is a built-in perpendicularity test.

## Projections — "how much of one vector lies along another"

$$\text{scalar projection} = \frac{\mathbf r\cdot\mathbf s}{\lVert\mathbf r\rVert}, \qquad \text{vector projection} = \frac{\mathbf r\cdot\mathbf s}{\mathbf r\cdot\mathbf r}\,\mathbf r.$$

Plain reading: the **scalar** projection is the length of $\mathbf s$'s shadow cast onto the line of $\mathbf r$; the **vector** projection is that shadow as an actual arrow pointing along $\mathbf r$. Projections are the primitive operation behind least-squares fitting and [[math-symbols-reference|PCA]].

## Basis and span

A **basis** of a space is a set of $n$ vectors that (i) are **not** linear combinations of each other (linearly independent) and (ii) **span** the space (every point is *some* weighted sum of them). The space is then $n$-**dimensional**. The **span** of a set of vectors is simply everything you can reach by scaling and adding them. A basis is a minimal, non-redundant set of axes; coordinates are just the weights needed to build a point from the basis.

## Matrices as linear maps

A matrix $\mathbf A$ *acts on* a vector, sending $\mathbf r$ to a new vector $\mathbf r' = \mathbf A\mathbf r$. What makes the map **linear** is that it respects scaling and addition:

$$\mathbf A(n\mathbf r) = n(\mathbf A\mathbf r), \qquad \mathbf A(\mathbf r+\mathbf s) = \mathbf A\mathbf r + \mathbf A\mathbf s.$$

In words: transforming a stretched or summed vector is the same as stretching/summing the transformed pieces — no surprises, no curvature. Rotations, reflections, and scalings are all such maps; e.g. a clockwise rotation by $\theta$ is $\begin{pmatrix}\cos\theta&\sin\theta\\-\sin\theta&\cos\theta\end{pmatrix}$.

### Determinant and inverse (2×2)

$$\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc, \qquad \begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}.$$

Plain reading: the **determinant** is the factor by which the map scales area/volume (the same volume-scaling that reappears as the [[math-jacobian|Jacobian determinant]] in [[change-of-variables|change of variables]]); when it is zero the map squashes space flat and **no inverse exists**. The **inverse** undoes the map — and the formula blows up exactly when $ad-bc=0$.

## Change of basis

To re-express a vector in a new basis whose vectors are the columns of $\mathbf B$:

$$\mathbf B\mathbf r' = \mathbf r \quad\Longleftrightarrow\quad \mathbf r' = \mathbf B^{-1}\mathbf r,$$

where $\mathbf r'$ is the vector's coordinates *in the new basis* and $\mathbf r$ its coordinates in the original. A general transformation applied "in another object's frame" is sandwiched: $\mathbf r' = \mathbf E\,\mathbf T_{\mathbf E}\,\mathbf E^{-1}\mathbf r$ — change into the convenient basis, do the simple transformation there, change back.

## Orthonormal bases and Gram–Schmidt

A matrix is **orthogonal/orthonormal** when its columns are unit-length and mutually perpendicular; then the inverse is free — just the transpose:

$$\mathbf A^\top = \mathbf A^{-1}.$$

The **Gram–Schmidt process** manufactures an orthonormal basis (ONB) from any independent set $\{\mathbf v_1,\dots,\mathbf v_n\}$: normalise the first, then repeatedly subtract off the parts already covered and normalise the remainder,

$$\mathbf e_1=\frac{\mathbf v_1}{\lVert\mathbf v_1\rVert},\qquad \mathbf u_2=\mathbf v_2-(\mathbf v_2\cdot\mathbf e_1)\mathbf e_1,\qquad \mathbf e_2=\frac{\mathbf u_2}{\lVert\mathbf u_2\rVert},\ \dots$$

Plain reading: each new vector is stripped of everything the previous axes already explain (via [[#Projections — "how much of one vector lies along another"|projection]]), leaving a fresh perpendicular direction, which you then shrink to unit length.

## Eigen-decomposition

For a square matrix $\mathbf A$, an **eigenvector** $\mathbf x$ is a direction the map only stretches (never rotates), and its **eigenvalue** $\lambda$ is the stretch factor:

$$\mathbf A\mathbf x=\lambda\mathbf x \quad\Longleftrightarrow\quad (\mathbf A-\lambda\mathbf I)\mathbf x=\mathbf 0.$$

The second form has non-zero solutions only when $\det(\mathbf A-\lambda\mathbf I)=0$ — the **characteristic equation**, whose roots are the eigenvalues. Intuition and the ML uses (covariance structure, spectral norm) are in [[math-notation-and-foundations#Eigenvectors and eigenvalues|the eigenvectors section]]; eigenvectors are the backbone of PCA and the covariance $\Sigma$ of every Gaussian in the vault ([[gaussian-mixture-models]], [[variational-autoencoders]]).

### Application — PageRank via the power method

To find a matrix's **dominant** eigenvector (largest-eigenvalue direction), just apply it repeatedly to any starting vector: $\mathbf r_{i+1}=\mathbf L\mathbf r_i$ converges to it. PageRank does this on a web **link matrix** $\mathbf L$, with a **damping factor** $d$ for stability:

$$\mathbf r_{i+1}=d\,\mathbf L\mathbf r_i+\frac{1-d}{n}.$$

Plain reading: importance flows along links; iterating lets it settle into a steady-state ranking, and the $\frac{1-d}{n}$ term is a small uniform "teleport" that keeps the process from getting stuck.

Related: [[math-notation-and-foundations]], [[math-symbols-reference]], [[math-jacobian]], [[change-of-variables]], [[gaussian-mixture-models]].
