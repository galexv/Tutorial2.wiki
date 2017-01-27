#Exercise 2: Simple Monte Carlo

This exercise is about creating a simple Markov chain Monte Carlo (MC) program to calculate _π_ .

The exercise code is in `step4_pi/` subdirectory in your cloned tutorials directory.

The idea is to generate a Markov chain with steps always accepted within a unit square, and always rejected otherwise. We want to find the mean value of the objective function that is always _1_ inside the circle inscribed in the square, and always _0_ outside it (see [the picture](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/square-circle.svg)). The mean value should approach _π/4_. In the program, we will multiply it by 4 to get _π_.

In a Monte Carlo simulation, you have a problem of collecting measurement that have significant autocorrelation, and then do operations on them with the correct propagation of error bars. To simplify this task, ALPSCore provides _accumulators_. There are several of them:

1. Mean only (cheapest, least useful): `MeanAccumulator<double>`
1. No binning  (cheap, no autocorrelation info): `NoBinningAccumulator<double>`
1. Full binning (most expensive, autocorrelation, error propagation): `FullBinningAccumulator<double>`
1. Log binning (less memory demanding, no error propagation): `LogBinningAccumulator<double>`

(You can replace `<double>` with `<float>` or with a vector, `< std::vector<double> >` or `< std::vector<float> >`, for vector observables.)


Look at the [code](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step4_pi).
      
   The code is split into several files:
   * [CMakeLists.txt](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step4_pi/CMakeLists.txt)
   * Main program [main.cpp](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step4_pi/main.cpp)
   * Header file, declaring our simulation class [simulation.hpp] (https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.hpp)
   * The simulation code  [simulation.cpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp)

[ **TODO** : code description ]

1. The [simulation class `MySimulation`](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.hpp#L6) in `simulation.hpp`: must inherit from `alps::mcbase`
1. [These 4 methods](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.hpp#L25) must be defined: `update()`, `measure()`, `fraction_completed()`, and a static `define_parameters(parameters_type&)`.
1. The simulation itself is defined in `simulation.cpp`. First, problem-specific methods: [`is_inside_area()`](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp#L4) to govern acceptance/rejection, [`objective_function()`](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp#L10) to count hits.
1. [Constructor](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp#L16) reads and saves simulation parameters.
1. [`update()`](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp#L28) does Monte Carlo steps.
1. [`measure()`](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp#L47) updates observables
1. [`define_parameters()`](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step4_pi/simulation.cpp#L60) is needed to define a simulation-specific parameters.

## Hands-on part

1. Build the code:
   
   ```bash
   $ mkdir 000build
   $ cd 000build
   $ cmake ..
   $ make 
   ```
1. Run the code:

  ```bash
   $ ./alpsdemo
   $ ./alpsdemo --help
   ```
1. Play with the different time limits:

   ```bash
   $ ./alpsdemo --timelimit=5
   $ ./alpsdemo --timelimit=10The exercise code is in `step4_pi/` subdirectory in your cloned tutorials directory.


   ```
1. Run with different step sizes, compare autocorrelation lengths.

   ```bash
   $ ./alpsdemo --step=1
   $ ./alpsdemo --step=10
   $ ./alpsdemo --step=0.1
   ```

1. Replace `FullBinningAccumulator` to `NoBinningAccumulator`. Observe a compilation error. Fix it.
1. Run with low or high step length and see the underestimated error bars.
1. (_Optional, extra credit_) Add measurements using different accumulators: `MeanAccumulator`, `NoBinningAccumulator`, `LogBinningAccumulator`, `FullBinningAccumulator`; compare the results.

([Solution](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/X_solutions/exercise07_item4/solution.diff))

