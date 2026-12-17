# 3. Qualidade e entrega

> 📅 **Período:** maio de 2027 · ⏳ **Status:** planejada

Testes automatizados, containers e integração contínua: o que leva uma API do ambiente local para um fluxo de entrega profissional.

## ✅ Checklist

### Testes
- [ ] Testes unitários com JUnit 5
- [ ] Mocks com Mockito
- [ ] Testes de integração com `@SpringBootTest` e MockMvc
- [ ] Testes com banco real usando Testcontainers
- [ ] Cobertura de testes com JaCoCo

### Docker
- [ ] Conceitos: imagem, container, volume e rede
- [ ] `Dockerfile` para uma aplicação Spring Boot
- [ ] Docker Compose com API e PostgreSQL

### CI/CD
- [ ] GitHub Actions: build e testes a cada push
- [ ] Análise de qualidade de código
- [ ] Deploy da API em um serviço de nuvem

### Boas práticas
- [ ] Clean Code e princípios SOLID
- [ ] Logs com SLF4J
- [ ] Monitoramento com Spring Boot Actuator

## 📂 Organização

```text
03-qualidade-e-entrega/
├── README.md        # Este checklist
├── anotacoes/       # Resumos de cada assunto
└── exercicios/      # Testes, Dockerfiles e workflows de exemplo
```

## 🧪 Projeto da etapa

Levar a **API REST de gestão hoteleira** para produção: testes unitários e de integração, Docker Compose e pipeline no GitHub Actions.

## 📚 Referências

- [Guia do usuário do JUnit 5](https://junit.org/junit5/docs/current/user-guide/)
- [Documentação do Mockito](https://site.mockito.org/)
- [Documentação do Docker](https://docs.docker.com/)
- [Documentação do GitHub Actions](https://docs.github.com/pt/actions)

---

⬅️ [Etapa 2: Backend](../02-backend) · ➡️ [Projetos](../projetos)
