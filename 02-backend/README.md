# 2. Backend

> 📅 **Período:** março a abril de 2027 · 🔜 **Status:** próxima etapa

Desenvolvimento de APIs REST com Spring Boot, persistência com Spring Data JPA e boas práticas de arquitetura em camadas.

## ✅ Checklist

### Web e HTTP
- [ ] Protocolo HTTP: métodos, códigos de status, cabeçalhos e corpo da requisição
- [ ] Princípios REST e boas práticas de nomenclatura de endpoints
- [ ] JSON e testes de requisições com Postman ou Insomnia

### Spring Boot
- [ ] Criação de projetos com o Spring Initializr
- [ ] Injeção de dependências e inversão de controle
- [ ] `@RestController`, `@Service` e `@Repository`
- [ ] Arquitetura em camadas: controller, service e repository
- [ ] DTOs e mapeamento entre entidades e respostas
- [ ] Bean Validation (`@Valid`, `@NotBlank`, `@Email`)
- [ ] Tratamento global de erros com `@RestControllerAdvice`
- [ ] Configuração com `application.properties` e perfis (profiles)

### Persistência
- [ ] JPA e Hibernate: entidades e mapeamento objeto-relacional
- [ ] Relacionamentos: `@OneToMany`, `@ManyToOne` e `@ManyToMany`
- [ ] Spring Data JPA: repositórios e consultas derivadas
- [ ] Paginação e ordenação
- [ ] Migrações de banco de dados com Flyway
- [ ] Integração com PostgreSQL

### Segurança e documentação
- [ ] Spring Security: autenticação e autorização
- [ ] Autenticação stateless com JWT
- [ ] Documentação da API com Swagger (springdoc-openapi)

## 📂 Organização

```text
02-backend/
├── README.md        # Este checklist
├── anotacoes/       # Resumos de cada assunto
└── exercicios/      # Pequenas APIs para praticar cada conceito
```

## 🧪 Projeto da etapa

**API REST de gestão hoteleira:** reservas, hóspedes e quartos, aproveitando a modelagem do banco de dados feita na graduação, com Spring Boot, Spring Data JPA, PostgreSQL, validações e autenticação com JWT.

## 📚 Referências

- [Documentação do Spring Boot](https://docs.spring.io/spring-boot/)
- [Guias oficiais do Spring](https://spring.io/guides)
- [Documentação do Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
- [MDN: visão geral do HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Overview)

---

⬅️ [Etapa 1: Fundamentos](../01-fundamentos) · ➡️ [Etapa 3: Qualidade e entrega](../03-qualidade-e-entrega)
