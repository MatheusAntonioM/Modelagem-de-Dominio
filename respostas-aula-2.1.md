# Aula 2.1 — Introdução ao Projeto Orientado pelo Domínio (DDD)
## Respostas às Atividades do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2
**Professor:** Victor Sobreira
**Fontes consultadas:** Wikipedia en (Domain-driven design), engsoftmoderna.info/artigos/ddd.html (Valente), Evans (2003, trad. Alta Books), Vernon (2024, Alta Books), blogs de engenharia da Uber e Netflix citados no slide, material da própria aula.

---

## Atividade 1 — Analogia: construção de estradas (slides 58–63)

### 1. Comparação entre as duas formas de construir estradas

| Aspecto | Sobre caminhos antigos de carroças | Planejada para as demandas da cidade |
|---|---|---|
| Origem do traçado | Onde os animais e carretos historicamente passavam | Modelo de necessidades presente e futura |
| Preocupação central | Vencer a obra com o menor esforço imediato | Meio ambiente, fluxo, eficiência, economia, vida urbana |
| Qualidade do resultado | Curvas cegas, largura insuficiente, engarrafamentos crônicos | Vias dimensionadas, integração com transporte público |
| Custo inicial | Baixo | Alto (estudos, projetos, desapropriações) |
| Custo total (TCO) | Tende a alto — obras paliativas eternas | Alto no início, decrescente depois |
| Mudar depois | Quase impossível (a cidade cresceu em cima) | Difícil, mas previsto no plano diretor |

**Comentário:** estradas sobre caminhos de carroça seguem o *camino* histórico por inércia — ninguém "decidiu" o traçado, ele simplesmente herdou o uso anterior. O paralelo com software: sistemas que crescem copiando a estrutura antiga dos dados e das planilhas que substituíram acabam com essa herança cravada no código.

### 2. Quais modelos/projetos para cada situação?

- **Sobre caminhos de carroça:** nenhum modelo explícito — o "projeto" é o próprio caminho alargado e asfaltado. Documentação mínima, decisões táticas tomadas em obra. (Modelo = o acaso histórico.)
- **Planejada:** modelos de tráfego (origem-destino), estudos de impacto ambiental, plano diretor viário, simulações de fluxo, projeções de demanda urbana, modelos de custo-benefício de alternativas. Ou seja: **análise → modelagem → projeto → validação → implementação**.

### 3. Qual dará o melhor resultado? Impactos das opções

**A estrada planejada dá o melhor resultado aos interessados.** Impactos:

- **Para usuários:** menor tempo de viagem, menos acidentes, previsibilidade;
- **Para a cidade:** integração com transporte público, menos poluição, valorização ordenada das regiões atendidas;
- **Para o estado/investidor:** maior vida útil da obra, menos retrabalho;
- **Para os envolvidos no caminho antigo:** desvantagem de curto prazo (desapropriações, obras em regiões antes negligenciadas) — o modelo planejado também *redistribui* benefícios, e isso é decisão política/institucional, não só técnica.

**A analogia com DDD:** herdar o "caminho de carroça" é desenvolver software sobre a estrutura das planilhas, formulários e rotinas antigas, sem modelar o domínio; modelar é fazer o "plano diretor" — caro no início, barato para sempre.

---

## Atividade 2 — Exemplos práticos de DDD (slides 98–101)

### 1. Breve resumo dos casos apresentados

| Caso | Resumo do entendimento |
|---|---|
| **Uber — "Introducing Domain-Oriented Microservice Architecture"** | A Uber reorganizou uma frota de ~2.200 microsserviços em torno de **domínios de negócio** (matching, pricing, trips, rider, driver), usando DDD como vocabulário comum para agrupar serviços e definir donos. O artigo defende o design orientado a domínio como forma de domar o caos de microserviços autônomos. |
| **Netflix — "Ready for changes with Hexagonal Architecture"** | A Netflix usa arquitetura hexagonal (portas e adaptadores — aula 7 do plano) para isolar a lógica de negócio da infraestrutura, permitindo trocar provedores de dados/tecnologia sem tocar o domínio. O domínio modelado fica no centro; infra (APIs, codecs, devices) adaptam-se por portas. |
| **Spotify — "Software Visualization — Challenge, Accepted"** | O Spotify modelou a própria arquitetura para visualizar sistemas enormes — usando domínio e contextos como unidades de visualização, ajudando equipes a entender quem depende de quem (design estratégico aplicado à visibilidade). |
| **iFood — middleware financeiro orientado a eventos** | O iFood modernoizou o middleware financeiro com arquitetura orientada a eventos: eventos de domínio (PedidoCriado, PagamentoConfirmado) desacoplam os sistemas e escalam os repasses financeiros — DDD tático (eventos) + arquitetura event-driven. |
| **Amazon — "Optimizing Enterprise Software with DDD: From Composable Architectures to Efficient DynamoDB Implementation"** | A Amazon usa DDD para desenhar software corporativo "componível", com domínios bem delimitados persistidos em DynamoDB — mostra DDD no contexto de arquiteturas de dados serverless. |
| **Amazon — "Let's Architect! Architecting a data mesh"** | O conceito de **data mesh** ("domain-oriented data architecture", ver *See also* do artigo DDD na Wikipedia) aplica a lógica de domínios aos dados: cada domínio é dono dos seus produtos de dados, com governança federada. |

### 2. Conceitos e elementos de DDD citados nesses exemplos

- **Domínio de negócio como unidade de organização** (Uber: domínio > serviço);
- **Bounded Contexts** — Uber agrupa microsserviços por domínio/dono;
- **Arquitetura Hexagonal** (Netflix) — domínio isolado da infraestrutura;
- **Eventos de domínio** (iFood) — padrão tático do DDD;
- **Data mesh / domínio como dono de dados** (Amazon);
- **Linguagem ubíqua implícita** — naming dos serviços reflete o negócio;
- **Relação entre contextos** — integrações explícitas entre domínios (aula 5.2, tema do trabalho de modelagem).

### 3. Dois outros casos de sucesso (pesquisa própria)

1. **Zalando:** reorganizou o desenvolvimento em "radical decoupling" — equipes donas de contextos delimitados (business capability teams), documentado em *"Delivering Large-Scale IT Projects in Highly Dynamic Environments Using Domain-Driven Design"* (e também no padrão de mapa de contextos deles). Referência: tech blog Zalando + artigo "DDD at Zalando".
2. **Nubank (Brasil):** usa DDD desde o início do produto principal; case público apresentado na serie de talks da comunidade brasileira de DDD e no *Nubank Engineering Blog* ("Domain-Driven Design at Nubank"), com Clojure/FP sobre agregados e bounded contexts (cartão, crédito, clientes). Outros casos citáveis: **PlannerJS/TED, Siemens Healthineers** (casos da série "DDD case studies" da DDD Europe/Virtual DDD).

---

## Atividade 3 — Limitações: casos de falha (slides 132–135)

### 1. Casos em que o DDD não foi aplicado com sucesso (pesquisa)

| Caso | O que aconteceu |
|---|---|
| **Projetos CRUD simples** (anti-exemplo dado em aula; Microsoft, citada na Wikipedia en de DDD) | Equipes aplicaram o kit completo (agregados, repositórios, camadas) a um sistema que era só tabela+formulário. custo >> benefício. |
| **Startups em pivô constante** (anti-exemplo do slide 121) | O domínio mudava a cada sprint; o modelo de dominio atrasava o produto em vez de acelerá-lo. |
| **"Big Design Up Front" disfarçado de DDD** (Brandolini, em *Introducing EventStorming*, narra repetidamente) | Equipes criavam diagramas gigantes de contexto sem falar com o negócio: "modelo" virou artefato burocrático, não conhecimento compartilhado. |
| **Time pequeno sem especialista** (slide 124–128) | DDD exige acesso ao especialista e conversa contínua; freelancer sem acesso ao cliente não consegue extrair a linguagem ubíqua. |

### 2. Causas apontadas para as falhas

- **Domínio simples demais:** "Microsoft recommends it only for complex domains where the model provides clear benefits in formulating a common understanding of the domain" (Wikipedia en, seção de críticas);
- **Custo de encapsulamento:** críticos apontam que "developers must typically implement a great deal of isolation and encapsulation to maintain the model as a pure and helpful construct" (mesma fonte);
- **Falta de especialistas/disponibilidade** (slide da aula 2.1, "quando não usar (5)");
- **Sobre-engenharia e paralisia da análise** (tema já visto na aula 1.3 — UML completa + paralisia);
- **DDD adotado como estrutura técnica, não como conversa:** o modelo virou diagrama, não entendimento compartilhado.

### 3. Alternativas para lidar com a situação

| Situação | Alternativa adotada |
|---|---|
| CRUD simples | Modelagem direta BD-first / camada única, padrão *transaction script*; DDD só nos pontos complexos |
| Startup instável | Prototipagem rápida + EventStorming leve para "seguir em frente"; DDD introduzido quando o domínio estabiliza |
| Falta de especialista | Atendimento por lotes (sessões agendadas, como visto na aula 1.1) — técnicas de descoberta eficientes: EventStorming, Domain Storytelling |
| Encapsulamento caro | DDD estratégico apenas (contextos + mapa), sem o kit tático completo; ou arquitetura mais simples (monolito modular) |

---

## Atividade 4 — Domínio Central (slide 206)

> *(O slide anterior tem um exemplo de empresa de mobilidade urbana — os espaços em branco "cadastro de endereços", "tracar rotas e mapas", "processar pagamentos" completam o exemplo de Uber.)*

### 1. Domínio Central de um sistema de transporte urbano por aplicativo

| Conceito central | Justificativa |
|---|---|
| **Despacho/Matching (corrida)** | É o evento que gera valor e diferencia do táxi — sem isso não há negócio |
| **Cálculo de preço dinâmico** | Regra dominante do modelo de receita (oferta/demanda) |
| **Viagem/Etapas (solicitada → em curso → concluída)** | Ciclo de vida do produto principal |
| **Confiança mútua (avaliações)** | Mantém qualidade da rede — essencial para reter usuários |
| **Motorista-parceiro (estado, disponibilidade)** | Núcleo da oferta |

### 2. Conceitos fora do Domínio Central (com justificativa)

| Conceito | Por que fica de fora | Tipo |
|---|---|---|
| CAD de endereços + roteamento/mapas | Necessário, mas existem APIs prontas (Google/Here) — sem diferencial competitivo próprio | **Genérico** |
| Processar pagamentos | Necessário, mas há gateways padrão; diferencial é baixo | **Genérico** |
| Cadastro/verificação de motoristas | Necessário, mas uma vez feito, é administrativo | **Suporte** |
| Notificações push | Infraestrutura técnica | **Genérico** |
| RH das tripulações | Operação interna, não gera diferencial de produto | **Suporte** |

---

## Atividade 5 — Linguagem Ubíqua: termo "Voo" (slide 226)

> Considere o conceito **de** (sic) no contexto de transporte aéreo; áreas: Controle de Tráfego, Aquisição de Passagens, Faturamento, Manutenção.

### 1. Usos de "Voo" por área

| Área | Significado de "Voo" |
|---|---|
| **Controle de Tráfego** | Movimento físico no espaço aéreo e pista: identificador (nº), rota, altitude, janela de partida/chegada, separação entre aeronaves |
| **Aquisição de Passagens** | Produto comercial: identificador + horários + classes + preços + disponibilidade de assentos |
| **Faturamento** | Entidade financeira: tarifa aplicada, ajustes, multas, taxas de bagagem, reembolsos, receita reconhecida |
| **Manutenção** | Ciclo técnico de uso da aeronave: horas de voo acumuladas, ciclos de decolagem/pouso, disparadores de manutenção preventiva |

*Exatamente como "Política" no exemplo de seguros em aula (slides 213–224): o mesmo termo, quatro significados — cada um válido dentro de seu contexto.*

### 2. Possíveis domínios onde o termo seria aplicado

- **Domínio Operacional / Controle** (voo como evento do espaço aéreo);
- **Domínio Comercial** (voo como estoque de assentos);
- **Domínio Financeiro** (voo como gerador de cobranças);
- **Domínio de Engenharia/Manutenção** (voo como consumo da vida útil).

**Conclusão:** em DDD, cada área é um **contexto delimitado**; o termo "Voo" aparece em todos, com um modelo e vocabulário próprio em cada um — tentar unificar tudo no mesmo "Voo" repetiria o erro do "Política" universal discutido em aula.

---

## Atividade 6 — Reflexão sobre o estudo de caso Scrum (slides 265–266)

### 1. Estaria a equipe caindo em uma armadilha?

**Sim — a armadilha da "Grande Bola de Lama" conceitual.** A cada rodada de requisitos, o modelo único de domínio absorveu conceitos de naturezas diferentes (gestão de Scrum + fóruns + calendários + billing + RH + equipes) sem delimitar contextos.

### 2. Houve desvio dos conceitos originais do Scrum?

**Sim:**
- **"Usuário"** substituiu conceitos corretos de Scrum (Proprietário do Produto, Membro da Equipe) — perdeu-se quem é quem;
- **"Locatário"** (termo de multi-tenancy SaaS) entrou no lugar de **Equipe**, que é o termo do domínio;
- **Calendarários/lembretes/marcos** misturaram conceitos do calendário com conceitos do Scrum (Sprint, Retrospectiva);
- **"Permissão"** trocou lugar com **"Membro da Equipe"**.

O modelo original (Produto → Itens de Backlog → Lançamentos → Sprints → Tarefas → Estimativas) era fiel ao Scrum; as adições degradaram a fidelidade.

### 3. O que dizer sobre a linguagem?

- **Clareza:** pobre — "Usuário", "Locatário", "Permissão" são genéricos demais; dois termos de negócio ("Equipe", "Proprietário do Produto") foram degenerados;
- **Consistência:** baixa — termos técnicos (Locatário, multi-tenant) convivem com termos de negócio (Scrum) sem distinção de contexto;
- **Funcionalidade:** decrescente — cada nova rodada exige explicar mais exceções, o que é o sintoma clássico de uma linguagem ubíqui *vazando*.

### 4. Sobre "haverá mais conceitos de suporte a cada conceito nomeado..."

Sim: cada novo requisito adicionou conceitos de apoio (fóruns, posts, calendários, planos, pagamentos, incidências, horários, disponibilidade) — crescimento em profundidade e largura ao mesmo tempo, sem cortes.

### 5. Estamos caminhando para uma Grande Bola de Lama?

**Sim.** Sinais: vários modelos emaranhados (Scrum + colaboração + financeiro + RH) num só; conceitos sem limites explícitos; reutilização do mesmo nome ("calendário", "post", "usuário") em contextos diferentes; a "ilha" inicialmente limpa foi engolida pelas demandas posteriores.

### 6. Como lidar com isso?

É o que o próprio slide mostra (páginas 103–114):
1. **Redefinir a linguagem ubíqua** do domínio central: "Locatário → Equipe"; "Usuário → Proprietário do Produto"; "Permissão → Membro da Equipe";
2. **Delimitar domínios:** decidir o que está de fato dentro do domínio "Scrum" (Pagamento? Plano de suporte? RH? — não, saem do escopo central);
3. **Criar contextos satélites:** um domínio "Colaboração" (para fóruns, discussões, calendários) relacionado ao central, sem misturar-se;
4. **Marcar escopo por iteração:** Marcos e Retrospectivas saem para "tratamento futuro";
5. **Voluntário** e **Discussão** tornam-se conceitos explícitos (aparecem ao revisar o modelo);
6. **Integrar por domínios, não por tabelas:** Discussão requer integração com o domínio Central, indicada explicitamente no mapa de contextos.

**Resumo:** DDD resolve — não com mais diagramas, mas com **limites**: linguagem precisa por contexto, delimitação de escopo e mapa de relações entre domínios.

---

## Atividade 7 — Aplicando DDD (slides 302–303)

### 1. Domínio central de um serviço de **transporte urbano (aplicativo)**

- **Despacho/Matching** (solicitação → designação de motorista);
- **Viagem** (estados: solicitada, em curso, concluída, cancelada);
- **Preço dinâmico** (regra de negócio geradora de receita);
- **Confiança/Reputação** (avaliações de passageiro e motorista).

### 2. Outros domínios relacionados

| Domínio | Relação |
|---|---|
| **Pagamentos** | gera cobrança concluída a partir de viagem concluída |
| **Roteamento/Mapas** | serviço genérico consumido pelo Despacho |
| **Cadastro/Onboarding de motoristas** | alimenta a oferta |
| **Suporte ao usuário** | trata incidentes de viagem |
| **Financeiro/Repasse** | gerencia comissão e repasse ao motorista |
| **Notificações** | reage a eventos (motorista a caminho, chegada) |

### 3. Elementos do domínio central ligados aos domínios do entorno

- **Viagem concluída** → dispara Pagamentos e Repasse;
- **Solicitação de viagem** → consulta Roteamento/Mapas;
- **Viagem cancelada / incidente** → gera ticket em Suporte;
- **Avaliação registrada** → alimenta Reputação e Suporte (reclamações).

### 4. Termos comuns a mais de um domínio, com significados distintos

| Termo | Em Transporte | Em Pagamentos | Em Suporte |
|---|---|---|---|
| **Viagem** | o serviço executado | item faturável | causa de ticket |
| **Cliente** | quem solicita | titular da cobrança | quem abre reclamação |
| **Cancelada** | estado da corrida | motivo de estorno | categoria de incidente |
| **Conta** | perfil do usuário | relacionamento financeiro com a plataforma | identidade do requerente |

### 5. Repetição para um sistema de **biblioteca**

**Domínio central (Circulação/Acervo):**
- **Empréstimo** (estados: reservado, emprestado, devolvido, atrasado);
- **Catálogo** (obras, exemplares, disponibilidade);
- **Reserva/Fila de espera.**

**Domínios relacionados:** Aquisição (compra de exemplares), Cadastro de usuários, Cobrança de multas, Catalogação/entrada de obras, Empréstimo inter-bibliotecas.

**Termos polissêmicos:** "Obra" (título abstrato vs. exemplar físico vs. item faturável); "Usuário" (leitor vs. cliente financeiro vs. consumidor de API); "Devolução" (ato físico vs. transação que extingue multa).