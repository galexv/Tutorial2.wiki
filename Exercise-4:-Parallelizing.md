#Exercise 4: Parallelizing

This exercise is about parallelizing [[our MC calculation|Exercise 3: Running and resuming]].

The idea is to run multiple parallel Markov chains using MPI.

The exercise code is in `step6_pi_mpi/` subdirectory in your cloned tutorials directory.


1. Look at the [code](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step6_pi_mpi).
      
   The code is split into several files:
   * [CMakeLists.txt](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step6_pi_mpi/CMakeLists.txt)
   * Main program [main.cpp](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step6_pi_mpi/main.cpp)
   * Header file, declaring our simulation class [simulation.hpp] (https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step6_pi_mpi/simulation.hpp)
   * The simulation code  [simulation.cpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step6_pi_mpi/simulation.cpp)

1. Have a look at the [differences that we added to parallelize](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff).

   * [Using a simulation class adapter](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff#L15)
   * [Initialized MPI environment](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff#L17)
   * [Used "parallel constructor" for parameters](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff#L26)
   * [Used parallel constructor for the simulation](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff#L37)
   * [Every parallel process has its own checkpoint file](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff#L41)
   * [Use results and print only from master](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_5_6.diff#L41)

   Note that the only changed file is `main.cpp`!

## Hands-on part

1. Build the code:
   
   ```bash
   $ mkdir 000build
   $ cd 000build
   $ cmake ..
   $ make 
   ```
1. Run the code using different number of processes, with timing:

  ```bash
   $ ./alpsdemo
   $ ./alpsdemo --help
   $ time -p mpiexec -n 1 ./alpsdemo --step=1 --timelimit=5
   $ time -p mpiexec -n 2 ./alpsdemo --step=1 --timelimit=5
   ```
   and compare user and wall-clock times. Also compare the number of MC steps.

1. Observe checkpoint names:

  ```bash
   $ ls -l *.h5*
  ``` 
 
1. Try to restore from checkpoints, see how statistics builds up.
   ```bash
   $ mpiexec -n 2 ./alpsdemo alpsdemo.clone.h5
   ```
