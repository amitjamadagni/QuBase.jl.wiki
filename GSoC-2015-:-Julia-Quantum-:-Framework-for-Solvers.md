# Julia Quantum : Framework for Solvers

### Contact Info

Name: Amit   
Email: bitsjamadagni@gmail.com   
Location/Timezone: India, GMT +5:30   
University: Birla Institute of Technology and Science-Pilani, India     

## Background:
### Motivation for the project:

I am a pre-final year undergraduate pursuing Masters in Mathematics along with Bachelors in Electronics and Electrical from BITS-Pilani, India. Being a Masters student in Mathematics I have been exposed to courses like Analysis, Algebra, Topology, Differential Geometry among many others. My interest for physics got me started with Quantum Mechanics, and this interest intensified as I started to realize the abstract nature of math being applied to develop axiomatic physical theories. Working with huge software libraries always inspired me to construct one from ground zero. I was in search of a library where I could put my efforts in this direction, and I came across Julia. As I searched further I was excited to see Julia Quantum package which had intersections with my interests and since then have tried to contribute to it.

### Programming Skills:

My journey with open source started with SymPy where I had fixed some bugs in Quantum physics module, my interest in Topological Quantum Computation introduced me to the low dimensional topological based ideas of Links/Knots which further led to a Google Summer of Code 2014 project for Sage Mathematical Software where I was involved in developing Computational Knot theory library. The project was based on python and it mainly dealt with conversions between various representations of Links/Knots, on the top of it there were few invariants implemented to distinguish between various Links/Knots. In addition my interest towards hardware allowed me undertake projects involving Raspberry Pi, the details of which could be found on my GitHub repo (Repo titles : PiSMS, Project). I had an opportunity to contribute to Julia and Julia Quantum in the form of enhancing few features. This project would further enhance my knowledge in various domains ranging from Quantum Mechanics to further understanding of Julia. 
 
* GitHub Profile : https://github.com/amitjamadagni
* GSoC 2014 : https://www.google-melange.com/gsoc/project/details/google/gsoc2014/amitjamadagni/5676830073815040
* GSoC 2014 blog : https://knotsknotted.wordpress.com/category/gsoc/
* Contribution to Julia : Implementation of ror! and rol! (https://github.com/JuliaLang/julia/pull/9822)         
* Contribution to Julia Quantum : Normalize to QuArray (https://github.com/JuliaQuantum/QuBase.jl/pull/15)           

---
# Title : Framework for Quantum Dynamics Solvers

### Project Synopsis : The main aim of the project is to achieve 

1. Framework to solve SE or ME by
    * Exponential solvers
    * ODE solvers (RK Methods)
    * Monte Carlo Wave Function Method
    * Steady State Methods

2. Paralleling the above tasks to achieve greater efficiency

3. Considering the dependency on other packages to an extent, in the course of development of this package, there might be features implemented in those as well.

---
# Details :

The main inspiration is to equip the library with solvers which are on par with QuTiP.

# Implementation Algorithms :
The implementation details can be broadly classified into pre and post parallelization. The pre parallelization phase would mainly deal with getting the basic algorithms and design work keeping in mind the parallelization that could be achieved. Once the base is set, I hope to work on parallelizing the implementation. Hamiltonian and the Master equation are used for propagation (Most of the theoretical  reference is from the QuTiP Documentation page [here] (http://qutip.org/docs/3.1.0/guide/guide-dynamics.html) and Python notebooks [here] (http://nbviewer.ipython.org/github/qutip/qutip-notebooks/tree/master/examples/) ). The main algorithmic construction is of the methods used for state evolution. 

* Exponential Solvers : There are two options :
  1. Port from QuTiP
  2. Use solver packages like [ExpmV.jl] (https://github.com/marcusps/ExpmV.jl) to implement the evolution.

* Differential Solvers : The implementation would use the solvers from [ODE.jl] (https://github.com/JuliaLang/ODE.jl) package.

* Monte Carle Wavefunction : The implementation would use the current implementation in QuDOS.jl package and also refer to QuTiP.

* Steady State equation : Various methods based out of QuTiP. 

The parallelization techniques can be achieved at certain level of abstraction. Some of the ideas are as follows :

*  Level of Abstraction --> Algorithmic (for example : Monte Carlo methods)

*  Level of Abstraction --> Type definitions (for example : `QuArray` based out of DArray or using the package [ParallelSparseMatMul.jl] (https://github.com/madeleineudell/ParallelSparseMatMul.jl) given the fact `QuArray`s are based on arrays.

---
# Design :
    
We have discussed the implementation design [here]   (https://github.com/JuliaQuantum/JuliaQuantum.github.io/issues/20)

```julia

abstract QuantumEquation

type SE <: QuantumEquation
    H::QuMatrix
end

type ME <: QuantumEquation
    H::QuMatrix
    c_ops::Vector{QuMatrix}
end

Ideas on making this a time Dependent type ?? (I had the idea of using map in types) 
```

The above types would create Schrodinger and Master Equation type which are further used in propagate.

```julia

Abstract QuantumPropagator

type QuantumMonteCarlo <: QuantumPropagator
    qe::QuantumEquation
    init_state::QuState
    ntraj::Int
    options (parallel techniques to be put in here)
    function QuantumMonteCarlo(qe::QuantumEquation, init_state::QuState, ntraj::Int, options)
              # state evolved through QuantumMonteCarlo as the return object 
end
```     

We could propagate using the following function which would return an instance of QuantumMonteCarlo

```julia
Propagate(qe::QuantumEquation, init_state::QuState, tlist, method=qmc)
       # this would return an instance of QuantumMonteCarlo defined above.

#on similar lines

Propagate(qe::QuantumEquation, init_state::QuState, tlist, method=RK)
       # this would return an instance of RK method for quantum state evolution.
``` 

# Prototypes :

At the end of the project, the results would look as follows :

Birth and Death of Photons in a Cavity.
 
Ref : QuTiP Example [here] (http://nbviewer.ipython.org/github/qutip/qutip-notebooks/blob/master/examples/example-photon_birth_death.ipynb) 

```ijulia

a = lowerop(5) 
H = a'*a 
b = LabelBasis(2,2,2,2,2)   
init_state = QuArray(b[2]) 
kappa = 1.0/0.129 
nth = 0.063      

c_ops = []
c_ops.append(np.sqrt(kappa * (1 + nth)) * rawcoeffs(a))
c_ops.append(np.sqrt(kappa * nth) * rawcoeffs(a'))

quantum_eqn = SE(H)
prop = Propagate(quantum_eqn, init_state, tlist, method=RK)
# prop has the evolved states at various values in tlist, evaluated using the RK-method.

# using the iterator interface we could get evolved states at particular time instances.
```
One of the aims would be to use `iterate` methods to get states at intermediate steps.

---
# Timeline :

Community Bonding Period :
* Thorough understanding of the various algorithms that need to be implemented.

* Enhance QuBase with necessary machinery i.e., additional operators (spin operators, pauli spin 1/2 operators) and Density Matrix implementation.

* Thorough understanding of the various packages to be used in the development of the solvers i.e., Parallelization techniques and packages based on it, ODE solver packages.

Goal : Complete the implementation of required machinery. This would play a very crucial role in setting the pace for the project. 

Week 1 - Week 3:

* Implementation of steady state solvers. This should setup the project as most of the machinery is already present or has been worked upon during the Community Bonding Period. Add sufficient testing machinery and document.

Goal : Complete implementation of steady state solvers with checks from QuTiP.

Week 4 - Week 5:

* Implementation of exponential methods, both time dependent and time independent. Tests and Documentation to be added. Start work on RK methods.

Goal : Complete implementation of exponential methods, start work on RK methods.

Week 6 - Week 7:

* Complete the implementation related to RK methods. Tests and Documentation to be added.

Goal : Complete implementation related to RK methods, start work on Quantum Monte Carlo.

Week 8 - Week 10:

* Complete the implementation related to Quantum Monte Carlo methods including tests and documentation.

* Start work on the parallelization and optimization of currently implemented methods.

Goal : Complete implementation of Quantum Monte Carlo methods. Focus on efficiency and parallelization techniques.

Week 11 - Week 13:

* Focus on efficiency and complete the work related to parallelization.

Goal : Efficiency of the implemented algorithms and parallelization techniques.

Week 14:

* Work on the documentation, fixing bugs and polishing the work to be ready for Master.

---
### Post GSoC :
I would love to continue contributing to Julia Quantum :)