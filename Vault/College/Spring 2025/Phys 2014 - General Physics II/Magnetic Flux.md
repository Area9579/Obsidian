___
##### Tags:
#Magnetism 

___
### Resources

https://www.youtube.com/watch?v=d29cETVUk-0

https://phys.libretexts.org/Bookshelves/University_Physics/Physics_(Boundless)/22%3A_Induction_AC_Circuits_and_Electrical_Technologies/22.1%3A_Magnetic_Flux_Induction_and_Faradays_Law#:~:text=The%20magnetic%20flux%20

![[22 - Magnetic Flux and Lenz's Law (annotated).pdf]]

### Equations
$\phi_{B}=B\cdot dA=\left|B\right|dA\cos\left(\theta\right)$ (Webers)

### Units
Webers = $\frac{V}{s}$

___
# What is magnetic flux?

Magnetic flux is similar to [[Electric Flux|electric flux]] in that it measures the component of a vector field passing through an area. The only difference is that its measuring the component of a magnetic vector field rather than an electric vector field.

Notation: Flux = $\phi$

___
# How do we calculate magnetic flux?

There are 3 variables that can make magnetic flux vary:

- Magnetic field strength
- Area
- Angle

Similar to [[Magnetic Force|magnetic force]], magnetic flux is calculated with a [[Dot Product|dot product]]. This means that the equation will return a vector parallel (or as parallel as it can be) to the two input vectors.

However, area isn't commonly defined as a vector. It usually doesn't have a direction.
For this case, we will define area as a vector normal to our desired area with a magnitude equivalent to the size of our area. This lets us check the difference between the angle of the magnetic field and the area easily.

Since a dot product uses $\cos\theta$, $\phi$ will be at its maximum when the area vector matches the direction of the magnetic field, and at its minimum when they are perpendicular.

![[Pasted image 20250417031520.png]]

> The direction of the area vector can be perpendicular whether its into the shape or out of the shape, but it truly doesn't matter as long as you analyze the situation correctly. I suggest choosing a direction that makes analysis as easy as it can be.

___
# How does flux change as an area (or magnetic field) moves?

The most important part of understanding magnetic flux is understanding how it changes as either the area or the magnetic field moves. For the purpose of this explanation, we'll be taking a look at a loop of wire passing through a magnetic field that looks like this:

![[Pasted image 20250417033320.png]]

At the loop's starting position, it is not experiencing a magnetic field, so $\phi$ = 0. However, it begins to enter the field and $\phi$ begins to change.

We know that $\phi$ starts at 0, but whether it goes up or down depends on the direction we chose for the area vector. Let's say that we chose an area vector that [[Vectors|points into the page]], like the magnetic field in this example. This means that in our case, flux would be increasing.

Loops of wire really hate when flux changes!

This is because when flux is changing (i.e. when an area experiences a different magnetic field), the electrons within it experience a [[Magnetic Force|magnetic force]] which pushes them to a new location until they find equilibrium. Electron movement induces a current, and a [[Magnetic Inductance|current flowing induces a magnetic field]]. This induced magnetic field ($B_{IND}$) will always oppose the change in magnetic field that the loop of wires is experiencing by definition

To rephrase: changes in a magnetic field will change the equilibrium of electrons in a loop of wires, and while those electron shift, a current is induced. And of course, a current running through wire will induce a magnetic field.

> TLDR: If flux is changing, a current is being induced 

___
# What is magnetic flux used for?

Flux is used to determine the induced current that a loop of wire experiences as it passes through various magnetic fields.

> If flux is changing, the loop will have an induced current.

This fact forms the basis of most methods of electricity generation, whether that's by fossil fuel combustion or more green methods.

___

