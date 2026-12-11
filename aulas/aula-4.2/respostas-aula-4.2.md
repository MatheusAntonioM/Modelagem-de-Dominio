# Aula 4.2 — Delimitando Contextos com EventStorming (Parte 2)
## Verificação de Atividades

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2 — prof. Victor Sobreira
**PDF:** `MD_aula_04_2_Contextos_Delimitados_EventStorming_P2.pdf` (134 slides)

---

## Resultado: NÃO há bloco "Atividade::" nesta aula

Foi feita uma dupla verificação:

1. **Varredura textual** das 134 páginas, procurando os marcadores usados nas demais aulas ("Atividade::", "Exercício", "Questão", "Tente", "Implemente", "Considere o cenário"): **zero ocorrências**.
2. **Inspeção visual** das páginas de seção e do trecho final da aula (slides apenas-título, que poderiam esconder enunciado em imagem): todos são separadores de seção, diagramas ilustrativos (ex. "choque de competências" com stickies) e a citação de fechamento — **nenhum enunciado de exercício**.

**Padrão do Victor confirmado:** 4.2 e 7.1 (as duas aulas "Parte 2/P1" conceituais) não trazem atividades; as outras (5.1, 6.1, 6.2, 7.2) trazem blocos formalmente marcados — todos já respondidos em `respostas-aula-*.md` nesta pasta.

---

## Conteúdo avaliável da 4.2 (equivale ao "dever" das aulas com atividade)

Embora sem exercício formal, esta aula é a base de **quatro listas memorizáveis** — tratadas como material de prova:

### 1. Citação de abertura (Brandolini)
> "Obter as delimitações corretas é **a decisão de projeto com o impacto mais significativo sobre todo o ciclo de vida do projeto**."

### 2. Os 9 sintomas da falha na delimitação (slides 9–17)
1. Investir em maior capacidade de hardware **já não resolve** os gargalos;
2. Segurança e controle de acesso tornam-se mais complicados;
3. Dificuldade para gerenciar recursos compartilhados;
4. **Aversão à mudança** ("risco de quebrar algo"), atrasando atualizações;
5. Chamadas a partes "legadas" viram pesadelo p/ mantenedores;
6. Refatorações ficam em 2º plano (não trazem valor ao cliente, difíceis de justificar);
7. Mudanças nas partes importantes (núcleo) ficam **longas e evitadas/contornadas**;
8. Ambiente deixa de ser divertido; **equipe começa a debandar**;
9. Perda de oportunidades; **concorrência se distancia**.

### 3. As 3 pistas do Big Picture para delimitar (slides 30–69)
| Etapa | Pista |
|---|---|
| **E1. Exploração caótica** | Fluxos principais emergem do agrupamento natural; termos distintos p/ eventos relacionados = duplicados OU **contextos sobrepostos** |
| **E2. Mantendo a cronologia** | Estruturação dos processos; **eventos pivôs = referências-chave dos limites** (ex. conferência: Website Lançado → Programação Anunciada → Ingresso Vendido → Iniciada → Finalizada); raias separam fluxos paralelos (gerência de palestrantes / vendas / patrocínios / áreas auxiliares) |
| **E3. Pessoas e Sistemas** | Externo exige **interfaces/integração**; contextos de suporte e genérico "ficam mais claros" |

### 4. As 6 heurísticas (slides 72–131)
| # | Heurística | Gist |
|---|---|---|
| H1 | Observar as fases do negócio | Pivôs delimitam; ao redor do pivô nascem contextos (antes/depois); **divergência de termos = linguagens distintas**; "dois modelos interagindo = **três** modelos na prática" (2 internos + 1 de comunicação) |
| H2 | Observar as raias | Raias = condicionais OU processos independentes/linhas de tempo distintas → **modelos independentes** |
| H3 | Pessoas no quadro | Pessoas = personas/papéis; papéis mudam; cada papel ↔ contexto potencial |
| H4 | Pessoas no local | Especialistas pairam onde conhecem, caçam erros, reclamam do que incomoda → necessidades distintas → modelos distintos |
| H5 | Linguagem corporal | Gestos/olhares revelam divergências não exploradas; cargos diferentes → visões diferentes de "problemas iguais" |
| H5b | **Ouvir a linguagem corrente** | Ex. "Talk": submit/accept/reject ( seleção) × schedule (agenda) × assign (equipes) × rate, film, publish (produção) — **analise os VERBOS**, cada propósito = um modelo; "uma Talk tem um título" (acordo de propriedade) ≠ "um único modelo" |

**Fecho da aula (Brandolini):** *Merge the people, split the software.*

---

## Conexões com a prova (P2)
- Os **9 sintomas** cruzam com os "impactos de arquitetura ruim" da 7.1 (mesma lista de consequências, vista por dois ângulos) — a prova pode pedir um ou outro;
- As **heurísticas H1–H5b** são conteúdo inédito (não está no resumo da P1) e já estão cobertas pelo resumo-prova-2.md (seção 1), flashcards (bloco 1) e quiz (Q1–Q6);
- A atividade prática de aplicar estas heurísticas está implícita nos exercícios da **5.1** (os cenários usam justamente pivôs, raias e linguagem corrente) — resolvidos em `respostas-aula-5.1.md`.