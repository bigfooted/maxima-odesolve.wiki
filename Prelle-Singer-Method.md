Function: **prellesingerODE**

_prellesingerODE(ode,y,x,[options])_

Tries to find the explicit analytic solution of a linear or nonlinear first order ordinary differential equation by looking for invariant algebraic curves. returns the solution or false when the solution could not be found. In principle, the prelle-singer method can find the solution of the ODE if the solution is Liouvillian, i.e. it can be written in terms of a finite number of exponentials, integrals or algebraic functions.

optional arguments:

**'heuristics = {true,false}**

default value : true

if 'heuristics = true the Prelle-Singer method will first try some quick and simple heuristic methods to find the solution of the ODE. If this fails to find a solution, the method will continue with the Prelle-Singer method.


**'searchExponentialFactors = {true,false}**

default value : true

If 'searchExponentialFactors = true then the Prelle-Singer method will try to find exponential factors of the form exp(A/B). If this value is set to false, only elementary solutions of the ODE will be found.


**'convertImaginary = {true,false}**

default value : true

intermediate expressions can contain imaginary numbers. if 'convertImaginary=true, the prelle singer method will try to convert the expression to an expression that does not contain %i.


**'convertTrig = {true,false}**

default value : true

if 'convertTrig = true, then {sin,cos,csc,sec,cot} functions appearing in the ODE will be converted to tan

**'basisFunctions = [f1,f2,f3,...,fn]**

default value : []

use user-defined basis functions instead of the basis functions that are found by the Prelle-Singer method. 
For simple ODE's that do not contain transcendental or algebraic terms, the basis functions are for y'(x)=f(x,y) are [y,x]. for ODE's containing e.g. log(x), the basis functions are [y,x,log(x)].


global variables: 

**degreeboundf**

default value : 2

maximum degree of the trial polynomials for the invariant algebraic curves. Realistic values are 1,2,3,4. 

**degreeboundP, degreeboundQ **

default value : 4

maximum degree of the trial polynomials for the exponential factor. Realistic values are 1,2,3,4


**DEBUGFLAG**

default value : 1

prints all debugging messages with a value smaller than or equal to DEBUGFLAG. values range from 0 (no debugging output) to 5 (print everything). 


# Introduction
# the Prelle Singer Method for first order ODE's
# The implementation of Y.K. Man (1993)
# modifications: the exponential factor
# modifications: the Rational approach
# extension to nth order ODE's
# the ecstatic method 
# limit cycles