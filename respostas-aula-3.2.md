# Aula 3.2 — Extração de Conhecimento do Domínio com EventStorming (Parte 1)
## Respostas às Atividades do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2
**Professor:** Victor Sobreira
**Fontes consultadas:** Brandolini, A. — *Introducing EventStorming* (Leanpub, referência do próprio slide), Pontet, C. — *EventStorming: From big picture to software design*, palestras GOTO 2018 / DDD Europe 2019 / Øredev 2019 indicadas nos slides, Wikipedia en (Event storming), material da própria aula.

---

## Atividade 1 — Exercício de aquecimento (Fase 1: Kick-off, slides 94–96)

### Modelar em conjunto uma história conhecida — a Cinderela

**Objetivo do exercício:** treinar a notação e a forma de colaborar antes de entrarem no domínio real, com um processo que todos já conhecem.

**Eventos de domínio (notas laranjas, passado, verbos no particípio), na ordem cronológica:**

| # | Evento (sticky) | Observação |
|---|---|---|
| 1 | Madrasta convogou uma assembleia | ponto de partida histórico |
| 2 | Convite entregue à casa | evento de sistema externo (mensageiro) |
| 3 | Cinderela impedida de ir | política da madrasta = "regra de negócio" da família |
| 4 | Fada-madrina apareceu | agente externo |
| 5 | Vestido e sapatos transformados | "read model" — estado criado |
| 6 | Cinderela chegou ao baile | evento pivô (muda o enredo) |
| 7 | Príncipe dançou com Cinderela | sub-fluxo |
| 8 | Relógio bateu meia-noite | **evento cronológico** (acionado pelo tempo) |
| 9 | Sapata perdida na escada | consequência #8 |
| 10 | Sapato testado em cada casa | processo em série; hotspot: "e as outras filhas?" |
| 11 | Sapato encaixou o pé | verificação (read model) |
| 12 | Casamento realizado | evento terminal |
| 13 | Meio-esquerdas punidas | política final (justiça) — hotspot: "justo?" |

**Elementos que o exercício ensina a usar (antes do domínio real):**
- eventos em particípio, ordem cronológica;
- divergências ficam como **hotspots** (ex.: "a fada-madrina é um evento ou um ator?" → ator: nota rosa + evento separado);
- eventos acionados pelo tempo (meia-noite) e reações em cadeia (sapato perdido → sapato testado → encaixe);
- quem faz o quê (Fada-madrina = agente; Príncipe = ator; Madrasta = ator "política").

---

## Atividade 2 — Sessão completa de Big Picture (aula na prática)

### Simulação da dinâmica nas 9 fases do checklist (slides 81–113)

| Fase | O que acontece | Papel do facilitador | Exemplo de artefato |
|---|---|---|---|
| 1. Kick-off | Apresentações, definição do objetivo ("vamos explorar todos os eventos importantes em uma linha do tempo... destacando ideias, riscos e oportunidades"), esclarecimento dos desconfortos, aquecimento | Preparar expectativa: "vai parecer caótico — é intencional" | Objetivo escrito na parede |
| 2. Exploração Caótica | Todos colam eventos; legenda visível; primeira nota serve de exemplo; sem rodas de discussão; tolerar deslizes (eventos de sistema vs. negócio); evitar trabalhos solos | Não permitir comitês; estimular que todo mundo escreva; coalesce duplicatas rapidamente | Centenas de stickies em caos (foto slide 112+) |
| 3. Mantendo a cronologia | Ordenar a linha do tempo; eventos inconsistentes girados; divergências por "conflitos de significado" viram hotspots (nota vermelha/rosa, em X, remetendo a um "nó"); estratégias: eventos pivôs, raias (swimlanes), marcos temporais, capítulos, combinação das anteriores | Manter a conversa em cima do papel; não deixar discussão sair do visível | Linha do tempo única com pilha vertical em pivôs |
| 4. Pessoas e Sistemas | Notas amarelo-claras indicam eventos fora do alcance do sistema modelado; atores (rosa) e sistemas externos (rosa-claro); normalmente, há uma política humana acompanhando cada sistema externo | Provocar: "quem toma a decisão aqui?" | Nomes de atores e sistemas anotados em cima dos eventos |
| 5. Caminhada Explícita | Alguém passa evento a evento, narrando ("A user will visit our website, looking for special offers..."); os demais fazem perguntas; achados geram comandos e novos eventos | Narrar devagar; incentivar perguntas; não corrigir o narrador | Fluxo mais denso: comandos (azul) entram na narrativa |
| 6. Narrativa Reversa | Tomar um evento terminal e voltar no tempo ("So *waiting* is all it takes to have *a seat*?") | Provocar com perguntas ("e as **reservas** em alta temporada?") | Sub-fluxos derivados das terminais |
| Bônus: Adicione Dinheiro | Onde flui dinheiro? "Fornecedores não foram pagos!", "Faturas não são enviadas!" — questões financeiras são sensíveis, mas ricas | Não deixar o fluxo financeiro invisível ("sem vista grossa") | Fluxos financeiros (e hotspots financeiros) |
| 7. Problemas e oportunidades | Rodada de reflexão: impedimentos (hotspots) e ideias de solução (verde) ao lado dos pontos críticos | Chance final para novos eventos | Hotspots + oportunidades |
| 8. Selecionando seu problema | Cada participante tem 2 votos (setas) para priorizar; tempo para votar; contagem conduzida de forma visível | Controlar votação | Vencedores marcados |
| 9. Encerramento | "Vendo através da névoa": o modelo que emerged está pronto para evoluir (ex. real: "Após um dia de modelagem, 18 metros preenchidos") | Fechar com próximo passo | Foto do modelo + compromissos |

---

## Atividade 3 — Síntese: por que EventStorming funciona (resumo de fixação)

| Problema apontado na aula | Como o EventStorming ataca |
|---|---|
| Silos de comunicação | Sala única com todas as pessoas que sabem coisas diferentes (checklist 1 — "mistura ideal entre perguntas e respostas") |
| Conhecimento distribuído | O conhecimento explícito em stickies fica visível a todos — "não falamos sobre coisas invisíveis" (movimento intermediário da aula 3.3) |
| Falta de engajamento | Format de trabalho ativo: mão no papel, não reunião de slides |
| Barreira de idioma/notação | Começar por eventos (particípio) é mais linguagem-neutra que UML; a notação incremental se aprende fazendo |
| Alternativa à modelagem estrutural clássica (UML, DFD, DER) | Big Picture não pede notação formal — prioriza o fluxo, deriva a estrutura depois (design level) |

**Frase síntese de Brandolini (citada em aula):** *"if (…) is the ingredient to (…) and eventually (…), then (…) as much as we can, (…) money on the (…), is the way to go"* — no original: **"if perfect knowledge is the ingredient to perfection and eventually profits, then investing, as much as we can, money on the knowledge, is the way to go"** — o investimento em conhecimento é o investimento mais barato de um projeto.