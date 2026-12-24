# Bank account simulator

[Português](README.md) · **English**

A bank account simulator for the terminal, written in C++ to practise object-oriented programming. The interface is in Portuguese.

![C++ 17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)

## Features

- Creates accounts with a random ID
- Handles deposits, withdrawals and transfers, respecting the balance
- Shows the balance and account details
- Keeps a history of up to 30 transactions, with date and type
- Saves each account to a `conta_<id>.txt` file so it can be opened later

## Getting started

```bash
git clone https://github.com/maria-brito15/simulador-conta-bancaria.git
cd simulador-conta-bancaria
```

```bash
g++ -std=c++17 -o simulador simuladorBancario.cpp
./simulador
```

You need a compiler with C++17 support.

---

Developed by [Maria Brito](https://dudabrito.netlify.app/)
