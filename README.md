# File Encryption & Decryption Tool (Python)

A simple Python-based file encryption and decryption tool using **Fernet symmetric encryption** from the `cryptography` library.  
This project allows users to securely encrypt and decrypt files using a generated secret key.

---

## Features

- Encrypt any file using strong symmetric encryption
- Decrypt files using the generated secret key
- Automatically generates and stores a secret key
- Simple command-line interface
- Prevents unauthorized access without the correct key

---

## Technologies Used

- Python 3
- Cryptography (Fernet)
- OS module

---

## Project Structure

Encryption-Decryption-Python/
│
├── encryption_decryption.py
├── README.md
├── requirements.txt
└── .gitignore

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/raghvender-singh-shekhawat/Encryption-Decryption-Python.git
cd Encryption-Decryption-Python

## 2. Install Dependencies
pip install -r requirements.txt

Usage::

Run the script:

python encryption_decryption.py

Encrypt a File

Choose 'E' when prompted

Enter the filename (with extension)

A Secret.key file will be generated automatically

Decrypt a File

Choose 'D' when prompted

Ensure Secret.key is present in the same directory

Important Notes

Do NOT delete Secret.key if you want to decrypt the file later

Do NOT upload Secret.key to GitHub

If the wrong key is used, decryption will fail

Learning Outcome::

Understanding symmetric encryption

Hands-on use of cryptographic libraries

Secure key handling basics

File handling in Python

Author::

Raghvender Singh Shekhawat
B.Tech CSE (Cyber Security)
Hands-on learner in cybersecurity & secure application development