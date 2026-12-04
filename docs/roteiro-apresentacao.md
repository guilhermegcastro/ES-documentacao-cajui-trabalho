# 🎤 Roteiro de Apresentação — Documentação do Cajuí

**Disciplina:** Engenharia de Software
**Curso:** Sistemas de Informação — Campus Januária — 4º período
**Professor:** João Pedro Santos Rodrigues
**Duração total:** 12 a 15 minutos (apresentação) + 3 a 5 minutos (perguntas)
**Formato sugerido:** 12 a 15 slides

---

## 🎯 Objetivo da apresentação

Mostrar como a equipe construiu uma **documentação técnica e funcional** de um sistema
real que **não possui documentação pública**, explicando:

1. o que é o Cajuí e por que ele é importante;
2. como o sistema deveria funcionar;
3. sua arquitetura, banco de dados e APIs;
4. os riscos de segurança e as recomendações;
5. as limitações do trabalho e a metodologia de evidências.

> **Mensagem central:** "Não tínhamos acesso ao código oficial. Fizemos engenharia
> reversa responsável, com evidências públicas, e documentamos com transparência o
> que é fato, o que é inferência e o que é recomendação."

---

## ⏱️ Divisão de tempo e falas

### Abertura — 1 min

**Quem fala:** Integrante 1 (abertura)

- Cumprimentar a turma e o professor.
- Apresentar a equipe (5 integrantes).
- Anunciar o sistema escolhido: **Cajuí, do IFNMG**.
- Frase de impacto:
  > "Todo aluno do IFNMG usa o Cajuí. Quase ninguém sabe como ele funciona por dentro.
  > Foi essa lacuna que decidimos documentar."

**Slide 1:** Capa com logos, título, integrantes e disciplina.

---

### 1. Contexto e problema — 1,5 min

**Quem fala:** Integrante 1

- O IFNMG é uma autarquia federal com vários campi.
- O Cajuí é o sistema acadêmico oficial: matrícula, notas, histórico, diploma, estágio.
- O regulamento oficial é a **Resolução CONSUP nº 211/2021**.
- **Problema:** o código não é público e não há documentação técnica pública.
- Consequências: onboarding lento, dependência de conhecimento tácito, risco de
  segurança e dificuldade de integração.

**Slide 2:** "O problema" — 5 bullets com ícones.

**Dica de fala:** cite 2 ou 3 prazos do regulamento (matrícula até 7 dias antes,
ajustes até 15 dias, reabertura de diário em 2 dias úteis) para mostrar que o sistema
é um **workflow**, não só um banco de dados.

---

### 2. Visão geral e atores — 1,5 min

**Quem fala:** Integrante 2

- O Cajuí conecta ingresso → vida acadêmica → avaliação → resultados.
- Atores: aluno, professor, coordenação, secretaria/registro, pró-reitoria, empresa.
- Autorização por **RBAC** (papéis e permissões).
- Login por senha **e** por **Gov.br** (desde 2023).

**Slide 3:** Diagrama de visão geral (4 blocos).
**Slide 4:** Tabela de atores e permissões.

**Pergunta para a turma (engajamento):**
> "Quem aqui já usou o Cajuí? Já precisou pedir declaração ou histórico?"

---

### 3. Como o sistema deveria funcionar — 2,5 min

**Quem fala:** Integrante 2

- Mostrar a **jornada do aluno** (matrícula → aulas → notas → requerimentos → diploma).
- Mostrar a **jornada do professor** (diário → notas → fechamento).
- Explicar as **regras de negócio** principais:
  - aprovação = nota ≥ mínima **e** frequência ≥ mínima;
  - recuperação liberada por `nota_libera_recuperacao`;
  - oferta e contrato precisam estar abertos;
  - diário fechado bloqueia lançamentos.

**Slide 5:** Jornada do aluno (fluxograma).
**Slide 6:** Regras de negócio (tabela RN01–RN12 resumida).

**Dica de fala:** use o exemplo:
> "Se o aluno tem média 6,0 mas frequência de 70%, e a frequência mínima é 75%,
> ele não é aprovado. O sistema precisa checar as duas condições, não só a nota."

---

### 4. Arquitetura e stack — 2 min

**Quem fala:** Integrante 3

- **Site oficial:** Apache 2.4.41, PHP 8.2.35, Yii2, Bootstrap 4.6.2, AdminLTE 3.2.0.
- **Front-end:** jQuery, FontAwesome, Kartik widgets, Summernote, Toastr.
- **Projeto de integração:** Java 8, Spring Boot 2.1.8, Spring Security, JPA/Hibernate,
  PostgreSQL, JWT, Maven, BCrypt.
- **Banco:** schemas `basico` e `graduacao`.
- **Integrações:** Gov.br, Cajuí Mobile, API REST, e-mail.

**Slide 7:** Diagrama de arquitetura em camadas.
**Slide 8:** Tabela de stack (confirmado × inferido).

**Ponto de honestidade:**
> "O PHP/Yii2 é fato, confirmado nos cabeçalhos e assets. O Java/Spring é do projeto
> de integração, então tratamos como inferência de confiança média."

---

### 5. Banco de dados e APIs — 2 min

**Quem fala:** Integrante 3

- Mostrar o **modelo ER** do núcleo acadêmico.
- Destacar a herança `user → pessoa → aluno/professor` (JOINED).
- Mostrar tabelas-chave: `periodo_letivo`, `oferta`, `matricula`, `avaliacao`,
  `nota_avaliacao`, `falta`, `recuperacao`.
- Mostrar endpoints REST (`/matricula`, `/notaavaliacao`, `/falta`, `/login`).
- Explicar o fluxo JWT: `POST /login` → `Authorization: Bearer <token>` → expira em 20 min.

**Slide 9:** Modelo ER (versão simplificada, 8–10 entidades).
**Slide 10:** Tabela de endpoints + exemplo de requisição/resposta.

**Dica de fala:** não tente mostrar todas as tabelas; foque nas 4 que contam a história:
`matricula`, `avaliacao`, `nota_avaliacao`, `falta`.

---

### 6. Estágio e atividades complementares — 1,5 min

**Quem fala:** Integrante 4

- **SGE (estágios):** empresa → convênio → supervisor → estágio → validação → registro.
- **SGAC (atividades complementares):** atividade → anexo → validação → crédito → mínimo.
- Mostrar que são **módulos com workflow próprio**, não apenas CRUD.

**Slide 11:** Fluxo de estágio.
**Slide 12:** Fluxo de atividades complementares.

**Dica de fala:** conecte com o dia a dia:
> "Quem já tentou validar horas complementares sabe que o fluxo tem várias etapas.
> O diagrama mostra por que às vezes o pedido 'trava'."

---

### 7. Segurança e LGPD — 1,5 min

**Quem fala:** Integrante 4

- Controles presentes: CSRF, HttpOnly, SameSite=Lax, RBAC, Gov.br, HTTPS.
- Riscos encontrados no projeto de integração:
  - GETs públicos em dados sensíveis;
  - segredo JWT e senha de banco hardcoded;
  - `auth_key` usado como credencial.
- Dados pessoais tratados: CPF, RG, endereço, notas, saúde/deficiência.
- Recomendações: RBAC server-side, segredos em variáveis de ambiente, auditoria,
  rate limiting, criptografia, DPO.

**Slide 13:** "Segurança e LGPD" — 3 colunas: controles / riscos / recomendações.

**Frase forte:**
> "Documentar também é apontar risco. Um sistema crítico sem inventário de dados é
> um problema de governança, não só de TI."

---

### 8. Metodologia, limitações e conclusão — 1,5 min

**Quem fala:** Integrante 5

- Metodologia: regulamento + site público + notícias + projetos de integração.
- **Matriz de evidências:** alta, média e baixa confiança.
- **Limitações:** código oficial não inspecionado; banco oficial não acessado;
  sem teste autenticado; nomes podem divergir.
- **Ética:** nenhuma invasão, nenhuma burla, nenhum dado pessoal coletado.
- Conclusão:
  > "Entregamos uma documentação honesta e útil, que serve de base para onboarding,
  > integração e evolução do Cajuí."

**Slide 14:** Matriz de evidências (versão resumida).
**Slide 15:** Conclusão + link do repositório + agradecimentos.

---

## 🗣️ Perguntas prováveis (e respostas prontas)

**1. "Por que vocês não acessaram o código oficial?"**
> "Porque ele não é público e não tivemos autorização institucional. Documentar sem
> invadir foi uma escolha ética. Usamos evidências públicas e declaramos as limitações."

**2. "Como vocês sabem que o banco é assim?"**
> "A estrutura vem de um projeto público de integração em Java/Spring. É uma inferência
> de confiança média, não uma verdade oficial. Por isso existe a matriz de evidências."

**3. "O que é o Gov.br no Cajuí?"**
> "É o login único do Governo Federal, integrado em 2023. Permite autenticar sem usar a
> senha própria do Cajuí, funcionando também como alternativa em caso de esquecimento."

**4. "Qual a diferença entre SGE e SGAC?"**
> "SGE é o módulo de Gestão de Estágios. SGAC é o de Atividades Complementares. Ambos
> têm fluxo de validação e aparecem em projetos públicos."

**5. "Qual o maior risco que vocês encontraram?"**
> "No projeto de integração, endpoints GET expostos e segredos hardcoded. No sistema
> oficial, não podemos afirmar — mas recomendamos auditoria e RBAC server-side."

**6. "O trabalho é oficial?"**
> "Não. É um trabalho acadêmico da disciplina de Engenharia de Software. A autoria do
> sistema é da equipe de TI do IFNMG; a autoria da documentação é nossa."

---

## 🧰 Checklist técnico antes de apresentar

- [ ] Abrir o README no GitHub e testar a renderização dos 8 diagramas Mermaid.
- [ ] Abrir as imagens (capa, login, recuperação, alteração) em tela cheia.
- [ ] Testar o link do repositório em uma aba anônima.
- [ ] Ter o PDF do regulamento à mão para citações.
- [ ] Ensaiar a divisão de falas com cronômetro.
- [ ] Plano B: se a internet falhar, usar os PNGs em `assets/img/`.
- [ ] Conferir se o projetor está em 16:9.
- [ ] Levar o roteiro impresso.

---

## 🎬 Sugestão de sequência de slides

| Slide | Título | Fala |
|:---:|---|---|
| 1 | Capa | Integrante 1 |
| 2 | O problema | Integrante 1 |
| 3 | Visão geral | Integrante 2 |
| 4 | Atores e perfis | Integrante 2 |
| 5 | Jornada do aluno | Integrante 2 |
| 6 | Regras de negócio | Integrante 2 |
| 7 | Arquitetura | Integrante 3 |
| 8 | Stack tecnológico | Integrante 3 |
| 9 | Modelo de dados | Integrante 3 |
| 10 | APIs e JWT | Integrante 3 |
| 11 | Fluxo de estágio | Integrante 4 |
| 12 | Atividades complementares | Integrante 4 |
| 13 | Segurança e LGPD | Integrante 4 |
| 14 | Metodologia e limitações | Integrante 5 |
| 15 | Conclusão e link | Integrante 5 |

---

## 💡 Dicas de apresentação

- **Não leia o README.** Use os diagramas como guia.
- **Conte uma história**: "o aluno João precisa de um histórico" é mais forte que listar tabelas.
- **Assuma as limitações com confiança**: isso mostra maturidade de engenharia.
- **Cuide do tempo**: 12–15 minutos passam rápido; ensaie com cronômetro.
- **Envolva a turma**: 2 ou 3 perguntas rápidas mantêm a atenção.
- **Feche com o link**: deixe o repositório na tela no último slide.

---

<div align="center">

**Boa apresentação! 🌿**

</div>
