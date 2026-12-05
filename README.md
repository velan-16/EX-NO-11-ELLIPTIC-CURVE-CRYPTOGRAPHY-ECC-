# EX-NO-11 – ELLIPTIC CURVE CRYPTOGRAPHY (ECC)

## Aim:

To implement Elliptic Curve Cryptography (ECC) using the C programming language and demonstrate secure key exchange between two parties.

## Algorithm:

1. Select an elliptic curve equation \(y^2 = x^3 + ax + b \pmod p\), where p is a prime number.
2. Initialize the curve parameters and choose a base point G on the curve.
3. Velan and Simson independently select their private keys.
4. Calculate their public keys using elliptic curve scalar multiplication:
   - Velan: \(Q_V = d_V \times G\)
   - Simson: \(Q_S = d_S \times G\)
5. Exchange their public keys.
6. Calculate the shared secret:
   - Velan: \(S_V = d_V \times Q_S\)
   - Simson: \(S_S = d_S \times Q_V\)
7. Compare both shared secrets. If they match, the key exchange is successful.

## Program:

```
#include <stdio.h>

typedef struct {
    long long x, y;
    int infinity;
} Point;

long long modInverse(long long a, long long m) {
    long long m0 = m, t, q;
    long long x0 = 0, x1 = 1;

    a = (a % m + m) % m;

    while (a > 1) {
        q = a / m;
        t = m;
        m = a % m;
        a = t;

        t = x0;
        x0 = x1 - q * x0;
        x1 = t;
    }

    return (x1 % m0 + m0) % m0;
}

Point pointAddition(Point P, Point Q,
                    long long a, long long p) {
    Point R;
    long long lambda;

    if (P.infinity) return Q;
    if (Q.infinity) return P;

    if (P.x == Q.x && (P.y + Q.y) % p == 0) {
        R.infinity = 1;
        return R;
    }

    if (P.x == Q.x && P.y == Q.y) {
        lambda = ((3 * P.x * P.x + a) *
                  modInverse(2 * P.y, p)) % p;
    } else {
        lambda = ((Q.y - P.y + p) *
                  modInverse((Q.x - P.x + p) % p, p)) % p;
    }

    R.x = (lambda * lambda - P.x - Q.x + 2 * p) % p;
    R.y = (lambda * (P.x - R.x) - P.y + p) % p;

    R.infinity = 0;
    return R;
}

Point scalarMultiplication(Point P, long long k,
                           long long a, long long p) {
    Point result;
    result.infinity = 1;

    while (k > 0) {
        if (k % 2 == 1)
            result = pointAddition(result, P, a, p);

        P = pointAddition(P, P, a, p);
        k = k / 2;
    }

    return result;
}

void display(Point P) {
    if (P.infinity)
        printf("Point at infinity\n");
    else
        printf("(%lld, %lld)\n", P.x, P.y);
}

int main() {
    long long p = 17, a = 2, b = 2;
    long long privateVelan = 5, privateSimson = 7;

    Point G = {5, 1, 0};

    Point publicVelan, publicSimson;
    Point sharedVelan, sharedSimson;

    printf("Elliptic Curve Cryptography\n");
    printf("Curve: y^2 = x^3 + 2x + 2 mod 17\n");

    publicVelan = scalarMultiplication(G, privateVelan, a, p);
    publicSimson = scalarMultiplication(G, privateSimson, a, p);

    printf("\nVelan's Public Key: ");
    display(publicVelan);

    printf("Simson's Public Key: ");
    display(publicSimson);

    sharedVelan = scalarMultiplication(publicSimson, privateVelan, a, p);
    sharedSimson = scalarMultiplication(publicVelan, privateSimson, a, p);

    printf("\nShared Secret of Velan: ");
    display(sharedVelan);

    printf("Shared Secret of Simson: ");
    display(sharedSimson);

    if (sharedVelan.x == sharedSimson.x &&
        sharedVelan.y == sharedSimson.y &&
        sharedVelan.infinity == sharedSimson.infinity) {

        printf("\nKey Exchange Successful!\n");
        printf("Both Shared Secrets Match.\n");

    } else {
        printf("\nKey Exchange Failed!\n");
    }

    return 0;
}
```

## Output:

```
Elliptic Curve Cryptography
Curve: y^2 = x^3 + 2x + 2 mod 17

Velan's Public Key: (9, 16)
Simson's Public Key: (0, 6)

Shared Secret of Velan: (10, 11)
Shared Secret of Simson: (10, 11)

Key Exchange Successful!
Both Shared Secrets Match.
```

## Result:

Thus, the Elliptic Curve Cryptography (ECC) algorithm was successfully implemented using C programming. Velan and Simson generated their public keys and calculated an identical shared secret using their private keys.
