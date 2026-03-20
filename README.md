#  CRUD API - Spring Boot

API REST desenvolvida em Java com Spring Boot para gerenciamento de usuários.

##  Tecnologias utilizadas

* Java 17
* Spring Boot
* Spring Data JPA
* PostgreSQL
* Maven
* Lombok

---

##  Funcionalidades

* ✅ Criar usuário
* ✅ Buscar usuário por email
* ✅ Atualizar usuário
* ✅ Deletar usuário

---

##  Endpoints

###  Criar usuário

POST `/usuario`

```json
{
  "nome": "Raphael",
  "email": "raphael2@email.com"
}
```

---

###  Buscar usuário

GET `/usuario?email=raphael@email.com`

---

###  Atualizar usuário

PUT `/usuario?id=1`

```json
{
  "nome": "Novo Nome",
  "email": "novo@email.com"
}
```

---

###  Deletar usuário

DELETE `/usuario?email=raphael@email.com`

---

##  Configuração do projeto

Configure o arquivo `application.properties`:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/crudapi
spring.datasource.username=postgres
spring.datasource.password=SUA_SENHA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

##  Como rodar o projeto

1. Clonar o repositório
2. Configurar o banco de dados PostgreSQL
3. Rodar a aplicação:

```
mvn spring-boot:run
```

4. A API estará disponível em:

```
http://localhost:8080
```

---

##  Demonstração

<img width="1919" height="491" alt="image" src="https://github.com/user-attachments/assets/b8f37d0a-2694-4915-b31c-09001b822196" />

---
<img width="1593" height="791" alt="image" src="https://github.com/user-attachments/assets/07a9a3f4-efc4-408a-8efe-801f510582ec" />



---




