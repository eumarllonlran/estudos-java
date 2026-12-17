# 3. Quality and Delivery

> 📅 **Period:** May 2027 · ⏳ **Status:** planned

Automated testing, containers, and continuous integration: what takes an API from a local environment to a professional delivery workflow.

## ✅ Checklist

### Testing
- [ ] Unit testing with JUnit 5
- [ ] Mocking with Mockito
- [ ] Integration testing with `@SpringBootTest` and MockMvc
- [ ] Testing against a real database with Testcontainers
- [ ] Test coverage with JaCoCo

### Docker
- [ ] Core concepts: images, containers, volumes, and networks
- [ ] Writing a `Dockerfile` for a Spring Boot application
- [ ] Docker Compose with the API and PostgreSQL

### CI/CD
- [ ] GitHub Actions: build and test on every push
- [ ] Code quality analysis
- [ ] Deploying the API to a cloud service

### Best Practices
- [ ] Clean Code and SOLID principles
- [ ] Logging with SLF4J
- [ ] Monitoring with Spring Boot Actuator

## 📂 Structure

```text
03-quality-and-delivery/
├── README.md        # This checklist
├── notes/           # Summaries of each topic
└── exercises/       # Sample tests, Dockerfiles, and workflows
```

## 🧪 Stage Project

Take the **hotel management REST API** to production: unit and integration tests, Docker Compose, and a GitHub Actions pipeline.

## 📚 References

- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito documentation](https://site.mockito.org/)
- [Docker documentation](https://docs.docker.com/)
- [GitHub Actions documentation](https://docs.github.com/en/actions)

---

⬅️ [Stage 2: Backend](../02-backend) · ➡️ [Projects](../projects)
