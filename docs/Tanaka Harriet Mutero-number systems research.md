# Number Systems Research

## 1. What are number systems?
A number system is just a way of writing numbers using a set of digits and a base. The base tells you how many different digits the system uses. For example, decimal uses 10 digits (0 to 9), so its base is 10.

Computers use binary (base 2) because they are built from electronic circuits that only have two states, on and off, which we write as 1 and 0.

## 2. Decimal, binary, octal and hexadecimal

| System      | Base | Digits used |
|  ---        |  --- |    ---      |
| Decimal     | 10   | 0-9         |
| Binary      | 2    | 0 and 1     |
| Octal       | 8    | 0-7         |
| Hexadecimal | 16   | 0-9 and A-F |

- Decimal is what we use every day.
- Binary is what the computer actually works with.
- Octal and hexadecimal are shortcuts for writing long binary numbers. One octal digit stands for 3 bits and one hex digit stands for 4 bits.

In every system, each position has a value which is a power of the base. For example 1011 in binary is 1×8 + 0×4 + 1×2 + 1×1 = 11.

## 3. How conversions work

Decimal to Binary: keep dividing the number by 2 and write down the remainders. Then read the remainders from the last one to the first(down to up).

Example: 13
- 13 ÷ 2 = 6 remainder 1
- 6 ÷ 2 = 3 remainder 0
- 3 ÷ 2 = 1 remainder 1
- 1 ÷ 2 = 0 remainder 1

Reading upwards gives 1101.

Binary to Decimal: add up the place values wherever there is a 1.
Example: 1101 = 8 + 4 + 0 + 1 = 13.

Binary to Octal: split the bits into groups of 3 starting from the right.
Example: 101 110 = 56 in octal.

Binary to Hexadecimal: split into groups of 4 from the right.
Example: 1010 1111 = AF in hex.

Hexadecimal to Decomal: multiply each digit by a power of 16.
Example: 2F = 2×16 + 15 = 47.

## 4. Binary arithmetic
Binary addition follows these rules:
- 0 + 0 = 0
- 0 + 1 = 1
- 1 + 1 = 10 (write 0 and carry 1)

Example: 1011 + 0110 = 10001 (that is 11 + 6 = 17).

Subtraction works like normal subtraction but you borrow from the next column when needed.
Example: 1101 − 0101 = 1000 (13 − 5 = 8).

Multiplication is shift and add.
Example: 101 × 11 = 1111 (5 × 3 = 15).

## 5. Signed numbers
So far we have only looked at positive numbers. To store negative numbers there are a few methods:

- Sign and magnitude: the first bit shows the sign (0 is positive, 1 is negative) and the other bits are the value. The problem is that it gives two zeros, +0 and −0.
- One's compliment: you make a number negative by flipping all the bits. It also has two zeros.
- Two's compliment: this is the one computers use today because it fixes these problems.

## 6. Two's complement
To get the two's complement of a number, flip all the bits and then add 1.

Example: finding −5 using 8 bits
- 5 = 00000101
- Flip the bits = 11111010
- Add 1 = 11111011

So −5 is 11111011.

Why it is useful:
- There is only one zero.
- Subtraction can be done by adding the negative number, so the computer needs less hardware.
- With n bits the range is −2^(n−1) to 2^(n−1) − 1. For 8 bits that is −128 to 127.

Example: 7 − 5 is the same as 7 + (−5)
00000111 + 11111011 = 100000010. We ignore the extra carry bit on the left, so the answer is 00000010 = 2.

## 7. Examples
- 13 in decimal = 1101 in binary
- 175 in decimal = 10101111 in binary = AF in hex
- −5 in 8-bit two's complement = 11111011

## 8. References
- Null, L. and Lobur, J., The Essentials of Computer Organization and Architecture.
- Stallings, W., Computer Organization and Architecture.
- Claude Ai.
