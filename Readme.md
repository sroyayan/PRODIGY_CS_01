# Caesar Cipher Encryption & Decryption Tool

## Overview

This project is a simple Caesar Cipher Encryption and Decryption Tool developed using Python. The Caesar Cipher is one of the earliest and most basic encryption techniques, where each letter in a message is shifted by a fixed number of positions in the alphabet.

This application allows users to:

* Encrypt plain text messages.
* Decrypt encrypted messages.
* Preserve spaces, numbers, and special characters.
* Work with both uppercase and lowercase letters.

## Features

* Encrypt messages using a custom shift value.
* Decrypt messages using the same shift value.
* Supports uppercase and lowercase alphabets.
* Retains spaces, numbers, and symbols.
* Menu-driven user interface.
* Beginner-friendly implementation.

## Technologies Used

* Python 3

## How It Works

### Encryption

Each alphabet character is shifted forward by a specified number of positions.

Example:

Plain Text:

```text
HELLO
```

Shift:

```text
3
```

Encrypted Text:

```text
KHOOR
```

### Decryption

Each alphabet character is shifted backward by the same number of positions.

Example:

Encrypted Text:

```text
KHOOR
```

Shift:

```text
3
```

Decrypted Text:

```text
HELLO
```

## Project Structure

```text
PRODIGY_CS_01/
│
├── caesar_cipher.py
├── README.md
├── screenshots/
│   ├── encrypt.png
│   └── decrypt.png
└── requirements.txt
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/PRODIGY_CS_01.git
```

2. Navigate to the project directory:

```bash
cd PRODIGYCS01
```

3. Run the program:

```bash
python caesar_cipher.py
```

## Sample Output

```text
===== Caesar Cipher Program =====

1. Encrypt
2. Decrypt
3. Exit

Enter your choice: 1
Enter message: Hello World
Enter shift value: 3

Encrypted Message:
Khoor Zruog
```

## Learning Outcomes

Through this project, I learned:

* Basics of cryptography and encryption techniques.
* Working with ASCII values using `ord()` and `chr()`.
* Python functions and loops.
* String manipulation techniques.
* Building menu-driven applications in Python.

## Internship Details

**Internship:** Cyber Security Internship
**Organization:** Prodigy InfoTech
**Task Number:** PRODIGY_CS_01
**Task Title:** Implement Caesar Cipher

## Author

**Ayan Singha Roy**
B.Tech CSE (AI & ML)

## License

This project is developed for educational and internship purposes.
