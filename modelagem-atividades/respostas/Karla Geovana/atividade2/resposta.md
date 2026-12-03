# Atividade 2 — Noções de UML

**Aluna:** Karla Geovana Gomes Trajano

## Exercício 1

O código da classe `Carro` e da `Main` está na pasta `exercicio1-carro`.

---

# Sistema de Biblioteca

## Etapa 1 — Requisitos

**1. Qual é o principal problema que o sistema pretende resolver?**

Controlar os livros, os empréstimos e as devoluções da biblioteca, evitando perdas e atrasos.

**2. Quem são os atores?**

Usuário e Bibliotecário.

**3. Requisitos funcionais**

- RF01: cadastrar livros.
- RF02: consultar livros.
- RF03: cadastrar usuários.
- RF04: registrar empréstimos.
- RF05: registrar devoluções.

**4. Requisitos não funcionais**

- RNF01: as consultas devem responder em até 3 segundos.
- RNF02: só o bibliotecário com login pode cadastrar livros.

**5. Regras de negócio do empréstimo**

- Só pode emprestar exemplar disponível.
- O usuário precisa estar cadastrado e sem atraso.
- Cada empréstimo tem uma data de devolução.
- Cada usuário tem um limite de livros emprestados.

---

## Etapa 2 — Casos de uso

```mermaid
flowchart LR
    U["Usuário"]
    B["Bibliotecário"]
    subgraph S["Sistema de Biblioteca"]
        C1(["Consultar livros"])
        C2(["Realizar empréstimo"])
        C3(["Devolver exemplar"])
        C4(["Cadastrar livro"])
        C5(["Consultar empréstimos em atraso"])
    end
    U --- C1
    U --- C2
    U --- C3
    B --- C1
    B --- C2
    B --- C3
    B --- C4
    B --- C5
```

---

## Etapa 3 — Diagrama de classes

```mermaid
classDiagram
    class Livro {
        -String titulo
        -String autor
        -String isbn
        +consultarDados() void
    }
    class Exemplar {
        -int codigo
        -boolean disponivel
        +emprestar() void
        +devolver() void
    }
    class Usuario {
        -String nome
        -String matricula
        +consultarDados() void
    }
    class Emprestimo {
        -Date dataEmprestimo
        -Date dataDevolucao
        +registrar() void
    }
    Livro "1" -- "1..*" Exemplar
    Usuario "1" -- "0..*" Emprestimo
    Exemplar "1" -- "0..*" Emprestimo
```

**1. Quais métodos cada classe deve ter?**

- Livro: `consultarDados()`
- Exemplar: `emprestar()` e `devolver()`
- Usuário: `consultarDados()`
- Empréstimo: `registrar()`

**2. Qual é o relacionamento entre Livro e Exemplar?**

Associação. Um livro tem vários exemplares (1 para 1..*).

**3. Qual é o relacionamento entre Usuário e Empréstimo?**

Associação. Um usuário realiza empréstimos (1 para 0..*).

**4. Um usuário pode ter vários empréstimos?**

Sim.

**5. Como representar as multiplicidades?**

Com números nas pontas da linha, como `1`, `0..1`, `1..*` e `0..*`.

---

## Etapa 4 — Diagrama de sequência

```mermaid
sequenceDiagram
    actor U as Usuário
    participant S as Sistema
    participant E as Exemplar

    U->>S: Solicita o empréstimo
    S->>E: Verifica a disponibilidade
    E-->>S: Resposta
    alt Disponível
        S->>S: Verifica se o usuário está autorizado
        S->>S: Registra o empréstimo
        S-->>U: Confirma a operação
    else Não disponível
        S-->>U: Informa que o exemplar não está disponível
    end
```
