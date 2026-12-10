---
layout: page
title: Sparse Recovery of Poincare-Steklov Operators from Matrix-Vector Products
description: How can we represent relationships between boundary functions in elliptic systems?
img: assets/img/solutionmesh.png
importance: 1
category: Fast Numerical Methods
related_publications: false
---

This work makes up my undergraduate thesis submitted in December 2025, which can be downloaded here: [Thesis](/assets/pdf/Christian_Engman_Undergraduate_Thesis.pdf). Work is ongoing, specifically on the application of this method to domain decomposition methods, so updates and publication are hopefully forthcoming. \\

# Abstract

Poincare-Steklov operators arise from elliptic partial differential equations, representing
transformations between different types of boundary conditions. Poincare-Steklov operators and their discretizations are similar in structure to integral and differential operators, and the Neumann-to-Dirichlet map in particular resembles an elliptic solution operator. Previous work by Sch¨afer and Owhadi [11] has shown that the Cholesky factors of elliptic solvers in d spatial dimensions can be approximated to accuracy $\epsilon$ in $O(\log(N) \log d (N/\epsilon))$ matrix vector products. In this work, we give an algorithm that aims to similarly approximate the Cholesky factor of a Neumann-to-Dirichlet operator to $\epsilon$ accuracy in a logarithmic number matrix-vector products with the operator, accessed only as a black box using carefully chosen right-hand sides. We verify this cost-accuracy tradeoff empirically on several different problems. Additionally, we have found that our approximation can be applied to inverse problems arising from elliptic PDEs. Poincare-Steklov operators appear naturally in elliptic inverse problems, as they model information that can be measured only from the boundary of a physical domain. We have seen promising results when using our approximation as a stand-in for the exact operator when solving these inverse problems, typically with better performance compared to an optimal low-rank approximation derived from an equal number of matrix-vector products.

