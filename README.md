<div align="center">

# 🔄 API Pedidos ↔ ERP

### API REST e worker em segundo plano que sincroniza os pedidos do site com o ERP legado

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/JWT-Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![IBM DB2](https://img.shields.io/badge/IBM_DB2-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)

> 🔒 **Código privado**: sistema interno da Bartz Móveis Planejados. Este repositório apresenta o projeto: problema, arquitetura, regras de negócio, decisões técnicas e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

> API rodando localmente com bancos em memória (H2) no lugar do DB2 e do MySQL, com pedidos fictícios.

| Endpoints no Swagger | Busca de pedido pelo Swagger |
|---|---|
| ![Swagger](assets/swagger.png) | ![Busca](assets/busca-pedido.png) |

---

## 🎯 Problema

Os pedidos dos lojistas entram pelo **site de pedidos online** (MySQL), mas a produção trabalha no **ERP legado** (IBM DB2). Os dois sistemas não se falavam: o nome e o endereço do cliente final precisavam ser copiados à mão para cada pedido no ERP, com risco de erro e atraso.

## 💡 Solução

Um serviço Spring Boot que roda 24/7 no servidor da empresa e faz duas coisas:

1. **Worker agendado (a cada 30 s):** encontra no ERP os pedidos novos ainda sem cliente, busca o cliente correspondente no banco do site e preenche os campos de observação do ERP, sem nenhuma ação manual.
2. **API REST protegida por JWT:** consulta e busca de pedidos para outros sistemas internos, com documentação Swagger.

## 📈 Resultado

- Fim da digitação manual de cliente e endereço no ERP.
- Os pedidos chegam à produção já identificados, em até 30 segundos depois de entrar no ERP.

---

## 🏗️ Arquitetura e fluxo

```mermaid
flowchart TD
    subgraph Worker["🕒 Worker agendado (@Scheduled, 30 s)"]
        A["ERP (DB2)<br/>pedidos sem cliente"] --> B{"Número com 6 dígitos<br/>começando com 5?"}
        B -->|Sim| C["Normaliza: 512345 → 12345"]
        B -->|Não| D["Mantém o número"]
        C --> E["Site (MySQL)<br/>busca cliente e endereço"]
        D --> E
        E --> F["ERP (DB2)<br/>UPDATE com o número original"]
    end
    subgraph REST["🌐 API REST (JWT)"]
        G["POST /auth/login"] --> H["Token JWT"]
        I["GET /pedido"] --> J["Lista pedidos"]
        K["GET /pedido/search?pedido="] --> L["Busca por número parcial"]
        M["GET /actuator/health"] --> N["Monitoramento"]
    end
```

### Decisões técnicas

- **Multi-DataSource:** duas conexões simultâneas, com tecnologias e redes diferentes (DB2 na rede interna e MySQL na hospedagem do site), configuradas manualmente com `JdbcTemplate` para cada banco.
- **Regra de normalização:** alguns pedidos chegam ao ERP com 6 dígitos e prefixo `5`, enquanto o site guarda 5 dígitos. O worker normaliza para buscar e grava com o número original, sem quebrar a consistência.
- **Segurança:** Spring Security stateless com JWT, usando a minha biblioteca [JWT-Package](https://github.com/betolara1/JWT-Package); credenciais só em variáveis de ambiente.
- **Operação:** empacotado como `.jar`, sobe como serviço no boot do servidor Windows, com logs em arquivo e health check pelo Actuator.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot · Spring Web · Spring Scheduling |
| Dados | Spring JDBC (`JdbcTemplate`) · Multi-DataSource · IBM DB2 · MySQL |
| Segurança | Spring Security · JWT (biblioteca própria) |
| Documentação | SpringDoc OpenAPI / Swagger UI |
| Observabilidade | Spring Boot Actuator |
| Produtividade | Lombok · Maven |

---

## 🔗 Projetos relacionados

- [JWT-Package](https://github.com/betolara1/JWT-Package): biblioteca de autenticação usada nesta API.
- [Bartz Pedidos Online](https://github.com/betolara1/Bartz-Pedidos-Online-Showcase): o portal cujos pedidos esta API leva ao ERP.
- [Global-Exception-Handler](https://github.com/betolara1/Global-Exception-Handler): tratamento padronizado de erros.

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
