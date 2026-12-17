# Baozi Store — API REST

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![H2 Database](https://img.shields.io/badge/H2-Database-0000BB?style=for-the-badge&logo=databricks&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## Sobre o projeto

API REST em **Java 17** e **Spring Boot 3** para controle de clientes, produtos e pedidos de uma loja de pão chinês (*baozi*), utilizando **Spring Data JPA** e banco relacional **H2** em memória.

## Tecnologias

- Java 17
- Spring Boot 3.3.5 (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`)
- Banco de dados H2 em memória
- Maven

## Como executar

**Pré-requisitos:** JDK 17+ e Maven (ou uma IDE como IntelliJ IDEA, Eclipse ou VS Code).

```bash
git clone https://github.com/alesvmcoding/baozi-store.git
cd baozi-store
mvn spring-boot:run
```

Para executar os testes:

```bash
mvn test
```

A API sobe em `http://localhost:8080`.

- **Console do H2:** `http://localhost:8080/h2-console`
- **JDBC URL:** `jdbc:h2:mem:baozidb`
- **Usuário:** `sa` *(senha vazia)*

## Estrutura do projeto

```text
baozi-store/
├── pom.xml
└── src/main/
    ├── java/br/com/baozi/baozistore/
    │   ├── BaoziStoreApplication.java
    │   ├── controller/
    │   │   ├── ClienteController.java
    │   │   ├── PedidoController.java
    │   │   └── ProdutoController.java
    │   ├── model/
    │   │   ├── Cliente.java
    │   │   ├── Pedido.java
    │   │   └── Produto.java
    │   └── repository/
    │       ├── ClienteRepository.java
    │       ├── PedidoRepository.java
    │       └── ProdutoRepository.java
    └── resources/
        └── application.properties
```

## Endpoints

| Recurso | `POST` | `GET` (todos) | `GET /{id}` | `PUT /{id}` | `DELETE /{id}` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cliente** | `/clientes` | `/clientes` | `/clientes/{id}` | `/clientes/{id}` | `/clientes/{id}` |
| **Produto** | `/produtos` | `/produtos` | `/produtos/{id}` | `/produtos/{id}` | `/produtos/{id}` |
| **Pedido** | `/pedidos` | `/pedidos` | `/pedidos/{id}` | — | `/pedidos/{id}` |

### Regras de validação em `/pedidos`

- `POST /pedidos` exige `cliente.id`, `produto.id` e `quantidade > 0` (retorna `400 Bad Request` se ausentes ou inválidos).
- Retorna `404 Not Found` caso o cliente ou o produto informado não exista.
- Na criação bem-sucedida (`201 Created`), o retorno devolve os objetos completos de `cliente` e `produto` associados ao pedido.

## Exemplos de JSON e `curl`

### Cadastrar cliente (`POST /clientes`)

```json
{
  "nome": "Maria Silva",
  "clienteDesde": "2026-10-11"
}
```

```bash
curl -X POST http://localhost:8080/clientes   -H "Content-Type: application/json"   -d '{"nome": "Maria Silva", "clienteDesde": "2026-10-11"}'
```

### Cadastrar produto (`POST /produtos`)

```json
{
  "nome": "Baozi de Carne",
  "preco": 8.50,
  "estoque": true
}
```

```bash
curl -X POST http://localhost:8080/produtos   -H "Content-Type: application/json"   -d '{"nome": "Baozi de Carne", "preco": 8.50, "estoque": true}'
```

### Criar pedido (`POST /pedidos`)

```json
{
  "cliente": { "id": 1 },
  "produto": { "id": 1 },
  "quantidade": 10
}
```

```bash
curl -X POST http://localhost:8080/pedidos   -H "Content-Type: application/json"   -d '{"cliente": {"id": 1}, "produto": {"id": 1}, "quantidade": 10}'
```
