# Aula 5.1 — Design Estratégico e Mapeamento de Contextos
## Respostas às Atividades e Exercícios do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2 — prof. Victor Sobreira
**Fontes:** slides da aula 5.1 (definições e exemplos canônico), Evans Cap. 14, Vernon Cap. 4, Khononov Cap. 4, e o material da apresentação 5.2 (Kapferer & Zimmermann + Plöd).

---

## Atividade — ContextMapper (slide 294)

### 1. Instalação do ContextMapper
- Site: **contextmapper.org** (ferramenta open-source, DSL CML — Context Mapping Language).
- Plugin para Eclipse: instalar via *Eclipse Marketplace* ou update site do ContextMapper, que adiciona suporte ao arquivo `.cml` (editor com validação de sintaxe e geração de diagramas).
- Alternativas: rodar via VS Code (extensão oficial) ou CLI (`context-mapper CLI`), gerando mapas em formato `.svg`/`.png` com o gerador embasado em PlantUML/Graphviz.

### 2. Exemplos de modelos
- O repositório GitHub do projeto (`contextmapper/context-mapper-examples` ou a wiki do site) traz exemplos prontos: *MediC* (domínio de saúde), *Insurance* (seguros, com ACL), * Lakeside Mutual (banco/insurance do artigo Kapferer & Zimmermann), *Freight* etc.
- Procedimento: importar o projeto como projeto de exemplo no Eclipse, abrir o `.cml`, acionar *"Generate Context Map"* — o plugin valida a sintaxe e gera o diagrama (usando os mesmos símbolos dos slides: caixas = contextos, setas = relações com etiquetas `[SK]`, `[C]`, `[P]`, `[OHS, PL]`, `[D, ACL]`).

### 3. Para as questões seguintes
Todos os diagramas solicitados abaixo foram pensados em CML (mostra notação do ContextMapper), de modo que possam ser digitados no plugin e gerados.

---

## Atividade — Parceria e Núcleo Compartilhado (slides 295–297)

### 1. Principal diferença entre Parceria e Núcleo Compartilhado

| | **Parceria (P)** | **Núcleo Compartilhado (SK)** |
|---|---|---|
| O que integra | **Contextos inteiros** — os dois modelos conversam diretamente | Um **subconjunto específico** de modelo/código/dados, isolado num artefato (biblioteca/módulo) comum |
| Natureza | Colaboração organizacional (planejamento conjunto, dependência mútua dos processos) | Artefato técnico compartilhado (kernel), com acoplamento concentrado nele |
| Coordenação | Sempre que qualquer um muda algo relevante para o fluxo conjunto | Somente quando o kernel muda (regras versionadas, comunicação entre equipes) |
| Acoplamento | Moderado (nos pontos de contato) | **Elevado no kernel, baixo fora dele** — a mudança no kernel afeta ambos de uma vez ("quando eu puxo, você voa" — Plöd) |

**Síntese:** a Parceria é uma *relação de colaboração entre times*; o SK é um *artefato de código compartilhado*. São conceitos de níveis diferentes — P é sobre como Times trabalham juntos; SK é sobre **qual pedaço do modelo** os dois contextos fazem igual.

### 2. Quando é benéfico usar ambos os padrões (combinados)?

- **Mesma instituição, dois contextos com forte sobreposição semântica**: um núcleo comum (ex.: modelo "Cliente", "Produto", moeda) + coordenação contínua (a essência da Parceria) para evoluir o kernel de forma coordenada.
- **Times pequenos e co-localizados** — o custo de coordenação da Parceria é baixo e o benefício de evitar duplicação do SK é alto.
- **Domínio em nascimento** (início do projeto): antes de delimitar rigidamente, um kernel pequeno + parceria evita duplicar código enquanto o modelo evolui.
- **Integração crítica em tempo real** em que tradução via ACL/OHS seria cara demais e os dois lados são "donos" da mudança.

### 3. Benefícios e riscos de combinar os dois

**Benefícios:**
- Consistência garantida no kernel (evita duplicação e deriva de modelo);
- Velocidade de evolução — mudança no kernel é propagada imediatamente aos dois contextos (sem contrato/versão);
- Linguagem ubíqua alinhada: o kernel **é** a parte comum da LU.

**Riscos:**
- **Acoplamento duplo**: coordenar (P) + coordenar kernel (SK) = alto custo de sincronização; qualquer mudança exige os dois times;
- **Latência de mudança**: depender da agenda do outro time para evoluir o próprio contexto (anti-padrão "cliente impotente", se um lado dominar);
- **Kernel inchando** — se crescer demais, vira um modelo unificado disfarçado (a própria fragmentação que o DDD quer evitar);
- Dificulta divisão por áreas do negócio se os times começarem a divergir de interesse (aí CF com ACL tende a ser melhor que SK).

### 4. Exemplos de projetos (questão 4)

- **App de iFood-like** (projeto de faculdade): contexto **Pedidos** × **Pagamentos** — Parceria (fuxo direto dependente um do outro); kernel comum **"Dinheiro"**/moeda + modelo "Cliente".
- **Sistema bancário (estudo do caso 5.1)**: **RH** × **Controle de Acesso** — SK do modelo Funcionário; se as duas equipes precisarem evoluir regras de admissão em conjunto (ex.: onboarding de funcionário + concessão de acesso no mesmo dia), a relação geral é de **Parceria**.
- **e-commerce acadêmico**: **Catálogo** × **Carrinho** — kernel com "SKU + Preço" (SK); a evolução de categoria/navegação exige reuniões conjuntas (P).

---

### Exercício do cenário (slides 296–297)

**Contextos:** Gestão de Pedidos · Logística · Gestão de Clientes.

**2. Como Gestão de Pedidos e Logística poderiam se beneficiar de uma Parceria?**

- **Benefício central:** coordenação do status "Entregue". O status final do pedido é gerado pela Logística (entrega realizada) e consumido pela Gestão de Pedidos (encerra a jornada do cliente, libera o pagamento). Sem coordenação, Pedidos precisa **consultar** a Logística (C/S) para saber o estado da entrega — ou a Logística precisa publicar eventos que Pedidos entenda (OHS+PL). Com **Parceria**: as duas equipes definem juntas o fluxo "Pedido criado → Enviado → Entregue" e acordam **no mesmo dia** mudanças nas regras (ex.: nova modalidade "retirada na loja" muda ambos).
- **Dependência mútua real:** Logística planeja rotas com base no endereço do **Pedido**; Pedidos só encerra quando a **Logística** confirma. A coordenação é inerente ao negócio, não um "detalhe de integração".

**3. Subconjunto comum para um Núcleo Compartilhado (e plano)**

| Elemento | Por que entra no kernel |
|---|---|
| Modelo **"Endereço de Entrega"** (CEP, logradouro, número, complemento, referência) | Ambos interpretam: Pedidos coleta, Logística roteia; a formatação/regra do CEP é única |
| Modelo **"Item de Pedido"** (SKU, quantidade) | Logística dimensiona veículo/rota pelo volume; Pedidos pela venda — a granularidade precisa ser a mesma |
| Enumerado **"Status do Pedido"** (CRIADO → EM_ROTEAMENTO → EM_ENTREGA → ENTREGUE → CANCELADO) | A máquina de estados é única; quem emite cada transição é definido no kernel |
| Value Object **"Dinheiro"** (BD, moeda) | Valor total do pedido e custos de frete precisam de uma única aritmética (sem arredondamento divergente) |

**Plano para implementar o SK (com P):**
1. **Criar repositório/módulo** `kernel-logistica-pedidos` (biblioteca publicada p/ ambos; versionado por SemVer);
2. Definir **dono do kernel**: um "core kernel team" com um integrante de cada contexto (ou rotação por release) — decisões de mudança registradas em ADRs (Architecture Decision Records);
3. **Regra de mudança:** qualquer PR no kernel exige review de pelo menos 1 membro de cada contexto (a coordenação da Parceria materializada no processo);
4. **Testes de contrato** no pipeline do kernel: cada versão nova publica um contrato de testes que ambos os contextos rodam no seu CI;
5. **Manter o kernel pequeno** (as outras regras dos contextos — e.g. cálculo de promoções em Pedidos, otimização de rota em Logística — permanecem independentes);
6. Revisão trimestral: "o kernel ainda é necessário?", evitando o "kernel inflation".

**4. Diagrama (CML + Mermaid):**

CML (notação para digitar no ContextMapper):
```cml
ContextMap LogisticaPedidosContextMap {
  type = SYSTEM_LANDSCAPE

  contains GestaoClientes
  contains GestaoPedidos
  contains Logistica

  /* Parceria entre Pedidos e Logística */
  GestaoPedidos [P] Logistica

  /* Kernel compartilhado entre os dois (com relação P como moldura) */
  GestaoPedidos [SK] Logistica {
    implementation = SHARED_LIBRARY
    kernel = EnderecoEntrega, ItemDePedido, StatusPedido, Dinheiro
  }

  /* Clientes alimenta os dois (C/S — cliente é consumidor) */
  GestaoPedidos [U] GestaoClientes      // expõe dados de cliente
  Logistica        [D] GestaoClientes   // consome endereço
}
```

Diagrama (Mermaid, espelho do mapa):

```mermaid
flowchart LR
    GC[Gestão de Clientes]
    GP[Gestão de Pedidos]
    LO[Logística]

    subgraph KERNEL [Núcleo Compartilhado - biblioteca]
        E[Endereço de Entrega]
        I[Item de Pedido]
        S[Status do Pedido]
        D[Dinheiro]
    end

    GP <-. "Parceria (coordenação contínua)" .-> LO
    GP & LO -.->|usa| KERNEL
    GC -->|fornece dados de cliente| GP
    GC -->|fornece endereço| LO
```

*Pontos-chave no diagrama:* dependência mútua Pedidos↔Logística (seta dupla tracejada = Parceria); o kernel como **artefato à parte** que ambos importam; clientes atuando como fornecedor de dados (C/S ou OHS) para os dois.

---

## Atividade — CF e ACL (slides 298–299)

### 1. Principal diferença entre CF e ACL

| | **Conformista (CF)** | **Camada Anti-Corrupção (ACL)** |
|---|---|---|
| Estratégia do downstream | **Adota o modelo do upstream** — usa os conceitos e o formato "como está" | **Protege o próprio modelo** — traduz o modelo externo para a LU interna |
| Modelo interno | Não cria (ou abandona) seu próprio modelo; adere ao do dominante | Existe e permanece intacto — a fronteira de tradução fica **fora** do modelo |
| Custo | Baixo (sem código de tradução) | Maior na implementação (camada de tradução/adapter), menor a longo prazo |
| Quando usar | Modelo upstream **bom, estável e alinhado** com suas necessidades (aqui, adotar é o trade-off inteligente); economizar esforço; uso político | Modelo externo **mal feito/legado/incompatível**, mas cujos dados/serviços são necessários; ou LU do seu contexto é crítica |
| Risco principal | **Contaminação conceitual** — conceitos estranhos ao domínio invadem o contexto interno | Complexidade extra da camada; risco de camada virar gargalo (se mal implementada) |

**Frase-resumo (Plöd):** "ACL não é desacoplamento; é **acoplamento solto**" — o tradutor existe exatamente para o seu modelo não precisar conversar na língua do outro.

### 2. Quando é benéfico usar cada um

- **CF:** consumir APIs **genéricas e estáveis** (mapas, geocoding, cálculo de CEP); sistemas internos de outra área cujos conceitos são coincidentes com os seus; quando seu contexto é **suporte/genérico** (não valerá o esforço de tradução); quando o modelo upstream é reconhecidamente **melhor** que o seu (e você quer herdar a maturidade).
- **ACL:** consumir **sistemas legados** (modelos "ultrapassados" — "Código de Funcionário", "Valor Bruto Mensal", "Status da Transação"); contextos com **LU maduramente definida** (você quer preservá-la); quando o upstream **muda sem aviso** (a ACL absorve o impacto); **múltiplas fontes externas** que você quer normalizar para um modelo próprio.

### 3. Benefícios e riscos de usá-los

| | Benefícios | Riscos |
|---|---|---|
| **CF** | Simples e barato; zero código de tradução; herdabilidade de maturidade upstream | Acoplamento conceitual (mudança upstream **quebra** diretamente o seu modelo); perda de expressividade própria; teu contexto fica "escravo" da evolução alheia |
| **ACL** | Preserva a LU e a pureza do contexto; neutraliza mudanças do externo; permite **mudar o externo** (trocar o legado por outro) sem mexer no domínio | Custo de manutenção da camada; risco de "god adapter"; atraso na entrega (uma camada a mais para construir/testar); sobre-traduzir e esconder detalhes que o negócio precisaria |

### Exercício do cenário (slides 298–299)

**Contextos:** Gestão de Frotas (veículos, motoristas, manutenção) · Planejamento de Rotas (roteia com base em localização de clientes + disponibilidade de veículos) · Cobrança de Pedágios (**sistema legado**).

**2. Como Frotas e Planejamento poderiam se beneficiar do padrão Conformista?**

Suponha que **Planejamento de Rotas** consuma um serviço de **geocodificação/mapas** (a exemplo de "Mapas" no slide 152): a API de mapas é **dominante** — seu modelo de dados (pontos, polylines, duração estimada) já está consolidado e não aceitará mudanças customizadas. **Planejamento adota esse modelo como está** (CF): usa diretamentamente `Location`, `Route`, `duration`, `distance`, sem construir um modelo próprio de "Trajeto". Benefícios: integração imediata, zero tradução, e herança de qualidade ("route" calculada por quem tem o melhor motor de rotas).

- Em outro recorte: se **Gestão de Frotas** for o sistema institucional dominante (com o modelo canônico de veículo/motorista), e Planejamento de Rotas **adota** seu modelo de "Veículo" (placa, tipo, capacidade) sem criar outro — isso também é CF. O custo "detrás" é que mudanças no modelo de Veículo em Frotas se refletem diretamente (e sem tradução) em Planejamento.

**3. Como Planejamento de Rotas poderia se proteger do sistema legado de Pedágios com uma ACL?**

- **Problema:** o legado de Pedágios expõe termos/estruturas próprios ("Tarifa de Praça", "Concessionária", "Código de Rodovia", "Cálculo por Eixo") e regras internas complexas — coisas que **não fazem parte** da linguagem ubíqua de Planejamento ("Rota", "Custo de Viagem", "Tempo Estimado").
- **Plano da ACL:**
  1. Definir a **interface domínio**: `ServicoPedagio.custoPara(rotas: List<Rota>): List<CustoRota>` — assinatura expressa **só com conceitos de Planejamento**;
  2. Criar o **adapter** `AclPedagioLegado` que:
     - Converte `Rota` (modelo interno) → parâmetros do legado (`Código de Rodovia`, eixos do veículo, categoria de tarifa);
     - Chama o legado e recebe `Tarifa de Praça` (valores brutos, múltiplas concessões);
     - **Agrega e traduz** para `CustoRota` (valor consolidado, com impostos e regras do negócio) — a "cucina" acontece dentro da camada;
     - Isola falhas do legado (timeout, formato inválido) atrás de exceções semânticas (`PedagioIndisponivel`), não exceções técnicas;
  3. **Testes de tradução** isolados (unidade) + **testes de integração** com o legado em um contrato fixo;
  4. Se o legado for substituído futuramente por um serviço de pedágio moderno, **só o adapter muda** — o domínio de Planejamento permanece igual (o valor real da ACL).

**4. Diagrama (CML + Mermaid):**

```cml
ContextMap FrotaRotasContextMap {
  type = SYSTEM_LANDSCAPE

  contains GestaoFrotas
  contains PlanejamentoRotas
  contains CobrancaPedagios        /* sistema LEGADO */

  /* CF: Planejamento adota o modelo de Veículo/Mapa do dominante */
  GestaoFrotas [U, CF] PlanejamentoRotas {
    implementation = OPEN_API
  }

  /* ACL: Planejamento protege-se do legado de pedágios */
  CobrancaPedagios [U, D] PlanejamentoRotas {
    implementation = ACL {
      /* tradução Tarifa/Praça/CódigoRodovia -> CustoRota */
    }
  }
}
```

```mermaid
flowchart LR
    GF[Gestão de Frotas<br/>dominante]
    PR[Planejamento de Rotas]
    CP[Cobrança de Pedágios<br/>sistema LEGADO]

    GF ==>|CF: adote o modelo como está| PR
    subgraph ACL [Camada Anti-Corrupção]
        T[tradução<br/>TarifaPraça → CustoRota]
        ISO[isolamento de falhas]
    end
    CP --> ACL
    ACL -->|modelo limpo do contexto| PR
```

*Pontos-chave:* seta grossa = CF (adoção "como está", sem tradutor); a ACL existe **exclusivamente** para o pedágio legado — a relação é [U→D com ACL]; dentro de PlanejamentoRotas a LU permanece própria ("CustoRota", "Rota").

---

## Atividade — ACL, OHS e PL (slides 300–301)

### 1. Principal diferença entre PL e OHS

| | **OHS** | **PL** |
|---|---|---|
| O que é | **A interface de acesso** — o anfitrião expõe um conjunto bem definido de **serviços** (API) para múltiplos consumidores | **O formato da conversa** — uma **linguagem/schema comum, pública, formal e documentada** (esquema JSON, avro, protobuf) que os contextos trocam |
| Papel | Estrutural: "por onde" o consumidor chama | Contratual: "em que idioma" os dados trafegam |
| Origem | Sempre do lado **upstream** (anfitrião) | Pode ser propriedade do upstream, mas é um **acordo documentado** compartilhado |
| Analogia | A "porta de entrada" (endpoint) | O "dicionário" (schema) |

**Resumindo:** OHS diz **"chame aqui"**; PL diz **"fale assim"**.

### 2. A ACL pode ser usada em conjunto com esses padrões? Explique.

**Sim — e tipicamente é.** OHS e PL caracterizam o **papel upstream** da relação; ACL é o **papel downstream** de um consumidor que **não quer adotar** a linguagem publicada. Um consumidor pode chamar a API pública (OHS) usando o esquema publicado (PL) e, **atrás da sua fronteira**, traduzir para sua LU própria via ACL. A combinação `[U, OHS, PL] → [D, ACL]` é bastante comum: o anfitrião publica a interface e o esquema; o consumidor protege-se com a tradução. A ACL não "quebra" nem OHS nem PL — quem se adapta de quem é a escolha de design de cada lado (com CF, o downstream **adopta a PL**; com ACL, o downstream **traduza a PL** para o próprio modelo).

### 3. Benefícios e riscos de combinar

**Benefícios:**
- **OHS + PL:** reutilização por múltiplos consumidores; mudanças internas do anfitrião não afetam consumidores (desde que a PL seja estável); contratos testáveis e versionáveis;
- **+ ACL do lado do consumidor:** o consumidor mantém a pureza do domínio **mesmo** consumindo um modelo externo "estrangeiro"; trocar o fornecedor (ou o legado) sem reescrever o contexto.

**Riscos:**
- **OHS:** a interface pública precisa de **versionamento e governança** — mudanças quebram todos os consumidores ao mesmo tempo;
- **PL:** contratos ficam **envelhecidos** (esquema herdado de detalhes antigos); múltiplas versões vivas geram custo de compatibilidade;
- **ACL:** camada a mais para manter; risco de transformar em "god adapter"; traduzir **demais** (esconder campos que o negócio precisaria) ou de menos (vazer conceitos externos).

### Exercício do cenário (slides 300–301)

**Contextos:** Catálogo de Produtos · Loja Virtual · Análise de Vendas · Gestão de Estoque (**sistema legado**).

**2. Como Catálogo poderia expor uma linguagem e uma interface de consulta para Loja e Análise de Vendas?**

- **Interface (OHS):** o Catálogo publica uma **API pública versionada** (ex.: `/catalog/v1/...`) com operações de consulta:
  - `GET /catalog/v1/products` (listagem com filtros por categoria);
  - `GET /catalog/v1/products/{sku}` (detalhe: nome, descrição, preço, categoria);
  - `GET /catalog/v1/categories`;
  - `GET /catalog/v1/sales?since=&until=` (dados agregados para Análise).
- **Linguagem (PL):** um **esquema publicado e documentado** (ex.: JSON Schema/OpenAPI) que define `ProductDTO`, `CategoryDTO`, `SalesSummaryDTO` — campos fixos, versionados (`v1`), com change log público. A PL é **a mesma para ambos** os consumidores: Loja e Análise conversam com o Catálogo no mesmo "idioma".
- Cada contexto consumidor decide **como usar**: Loja pode **adotar** a PL diretamente (CF) — exibindo os produtos com seus campos naturais; Análise de Vendas pode preferir **ACL** (traduzindo `ProductDTO` → `ProdutoParaAnalise` com seus próprios conceitos de tendência/margem).

**3. Como a Loja poderia se proteger do sistema legado de gestão de estoque?**

- A Loja precisa saber **disponibilidade** (tem no estoque?) e **reservar** (baixa ao fechar a venda) — mas o legado expõe conceitos próprios ("Lote de Estoque", "Código de Depósito", "Posição de Prateleira", "Saldo Físico vs. Lógico", "Reserva de Compra pendente de faturamento").
- **Plano da ACL:**
  1. **Interface no domínio da Loja:** `DisponibilidadeEstoque.consultar(sku: SKU, loja: LojaId): Disponibilidade` e `ReservarEstoque.reservar(sku, qtde): ReservaId` — **só conceitos da Loja** (SKU, loja, quantidade, reserva);
  2. **Adapter** `EstoqueLegadoAdapter` implements as duas interfaces:
     - Traduz `SKU` → `Código de Material` + `Depósito` (a partir de mapeamento interno);
     - Chama o legado (RPC/HQ, arquivo, o que for) e interpreta `Saldo Físico/Lógico`, aplica a regra de disponibilidade (ex.: só considera "Saldo Lógico" ≥ pedido);
     - Converte a resposta "Reserva de Compra" em `ReservaId` da Loja;
     - **Normaliza falhas** (timeout no legado → `EstoqueIndisponivelMomentaneamente`, com política de retry definida pelo domínio, não pelo legado);
  3. **Testes**: contrato de entrada/saída do legado (fixture) testando as conversões e cada regra de negócio da tradução;
  4. Benefício: se o legado for substituído por um serviço moderno ou um ERP, **só o adapter muda** — o modelo de Loja continua intacto (o "anti-corrupção" do próprio nome).

**4. Diagrama (CML + Mermaid):**

```cml
ContextMap CatalogoContextMap {
  type = SYSTEM_LANDSCAPE

  contains CatalogoProdutos
  contains LojaVirtual
  contains AnaliseVendas
  contains GestaoEstoque        /* LEGADO */

  /* OHS + PL: catálogo anfitrião com linguagem publicada */
  CatalogoProdutos [U, OHS, PL] LojaVirtual
  CatalogoProdutos [U, OHS, PL] AnaliseVendas

  /* downstream adotando a PL diretamente */
  LojaVirtual [D, CF] CatalogoProdutos

  /* analise traduzindo a PL para seu próprio modelo */
  AnaliseVendas [D, ACL] CatalogoProdutos

  /* Loja protegendo-se do legado de estoque */
  GestaoEstoque [U, D] LojaVirtual {
    implementation = ACL
  }
}
```

```mermaid
flowchart TB
    CAT[Catálogo de Produtos<br/>anfitrião]
    LOJA[Loja Virtual]
    AN[Análise de Vendas]
    EST[Gestão de Estoque<br/>LEGADO]

    CAT == "OHS + PL: API v1 + esquema documentado" ==> LOJA
    CAT == "OHS + PL (mesma linguagem)" ==> AN

    LOJA -.->|"CF: adota a PL"| CAT
    AN -.->|"ACL: traduz PL p/ modelo próprio"| CAT

    subgraph ACL2 [ACL da Loja p/ estoque]
        T2["SKU ↔ Código Material<br/>Disponibilidade ↔ Saldo Lógico"]
    end
    EST --> ACL2 --> LOJA
```

*Pontos-chave:* PL única na "boca" do Catálogo para múltiplos consumidores (reutilização); CF vs ACL como **escolha do downstream** sobre a mesma PL; a ACL da Loja isolando o legado de estoque com interfaces 100% próprias.

---

## Atividade — C/S, SW e SK (slides 302–303)

### 1. Principal diferença entre os padrões C/S, SW e SK

| | **C/S** | **SW (Separate Ways)** | **SK** |
|---|---|---|---|
| Relação | **Integração unidirecional negociada** — fornecedor atende as necessidades do cliente | **Sem relação** — nenhum compartilhamento, nenhum contrato | **Integração por partilha de modelo** — um subconjunto é **o mesmo artefato** nos dois
| Acoplamento | Unidirecional (cliente depende); contratado | **Zero** | Forte **no subconjunto** compartilhado |
| Custos | Coordenação de contrato; interface estável | Possível duplicação de recursos/logic | Coordenação de mudanças no kernel; acoplamento técnico |
| Quando cada | Necessidades assimétricas (um pede, outro entrega — ambos ganham) | Não há ganho de negócio na integração, ou o custo dela ultrapassa o benefício | Necessidade de consistência total em um núcleo pequeno e estável |

### 2. Em que situações é benéfico usar cada padrão?

- **C/S:** necessidades de negocio assimétricas mas real: e-commerce com fornecedor de preço/tarifa; consultas a serviços de catálogo; relações internas (financeiro fornece dados à manutenção). Típico: um serviço centralizado com **vários clientes** conhecidos.
- **SW:** contextos sem necessidade de integração (RH × Gestão de Projetos; Reservas × Fidelidade — exemplos dos slides); sistemas com origens diferentes e sem sobreposição real de conceito; quando integrar exigiria mecanismos complexos de sincronização sem valor de negócio; **autonomia** tecnológica plena é um requisito (times com stacks diferentes).
- **SK:** kernel realmente **pequeno e estável** (moeda, endereço, enum de status); mesma instituição (coordenação possível); necessidade de **consistência absoluta** num núcleo (evitar duplicação divergente).

### 3. É possível combiná-los em um mesmo mapa de contexto? Explique.

**Sim — e isso é o normal.** O padrão descreve a **relação entre um par de contextos**; um contexto real participa de **várias relações**. Exemplo: um contexto "Pedidos" pode ter **SK com "Financeiro"** (kernel de moeda/valores), **C/S com "Catálogo"** (fornecedor de preço), e **SW com "RH"** (nenhuma relação). O mapa de contextos existe justamente para registrar essas combinações — como no exemplo completo do Lakeside Mutual (artigo Kapferer & Zimmermann usado na 5.2), em que o mesmo sistema aparece com SK, C/S, CF e ACL em relações distintas.

### Exercício do cenário (slides 302–303)

**Contextos:** Gestão de Pacientes (nome, contato, histórico médico, agendamento de consultas) · Gestão de Consultas (agendamento, cancelamento, diagnósticos) · Gestão de Medicamentos (estoque, reposição, controle de validade).

**2. Subconjunto comum entre Gestão de Pacientes e Gestão de Medicamentos (plano de SK):**

| Elemento do kernel | Justificativa |
|---|---|
| **Modelo "Paciente"** (ID, nome, documento, data de nascimento) | Ambos precisam identificar o mesmo paciente sem duplicar cadastro — receitas/entregas e histórico médico referem-se ao mesmo sujeito |
| **Modelo "Prescrição/Medicação"** (medicamento, dose, posologia) | Entendido por ambos: Consultas gera, Medicamentos separa/dispensa |
| **Value Object "Posologia"** (intervalo, dose unitária, duração) | Regra de negócio crítica (saúde) — uma só implementação evita divergência potencialmente perigosa |
| **Enumerado "Status de Atendimento"** | Alinhamento de fases (consulta concluída → medicamento dispensado) |

**Plano de implementação:**
1. Criar módulo `kernel-saude` com os quatro elementos (biblioteca versionada, SemVer);
2. Definir **governança clínica**: mudança no kernel de "Posologia"/"Prescrição" exige aval de um especialista do domínio (médico/farmacêutico) + um dev de cada contexto — mudança clínica é crítica, com revisão formal;
3. **Testes de invariantes clínicas** no kernel (ex.: uma prescrição nunca dispensa mais que o prescrito);
4. Revisar tamanho a cada iteração — kernel de saúde tende a crescer; se passar de ~10 modelos, repensar (talvez C/S + ACL em vez de SK);
5. Documentar o kernel como "vocabulário comum" (LU compartilhada) na wiki clínica.

**3. Há contextos que NÃO deveriam se relacionar (caracterizando um SW)?**

- **Gestão de Medicamentos (estoque/logística) × agendamento/administrativo de Consulta?** Sim — parte do "Gestão de Consultas" é puramente **agendamento** (horário, sala, médico): nada disso alimenta dispensa de medicamento. Aquele sub-domínio pode até existir sem relação com Medicamentos (SW).
- **Gestão de Pacientes × Faturamento/convenios** (se houvesse): o relacionamento financeiro pode ser um contexto separado que consome via C/S, sem o núcleo de "Contato/Endereço" entrar no kernel clínico.
- Regra a aplicar: **não force integração**. Se não há requisito de negócio que exija os dois conversarem — mantenha SW (autonomia, simplicidade, evolução independente), como no exemplo "Reservas de Voos × Programa de Fidelidade" da aula.

**4. Diagrama (CML + Mermaid):**

```cml
ContextMap SaudeContextMap {
  type = SYSTEM_LANDSCAPE

  contains GestaoPacientes
  contains GestaoConsultas
  contains GestaoMedicamentos

  /* SK clínico entre Pacientes e Medicamentos */
  GestaoPacientes [SK] GestaoMedicamentos {
    implementation = SHARED_LIBRARY
    kernel = Paciente, Prescricao, Posologia, StatusAtendimento
  }

  /* C/S: Consultas consome dados do Paciente (p. agendar/atender) */
  GestaoPacientes [U] GestaoConsultas
  GestaoConsultas  [D] GestaoPacientes

  /* SW: parte "agendamento" de Consultas x Medicamentos (sem relação) */
  /* GestaoConsultas [SW] GestaoMedicamentos — registrado como ausência de ligação */
}
```

```mermaid
flowchart TB
    GP[Gestão de Pacientes]
    GC[Gestão de Consultas]
    GM[Gestão de Medicamentos]

    subgraph KERNELSAUDE [SK clínico]
        P[Paciente]
        PR[Prescrição]
        PO[Posologia]
        ST[StatusAtendimento]
    end

    GP <-.|"SK: compartilham"| KERNELSAUDE
    GM <-. KERNELSAUDE
    GP ==>|"C/S: fornecedor de dados"| GC
    GC        .-"sem ligação com Medicamentos (SW o)"-.- GM
```

*Pontos-chave:* o SK concentra os elementos clínicos críticos (com governança especial); Consultas se relaciona com Pacientes por C/S (consome cadastro e histórico); entre a **parte** administrativa/agendamento de Consultas e Medicamentos não há relacionamento — SW por análise de custo-benefício.

---

## Síntese final (mapa mental para a prova)

```mermaid
mindmap
  root((Relações<br/>entre Contextos))
    Simétricas A↔B
      Parceria P::colaboração direta
      Núcleo Compartilhado SK::kernel pequeno
    Assimétricas U→D
      Upstream
        OHS::API pública
        PL::esquema documentado
      Downstream
        CF::adota sem traduzir
        ACL::traduz e protege
        C-S::negocia e coordena
    Sem relação
      SW::custo-benefício
```

**Regra de bolso:** "quem comanda?" — ninguém (P, SK) ↔ upstream (OHS, PL) ↔ downstream (CF adota · ACL traduz · C/S negocia) ↔ ninguém se fala (SW). E sempre vale a pergunta final da aula: **a integração agrega valor de negócio que pague sua complexidade? Não? → SW.**