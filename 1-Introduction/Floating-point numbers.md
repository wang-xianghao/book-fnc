## Exercise 1.1.1

**(a)** We can divide the range $[1/2,4]$ into the following ones:
* $[1/2,1) = [1,2)\times 2^{-1}$
* $[1,2) = [1,2)\times 2^0$
* $[2,4) = [1,2]\times 2^1$
* $\{4\}=\{1\times 2^2\}$

The first three ranges have $2^d$ elements each, while the last contains a single element. Thus, there are $3\times2^d+1$ elements of $\mathbb{F}$ in the range $[1/2,4]$. Wtih $d=4$, there are $49$ elements.


**(b)** The real number $1/10$ is in the range $[1/16,1/8) = [1,2)\times 2^{-4}$. We know the significand ${1+f\approx 0.1 \div 2^{-4}}$, so $f\approx0.6$. From multiples of $1/{2^d}=1/16$, we find $9/16$ and $10/16$ next to $0.6$. Since $|9/16-0.6|=0.0375$ and $|10/16-0.6|=0.025$, we get $(1+10/16)\times 2^{-4}$.

**(c)** For a fixed exponent, the space between two adjacents is $2^{n-d}$. We need to make the space large enough to jump over some integers. With $2^{n-d} > 1$, $n>4$. Then, we set the exponent $n=5$. Thus, the smallest positive integer out of $\mathbf{F}$ is $2^5+1=33$.

## Exercise 1.1.2

**Right to left:** We rewrite $fl(x)=x(1+\epsilon)$ as $\frac{fl(x)-x}{x}=\epsilon$, which implies $|\frac{fl(x)-x}{x}|=|\epsilon| \le \frac{1}{2}\epsilon_{mach}$.

**Left to Right:** Let $\epsilon=\frac{fl(x)-x}{x}$, then $|\epsilon|=|\frac{fl(x)-x}{x}| \le \frac{1}{2}\epsilon_{mach}$. Then, we rewrite the original formula as $fl(x)=x(1+\epsilon)$.

## Exercise 1.1.4

**(a)** $1 + \frac{1}{2^{23}} = 0.00000011920928955078125$ is the first number greater than $1$ in the single-precision system.

**(b)** We need $2^{n-d} > 1$, which is $n > 23$. Thus, the smallest positive integer that is not a single-precision number is $2^{24}+1=16,777,217$.
