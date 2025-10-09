Here I will review the implementation of the `division_prototype()` function, sharing two perspectives: 
1. we are given a correct `c++` (sub)program which implements – free of undefined behavior – the Euclidean Algorithm for (a model of) a polynomial ring $R[X]$ (tested only) over (a model of) the field of reals $R = \mathbb{R}$, and 
2. we desire to but do not yet have such a program as described in 1. 

## 1. Hindsight is 20/20
A peek at the function signature
```cpp
template<experimental::concepts::field_element_c_weak R = double,
         std::size_t M,
         polynomial_nttp<R, M> a_of_x,
         std::size_t N,
         polynomial_nttp<R, N> b_of_x>
constexpr auto division_prototype()
noexcept
{ /* ... */ }
```
might cause various reactions not described here. In particular two of the NTTPs are themselves `polynomial_nttp`s over our "field" $R$. Unlike with the other binary operations over $R[X]$, addition, subtraction, and multiplication, which are all implementable as operator overrides `operator+(/* ... */)`, `operator-(/* ... */)`, and `operator*(/* ... */)`, respectively, _**we actually have to look at the coefficients of the polynomials in order to determine the correct degree of the quotient and remainder**_; in each of the other operations, knowing the degrees of each polynomial is sufficient to determine the degree of the sum, difference, or product, respectively. It is for this reason why `operator/(/* ... */)` is either too tricky for this author to figure out, or is simply not doable having chosen an NTTP-parametrized data structure (if there is anyone out there who can show otherwise, I and many others would love to know 🙂) such that one particular NTTP _**is**_ the degree of the polynomial, which is `std::size_t` in this case, having chosen `std::array<typename, std::size_t>` to represent polynomials.

So, again, with division given by the Euclidean algorithm 
- the exact degrees of the quotient and remainder are known after the algorithm is completed
- we (or rather, the compiler) need(s) to know the degrees in order to know which NTTP-parametrized data structures to return
- a `c++` function cannot have `constexpr` function arguments
  - spoils the possibility of binary-operator-like syntax such as `operator/(polynomial_nttp dividend, polynomial_nttp divisor)`
  - forces a choice like adding the dividend and divisor as NTTPs (seen above)

having made this choice, we can wrap the Euclidean algorithm inside an immediately-invoked lambda which we call `sizes_and_oversized_arrays_q_and_r`, a `constexpr` `std::pair` containing the degrees of `q` and `r` as well as `q` and `r` stored in temporary, oversized `std::array`s. With this `std::pair`, `sizes_and_oversized_arrays_q_and_r` 
- we (the compiler) can create right-sized `std::array`s, since the degrees of `q` and `r` are known to the compiler by this point
- we can feed the coefficients stored in the oversized `std::array`s into the right-sized ones
- the compiler knows the sizes of the `std::array`s it will return from `division_prototype()` and can deduce the return type, hence our use of `auto`

(This reduction from oversized arrays to properly sized ones is a method I learned from Jason Turner's Constexpr 2-step, mentioned in the readme.) The `division_prototype()` compiles, and produces the correct behavior.

## 2. Let's do `constexpr` polynomial division
How hard can it be? Seems like a fun exercise, and a nice bonus is that, if the program compiles, it will be free of undefined behavior (so long as we steer free of language UB, such as violating the `std::views::filter` predicate as recent as `c++23`, I believe). 

(to return)