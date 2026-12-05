# Lab-Exercise---12---Elgammal-Algorithm

## AIM:
To implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm:

- ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:

- Select a large prime (p) and a primitive root (g) modulo (p) (these are public values).
- The receiver chooses a private key (x) (a random integer), and computes the corresponding public key (y = g^x mod p).

3. Key Generation:

- The public key is ((p, g, y)), and the private key is (x).

4. Encryption:

- The sender picks a random integer (k), computes (c1 = g^k mod p) and (c2 = m × y^k mod p), where (m) is the message.
- The ciphertext is the pair ((c1, c2)).

5. Decryption:

- The receiver computes (s = c1^x mod p), and then calculates the plaintext message (m = c2 × s^(-1) mod p).
- Here, (s^(-1)) is the modular inverse of (s).

6. Security:

- The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## PROGRAM:
```
# ElGamal Cryptography Algorithm

# Step 1: Select prime number and generator
p = 23
g = 5

# Step 2: Select private key
x = 6

# Step 3: Calculate public key
y = pow(g, x, p)

print("Public Key:", (p, g, y))
print("Private Key:", x)

# Step 4: Read plaintext message
m = int(input("Enter message (number): "))

# Step 5: Select random integer k
k = 3

# Step 6: Encryption
c1 = pow(g, k, p)

s = pow(y, k, p)

c2 = (m * s) % p

print("Encrypted Message:", (c1, c2))

# Step 7: Decryption
s = pow(c1, x, p)

s_inverse = pow(s, -1, p)

decrypted = (c2 * s_inverse) % p

print("Decrypted Message:", decrypted)

```

## OUTPUT:

<img width="1440" height="855" alt="12" src="https://github.com/user-attachments/assets/42920d59-bbc3-4460-a370-d5613f710d7a" />

## RESULT:
Thus, the program is executed successfully.
