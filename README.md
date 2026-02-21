# 📋 Board de Gerenciamento de Tarefas (API Kanban)

Este projeto é uma aplicação de gerenciamento de quadros estilo Kanban, desenvolvida durante o bootcamp de Java. A aplicação permite a criação de quadros, colunas e cartões, com persistência em base de dados e lógica de movimentação de tarefas.

## 🚀 Melhorias Implementadas

Além das funcionalidades base do projeto, foram adicionadas melhorias focadas em **Auditabilidade** e **Robustez do Fluxo**:

### 1. Sistema de Logs de Auditoria
Implementação de mensagens de rastreio em tempo real no terminal para monitorizar as operações críticas do sistema:
- **BoardQueryService**: Logs adicionados ao carregar os detalhes do quadro, confirmando a quantidade de colunas vinculadas.
- **CardService**: Logs de confirmação em operações de bloqueio e movimentação de cartões.

### 2. Validação de Regras de Negócio
- **Bloqueio de Cartões**: Implementação de lógica para impedir que cartões em colunas do tipo `FINAL` ou `CANCEL` sejam bloqueados, garantindo a integridade do histórico do quadro.
- **Tratamento de Exceções**: Melhoria na captura de erros de SQL e lançamento de exceções personalizadas para facilitar o debug.

## 🛠️ Tecnologias Utilizadas
- **Java 17**
- **Gradle**
- **JDBC / SQL**
- **Lombok** (para redução de código boilerplate)
- **Liquibase** (para gestão de migrações da base de dados)

## 📖 Como Executar
1. Certifique-se de ter o Java 17 e Gradle instalados.
2. Execute as migrações do banco de dados (se aplicável).
3. Utilize o comando `./gradlew build` para compilar.
4. Execute a classe principal `Main.java` para iniciar o menu interativo.

---
Desenvolvido como parte do desafio técnico para o Bootcamp de Java.
