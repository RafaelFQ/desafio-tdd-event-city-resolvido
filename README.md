
# 🚀 Event City – Desafio TDD

## Sobre o desafio

O projeto Event City faz parte de um desafio prático de desenvolvimento utilizando Java e Spring Boot, com foco na implementação de funcionalidades a partir de testes de integração previamente definidos.

O objetivo foi analisar os testes disponibilizados, compreender os comportamentos esperados da aplicação e implementar as camadas de controle, serviços e acesso a dados necessárias para atender a todos os cenários propostos.

A atividade reforça a aplicação dos conceitos de **Test-Driven Development (TDD)**, utilizando os testes como referência para orientar o desenvolvimento e validar o comportamento da API.

## 🧩 Modelo de Domínio
<img width="748" height="235" alt="image" src="https://github.com/user-attachments/assets/13f4a285-ce9a-4874-a52d-f18ce95801ba" />

## 📌 Objetivos da implementação

O desafio contemplou sete requisitos:

### Cidades

- Implementar a exclusão de uma cidade inexistente, retornando HTTP 404 Not Found.
- Implementar a exclusão de uma cidade sem eventos associados, retornando HTTP 204 No Content.
- Impedir a exclusão de uma cidade que possua eventos associados, retornando HTTP 400 Bad Request.
- Implementar o cadastro de cidades, retornando HTTP 201 Created.
- Implementar a listagem de cidades em ordem alfabética pelo nome.

### Eventos

- Implementar a atualização de um evento existente, retornando HTTP 200 OK.
- Retornar HTTP 404 Not Found ao tentar atualizar um evento inexistente.

## Solução desenvolvida

Para atender aos requisitos, foram implementadas as seguintes estruturas:

- **Repositories:** acesso aos dados utilizando Spring Data JPA.
- **Services:** implementação das regras de negócio e operações da aplicação.
- **Controllers:** exposição dos endpoints REST.
- **Exception Handling:** tratamento centralizado de exceções e respostas HTTP.

Também foram utilizadas as associações entre as entidades `City` e `Event` para representar o relacionamento entre cidades e eventos.

## 🛠 Tecnologias utilizadas

- Java 25
- Spring Boot 4.0.6
- Spring Data JPA
- Hibernate
- Maven
- JUnit
- MockMvc
- H2 Database

## 🧪 Testes da API

A aplicação pode ser testada manualmente utilizando ferramentas como **Postman** ou **Bruno**, enviando requisições HTTP para os endpoints disponibilizados pela API.

### Endpoints disponíveis

| Método | Endpoint       | Descrição                            |
| ------ | -------------- | ------------------------------------ |
| GET    | `/cities`      | Lista as cidades em ordem alfabética |
| POST   | `/cities`      | Cadastra uma nova cidade             |
| DELETE | `/cities/{id}` | Exclui uma cidade                    |
| PUT    | `/events/{id}` | Atualiza um evento                   |

### Exemplos de requisições

#### 1. Listar cidades

**Método:** GET

`http://localhost:8080/cities`

#### 2. Cadastrar cidade

**Método:** POST

`http://localhost:8080/cities`

**Body (JSON):**

```json
{
    "name": "Recife"
}
```

**Retorno esperado:** HTTP 201 Created.

#### 3. Excluir cidade

**Método:** DELETE

`http://localhost:8080/cities/5`

**Retorno esperado:** HTTP 204 No Content, caso a cidade exista e não possua eventos associados.

Outros cenários:

- Cidade inexistente: HTTP 404 Not Found.
- Cidade com eventos associados: HTTP 400 Bad Request.

#### 4. Atualizar evento

**Método:** PUT

`http://localhost:8080/events/1`

**Body (JSON):**

```json
{
    "name": "Expo XP",
    "date": "2021-05-18",
    "url": "https://expoxp.com.br",
    "cityId": 7
}
```

**Retorno esperado:** HTTP 200 OK, caso o evento exista.

Caso o evento não exista, a API retorna HTTP 404 Not Found.

## Aprendizados

Durante a implementação, foram praticados conceitos importantes do desenvolvimento backend:

- Desenvolvimento orientado a testes.
- Organização em camadas (Controller, Service e Repository).
- Operações CRUD com Spring Data JPA.
- Relacionamentos entre entidades.
- Tratamento de exceções.
- Respostas HTTP e construção de APIs REST.
- Testes de integração com MockMvc.
- Validação manual de endpoints utilizando Postman e Bruno.

## 👤 Autor e Créditos

**Rafael Artur F Quaresma**

📌Implementação do TDD realizada a partir de um projeto-base fornecido pela plataforma, como parte de uma atividade prática do curso **Java Spring Expert**, da DevSuperior.
