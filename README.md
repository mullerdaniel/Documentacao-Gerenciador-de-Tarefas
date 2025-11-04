# API REST - Gerenciador de Tarefas

Essa é uma **API REST** desenvolvida em **Java** com **Spring Boot**. O objetivo da API é fornecer funcionalidades para gerenciar **tarefas**, **usuários** e **categorias**, permitindo realizar operações como **criar**, **editar**, **listar** e **excluir** esses recursos. A API utiliza um banco de dados **H2 em memória**, ideal para desenvolvimento e testes rápidos.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Como Executar](#como-executar)
- [Endpoints](#endpoints)
- [Licença](#licença)

---

## Funcionalidades

- **Gestão de Categorias**: Criação, listagem, edição e exclusão de categorias.
- **Gestão de Usuários**: Criação, listagem, edição e exclusão de usuários.
- **Gestão de Tarefas**: Criação, listagem, edição e exclusão de tarefas, com a possibilidade de vincular tarefas a usuários e categorias.
- **Filtro de Tarefas por Categoria**: Exibição de tarefas filtradas com base nas categorias.
- **Tratamento de Erros**: Todos os erros são tratados de forma centralizada.

---

## Tecnologias

- **Java 17**
- **Spring Boot 3**
- **Spring Data JPA**
- **Banco H2 (em memória)**

---

## Como Executar

### 1️ Clone o repositório:

Para começar, clone o repositório para o seu computador com o comando abaixo:


git clone https://github.com/carlosfabioa/sesi-gerenciador-tarefas.git
cd sesi-gerenciador-tarefas

### 2️ Execute o projeto com o Maven

./mvnw spring-boot:run


### 3️ Acesse os recursos

- **Console H2**: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
- **JDBC URL**: `jdbc:h2:mem:tarefas`

---

## Endpoints da API

### Tarefas

| Método | URL | Descrição |
|--------|-----|-----------|
| `POST` | `/salvarTarefa` | Cria uma nova tarefa (com categoriaId) |
| `GET` | `/listarTarefas` | Lista todas as tarefas |
| `GET` | `/novo/{id}` | Cria um objeto de tarefa em branco |
| `PUT` | `/editarTarefa/{id}` | Atualiza uma tarefa |
| `DELETE` | `/removerTarefa/{id}` | Exclui uma tarefa |

### Categorias

| Método | URL | Descrição |
|--------|-----|-----------|
| `GET` | `/listarCategoria/{id}` | Lista todas as categorias |
| `POST` | `/salvarCategoria` | Cria uma nova categoria |
| `GET` | `/formularioTarefaCategoria` | Cria um objeto de categoria em branco |
| `PUT` | `/editarCategoria/{id}` | Atualiza uma categoria |
| `DELETE` | `/excluirCategoria/{id}` | Exclui uma categoria |

### Usuários

| Método | URL | Descrição |
|--------|-----|-----------|
| `POST` | `/salvarUsuario` | Cria um novo usuário |
| `GET` | `/listarUsuarios` | Lista todos os usuários |
| `GET` | `/formularioUsuario` | Cria um objeto de usuário em branco |
| `PUT` | `/editarUsuario/{id}` | Atualiza um usuário |
| `DELETE` | `/excluirUsuario/{id}` | Exclui um usuário |

---

## Tecnologias Utilizadas

- **Spring Boot** - Framework principal
- **H2 Database** - Banco de dados em memória
- **Maven** - Gerenciamento de dependências
- **JPA/Hibernate** - Persistência de dados

---

## Banco de Dados

O projeto utiliza o banco de dados H2 em memória, que é resetado a cada reinicialização da aplicação. Para acessar o console do H2:

1. Acesse: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
2. Configure a conexão:
   - **JDBC URL**: `jdbc:h2:mem:tarefas`
   - **User Name**: `sa`
   - **Password**: (deixe em branco)

---

## Exemplos de Uso

### Criar uma nova tarefa
```bash
curl -X POST http://localhost:8080/salvarTarefa \
  -H "Content-Type: application/json" \
  -d '{
    "titulo": "Minha Tarefa",
    "descricao": "Descrição da tarefa",
    "categoriaId": 1
  }'
```

### Listar todas as tarefas
```bash
curl -X GET http://localhost:8080/listarTarefas
```

---

## Licença

Desenvolvido por **Carlos Andrade** (professor).

Este README foi criado para fins de documentação do projeto.

