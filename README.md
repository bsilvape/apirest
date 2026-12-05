# apirest

API REST de **cadastro de produtos** em Spring Boot, com persistência em MySQL, validação de dados e documentação via Swagger.

## 🧰 Stack

- Java 11
- Spring Boot 2.5
- Spring Data JPA / Hibernate
- MySQL
- Bean Validation (`javax.validation`)
- springfox-swagger 3.0
- Lombok
- Maven

## ▶️ Como rodar

1. Tenha um MySQL rodando e crie (ou deixe criar) o banco `produtos`:

   ```
   jdbc:mysql://localhost:3306/produtos
   ```

2. Ajuste usuário e senha em `src/main/resources/application.properties`.

3. Suba a aplicação:

   ```bash
   mvn spring-boot:run
   ```

A API fica em `http://localhost:8080` e a documentação em `http://localhost:8080/swagger-ui/`.

## 📍 Endpoints

Base: `/api`

| Método | Rota               | Descrição               |
|--------|--------------------|-------------------------|
| GET    | `/api/produtos`    | Lista todos os produtos |
| POST   | `/api/salvar`      | Cadastra um produto     |
| PUT    | `/api/atualizar`   | Atualiza um produto     |
| DELETE | `/api/apagar`      | Remove um produto       |

## 💡 Objetivo

CRUD completo demonstrando **JPA + validação + documentação OpenAPI** em um serviço Spring Boot enxuto.
