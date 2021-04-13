Acorni is part of the core GSLIB library. It contains the function `acorni` that generates and generates random numbers. 

This is considered not parallel safe and it is considered deprecated. Use instead `RANDOM_NUMBER`, which is a built-in Fortran 90 subroutine and is documented at https://gcc.gnu.org/onlinedocs/gcc-10.3.0/gfortran/RANDOM_005fNUMBER.html#RANDOM_005fNUMBER. To use with seed number you need to call `RANDOM_SEED`, documented at https://gcc.gnu.org/onlinedocs/gcc-10.3.0/gfortran/RANDOM_005fSEED.html#RANDOM_005fSEED. 

To use in OpenMP you need to keep in mind that each tread has its own random number state. 

see also https://software.intel.com/content/www/us/en/develop/documentation/fortran-compiler-oneapi-dev-guide-and-reference/top/language-reference/a-to-z-reference/q-to-r/random-number.html

see also `RANDOM_INIT` at https://gcc.gnu.org/onlinedocs/gcc-10.3.0/gfortran/RANDOM_005fINIT.html#RANDOM_005fINIT. Only works for gfortran 9 or above (2018 std) and it is intended for coarrays. 

This example always produces the same sequence of random numbers in each run, for each tread. The trick is using the same seed. However, I don know how to produce a different sequence of a random numbers in each tread, with its own private seed.

``` Fortran
program test_random_number

    use OMP_LIB
    real :: r(5)
    integer, allocatable :: seed(:)
    integer :: n
    
    call random_seed(size = n)
    allocate(seed(n))
    seed = 878768768

    !$OMP PARALLEL
        
        call random_seed(put=seed)
        call random_number(r)

        print *, 'Hello from process: ', OMP_GET_THREAD_NUM(), r


    !$OMP END PARALLEL
    
    
end program
``` 
The output is

```
 Hello from process:            5  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            1  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            6  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            7  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            4  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            0  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            2  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
 Hello from process:            3  0.334234238      0.642744005      0.283221900      0.998922229      0.924292505
```

TODO: see how to generate "independent" random sequences for each tread. 


