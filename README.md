# 🚀 Desafio NTT DATA – Microserviços com Spring Boot

Projeto desenvolvido como parte do bootcamp NTT DATA na DIO. O sistema simula um catálogo de produtos e pedidos, utilizando arquitetura de microsserviços com Spring Boot e Spring Cloud.

## 🧩 Tecnologias
- Java 17+
- Spring Boot
- Spring Cloud (Eureka, Gateway)
- REST APIs

## 📦 Microsserviços
- `catalog-service`: gerencia produtos
- `order-service`: simula pedidos
- `api-gateway`: roteia requisições
- `service-discovery`: Eureka Server

## ⚙️ Execução
```bash
# Suba cada serviço com Maven
mvn spring-boot:run

Autor
Desenvolvido por Diego como parte do desafio técnico da DIO.
