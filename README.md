# Simulador de conta bancária

**Português** · [English](README.en.md)

Simulador de conta bancária para o terminal, feito em C++ para praticar orientação a objetos.

![C++ 17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)

## Funcionalidades

- Cria contas com ID aleatório
- Faz depósitos, saques e transferências, respeitando o saldo
- Mostra o saldo e os dados da conta
- Guarda o histórico de até 30 transações, com data e tipo
- Salva cada conta em um arquivo `conta_<id>.txt` e permite acessá-la depois

## Como executar

```bash
git clone https://github.com/maria-brito15/simulador-conta-bancaria.git
cd simulador-conta-bancaria
```

```bash
g++ -std=c++17 -o simulador simuladorBancario.cpp
./simulador
```

É preciso ter um compilador com suporte a C++17.

---

Desenvolvido por [Maria Brito](https://dudabrito.netlify.app/)
