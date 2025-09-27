# 🔐 Multi-Algorithm Cryptography Tool

A comprehensive Python cryptography toolkit implementing multiple encryption algorithms with command-line interface for secure data encryption and decryption.

## ✨ Features

- **Multiple Algorithms**: XOR, AES, RSA, and PGP encryption support
- **Flexible Modes**: Text and block encryption modes
- **Key Management**: RSA key pair generation from prime numbers
- **CLI Interface**: Easy-to-use command-line interface
- **Standards Compliant**: Implements AES with proper S-box and Rcon constants

## 🚀 Quick Start

### Prerequisites
- Python 3.x
- Standard library modules (argparse, base64, secrets)

### Installation
```bash
git clone <your-repo-url>
cd multi-algorithm-cryptography-tool
chmod +x mypgp
```

### Usage

#### XOR Encryption/Decryption
```bash
# Encrypt with XOR
echo "Hello World" | ./mypgp -xor -d -t "key123"

# Decrypt with XOR
echo "encrypted_data" | ./mypgp -xor -c -t "key123"
```

#### AES Encryption/Decryption
```bash
# Encrypt with AES (text mode)
echo "Secret message" | ./mypgp -aes -d -t "aes_key_16bytes"

# Decrypt with AES (block mode)
echo "encrypted_block" | ./mypgp -aes -c -b "aes_key_16bytes"
```

#### RSA Operations
```bash
# Generate RSA key pair
./mypgp -rsa -g 61 53

# Encrypt with RSA
echo "message" | ./mypgp -rsa -d -t "public_key"

# Decrypt with RSA
echo "encrypted_data" | ./mypgp -rsa -c -t "private_key"
```

#### PGP Operations
```bash
# PGP encryption
echo "message" | ./mypgp -pgp -d -t "pgp_key"

# PGP decryption
echo "encrypted_data" | ./mypgp -pgp -c -t "pgp_key"
```

## 📋 Command Line Options

| Option | Description |
|--------|-------------|
| `-xor` | Use XOR encryption algorithm |
| `-aes` | Use AES encryption algorithm |
| `-rsa` | Use RSA encryption algorithm |
| `-pgp` | Use PGP encryption algorithm |
| `-d` | Decrypt mode (message is clear) |
| `-c` | Encrypt mode (message is ciphered) |
| `-t` | Text mode |
| `-b` | Block mode (for XOR and AES) |
| `-g P Q` | Generate RSA key pair from primes P and Q |

## 🔧 Algorithm Details

### XOR Cipher
- Simple bitwise XOR operation
- Symmetric key encryption
- Supports text and block modes

### AES (Advanced Encryption Standard)
- 128-bit block cipher
- Implements proper S-box and inverse S-box
- Uses Rcon constants for key expansion
- Mix columns operation with Galois field arithmetic

### RSA (Rivest-Shamir-Adleman)
- Asymmetric key encryption
- Key generation from two prime numbers
- Public/private key pair support
- Secure message exchange

### PGP (Pretty Good Privacy)
- Hybrid encryption system
- Combines symmetric and asymmetric encryption
- Digital signature support

## 📁 File Structure

```
├── mypgp              # Main encryption tool (executable)
├── message            # Sample message file
├── keys               # Sample RSA key pair
├── ciphered           # Sample encrypted data
├── res                # Result file
└── README.md          # This file
```

## 🛡️ Security Features

- **Cryptographically Secure**: Uses proper random number generation
- **Standards Compliant**: Implements industry-standard algorithms
- **Key Management**: Secure key generation and storage
- **Error Handling**: Proper validation and error codes

## 📊 Performance

- **AES**: Optimized 128-bit implementation with lookup tables
- **RSA**: Efficient modular exponentiation
- **Memory Efficient**: Minimal memory footprint
- **Fast Processing**: Optimized algorithms for speed

## 🔍 Example Workflows

### Secure File Encryption
```bash
# 1. Generate RSA keys
./mypgp -rsa -g 61 53 > keys.txt

# 2. Encrypt file content
cat secret.txt | ./mypgp -aes -d -t "my_secret_key" > encrypted.txt

# 3. Decrypt file content
cat encrypted.txt | ./mypgp -aes -c -t "my_secret_key" > decrypted.txt
```

### Key Exchange Simulation
```bash
# Alice generates keys and shares public key
./mypgp -rsa -g 61 53

# Bob encrypts message with Alice's public key
echo "Hello Alice" | ./mypgp -rsa -d -t "alice_public_key"

# Alice decrypts with her private key
echo "encrypted_message" | ./mypgp -rsa -c -t "alice_private_key"
```

## 📄 License

This project is part of educational coursework and is available for learning purposes.