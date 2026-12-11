# Aula 3.3 — Modelagem de Processos com EventStorming (Parte 3)
## Respostas às Atividades do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2
**Professor:** Victor Sobreira
**Fontes consultadas:** Brandolini, A. — *Introducing EventStorming* (Leanpub); Palestras indicadas nos slides (GOTO 2018, DDD Europe 2019); Wikipedia en (*Event storming*); material da própria aula.

---

## Atividade 1 — Fluxo completo de "pedido de pizza" com a Gramática de Cores (slides 71–92)

### Narrativa completa do fluxo, elemento a elemento

| Cor | Elemento | Exemplo no fluxo de pizza |
|---|---|---|
| 🟨 **Amarelo** |Evento "do mundo", já aconteceu, particípio | *"Estou faminto e tenho dinheiro em conta"* — informação do ambiente que inicia o fluxo |
| 🟩 **Verde** | Read Model — o que o ator precisa **ler** para decidir | Menu com *pizzas disponíveis, ingredientes e preço* |
| 🟦 **Azul** | Comando (ação, intenção, presente) | *"Fechar Pedido"* (clique no botão) |
| 🩷 **Rosa** | Agente/Sistema que trata o comando | A **loja/plataforma** recebe e processa |
| 🟧 **Laranja** | Evento de domínio resultante | *"Pedido Recebido"* |
| 🟪 **Lilás** | Política — reação automática **"Whenever [evento] then [comando]"** | *"Sempre que recebemos um pedido, adicionamos as pizzas correspondentes a uma fila de espera"* |
| ⬛ **Hotspot (vermelho/roxo)** | Ponto crítico — dúvida, divergência, decisão pendente | *"Conseguimos cupons?"*; *"a política de reservas muda em alta temporada!"* |
| ⚪ Cinza-claro | Sistema externo | App de pagamento |

### Fluxo linearizado do pedido

```mermaid
flowchart LR
    F["Fome + saldo 🟨"] --> M{"Menu pizzas 🟩"}
    M --> C["Fechar Pedido 🟦"]
    C --> P((Loja 🩷))
    P --> E1["Pedido Recebido 🟧"]
    E1 --> PO["Política: enfileirar pizzas 🟪"]
    PO --> R1["Pizza na fila 🟨"]
    R1 --> COZ((Cozinha 🩷))
    COZ --> E2["Pizza Assada 🟧"]
    E2 --> ENT((Entrega 🩷))
    ENT --> E3["Pedido Entregue 🟧"]
    E3 --> PAY((Pagamento 🩷))
    PAY --> E4["Pagamento Confirmado 🟧"]
    E2 -. "e se esquecer?" .-> HS["Hotspot: fila vazia 🔴"]
```

**Dois invariantes da "Gramática" (slide 92–94):**
- deve haver um **agente tratando** entre um **comando** (azul) e um **evento** resultante (laranja);
- deve haver uma **política** (lilás) entre um **evento** e o **comando** seguinte que ele desencadeia.

É essa gramática que transforma a pilha de notas caóticas em um **processo legível por qualquer um** — o *"the picture that explains everything"* do slide.

---

## Atividade 2 — Completando caminhos (slides 48–58)

### 1. Situações do exemplo "e-commerce"

| Situação apresentada no slide | Caminho alternativo que o jogo exige mapear |
|---|---|
| Ao cadastrar um **endereço**, a possibilidade de um **dado incompleto/inválido** deve ser considerada | fluxo de validação falha → correção pelo usuário |
| As diferentes **formas de pagamento** podem levar a **caminhos distintos** para completar uma compra | cartão aprovado / cartão negado / boleto em aberto / Pix expirado |
| Consultas sobre **estatísticas** têm **validade** dependente do tempo do pedido (10 minutos, 10 dias, 10 anos atrás) | arquivamento vs. consulta em tempo real → agregados frios/quentes |
| O **cadastro** de um usuário pode **disparar** em segundo plano | abertura de conta virtual, verificação de identidade, inclusão em lista de e-mails |

### 2. Por que "um processo dificilmente envolve uma sequência linear de passos simples felizes"?

Porque nos slides aparece a verdade operacional: **todo passo "feliz" esconde ramos de falha** (validação que falha, pagamento que não passa, consulta que demora demais). O jogo "Completando Caminhos" forçar a equipe a descer cada bifurcação.

### 3. Regra do jogo

- **Cada "caminho feliz" deve ser desdobrado** em todos os ramos de exceção;
- **Processo difícilmente é linear** — bifurcações são normais e esperadas;
- **Estrutura da sessão:** **início** com um **evento inicial** (ou comando) e **encerramento** com um **conjunto de eventos** terminais;
- **Estados desejados ("quando paramos?"):**
  1. **Concluído:** quando **todas as bifurcações** estão fechadas;
  2. **Suficiente:** quando os **usuários envolvidos** estão **satisfeitos** de que o **modelo já responde** à pergunta do projeto.

---

## Atividade 3 — Tratando Pontos Críticos (slides 95–103)

### 1. Por que encontrar uma política de reservas é difícil?

| Diagnóstico (slide) | Como se manifesta no caso "Reservas de Hospedagem" |
|---|---|
| Cabeças diferentes | Gerente, atendente e programador têm opiniões distintas sobre "reservar" |
| Personalidades, perspectivas e egos | Dominância técnica ("resolvemos com fila") vs. domínio do negócio ("mas o cliente pode preferir ligar") |
| Um caminho linear vira festival de ramificações | "E se for alta temporada? E se não tiver disponibilidade? E se o cliente for desconhecido?" |

**Função dos pontos críticos:** eles **auxiliam na focagem, priorização e resolução** — não são o "problema da sessão", são o **inventário do que ainda não sabemos**.

### 2. Como o jogo conduz o tratamento

1. **Provocação com política ingênua em voz alta:** *"Whenever we receive an email from a customer asking to hold a room, we just do it."*
2. **Objeções naturais** (registradas como hotspots): "Ficaremos a mercê de pessoas não confiáveis da internet?" / "Seria esta a forma que as reservas são realmente processadas?" / "Há disponibilidade?"
3. **Refinamento da política** com condições: *"When we receive a room hold request, **if** the customer provided full name and phone number, **and** there's room availability for the selected dates, **then** just do it."*
4. **Palavras mágicas** ("sempre", "apenas") provocam mais objeções: "A política de reservas muda em alta temporada!", "Apenas um dia é permitido!", "Reservas são feitas apenas para clientes de confiança!" — cada objeção vira **cláusula adicional** da política;
5. **Modelo de leitura** (verde) entra quando a resposta precisa **ser lida** (ex.: "lista de quartos disponíveis por data");
6. Ao final: **política refinada com read models** ligados — e os hotspots restantes viram ** backlog de decisões**.

---

## Atividade 4 — Tornando envolvidos satisfeitos (slides 105–114)

### 1. A satisfação plena é meta, mas não é atingível na prática

- **Satisfação plena = meta aspiracional**, porque os envolvidos têm **valores contraditórios**;
- Exemplo da aula: **faturamento** e **atendimento ao cliente** — são parte de **domínios de negócio não triviais** e têm que ser tratados **adequadamente** (não uma vence a outra).

### 2. O envolvido satisfeito exige um **processo equilibrado**

Tornar os envolvidos satisfeitos implica um **processo negociado** para:
- **Equilibrar** todas as partes envolvidas;
- **Dadas** as condições iniciais e restrições existentes;
- **Cores diferentes** (política lilás / read model verde / evento laranja) podem representar os **diferentes valores** que cada envolvido carrega.

**Síntese:** satisfazer todos ao mesmo tempo não é "achar a resposta certa", é **tornar os trade-offs visíveis e negociáveis** — é disso que trata a modelagem como *jogo cooperativo* (slide 29–34): no lugar de competir, **cooperar por um objetivo comum**; cada envolvido mantém seus valores visíveis no modelo, e o objetivo comum é o **problema real** a ser resolvido.

---

## Atividade 5 — Estratégias de "primeiros movimentos" (slides 99–112)

### Comparação das 3 estratégias de abertura

| Estratégia | Como começa | Prós | Contras | Quando usar |
|---|---|---|---|---|
| **1. Começar do início** | Partir do primeiro comando azul (ou evento laranja de sistema) e caminhar para frente | Natural para todos ("faço isso, então aquilo..."); participantes contribuem com facilidade; bom para narrativa | Desdobramontos podem virar confusão sem estratégia; expectativa simplista pode ser surpreendida por um processo muito complexo | Quando a narrativa é bem conhecida e a equipe é iniciante |
| **2. Começar do fim (resultado)** | Listar os **resultados finais** primeiro (ingresso enviado, assento reservado, pagamento debitado, nota fiscal emitida) e derivar para trás os comandos/políticas/read models | Fluxo mais **direcionado**; facilita isolar o caminho mínimo para cada resultado; reforça foco em valor | Exige domínio já conhecido; mais desconfortável para iniciantes; estratégia de facilitador mais trabalhosa | Quando as **saídas/resultados** são evidentes e o objetivo é otimizá-las |
| **3. Exploração caótica** | Começar uma **tempestade de eventos** em torno do **tema central**, limitada aos eventos laranjas; depois usar a **cronologia** para conectar do início ao fim | Expõe contradições, necessidades e expectativas distintas; rápido para obter panorama | Pode **fugir do controle** se o entusiasmo dominar; é necessário limite de tempo; pragmatismo para não se apegar a pontos com erros | Quando o conhecimento está **fortemente distribuído** e ninguém tem a visão completa (situção típica de Big Picture) |

### Qual usar?

- **Não há estratégia vencedora.**
- Podem ser **alternadas** ao longo da sessão; e **misturadas** conforme o material que vai aparecendo.
- Regra da aula: o objetivo não é "gabar uma técnica", mas manter a **conversa produtiva** — reavaliar a estratégia quando ela parar de render.

---

## Atividade 6 — Movimentos intermediários (slides 114–119)

| Movimento | O que faz |
|---|---|
| **Reconhecer a "toca do coelho"** | Detectar quando uma discussão se tornou infinita: sinais = discussões que não terminam, muitas variações ("e se...", "sim, mas..."), tópicos que não aparecem mais na área visível, perda do objetivo. Solução: **nota hotspot/parar** — um **ponto crítico** pode capturar e adiar |
| **Manter tudo visível** | "Não falamos sobre coisas invisíveis" — toda discussão deve estar **representada no papel**; isso **democratiza a participação** e garante que todos falem a **mesma linguagem**; também **reduz** a chance de **decisões esquecidas** |
| **Gerenciar ramificações** | Manter a ilusão útil de linearidade no início (o processo real parece um emaranhado); **resolver vários problemas simultaneamente é muito mais difícil** — então, linearizar a conversa, mesmo sabendo que o modelo final terá ramificações |
| **Recorrer a pontos críticos** | Pontos críticos permitem **priorizar** — manter o foco e **resolver cada questão em seu tempo** |
| **Correr para o objetivo** | A **prioridade inicial** é o **resultado mais valioso**; os demais caminhos podem ser "marcados" com um **hotspot** a tratar na sequência — a modelagem nunca perde o alinhamento com o propósito |

### Dinâmicas de equipes (slides 120–124)

- **Balancear personalidades:** combinar personalidades dominantes pode ser **produtivo ou explosivo** — cabe ao facilitador reconhecer;
- **Dividir e Mesclar:** se a **conversação** é dominada por uma voz (poder), ou travada por choque de egos, **dividir a sala** em sub-grupos e **mesclar** depois;
- **Manter uma cronologia comum** e **reunir** os sub-modelos ao final;
- **A fusão** dos sub-modelos (ainda que divergentes) pode ser **tentada posteriormente**; o essencial é garantir que as **decisões fiquem visíveis** no modelo.

---

## Glossário da Gramática de Cores (síntese fixada pela aula)

| Cor | Elemento | Tempo verbal | Papel no fluxo |
|---|---|---|---|
| 🟨 Amarelo | Evento de domínio | particípio (passado) | o que **aconteceu** — unidade do fluxo |
| 🟦 Azul | Comando | presente, imperativ | o que **alguém quer que aconteça** — intenção |
| 🩷 Rosa | Agente/sistema executor | — | quem **trata** o comando |
| 🟧 Laranja | Evento resultante | particípio | consequência do comando |
| 🟪 Lilás | Política | "whenever...then" | **reação automática** que liga evento → comando |
| 🟩 Verde | Read model | — | informação que o ator **lê** para decidir |
| 🟪 Violeta (hotspot) | Ponto crítico | — | dúvida/divergência ainda sem resposta |
| ⬜ Cinza-claro | Sistema externo | — | fora do controle do sistema modelado — *"whatever we can put the blame on"* (Brandolini) |