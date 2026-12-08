# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct
{
    int x;
    int y;
    int is_infinity;
} Point;

const int a = 39;
const int b = 16;
const int p = 67;

int mod(int value, int m)
{
    int result = value % m;

    if (result < 0)
        result += m;

    return result;
}

int mod_inverse(int k, int m)
{
    k = mod(k, m);

    for (int x = 1; x < m; x++)
    {
        if ((k * x) % m == 1)
            return x;
    }

    return -1;
}

Point point_addition(Point P, Point Q)
{
    Point R;

    if (P.is_infinity)
        return Q;


    if (Q.is_infinity)
        return P;

  
    if (P.x == Q.x && mod(P.y + Q.y, p) == 0)
    {
        R.is_infinity = 1;
        return R;
    }

    int lambda;
    int inverse;

   
    if (P.x == Q.x && P.y == Q.y)
    {
        inverse = mod_inverse(2 * P.y, p);

        if (inverse == -1)
        {
            R.is_infinity = 1;
            return R;
        }

        lambda = mod(
            (3 * P.x * P.x + a) * inverse,
            p
        );
    }
    else
    {
     
        inverse = mod_inverse(Q.x - P.x, p);

        if (inverse == -1)
        {
            R.is_infinity = 1;
            return R;
        }

        lambda = mod(
            (Q.y - P.y) * inverse,
            p
        );
    }

  
    R.x = mod(
        lambda * lambda - P.x - Q.x,
        p
    );

 
    R.y = mod(
        lambda * (P.x - R.x) - P.y,
        p
    );

    R.is_infinity = 0;

    return R;
}



Point scalar_multiplication(Point P, int n)
{
    Point result;

 
    result.x = 0;
    result.y = 0;
    result.is_infinity = 1;

    Point addend = P;

    while (n > 0)
    {
     
        if (n & 1)
        {
            result = point_addition(result, addend);
        }

        
        addend = point_addition(addend, addend);

        
        n = n >> 1;
    }

    return result;
}



int main()
{
    
    Point G = {5, 1, 0};

    
    int n = 7;

    printf("Base point G: (%d, %d)\n", G.x, G.y);

   
    Point R = scalar_multiplication(G, n);

    if (R.is_infinity)
    {
        printf("Result of %d * G: Point at Infinity\n", n);
    }
    else
    {
        printf(
            "Result of %d * G: (%d, %d)\n",
            n,
            R.x,
            R.y
        );
    }

    return 0;
}
```

## Output:
<img width="384" height="211" alt="image" src="https://github.com/user-attachments/assets/abd36fe8-4410-45cb-bf84-0a6f12cc9063" />


## Result:
The program is executed successfully

