<div align="center">

<img src="assets/img/banner.png" alt="Cajuí — Documentação Técnica" width="100%">

<br/>

# Cajuí — Documentação Técnica

**Sistema Acadêmico do Instituto Federal do Norte de Minas Gerais (IFNMG)**

`Versão 1.0.0` · `Estável` · `CC BY-SA 4.0` · `Yii2 · PHP 8.2 · PostgreSQL`

</div>

> Documentação independente, baseada em evidências públicas e no Regulamento CONSUP nº 211/2021. Não é uma documentação oficial do IFNMG e não substitui o regulamento nem os manuais institucionais. O sistema é mantido pela Diretoria de Gestão de Tecnologia da Informação (DGTI).

## Controle do documento

| Versão | Status | Atualização | Público-alvo | Licença |
|---|---|---|---|---|
| 1.0.0 | Estável | 2026-12-03 | Desenvolvedores, integradores, TI e auditoria | CC BY-SA 4.0 |

---

## 1. Visão geral

O **Cajuí** é o sistema de gestão acadêmica do IFNMG. Centraliza o ciclo de vida acadêmico — do ingresso à conclusão — e é a fonte oficial para matrícula, oferta de disciplinas, diários, notas, frequência, histórico, diplomas, declarações, estágios e atividades complementares.

Atende discentes, docentes, coordenações, registro acadêmico, pró-reitorias e empresas concedentes de estágio. Também serve de base para integrações institucionais e para o aplicativo **Cajuí Mobile**.

### Capacidades

- Autenticação por senha e por **Gov.br**.
- Gestão de pessoas, alunos, professores e unidades.
- Cursos, currículos, disciplinas e pré-requisitos.
- Oferta por período, com turmas, vagas e alocação de docentes.
- Matrícula, ajustes, trancamento, reativação e transferência.
- Diário de classe: aulas, conteúdos, presenças e notas.
- Cálculo de média, frequência, recuperação e situação final.
- Histórico, declarações, boletins, diplomas e relatórios.
- Estágios (SGE) e atividades complementares (SGAC).
- Requerimentos online com anexos e acompanhamento.
- Controle de acesso por papéis (RBAC).

### Stack

| Camada | Tecnologia |
|---|---|
| Servidor web | Apache 2.4.41 (Ubuntu) |
| Runtime | PHP 8.2.35 |
| Framework | Yii2 |
| Front-end | Bootstrap 4.6.2, AdminLTE 3.2.0, jQuery |
| Banco | PostgreSQL |
| API | REST/JSON com JWT |
| Login federado | Gov.br |

### Telas públicas

<div align="center">

<img src="assets/img/login-cajui.png" alt="Tela de login" width="32%">
<img src="assets/img/recuperar-senha.png" alt="Recuperação de senha" width="32%">
<img src="assets/img/alterar-senha.png" alt="Alteração de senha" width="32%">

*Login · Recuperação de senha · Alteração de senha*
</div>

---

## 2. Arquitetura

O Cajuí é um **monólito modular** publicado atrás do Apache, com clientes web e mobile, integração com o Gov.br e persistência em PostgreSQL.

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

### Componentes

| Componente | Responsabilidade |
|---|---|
| Apache | Terminação HTTP/HTTPS e entrega de assets |
| Yii2 | Roteamento, controllers, views, widgets e validação |
| Autenticação | Sessão, CSRF, RBAC e Gov.br |
| Módulos de negócio | Matrícula, diário, estágio, SGAC e requerimentos |
| API REST | Contrato JSON para apps e integrações |
| PostgreSQL | Persistência transacional nos schemas `basico` e `graduacao` |
| Armazenamento | Anexos de requerimentos, estágios e comprovantes |

### Integrações

| Integração | Direção | Protocolo |
|---|---|---|
| Gov.br | Entrada | OAuth/OIDC |
| Cajuí Mobile | Saída | REST/JSON |
| API REST | Bidirecional | HTTPS/JSON |
| E-mail | Saída | SMTP |
| Armazenamento | Interno | Filesystem/objeto |

### Implantação

A topologia oficial não é pública. O modelo abaixo é uma recomendação para operação segura:

```text
Internet ──HTTPS──▶ WAF/LB ──▶ Apache/PHP (2+ nós) ──▶ PostgreSQL (HA + backup)
                                      │
                                      ├──▶ Armazenamento de arquivos
                                      └──▶ Serviço de e-mail
```

Requisitos sugeridos:

- PHP 8.2+ com `pdo_pgsql`, `mbstring`, `intl`, `openssl` e `fileinfo`.
- PostgreSQL 14+ com backup e Point-in-Time Recovery.
- HTTPS obrigatório, TLS 1.2+.
- Ambientes separados (`dev`, `homolog`, `prod`).
- Segredos em variáveis de ambiente ou cofre, nunca no repositório.

---

## 3. Modelo de domínio

| Contexto | Responsabilidade | Schema |
|---|---|---|
| Identidade e pessoas | Usuários, pessoas, alunos, professores, unidades | `basico` |
| Estrutura acadêmica | Cursos, currículos, disciplinas, períodos | `graduacao` |
| Oferta e matrícula | Ofertas, turmas, contratos, matrículas | `graduacao` |
| Avaliação | Avaliações, notas, faltas, recuperação | `graduacao` |
| Estágios (SGE) | Empresas, convênios, seguros, validação | próprio |
| Atividades complementares (SGAC) | Atividades, comprovantes, carga horária | próprio |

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

### Herança de usuários

```text
basico.user
   └── basico.pessoa        (id compartilhado)
          ├── basico.aluno
          └── basico.professor
```

`user`, `pessoa`, `aluno` e `professor` compartilham o mesmo `id`. Dados pessoais ficam em `pessoa`; autenticação em `user`; especializações nas tabelas filhas.

### Estados da matrícula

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

---

## 4. Módulos e funcionalidades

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

| Módulo | Responsabilidades |
|---|---|
| Autenticação | Login por senha, Gov.br, recuperação e alteração de senha, RBAC |
| Secretaria e registro | Pessoas, cursos, currículos, matrícula, histórico, declarações e diplomas |
| Processos seletivos | Vagas, candidatos, resultados e conversão em matrícula |
| Oferta e docência | Períodos, ofertas, turmas, alocação de professores e diário |
| Avaliação | Avaliações, notas, faltas, recuperação e situação final |
| Estágios (SGE) | Empresas, convênios, seguros, supervisores e validação |
| Atividades complementares (SGAC) | Registro, anexos, validação e carga horária |
| Requerimentos | Solicitações online com anexos e acompanhamento |
| Relatórios | Indicadores acadêmicos e institucionais, notificações |

### Rotas de autenticação

| Método | Rota | Descrição |
|---|---|---|
| GET/POST | `/cajui/login` | Login por senha |
| GET | `/cajui/login-govbr` | Login Gov.br |
| GET/POST | `/cajui/recuperar-senha` | Recuperação de senha |
| GET/POST | `/cajui/alterar-senha` | Alteração de senha |
| POST | `/index.php/cajui/search?term=` | Busca global |

> O CPF já foi usado como senha de discentes (comunicado de 2019). Essa prática é insegura e não deve ser reutilizada.

---

## 5. Regras de negócio

| ID | Regra |
|---|---|
| RN01 | Matrícula ativa exige `estado_matricula = 'MATRICULADO'`. |
| RN02 | Só conta como docência o vínculo com `tipo_professor = 'PROFESSOR'`. |
| RN03 | Oferta só recebe matrícula se `oferta.fechado = false`. |
| RN04 | Contrato só gera matrícula se `contrato.fechado = false`. |
| RN05 | Aprovação exige `nota >= nota_minima` e `frequencia >= frequencia_minima`. |
| RN06 | Recuperação só é liberada se `nota >= nota_libera_recuperacao`. |
| RN07 | Nota final considera avaliações e recuperação conforme o período. |
| RN08 | Diário fechado não aceita lançamentos sem reabertura formal. |
| RN09 | Reabertura de diário em até 2 dias úteis. |
| RN10 | Matrícula até 7 dias antes; ajustes até 15 dias após o início. |
| RN11 | Atividades complementares exigem carga horária mínima. |
| RN12 | Estágio válido exige convênio, seguro, supervisor e validação. |

RN01–RN08 vêm de consultas e campos do projeto de integração. RN09–RN10 vêm do Regulamento CONSUP nº 211/2021. RN11–RN12 são inferidas dos módulos SGE/SGAC.

### Cálculo de média e situação

```text
média = Σ(nota_avaliacao) / Σ(max_pontos) × 10

se média >= nota_minima e frequencia >= frequencia_minima:
    APROVADO
senão se nota >= nota_libera_recuperacao:
    RECUPERAÇÃO
    se nota_recuperacao >= nota_minima: APROVADO
    senão: REPROVADO
senão:
    REPROVADO
```

A escala e a fórmula podem variar por curso, campus ou período. Os parâmetros ficam em `periodo_letivo`.

---

## 6. Fluxos operacionais

### Autenticação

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

### Lançamento de notas e fechamento de diário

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

### Estágio (SGE)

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

### Atividades complementares (SGAC)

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

---

## 7. Referência de dados

| Schema | Finalidade | Tabelas principais |
|---|---|---|
| `basico` | Pessoas, usuários, unidades e localidades | `user`, `pessoa`, `aluno`, `professor`, `unidade`, `cidade`, `estado`, `perfis` |
| `graduacao` | Estrutura e vida acadêmica | `curso`, `ocorrencia_curso`, `curriculo`, `disciplina`, `periodo_letivo`, `oferta`, `turma`, `professor_oferta`, `contrato`, `matricula`, `avaliacao`, `nota_avaliacao`, `registro`, `falta`, `recuperacao` |

### Principais tabelas

| Tabela | Função | Colunas-chave |
|---|---|---|
| `basico.user` | Autenticação | `id`, `username`, `auth_key`, `status` |
| `basico.pessoa` | Dados pessoais | `id`, `nome`, `nome_social`, `email`, `cpf` |
| `graduacao.periodo_letivo` | Parâmetros do período | `nota_minima`, `frequencia_minima`, `nota_libera_recuperacao`, `fechado` |
| `graduacao.oferta` | Oferta de disciplina | `periodo_letivo_id`, `curriculo_id`, `turma_id`, `vaga`, `fechado` |
| `graduacao.matricula` | Vínculo do aluno | `oferta_id`, `contrato_id`, `estado_matricula`, `frequencia`, `nota_final` |
| `graduacao.avaliacao` | Avaliação | `oferta_id`, `descricao`, `max_pontos` |
| `graduacao.nota_avaliacao` | Nota por avaliação | `avaliacao_id`, `matricula_id`, `nota` |
| `graduacao.falta` | Presença | `matricula_id`, `registro_id`, `presenca` |
| `graduacao.recuperacao` | Recuperação | `matricula_id`, `nota` |

### Auditoria

As tabelas principais usam `created_at` e `updated_at` (timestamps Unix) e, quando aplicável, `created_by` e `updated_by`. Recomenda-se padronizar auditoria em todas as tabelas sensíveis e registrar valor anterior e novo em alterações de notas e matrículas.

> A tabela `falta` não possui `id` no banco original; o mapeamento JPA gera um identificador. Trata-se de dívida técnica a ser resolvida com chave primária explícita.

---

## 8. Referência de API

### Rotas web

| Método | Rota | Autenticação |
|---|---|---|
| GET/POST | `/cajui/login` | pública |
| GET | `/cajui/login-govbr` | pública |
| GET/POST | `/cajui/recuperar-senha` | pública |
| GET/POST | `/cajui/alterar-senha` | autenticada |
| POST | `/index.php/cajui/search?term=` | autenticada |

### Endpoints REST

| Recurso | Base | Métodos |
|---|---|---|
| Autenticação | `/login`, `/auth/refresh_token` | POST |
| Usuário e pessoas | `/usuario`, `/pessoa`, `/aluno`, `/professor` | GET, PUT |
| Localidades | `/unidade`, `/cidade`, `/estado` | GET |
| Estrutura acadêmica | `/curso`, `/curriculo`, `/disciplina`, `/ocorrenciacurso` | GET |
| Período e oferta | `/periodoletivo`, `/oferta`, `/turma`, `/professoroferta`, `/contrato` | GET |
| Matrícula e avaliação | `/matricula`, `/avaliacao`, `/notaavaliacao`, `/recuperacao` | GET |
| Diário | `/registro`, `/falta` | GET |

### Autenticação JWT

```http
POST /login
Content-Type: application/json

{ "username": "usuario", "senha": "********" }
```

```http
HTTP/1.1 200 OK
Authorization: Bearer <token>
```

| Item | Valor |
|---|---|
| Expiração | 1.200.000 ms (20 minutos) |
| Renovação | `POST /auth/refresh_token` |
| Header | `Authorization: Bearer <token>` |

```bash
TOKEN=$(curl -s -X POST https://exemplo/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"usuario","senha":"senha"}' \
  | jq -r '.token')

curl -s https://exemplo/api/matricula \
  -H "Authorization: Bearer $TOKEN"
```

### Boas práticas de contrato

- Versionar a API (`/v1/...`) e publicar contrato OpenAPI 3.1.
- Padronizar erros com `application/problem+json` (RFC 9457).
- Aplicar paginação, `ETag` e limite de taxa por cliente.

---

## 9. Segurança

### Controles observados

| Controle | Status |
|---|---|
| CSRF | Ativo |
| Cookie `HttpOnly` | Ativo |
| `SameSite=Lax` | Ativo |
| Sessão autenticada | Ativo |
| RBAC | Ativo |
| Gov.br | Ativo |
| HTTPS | Esperado em produção |

### Riscos identificados no projeto de integração

| ID | Risco | Impacto | Recomendação |
|---|---|---|---|
| SEC-01 | GET público em avaliação, falta, registro, matrícula, oferta, professor/oferta e usuário | Exposição de dados | Exigir autenticação e autorização |
| SEC-02 | Segredo JWT hardcoded | Falsificação de token | Mover para ambiente/cofre |
| SEC-03 | Senha de banco hardcoded | Comprometimento do banco | Rotação e cofre |
| SEC-04 | `auth_key` usado como credencial | Autenticação indevida | Usar hash de senha dedicado |
| SEC-05 | Ausência de paginação/limites | Vazamento em massa | Paginação e rate limit |

> Os riscos foram observados no projeto público `cajuiapp-back`. Não há confirmação de que ocorram no sistema oficial.

### LGPD

O Cajuí trata dados pessoais e sensíveis: identificação (nome, CPF, RG, nascimento), contato, dados acadêmicos, benefícios, saúde/deficiência e dados de estágio. Aplicam-se minimização, finalidade, segurança, transparência, retenção definida e atendimento aos direitos do titular.

### Hardening

- Validar RBAC no servidor em todas as rotas.
- Manter segredos fora do código.
- Usar HTTPS com HSTS.
- Aplicar rate limiting e proteção contra força bruta.
- Auditar acessos e alterações sensíveis.
- Revisar permissões de GET.
- Usar BCrypt ou Argon2 e política de senha forte.
- Manter plano de resposta a incidentes e DPO institucional.
- Fazer backup criptografado com teste de restauração.
- Executar SAST/DAST periodicamente.

---

## 10. Operação e implantação

| Componente | Versão mínima |
|---|---|
| PHP | 8.2 |
| Extensões PHP | `pdo_pgsql`, `mbstring`, `intl`, `openssl`, `fileinfo` |
| Apache | 2.4 |
| PostgreSQL | 14 |
| Node (assets) | 18+ |

Configuração recomendada:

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
GOVBR_CLIENT_ID=<id>
GOVBR_CLIENT_SECRET=<segredo>
```

| Item | Política sugerida |
|---|---|
| Backup | Diário full + WAL contínuo |
| Retenção | 30 dias diário, 12 meses mensal |
| RPO / RTO | ≤ 15 min / ≤ 4 h |
| Teste de restauração | Mensal |
| Monitoramento | Latência, erros, conexões, disco |
| Logs | JSON com `request_id`, usuário e rota |

Runbook resumido:

| Cenário | Ação |
|---|---|
| Erro 5xx generalizado | Verificar Apache/PHP, logs e banco |
| Lentidão | Analisar consultas lentas e índices |
| Falha de login | Verificar sessão, CSRF e Gov.br |
| Disco cheio | Limpar temporários e anexos órfãos |
| Incidente de segurança | Isolar, preservar evidências, notificar DPO |
| Rollback | Reverter release estável e restaurar backup se necessário |

---

## 11. Verificação e limitações

### Fontes

- Site `cajui.ifnmg.edu.br`: cabeçalhos, assets e rotas públicas.
- Resolução CONSUP nº 211/2021: finalidade, atribuições e prazos.
- Portal e notícias do IFNMG: Gov.br, requerimentos e histórico.
- `gustavoacinfo/cajuiapp-back`: modelo de dados e regras.
- `matheus-sl2/sge-cajui-e2e-testes`: rotas e perfis do SGE.
- `peulearning/module-cajui-SGAC`: estrutura do SGAC.

### Matriz de verificação

| Afirmação | Fonte | Confiança |
|---|---|---|
| O Cajuí é o sistema acadêmico oficial do IFNMG | Portal + regulamento | Alta |
| Usa PHP + Yii2 | Cabeçalhos e assets | Alta |
| Front-end Bootstrap 4 + AdminLTE 3 | Assets versionados | Alta |
| Login via Gov.br | Notícia 2023 + rota | Alta |
| Schemas `basico` e `graduacao` | Projeto de integração | Média |
| Tabelas e colunas descritas | Projeto de integração | Média |
| Regras RN01–RN08 | SQL + regulamento | Média |
| Rotas do SGE | Suíte de testes pública | Média |
| Fluxo do SGAC | Projeto público + notícia | Média |
| Endpoints REST com JWT | Projeto de integração | Média |
| Riscos SEC-01–SEC-05 no oficial | Projeto de integração | Baixa |
| Arquitetura interna exata do oficial | Não inspecionada | Baixa |

### Limitações

- O código-fonte oficial não foi inspecionado.
- O banco oficial não foi acessado.
- Não houve teste autenticado no ambiente oficial.
- As capturas limitam-se às páginas públicas.
- Nomes de tabelas e colunas podem divergir do oficial.
- Regras de cálculo podem variar por curso, campus ou período.
- A topologia de implantação não pôde ser confirmada.
- Este documento não substitui a documentação oficial nem o regulamento.

Nenhuma tentativa de invasão, burla de autenticação, extração de dados pessoais ou engenharia social foi realizada. Todo o material é público ou inferido de repositórios abertos.

### Versionamento

| Versão | Data | Mudança |
|---|---|---|
| 1.0.0 | 2026-12-03 | Versão inicial da documentação técnica |

Política sugerida: SemVer (`MAJOR.MINOR.PATCH`), com registro de mudanças a cada revisão de arquitetura, dados ou API.

---

## 12. Referências

Documentos oficiais:

- Resolução CONSUP nº 211/2021 — Regulamento do Sistema Acadêmico Cajuí: <https://documento.ifnmg.edu.br/action.php?kt_path_info=ktcore.actions.document.view&fDocumentId=76529>
- Portal IFNMG — Sistema Acadêmico Cajuí: <https://www.ifnmg.edu.br/ensino/26-portal/ensino/38374-sistema-academico-cajui>
- Vídeos institucionais sobre o Cajuí: <https://ifnmg.edu.br/noticias-ara/noticias-2010/26-portal/ensino/38375-videos-institucionais-sobre-a-utilizacao-do-sistema-academico-cajui>

Notícias institucionais:

- Gov.br integrado ao Cajuí (2023): <https://www.ifnmg.edu.br/mais-noticias-portal/646-portal-noticias-2023/31531-atualizacao-do-sistema-academico-cajui-permite-autenticacao-de-usuarios-com-login-unico-do-gov-br>
- Solicitações online pelo Cajuí (2021): <https://www.ifnmg.edu.br/mais-noticias-portal/591-portal-noticias-2021/26573-estudantes-do-ifnmg-poderao-fazer-diversas-solicitacoes-pelo-sistema-academico-cajui-funcionalidade-ja-comecou-a-ser-testada-no-campus-salinas>
- Alteração da senha de acesso ao Cajuí (2019): <https://www.ifnmg.edu.br/noticias-sal/noticias-2019/20949-comunicado-alteracao-da-senha-de-acesso-ao-cajui>

Projetos públicos:

- cajuiapp-back: <https://github.com/gustavoacinfo/cajuiapp-back>
- sge-cajui-e2e-testes: <https://github.com/matheus-sl2/sge-cajui-e2e-testes>
- module-cajui-SGAC: <https://github.com/peulearning/module-cajui-SGAC>

Tecnologias:

- Yii2: <https://www.yiiframework.com/>
- Mermaid: <https://mermaid.js.org/>
- PostgreSQL: <https://www.postgresql.org/>
- Spring Boot: <https://spring.io/projects/spring-boot>
- Gov.br: <https://www.gov.br/governodigital/pt-br/identidade>

---

## 13. Autoria e licença

| Campo | Informação |
|---|---|
| Integrantes | Camilly Vitória, Eleissa Oliveira, Guilherme Guedes, Lucas Rafael, João Eduardo |
| Curso | Sistemas de Informação — Campus Januária — 4º período |
| Disciplina | Engenharia de Software |
| Professor | João Pedro Santos Rodrigues |
| Sistema documentado | Cajuí — IFNMG (mantido pela DGTI) |

A autoria desta documentação pertence aos integrantes listados. A autoria do sistema Cajuí pertence à equipe de TI do IFNMG. Documentar não implica reivindicar a propriedade do software.

Como citar:

```text
VITÓRIA, Camilly; OLIVEIRA, Eleissa; GUEDES, Guilherme; RAFAEL, Lucas; EDUARDO, João.
Cajuí — Documentação Técnica do Sistema Acadêmico do IFNMG. Versão 1.0.0. 2026.
Disponível em: https://github.com/guilhermegcastro/ES-documentacao-cajui-trabalho
```

Licença: Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0). O texto integral está no arquivo `LICENSE` e em <https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br>.

Logotipos e marcas do IFNMG e do Cajuí pertencem aos seus titulares e são utilizados apenas para identificação do objeto documentado.

---

<div align="center">

**Cajuí · Documentação Técnica · v1.0.0**

`Yii2 · PHP 8.2 · PostgreSQL · Apache · REST/JWT · Gov.br`

</div>
