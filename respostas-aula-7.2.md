# Aula 7.2 — Arquitetura e Modelos de Domínio (Parte 2)
## Respostas às Atividades do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2 — prof. Victor Sobreira
**Fontes:** slides da aula 7.2, artigos apresentados pela turma (etapas 1 e 2 — ver "TRABALHO DE MODELAGEM/"), projeto pessoal do estudante (LexGestão — app de gestão p/ advogados, Next.js/Prisma/Postgres).

---

## Atividade — Arquitetura (1) (slide 51)

### 1. Estilos e padrões arquiteturais citados nos artigos apresentados no curso

*(artigos da pasta `TRABALHO DE MODELAGEM/` — apresentados nas etapas 1 e 2)*

| Artigo | Tema | Estilo/padrões arquiteturais citados |
|---|---|---|
| **Kapferer & Zimmermann 2020** (*Domain-Driven Service Design*, MODELSWARD) + versão estendida (SummerSoC) | Context Mapping formal (CML/Context Mapper) e sua transformação em contratos de serviço (MDSL) | **DDD estratégico** (bounded contexts, context maps); **microsserviços** ("um microsserviço por bounded context", upstream = API provider, downstream = client); padrões de relação: **SK, C/S, CF, ACL, OHS, PL**; geração de **API contracts** |
| **Zhao & Zhang 2025** (*DDD Representation of Monolith Candidate Decompositions*, LNCS) | Decomposição de monólitos orientada por DDD | **Monólito → microsserviços**; análise de acoplamento de contextos; decomposição assistida por LLM; padrão **Strangler Fig** implícito na migração |
| **Battaglia & Alvez 2025** (*Agile Microservices Identification*, CIbSE) | Identificação ágil de microsserviços com DDD+BDD | **Microsserviços**; Event Storming como técnica de descoberta (EDA); BDD p/ validar fronteiras |
| **SLR AI-Driven Migration Monolith→Microservices** | SLR sobre migração assistida por IA | **Monolítico × microsserviços**; padrões de migração (Strangler Fig, Database per Service, Saga para transações distribuídas); anti-padrão Big Ball of Mud como motivação |
| **"Design and Decomposition of Microservices Architecture: A Literature Review"** | SLR sobre decomposição | **Microsserviços**; granularidade; decomposition patterns (por recurso/domain, por capacidade); Event-Driven inter-service |
| **Software 04-00006** (journal *Software*, MDPI) | Estudo de caso indústria | **Microsserviços + APIs**; service mesh implícito; DevOps/CI-CD |
| **25274-Texto do artigo** (SEER/UFU) | Artigo nacional | **Camadas × DDD**; persistência com ORM; arquitetura MVC-like em aplicações acadêmicas |

**Síntese transversal (o que a coleção mostra):** o campo inteiro gravita em torno da dupla **monolítico → microsserviços** com **DDD como bússola de corte**, os padrões de contexto (5.1/5.2) como critério de decomposição, e a migração gradual via **Strangler Fig** — a "ponte" entre Design Estratégico (temas 4–5) e Arquitetura (tema 7) que o próprio plano de ensino sugere.

### 2. Vantagens e desvantagens citadas pelos autores

| Estilo/padrão | Vantagens citadas | Desvantagens/limitações citadas |
|---|---|---|
| **Microsserviços** | Deploy/escala independentes; bounded contexts como fronteiras naturais; autonomia de times/stacks; tolerância a falhas localizada | Complexidade distribuída (rede, consistência eventual); transações distribuídas (Saga = complexidade); observabilidade difícil; custo operacional (K8s, gateways); *decomposition mal feita vira "distributed monolith"* |
| **Monólito (partida)** | Simples de desenvolver/depurar/deploy; transações locais; performance inicial | Acoplamento crescente; risco Big Ball of Mud; escalar = escalar tudo; time lock-step |
| **DDD como base do corte** | Fronteiras alinhadas ao negócio; LU consistente por serviço; decomposição defensável (art. Zhao 2025 mostra métricas de acoplamento por contexto) | Requer especialistas disponíveis; custo de modelagem; risco de bounded contexts errados = microsserviços errados |
| **Strangler Fig (migração)** | Migração incremental, sem big-bang; valor entregue em passos | Período em que dois sistemas coexistem (custo duplo de operação); roteamento/tradução temporários; disciplina de "kill the legacy" |
| **Event-driven (entre serviços)** | Desacoplamento temporal; resiliência (filas); iFood-style middleware financeiro escalável | Rastreamento de fluxos (correlation), duplicação/ordenação; debugging mais duro (CQRS views) |

---

## Atividade — Arquitetura (2) (slides 51–52)

### 3. Projetos que desenvolvi anteriormente: estilo/padrão utilizado + dificuldades

**Projeto: LexGestão** — web app de gestão para escritórios de advocacia (Next.js + TypeScript + Prisma + PostgreSQL; NextAuth; Sentry; Docker).

**Estilos e padrões efetivamente usados:**
- **Estilo híbrido** (categoria da aula 7.2): **Cliente-Servidor / 3-tier** — front-end (React/Next) → back-end (API em Next.js, API Gateway de fato) → banco PostgreSQL. Apresentação, lógica e dados em módulos separados.
- **Camadas leves dentro do monólito modular:** components/pages (apresentação) → services/actions (lógica de negócio, com os padrões táticos aplicados de forma pragmática: entidades de domínio com regras, validações tipo "objetos de valor" para CNJ/CPF/CNAE) → Prisma como camada de acesso a dados (Repository de fato: interfaces `XxxRepositorio` no domínio, implementação Prisma na infra) → Postgres.
- **Padrões arquiteturais presentes:** Service Layer (actions server-side orquestram), Repository (Prisma), BFF (as rotas do Next funcionam como backend-for-frontend do cliente React), autenticação centralizada (NextAuth).
- **Orientação a eventos parcial:** webhooks/Sentry/eventos de negócio pontuais (notificações), sem um message bus formal.

**Dificuldades encontradas no desenvolvimento e manutenção (as 9 da aula 4.2 "bateram" na prática):**
1. **Lógica de negócio vazando para a camada de apresentação** — regras tributárias/prazos processuais brotando em componentes React; correções na regra exigiam tocar front e back juntos;
2. **Acoplamento por modelo de dados único** — uma mudança no schema Prisma para uma funcionalidade reverberava em telas de áreas de negócio distintas (o "modelo unificado" que DDD critica);
3. **Testes frágeis** — sem fronteiras de contexto claras, testes de integração cresciam enormes;
4. **Segurança/RBAC centralizado e complicado** com multi-roles (SOCIO/ASSOCIADO/ASSISTENTE), pois permissões eram verificadas espalhadas;
5. **Medo de refatorar** (aversão à mudança da aula) — partes críticas (financeiro do escritório) tocadas com cautela excessiva;
6. **Gargalos que hardware não resolvia** — consultas N+1 efetivamente resolvidas por **modelo/corte**, não por upgrade;
7. **Débito técnico acumulado** em módulos improvisados no MVP.

### 4. Como o projeto poderia ser melhorado? Quais estilos/padrões empregar e como?

**Proposta em três passos (sem big-bang):**

**Passo 1 — Monólito Modular com Camadas bem regidas (estilo Camadas + padrões Service Layer/Repository já existentes, agora com disciplina):**
- Aplicar explicitamente a regra da aula 7.2: *"comunicação flui de cima para baixo; cada camada só conhece a imediatamente abaixo"* — `app/` (apresentação, Next) → `domain/` (entidades/VOs/agregados + serviços de domínio — os padrões da 6.1/6.2 aplicados de verdade) → `data/` (Prisma = Repositório).
- Migrar a lógica que está nos componentes React para **serviços de domínio** e **comportamento dentro das entidades** (fim das classes anêmicas).

**Passo 2 — Delimitar contextos (o que faltou):**
- Com EventStorming (aula 3.x) + heurísticas da 4.2, mapear os contextos naturais do produto: **ProcessosJudiciais** (prazos, audiências), **Clientes/Gestão**, **Financeiro/Faturamento**, **Documentos/Minutas**, **Agenda**.
- Declarar o mapa com as relções aprendidas na 5.1: Financeiro **C/S** Clientes (dados de cliente/pagador); Processos **C/S** Agenda (eventos de prazos); Documentos **ACL** sobre integrações externas (se houver API de tribunal/DATAPREV).
- Linguagem ubíqua por contexto (ex.: "Processo" significa coisa diferente em Gestão e em Financeiro hoje — resolvido por contextos, não por prefixos no campo).

**Passo 3 — Extração seletiva de serviços (microsserviços onde compensa):**
- Não "microsservicionar" tudo. Candidato óbvio: **Financeiro** (regras de cobrança/faturamento mutáveis, beneficia de deploy independente) — exposto via **OHS/PL** (API task-based: `POST /faturamento/v1/cobrancas`) e consumido pelo monólito via **ACL** se o contrato não casar com a LU interna;
- **Eventos de domínio** para sincronizar: `PrazoVencido` (Processos → notificações), `PagamentoConfirmado` (Financeiro → Processos/Cliente) — EDA pontual com message broker (o padrão EDA+CQRS só se necessário para o painel de dashboards, leituras pesadas).

**Impactos esperados (benefícios da aula 7.1 aplicados):** manutenibilidade (mudanças localizadas por contexto), testabilidade (fronteiras claras → testes menores), escalabilidade futura (contextos quentes escalam sozinhos), redução de débito por governança de arquitetura explícita — e, sobretudo, **o fim dos sintomas 1, 4 e 5 da aula 4.2** que o projeto hoje apresenta.

---

## Síntese para fixar (ponte com a prova)

| Pergunta | Resposta-lâmina |
|---|---|
| Que estilo dominou os artigos apresentados? | **Microsserviços com DDD como base do decomposição**; migração monólito→serviços via Strangler Fig |
| Qual padrão aparece sempre que há integração de contexto? | ACL/OHS/PL/C-S — os mesmos da 5.1, agora *implementados* como APIs |
| No meu projeto, por onde começaria? | Camadas disciplinadas (lógica no domínio) → contextos delimitados (EventStorming) → 1 serviço extraído (Financeiro) com OHS/PL + eventos |
| Qual é o anti-padrão que meus sintomas sugerem? | Monólito com **modelo unificado** + lógica vazada — rumo à Big Ball of Mud se não delimitar |