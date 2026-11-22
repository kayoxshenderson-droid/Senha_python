# Gerador de Senhas (PyPassword)

Gerador de senhas aleatórias para o terminal, feito em Python como exercício de lógica de programação.

## Como funciona

1. O usuário diz quantas letras, símbolos e números quer na senha.
2. O programa sorteia cada caractere com `random.choice`.
3. A lista de caracteres é embaralhada com `random.shuffle`, para que letras, símbolos e números não fiquem sempre na mesma ordem.
4. A senha final é exibida.

O arquivo também guarda, comentada, a versão "nível fácil", que gera os caracteres em ordem fixa, sem embaralhar.

## O que pratiquei

- Laços `for` e listas
- Módulo `random` (`choice` e `shuffle`)
- Conversão de entrada com `int()`

## Como executar

```bash
python Password.py
```

## Autor

Kayo Henderson, Ciência da Computação, FIAP.
