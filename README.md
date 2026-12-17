# Baozi Store

API REST de estudo feita com Java 17 e Spring Boot 3.3.5 para cadastro de clientes, produtos e pedidos de uma loja de pão chinês (baozi), usando Spring Data JPA e banco H2 em memória.

## Como executar

É necessário ter JDK 17+ e Maven instalados (ou rodar direto pela IDE).

```bash
git clone https://github.com/alesvmcoding/baozi-store.git
cd baozi-store
mvn spring-boot:run
```

Para rodar os testes:

```bash
mvn test
```

A aplicação sobe em `http://localhost:8080`. O console do banco H2 fica em `http://localhost:8080/h2-console`, com JDBC URL `jdbc:h2:mem:baozidb`, usuário `sa` e senha vazia.

## Estrutura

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
| Cliente | `/clientes` | `/clientes` | `/clientes/{id}` | `/clientes/{id}` | `/clientes/{id}` |
| Produto | `/produtos` | `/produtos` | `/produtos/{id}` | `/produtos/{id}` | `/produtos/{id}` |
| Pedido | `/pedidos` | `/pedidos` | `/pedidos/{id}` | - | `/pedidos/{id}` |

No `POST /pedidos`, a API exige `cliente.id`, `produto.id` e `quantidade > 0` (retornando `400 Bad Request` quando faltam campos ou a quantidade é inválida) e devolve `404 Not Found` se o cliente ou produto não existir. Quando o pedido é criado (`201 Created`), a resposta retorna os objetos completos de `cliente` e `produto`.

## Exemplos de requisições

Cadastrar cliente (`POST /clientes`):

```bash
curl -X POST http://localhost:8080/clientes   -H "Content-Type: application/json"   -d '{"nome": "Maria Silva", "clienteDesde": "2026-10-11"}'
```

Cadastrar produto (`POST /produtos`):

```bash
curl -X POST http://localhost:8080/produtos   -H "Content-Type: application/json"   -d '{"nome": "Baozi de Carne", "preco": 8.50, "estoque": true}'
```

Criar pedido (`POST /pedidos`):

```bash
curl -X POST http://localhost:8080/pedidos   -H "Content-Type: application/json"   -d '{"cliente": {"id": 1}, "produto": {"id": 1}, "quantidade": 10}'
```
