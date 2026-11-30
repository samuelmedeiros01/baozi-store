# Baozi Store - API REST

API REST simples para controle de clientes, produtos e pedidos da Baozi Store.

Tecnologias: Java 17, Spring Boot 3, Spring Data JPA, H2, Postman.

## Como rodar
```
mvn spring-boot:run
```
A API sobe em http://localhost:8080

## Endpoints
| Recurso  | POST        | GET (todos) | GET por id        | DELETE            |
|----------|-------------|-------------|-------------------|-------------------|
| Cliente  | /clientes   | /clientes   | /clientes/{id}    | /clientes/{id}    |
| Produto  | /produtos   | /produtos   | /produtos/{id}    | /produtos/{id}    |
| Pedido   | /pedidos    | /pedidos    | /pedidos/{id}     | /pedidos/{id}    |
