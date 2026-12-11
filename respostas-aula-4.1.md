# Aula 4.1 — Contextos Delimitados
## Respostas às Atividades do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2
**Professor:** Victor Sobreira
**Fontes consultadas:** Khononov, V. — *Learning Domain-Driven Design* (2021; trad. Alta Books 2024, caps. 1 e 3, referência da própria aula), Wikipedia en (*Domain-driven design* — definição de bounded context e crítica), material da própria aula. Cenários Gigmaster e BusVNext adaptados do livro do Khononov (cap. 1).

---

## Atividade 1 — Diferencial competitivo e subdomínio principal (slide 46)

> Identifique diferenciais competitivos e subdomínios principais para: Petrobrás, Nubank, Tesla, Netflix.

| Empresa | Diferencial competitivo principal | Subdomínio(s) principal(is) | Justificativa |
|---|---|---|---|
| **Petrobrás** | Reservas de petróleo e capacidade de extração em águas ultraprofundas (pré-sal); tecnologia própria de perfuração e recuperação de petróleo | **Exploração/produção E&P** (engenharia de reservas e perfuração em lâmina d'água) | A barreira de entrada é tecnológica e geológica — o software é suporte; o diferencial é o **conhecimento de engenharia** acumulado |
| **Nubank** | Experiência do cliente sem agência física + tecnologia própria (*customer-first*) em um mercado bancário legado | **Ciclo de vida do cliente** (onboarding, crédito, relacionamento digital) | Nenhum produto bancário é patenteado; o diferencial é a **operação e a UX do domínio de crédito/cliente** — por isso Nubank usa DDD oficialmente |
| **Tesla** | Integração vertical: software de veículo (autopilot, atualizações OTA), bateria e rede de supercarregadores | **Autopilot/bateria + OTA (software-defined vehicle)** | O carro vira plataforma de software — é onde a Tesla cria vantagem que os montadores legados não acompanham |
| **Netflix** | Algoritmos de recomendação + infraestrutura de streaming (CDN Open Connect) + catálogo original | **Recomendação/personalização** | A plataforma de entrega é genérica (CDN dá para comprar); a **recomendação personalizada** é o que retém assinantes — case citado na aula 2.1 |

**Observação da aula (slides 42–45):** software e tecnologia **não são as únicas fontes** de diferencial — um joalheiro tem o diferencial na **qualidade do produto artístico**; uma empresa de pesquisas eleitorais, na **metodologia** e nas **redes de coleta**. A regra: *subdomínio principal = onde está a vantagem de cada negócio específico, seja ela técnica ou não*.

---

## Atividade 2 — Cenário Gigmaster (slides 88–94)

> A Gigmaster é uma empresa de venda e distribuição de ingressos. Seu app analisa bibliotecas musicais dos usuários, contas de streaming e redes sociais para identificar shows próximos que possam interessar. Toda informação pessoal é criptografada; o algoritmo de recomendações usa apenas dados anônimos. Um módulo novo permite registrar shows assistidos no passado, mesmo não comprados pela Gigmaster.

### 1. Domínio de negócios da Gigmaster

**Venda e distribuição de ingressos** (ticketing), diferenciada por **recomendação personalizada de shows**.

### 2. Subdomínios identificados e classificados

| Subdomínio | Classificação | Justificativa |
|---|---|---|
| **Análise de preferências musicais** (bibliotecas + streaming + redes sociais) | **Principal** | É o diferencial: ninguém tem essa capacidade de casar catálogo de shows com gosto musical real do usuário. Complexidade: integração com APIs externas + privacidade |
| **Recomendação de shows** (algoritmo sobre dados anônimos) | **Principal** | O valor do produto nasce daqui — é o "motor" da conversa para venda de ingresso |
| **Registro de shows assistidos (histórico do usuário)** | **Suporte** | Novo módulo; melhora a entrada do principal, mas não é nem o negócio nem algo que exista pronto |
| **Venda de ingressos / pagamento** | **Genérico** | Fluxo de e-commerce padrão, com gateways conhecidos — solução "conhecida, testada, aprovada e amplamente utilizada" |
| **Criptografia/dados pessoais** | **Genérico** | AES/RSAs prontos; é requisito de conformidade, não diferencial |
| **Integração com serviços de streaming e redes sociais** | **Suporte** | Necessário para o principal, mas há SDKs; o diferencial não mora aqui |
| **Distribuição/check-in no evento** | **Suporte** | Operacional, necessário, poco diferenciado |

### 3. Decisões de design que podem ser consideradas

- **Comprar/adotar** o genérico (gateways de pagamento, criptografia) em vez de construir — *"Subdomínios genéricos: são adquiridos (software de prateleira) ou adotados (software aberto)"*;
- **Construir internamente** os dois principais (preferência + recomendação), com **prioridade e cuidado especial**, por guardarem os **conhecimentos/diferenciais** — *"devem ser desenvolvidos internamente"*;
- Para o subdomínio de **suporte** (show assistido), **desenvolver de forma mais simples** (provavelmente "fora de hora" ou por uma equipe menor);
- **Isolar** os principais como **contextos delimitados independentes** (a recomendação usa **dados anônimos** — isso já é um limite de contexto: o modelo de dados do contexto "preferências" nunca deve vazar PII ao contexto "recomendação");
- Volatilidade: o principal **muda conforme concorrentes entram** — precisa de evolução contínua.

---

## Atividade 3 — Cenário BusVNext (slides 95–107)

> A BusVNext é uma empresa de transporte público: viagens de ônibus tão confortáveis quanto um táxi. Administra frotas em grandes cidades. O cliente pede pelo app; no horário marcado, a rota de um ônibus próximo é ajustada para buscá-lo. O desafio principal foi o **algoritmo de roteamento** — variante do problema do caixeiro-viajante, continuamente ajustado (ex.: priorizar partidas rápidas porque cancelamento decorre de espera longa). Integrado a provedores de trânsito em tempo real. Descontos periódicos equilibram demanda horário de pico/fora de pico.

### 1. Domínio de negócios da BusVNext

**Transporte público por demanda** (bus on-demand): ônibus "sob medida", em frotas operadas pela empresa.

### 2. Subdomínios identificados e classificados

| Subdomínio | Classificação | Justificativa |
|---|---|---|
| **Roteamento dinâmico** (ajustar rota para buscar clientes; variante do caixeiro-viajante) | **Principal** | É o desafio central declarado; o algoritmo otimizado é o diferencial — e é o que a empresa ajusta continuamente para atacar o cancelamento |
| **Otimização de demanda/descontos** (equilibrar pico vs. fora de pico) | **Principal** (ou **Suporte**, a depender da leitura) | Os descontos atacam a mesma variável-chave (tempo de espera); se tratado como alavanca central de negócio → principal; se só campanha comercial → suporte. Justificativa no documento |
| **Integração com trânsito em tempo real** | **Suporte** | Necessário, mas os provedores já existem — empresa consome |
| **App do cliente / pedidos** | **Suporte** | Fluxo de reservas já padrão (e-hailing genérico) |
| **Gestão de frota / manutenção dos ônibus** | **Suporte** | Operacional necessário, sem diferencial |
| **Pagamento da tarifa** | **Genérico** | Gateways padrão |
| **Maps/roteamento geográfico base** | **Genérico** | APIs prontas (Google, Here) |

### 3. Decisões de design

- **Investir internamente** no **roteamento** (algoritmo principal): time dedicado, melhoria contínua, testes com estatísticas reais de cancelamento — *feedback loop* entre dados de operação e o modelo;
- **Adquirir/integrar** trânsito em tempo real, mapas e pagamento (genérico/suporte);
- Contexto delimitado próprio para o **roteador**: entrada (pedidos + tráfego), saída (rotas ajustadas) — permite evolui-lo sem arrastar os demais;
- A **otimização de demanda** pode ser um contexto separado do roteador, comunicado por **eventos** (aula 5.2) — "demanda pico detectada" → dispara **política de desconto**.

---

## Atividade 4 — O pedaço de papelão (slides 157–166)

> Slide mostra um pedaço de papelão com marcações (imagem não reprodutível aqui em texto).

### 1–3. Que tipo de modelo você vê? O que poderia representar? Como apoiar uma decisão de compra?

- **Tipo de modelo:** um **modelo esquemático/abstrato** — no caso típico proposto em aula, um **pedaço de papelão usado como "boneco" de um móvel** (ex.: uma geladeira ou prateleira em escala) — ou seja, uma **representação física simplificada** dos **volumes** que interessam à decisão.
- **O que pode representar:** as **dimensões** (largura, altura, profundidade) de um bem de consumo; possivelmente também o **volume ocupado** e o **vazio ao redor**.
- **Apoio à decisão de compra:** sim — dá para testar, fisicamente, se o objeto **cabe** no espaço disponível (na cozinha, no elevador, na porta), sem comprar e descobrir depois.

### 4. Seria um bom modelo para representar uma geladeira?

**Para a pergunta "cabe no espaço?" — sim, excelente.** Para as demais perguntas — não: o que o papelão não representa é justamente tudo o que importa no uso real.

### 5. Quais são as limitações?

| Limitação | Por que importa |
|---|---|
| Não mostra **funcionalidade** (prateleiras, compartimento congelador, gavetas) | Compra de geladeira depende de capacidade e organização interna |
| **Sem portas abrindo** (arco de abertura, dobradiça) | Espaço de manobra na cozinha é critério real de compra |
| **Sem peso, consumo, ruído, acabamento** | São critérios de decisão cotidianos |
| **Sem custo** | O modelo não representa o preço |
| **Estático:** não simula **uso** no tempo | Geladeira é usada dezenas de vezes por dia |

### 6. Que outras alternativas haveriam?

- Especificação dimensional **impressa** (a "ficha técnica" — modelo numérico);
- Foto/renderização/AR (colocar o produto virtualmente na cozinha pelo celular);
- **Demo física** na loja (modelo funcional);
- Tabela com **consumo energético** (rótulo PROCEL) — modelo de domínio regulatório.

### Conclusão que a atividade aponta (slide 165–167)

> **"Um modelo deve omitir a informação extra irrelevante para a tarefa em questão."**
> - "Um modelo complexo é desnecessário...
> - ... se múltiplos modelos mais simples resolvem problemas individuais com eficácia."

A caixa de papelão é **um bom modelo de geladeira para um único propósito**, e péssimo para outros. Cada propósito legítima um modelo diferente — e é **exatamente isso que um contexto delimitado formaliza**: a fronteira dentro da qual um dado modelo é **válido e útil**. Não existe "o melhor modelo da geladeira"; existe o modelo certo para cada pergunta — tanto quanto existe o contexto certo para cada termo.

**Conexão com o restante da aula:** um Contexto Delimitado é um **limite linguístico e conceitual** (definições dos slides 125–129): "a terminologia, os princípios e as regras de negócio da linguagem ubíqui só são consistentes dentro de seu contexto delimitado". Da mesma forma que o modelo de geladeira-papelão, um modelo de domínio só promete consistência **dentro do contexto** — sair dele exige outro modelo (integrações explícitas, aula 5.2).

---

## Glossário fixado pela aula

- **Domínio de negócio ("business domain"):** a área de atividade **definida em torno do que a empresa vende/oferece aos clientes** (FedEx → entregas; Starbucks → cafeteria; Walmart → varejo); pode operar em múltiplos domínios (Amazon: varejo + nuvem + streaming; Uber: mobilidade + comida + bikes).
- **Subdomínio:** área de atividade **refinada/especializada** dentro do domínio; o conjunto de subdomínios forma a **visão completa** da empresa; a **interação entre eles** é o que permite a operação.
- **Subdomínio principal (core):** **o que a empresa faz de diferente/diferencial** sobre competidores (novo produto ou processo otimizado); é um **investimento de alto valor**; barreiras de entrada o distinguem de mercados comuns; **sem investimento e talento** pode degradar a genérico/suporte.
- **Subdomínio genérico:** atividades **iguais para todas as empresas do setor**, desempenhadas de maneira **praticamente idêntica** (pagamentos, criptografia, mapas) → **comprar ou adotar** (prateleira/open source).
- **Subdomínio de suporte:** atividades **necessárias**, mas **não diferenciadoras** → **desenvolver com simplicidade**, fora do caminho crítico.
- **Contexto delimitado (bounded context):** **limite linguístico e conceitual** dentro do qual um **modelo consistente** é válido; resolve conflitos de termos (ex.: "Lead" de Vendas ≠ "Lead" de Marketing; "Política" da Subscrição ≠ da Sinistro) **sem tentar umificar** o termo num "modelo grande" — cada contexto delimitado **segrega seu modelo** e **caracteriza a validade** de cada termo no seu âmbo.
- **Relação subdomínio × contexto:** subdomínios são **descobertos** (existem no negócio); contextos **delimitados** **são decididos** (escolha de projeto); um contexto pode cobrir mais de um subdomínio e vice-versa — a correspondência não é 1:1 obrigatória.