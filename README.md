<div align="center">

<img src="assets/img/banner.png" alt="Cajuí — Documentação Técnica" width="100%">

<br/>

# Cajuí — Documentação Técnica

**Sistema Acadêmico do Instituto Federal do Norte de Minas Gerais (IFNMG)**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-1f6f43?style=flat-square)](#controle-do-documento)
[![Status](https://img.shields.io/badge/status-est%C3%A1vel-brightgreen?style=flat-square)](#controle-do-documento)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-CC%20BY--SA%204.0-lightgrey?style=flat-square)](LICENSE)
[![Stack](https://img.shields.io/badge/stack-Yii2%20%C2%B7%20PHP%208.2%20%C2%B7%20PostgreSQL-4c9a2a?style=flat-square)](#23-stack-tecnol%C3%B3gica)
[![Diagramas](https://img.shields.io/badge/diagramas-Mermaid-ff6b6b?style=flat-square)](https://mermaid.js.org/)

</div>

> [!NOTE]
> **Documentação independente.** Este material descreve o Cajuí com base em evidências públicas, no Regulamento oficial (Resolução CONSUP nº 211/2021) e na inspeção de projetos de integração abertos. **Não é uma documentação oficial do IFNMG** e não substitui o regulamento nem os manuais institucionais. O sistema é desenvolvido e mantido pela Diretoria de Gestão de Tecnologia da Informação (DGTI) do IFNMG.

---

## Controle do documento

| Campo | Valor |
|---|---|
| **Documento** | Documentação técnica e funcional do Sistema Acadêmico Cajuí |
| **Versão** | `1.0.0` |
| **Status** | Estável |
| **Última atualização** | 2026-12-03 |
| **Idioma** | Português (Brasil) |
| **Público-alvo** | Desenvolvedores, integradores, administradores de TI, coordenações e equipes de auditoria |
| **Licença** | [CC BY-SA 4.0](LICENSE) |
| **Sistema documentado** | Cajuí — IFNMG |
| **Código-fonte oficial** | Não público |

### Convenções

Ao longo do documento, as afirmações são classificadas conforme a origem da evidência:

| Marcador | Significado |
|---|---|
| **[Confirmado]** | Observado diretamente no site oficial, em cabeçalhos HTTP, assets ou no regulamento |
| **[Inferido]** | Derivado de projeto público de integração; pode divergir do sistema oficial |
| **[Recomendado]** | Recomendação de engenharia, não comportamento observado |

Termos técnicos são mantidos em inglês quando consagrados (ex.: *deploy*, *rollback*, *token*). Nomes de tabelas, colunas e rotas aparecem em `backticks`.

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Arquitetura](#2-arquitetura)
3. [Modelo de domínio](#3-modelo-de-domínio)
4. [Módulos e funcionalidades](#4-módulos-e-funcionalidades)
5. [Regras de negócio](#5-regras-de-negócio)
6. [Fluxos operacionais](#6-fluxos-operacionais)
7. [Referência de dados](#7-referência-de-dados)
8. [Referência de API](#8-referência-de-api)
9. [Segurança](#9-segurança)
10. [Operação e implantação](#10-operação-e-implantação)
11. [Verificação e limitações](#11-verificação-e-limitações)
12. [Referências](#12-referências)
13. [Autoria e licença](#13-autoria-e-licença)

---

## 1. Visão geral

### 1.1 Propósito

O **Cajuí** é o sistema de gestão acadêmica do IFNMG. Ele centraliza o ciclo de vida acadêmico — do ingresso à conclusão — e serve como fonte oficial para matrícula, oferta de disciplinas, diários, notas, frequência, histórico, diplomas, declarações, estágios e atividades complementares.

O sistema atende múltiplos perfis (discentes, docentes, coordenações, registro acadêmico, pró-reitorias, empresas concedentes de estágio) e é utilizado como base para integrações institucionais e para o aplicativo **Cajuí Mobile**.

### 1.2 Escopo

| Dentro do escopo | Fora do escopo |
|---|---|
| Arquitetura, módulos e regras de negócio | Código-fonte oficial (não público) |
| Modelo de dados inferido | Acesso autenticado ao banco de produção |
| Rotas web e endpoints REST observados | Testes de penetração no ambiente oficial |
| Segurança e LGPD em nível de inventário | Certificação de segurança |
| Operação e recomendações de implantação | Procedimentos internos da DGTI |

### 1.3 Capacidades principais

- Autenticação por senha e por **Gov.br**.
- Gestão de pessoas, alunos, professores e unidades.
- Estrutura acadêmica: cursos, currículos, disciplinas, pré-requisitos e ocorrências de curso.
- Oferta por período letivo, com turmas, vagas e alocação de docentes.
- Matrícula, ajustes, trancamento, reativação e transferência.
- Diário de classe: aulas, conteúdos, presenças e notas.
- Cálculo de média, frequência, recuperação e situação final.
- Emissão de histórico, declarações, boletins, diplomas e relatórios.
- Gestão de estágios (SGE): empresas, convênios, seguros, supervisores e validação.
- Atividades complementares (SGAC): registro, anexos, validação e carga horária.
- Requerimentos online com anexos e acompanhamento.
- Controle de acesso baseado em papéis (RBAC).

### 1.4 Stack resumida

| Camada | Tecnologia | Evidência |
|---|---|---|
| Servidor web | Apache 2.4.41 (Ubuntu) | **[Confirmado]** cabeçalho `Server` |
| Runtime | PHP 8.2.35 | **[Confirmado]** cabeçalho `X-Powered-By` |
| Framework | Yii2 | **[Confirmado]** assets, CSRF, rotas |
| Front-end | Bootstrap 4.6.2, AdminLTE 3.2.0, jQuery | **[Confirmado]** assets versionados |
| Banco | PostgreSQL | **[Inferido]** projeto de integração |
| API | REST/JSON | **[Inferido]** projeto de integração |
| Autenticação de API | JWT | **[Inferido]** projeto de integração |
| Login federado | Gov.br | **[Confirmado]** notícia oficial e rota |

---

## 2. Arquitetura

### 2.1 Contexto do sistema

O Cajuí opera como um **monólito modular** publicado atrás do Apache, com clientes web e mobile, integração com o Gov.br e persistência em PostgreSQL.

```mermaid
flowchart TB
    subgraph Clientes["Clientes"]
        Browser["Navegador Web<br/>Bootstrap 4 + AdminLTE 3"]
        Mobile["Cajuí Mobile<br/>(Android / iOS)"]
        GovBr["Gov.br<br/>(Login Único)"]
    end

    subgraph Borda["Borda / Publicação"]
        Apache["Apache 2.4.41 (Ubuntu)<br/>mod_rewrite + HTTPS"]
    end

    subgraph Aplicacao["Aplicação Cajuí (monólito modular)"]
        Yii["Yii2 / PHP 8.2<br/>Controllers + Views + Widgets"]
        Auth["Autenticação e Sessão<br/>CSRF, RBAC, Gov.br"]
        Modulos["Módulos de Negócio<br/>Matrícula • Diário • Estágio • SGAC"]
        Rest["API REST<br/>JSON"]
        Jobs["Tarefas e Notificações<br/>e-mail / relatórios"]
    end

    subgraph Dados["Persistência"]
        PG[("PostgreSQL<br/>schemas: basico, graduacao")]
        Files[("Armazenamento de Arquivos<br/>documentos e anexos")]
    end

    subgraph Servicos["Serviços Institucionais"]
        Mail["Servidor de E-mail"]
        Gov["API Gov.br"]
        External["Sistemas externos"]
    end

    Browser --> Apache
    Mobile --> Apache
    GovBr --> Auth
    Apache --> Yii
    Yii --> Auth
    Yii --> Modulos
    Yii --> Rest
    Modulos --> Jobs
    Auth --> PG
    Modulos --> PG
    Rest --> PG
    Jobs --> Mail
    Modulos --> Files
    Auth --> Gov
    Rest --> External
```

> Versão estática: [`assets/img/arquitetura.png`](assets/img/arquitetura.png)

### 2.2 Componentes

| Componente | Responsabilidade | Tipo |
|---|---|---|
| **Apache** | Terminação HTTP/HTTPS, reescrita de URL, entrega de assets | Borda |
| **Yii2** | Roteamento, controllers, views, widgets e validação | Aplicação |
| **Autenticação** | Sessão, CSRF, RBAC e federação Gov.br | Aplicação |
| **Módulos de negócio** | Matrícula, diário, estágio, SGAC, requerimentos | Aplicação |
| **API REST** | Contrato JSON para apps e integrações | Interface |
| **PostgreSQL** | Persistência transacional (`basico`, `graduacao`) | Dados |
| **Armazenamento de arquivos** | Anexos de requerimentos, estágios e comprovantes | Dados |
| **Serviço de e-mail** | Notificações e recuperação de senha | Serviço |

### 2.3 Stack tecnológica

**Front-end [Confirmado]**

- Bootstrap `4.6.2`
- AdminLTE `3.2.0`
- jQuery + módulos `yii.js`
- FontAwesome
- Widgets Kartik (`ActiveForm`, `CheckboxX`, `KV Widgets`)
- Summernote, Toastr, Bootbox, Pace, OverlayScrollbars, iCheck

**Back-end [Confirmado]**

- PHP `8.2.35`
- Yii2 (MVC, ActiveForm, RBAC)
- Cookie `_csrf` com `HttpOnly` e `SameSite=Lax`

**API de integração [Inferido]**

| Item | Versão / tecnologia |
|---|---|
| Linguagem | Java 8 |
| Framework | Spring Boot 2.1.8 |
| Segurança | Spring Security |
| Persistência | JPA / Hibernate |
| Banco | PostgreSQL |
| Token | JWT (`jjwt 0.7.0`) |
| Hash | BCrypt |
| Build | Maven |

> [!WARNING]
> As versões do projeto de integração (Java 8, Spring Boot 2.1.8) estão defasadas. Para novas integrações, recomenda-se Java 17+ e Spring Boot 3.x, com manutenção de compatibilidade via contrato de API.

### 2.4 Integrações

| Integração | Direção | Protocolo | Observação |
|---|---|---|---|
| **Gov.br** | Entrada | OAuth/OIDC | Login único federal, desde 2023 |
| **Cajuí Mobile** | Saída | REST/JSON | Consumo por aplicativo Android/iOS |
| **API REST** | Bidirecional | HTTPS/JSON | Integrações e relatórios |
| **E-mail** | Saída | SMTP | Notificações e recuperação de senha |
| **Armazenamento** | Interno | Filesystem/objeto | Anexos e documentos |

### 2.5 Implantação

A topologia exata do ambiente oficial não é pública. O modelo abaixo é **[Recomendado]** para operação segura:

```text
Internet
   │  HTTPS (443)
   ▼
┌─────────────┐
│  WAF / LB   │
└──────┬──────┘
       ▼
┌─────────────┐     ┌──────────────────┐
│ Apache/PHP  │────▶│ PostgreSQL (HA)  │
│ (2+ nós)    │     │ backup + réplica │
└──────┬──────┘     └──────────────────┘
       │
       ├──▶ Armazenamento de arquivos
       └──▶ Serviço de e-mail
```

Requisitos mínimos sugeridos:

- PHP 8.2+ com extensões `pdo_pgsql`, `mbstring`, `intl`, `openssl`, `fileinfo`.
- PostgreSQL 14+ com backupPoint-in-Time Recovery (PITR).
- HTTPS obrigatório, TLS 1.2+.
- Separação de ambientes (`dev`, `homolog`, `prod`).
- Segredos em variáveis de ambiente ou cofre (nunca no repositório).

---

## 3. Modelo de domínio

### 3.1 Contextos delimitados

| Contexto | Responsabilidade | Schema |
|---|---|---|
| **Identidade e pessoas** | Usuários, pessoas, alunos, professores, unidades | `basico` |
| **Estrutura acadêmica** | Cursos, currículos, disciplinas, períodos | `graduacao` |
| **Oferta e matrícula** | Ofertas, turmas, contratos, matrículas | `graduacao` |
| **Avaliação** | Avaliações, notas, faltas, recuperação | `graduacao` |
| **Estágios (SGE)** | Empresas, convênios, seguros, validação | próprio |
| **Atividades complementares (SGAC)** | Atividades, comprovantes, carga horária | próprio |

### 3.2 Modelo entidade-relacionamento

```mermaid
erDiagram
    PESSOA ||--o| ALUNO : "é"
    PESSOA ||--o| PROFESSOR : "é"
    PESSOA }o--|| UNIDADE : "lotado em"
    PESSOA }o--|| CIDADE : "naturalidade"
    CIDADE }o--|| ESTADO : "pertence"
    USUARIO ||--|| PESSOA : "autentica"

    CURSO ||--o{ CURRICULO : "possui"
    CURSO ||--o{ OCORRENCIA_CURSO : "oferta"
    CURRICULO ||--o{ DISCIPLINA : "contém"
    OCORRENCIA_CURSO ||--o{ PERIODO_LETIVO : "organiza"
    PERIODO_LETIVO ||--o{ OFERTA : "abre"
    CURRICULO ||--o{ OFERTA : "origina"
    OFERTA }o--|| TURMA : "agrupa"
    OFERTA ||--o{ PROFESSOR_OFERTA : "tem docentes"
    PROFESSOR ||--o{ PROFESSOR_OFERTA : "leciona"
    CONTRATO ||--o{ MATRICULA : "gera"
    ALUNO ||--o{ CONTRATO : "assina"
    OFERTA ||--o{ MATRICULA : "recebe"
    MATRICULA ||--o{ AVALIACAO : "avalia"
    AVALIACAO ||--o{ NOTA_AVALIACAO : "compõe"
    MATRICULA ||--o{ NOTA_AVALIACAO : "obtém"
    MATRICULA ||--o{ FALTA : "registra"
    MATRICULA ||--o| RECUPERACAO : "realiza"
    OFERTA ||--o{ REGISTRO : "diário"

    USUARIO {
        int id PK
        string username
        string auth_key
        boolean status
    }
    PESSOA {
        int id PK
        string nome
        string nome_social
        string email
        string cpf
    }
    ALUNO {
        int id PK
        int pessoa_id FK
        string matricula
    }
    PROFESSOR {
        int id PK
        int pessoa_id FK
        string siape
    }
    CURSO {
        int id PK
        string nome
        string modalidade
    }
    DISCIPLINA {
        int id PK
        string nome
        int carga_horaria
    }
    OFERTA {
        int id PK
        int periodo_letivo_id FK
        int curriculo_id FK
        int turma_id FK
        int vaga
        boolean fechado
    }
    MATRICULA {
        int id PK
        int oferta_id FK
        int contrato_id FK
        string estado_matricula
        string tipo_matricula
        int frequencia
        int nota_final
    }
    AVALIACAO {
        int id PK
        int oferta_id FK
        string descricao
        int max_pontos
    }
    NOTA_AVALIACAO {
        int id PK
        int avaliacao_id FK
        int matricula_id FK
        int nota
    }
    FALTA {
        int id PK
        int matricula_id FK
        int registro_id FK
        boolean presenca
    }
    RECUPERACAO {
        int id PK
        int matricula_id FK
        int nota
    }
```

> Versão estática: [`assets/img/modelo-er.png`](assets/img/modelo-er.png)

### 3.3 Identidade e pessoas [Inferido]

O modelo usa herança JPA `JOINED`:

```text
basico.user
   └── basico.pessoa        (id compartilhado)
          ├── basico.aluno
          └── basico.professor
```

Consequências:

- `user`, `pessoa`, `aluno` e `professor` compartilham o mesmo `id`.
- Dados pessoais ficam em `pessoa`, evitando duplicação.
- A autenticação fica em `user`; a especialização, nas tabelas filhas.

### 3.4 Estrutura acadêmica [Inferido]

```text
curso 1──N curriculo 1──N disciplina
curso 1──N ocorrencia_curso 1──N periodo_letivo 1──N oferta
curriculo 1──N oferta
turma 1──N oferta
oferta 1──N professor_oferta N──1 professor
```

### 3.5 Avaliação [Inferido]

```text
aluno 1──N contrato 1──N matricula N──1 oferta
matricula 1──N nota_avaliacao N──1 avaliacao
matricula 1──N falta
matricula 1──1 recuperacao
oferta 1──N registro
```

### 3.6 Estados da matrícula

```mermaid
stateDiagram-v2
    [*] --> PreMatricula: Inscrição / processo seletivo
    PreMatricula --> Matriculado: Confirmação de matrícula
    Matriculado --> Trancado: Trancamento
    Trancado --> Matriculado: Reativação
    Matriculado --> Aprovado: Média e frequência mínimas
    Matriculado --> Recuperacao: Nota libera recuperação
    Recuperacao --> Aprovado: Nota da recuperação suficiente
    Recuperacao --> Reprovado: Nota insuficiente
    Matriculado --> Reprovado: Frequência abaixo do mínimo
    Matriculado --> Desistente: Abandono / não comparecimento
    Matriculado --> Transferido: Transferência
    Aprovado --> Concluido: Integralização do curso
    Reprovado --> Matriculado: Nova oferta / dependência
    Concluido --> [*]
    Desistente --> [*]
    Transferido --> [*]
```

> Versão estática: [`assets/img/estados-matricula.png`](assets/img/estados-matricula.png)

---

## 4. Módulos e funcionalidades

Os casos de uso abaixo resumem as interações por perfil e delimitam o escopo funcional do sistema.

```mermaid
flowchart LR
    Aluno(["Aluno"])
    Professor(["Professor"])
    Coordenacao(["Coordenação de Curso"])
    Secretaria(["Secretaria / Registro"])
    ProReitoria(["Pró-Reitoria / DGTI"])
    Empresa(["Empresa / Supervisor"])

    subgraph UC["Casos de uso do Cajuí"]
        U1["Autenticar (senha ou Gov.br)"]
        U2["Consultar notas, faltas e histórico"]
        U3["Realizar matrícula e ajustes"]
        U4["Solicitar declarações e requerimentos"]
        U5["Registrar atividades complementares"]
        U6["Lançar notas e frequência"]
        U7["Fechar e reabrir diário"]
        U8["Gerenciar oferta e turmas"]
        U9["Validar estágio e convênios"]
        U10["Gerenciar usuários, perfis e permissões"]
        U11["Emitir relatórios e indicadores"]
    end

    Aluno --> U1
    Aluno --> U2
    Aluno --> U3
    Aluno --> U4
    Aluno --> U5
    Professor --> U1
    Professor --> U6
    Professor --> U7
    Coordenacao --> U8
    Coordenacao --> U9
    Coordenacao --> U11
    Secretaria --> U3
    Secretaria --> U9
    Secretaria --> U11
    ProReitoria --> U10
    ProReitoria --> U11
    Empresa --> U9
```

> Versão estática: [`assets/img/casos-de-uso.png`](assets/img/casos-de-uso.png)

### 4.1 Autenticação

| Recurso | Rota | Descrição |
|---|---|---|
| Login por senha | `GET/POST /cajui/login` | Formulário com proteção CSRF |
| Login Gov.br | `GET /cajui/login-govbr` | Federação com o login único |
| Recuperação de senha | `GET/POST /cajui/recuperar-senha` | Envio de instruções |
| Alteração de senha | `GET/POST /cajui/alterar-senha` | Troca autenticada |
| Busca global | `POST /index.php/cajui/search?term=` | Pesquisa no sistema |

**Controles observados:** cookie `_csrf` (`HttpOnly`, `SameSite=Lax`), sessão autenticada e RBAC.

> [!IMPORTANT]
> O CPF já foi utilizado como senha de discentes (comunicado institucional de 2019). Essa prática é considerada insegura e não deve ser reutilizada. Prefira senhas fortes ou Gov.br.

### 4.2 Secretaria e registro acadêmico

- Cadastro e manutenção de pessoas, alunos e professores.
- Gestão de cursos, currículos, disciplinas e pré-requisitos.
- Matrícula, trancamento, reativação, transferência e conclusão.
- Emissão de histórico, declarações, boletins e diplomas.
- Controle de prazos e pendências documentais.

### 4.3 Processos seletivos e ingresso

- Oferta de vagas por curso e modalidade.
- Registro de candidatos e resultados.
- Conversão de aprovado em aluno matriculado.
- Controle de vagas, incluindo `vaga_calouros`.

### 4.4 Oferta e docência

- Abertura de período letivo com parâmetros acadêmicos.
- Criação de ofertas por período, currículo e turma.
- Alocação de professores (`professor_oferta`).
- Diário de classe com aulas, conteúdos, presenças e notas.

### 4.5 Avaliação

- Cadastro de avaliações com pontuação máxima (`max_pontos`).
- Lançamento de notas por avaliação e matrícula.
- Registro de faltas por aula/registro.
- Recuperação com nota própria.
- Cálculo de média, frequência e situação final.
- Fechamento de diário e consolidação da matrícula.

### 4.6 Gestão de estágios (SGE)

| Área | Recursos |
|---|---|
| Empresas | `empresa`, `tipo-empresa`, `instituicoes` |
| Convênios | `convenio`, `seguros`, `data-limite` |
| Pessoas | `supervisor-empresa`, `responsavel-legal` |
| Estágios | `aluno-estagios`, `novo-estagio`, `estagio` |
| Validação | `validar-estagio`, `estagios-validados`, `assinaturas-empresa`, `assinaturas-registro` |
| Configuração | `coordenador-curso`, `orientacao-estagios`, `permissao`, `area`, `setor`, `tipo-aproveitamento`, `proreitoria` |

### 4.7 Atividades complementares (SGAC)

- Catálogo de atividades por curso.
- Registro de atividade realizada.
- Anexo de certificados e comprovantes.
- Validação automática ou manual.
- Somatório de carga horária e verificação do mínimo.

### 4.8 Requerimentos online

- Solicitações de declarações, históricos, atividades complementares e dilação de prazo.
- Anexos e acompanhamento de tramitação.
- Integração com o fluxo de secretaria e coordenação.

### 4.9 Relatórios e notificações

- Relatórios acadêmicos e institucionais.
- Notificações por e-mail e avisos no sistema.
- Indicadores para gestão e pró-reitorias.

---

## 5. Regras de negócio

### 5.1 Catálogo de regras

| ID | Regra | Implementação esperada |
|---|---|---|
| **RN01** | Matrícula ativa exige `estado_matricula = 'MATRICULADO'` | filtro em consultas de matrícula |
| **RN02** | Só conta como docência o vínculo com `tipo_professor = 'PROFESSOR'` | `professor_oferta` |
| **RN03** | Oferta só recebe matrícula se `oferta.fechado = false` | validação na matrícula |
| **RN04** | Contrato só gera matrícula se `contrato.fechado = false` | validação na matrícula |
| **RN05** | Aprovação exige `nota >= nota_minima` **e** `frequencia >= frequencia_minima` | cálculo no fechamento |
| **RN06** | Recuperação só é liberada se `nota >= nota_libera_recuperacao` | cálculo no fechamento |
| **RN07** | Nota final considera avaliações e recuperação conforme o período | consolidação |
| **RN08** | Diário fechado não aceita lançamentos sem reabertura formal | bloqueio de escrita |
| **RN09** | Reabertura de diário em até 2 dias úteis | regulamento |
| **RN10** | Matrícula até 7 dias antes; ajustes até 15 dias após o início | regulamento |
| **RN11** | Atividades complementares exigem carga horária mínima | SGAC |
| **RN12** | Estágio válido exige convênio, seguro, supervisor e validação | SGE |

> [!NOTE]
> RN01–RN08 foram inferidas de consultas SQL e campos do projeto de integração. RN09–RN10 vêm do Regulamento CONSUP nº 211/2021. RN11–RN12 são inferidas dos módulos SGE/SGAC.

### 5.2 Cálculo de média e situação

Fórmula de referência **[Inferido]**:

```text
média = Σ(nota_avaliacao) / Σ(max_pontos) × 10
```

Situação final:

```text
se média >= nota_minima e frequencia >= frequencia_minima:
    APROVADO
senão se nota >= nota_libera_recuperacao:
    RECUPERAÇÃO
    se nota_recuperacao >= nota_minima:
        APROVADO
    senão:
        REPROVADO
senão:
    REPROVADO
```

> A escala e a fórmula podem variar por curso, campus ou período. Os parâmetros `nota_minima`, `frequencia_minima` e `nota_libera_recuperacao` ficam em `periodo_letivo`.

---

## 6. Fluxos operacionais

### 6.1 Autenticação

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant N as Navegador
    participant A as Apache + PHP (Yii2)
    participant S as Sessão / Banco
    participant G as Gov.br (opcional)

    U->>N: Acessa /cajui/login
    N->>A: GET /cajui/login
    A->>S: Cria sessão e token CSRF
    A-->>N: HTML do formulário + cookie _csrf
    N-->>U: Exibe tela de login

    alt Login com senha Cajuí
        U->>N: Informa usuário e senha
        N->>A: POST /cajui/login (com _csrf)
        A->>A: Valida CSRF
        A->>S: Consulta usuário e verifica hash
        alt Credenciais válidas
            A->>S: Registra sessão autenticada
            A-->>N: Redireciona para o painel
        else Credenciais inválidas
            A-->>N: Mensagem de erro
        end
    else Login com Gov.br
        U->>N: Clica em "Entrar com Gov.br"
        N->>A: GET /cajui/login-govbr
        A->>G: Redireciona para autorização
        G-->>A: Retorna código e dados do cidadão
        A->>S: Localiza ou vincula usuário
        A->>S: Registra sessão autenticada
        A-->>N: Redireciona para o painel
    end

    A-->>N: Aplica RBAC conforme perfil
    N-->>U: Exibe apenas funcionalidades permitidas
```

> Versão estática: [`assets/img/login-sequencia.png`](assets/img/login-sequencia.png)

### 6.2 Lançamento de notas e fechamento de diário

```mermaid
sequenceDiagram
    autonumber
    actor P as Professor
    participant UI as Diário (Yii2)
    participant API as Camada de Aplicação
    participant DB as PostgreSQL (graduacao)
    participant AL as Aluno

    P->>UI: Abre oferta/turma do período
    UI->>DB: Consulta avaliações e matrículas
    DB-->>UI: Lista de alunos e avaliações
    P->>UI: Informa notas e presenças
    UI->>API: Envia formulário (com CSRF)
    API->>API: Valida período aberto e vínculo do professor
    API->>DB: Grava nota_avaliacao e falta
    DB-->>API: Confirmação

    P->>UI: Solicita fechamento do diário
    API->>DB: Lê nota_minima, frequencia_minima e nota_libera_recuperacao
    API->>API: Calcula média, frequência e situação
    alt Média abaixo do mínimo e recuperação permitida
        API->>DB: Marca aluno para recuperação
    else Aprovado por média e frequência
        API->>DB: Atualiza matrícula para APROVADO
    else Reprovado por falta ou nota
        API->>DB: Atualiza matrícula para REPROVADO
    end
    API->>DB: Fecha diário (fechado = true)
    DB-->>AL: Notas e situação ficam disponíveis
    UI-->>P: Confirma fechamento e pendências
```

> Versão estática: [`assets/img/lancamento-notas.png`](assets/img/lancamento-notas.png)

### 6.3 Estágio (SGE)

```mermaid
flowchart TD
    A["Aluno consulta estágios"] --> B["Cadastra empresa e responsável legal"]
    B --> C["Firma convênio com a instituição"]
    C --> D["Seleciona supervisor na empresa"]
    D --> E["Cria novo estágio"]
    E --> F["Anexa plano, seguro e documentação"]
    F --> G{"Coordenação valida?"}
    G -->|Não| H["Devolve com pendências"]
    H --> F
    G -->|Sim| I["Estágio autorizado"]
    I --> J["Aluno realiza o estágio"]
    J --> K["Supervisor e orientador acompanham"]
    K --> L["Registro de atividades e frequência"]
    L --> M{"Relatório final entregue?"}
    M -->|Não| L
    M -->|Sim| N["Assinaturas da empresa"]
    N --> O["Registro acadêmico valida"]
    O --> P["Estágio concluído e registrado no histórico"]
```

> Versão estática: [`assets/img/fluxo-estagio.png`](assets/img/fluxo-estagio.png)

### 6.4 Atividades complementares (SGAC)

```mermaid
flowchart TD
    A["Aluno acessa Atividades Complementares"] --> B["Seleciona a atividade realizada"]
    B --> C["Informa carga horária e período"]
    C --> D["Anexa certificado ou comprovante"]
    D --> E["Envia solicitação"]
    E --> F{"Validação automática?"}
    F -->|Compatível| G["Crédito deferido"]
    F -->|Inconsistente| H["Análise manual da coordenação"]
    H --> I{"Coordenador aprova?"}
    I -->|Sim| G
    I -->|Não| J["Solicitação indeferida com justificativa"]
    G --> K["Soma no total do aluno"]
    K --> L{"Atingiu o mínimo exigido?"}
    L -->|Não| A
    L -->|Sim| M["Requisito cumprido"]
    J --> A
```

> Versão estática: [`assets/img/fluxo-atividades-complementares.png`](assets/img/fluxo-atividades-complementares.png)

### 6.5 Jornadas de referência

```mermaid
flowchart TD
    A["Acessa o Cajuí"] --> B{"Tem conta?"}
    B -->|Não| C["Primeiro acesso / recuperação"]
    B -->|Sim| D["Login com senha ou Gov.br"]
    C --> D
    D --> E["Painel do aluno"]
    E --> F["Consulta oferta do período"]
    F --> G["Realiza matrícula e ajustes"]
    G --> H["Acompanha aulas, notas e faltas"]
    H --> I{"Precisa de declaração ou requerimento?"}
    I -->|Sim| J["Abre solicitação com anexos"]
    I -->|Não| K["Segue no semestre"]
    J --> L["Acompanha tramitação"]
    K --> M["Consulta resultado final"]
    L --> M
    M --> N{"Concluiu o curso?"}
    N -->|Sim| O["Solicita histórico e diploma"]
    N -->|Não| F
```

---

## 7. Referência de dados

### 7.1 Schemas

| Schema | Finalidade | Tabelas principais |
|---|---|---|
| `basico` | Pessoas, usuários, unidades e localidades | `user`, `pessoa`, `aluno`, `professor`, `unidade`, `cidade`, `estado`, `perfis` |
| `graduacao` | Estrutura e vida acadêmica | `curso`, `ocorrencia_curso`, `curriculo`, `disciplina`, `periodo_letivo`, `oferta`, `turma`, `professor_oferta`, `contrato`, `matricula`, `avaliacao`, `nota_avaliacao`, `registro`, `falta`, `recuperacao` |

### 7.2 Dicionário de dados

#### `basico.user`

| Coluna | Tipo | Restrição | Descrição |
|---|---|---|---|
| `id` | inteiro | PK | Compartilhado com `pessoa` |
| `username` | texto | único | Login |
| `apelido` | texto | | Nome de exibição |
| `auth_key` | texto | | Chave de autenticação |
| `password_reset_token` | texto | | Token de recuperação |
| `status` | booleano | | Ativo/inativo |
| `created_at` | inteiro | | Timestamp Unix |
| `updated_at` | inteiro | | Timestamp Unix |

#### `basico.pessoa`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | inteiro | PK/FK para `user` |
| `nome` | texto | Nome completo |
| `nome_social` | texto | Nome social |
| `email` | texto | E-mail principal |
| `email_alternativo` | texto | E-mail alternativo |
| `cpf` | texto | Dado pessoal sensível |
| `data_nascimento` | data | Dado pessoal |
| `sexo` | texto | Dado demográfico |
| `estado_civil` | texto | Dado demográfico |
| `unidade_id` | inteiro | FK para `unidade` |
| `lattes` | texto | Currículo Lattes |

#### `graduacao.periodo_letivo`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | inteiro | PK |
| `ano` | inteiro | Ano letivo |
| `semestre` | inteiro | Semestre |
| `ocorrencia_curso_id` | inteiro | FK para `ocorrencia_curso` |
| `data_inicio` | data | Início da vigência |
| `data_fim` | data | Fim da vigência |
| `nota_minima` | decimal | Nota mínima para aprovação |
| `frequencia_minima` | decimal | Frequência mínima |
| `nota_libera_recuperacao` | decimal | Nota que libera recuperação |
| `fechado` | booleano | Bloqueio do período |
| `modalidade` | texto | Presencial/EAD |

#### `graduacao.oferta`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | inteiro | PK |
| `periodo_letivo_id` | inteiro | FK para `periodo_letivo` |
| `curriculo_id` | inteiro | FK para `curriculo` |
| `turma_id` | inteiro | FK para `turma` |
| `vaga` | inteiro | Vagas totais |
| `vaga_calouros` | inteiro | Vagas para calouros |
| `fechado` | booleano | Bloqueia novas matrículas |
| `usa_diario` | booleano | Indica uso de diário |
| `objetivo_geral` | texto | Plano de ensino |
| `objetivos_especifico` | texto | Plano de ensino |

#### `graduacao.matricula`

| Coluna | Tipo | Descrição |
|---|---|---|
| `id` | inteiro | PK |
| `oferta_id` | inteiro | FK para `oferta` |
| `curriculo_id` | inteiro | FK para `curriculo` |
| `contrato_id` | inteiro | FK para `contrato` |
| `estado_matricula` | texto | Ex.: `MATRICULADO` |
| `tipo_matricula` | texto | Ex.: normal, dependência |
| `frequencia` | inteiro | Frequência consolidada |
| `nota_final` | inteiro | Nota consolidada |
| `data_inicio` | data | Início da matrícula |
| `data_fim` | data | Fim da matrícula |

#### `graduacao.avaliacao` / `graduacao.nota_avaliacao`

| Tabela | Coluna | Tipo | Descrição |
|---|---|---|---|
| `avaliacao` | `id` | inteiro | PK |
| `avaliacao` | `oferta_id` | inteiro | FK para `oferta` |
| `avaliacao` | `descricao` | texto | Descrição |
| `avaliacao` | `max_pontos` | inteiro | Pontuação máxima |
| `nota_avaliacao` | `id` | inteiro | PK |
| `nota_avaliacao` | `avaliacao_id` | inteiro | FK para `avaliacao` |
| `nota_avaliacao` | `matricula_id` | inteiro | FK para `matricula` |
| `nota_avaliacao` | `nota` | inteiro | Nota obtida |

#### `graduacao.falta` / `graduacao.recuperacao`

| Tabela | Coluna | Tipo | Descrição |
|---|---|---|---|
| `falta` | `id` | inteiro | PK (gerado no mapeamento) |
| `falta` | `matricula_id` | inteiro | FK para `matricula` |
| `falta` | `registro_id` | inteiro | FK para `registro` |
| `falta` | `presenca` | booleano | Presença na aula |
| `recuperacao` | `id` | inteiro | PK |
| `recuperacao` | `matricula_id` | inteiro | FK para `matricula` |
| `recuperacao` | `nota` | inteiro | Nota da recuperação |

> [!NOTE]
> O projeto de integração registra que a tabela `falta` **não possui `id`** no banco original. O mapeamento JPA cria um identificador para viabilizar a entidade. Trata-se de dívida técnica que deve ser resolvida com chave primária explícita.

### 7.3 Auditoria

Tabelas principais utilizam:

| Coluna | Tipo | Uso |
|---|---|---|
| `created_at` | inteiro | Timestamp de criação (Unix) |
| `updated_at` | inteiro | Timestamp de atualização |
| `created_by` | inteiro | Usuário criador (quando presente) |
| `updated_by` | inteiro | Usuário atualizador (quando presente) |

**[Recomendado]** padronizar auditoria em todas as tabelas sensíveis e manter log de alterações com valor anterior e novo, especialmente para `nota_avaliacao`, `matricula` e `recuperacao`.

### 7.4 Índices e restrições recomendados

```sql
-- Integridade e desempenho (recomendado)
CREATE INDEX idx_matricula_oferta      ON graduacao.matricula (oferta_id);
CREATE INDEX idx_matricula_contrato    ON graduacao.matricula (contrato_id);
CREATE INDEX idx_nota_avaliacao_avaliacao ON graduacao.nota_avaliacao (avaliacao_id);
CREATE INDEX idx_nota_avaliacao_matricula ON graduacao.nota_avaliacao (matricula_id);
CREATE INDEX idx_falta_matricula       ON graduacao.falta (matricula_id);
CREATE INDEX idx_oferta_periodo        ON graduacao.oferta (periodo_letivo_id);
CREATE UNIQUE INDEX uq_nota_avaliacao  ON graduacao.nota_avaliacao (avaliacao_id, matricula_id);
```

---

## 8. Referência de API

### 8.1 Rotas web

| Método | Rota | Autenticação | Descrição |
|---|---|---|---|
| `GET/POST` | `/cajui/login` | pública | Login por senha |
| `GET` | `/cajui/login-govbr` | pública | Login Gov.br |
| `GET/POST` | `/cajui/recuperar-senha` | pública | Recuperação de senha |
| `GET/POST` | `/cajui/alterar-senha` | autenticada | Alteração de senha |
| `POST` | `/index.php/cajui/search?term=` | autenticada | Busca global |

### 8.2 Endpoints REST [Inferido]

| Recurso | Base | Métodos observados |
|---|---|---|
| Autenticação | `/login`, `/auth/refresh_token` | `POST` |
| Usuário | `/usuario` | `GET`, `PUT` |
| Pessoa | `/pessoa` | `GET` |
| Aluno | `/aluno` | `GET` |
| Professor | `/professor` | `GET` |
| Unidade | `/unidade` | `GET` |
| Cidade | `/cidade` | `GET` |
| Estado | `/estado` | `GET` |
| Curso | `/curso` | `GET` |
| Currículo | `/curriculo` | `GET` |
| Disciplina | `/disciplina` | `GET` |
| Ocorrência de curso | `/ocorrenciacurso` | `GET` |
| Período letivo | `/periodoletivo` | `GET` |
| Oferta | `/oferta` | `GET` |
| Turma | `/turma` | `GET` |
| Professor/oferta | `/professoroferta` | `GET` |
| Contrato | `/contrato` | `GET` |
| Matrícula | `/matricula` | `GET` |
| Avaliação | `/avaliacao` | `GET` |
| Nota de avaliação | `/notaavaliacao` | `GET` |
| Registro | `/registro` | `GET` |
| Falta | `/falta` | `GET` |
| Recuperação | `/recuperacao` | `GET` |

### 8.3 Autenticação JWT [Inferido]

**Requisição**

```http
POST /login
Content-Type: application/json

{
  "username": "usuario",
  "senha": "********"
}
```

**Resposta**

```http
HTTP/1.1 200 OK
Authorization: Bearer <token>
Content-Type: application/json

{
  "username": "usuario"
}
```

**Parâmetros do token**

| Item | Valor observado |
|---|---|
| Algoritmo | HMAC (assinatura simétrica) |
| Expiração | 1.200.000 ms (20 minutos) |
| Renovação | `POST /auth/refresh_token` |
| Header | `Authorization: Bearer <token>` |

**Exemplo de consumo**

```bash
TOKEN=$(curl -s -X POST https://exemplo/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"usuario","senha":"senha"}' \
  | jq -r '.token')

curl -s https://exemplo/api/matricula \
  -H "Authorization: Bearer $TOKEN"
```

### 8.4 Boas práticas de contrato **[Recomendado]**

- Versionar a API (`/v1/...`).
- Publicar contrato **OpenAPI 3.1**.
- Padronizar erros com `application/problem+json` (RFC 9457).
- Usar paginação por cursor ou `page`/`page_size`.
- Aplicar `ETag`/`If-None-Match` em consultas de leitura.
- Limitar taxa por cliente (`429 Too Many Requests`).

Exemplo de erro padronizado:

```json
{
  "type": "https://api.exemplo/errors/validation",
  "title": "Dados inválidos",
  "status": 422,
  "detail": "O campo 'nota' deve estar entre 0 e max_pontos.",
  "instance": "/v1/notaavaliacao"
}
```

---

## 9. Segurança

### 9.1 Controles observados

| Controle | Status | Evidência |
|---|---|---|
| CSRF | Ativo | cookie `_csrf` + meta tag |
| `HttpOnly` | Ativo | cabeçalho `Set-Cookie` |
| `SameSite=Lax` | Ativo | cabeçalho |
| Sessão autenticada | Ativo | fluxo de login |
| RBAC | Ativo | `admin.js` e telas de permissão |
| Gov.br | Ativo | notícia oficial e rota |
| HTTPS | Esperado em produção | site oficial |

### 9.2 Riscos identificados no projeto de integração

> [!WARNING]
> Os itens abaixo foram observados no projeto público `cajuiapp-back`. Não há confirmação de que ocorram no sistema oficial, mas servem como alerta de referência.

| ID | Risco | Impacto | Recomendação |
|---|---|---|---|
| **SEC-01** | `GET` público em `/avaliacao/**`, `/falta/**`, `/registro/**`, `/matricula/**`, `/oferta/**`, `/professoroferta/**`, `/usuario/**` | Exposição de dados | Exigir autenticação e autorização |
| **SEC-02** | Segredo JWT hardcoded | Falsificação de token | Mover para variável de ambiente/cofre |
| **SEC-03** | Senha de banco hardcoded | Comprometimento do banco | Rotação + cofre de segredos |
| **SEC-04** | `auth_key` usado como credencial | Autenticação indevida | Usar hash de senha dedicado |
| **SEC-05** | Ausência de paginação/limites | Vazamento em massa | Paginação + rate limit |

### 9.3 LGPD

O Cajuí trata dados pessoais e dados pessoais sensíveis. Inventário mínimo:

| Categoria | Exemplos | Base legal provável |
|---|---|---|
| Identificação | nome, CPF, RG, nascimento | política pública / obrigação legal |
| Contato | e-mail, telefone, endereço | política pública |
| Acadêmico | matrícula, notas, frequência, histórico | política pública |
| Benefícios | bolsas e auxílios | política pública |
| Saúde/deficiência | laudos e adaptações | consentimento / obrigação legal |
| Estágio | empresa, supervisor, seguro | execução de contrato |

Princípios aplicáveis: minimização, finalidade, segurança, transparência, retenção definida e atendimento aos direitos do titular.

### 9.4 Checklist de hardening **[Recomendado]**

- [ ] RBAC validado no servidor em todas as rotas.
- [ ] Segredos fora do código (ambiente/cofre).
- [ ] HTTPS + HSTS.
- [ ] Rate limiting e proteção contra força bruta.
- [ ] Auditoria de acessos e alterações sensíveis.
- [ ] Revisão de permissões de `GET`.
- [ ] Hash de senha com BCrypt/Argon2 e política forte.
- [ ] Plano de resposta a incidentes e DPO institucional.
- [ ] Backup criptografado com teste de restauração.
- [ ] SAST/DAST periódicos.

---

## 10. Operação e implantação

### 10.1 Requisitos

| Componente | Versão mínima |
|---|---|
| PHP | 8.2 |
| Extensões PHP | `pdo_pgsql`, `mbstring`, `intl`, `openssl`, `fileinfo` |
| Apache | 2.4 |
| PostgreSQL | 14 |
| Node (build de assets) | 18+ (se aplicável) |

### 10.2 Configuração **[Recomendado]**

Use variáveis de ambiente para credenciais:

```env
APP_ENV=production
APP_URL=https://cajui.exemplo.edu.br
DB_HOST=db.internal
DB_PORT=5432
DB_NAME=cajui
DB_USER=cajui_app
DB_PASSWORD=<segredo>
JWT_SECRET=<segredo>
JWT_TTL=1200000
MAIL_HOST=smtp.internal
MAIL_PORT=587
GOVBR_CLIENT_ID=<id>
GOVBR_CLIENT_SECRET=<segredo>
```

> Nunca versione `.env` nem credenciais. Mantenha `.env.example` apenas com valores fictícios.

### 10.3 Backup e recuperação

| Item | Política sugerida |
|---|---|
| Frequência | Diária (full) + WAL contínuo |
| Retenção | 30 dias (diário), 12 meses (mensal) |
| Criptografia | Em repouso e em trânsito |
| Teste de restauração | Mensal |
| RPO | ≤ 15 minutos |
| RTO | ≤ 4 horas |

### 10.4 Monitoramento e logs

- Métricas: latência, taxa de erro, conexões ao banco, uso de disco.
- Logs estruturados (JSON) com `request_id`, usuário e rota.
- Alertas para falhas de login, picos de erro e indisponibilidade.
- Retenção de logs compatível com LGPD e auditoria.

### 10.5 Runbook

| Cenário | Ação |
|---|---|
| Erro 5xx generalizado | Verificar Apache/PHP, logs e conexão com o banco |
| Lentidão | Analisar consultas lentas e índices |
| Falha de login | Verificar sessão, CSRF e Gov.br |
| Disco cheio | Limpar assets temporários e anexos órfãos |
| Incidente de segurança | Isolar, preservar evidências, notificar DPO |
| Rollback | Reverter para a última release estável e restaurar backup se necessário |

---

## 11. Verificação e limitações

### 11.1 Fontes

| Fonte | Tipo | Uso |
|---|---|---|
| Site `cajui.ifnmg.edu.br` | Primária | Cabeçalhos, assets, rotas públicas |
| Resolução CONSUP nº 211/2021 | Primária | Finalidade, atribuições, prazos |
| Portal e notícias do IFNMG | Primária | Gov.br, requerimentos, histórico |
| `gustavoacinfo/cajuiapp-back` | Secundária | Modelo de dados e regras (inferência) |
| `matheus-sl2/sge-cajui-e2e-testes` | Secundária | Rotas e perfis do SGE |
| `peulearning/module-cajui-SGAC` | Secundária | Estrutura do SGAC |

### 11.2 Matriz de verificação

| Afirmação | Fonte | Confiança |
|---|---|---|
| O Cajuí é o sistema acadêmico oficial do IFNMG | Portal + regulamento | **Alta** |
| Usa PHP + Yii2 | Cabeçalhos e assets | **Alta** |
| Front-end Bootstrap 4 + AdminLTE 3 | Assets versionados | **Alta** |
| Login via Gov.br | Notícia 2023 + rota | **Alta** |
| Schemas `basico` e `graduacao` | Projeto de integração | **Média** |
| Tabelas e colunas descritas | Projeto de integração | **Média** |
| Regras RN01–RN08 | SQL + regulamento | **Média** |
| Rotas do SGE | Suíte de testes pública | **Média** |
| Fluxo do SGAC | Projeto público + notícia | **Média** |
| Endpoints REST com JWT | Projeto de integração | **Média** |
| Riscos SEC-01–SEC-05 no oficial | Projeto de integração | **Baixa** (indicativo) |
| Arquitetura interna exata do oficial | Não inspecionada | **Baixa** |

### 11.3 Limitações

- O código-fonte oficial não foi inspecionado.
- O banco oficial não foi acessado.
- Não houve teste autenticado no ambiente oficial.
- As capturas limitam-se às páginas públicas.
- Nomes de tabelas/colunas podem divergir do oficial.
- Regras de cálculo podem variar por curso, campus ou período.
- A topologia de implantação não pôde ser confirmada.
- Este documento não substitui a documentação oficial nem o regulamento.

> [!NOTE]
> Nenhuma tentativa de invasão, burla de autenticação, extração de dados pessoais ou engenharia social foi realizada. Todo o material é público ou inferido de repositórios abertos.

### 11.4 Versionamento

| Versão | Data | Mudança |
|---|---|---|
| `1.0.0` | 2026-12-03 | Versão inicial da documentação técnica |

Política sugerida: **SemVer** (`MAJOR.MINOR.PATCH`), com registro de mudanças a cada revisão relevante de arquitetura, dados ou API.

---

## 12. Referências

### Documentos oficiais

1. **IFNMG. Resolução CONSUP nº 211, de 28/12/2021** — Regulamento do Sistema Acadêmico Cajuí. <https://documento.ifnmg.edu.br/action.php?kt_path_info=ktcore.actions.document.view&fDocumentId=76529>
2. **IFNMG. Portal — Sistema Acadêmico Cajuí.** <https://www.ifnmg.edu.br/ensino/26-portal/ensino/38374-sistema-academico-cajui>
3. **IFNMG. Vídeos institucionais sobre o Cajuí.** <https://ifnmg.edu.br/noticias-ara/noticias-2010/26-portal/ensino/38375-videos-institucionais-sobre-a-utilizacao-do-sistema-academico-cajui>

### Notícias institucionais

4. **Gov.br integrado ao Cajuí (2023).** <https://www.ifnmg.edu.br/mais-noticias-portal/646-portal-noticias-2023/31531-atualizacao-do-sistema-academico-cajui-permite-autenticacao-de-usuarios-com-login-unico-do-gov-br>
5. **Solicitações online pelo Cajuí (2021).** <https://www.ifnmg.edu.br/mais-noticias-portal/591-portal-noticias-2021/26573-estudantes-do-ifnmg-poderao-fazer-diversas-solicitacoes-pelo-sistema-academico-cajui-funcionalidade-ja-comecou-a-ser-testada-no-campus-salinas>
6. **Alteração da senha de acesso ao Cajuí (2019).** <https://www.ifnmg.edu.br/noticias-sal/noticias-2019/20949-comunicado-alteracao-da-senha-de-acesso-ao-cajui>

### Projetos públicos

7. **cajuiapp-back** — API Java/Spring de integração. <https://github.com/gustavoacinfo/cajuiapp-back>
8. **sge-cajui-e2e-testes** — suíte Codeception do módulo de estágios. <https://github.com/matheus-sl2/sge-cajui-e2e-testes>
9. **module-cajui-SGAC** — módulo Yii2 de atividades complementares. <https://github.com/peulearning/module-cajui-SGAC>

### Tecnologias

10. Yii2 — <https://www.yiiframework.com/>
11. Mermaid — <https://mermaid.js.org/>
12. PostgreSQL — <https://www.postgresql.org/>
13. Spring Boot — <https://spring.io/projects/spring-boot>
14. Gov.br — <https://www.gov.br/governodigital/pt-br/identidade>

---

## 13. Autoria e licença

### Autoria

| Campo | Informação |
|---|---|
| **Integrantes** | Camilly Vitória, Eleissa Oliveira, Guilherme Guedes, Lucas Rafael, João Eduardo |
| **Curso** | Sistemas de Informação — Campus Januária — 4º período |
| **Disciplina** | Engenharia de Software |
| **Professor** | João Pedro Santos Rodrigues |
| **Sistema documentado** | Cajuí — IFNMG (mantido pela DGTI) |

A autoria **desta documentação** pertence aos integrantes listados. A autoria **do sistema Cajuí** pertence à equipe de TI do IFNMG. Documentar não implica reivindicar a propriedade do software.

### Como citar

```text
VITÓRIA, Camilly; OLIVEIRA, Eleissa; GUEDES, Guilherme; RAFAEL, Lucas; EDUARDO, João.
Cajuí — Documentação Técnica do Sistema Acadêmico do IFNMG. Versão 1.0.0. 2026.
Disponível em: https://github.com/guilhermegcastro/ES-documentacao-cajui-trabalho
```

### Licença

Este documento está licenciado sob **Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0)**. O texto integral está em [`LICENSE`](LICENSE) e em <https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br>.

Logotipos e marcas do IFNMG e do Cajuí pertencem aos seus titulares e são utilizados apenas para identificação do objeto documentado.

---

<div align="center">

**Cajuí · Documentação Técnica · v1.0.0**

`Yii2 · PHP 8.2 · PostgreSQL · Apache · REST/JWT · Gov.br`

</div>
