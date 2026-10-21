---
layout: homepage
---

## About me

I'm a third-year mathematics student at Princeton University, minoring in applied mathematics and computer science. I work on randomized algorithms for numerical linear algebra, especially randomly pivoted methods for low-rank approximation, and on tools for AI-assisted formal mathematics.

I do research with [Prof. Marc Aurèle Gilles](https://ma-gilles.github.io) in the Program in Applied and Computational Mathematics. In summer 2026 I worked with the UCLA expMath group, advised by Profs. Andrea Bertozzi and Terence Tao.

## News

- **[Sep. 2026]** New preprint with Marc Aurèle Gilles on convergence rates of randomly pivoted low-rank approximation, [on arXiv](https://arxiv.org/abs/2609.06287).
- **[Summer 2026]** Joined the UCLA expMath group; our knowledge graph work for Lean was featured at IPAM.
- **[May 2026]** Talk on numerical methods for radiative transport at the Texas A&M PDE Summer School.

## Research

### Randomized low-rank approximation

Randomly pivoted Cholesky, QR, and LU build low-rank approximations of a matrix by sampling its rows and columns at random. With Marc Aurèle Gilles, I proved convergence rates for these methods that depend on how quickly the matrix's singular values decay, including the best available bounds for randomly pivoted LU ([preprint](#rp-convergence)). We're now studying random sampling schemes for other factorizations and for linear system solvers.

In a directed reading project with Liu Zhang, I proved error bounds for low-rank approximations of kernels arising in Gaussian mixture models and tensor problems. I'm now applying ridge leverage score sampling to these kernels, with results in preparation for JMM 2027.

### Machine learning for numerical methods

With Rishabh Mohapatra and Tyler Pellek, I treated the restart parameter of GMRES(m) as an online reinforcement learning problem; compressed representations of the residual give policies competitive with fixed restarts ([paper](#gmres-rl)). At the Texas A&M PDE Summer School, our team proved well-posedness for the radiative transport equation, which models inertial confinement fusion, and built a solver combining streamline upwind Petrov–Galerkin with discrete ordinates ([slides](/pdfs/radiation_transport.pdf), [code](https://github.com/ryan-divan/radiation-transport)).

### AI for formal mathematics

With the UCLA expMath group, I built bipartite knowledge graph construction and completion in Neo4j to support autoformalization in Lean. The work was featured in Andrea Bertozzi's IPAM talk "Verification, Mathematics, and Algorithms in the Age of AI." Papers on knowledge graph construction and on LLM-assisted Lean formalization for PDEs are forthcoming.

## Publications

{% include publications.html %}

## Teaching and talks

- **Undergraduate course assistant**, Department of Mathematics, Princeton, Sep. 2025 to present. Office hours and problem sessions for Introduction to Analysis, Numerical Analysis, and Honors Linear Algebra.
- **Numerical methods for the radiative transport equation.** Texas A&M PDE Summer School, May 2026. [Slides](/pdfs/radiation_transport.pdf)

## Other work

- **[EVAL Gaming](https://evalgaming.com)**, co-founder and lead data analyst, 2024 to present. Standardized player evaluations for high school esports, built on statistical and machine learning models; clients include West Point.
- **Kachi**, with Mendocino Food Consulting, 2025. A web app scoring skincare products on efficacy, value, and markup; later exited to a client.

## Coursework

Graduate: Probability Theory (ORF 526), Information Theory (COS 585). Advanced undergraduate: The Probabilistic Method, Fluids and Computer-Assisted Proofs, Numerical Analysis, Reinforcement Learning, Algebra, Complex Analysis.
