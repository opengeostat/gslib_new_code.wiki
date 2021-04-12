Acorni is part of the core GSLIB library. It contains the function `acorni` that generates and generates random numbers. 

This is considered not parallel safe and it is considered deprecated. Use instead `RANDOM_NUMBER`, which is a built-in Fortran 90 subroutine and is documented at https://gcc.gnu.org/onlinedocs/gcc-10.3.0/gfortran/RANDOM_005fNUMBER.html#RANDOM_005fNUMBER. To use with seed number you need to call `RANDOM_SEED`, documented at https://gcc.gnu.org/onlinedocs/gcc-10.3.0/gfortran/RANDOM_005fSEED.html#RANDOM_005fSEED. 

To use in OpenMP you need to keep in mind that each tread has its own random number state. 

see also https://software.intel.com/content/www/us/en/develop/documentation/fortran-compiler-oneapi-dev-guide-and-reference/top/language-reference/a-to-z-reference/q-to-r/random-number.html

Example: 

    program test_random_number
         REAL :: r(5,5)
         CALL RANDOM_NUMBER(r)
    end program

see also `RANDOM_INIT` at https://gcc.gnu.org/onlinedocs/gcc-10.3.0/gfortran/RANDOM_005fINIT.html#RANDOM_005fINIT