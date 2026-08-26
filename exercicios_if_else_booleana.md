# Exercícios de Teste de Mesa — Estruturas `if`/`else` e Álgebra Booleana

Instruções para os alunos: **não compile antes de fazer o teste de mesa.**
Leia cada código com atenção, simule a execução linha a linha em uma tabela
(variável | valor) e anote a saída exata que o `printf` vai gerar. Só depois
compile para conferir sua resposta.

---

## NÍVEL FÁCIL

### Exercício 1 — Par ou ímpar

```c
#include <stdio.h>

int main() {
    int numero = 17;
    int resto = numero % 2;

    if (resto == 0) {
        printf("O numero %d e par.\n", numero);
    } else {
        printf("O numero %d e impar.\n", numero);
    }

    return 0;
}
```

### Exercício 2 — Maior número entre dois

```c
#include <stdio.h>

int main() {
    int a = 25;
    int b = 40;

    if (a > b) {
        printf("O maior valor e a = %d\n", a);
    } else {
        printf("O maior valor e b = %d\n", b);
    }

    return 0;
}
```

### Exercício 3 — Maioridade usando variável lógica

```c
#include <stdio.h>

int main() {
    int idade = 16;
    int maiorDeIdade = (idade >= 18);

    if (maiorDeIdade) {
        printf("A pessoa e maior de idade.\n");
    } else {
        printf("A pessoa e menor de idade.\n");
    }

    return 0;
}
```

### Exercício 4 — Operador de negação (NOT)

```c
#include <stdio.h>

int main() {
    int chovendo = 0; // 0 = falso, 1 = verdadeiro

    if (!chovendo) {
        printf("Nao esta chovendo, pode sair sem guarda-chuva.\n");
    } else {
        printf("Esta chovendo, leve guarda-chuva.\n");
    }

    return 0;
}
```

### Exercício 5 — Operador OR simples

```c
#include <stdio.h>

int main() {
    int temDesconto = 0;
    int ehAniversario = 1;

    if (temDesconto || ehAniversario) {
        printf("Cliente recebera desconto na compra.\n");
    } else {
        printf("Cliente nao recebera desconto.\n");
    }

    return 0;
}
```

---

## NÍVEL MEDIANO

### Exercício 6 — Classificação de triângulo (if/else aninhado)

```c
#include <stdio.h>

int main() {
    int ladoA = 5, ladoB = 5, ladoC = 5;

    if (ladoA == ladoB && ladoB == ladoC) {
        printf("Triangulo equilatero.\n");
    } else if (ladoA == ladoB || ladoB == ladoC || ladoA == ladoC) {
        printf("Triangulo isosceles.\n");
    } else {
        printf("Triangulo escaleno.\n");
    }

    return 0;
}
```

### Exercício 7 — Verificação de intervalo com AND

```c
#include <stdio.h>

int main() {
    int nota = 75;

    if (nota >= 70 && nota <= 100) {
        printf("Aluno aprovado com nota %d.\n", nota);
    } else {
        printf("Aluno nao aprovado com nota %d.\n", nota);
    }

    return 0;
}
```

### Exercício 8 — Combinação de AND e OR

```c
#include <stdio.h>

int main() {
    int idade = 20;
    int possuiCNH = 1;
    int possuiCarro = 0;

    if (idade >= 18 && (possuiCNH || possuiCarro)) {
        printf("Pessoa pode dirigir.\n");
    } else {
        printf("Pessoa nao pode dirigir.\n");
    }

    return 0;
}
```

### Exercício 9 — Ano bissexto (álgebra booleana clássica)

```c
#include <stdio.h>

int main() {
    int ano = 2024;
    int bissexto = (ano % 4 == 0 && ano % 100 != 0) || (ano % 400 == 0);

    if (bissexto) {
        printf("O ano %d e bissexto.\n", ano);
    } else {
        printf("O ano %d nao e bissexto.\n", ano);
    }

    return 0;
}
```

### Exercício 10 — Sistema de aprovação com múltiplas condições

```c
#include <stdio.h>

int main() {
    float media = 6.5;
    int faltas = 12;
    int cargaHoraria = 80;
    float percentualFaltas = (faltas * 100.0) / cargaHoraria;

    if (media >= 6.0 && percentualFaltas <= 25.0) {
        printf("Aluno aprovado.\n");
    } else if (media >= 6.0 && percentualFaltas > 25.0) {
        printf("Aluno reprovado por faltas.\n");
    } else {
        printf("Aluno reprovado por nota.\n");
    }

    return 0;
}
```

---

## NÍVEL TRABALHOSO

### Exercício 11 — Precedência de operadores lógicos (!, &&, ||)

```c
#include <stdio.h>

int main() {
    int a = 1, b = 0, c = 1, d = 0;
    int resultado;

    resultado = a && b || c && !d;

    if (resultado) {
        printf("Resultado da expressao: VERDADEIRO (%d)\n", resultado);
    } else {
        printf("Resultado da expressao: FALSO (%d)\n", resultado);
    }

    return 0;
}
```

### Exercício 12 — Lei de De Morgan

```c
#include <stdio.h>

int main() {
    int x = 8, y = 3;

    int expressao1 = !(x > 5 && y > 5);
    int expressao2 = (x <= 5) || (y <= 5);

    if (expressao1 == expressao2) {
        printf("As expressoes sao equivalentes (Lei de De Morgan confirmada).\n");
        printf("expressao1 = %d, expressao2 = %d\n", expressao1, expressao2);
    } else {
        printf("As expressoes nao sao equivalentes.\n");
    }

    return 0;
}
```

### Exercício 13 — Curto-circuito (short-circuit evaluation)

```c
#include <stdio.h>

int main() {
    int x = 5;
    int y = 10;
    int contador = 0;

    // Como a primeira condicao (x > 10) e falsa, o lado direito
    // do && NAO sera avaliado, entao 'contador' nao sera incrementado
    if (x > 10 && (contador = contador + 1)) {
        printf("Entrou no if. Contador = %d\n", contador);
    } else {
        printf("Nao entrou no if. Contador = %d\n", contador);
    }

    // Como a primeira condicao (y == 10) e verdadeira, o lado direito
    // do || NAO sera avaliado (curto-circuito), entao 'contador' permanece
    if (y == 10 || (contador = contador + 100)) {
        printf("Entrou no segundo if. Contador = %d\n", contador);
    } else {
        printf("Nao entrou no segundo if. Contador = %d\n", contador);
    }

    return 0;
}
```

### Exercício 14 — Múltiplos níveis de aninhamento com operadores mistos

```c
#include <stdio.h>

int main() {
    int temperatura = 35;
    int umidade = 80;
    int ventoForte = 0;

    if (temperatura > 30) {
        if (umidade > 70 && !ventoForte) {
            printf("Alerta: calor abafado, sensacao termica elevada.\n");
        } else if (umidade > 70 && ventoForte) {
            printf("Calor com vento, sensacao termica moderada.\n");
        } else {
            printf("Calor seco.\n");
        }
    } else if (temperatura >= 15 && temperatura <= 30) {
        printf("Temperatura amena.\n");
    } else {
        printf("Temperatura fria.\n");
    }

    return 0;
}
```

### Exercício 15 — Expressão booleana complexa com precedência mista

```c
#include <stdio.h>

int main() {
    int p = 1, q = 0, r = 1, s = 1;
    int resultadoFinal;

    resultadoFinal = !p || q && r || !s && (p || q);

    if (resultadoFinal) {
        printf("Expressao final avaliada como VERDADEIRA (%d)\n", resultadoFinal);
    } else {
        printf("Expressao final avaliada como FALSA (%d)\n", resultadoFinal);
    }

    return 0;
}
```
