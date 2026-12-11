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

# Elliptic Curve Cryptography (ECC)

p = 17
a = 2
b = 2

G = (5, 1)

def add(P, Q):
    if P is None:
        return Q
    if Q is None:
        return P

    x1, y1 = P
    x2, y2 = Q

    if x1 == x2 and (y1 + y2) % p == 0:
        return None

    if P == Q:
        m = (3 * x1 * x1 + a) * pow(2 * y1, -1, p) % p
    else:
        m = (y2 - y1) * pow(x2 - x1, -1, p) % p

    x3 = (m * m - x1 - x2) % p
    y3 = (m * (x1 - x3) - y1) % p

    return (x3, y3)

def multiply(k, P):
    R = None
    while k > 0:
        if k % 2 == 1:
            R = add(R, P)
        P = add(P, P)
        k //= 2
    return R

# Private keys
d1 = 5
d2 = 7

# Public keys
Q1 = multiply(d1, G)
Q2 = multiply(d2, G)

# Shared secret
K1 = multiply(d1, Q2)
K2 = multiply(d2, Q1)

print("Public Key 1:", Q1)
print("Public Key 2:", Q2)
print("Shared Key 1:", K1)
print("Shared Key 2:", K2)

```


## Output:
<img width="267" height="137" alt="image" src="https://github.com/user-attachments/assets/0d2f6a25-6db0-4823-8a35-45c18089c799" />


## Result:
The program is executed successfully

