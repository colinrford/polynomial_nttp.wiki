Here I will review the implementation of the `division_prototype()` function, sharing two perspectives: 
1. we are given a correct `c++` (sub)program which implements – free of undefined behavior – the Euclidean Algorithm for (a model of) a polynomial ring $R[X]$ (tested only) over (a model of) the field of reals $R = \mathbb{R}$, and 
2. we desire to but do not yet have such a program as described in 1. 


## 1. Hindsight is 20/20
A quick peek at the function signature
```cpp
// R needs to be a field
template<typename R = double,
         std::size_t M,
         polynomial_nttp<R, M> a_of_x,
         std::size_t N,
         polynomial_nttp<R, N> b_of_x>
constexpr auto division_prototype()
noexcept
{ /* ... */ }
```
might cause various reactions not described here. In particular two of the NTTPs are themselves `polynomial_nttp`s over our "field" $R$. Unlike with the other binary operations over $R[X]$, addition, subtraction, and multiplication, which are all implementable as operator overrides `operator+(/* ... */)`, `operator-(/* ... */)`, and `operator*(/* ... */)`, respectively, _**we actually have to look at the coefficients of the polynomials in order to determine the correct degree of the quotient and remainder**_; in each of the other operations, knowing the degrees of each polynomial is sufficient to determine the degree of the sum, difference, or product, respectively. It is for this reason why `operator/(/* ... */)` is either too tricky for this author to figure out, or is simply not doable having chosen an NTTP-parametrized data structure (if there is anyone out there who can show otherwise, I and many others would love to know 🙂) where one particular NTTP _**is**_ the degree of the polynomial, which is `std::size_t` in this case, having chosen `std::array<typename, std::size_t>` to represent polynomials.

If we need to know the coefficients of the dividend and divisor in order to **compute** the degree of the quotient and remainder
