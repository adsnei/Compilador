# Compilador ELE - Projeto completo e funcional (versão didática)

## Requisitos
- Java 11 (ou superior)
- Maven

## Como compilar e executar
1. Compilar:
   ```
   mvn -q clean package
   ```
2. Executar o exemplo `sample.ele`:
   ```
   mvn -q exec:java -Dexec.args="sample.ele"
   ```

## O que contém
- Um lexer e parser implementados em Java (sem JFlex/CUP).
- AST, type checker, symbol table e interpretador.
- Arquivo `sample.ele` com um exemplo de programa.
