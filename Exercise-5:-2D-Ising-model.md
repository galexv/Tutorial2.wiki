#Exercise 5: 2D Ising model

This exercise is about looking at a (more or less) "real world" physics simulation code.

The exercise code is in `step7_ising/` subdirectory in your cloned tutorials directory.

1. Look at the [code](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step7_ising).
      
   The code is split into several files:
   * [CMakeLists.txt](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step7_ising/CMakeLists.txt)
   * Main program [main.cpp](https://github.com/galexv/ALPSCore_Tutorial2/tree/shortened/step7_ising/main.cpp)
   * Header file, declaring our simulation class [ising.hpp] (https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step7_ising/ising.hpp)
   * The simulation code  [ising.cpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step7_ising/ising.cpp)
   * A header for an auxiliary data type [storag_type.hpp](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/step7_ising/storage_type.hpp)

[ **TODO** Describe parts of the code ]

## Hands-on part

1. Build the code:
   
   ```bash
   $ mkdir 000build
   $ cd 000build
   $ cmake ..
   $ make 
   ```
1. Run the code, play with various parameters. You may want to make a parameter file!

  ```bash
   $ ./ising2_mc
   $ ./ising2_mc --help
   .......
   $ ./ising2_mc params.ini
   ```
 
1. Try to restore from checkpoints, see how statistics builds up.
   ```bash
   $ mpiexec -n 2 ./ising2_mc params.clone.h5
   ```
1. Parallelize the code!
   
   Remember the steps:
   1. Initialize MPI environment.
   1. Use `alps::mcmpiadapter` template.
   1. Use the parallel parameter constructor.
   1. Make sure each rank has its own checkpoint file.
   1. Use the parallel simulation constructor.
   1. Make sure only the master process outputs the results.

([Solution](https://github.com/galexv/ALPSCore_Tutorial2/blob/shortened/X_solutions/exercise10_item1/solution.diff))