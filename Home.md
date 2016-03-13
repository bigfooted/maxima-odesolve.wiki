maxima-odesolve: a collection of ODE solvers for the maxima CAS, see http://maxima.sourceforge.net/

The purpose of this package is to provide general solver for linear and nonlinear ordinary differential equations using a systematic approach. 

## current: 
**kovacic.mac** 
Kovacic algorithm for solving second order linear ODE's with Liouvillian solutions. This algorithm is now part of maxima. This code is based on Smith (1984) and Saunders (1981) .

**prellesinger.mac**
The Prelle Singer method for solving first order ODE's that have solutions containing elementary functions. This code is based on Shtokhamer (1988) and Man (1993).

## To add: 

**separable.mac**
A solver for separable first order ODE's that is not based on pattern matching, based on the paper of Cid

**odetype.mac**
determines the type of first order ODE (separable, homogeneous, etc.)

**genus.mac**
determines the genus of the equation

**Lie.mac**
symmetry method based on paper of Kolokolnikov to solve first order ODE's

**odesystem.mac**
solves system of linear first order ODE's

**rifsimp.mac**
rewrite system of partial differential equations to simplified involutive form (needed for symmetry analysis)

**prellesinger.mac** 
The prelle-singer algorithm for first order ODE's whose solution can be written in terms of elementary functions
