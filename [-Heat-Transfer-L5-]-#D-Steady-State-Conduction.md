
# Governing Equation and Boundary Conditions

## Governing Equation (Top -> Down ; Assumption and simplify)
* heat diffusion equation (in 2D or 3D )
* display in vector form
* for steady state dT/dt = 0
* k = const
* no heat generation

## Boundary Conditions
* const temperature (on object surface)
* const heat flux (on object surface)
* adiabatic  (on object surface) => special case of const heat flux
* heat convection  (on object surface)

# Analytical Solutions

* for example (Laplace eqaution) , is a PDE -> usually we use "Separation of variables" to solve it 
* detail Derivation can Refer to the textbook.

# Special Function Extension

*Sturm-Liouville

# Conduction Shape Factor

*S (Flat Surface , hollow round tube , hollow sphere , const temperature ...)

# Numerical method

* previous method , has simple geometry and pure boundary conditions, that we can calculate and get analytical solution.
* but realistic questions are complicated , that we have to apply numerical method to figure out.

1. get the numerical equation (有限差分法，有限元素法，邊界元素法，能量平衡法)
2. for example "energy balanced method"
3. energy balanced method - get interior points numerical equation
4. energy balanced method - get boundary numerical equation
5. energy balanced method - solve Simultaneous equations (format in array) => (1.reverse matrix 2.Gauess elimination 3. Gauss-Seidel)
6. energy balanced method - discussion (float and double's round-off-error => we have to discuss solution's converge conditions ...)
  