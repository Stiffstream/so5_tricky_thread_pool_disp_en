# What is it?

This is a demo of the creation of own thread_pool dispatcher for SObjectizer-5.8.
This dispatcher uses own demands sheduling policy. The full description of this example can be found [here](https://github.com/Stiffstream/sobjectizer/wiki/SO-5.8-Tutorials-TrickyThreadPool-Intro).

There are two examples inside the repository:

* adv_thread_pool_case. Uses the standard adv_thread_pool-dispatcher from SObjectizer;
* tricky_disp_case. Uses own tricky thread_pool-dispatcher.

# How to get and try?

Since switching to SO-5.8.7 it is necessary to use a C++ compiler with support for C++20.

CMake is required for obtaining dependencies and building the project.

```sh
git clone --depth 1 https://github.com/Stiffstream/so5_tricky_thread_pool_disp_en
cd so5_tricky_thread_pool_disp_en
mkdir cmake_build
cd cmake_build
cmake ..
cmake --build .
```

The complied example should be inside `bin` subfolder.

