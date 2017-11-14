Welcome to the CSCS production wiki!

This is the CSCS Production Repository on the GitHub, with the list of CSCS production builds and [EasyBuild](https://hpcugent.github.io/easybuild) configuration files.

Please check the [CSCS User Portal](https://user.cscs.ch) for details on how to use the [EasyBuild framework at CSCS](https://user.cscs.ch/scientific_computing/code_compilation/easybuild_framework).

## How to submit a pull request:

* add the EasyBuild configuration files to a __new branch__, including __all the required dependencies__
* create and __assign yourself a pull request__ following this policy for the title:
  1. the title __must match a supported system__ in the list `daint dom kesch leone monch`, otherwise the build will fail immediately (you can enclose the system names in square brackets for the ease of reading, although this is not a strict  requirement)
  1. if the title matches `WIP` ("Work In Progress"), then the test build will fail immediately, as work in progress is not supposed to be tested; 
  1. Dom and Piz Daint can test both software stacks `-gpu`and `-mc` at once: 
    - if the title matches only `${system}-gpu` or `${system}-mc`, only that software stack will be used: 
      * `[dom-gpu] NAMD` will build using `-gpu`, `[dom-mc] NAMD` will use `-mc`
    - if the title matches both or none, then both will be used, one after another in a loop: 
      * `[dom] NAMD` will build using both `-gpu` and `-mc` in a loop, same as `[dom-gpu,dom-mc] NAMD`
* the CSCS Jenkins project `TestingEB` will test the build of new EasyBuild recipes with respect to the master
* if the build is successful, you should __ask for a review__: the pull request will only be merged when approved 
* (CSCS only) for production builds, please update the appropriate production build list [here](https://github.com/eth-cscs/production/tree/master/jenkins-builds)