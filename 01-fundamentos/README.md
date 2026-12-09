# 1. Fundamentos

> 📅 **Período:** dezembro de 2026 a fevereiro de 2027 · 🟢 **Status:** em andamento

Base da linguagem Java, orientação a objetos, banco de dados relacional e controle de versão. É o que sustenta todas as etapas seguintes.

## ✅ Checklist

### Java básico
- [x] Instalação do JDK 21, configuração da IDE e primeiro programa
- [ ] Tipos primitivos, variáveis, operadores e conversão de tipos
- [ ] Estruturas condicionais (`if`, `switch`) e de repetição (`for`, `while`)
- [ ] Arrays e `String` (métodos mais usados, `StringBuilder`)
- [ ] Métodos, parâmetros, retorno e sobrecarga
- [ ] Leitura de dados com `Scanner`

### Orientação a objetos
- [ ] Classes, objetos, atributos e construtores
- [ ] Encapsulamento (getters, setters e modificadores de acesso)
- [ ] Herança, polimorfismo e sobrescrita de métodos
- [ ] Classes abstratas e interfaces
- [ ] `enum`, `record` e membros `static`
- [ ] `equals`, `hashCode` e `toString`

### Java intermediário
- [ ] Tratamento de exceções (`try/catch`, exceções personalizadas)
- [ ] Coleções: `List`, `Set`, `Map` e quando usar cada uma
- [ ] Generics
- [ ] Expressões lambda e Stream API
- [ ] `Optional`
- [ ] API de datas (`LocalDate`, `LocalDateTime`)
- [ ] Introdução ao Maven (`pom.xml`, dependências e ciclo de build)

### Banco de dados
- [ ] Modelagem relacional e normalização
- [ ] SQL: `SELECT`, `INSERT`, `UPDATE`, `DELETE`
- [ ] `JOIN`, `GROUP BY`, funções de agregação e subconsultas
- [ ] PostgreSQL na prática
- [ ] JDBC: conexão de uma aplicação Java com o banco

### Git e GitHub
- [ ] Comandos essenciais: `init`, `add`, `commit`, `push`, `pull`
- [ ] Branches, `merge` e resolução de conflitos
- [ ] Pull requests e Conventional Commits

## 📂 Organização

```text
01-fundamentos/
├── README.md        # Este checklist
├── anotacoes/       # Resumos de cada assunto
└── exercicios/      # Exercícios resolvidos, organizados por tema
```

## 🧪 Projeto da etapa

**Sistema de biblioteca no terminal:** cadastro de livros e usuários, empréstimos e devoluções, usando orientação a objetos, coleções, exceções e persistência em PostgreSQL via JDBC.

## 📚 Referências

- [Documentação oficial do Java 21](https://docs.oracle.com/en/java/javase/21/)
- [Dev.java: tutoriais oficiais](https://dev.java/learn/)
- [Documentação do PostgreSQL](https://www.postgresql.org/docs/)
- [Pro Git (livro gratuito em português)](https://git-scm.com/book/pt-br/v2)

---

⬅️ [Voltar para a trilha](../README.md) · ➡️ [Etapa 2: Backend](../02-backend)
