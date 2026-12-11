# Aula 1.3 — Histórico e Evolução das Técnicas de Modelagem de Software
## Respostas às Atividades do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2
**Professor:** Victor Sobreira
**Fontes consultadas:** Wikipedia (Análise Estruturada, DFD, MER — Peter Chen 1976, MDA/OMG 2001, Cartões CRC — Ward Cunningham & Kent Beck, UML), Engenharia de Software Moderna (engsoftmoderna.info), material da própria aula.

---

## Atividade — Origens e Evolução (slides 40–41)

### 1. Principais técnicas por década (com um exemplo notável de cada)

| Década | Técnicas | Exemplo notável |
|---|---|---|
| **1960s** | Desenvolvimento "caótico" → Crise do Software; primeira notação de fluxogramas e modelos funcionais | **1968:** Conferência da OTAN (Garmisch) cunha o termo *Software Engineering* |
| **1970s** | Análise/projeto estruturado; decomposição funcional | **DFD** (Tom DeMarco, 1979; Yourdon/Constantine); **DER/SADT** |
| **1980s** | Paradigma orientado a objetos; primeiros métodos OO | **Modelo Entidade-Relacionamento consolidado** (Peter Chen, publicado em 1976, popularizado); Booch, OMT nascendo; **cartões CRC** (Ward Cunningham & Kent Beck, ~1987) |
| **1990s** | Proliferação de metodologias OO (Booch, OMT, OOSE) + unificação | **UML** — Rumbaugh, Booch e Jacobson ("os três amigos") unificam; padrão OMG em **1997** |
| **2000s** | Manifesto Ágil (2001); modelagem dirigida por modelos; DDD | **MDA (OMG, 2001)**; **Domain-Driven Design** (Eric Evans, 2003); User Stories e Storyboards; Lean/OO pragmática |
| **2010s+** | Arquitetura de microsserviços, cloud, event-driven | **EventStorming** (Alberto Brandolini, 2013); **C4 Model** (Simon Brown); low-code/no-code |

### 2. Recursos que melhor explicam cada técnica

- **Análise estruturada / DFD:** DeMarco, T. — *Structured Analysis and System Specification* (1979); Wikipedia — *Análise estruturada*: "atividade de construção de modelos... para retratar o fluxo e o conteúdo das informações utilizadas pelo sistema".
- **MER (1976):** artigo original de **Peter Chen, "The Entity-Relationship Model — Toward a Unified View of Data"** (ACM TODS, 1976) — ainda hoje a fonte primária mais citada.
- **Cartões CRC:** Cunningham & Beck propuseram como **ferramenta de ensino**; recomendações de *Extreme Programming*; Martin Fowler elogia como "meio sensato de armar rapidamente múltiplas interações alternativas, evitando muito desenhar-e-borrar".
- **UML:** Booch, Rumbaugh, Jacobson — *The Unified Modeling Language User Guide*; padrão OMG desde 1997, publicado como ISO em 2005.
- **Ágil e modelagem pragmática:** Manifesto Ágil (agilemanifesto.org); Fowler, M. — *UML Distilled* (a resposta pragmática à UML completa).
- **MDA/MDD:** especificações da OMG (omg.org/mda); Wikipedia — *Model-driven architecture*: "approach for deriving value from models".
- **DDD:** Evans, E. — *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2003; tradução Alta Books 2010, citada em aula); Khononov, V. — *Learning Domain-Driven Design* (2021; *Aprenda Domain-Driven Design*, Alta Books 2024, referência da aula 4.1).
- **EventStorming:** Brandolini, A. — *Introducing EventStorming* (Leanpub) — referência citada no slide da aula 3.2; palestras: *Event Storming: 50.000 Orange Stickies Later* (GOTO 2018).

### 3. Propósito e aplicação original — e relevância hoje

| Técnica | Propósito quando proposta | Ainda é relevante hoje? |
|---|---|---|
| **DFD (1979)** | Representar o fluxo de dados através de processos/sistemas sem fluxo de controle (sem loops nem regras de decisão — isso é papel do fluxograma) | **Sim, parcial.** Aparece nos slides da aula 1.1 (merge sort), em análise de sistemas legados e como linguagem "de propósito geral" para comunicar sistemas; caiu em desuso no mainstream |
| **MER (1976)** | Descrever dados de um domínio de forma abstrata, prontos para virar banco de dados relacional | **Sim, totalmente.** Base de todo projeto de BD relacional; cada SGBD e ORM (Prisma, Hibernate) ainda parte de um MER |
| **Cartões CRC (1987)** | Brainstorming do design OO: capturar responsabilidades e colaborações entre classes antes de desenhar diagramas | **Sim, como técnica leve.** Continua recomendada em XP e para ensino de OO; substituída em escala por tooling formal |
| **UML (1997)** | Padronizar e unificar as notações OO fragmentadas em uma linguagem única gerida por consórcio | **Sim, seletivamente.** Diagramas de classes/sequência/estados continuam padrão de documentação; o kit completo de 14 diagramas raramente é usado inteiro |
| **MDA (2001)** | Derivar valor de modelos: transformar modelos de plataforma-independente em código para plataformas específicas | **Parcial.** A promessa de geração total de código não vingou como sonhada; as ideias vivem em DSLs, geradores de código e no movimento low-code |
| **DDD (2003)** | "Atacar a complexidade no coração do software" alinhando código e domínio de negócio; modelo centrado no domínio, não na tecnologia | **Sim, mais do que nunca.** Base do design de microsserviços nos casos práticos citados na aula 2.1 (Uber, Netflix, iFood, Amazon) |
| **EventStorming (2013)** | Extrair conhecimento do domínio colaborativamente por eventos de negócio, em lugar de modelagem estrutural clássica | **Sim, em ascensão.** Tornou-se a técnica de exploração padrão em DDD; tem formato próprio (aula 3.2/3.3) e comunidade global (eventstorming.com) |

### 4. Exemplos de modelos gerados por cada técnica + ferramentas

| Técnica | Exemplo de modelo | Ferramentas típicas |
|---|---|---|
| DFD | DFD da "Divisão" e "Conquista" do Merge Sort (slides da aula 1.1); DFD de nível 0/1 de um sistema acadêmico | Draw.io, Lucidchart, papel |
| MER | Diagrama Entidade-Relacionamento de um comércio eletrônico (slide da aula 1.1: Produto-Cliente-Pedido-Pagamento) | Draw.io, MySQL Workbench, dbdiagram.io |
| Cartões CRC | Cartões "Pedido / responsáveis / colaboradores" para um sistema de vendas | Cartão de índice físico, Miro |
| UML | Diagrama de Classes e de Casos de Uso do comércio eletrônico (slides da aula 1.1); diagrama de pacotes multicamadas | PlantUML, StarUML, Visual Paradigm |
| MDA | Modelo PIM → transformações → PSM de camada de persistência | Actifsource, OpenMDX (citados na Wikipedia como ferramentas notáveis de DDD/MDE) |
| DDD | Mapa de Contextos, Agregados, Linguagem Ubíqua (estudo de caso do app Scrum na aula 2.1) | Context Mapper, Miro, EventStorming em papel |
| EventStorming | Big Picture em 8 m de papel pautado com dezenas de stickies laranja (foto da aula 3.2, slide 112+) | Papel pautado, sticky notes, Miro/EventStorming digital |