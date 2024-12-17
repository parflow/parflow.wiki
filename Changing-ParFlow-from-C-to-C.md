ParFlow has historically used C as the primary development language.   Support for compiling the source code with C++ has been worked on to support SAMRAI and CUDA.   Some C++ external libraries have been used in the development of utilities included in PFTOOLS.

The development team is considering moving ParFlow from C to C++. What does this mean for ParFlow development:

* We are NOT attempting a massive rewrite, this would be an incremental change.
* C++ would replace the C compiler as the main compiler used for ParFlow code.
* Developers would be allowed to begin to use C++ for new features and refactoring
* Developers are allowed to use C++ libraries.


# Open Questions

* Initial responses have been positive, have we reached consensus
* What version of C++?, need to decide on version
  * C++20 seems safe
  * C++23 ??
    * C++23 was published in 2024
    * GCC 11 has some support for C++23 features
  * C++26,  This is too new.
  * Should we go with C++20?

* PFTOOLS development?
  * The Python/TCL bindings should stay in C (??)
  * Developers can use C++ and link with C++ libraries.
  * Propose deferring converting PFTOOLS for a second phase.

# Implementation Plan

* Final ParFlow 1.X release using C would be done in Jan 2025
* ParFlow version bumped to 2.0 to signify this as a major change, also we have been at 1.X for 30+ years.
* CMake and file suffix renamings would be done in 2.0 to use C++ for all of pfsimulator code.
* Keep embedding API as C wrappers to make embedding ParFlow in Fortran and other languages easy.
  * C is can be called from most languages so is better embedding API language.
* ParFlow 2.0 release in July time frame.



