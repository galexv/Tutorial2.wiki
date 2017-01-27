#Exercise 1: Using parameters

This exercise is about linking to ALPSCore library and using `alps::params` objects.

The exercise code is in `step2_params/` subdirectory in your cloned tutorials directory.

1. Look at the [code](https://github.com/galexv/ALPSCore_Tutorial2/tree/master/step2_params)
   * [CMakeLists.txt](https://github.com/galexv/ALPSCore_Tutorial2/tree/master/step2_params/CMakeLists.txt)
   * [main.cpp](https://github.com/galexv/ALPSCore_Tutorial2/tree/master/step2_params/main.cpp)

## Hands-on part

2. Make sure that environment variable `ALPSCore_DIR` is pointing to the directory where ALPSCore is installed  (unless you have installed it via a system package manager).
3. Build the code:
   
   ```bash
   $ mkdir 000build
   $ cd 000build
   $ cmake ..
   $ make 
   ```
4. Run the code (using parameter file [params.ini](https://github.com/galexv/ALPSCore_Tutorial2/blob/master/step2_params/params.ini)):

  ```bash
   $ ./alpsdemo
   $ ./alpsdemo --help
   $ ./alpsdemo ../params.ini
   $ ./alpsdemo ../params.ini --help
   ```
1. Play with the different values of parameters.
1. Try to override them from the command line.
1. Change the program to make `--loud` parameter an integer,
with value `0` meaning "be quiet".

([Solution](https://github.com/galexv/ALPSCore_Tutorial2/blob/master/X_solutions/exercise05_item3/solution.diff))