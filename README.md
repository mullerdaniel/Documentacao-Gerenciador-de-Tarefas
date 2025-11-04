# API REST - Gerenciador de Tarefas

Este projeto consiste em uma **API REST** desenvolvida em **Java** com **Spring Boot**. A API oferece funcionalidades para gerenciar **tarefas**, **usuários** e **categorias**, com a possibilidade de criar, editar, listar e excluir esses recursos. 

A API armazena os dados em um banco de dados **H2 em memória**, ideal para desenvolvimento e testes rápidos.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Como Executar](#como-executar)
- [Endpoints da API](#endpoints)
- [Licença](#licença)

---

## Funcionalidades

- **Gestão de Categorias**: Criação, listagem, edição e exclusão de categorias.
- **Gestão de Usuários**: Cadastro e atualização de usuários, além da listagem e remoção.
- **Gestão de Tarefas**: Permite criar, listar, editar e excluir tarefas, com vínculo a usuários e categorias.
- **Filtro de Tarefas por Categoria**: Exibição de tarefas filtradas por categoria.
- **Tratamento de Exceções**: Implementação de um tratamento centralizado para erros e falhas.

---

## Tecnologias

- **Java 17**
- **Spring Boot 3**
- **Spring Data JPA**
- **H2 Database** (banco de dados em memória)

---

## Como executar

### 1️ Clone o repositório:

bash
git clone https://github.com/carlosfabioa/sesi-gerenciador-tarefas.git
cd sesi-gerenciador-tarefas



### 2️ Execute o projeto com Maven:

bash
./mvnw spring-boot:run



### 3️ Acesse os recursos:

**H2 Console:** [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
**JDBC URL:** jdbc:h2:mem:tarefas

---

## Endpoints da API

### Tarefas

|   Método   | URL                   | Descrição                             |
| :--------: | :-------------------- | :------------------------------------ |
|  **POST**  | /salvarTarefa       | Criar nova tarefa (com categoriaId) |
|   **GET**  | /listarTarefas      | Listar todas as tarefas               |
|   **GET**  | /novo/{id}          | Criar objeto em branco                |
|   **PUT**  | /editarTarefa/{id}  | Atualizar tarefa                      |
| **DELETE** | /removerTarefa/{id} | Excluir tarefa                        |

### Categorias

|   Método   | URL                          | Descrição              |
| :--------: | :--------------------------- | :--------------------- |
|   **GET**  | /listarCategoria/{id}      | Listar categorias      |
|  **POST**  | /salvarCategoria           | Criar categoria        |
|   **GET**  | /formularioTarefaCategoria | Criar objeto em branco |
|   **PUT**  | /editarCategoria/{id}      | Atualizar categoria    |
| **DELETE** | /excluirCategoria/{id}     | Excluir categoria      |

### Usuários

|   Método   | URL                    | Descrição              |
| :--------: | :--------------------- | :--------------------- |
|  **POST**  | /salvarUsuario       | Criar usuário          |
|   **GET**  | /listarUsuarios      | Listar usuários        |
|   **GET**  | /formularioUsuario   | Criar objeto em branco |
|   **PUT**  | /editarUsuario/{id}  | Atualizar usuário      |
| **DELETE** | /excluirUsuario/{id} | Excluir usuário        |

---

## Licença

Projeto desenvolvido pelo **professor Carlos Andrade**.
Este **README** foi criado por mim apenas para documentação do projeto.
