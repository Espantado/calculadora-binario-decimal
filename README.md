# Calculadora Binário / Decimal

Projeto escrito em **linguagem C** (exercício da disciplina AP2-PC).

## O que o programa faz
Converte números entre **binário e decimal** (com ou sem parte fracionária) e ainda
traz uma **calculadora infixa**, que avalia expressões matemáticas escritas pelo
usuário (por exemplo `2+3*4`).

## Menu principal
1. Converter Binário para Decimal
2. Converter Decimal para Binário
3. Calculadora Infixa (Expressão)
4. Sair

## Funções do programa
`binarioParaDecimal`, `decimalParaBinario`, `calculadoraInfixa`,
`converteBinarioParaDouble`, `converteDoubleParaBinario`, `calculaPotencia`,
`limpaBuffer`

## Como compilar e rodar
```bash
gcc -o binario_decimal calculadora_binario_decimal_v1.c -lm -llocale
./binario_decimal
```

## Observações
- Limite de 64 bits (`#define MAX_BITS 64`).
- Compila sem erros.
