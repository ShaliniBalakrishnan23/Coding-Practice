1) PROBLEM STATEMENT:
   Write a program that: Takes an integer n. Returns its prime factorization in ascending order.
   Example:
       Input: n = 84
       Output: 2^2 × 3 × 7

   Approach: Trial Division

   ![Prime_Factorization](prime(1).png)

   ![Prime_Factorization](prime(2).png)

2) PROBLEM STATEMENT:
   Create a sequence of length n where:
      -Odd positions contain increasing positive integers

      -Even positions contain decreasing negative integers

   Example:
     Input: n = 6
     Output: [1, -1, 2, -2, 3, -3]

   ![Sequence_Generation](Sequence_gen.png)

4) PROBLEM STATEMENT:
   You are given a list of N numbers a1, a2, ... , an. For each element at position i (1 ≤ i < N), we define Left(i) and Right(i) as:
   Left(i) = closest index j such that j < i and aj > ai. If no such j exists then Left(i) = O.
   Right(i) = closest index k such that k > i and ak > ai. If no such k exists then Right(i) = O.

   We define IndexProduct(i) = Left(i) * Right(i). You need to find out the maximum Index Product(i) among all i.

   ![MaxIndex_Product](MaxIdx_Prdt.png)
