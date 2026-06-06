Algorithm
Read the number of fractions N.
Convert each pair of integers (numerator, denominator) into a Fraction object.
Use the reduce() function with multiplication to compute the product of all fractions.
The Fraction class automatically simplifies the result to its lowest terms.
Return and print the numerator and denominator of the simplified product.
Example

Input

3
1 2
3 4
10 6

Calculation

2
1
	​

×
4
3
	​

×
6
10
	​

=
48
30
	​

=
8
5
	​


Output

5 8
Explanation
First fraction: 1/2
Second fraction: 3/4
Third fraction: 10/6

Multiplying them gives 30/48, which simplifies to 5/8.

Time Complexity
O(N), where N is the number of fractions, since each fraction is processed once.
Space Complexity
O(1) auxiliary space (excluding the input list), as only a single accumulated product is maintained.
