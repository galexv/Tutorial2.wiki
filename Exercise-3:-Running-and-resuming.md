#Exercise 3: Running and resuming

This exercise is about checkpointing [[our MC calculation|Exercise 2: Simple Monte Carlo]].

The idea is to save the simulation results in an HDF5 file at the end of a simulation, and be able to restore the results and continue the simulation later.

The exercise code is in `step5_pi_checkpoint/` subdirectory in your cloned tutorials directory.

1. Look at the [code](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step5_pi_checkpoint).
      
   The code is split into several files:
   * [CMakeLists.txt](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step5_pi_checkpoint/CMakeLists.txt)
   * Main program [main.cpp](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step5_pi_checkpoint/main.cpp)
   * Header file, declaring our simulation class [simulation.hpp] (https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step5_pi_checkpoint/simulation.hpp)
   * The simulation code  [simulation.cpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step5_pi_checkpoint/simulation.cpp)

1. Have a look at the [differences that we added to have checkpoints](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_4_5.diff):

   * [main.cpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_4_5.diff#L8)
   * [simulation.hpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_4_5.diff#L109)
   * [simulation.cpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/talk/diffs/diff_4_5.diff#L50)

## Hands-on part

1. Build the code:
   
   ```bash
   $ mkdir 000build
   $ cd 000build
   $ cmake ..
   $ make 
   ```
1. Run the code. There is an error: find and fix it!

1. Build and run the corrected code (note more options available!)

  ```bash
   $ ./alpsdemo
   $ ./alpsdemo --help
   $ ./alpsdemo --step 1 --timelimit 5
   ```
   Note new files appear:
   * `*.out` file contains simulation results.
   * `*.clone.h5` file contains checkpoint.

1. Restore the checkpoint and run for 10 more seconds:
   ```bash
   $ ./alpsdemo alpsdemo.clone.h5 --timelimit 10
   ```
   Note:
   * compulsory `--step` is read from the checkpoint.
   * parameters can be overridden (like `--timelimit`).

([Solution](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/X_solutions/exercise08_item2/solution.diff))

