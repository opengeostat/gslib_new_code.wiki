Acorni is part of the core GSLIB library. It contains the function `acorni` that generates and generates random numbers. 

This is considered not parallel safe and it is considered deprecated. Use instead `RANDOM_NUMBER`, which is a built-in thread safe Fortran 95 subroutine and is documented at https://gcc.gnu.org/onlinedocs/gcc-4.7.1/gfortran/RANDOM_005fNUMBER.html. To use with seed number you need to call `RANDOM_SEED`, documented at https://gcc.gnu.org/onlinedocs/gcc-4.7.1/gfortran/RANDOM_005fSEED.html#RANDOM_005fSEED. 

see also https://software.intel.com/content/www/us/en/develop/documentation/fortran-compiler-oneapi-dev-guide-and-reference/top/language-reference/a-to-z-reference/q-to-r/random-number.html

Example: 
          program test_random_number
            REAL :: r(5,5)
            CALL init_random_seed()         ! see example of RANDOM_SEED
            CALL RANDOM_NUMBER(r)
          end program

see also `RANDOM_INIT` at https://gcc.gnu.org/onlinedocs/gfortran/RANDOM_005fINIT.html#RANDOM_005fINIT