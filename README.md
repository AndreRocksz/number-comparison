# Number Comparison

Projeto desenvolvido durante o curso de Desenvolvimento Back-end da EBAC.

## Objetivo

Desenvolver um programa Java que recebe dois números inteiros, compara seus valores e informa qual é o maior ou se ambos são iguais.

## Tecnologias utilizadas

- Java
- IntelliJ IDEA
- Git e GitHub

## Funcionalidades

- Entrada de dois números inteiros pelo console.
- Comparação entre os valores informados.
- Identificação do maior número.
- Identificação de números iguais.

## Conceitos praticados

- Entrada de dados com Scanner.
- Variáveis do tipo int.
- Operadores relacionais.
- Estruturas condicionais (if, else if e else).
- Concatenação de strings.
- Saída de dados no console.

## Pré-requisitos

- Java Development Kit (JDK) instalado.
- IntelliJ IDEA (recomendado).
- Git instalado para clonar o repositório.

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU_USUARIO/number-comparison.git
cd number-comparison
```

### 2. Executando pelo IntelliJ IDEA

1. Abra o IntelliJ IDEA.
2. Selecione a opção Open.
3. Selecione a pasta do projeto.
4. Abra o arquivo `src/Main.java`.
5. Execute o método main.
6. Digite os dois números solicitados no console.

### 3. Executando pelo terminal

```bash
javac -d out src/Main.java
java -cp out Main
```

## Exemplos de execução

### Primeiro número maior

```text
Digite o primeiro número: 7
Digite o segundo número: 3
O maior número é: 7.
```

### Segundo número maior

```text
Digite o primeiro número: 4
Digite o segundo número: 9
O maior número é: 9.
```

### Números iguais

```text
Digite o primeiro número: 5
Digite o segundo número: 5
Os números são iguais!
```

## Estrutura do projeto

```text
number-comparison/
├── src/
│   └── Main.java
├── .gitignore
└── README.md
```

## Autor

André Franco da Rocha

Projeto acadêmico desenvolvido para a EBAC.
