
#1. substitution rule: 
          if x=x' (mod N), and y=y' (mod N), then
          x+y=x'+y' (mod N), and xy=x'y' (mod N)
   for example:
   2^175=(2^5)^35--> 2^175 (mod 31) = 32^175(mod 31) = 1^175 (mod 31) = 1.

#2. O():
   modular add: O(n), where n=[log(N)]; N is modulo; and n is the length of N (in bit, for example).
  
   modular mult: O(n^2)
   
   modular div: O(n^3)

   modular exponentiation:

   greatest common divisor: 
 
#3. Complex Number:
    (a+bj)(c+dj)= (ac-bd)+(ad+bc)j=(ac-bd)+[(a+b)(c+d)-(ac+bd)]j
   from this, we can see, there are THREE multiplications in this complex number multiplication.

#4. Real Number multiplication:
   the same concept can be applied to the real number multiplication, x*y; by divide x and y into Left and Right halves:

     x=**xL xR** = 2^(n/2)xL + xR
     y=**yL yR** = 2^(n/2)yL + yR

the addition and (left) shift are linear operation.

   
