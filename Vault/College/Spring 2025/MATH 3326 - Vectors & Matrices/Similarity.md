

---
### Tags: 

#LinearAlgebra 

---
### Resources: 

https://textbooks.math.gatech.edu/ila/similarity.html
https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/study-materials/


---
# What does it mean for matrices to be similar?

Two matrices are similar if they do the same thing but in a different coordinate system. Thus:

> Two $n$ x $n$ matrices A and B are _similar_ if there exists an invertible $n$ x $n$ matrix C such that $A=CBC^{-1}$. 

*Note: Similarity does not relate to row equivalence. Two matrices can be row equivalent without being similar*
	
---

# How does taking the power of a matrix relate to similarity?

By the equation $A=CBC^{-1}$, if we want $A^{n}$ :

> $A^2=$ $A\cdot A=A\cdot CBC^{-1}$
> As $A=CBC^{-1}$, $A\cdot A=CBC^{-1}\cdot CBC^{-1}$
> $A\cdot A=CB\left(C^{-1}C\right)BC^{-1}$
> $A^2=CB^2C^{-1}$

In fact, $A^{n}=CB^{n}C^{-1}$.

---
# How can we identify similar matrices?

> Similar matrices will have the same eigenvalues, trace, and determinant. HOWEVER: Matrices with the same trace & determinants are not necessarily similar.


