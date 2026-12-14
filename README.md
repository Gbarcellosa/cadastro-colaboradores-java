# Sistema de Cadastro de Colaboradores

Aplicação de terminal escrita em Java para cadastrar, listar, buscar e remover colaboradores, além de calcular o salário de cada cadastro. Os dados ficam em memória durante a execução do programa.

## Conceitos de POO

- **Classe abstrata:** `Colaborador` reúne os dados comuns (registro, nome e salário base) e declara os métodos abstratos `calcularSalario()` e `getTipo()`.
- **Herança:** `ColaboradorCLT`, `ColaboradorPJ` e `Estagiario` herdam de `Colaborador`.
- **Polimorfismo:** o sistema mantém os objetos em uma lista de `Colaborador` e chama os métodos pelo tipo base; a implementação correspondente ao tipo concreto é executada.
- **Sobrescrita:** as subclasses implementam `calcularSalario()` e `getTipo()` com `@Override`. `Colaborador` também sobrescreve `toString()` para exibir os dados e o salário calculado.

## Tipos de colaborador e cálculo

O salário base definido em `Colaborador` é **R$ 2.000,00**. Os valores abaixo seguem as fórmulas e constantes do código:

| Tipo | Cálculo | Salário final |
| --- | --- | ---: |
| CLT | Base + adicional de 10% da base + vale-alimentação de R$ 250,00; desconto de INSS de 8% sobre esse subtotal. | R$ 2.254,00 |
| PJ | Base + bônus de projeto de R$ 500,00; desconto de imposto de 15% sobre esse subtotal. | R$ 2.125,00 |
| Estagiário, 4 horas | 60% do salário base. | R$ 1.200,00 |
| Estagiário, 6 horas | 80% do salário base. | R$ 1.600,00 |

O programa calcula e apresenta esses valores; não realiza pagamentos. Para estágio, o cadastro aceita carga horária de 4 ou 6 horas.

## Estrutura dos arquivos

- `Colaborador.java` — classe abstrata, dados comuns, salário base e contrato dos métodos.
- `ColaboradorCLT.java` — cálculo e identificação do tipo CLT.
- `ColaboradorPJ.java` — cálculo e identificação do tipo PJ.
- `Estagiario.java` — carga horária, cálculo e identificação do estágio.
- `SistemaColaboradores.java` — ponto de entrada (`main`), menu de terminal, cadastro, listagem, busca, remoção e consulta de salário.

## Pré-requisitos

- JDK instalado, com os comandos `javac` e `java` disponíveis no terminal.
- Terminal aberto no diretório que contém os arquivos `.java`.

## Compilar e executar

Na raiz do projeto, compile os arquivos:

```bash
javac Colaborador.java ColaboradorCLT.java ColaboradorPJ.java Estagiario.java SistemaColaboradores.java
```

Depois, execute a classe que contém o método `main`:

```bash
java SistemaColaboradores
```

O menu permite cadastrar, listar, calcular o salário, buscar por registro, remover colaboradores e sair do sistema.
