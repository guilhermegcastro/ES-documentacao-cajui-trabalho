<div align="center">

<img src="assets/img/capa.png" alt="Capa da documentação do Sistema Acadêmico Cajuí" width="100%">

<br/>

# 🌿 Cajuí — Documentação Técnica e Funcional

### Sistema Acadêmico do Instituto Federal do Norte de Minas Gerais (IFNMG)

[![IFNMG](https://img.shields.io/badge/IFNMG-Instituto%20Federal-0b2e1f?style=for-the-badge)](https://www.ifnmg.edu.br/)
[![Curso](https://img.shields.io/badge/Curso-Sistemas%20de%20Informa%C3%A7%C3%A3o-1f6f43?style=for-the-badge)](https://www.ifnmg.edu.br/)
[![Disciplina](https://img.shields.io/badge/Disciplina-Engenharia%20de%20Software-2b8a5a?style=for-the-badge)](#)
[![Campus](https://img.shields.io/badge/Campus-Janu%C3%A1ria-ffb22c?style=for-the-badge)](#)

[![Documentação](https://img.shields.io/badge/Documenta%C3%A7%C3%A3o-Markdown-4c9a2a?style=flat-square)](#)
[![Diagramas](https://img.shields.io/badge/Diagramas-Mermaid-ff6b6b?style=flat-square)](https://mermaid.js.org/)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-CC%20BY--SA%204.0-lightgrey?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=flat-square)](#)

</div>

---

> **Aviso de autoria e escopo.** Este documento foi produzido pela equipe listada em [Integrantes da equipe](#-integrantes-da-equipe) como trabalho da disciplina de **Engenharia de Software**. Ele **não é** uma documentação oficial do IFNMG nem foi escrito pela equipe de TI responsável pelo Cajuí. O **Sistema Acadêmico Cajuí** é desenvolvido e mantido pela **Diretoria de Gestão de Tecnologia da Informação (DGTI)** do IFNMG. Todas as informações aqui reunidas vêm de **evidências públicas**, do **Regulamento oficial CONSUP nº 211/2021**, de **notícias institucionais** e da **inspeção de projetos públicos de integração**. As limitações estão declaradas na seção [Metodologia, evidências e limitações](#-metodologia-evidências-e-limitações).

---

## 👥 Integrantes da equipe

<div align="center">

| # | Integrante |
|:-:|:-----------|
| 1 | **Camilly Vitória** |
| 2 | **Eleissa Oliveira** |
| 3 | **Guilherme Guedes** |
| 4 | **Lucas Rafael** |
| 5 | **João Eduardo** |

**Curso:** Sistemas de Informação · **Campus:** Januária · **Período:** 4º período
**Disciplina:** Engenharia de Software · **Professor:** João Pedro Santos Rodrigues

</div>

> A autoria intelectual **deste trabalho** pertence aos integrantes acima. A autoria **do sistema documentado** pertence à equipe de TI do IFNMG. Esta distinção é importante: documentar não é reivindicar a propriedade do software.

---

## 📑 Sumário

- [1. Contexto: o IFNMG e o Cajuí](#1-contexto-o-ifnmg-e-o-cajuí)
- [2. O problema: um sistema crítico sem documentação pública](#2-o-problema-um-sistema-crítico-sem-documentação-pública)
- [3. Visão geral do sistema](#3-visão-geral-do-sistema)
- [4. Atores e perfis de acesso](#4-atores-e-perfis-de-acesso)
- [5. Módulos e funcionalidades](#5-módulos-e-funcionalidades)
- [6. Como o sistema deveria funcionar](#6-como-o-sistema-deveria-funcionar)
- [7. Diagramas do sistema](#7-diagramas-do-sistema)
- [8. Arquitetura e stack tecnológico](#8-arquitetura-e-stack-tecnológico)
- [9. Banco de dados](#9-banco-de-dados)
- [10. APIs e rotas](#10-apis-e-rotas)
- [11. Segurança e LGPD](#11-segurança-e-lgpd)
- [12. Metodologia, evidências e limitações](#12-metodologia-evidências-e-limitações)
- [13. Como acessar e executar](#13-como-acessar-e-executar)
- [14. Roadmap de melhorias](#14-roadmap-de-melhorias)
- [15. Perguntas frequentes](#15-perguntas-frequentes)
- [16. Referências](#16-referências)
- [17. Licença e créditos](#17-licença-e-créditos)

---

## 1. Contexto: o IFNMG e o Cajuí

O **Instituto Federal do Norte de Minas Gerais (IFNMG)** é uma autarquia federal vinculada ao Ministério da Educação, com atuação em vários campi do norte de Minas Gerais. A instituição oferece cursos técnicos, de graduação e de pós-graduação, além de atividades de pesquisa, extensão e inovação.

Para administrar a vida acadêmica — processos seletivos, matrícula, oferta de disciplinas, diários, notas, frequência, histórico, diplomas, estágios, atividades complementares e requerimentos — o IFNMG utiliza um **sistema acadêmico próprio** chamado **Cajuí**.

<div align="center">

| Item | Informação |
|---|---|
| Nome | **Cajuí** |
| Natureza | Sistema de gestão educacional / acadêmica |
| Instituição | IFNMG |
| Desenvolvimento | Equipe de TI do IFNMG (DGTI) |
| Site oficial | <https://cajui.ifnmg.edu.br/> |
| Público | Estudantes, docentes, técnicos, gestores e empresas parceiras |
| Regulamento | Resolução CONSUP nº 211, de 28/12/2021 |

</div>

O nome remete ao **caju**, fruto típico da região e símbolo de identidade do norte de Minas — uma escolha de marca que aproxima o sistema da cultura local.

### 1.1 O que o Regulamento diz

O **Regulamento do Sistema Acadêmico Cajuí do IFNMG** (Resolução CONSUP nº 211/2021) define a finalidade do sistema de forma objetiva. Segundo o documento, o Cajuí é o sistema oficial para:

- **diários** de classe e registros de frequência;
- **diplomas** e **certificados**;
- **históricos** escolares;
- **declarações** e **boletins**;
- **relatórios** acadêmicos e institucionais.

O regulamento também distribui **atribuições** entre setores e pessoas:

| Ator institucional | Responsabilidade principal |
|---|---|
| **DGTI** | Desenvolvimento, manutenção, segurança e disponibilidade do sistema |
| **PROEN** | Normatização do ensino e parâmetros acadêmicos |
| **PROPPI** | Pesquisa, pós-graduação e inovação |
| **CEAD** | Educação a distância |
| **Coordenações de curso** | Validação acadêmica, estágios, atividades complementares |
| **Registro acadêmico / Secretaria** | Matrícula, histórico, diplomas, declarações |
| **Docentes** | Lançamento de notas, frequência e fechamento de diários |
| **Discentes** | Matrícula, consulta, requerimentos e acompanhamento |

### 1.2 Prazos previstos no regulamento

O regulamento estabelece prazos operacionais que orientam o comportamento do sistema:

| Operação | Prazo |
|---|---|
| Matrícula | até **7 dias antes** do início do período |
| Abertura do período letivo | até **30 dias antes** do início |
| Ajustes de matrícula | até **15 dias** após o início |
| Reabertura de diário | em até **2 dias úteis** |
| Registro de TCC/estágio | até **30 dias antes** da colação de grau |

Esses prazos são relevantes porque explicam **por que** o sistema precisa de estados, bloqueios e trilhas de auditoria: o Cajuí não é apenas um repositório de dados, é um **sistema de workflow acadêmico** com janelas de tempo e responsabilidades bem definidas.

---

## 2. O problema: um sistema crítico sem documentação pública

O Cajuí é um sistema **crítico** para o IFNMG: dele dependem matrículas, notas, históricos e diplomas de milhares de pessoas. Ainda assim, **não há documentação técnica pública** disponível:

- o **código-fonte oficial não é aberto**;
- não há **repositório público** com a arquitetura do sistema;
- não há **manual técnico** para integração de terceiros;
- a documentação disponível é **voltada ao usuário final** (vídeos e tutoriais), não a desenvolvedores.

Isso cria problemas concretos:

1. **Onboarding lento** de novos servidores e estagiários de TI.
2. **Dependência de conhecimento tácito** de poucas pessoas.
3. **Dificuldade de integração** com aplicativos, relatórios e sistemas externos.
4. **Risco de segurança e LGPD** por falta de inventário de dados e fluxos.
5. **Dificuldade de auditoria** e de evolução controlada.

Este trabalho propõe uma **documentação de engenharia reversa responsável**: sem invadir, sem burlar autenticação e sem expor dados pessoais, mas reunindo o que é público e o que pode ser inferido com segurança a partir de projetos de integração e do regulamento oficial.

> **Princípio orientador:** é melhor uma documentação honesta com limitações declaradas do que uma documentação bonita com fatos inventados.

---

## 3. Visão geral do sistema

O Cajuí é um **monólito modular web** com forte presença de regras acadêmicas. Em termos funcionais, ele conecta quatro grandes domínios:

```mermaid
flowchart LR
    A["Ingresso<br/>processos seletivos"] --> B["Vida acadêmica<br/>matrícula, oferta, turmas"]
    B --> C["Avaliação<br/>notas, frequência, recuperação"]
    C --> D["Resultados<br/>histórico, diploma, declarações"]
    D --> E["Pós-vida acadêmica<br/>estágio, atividades complementares, egresso"]
```

Em termos de alto nível, o sistema:

- **autentica** alunos e servidores (senha própria ou **Gov.br**);
- **organiza** cursos, currículos, disciplinas e períodos letivos;
- **oferta** disciplinas por período, com vagas, turmas e professores;
- **matricula** alunos em ofertas, controlando estados e tipos de matrícula;
- **registra** notas, faltas e recuperações;
- **calcula** médias, frequências e situação final;
- **emite** históricos, declarações, boletins e relatórios;
- **gerencia** estágios, convênios, seguros e atividades complementares;
- **recebe** requerimentos online com anexos e acompanhamento;
- **controla** acesso por papéis e permissões (RBAC).

### 3.1 Telas públicas observadas

As imagens abaixo são **capturas reais** das páginas públicas do Cajuí, obtidas sem
autenticação, apenas para fins de documentação. Nenhum dado pessoal foi coletado.

<div align="center">

| Tela de login | Recuperação de senha | Alteração de senha |
|:---:|:---:|:---:|
| <img src="assets/img/login-cajui.png" alt="Tela de login do Cajuí" width="360"> | <img src="assets/img/recuperar-senha.png" alt="Tela de recuperação de senha" width="360"> | <img src="assets/img/alterar-senha.png" alt="Tela de alteração de senha" width="360"> |
| `/cajui/login` | `/cajui/recuperar-senha` | `/cajui/alterar-senha` |

</div>

> As três telas confirmam o uso de **Bootstrap 4 + AdminLTE 3**, do token **CSRF** e do
> fluxo de autenticação por formulário. O login também oferece a opção **Gov.br**.

---

## 4. Atores e perfis de acesso

Os perfis foram identificados a partir de notícias institucionais, do regulamento e das rotas observadas no módulo de estágios. A nomenclatura exata de cada papel no banco pode variar, mas o **conjunto de responsabilidades** é consistente.

| Perfil | Principais permissões | Evidência |
|---|---|---|
| **Aluno / Discente** | Consultar notas, faltas e histórico; matricular-se; solicitar declarações e requerimentos; registrar atividades complementares; acompanhar estágio | Site, notícias, regulamento, rotas de estágio |
| **Professor / Docente** | Lançar notas e frequência; fechar/reabrir diário; acompanhar turmas; orientar estágios | Regulamento, entidades de diário |
| **Coordenação de curso** | Gerenciar oferta e turmas; validar estágios e atividades; emitir relatórios do curso | Rotas `coordenador-curso`, `orientacao-estagios` |
| **Secretaria / Registro acadêmico** | Matrícula, histórico, diplomas, declarações, validação de estágios | Regulamento, rotas `registro`, `validar-estagio` |
| **Pró-reitoria / Gestão** | Indicadores, relatórios institucionais, parâmetros acadêmicos | Regulamento, rota `proreitoria` |
| **Empresa / Concedente** | Cadastrar convênios, supervisor, responsável legal e assinar termos | Rotas `empresa`, `supervisor-empresa`, `responsavel-legal` |
| **Administrador / DGTI** | Usuários, papéis, permissões, parâmetros e manutenção | RBAC observado em `admin.js` |

### 4.1 Modelo de autorização

O Cajuí usa **RBAC (Role-Based Access Control)**: o usuário recebe **papéis**, e cada papel possui **permissões** sobre **rotas/ações**. A interface administrativa observada permite:

- listar papéis e permissões;
- atribuir (`assign`) e revogar (`revoke`) papéis;
- associar permissões a rotas;
- restringir menus e botões conforme o perfil.

```mermaid
flowchart LR
    U["Usuário"] -->|possui| R["Papel / Role"]
    R -->|agrega| P["Permissão"]
    P -->|controla| A["Ação / Rota"]
    U -->|executa| A
```

> **Observação de segurança:** o RBAC precisa ser aplicado **no servidor**. Controles apenas em JavaScript (esconder botões) não são segurança; são usabilidade. A documentação recomenda validação de permissão em cada controller/ação.

---

## 5. Módulos e funcionalidades

### 5.1 Autenticação e recuperação de senha

| Funcionalidade | Descrição | Evidência |
|---|---|---|
| Login com senha | Usuário e senha com proteção CSRF | `/cajui/login` |
| Login Gov.br | Autenticação pelo login único do Governo Federal | Notícia oficial 2023 e `/cajui/login-govbr` |
| Recuperação de senha | Envio de instruções para redefinição | `/cajui/recuperar-senha` |
| Alteração de senha | Troca de senha autenticada | `/cajui/alterar-senha` |
| Sessão | Cookie de sessão + token CSRF `_csrf` | Cabeçalhos observados |

> **Fato histórico:** em 2019, o IFNMG comunicou que a senha de autenticação dos discentes passou a ser o **CPF**. Isso mostra que o sistema já teve políticas de senha fracas e que a evolução para Gov.br representa ganho de segurança. Hoje a recomendação é **não reutilizar CPF como senha**.

### 5.2 Secretaria e registro acadêmico

- Cadastro de pessoas, alunos e professores.
- Gestão de cursos, currículos, disciplinas e pré-requisitos.
- Matrícula, trancamento, reativação e transferência.
- Emissão de histórico, declarações, boletins e diplomas.
- Controle de prazos e pendências documentais.

### 5.3 Processos seletivos e ingresso

- Oferta de vagas por curso e modalidade.
- Registro de candidatos e resultados.
- Conversão de candidato aprovado em aluno matriculado.
- Controle de vagas (inclusive vagas para calouros).

### 5.4 Oferta, turmas e docência

- Abertura de **período letivo** com parâmetros (nota mínima, frequência mínima, regra de recuperação).
- Criação de **ofertas** de disciplinas por período.
- Formação de **turmas** e subturmas.
- Alocação de **professores** por oferta.
- Diário de classe com aulas, presenças, notas e conteúdos.

### 5.5 Avaliação e resultados

- Lançamento de **avaliações** com pontuação máxima.
- Registro de **notas** por avaliação e por matrícula.
- Registro de **faltas** por aula/registro.
- **Recuperação** com nota própria.
- Cálculo de média, frequência e situação final.
- Fechamento do diário e consolidação da matrícula.

### 5.6 Gestão de estágios (SGE)

Módulo com fluxo próprio, identificado por rotas e por uma suíte de testes pública. Envolve:

- cadastro de **empresas**, **responsáveis legais** e **supervisores**;
- **convênios** e **seguros**;
- criação e validação de **estágios**;
- **orientação** por professor;
- **registro** de atividades e relatórios;
- **assinaturas** da empresa e do registro;
- validação final e lançamento no histórico.

### 5.7 Atividades complementares (SGAC)

- Catálogo de atividades por curso.
- Registro de atividade realizada pelo aluno.
- Anexo de certificados/comprovantes.
- Validação automática ou manual.
- Somatório de carga horária e verificação do mínimo exigido.

### 5.8 Requerimentos online

Notícia institucional de 2021 descreve a funcionalidade de **solicitações online**, com:

- pedidos de **declarações** e **históricos**;
- cadastro de **atividades complementares**;
- **dilação de prazo**;
- **anexos**;
- **acompanhamento** do status.

### 5.9 Notificações, relatórios e integrações

- Notificações por e-mail e avisos no sistema.
- Relatórios acadêmicos e institucionais.
- Integração com **Gov.br**.
- Aplicativo **Cajuí Mobile** (Android/iOS).
- APIs REST para consumo por aplicativos e integrações.

---

## 6. Como o sistema deveria funcionar

Esta seção descreve o **comportamento esperado** do Cajuí, combinando o que foi observado com as regras do regulamento. O verbo "deveria" é intencional: onde não há evidência direta, trata-se de **requisito inferido**, não de fato confirmado.

### 6.1 Jornada do aluno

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

### 6.2 Jornada do professor

```mermaid
flowchart TD
    A["Login"] --> B["Seleciona oferta/turma"]
    B --> C["Consulta alunos matriculados"]
    C --> D["Registra aulas e conteúdos"]
    D --> E["Lança notas e presenças"]
    E --> F{"Período encerrado?"}
    F -->|Não| D
    F -->|Sim| G["Confere pendências"]
    G --> H["Solicita fechamento do diário"]
    H --> I{"Coordenação/registro valida?"}
    I -->|Não| J["Corrige pendências"]
    J --> H
    I -->|Sim| K["Diário fechado e notas consolidadas"]
```

### 6.3 Jornada da secretaria/coordenação

```mermaid
flowchart TD
    A["Login"] --> B["Configura período letivo"]
    B --> C["Abre ofertas e turmas"]
    C --> D["Aloca professores"]
    D --> E["Acompanha matrículas"]
    E --> F["Processa ajustes e trancamentos"]
    F --> G["Valida diários e estágios"]
    G --> H["Emite documentos e relatórios"]
    H --> I["Fecha o período e consolida resultados"]
```

### 6.4 Regras de negócio

As regras abaixo foram observadas em consultas e campos do projeto de integração `cajuiapp-back`, e são coerentes com o regulamento. Elas representam o **núcleo lógico** do sistema.

| # | Regra | Onde aparece |
|---|---|---|
| RN01 | Só há matrícula ativa com `estado_matricula = 'MATRICULADO'` | consultas de matrícula |
| RN02 | Só conta como docência o vínculo com `tipo_professor = 'PROFESSOR'` | `professor_oferta` |
| RN03 | Oferta só recebe matrícula se `oferta.fechado = false` | `oferta` |
| RN04 | Contrato só gera matrícula se `contrato.fechado = false` | `contrato` |
| RN05 | Aprovação exige nota ≥ `nota_minima` **e** frequência ≥ `frequencia_minima` | `periodo_letivo` |
| RN06 | Recuperação só é liberada se a nota atingir `nota_libera_recuperacao` | `periodo_letivo` |
| RN07 | A nota final considera avaliações + recuperação, conforme regra do período | `avaliacao`, `nota_avaliacao`, `recuperacao` |
| RN08 | Diário fechado não aceita novos lançamentos sem reabertura formal | `periodo_letivo.fechado`, `oferta.fechado` |
| RN09 | Reabertura de diário ocorre em até 2 dias úteis | Regulamento |
| RN10 | Matrícula ocorre até 7 dias antes do início; ajustes até 15 dias | Regulamento |
| RN11 | Atividades complementares precisam atingir carga horária mínima | SGAC |
| RN12 | Estágio só é válido com convênio, seguro, supervisor e validação | SGE |

> **Fórmula de referência (inferida):**
> `média = Σ(nota_avaliacao) / Σ(max_pontos) × 10` (ou escala definida no período)
> `situação = APROVADO` se `média ≥ nota_minima` **e** `frequência ≥ frequencia_minima`; caso contrário, verifica-se recuperação e reprovação.

### 6.5 Máquina de estados da matrícula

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

## 7. Diagramas do sistema

Os oito diagramas abaixo estão em **Mermaid** (renderizado nativamente pelo GitHub) e também exportados em PNG em [`assets/img/`](assets/img/) para uso nos slides. Os fontes ficam em [`assets/diagrams/`](assets/diagrams/).

### 7.1 Arquitetura em camadas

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
        SUAP["Sistemas externos<br/>(integrações)"]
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
    Rest --> SUAP
```

> 📎 Versão PNG: [`assets/img/arquitetura.png`](assets/img/arquitetura.png)

### 7.2 Casos de uso por perfil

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

> 📎 Versão PNG: [`assets/img/casos-de-uso.png`](assets/img/casos-de-uso.png)

### 7.3 Sequência de login (senha e Gov.br)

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

> 📎 Versão PNG: [`assets/img/login-sequencia.png`](assets/img/login-sequencia.png)

### 7.4 Sequência de lançamento de notas e fechamento do diário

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

> 📎 Versão PNG: [`assets/img/lancamento-notas.png`](assets/img/lancamento-notas.png)

### 7.5 Modelo entidade-relacionamento (núcleo acadêmico)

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

> 📎 Versão PNG: [`assets/img/modelo-er.png`](assets/img/modelo-er.png)

### 7.6 Fluxo de estágio (SGE)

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

> 📎 Versão PNG: [`assets/img/fluxo-estagio.png`](assets/img/fluxo-estagio.png)

### 7.7 Fluxo de atividades complementares (SGAC)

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

> 📎 Versão PNG: [`assets/img/fluxo-atividades-complementares.png`](assets/img/fluxo-atividades-complementares.png)

### 7.8 Estados da matrícula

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

> 📎 Versão PNG: [`assets/img/estados-matricula.png`](assets/img/estados-matricula.png)

---

## 8. Arquitetura e stack tecnológico

### 8.1 O que foi confirmado no site oficial

A inspeção do site público `cajui.ifnmg.edu.br` (sem autenticação) confirmou os seguintes elementos:

| Camada | Tecnologia | Evidência |
|---|---|---|
| Servidor web | **Apache 2.4.41 (Ubuntu)** | cabeçalho `Server` |
| Linguagem | **PHP 8.2.35** | cabeçalho `X-Powered-By` |
| Framework | **Yii2** | estrutura de assets, CSRF, rotas `/cajui/...` |
| CSS | **Bootstrap 4.6.2**, **AdminLTE 3.2.0** | assets versionados |
| JavaScript | **jQuery**, módulos Yii `yii.js` | assets e `cajui.js` |
| Ícones | **FontAwesome** | assets |
| Widgets | **Kartik** (ActiveForm, CheckboxX, KV Widgets) | CSS/JS observados |
| Editor | **Summernote** | assets |
| Notificações | **Toastr**, **Bootbox** | assets |
| UI extra | **Pace**, **OverlayScrollbars**, **iCheck** | assets |
| Segurança web | Cookie `_csrf`, `HttpOnly`, `SameSite=Lax` | cabeçalhos |

O arquivo `cajui.js` traz metadados relevantes:

```text
Copyright (c) 2016, IFNMG
Licença: MIT License
Link: http://cajui.ifnmg.edu.br/
Módulo JavaScript para Cajui (Yii2)
```

Também foi identificado o endpoint de busca global:

```http
POST /index.php/cajui/search?term=<termo>
```

### 8.2 O que foi inferido do projeto de integração

O repositório público **`gustavoacinfo/cajuiapp-back`** implementa uma **API de integração** em Java para o domínio acadêmico do Cajuí. Ele não é o sistema oficial, mas revela com alta fidelidade a **estrutura de dados** e parte das **regras de negócio**.

| Item | Tecnologia / versão |
|---|---|
| Linguagem | **Java 8** |
| Framework | **Spring Boot 2.1.8** |
| Segurança | **Spring Security** |
| Persistência | **JPA / Hibernate** |
| Banco | **PostgreSQL** |
| Autenticação | **JWT** (`jjwt 0.7.0`) |
| Build | **Maven** |
| Hash de senha | **BCrypt** |
| Schemas | `basico`, `graduacao` |

> ⚠️ **Ressalva importante:** esse projeto é de terceiros e pode estar desatualizado ou divergir do sistema oficial. Ele é usado aqui como **fonte de inferência**, não como verdade absoluta.

### 8.3 Arquitetura lógica recomendada

```text
┌─────────────────────────────────────────────────────────────┐
│                        Clientes                             │
│   Web (Bootstrap/AdminLTE)   ·   Mobile   ·   Gov.br        │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTPS
┌───────────────────────────▼─────────────────────────────────┐
│                    Apache 2.4 + PHP 8.2                     │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                 Yii2 (MVC + módulos)                  │  │
│  │  Controllers · Models · Views · Widgets · RBAC        │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ Autenticação │  │  Regras de   │  │   API REST/JSON  │   │
│  │ CSRF/Gov.br  │  │   negócio    │  │   (integrações)  │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                     PostgreSQL                              │
│        schema basico        ·        schema graduacao       │
└─────────────────────────────────────────────────────────────┘
```

### 8.4 Por que um monólito modular faz sentido aqui

O Cajuí é um sistema **transacional e fortemente acoplado por regras acadêmicas**. Um monólito modular:

- simplifica transações (matrícula + notas + histórico no mesmo banco);
- reduz latência entre módulos;
- facilita auditoria e consistência;
- é mais barato de operar do que microsserviços.

O caminho de evolução recomendado **não é reescrever tudo**, mas **modularizar** (separar estágio, atividades complementares, requerimentos e relatórios) e expor **APIs estáveis** para o aplicativo e integrações.

### 8.5 Integrações

| Integração | Descrição | Evidência |
|---|---|---|
| **Gov.br** | Login único federal | notícia oficial 2023 |
| **Cajuí Mobile** | Aplicativo acadêmico Android/iOS | notícias e perfis profissionais |
| **API REST** | Consumo por apps e relatórios | projeto `cajuiapp-back` |
| **E-mail** | Notificações e recuperação de senha | rotas e fluxo |
| **Armazenamento** | Anexos de requerimentos e estágios | notícias e SGE |

---

## 9. Banco de dados

### 9.1 Organização por schemas

O projeto de integração indica dois schemas principais:

| Schema | Finalidade | Exemplos |
|---|---|---|
| **`basico`** | Pessoas, usuários, unidades e localidades | `user`, `pessoa`, `aluno`, `professor`, `unidade`, `cidade`, `estado`, `perfis` |
| **`graduacao`** | Estrutura e vida acadêmica | `curso`, `curriculo`, `disciplina`, `periodo_letivo`, `oferta`, `turma`, `matricula`, `avaliacao`, `nota_avaliacao`, `falta`, `recuperacao`, `registro` |

Essa separação é uma boa prática: isola o **cadastro institucional** (`basico`) do **domínio acadêmico** (`graduacao`).

### 9.2 Herança de usuários

O modelo usa herança JPA **`JOINED`**:

```text
basico.user
   └── basico.pessoa        (id compartilhado)
          ├── basico.aluno
          └── basico.professor
```

Isso significa que `user`, `pessoa`, `aluno` e `professor` compartilham o mesmo `id`. É um desenho correto para evitar duplicação de dados pessoais.

```mermaid
erDiagram
    USER ||--|| PESSOA : "mesmo id"
    PESSOA ||--o| ALUNO : "especializa"
    PESSOA ||--o| PROFESSOR : "especializa"
```

### 9.3 Principais tabelas

#### `basico.user`

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | inteiro PK | compartilhado com `pessoa` |
| `username` | texto | login |
| `apelido` | texto | nome de exibição |
| `auth_key` | texto | chave de autenticação |
| `password_reset_token` | texto | recuperação de senha |
| `status` | booleano | ativo/inativo |
| `created_at` / `updated_at` | inteiro | auditoria (timestamp Unix) |

#### `basico.pessoa`

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | inteiro PK/FK | herda de `user` |
| `nome` | texto | nome completo |
| `nome_social` | texto | nome social |
| `email` / `email_alternativo` | texto | contato |
| `cpf` | texto | dado pessoal sensível (LGPD) |
| `data_nascimento` | data | dado pessoal |
| `sexo`, `estado_civil` | texto | dados demográficos |
| `unidade_id` | FK | campus/unidade |
| `lattes` | texto | currículo Lattes |

#### `graduacao.periodo_letivo`

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | inteiro PK | |
| `ano`, `semestre` | inteiro | identificação |
| `ocorrencia_curso_id` | FK | curso/oferta |
| `data_inicio`, `data_fim` | data | vigência |
| `nota_minima` | decimal | regra de aprovação |
| `frequencia_minima` | decimal | regra de frequência |
| `nota_libera_recuperacao` | decimal | regra de recuperação |
| `fechado` | booleano | bloqueio do período |
| `modalidade` | texto | presencial/EAD |

#### `graduacao.oferta`

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | inteiro PK | |
| `periodo_letivo_id` | FK | período |
| `curriculo_id` | FK | currículo |
| `turma_id` | FK | turma |
| `vaga` / `vaga_calouros` | inteiro | controle de vagas |
| `fechado` | booleano | bloqueia novas matrículas |
| `usa_diario` | booleano | se usa diário |
| `objetivo_geral`, `objetivos_especifico` | texto | plano de ensino |

#### `graduacao.matricula`

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | inteiro PK | |
| `oferta_id` | FK | oferta |
| `curriculo_id` | FK | currículo |
| `contrato_id` | FK | contrato do aluno |
| `estado_matricula` | texto | ex.: `MATRICULADO` |
| `tipo_matricula` | texto | ex.: normal, dependência |
| `frequencia` | inteiro | frequência consolidada |
| `nota_final` | inteiro | nota consolidada |
| `data_inicio`, `data_fim` | data | vigência |

#### `graduacao.avaliacao` e `graduacao.nota_avaliacao`

| Tabela | Coluna | Observação |
|---|---|---|
| `avaliacao` | `id`, `oferta_id`, `descricao`, `max_pontos` | define a avaliação |
| `nota_avaliacao` | `id`, `avaliacao_id`, `matricula_id`, `nota` | nota do aluno |

#### `graduacao.falta` e `graduacao.recuperacao`

| Tabela | Coluna | Observação |
|---|---|---|
| `falta` | `id`, `matricula_id`, `registro_id`, `presenca` | registro de presença |
| `recuperacao` | `id`, `matricula_id`, `nota` | nota de recuperação |

> **Nota técnica:** o próprio código do projeto de integração comenta que a tabela `falta` **não possui ID** no banco original — um indício de dívida técnica que a documentação registra. O mapeamento JPA cria um `id` para funcionar.

### 9.4 Relacionamentos principais

```text
curso 1──N curriculo 1──N disciplina
curso 1──N ocorrencia_curso 1──N periodo_letivo 1──N oferta
curriculo 1──N oferta
turma 1──N oferta
oferta 1──N professor_oferta N──1 professor
aluno 1──N contrato 1──N matricula N──1 oferta
matricula 1──N nota_avaliacao N──1 avaliacao
matricula 1──N falta
matricula 1──1 recuperacao
oferta 1──N registro
```

### 9.5 Auditoria

As tabelas principais usam colunas de auditoria:

- `created_at` e `updated_at` (timestamps Unix);
- `created_by` e `updated_by` (quando presentes).

**Recomendação:** padronizar auditoria em todas as tabelas sensíveis e manter **log de alterações** (quem mudou, quando, valor anterior e novo), especialmente em notas e matrículas.

---

## 10. APIs e rotas

### 10.1 Rotas web públicas observadas

| Método | Rota | Finalidade |
|---|---|---|
| GET/POST | `/cajui/login` | autenticação |
| GET | `/cajui/login-govbr` | login via Gov.br |
| GET/POST | `/cajui/recuperar-senha` | recuperação de senha |
| GET/POST | `/cajui/alterar-senha` | alteração de senha |
| POST | `/index.php/cajui/search?term=...` | busca global |

### 10.2 Rotas do módulo de estágios (SGE)

Identificadas na suíte pública `matheus-sl2/sge-cajui-e2e-testes`:

| Área | Rotas |
|---|---|
| Estágios do aluno | `/gestaoestagio/aluno-estagios`, `/novo-estagio`, `/estagio` |
| Empresas e convênios | `/empresa`, `/convenio`, `/instituicoes`, `/tipo-empresa` |
| Pessoas | `/supervisor-empresa`, `/responsavel-legal` |
| Documentos | `/seguros`, `/data-limite`, `/relatorios` |
| Validação | `/validar-estagio`, `/estagios-validados`, `/assinaturas-empresa`, `/assinaturas-registro` |
| Configuração | `/coordenador-curso`, `/orientacao-estagios`, `/permissao`, `/area`, `/setor`, `/tipo-aproveitamento`, `/proreitoria` |

### 10.3 Endpoints REST do projeto de integração

O projeto `cajuiapp-back` expõe endpoints REST (em sua maioria `GET`) para o domínio acadêmico:

| Recurso | Base | Observação |
|---|---|---|
| Autenticação | `/login`, `/auth/refresh_token` | JWT |
| Pessoas | `/usuario`, `/pessoa`, `/aluno`, `/professor` | cadastro |
| Localidades | `/unidade`, `/cidade`, `/estado` | apoio |
| Curso | `/curso`, `/curriculo`, `/disciplina`, `/ocorrenciacurso` | estrutura |
| Período | `/periodoletivo` | parâmetros |
| Oferta | `/oferta`, `/turma`, `/professoroferta`, `/contrato` | oferta |
| Matrícula | `/matricula` | vida acadêmica |
| Avaliação | `/avaliacao`, `/notaavaliacao`, `/recuperacao` | notas |
| Diário | `/registro`, `/falta` | aulas e presença |

### 10.4 Autenticação JWT (projeto de integração)

Fluxo observado:

```http
POST /login
Content-Type: application/json

{
  "username": "exemplo",
  "senha": "********"
}
```

Resposta:

```http
HTTP/1.1 200 OK
Authorization: Bearer <token>
```

- O token é validado pelo filtro padrão do **Spring Security**.
- Expiração observada: **1.200.000 ms** (20 minutos).
- Há endpoint de **refresh** (`/auth/refresh_token`).

> ⚠️ **Achado de segurança:** o projeto de integração usa o campo `auth_key` como credencial no `UserDetailsServiceImpl`, o que não é o padrão do Yii2 e merece atenção. Além disso, o segredo JWT e a senha do banco estão **hardcoded** em arquivos de configuração. Em produção, isso é inaceitável: use **variáveis de ambiente** ou um cofre de segredos.

### 10.5 Exemplo de consumo (cliente)

```bash
# 1) Autenticar
TOKEN=$(curl -s -X POST https://exemplo/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"usuario","senha":"senha"}' \
  | jq -r '.token')

# 2) Consultar matrículas
curl -s https://exemplo/api/matricula \
  -H "Authorization: Bearer $TOKEN"
```

---

## 11. Segurança e LGPD

### 11.1 Controles observados

| Controle | Situação | Evidência |
|---|---|---|
| **CSRF** | presente | cookie `_csrf` e meta tag |
| **Cookie HttpOnly** | presente | cabeçalho `Set-Cookie` |
| **SameSite=Lax** | presente | cabeçalho |
| **Sessão autenticada** | presente | fluxo de login |
| **RBAC** | presente | `admin.js` e telas de permissão |
| **Gov.br** | presente | notícia oficial e rota |
| **HTTPS** | esperado em produção | site oficial |

### 11.2 Riscos identificados no projeto de integração

Estes achados são do **projeto público de integração**, não necessariamente do sistema oficial. Ainda assim, servem de alerta:

1. **GETs públicos** em `/avaliacao/**`, `/falta/**`, `/registro/**`, `/matricula/**`, `/oferta/**`, `/professoroferta/**` e `/usuario/**` — possível exposição de dados.
2. **Segredo JWT hardcoded** no `application.properties`.
3. **Senha do banco hardcoded** no `DataConfiguration`.
4. **`auth_key` usado como credencial** no `UserDetailsServiceImpl`.
5. **Ausência de paginação/limites** em alguns endpoints (risco de vazamento em massa).

### 11.3 Dados pessoais tratados (LGPD)

O Cajuí trata dados pessoais e dados pessoais sensíveis. Inventário mínimo:

| Categoria | Exemplos | Base legal provável |
|---|---|---|
| Identificação | nome, CPF, RG, data de nascimento | execução de política pública / obrigação legal |
| Contato | e-mail, telefone, endereço | execução de política pública |
| Acadêmico | matrícula, notas, frequência, histórico | execução de política pública |
| Financeiro/benefícios | bolsas, auxílios | execução de política pública |
| Saúde/deficiência | laudos, adaptações | consentimento / obrigação legal (dados sensíveis) |
| Estágio | empresa, supervisor, seguro | execução de contrato |

**Princípios LGPD aplicáveis:**

- **minimização**: coletar apenas o necessário;
- **finalidade**: usar os dados apenas para fins acadêmicos;
- **segurança**: criptografia em trânsito, controle de acesso, logs;
- **transparência**: informar o titular sobre tratamento;
- **retenção**: definir prazos e descarte seguro;
- **direitos do titular**: acesso, correção, portabilidade quando aplicável.

### 11.4 Recomendações de segurança

1. Aplicar **RBAC no servidor** em todas as rotas.
2. Remover **segredos do código**; usar variáveis de ambiente/cofre.
3. Exigir **HTTPS** e HSTS.
4. Implementar **rate limiting** e **proteção contra força bruta**.
5. Registrar **auditoria** de acessos e alterações sensíveis.
6. Revisar **permissões de GET** que exponham dados.
7. Padronizar **hash de senha** (BCrypt/Argon2) e política de senha forte.
8. Criar **plano de resposta a incidentes** e **DPO** institucional.
9. Fazer **backup criptografado** e testar restauração.
10. Realizar **testes de segurança** periódicos (SAST/DAST).

---

## 12. Metodologia, evidências e limitações

### 12.1 Como este documento foi produzido

1. **Leitura do regulamento oficial** (Resolução CONSUP nº 211/2021).
2. **Inspeção do site público** (HTML, CSS, JS, cabeçalhos e rotas), sem autenticação.
3. **Análise de notícias institucionais** sobre Gov.br, requerimentos e senhas.
4. **Inspeção de projetos públicos de integração**:
   - `gustavoacinfo/cajuiapp-back` (API Java/Spring);
   - `matheus-sl2/sge-cajui-e2e-testes` (testes do SGE);
   - `peulearning/module-cajui-SGAC` (módulo de atividades complementares).
5. **Modelagem** dos fluxos em Mermaid e validação de renderização.
6. **Redação** com separação explícita entre fato, inferência e recomendação.

### 12.2 Matriz de evidências

| Afirmação | Fonte | Confiança |
|---|---|---|
| O Cajuí é o sistema acadêmico oficial do IFNMG | Portal IFNMG + regulamento | **Alta** |
| O sistema usa PHP + Yii2 | Cabeçalhos e assets do site | **Alta** |
| O front-end usa Bootstrap 4 + AdminLTE 3 | Assets versionados | **Alta** |
| Há login via Gov.br | Notícia oficial 2023 + rota | **Alta** |
| Existem schemas `basico` e `graduacao` | Projeto de integração | **Média** |
| As tabelas e colunas descritas existem | Projeto de integração | **Média** |
| As regras de negócio (RN01–RN12) são as oficiais | Inferência a partir de SQL + regulamento | **Média** |
| O módulo de estágios tem as rotas listadas | Suíte de testes pública | **Média** |
| O módulo de atividades complementares segue o fluxo descrito | Projeto público + notícia | **Média** |
| Há endpoints REST com JWT | Projeto de integração | **Média** |
| Os riscos de segurança valem para o sistema oficial | Achados no projeto de integração | **Baixa** (indicativo) |
| A arquitetura interna exata do oficial | Não inspecionada | **Baixa** |

### 12.3 Limitações declaradas

- **O código-fonte oficial não foi inspecionado.** Não há acesso público a ele.
- **O banco oficial não foi acessado.** A estrutura descrita vem de um projeto de integração de terceiros.
- **Não houve teste autenticado** no sistema oficial. Nenhuma credencial foi usada ou obtida.
- **Capturas de tela** limitam-se às páginas públicas (login, recuperação e alteração de senha).
- **Nomes exatos de tabelas/colunas** podem divergir do oficial.
- **Regras de cálculo** podem variar por curso, campus ou período.
- **A arquitetura de deployment** (containers, filas, cache) não pôde ser confirmada.
- **Este documento não substitui** a documentação oficial nem o regulamento.

> ⚖️ **Ética:** nenhuma tentativa de invasão, burla de autenticação, extração de dados pessoais ou engenharia social foi realizada. Todo o material é público ou foi inferido de repositórios abertos.

---

## 13. Como acessar e executar

### 13.1 Acessar o sistema oficial

1. Abra <https://cajui.ifnmg.edu.br/>.
2. Informe usuário e senha **ou** use **Entrar com Gov.br**.
3. Em caso de esquecimento, use **Recuperar senha**.
4. Alunos e servidores devem procurar a coordenação/TI em caso de bloqueio.

### 13.2 Executar o projeto de integração (referência)

> Requisitos: **Java 8**, **Maven**, **PostgreSQL**.

```bash
# 1) Clonar
git clone https://github.com/gustavoacinfo/cajuiapp-back.git
cd cajuiapp-back

# 2) Criar o banco e os schemas
psql -U postgres -c "CREATE DATABASE cajui;"
psql -U postgres -d cajui -c "CREATE SCHEMA basico; CREATE SCHEMA graduacao;"

# 3) Configurar credenciais (NÃO commitar segredos)
# edite src/main/resources/application.properties ou use variáveis de ambiente

# 4) Build e execução
./mvnw spring-boot:run
```

> O projeto é de terceiros e exige adaptação ao seu ambiente. Use apenas para estudo.

### 13.3 Executar a suíte de testes do SGE (referência)

> Requisitos: **PHP ≥ 8.1**, **Composer**, **ChromeDriver/Selenium** (opcional).

```bash
git clone https://github.com/matheus-sl2/sge-cajui-e2e-testes.git
cd sge-cajui-e2e-testes
composer install
cp .env.example .env
# ajuste TEST_BASE_URL e credenciais de teste
vendor/bin/codecept run
```

### 13.4 Executar o módulo SGAC (referência)

> Requisitos: **PHP ≥ 7.4/8.x**, **Composer**, **Yii2**, **MySQL/PostgreSQL**.

```bash
git clone https://github.com/peulearning/module-cajui-SGAC.git
cd module-cajui-SGAC
composer install
php yii migrate
php yii serve
```

---

## 14. Roadmap de melhorias

| Prioridade | Melhoria | Impacto |
|---|---|---|
| 🔴 Alta | Documentação técnica oficial e pública (arquitetura, APIs, modelo de dados) | Reduz dependência de conhecimento tácito |
| 🔴 Alta | Remover segredos do código e padronizar gestão de credenciais | Segurança |
| 🔴 Alta | RBAC server-side em todas as rotas | Segurança |
| 🟠 Média | API pública versionada com OpenAPI/Swagger | Integrações |
| 🟠 Média | Auditoria completa de notas e matrículas | Governança |
| 🟠 Média | Painel de indicadores acadêmicos | Gestão |
| 🟡 Baixa | Modularização de estágio/SGAC/requerimentos | Manutenibilidade |
| 🟡 Baixa | Acessibilidade (WCAG) e responsividade | Inclusão |
| 🟡 Baixa | Testes automatizados ampliados | Qualidade |

---

## 15. Perguntas frequentes

<details>
<summary><b>O Cajuí é open source?</b></summary>

Não há repositório público oficial do código do Cajuí. O que existe são projetos de integração e módulos de terceiros, usados aqui como evidência.
</details>

<details>
<summary><b>Este documento é oficial?</b></summary>

Não. É um trabalho acadêmico da disciplina de Engenharia de Software, produzido com base em evidências públicas. A documentação oficial é de responsabilidade do IFNMG.
</details>

<details>
<summary><b>Por que usar um projeto de terceiros como fonte?</b></summary>

Porque o código oficial não é público. O projeto de integração revela a estrutura de dados e regras compatíveis com o regulamento. A confiança é declarada como "média" na matriz de evidências.
</details>

<details>
<summary><b>Os dados de banco descritos são os oficiais?</b></summary>

Não necessariamente. São inferidos de um projeto público. Podem existir diferenças de nomes, tipos e regras.
</details>

<details>
<summary><b>Como o Cajuí autentica?</b></summary>

Por senha própria (com CSRF e sessão) e, desde 2023, também por **Gov.br**. O projeto de integração usa JWT para a API.
</details>

<details>
<summary><b>O que é o SGE e o SGAC?</b></summary>

**SGE** é o módulo de **Gestão de Estágios**. **SGAC** é o módulo de **Atividades Complementares**. Ambos aparecem em projetos públicos e no regulamento.
</details>

<details>
<summary><b>Posso usar este conteúdo?</b></summary>

Sim, sob a licença **CC BY-SA 4.0**, mantendo a atribuição à equipe e compartilhando derivados sob a mesma licença.
</details>

---

## 16. Referências

### Documentos oficiais

- **IFNMG. Resolução CONSUP nº 211, de 28/12/2021** — Regulamento do Sistema Acadêmico Cajuí. Disponível em: <https://documento.ifnmg.edu.br/action.php?kt_path_info=ktcore.actions.document.view&fDocumentId=76529>
- **IFNMG. Portal — Sistema Acadêmico Cajuí.** <https://www.ifnmg.edu.br/ensino/26-portal/ensino/38374-sistema-academico-cajui>
- **IFNMG. Vídeos institucionais sobre o Cajuí.** <https://ifnmg.edu.br/noticias-ara/noticias-2010/26-portal/ensino/38375-videos-institucionais-sobre-a-utilizacao-do-sistema-academico-cajui>

### Notícias institucionais

- **Gov.br integrado ao Cajuí (2023).** <https://www.ifnmg.edu.br/mais-noticias-portal/646-portal-noticias-2023/31531-atualizacao-do-sistema-academico-cajui-permite-autenticacao-de-usuarios-com-login-unico-do-gov-br>
- **Solicitações online pelo Cajuí (2021).** <https://www.ifnmg.edu.br/mais-noticias-portal/591-portal-noticias-2021/26573-estudantes-do-ifnmg-poderao-fazer-diversas-solicitacoes-pelo-sistema-academico-cajui-funcionalidade-ja-comecou-a-ser-testada-no-campus-salinas>
- **Alteração da senha de acesso ao Cajuí (2019).** <https://www.ifnmg.edu.br/noticias-sal/noticias-2019/20949-comunicado-alteracao-da-senha-de-acesso-ao-cajui>

### Projetos públicos inspecionados

- **cajuiapp-back** — API Java/Spring de integração. <https://github.com/gustavoacinfo/cajuiapp-back>
- **sge-cajui-e2e-testes** — suíte Codeception do módulo de estágios. <https://github.com/matheus-sl2/sge-cajui-e2e-testes>
- **module-cajui-SGAC** — módulo Yii2 de atividades complementares. <https://github.com/peulearning/module-cajui-SGAC>

### Tecnologias

- **Yii2 Framework** — <https://www.yiiframework.com/>
- **Mermaid** — <https://mermaid.js.org/>
- **PostgreSQL** — <https://www.postgresql.org/>
- **Spring Boot** — <https://spring.io/projects/spring-boot>
- **Gov.br** — <https://www.gov.br/governodigital/pt-br/identidade>

---

## 17. Licença e créditos

### Licença

Este documento está licenciado sob **Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0)**.

Você pode **compartilhar** e **adaptar** o material para qualquer fim, desde que:

- dê **atribuição** à equipe autora;
- distribua as adaptações sob a **mesma licença**.

O texto integral está em [`LICENSE`](LICENSE) e em <https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br>.

### Créditos

| Papel | Responsável |
|---|---|
| **Autoria desta documentação** | Camilly Vitória, Eleissa Oliveira, Guilherme Guedes, Lucas Rafael, João Eduardo |
| **Orientação** | Prof. João Pedro Santos Rodrigues |
| **Curso** | Sistemas de Informação — Campus Januária — 4º período |
| **Disciplina** | Engenharia de Software |
| **Sistema documentado** | Cajuí — IFNMG (equipe de TI/DGTI) |
| **Logos** | IFNMG e Cajuí (reproduzidos para fins acadêmicos) |

### Agradecimentos

À equipe de TI do IFNMG pelo desenvolvimento e manutenção do Cajuí, e aos autores dos projetos públicos que tornaram esta análise possível.

---

<div align="center">

**🌿 Documentação produzida para a disciplina de Engenharia de Software — IFNMG Campus Januária**

`Cajuí · Yii2 · PHP 8.2 · PostgreSQL · Mermaid`

</div>
