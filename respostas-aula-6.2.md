# Aula 6.2 — Design Tático: Serviços, Eventos, Fábricas e Repositórios
## Respostas às Atividades e Exercícios do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2 — prof. Victor Sobreira
**Linguagem:** Java (continuando a aula 6.1).

---

# PARTE 1 — SERVIÇOS

## Atividade — Implementando um Serviço (slide 36)

### ServicoEmprestimo (Biblioteca) — com regras de disponibilidade, usuário regular e prazo por tipo de usuário

```java
/** Entidades e VOs que o serviço coordena. */

class Livro {
    private final Isbn isbn;
    private String titulo;
    private boolean disponivel = true;

    Livro(Isbn isbn, String titulo) { this.isbn = isbn; this.titulo = titulo; }
    Isbn isbn()  { return isbn; }
    boolean estaDisponivel() { return disponivel; }
    void marcarEmprestado()  { this.disponivel = false; }
    void marcarDevolvido()   { this.disponivel = true; }
}

class Usuario {
    enum Tipo { ALUNO, PROFESSOR, COMUM }
    enum Situacao { REGULAR, IRREGULAR, SUSPENSO }

    private final UUID id;
    private String nome;
    private final Tipo tipo;
    private Situacao situacao = Situacao.REGULAR;

    Usuario(String nome, Tipo tipo) {
        this.id = UUID.randomUUID(); this.nome = nome; this.tipo = tipo;
    }
    UUID id() { return id; }
    Tipo tipo() { return tipo; }
    boolean estaRegular() { return situacao == Situacao.REGULAR; }
}

/** Entidade resultante da operação — o empréstimo em si. */
class Emprestimo {
    private final UUID id;
    private final Isbn isbn;
    private final UUID usuarioId;
    private final LocalDate dataDevolucaoPrevista;
    private boolean devolvido = false;

    Emprestimo(Isbn isbn, UUID usuarioId, LocalDate prevista) {
        this.id = UUID.randomUUID();
        this.isbn = isbn;
        this.usuarioId = usuarioId;
        this.dataDevolucaoPrevista = prevista;
    }
    LocalDate prevista() { return dataDevolucaoPrevista; }
    Isbn isbn() { return isbn; }
}

/**
 * SERVIÇO DE DOMÍNIO:
 * - sem estado (nada de campos privados com "taxaAtual");
 * - nome = verbo do domínio (emprestarLivro);
 * - coordena Livro + Usuario + Emprestimo;
 * - lança exceções semânticas do negócio.
 */
public class ServicoEmprestimo {

    private final int PRAZO_ALUNO     = 14;
    private final int PRAZO_PROFESSOR = 30;
    private final int PRAZO_COMUM     = 7;

    public Emprestimo emprestarLivro(Livro livro, Usuario usuario, LocalDate hoje) {

        // Regra 1: livro disponível
        if (livro == null || !livro.estaDisponivel())
            throw new LivroIndisponivelException(livro == null ? null : livro.isbn());

        // Regra 2: usuário regular
        if (!usuario.estaRegular())
            throw new UsuarioIrregularException(usuario.id());

        // Regra 3: prazo depende do TIPO de usuário
        int dias = switch (usuario.tipo()) {
            case ALUNO     -> PRAZO_ALUNO;
            case PROFESSOR -> PRAZO_PROFESSOR;
            case COMUM     -> PRAZO_COMUM;
        };

        // Efeito: livro sai de circulação + empréstimo registrado
        livro.marcarEmprestado();
        return new Emprestimo(livro.isbn(), usuario.id(), hoje.plusDays(dias));
    }
}

/** Exceções semânticas (não técnicas) — refletem a linguagem ubíqua. */
class LivroIndisponivelException  extends IllegalStateException {
    LivroIndisponivelException(Isbn i) { super("Livro indisponível: " + i); } }
class UsuarioIrregularException   extends IllegalStateException {
    UsuarioIrregularException(UUID u) { super("Usuário em situação irregular: " + u); } }
```

**Regras do slide cobertas:** ① livro só empresta se disponível → `LivroIndisponivelException`; ② usuário regular → `UsuarioIrregularException`; ③ data de devolução depende do tipo → switch por Tipo; ④ exceções semânticas lançadas para tentativas inválidas.

## Atividade — Mais sobre serviços (slide 45)

### 1. ConversorMoeda (com taxas de câmbio)

```java
/** VO: quantia com moeda (só valores, sem ID). */
record Quantia(BigDecimal valor, String moeda) {
    Quantia {
        if (valor == null || valor.signum() < 0)
            throw new IllegalArgumentException("Quantia inválida");
        moeda = moeda.toUpperCase();
    }
}

/**
 * SERVIÇO DE DOMÍNIO: conversão monetária.
 * Stateless — as taxas são recebidas por parâmetro (não armazenadas).
 */
public class ConversorMoeda {

    /** Converte usando a tabela de taxas informada (ex.: origem → destino). */
    public Quantia converter(Quantia origem,
                             String moedaDestino,
                             Map<String, BigDecimal> taxas) {
        if (origem.moeda().equals(moedaDestino)) return origem;

        BigDecimal taxa = taxas.get(origem.moeda() + "->" + moedaDestino);
        if (taxa == null)
            throw new IllegalArgumentException(
                "Sem taxa de câmbio para " + origem.moeda() + " → " + moedaDestino);

        BigDecimal convertido = origem.valor().multiply(taxa)
                         .setScale(2, RoundingMode.HALF_EVEN);   // arredondamento bancário
        return new Quantia(convertido, moedaDestino);
    }

    /** Variação: via moeda de referência (ex.: sempre passa pelo BRL). */
    public Quantia converterVia(Quantia origem, String destino,
                                String referencia, Map<String, BigDecimal> taxas) {
        Quantia emReferencia = converter(origem, referencia, taxas);
        return converter(emReferencia, destino, taxas);
    }
}
```

### 2. AnaliseCredito (histórico de compras, dívidas, salário, valor do empréstimo)

```java
/** VO: resultado da análise. */
record ResultadoCredito(boolean aprovado, String motivo,
                        BigDecimal limiteMaximo) {
    static ResultadoCredito aprovado(String m, BigDecimal l)  { return new ResultadoCredito(true,  m, l); }
    static ResultadoCredito recusado(String m)                { return new ResultadoCredito(false, m, null); }
}

/** Dados de entrada consolidados (VO). */
record PerfilCredito(BigDecimal saldoComprasHistoricas,
                     BigDecimal dividasAtivas,
                     BigDecimal salarioMensal,
                     int mesesDeRelacionamento) { }

/** SERVIÇO DE DOMÍNIO: decisão de crédito — regras de negócio puras. */
public class AnaliseCredito {

    private static final BigDecimal LIMITE_POR_SALARIO     = new BigDecimal("0.30"); // 30% do salário
    private static final BigDecimal COMPROMETIMENTO_MAXIMO = new BigDecimal("0.40"); // dividas <= 40% renda

    public ResultadoCredito avaliar(PerfilCredito p, Quantia valorEmprestimo) {

        // Regra 1: renda precisa existir
        if (p.salarioMensal().signum() <= 0)
            return ResultadoCredito.recusado("Sem renda declarada");

        // Regra 2: histórico de relacionamento mínimo
        if (p.mesesDeRelacionamento() < 6)
            return ResultadoCredito.recusado("Relacionamento menor que 6 meses");

        // Regra 3: dívidas não podem comprometer > 40% da renda
        if (p.dividasAtivas().signum() > 0) {
            BigDecimal comprometimento = p.dividasAtivas()
                .divide(p.salarioMensal(), 2, RoundingMode.HALF_EVEN);
            if (comprometimento.compareTo(COMPROMETIMENTO_MAXIMO) > 0)
                return ResultadoCredito.recusado(
                    "Dívidas comprometem " + comprometimento.multiply(BigDecimal.valueOf(100)) + "% da renda");
        }

        // Regra 4: parcela do empréstimo <= 30% do salário (simplis.: 12x)
        BigDecimal parcela = valorEmprestimo.valor()
                             .divide(BigDecimal.valueOf(12), 2, RoundingMode.HALF_EVEN);
        BigDecimal maxParcela = p.salarioMensal().multiply(LIMITE_POR_SALARIO);
        if (parcela.compareTo(maxParcela) > 0)
            return ResultadoCredito.recusado(
                "Parcela de " + parcela + " excede limite de " + maxParcela);

        // Regra 5 (positivo): histórico de compras pesa no limite
        BigDecimal limite = p.salarioMensal().multiply(BigDecimal.valueOf(6))
                            .add(p.saldoComprasHistoricas().multiply(new BigDecimal("0.10")));

        return ResultadoCredito.aprovado(
            "Perfil dentro dos limites; limite pré-aprovado calculado", limite);
    }
}
```

**Observação de design:** nenhuma taxa/luz armazenada em campos — tudo por parâmetros **(stateless)**; decisões retornam VO `ResultadoCredito`; exceções não são usadas para recusas de **regra de negócio** (recusa é resultado esperado, não erro técnico).

---

# PARTE 2 — EVENTOS

## Atividade — Implementando um Evento (slide 78)

### 1. `ReservaConfirmada` (hotel) + 2. Agregado com confirmação que dispara o evento

```java
/** Interface mínima de evento (padrão do próprio slide 64 da aula). */
public interface DomainEvent { LocalDateTime ocorridoEm(); }

/** Evento imutável: registro de fato passado, com contexto rico. */
public record ReservaConfirmada(
        UUID reservaId,
        UUID clienteId,
        LocalDate entrada,
        LocalDate saida,
        BigDecimal custoTotal,
        LocalDateTime ocorridoEm
) implements DomainEvent { }

/**
 * AGREGADO da Reserva — Raiz com confirmação que publica o evento.
 * (Colecionar eventos = padrão do slide: this.eventos.add(...) na Raiz.)
 */
public class Reserva {

    private final UUID id;
    private final UUID clienteId;
    private final LocalDate entrada, saida;
    private final BigDecimal custoDiaria;
    private boolean confirmada = false;
    private final List<DomainEvent> eventos = new ArrayList<>();

    public Reserva(UUID clienteId, LocalDate entrada, LocalDate saida, BigDecimal custoDiaria) {
        if (!saida.isAfter(entrada))
            throw new IllegalArgumentException("Saída deve ser após entrada");
        this.id = UUID.randomUUID();
        this.clienteId = clienteId;
        this.entrada = entrada;
        this.saida = saida;
        this.custoDiaria = custoDiaria;
    }

    public ReservaConfirmada confirmar() {
        if (confirmada) throw new IllegalStateException("Reserva já confirmada");
        confirmada = true;

        ReservaConfirmada ev = new ReservaConfirmada(
                id, clienteId, entrada, saida,
                custoDiaria.multiply(BigDecimal.valueOf(
                        ChronoUnit.DAYS.between(entrada, saida))),
                LocalDateTime.now());
        eventos.add(ev);                       // coletado na transação; publicado pelo bus depois
        return ev;
    }

    public List<DomainEvent> eventosPendentes() { return List.copyOf(eventos); }
    public UUID id() { return id; }
    public boolean confirmada() { return confirmada; }
}
```

**Regras do padrão respeitadas:** imutável (record); nome em **particípio** (ReservaConfirmad**a** — fato passado); o **quê** (confirmação), o **quando** (timestamp), dados contextuais (datas, custo total); disparo coletado no agregado e publicado via EventBus depois.

## Atividade — Mais sobre Evento (slides 85–87)

### `EstoqueAbaixoDoMinimo` — dados + regra de disparo

```java
public record EstoqueAbaixoDoMinimo(
        UUID produtoId,
        int quantidadeAtual,
        int quantidadeMinima,
        LocalDateTime ocorridoEm
) implements DomainEvent {

    public EstoqueAbaixoDoMinimo {              // validação: só faz existir se a regra vale
        if (quantidadeAtual >= quantidadeMinima)
            throw new IllegalArgumentException(
                "Evento só pode existir se quantidadeAtual < quantidadeMinima");
        if (quantidadeMinima < 0)
            throw new IllegalArgumentException("Quantidade mínima inválida");
    }
}

/** Agregado Estoque — raiz que decide QUANDO o evento acontece. */
public class Estoque {

    private final UUID produtoId;
    private int quantidadeAtual;
    private final int quantidadeMinima;
    private final List<DomainEvent> eventos = new ArrayList<>();

    public Estoque(UUID produtoId, int inicial, int minima) {
        if (minima < 0) throw new IllegalArgumentException("Mínimo inválido");
        if (inicial < 0) throw new IllegalArgumentException("Quantidade inicial inválida");
        this.produtoId = produtoId;
        this.quantidadeAtual = inicial;
        this.quantidadeMinima = minima;
    }

    /** Baixa de estoque com verificação da regra de disparo. */
    public List<DomainEvent> darBaixa(int quantidade) {
        if (quantidade <= 0)
            throw new IllegalArgumentException("Baixa deve ser positiva");
        if (quantidadeAtual - quantidade < 0)
            throw new IllegalStateException("Estoque insuficiente");

        quantidadeAtual -= quantidade;

        // ★ REGRA: disparar APENAS quando quantidadeAtual < quantidadeMinima
        if (quantidadeAtual < quantidadeMinima) {
            eventos.add(new EstoqueAbaixoDoMinimo(
                produtoId, quantidadeAtual, quantidadeMinima, LocalDateTime.now()));
        }
        return eventosPendentes();
    }

    public void reposicao(int quantidade) {
        if (quantidade <= 0) throw new IllegalArgumentException("Reposição positiva");
        quantidadeAtual += quantidade;
    }

    public List<DomainEvent> eventosPendentes() { return List.copyOf(eventos); }
}
```

**Ponto de design a destacar:** a validação da regra está em **dois lugares** — na raiz (só cria o evento se a condição vale) e no construtor do record (impossível criar evento "mentiroso"). Defesa em profundidade do fato.

---

# PARTE 3 — FÁBRICAS

## Atividade — Implementando uma Fábrica (slide 119)

### Folha de pagamento (RH): funcionário + horas trabalhadas → salário base, horas extras, impostos

```java
/** VO: item de rubrica da folha. */
record Rubrica(String descricao, BigDecimal valor) {
    Rubrica {
        if (valor == null || valor.signum() < 0)
            throw new IllegalArgumentException("Rubrica inválida");
    }
}

/** Agregado resultante: a Folha de Pagamento. */
public class FolhaPagamento {

    private final UUID id;
    private final UUID funcionarioId;
    private final UUID competencia;                 // ano-mês
    private final List<Rubrica> rubricas = new ArrayList<>();
    private final BigDecimal totalLiquido;

    FolhaPagamento(UUID funcionarioId, UUID competencia,
                   List<Rubrica> rubricas) {
        if (rubricas.isEmpty())
            throw new IllegalArgumentException("Folha sem rubricas");
        this.id = UUID.randomUUID();
        this.funcionarioId = funcionarioId;
        this.competencia = competencia;
        this.rubricas.addAll(rubricas);
        this.totalLiquido = rubricas.stream()
            .map(Rubrica::valor).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    BigDecimal totalLiquido() { return totalLiquido; }
}

/**
 * FÁBRICA: encapsula CRIAÇÃO COMPLEXA da folha —
 * cálculos de horas extras, encargos e impostos ficam centralizados aqui;
 * a Folha NASCE VALIDA (invariante: rubricas completas e totais conferidos).
 */
public class FolhaPagamentoFabrica {

    private static final BigDecimal JORNADA_MENSAL = new BigDecimal("220");      // horas
    private static final BigDecimal ADICIONAL_EXTRA = new BigDecimal("1.50");    // 50%
    private static final BigDecimal ALIQUOTA_INSS   = new BigDecimal("0.11");
    private static final BigDecimal ALIQUOTA_IRRF   = new BigDecimal("0.15");
    private static final BigDecimal TETO_INSS       = new BigDecimal("8000");

    public FolhaPagamento gerar(UUID funcionarioId,
                                BigDecimal salarioBase,
                                int horasExtras,
                                YearMonth competencia) {

        if (salarioBase.signum() <= 0)
            throw new IllegalArgumentException("Salário base inválido");
        if (horasExtras < 0 || horasExtras > 80)
            throw new IllegalArgumentException("Horas extras implausíveis");

        // 1. valor da hora + horas extras com adicional
        BigDecimal valorHora = salarioBase.divide(JORNADA_MENSAL, 2, RoundingMode.HALF_EVEN);
        BigDecimal extras    = valorHora.multiply(ADICIONAL_EXTRA)
                                       .multiply(BigDecimal.valueOf(horasExtras))
                                       .setScale(2, RoundingMode.HALF_EVEN);
        BigDecimal bruto     = salarioBase.add(extras);

        // 2. descontos (INSS com teto; IRRF sobre base corrigida)
        BigDecimal inss = bruto.min(TETO_INSS).multiply(ALIQUOTA_INSS)
                          .setScale(2, RoundingMode.HALF_EVEN);
        BigDecimal baseIrrf = bruto.subtract(inss);
        BigDecimal irrf = baseIrrf.max(BigDecimal.ZERO).multiply(ALIQUOTA_IRRF)
                          .setScale(2, RoundingMode.HALF_EVEN);

        // 3. montagem das rubricas — quem usa a fábrica NÃO monta isso à mão
        List<Rubrica> rubricas = new ArrayList<>(List.of(
            new Rubrica("Salário base", salarioBase),
            new Rubrica("Horas extras (" + horasExtras + "h)", extras),
            new Rubrica("INSS (-)", inss.negate()),
            new Rubrica("IRRF (-)", irrf.negate())
        ));

        // folha nasce completa e consistente — único ponto de criação
        return new FolhaPagamento(funcionarioId, UUID.nameUUIDFromBytes(
                competencia.toString().getBytes()), rubricas);
    }
}
```

**Regras do padrão respeitadas:** oculta complexidade (cálculos de encargos); garante invariantes (folha sem rubricas é impossível — objeto nasce completo); linguagem ubíqua (`FolhaPagamentoFabrica.gerar(...)`, parametrizada por funcionário e horas — exatamente como o slide pede).

## Atividade — Mais sobre Fábricas (slide 126)

### NotaFiscalFabrica — itens não podem ser vazios; impostos calculados automaticamente

```java
/** Aggregado Nota Fiscal. */
public class NotaFiscal {
    private final UUID id;
    private final List<ItemNf> itens;
    private final BigDecimal totalProdutos;
    private final BigDecimal impostos;
    private final BigDecimal total;

    NotaFiscal(List<ItemNf> itens) {
        this.id = UUID.randomUUID();
        this.itens = List.copyOf(itens);             // imutável
        this.totalProdutos = itens.stream()
            .map(i -> i.precoUnitario.multiply(BigDecimal.valueOf(i.quantidade)))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        this.impostos = totalProdutos.multiply(new BigDecimal("0.18"));  // ex.: 18%
        this.total = totalProdutos.add(impostos);
    }
    BigDecimal total() { return total; }
}

record ItemNf(String descricao, BigDecimal precoUnitario, int quantidade) {
    ItemNf {
        if (quantidade <= 0) throw new IllegalArgumentException("Quantidade > 0");
        if (precoUnitario.signum() < 0) throw new IllegalArgumentException("Preço inválido");
    }
}

public class NotaFiscalFabrica {

    /** Criação validada — itens vazios são rejeitados AQUI, na nascença. */
    public NotaFiscal emitir(List<ItemNf> itens) {
        if (itens == null || itens.isEmpty())
            throw new IllegalArgumentException("Nota fiscal sem itens é inválida");
        if (itens.stream().anyMatch(Objects::isNull))
            throw new IllegalArgumentException("Itens nulos não permitidos");
        return new NotaFiscal(itens);              // NF nasce com impostos calculados
    }
}
```

---

# PARTE 4 — REPOSITÓRIOS

## Atividade — Implementando um Repositório (slide 153)

### ContaBancariaRepositorio + implementação Hibernate (destaque: busca por contas com saldo negativo)

**1. Interface no DOMÍNIO (linguagem ubíqua — "buscar", não "select"):**

```java
public interface ContaBancariaRepositorio {

    void salvar(ContaBancaria conta);

    Optional<ContaBancaria> buscarPorNumero(String numeroConta);

    /** Consulta semântica pedida no slide — nome reflete o NEGÓCIO. */
    List<ContaBancaria> buscarComSaldoNegativo();
}
```

**2. Implementação na INFRAESTRUTURA (Hibernate/JPA — anotações só aqui):**

```java
/** Mapeamento JPA — a persistência precisa de dados, não o domínio. */
@Entity
@Table(name = "contas_bancarias")
class ContaBancariaJpa {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    UUID id;
    String numeroConta;
    BigDecimal saldo;
}

/* Conversão domínio ↔ JPA (o domínio não conhece a Jpa entity). */
class ContaBancariaMapper {
    static ContaBancariaJpa paraJpa(ContaBancaria c) {
        ContaBancariaJpa j = new ContaBancariaJpa();
        j.numeroConta = c.numero();
        j.saldo = c.saldo();
        return j;
    }
}

/**
 * Infraestrutura: TODA anotação técnica fica aqui (@Repository, @EntityManager).
 * O domínio só vê a interface.
 */
@Repository
public class ContaBancariaRepositorioHibernate
        implements ContaBancariaRepositorio {

    @PersistenceContext
    private EntityManager em;

    @Override
    public void salvar(ContaBancaria conta) {
        em.merge(ContaBancariaMapper.paraJpa(conta));
    }

    @Override
    public Optional<ContaBancaria> buscarPorNumero(String numeroConta) {
        ContaBancariaJpa j = em.createQuery(
                "SELECT c FROM ContaBancariaJpa c WHERE c.numeroConta = :n",
                ContaBancariaJpa.class)
            .setParameter("n", numeroConta)
            .getResultStream().findFirst().orElse(null);
        return Optional.ofNullable(j).map(this::paraDominio);
    }

    /** ★ Busca pedida: saldo NEGATIVO — com @NamedQuery declarativa. */
    @SuppressWarnings("unchecked")
    @Override
    public List<ContaBancaria> buscarComSaldoNegativo() {
        List<ContaBancariaJpa> js = em.createNamedQuery(
                "ContaBancaria.comSaldoNegativo", ContaBancariaJpa.class)
            .getResultList();
        return js.stream().map(this::paraDominio).toList();
    }

    private ContaBancaria paraDominio(ContaBancariaJpa j) {
        // reconstrói a entidade de domínio (comportamento incluído)
        return ContaBancaria.reconstruir(j.id, j.numeroConta, j.saldo);
    }
}
```

```xml
<!-- META-INF/orm.xml (NamedQuery referenciada acima) -->
<named-query name="ContaBancaria.comSaldoNegativo">
    <query>
        SELECT c FROM ContaBancariaJpa c
        WHERE c.saldo &lt; 0
        ORDER BY c.saldo ASC
    </query>
</named-query>
```

**Nota honesta de design:** para "saldo negativo" **existir** no domínio, a invariante da aula 6.1 ("saldo nunca negativo") precisa de exceção — tipicamente em contas com cheque-especial/limite. A busca modela o **caso de uso de cobrança** (contas a regularizar). Se o sistema não tivesse limite, a busca nunca retornaria nada e seria um indício de requisito mal levantado — vale mencionar na entrega, é o tipo de observação que o valoriza.

## Atividade — Mais sobre Repositório (slides 159–160)

### ProdutoRepositorio — 1 interface + 2 implementações (Hibernate e arquivo serializado)

**Interface única (no domínio):**

```java
public interface ProdutoRepositorio {
    void salvar(Produto produto);
    Optional<Produto> buscarPorId(UUID id);
    /** Método pedido no slide. */
    List<Produto> buscarPorFaixaDePreco(BigDecimal min, BigDecimal max);
}
```

**Implementação 1 — Hibernate com @NamedQuery:**

```java
@Entity
@Table(name = "produtos")
class ProdutoJpa {
    @Id UUID id;
    String nome;
    BigDecimal preco;
}

@Repository
public class ProdutoRepositorioHibernate implements ProdutoRepositorio {

    @PersistenceContext private EntityManager em;

    @Override
    public void salvar(Produto p) {
        ProdutoJpa j = new ProdutoJpa();
        j.id = p.id(); j.nome = p.nome(); j.preco = p.preco();
        em.merge(j);
    }

    @Override
    public Optional<Produto> buscarPorId(UUID id) {
        return Optional.ofNullable(em.find(ProdutoJpa.class, id))
                       .map(this::paraDominio);
    }

    @SuppressWarnings("unchecked")
    @Override
    public List<Produto> buscarPorFaixaDePreco(BigDecimal min, BigDecimal max) {
        List<ProdutoJpa> js = em.createNamedQuery(
                "Produto.porFaixaDePreco", ProdutoJpa.class)
            .setParameter("min", min)
            .setParameter("max", max)
            .getResultList();
        return js.stream().map(this::paraDominio).toList();
    }

    private Produto paraDominio(ProdutoJpa j) {
        return Produto.reconstruir(j.id, j.nome, j.preco);
    }
}
```

```xml
<named-query name="Produto.porFaixaDePreco">
    <query>
        SELECT p FROM ProdutoJpa p
        WHERE p.preco BETWEEN :min AND :max
        ORDER BY p.preco ASC
    </query>
</named-query>
```

**Implementação 2 — arquivo com objetos serializados (a mesma interface!)**

```java
public class ProdutoRepositorioArquivo implements ProdutoRepositorio {

    private final Path arquivo;
    private final Map<UUID, Produto> cache = new HashMap<>();

    public ProdutoRepositorioArquivo(Path arquivo) throws IOException {
        this.arquivo = arquivo;
        if (Files.exists(arquivo) && Files.size(arquivo) > 0) {
            try (ObjectInputStream in = new ObjectInputStream(
                    new FileInputStream(arquivo.toFile()))) {
                cache.putAll((Map<UUID, Produto>) in.readObject());
            } catch (ClassNotFoundException e) {
                throw new IOException("Formato de arquivo incompatível", e);
            }
        }
    }

    @Override
    public synchronized void salvar(Produto produto) {
        cache.put(produto.id(), produto);
        persiste();
    }

    @Override
    public Optional<Produto> buscarPorId(UUID id) {
        return Optional.ofNullable(cache.get(id));
    }

    @Override
    public List<Produto> buscarPorFaixaDePreco(BigDecimal min, BigDecimal max) {
        return cache.values().stream()
            .filter(p -> p.preco().compareTo(min) >= 0
                      && p.preco().compareTo(max) <= 0)
            .sorted(Comparator.comparing(Produto::preco))
            .toList();
    }

    private void persiste() {
        try (ObjectOutputStream out = new ObjectOutputStream(
                new FileOutputStream(arquivo.toFile()))) {
            out.writeObject(cache);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

**Moral do exercício (é o ponto que o slide quer):** o **domínio é o mesmo** — apenas a implementação muda. Trocar Hibernate por arquivo/Nuvem/NoSQL não toca em `Produto` nem no serviço que usa o repositório. O repositório entrega o benefício 2 da aula: "**migrar de Hibernate para JDBC puro ou NoSQL sem impactar o domínio**".

---

# Respostas dos QUIZES inline (6.2)

| Quiz (slide) | Alternativa correta | Justificativa |
|---|---|---|
| **Serviço:** alterar senha × converter moedas — qual precisa de Serviço? | **Conversão de moedas** | Conversão depende de taxas externas e cruza objetos/moedas (operação "sem dono", coordena) — serviço. Alterar senha é comportamento do próprio Usuario (`usuario.alterarSenha(...)`); não o tire da entidade |
| **Evento:** CalcularFrete × FreteCalculado — qual é Evento válido? | **FreteCalculado** | Evento = fato **passado**, nome em **particípio** e imutável; `CalcularFrete` é comando/método (intenção) |
| **Fábrica:** Empregado(nome, sobrenome, dataNasc) × Contrato(Cliente+Termos+Assinaturas) — qual justifica Fábrica? | **Contrato** | Criação **complexa** (múltiplos objetos + regras de assinatura + invariantes) → Fábrica; criar Empregado com 3 campos é construtor simples (fábrica seria overengineering) |
| **Repositório:** PedidoRepositorio.findByStatus() × ClienteDAO.insert() — qual viola? | **ClienteDAO.insert()** | `DAO.insert()` expõe verbos técnicos de infraestrutura (quebra a "ilusão de coleção" e a LU); Repositório usa linguagem de negócio (buscarPorStatus **é** consulta semântica válida) |

## Referências (para citar)
- EVANS, E. *Domain-Driven Design*, caps. 5–7 (slides 159–160);
- VERNON, V. *DDD Destilado*, caps. 5–6;
- KHONONOV, V. *Aprenda DDD*, caps. 5–7 (implementando lógica simples/complexa, modelando a dimensão do tempo).