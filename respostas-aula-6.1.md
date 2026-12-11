# Aula 6.1 — Design Tático: Objetos de Valor, Entidades e Agregados
## Respostas às Atividades e Exercícios do Slide

**Disciplina:** Modelagem de Domínio (FACOM33505) — UFU, 2026/2 — prof. Victor Sobreira
**Linguagem:** Java (slides usam Java — classes, `record`); exercícios reproduzidos e resolvidos.

---

# PARTE 1 — Objetos de Valor (VO)

## Atividade — Implementando um Value Object (slide 48)

### 1. CPF como VO, estrutura clássica de classes Java
Requisitos: atributos imutáveis após a criação; exatamente 11 dígitos.

```java
public final class Cpf {                       // final = não herdável

    private final String numero;               // final = imutável!

    private Cpf(String numero) {               // construtor PRIVADO: só a fábrica cria
        this.numero = numero;
    }

    // Fábrica estática = único ponto de criação (garante objeto sempre válido)
    public static Cpf of(String numero) {
        String limpo = numero == null ? "" : numero.replaceAll("\\D", "");
        if (!limpo.matches("\\d{11}"))
            throw new IllegalArgumentException("CPF deve ter exatamente 11 dígitos: " + numero);
        if (!digitosVerificadoresValidos(limpo))
            throw new IllegalArgumentException("Dígitos verificadores inválidos: " + numero);
        return new Cpf(limpo);
    }

    private static boolean digitosVerificadoresValidos(String c) {
        // cálculo módulo-11 dos DVs (padrão CPF)
        int d1 = dv(c.substring(0, 9), 10);
        int d2 = dv(c.substring(0, 10), 11);
        return d1 == (c.charAt(9) - '0') && d2 == (c.charAt(10) - '0');
    }

    private static int dv(String base, int pesoInicial) {
        int soma = 0;
        for (int i = 0; i < base.length(); i++)
            soma += (base.charAt(i) - '0') * (pesoInicial - i);
        int r = soma % 11;
        return r < 2 ? 0 : 11 - r;
    }

    public String numero() { return numero; }  // sem set — imutável

    // Igualdade ESTRUTURAL: VO compara por ATRIBUTOS
    @Override
    public boolean equals(Object o) {
        return o instanceof Cpf c && this.numero.equals(c.numero);
    }
    @Override
    public int hashCode() { return numero.hashCode(); }

    @Override
    public String toString() { return numero; }
}
```

**Regras do padrão respeitadas (guia de correção):**
- `final` na classe e nos atributos → imutabilidade;
- construtor privado + criação **validada** → "objetos nascem válidos" (invariante desde o nascimento);
- `equals`/`hashCode` **por atributos** (igualdade estrutural — é o que define o VO);
- sem setter; sem ID.

### 2. Refazendo com `record` (Java 16+)

```java
public record Cpf(String numero) {

    // Compact constructor — validação na "nascença"
    public Cpf {
        String limpo = numero == null ? "" : numero.replaceAll("\\D", "");
        if (!limpo.matches("\\d{11}"))
            throw new IllegalArgumentException("CPF deve ter 11 dígitos");
        numero = limpo;                          // normaliza (guarda o limpo)
    }

    // equals/hashCode/toString: GERADOS AUTOMATICAMENTE
    // pelo record com igualdade ESTRUTURAL por components — exatamente o VO!
}
```

**Comentário didático:** o `record` é o recurso da linguagem **feito para VOs** — imutável por padrão, `equals/hashCode` estruturais automáticos, compact constructor para validação. O slide da aula 6.1 usa exatamente isso no exemplo `Dinheiro`.

## Atividade — Mais sobre Objetos de Valor (slides 51–52)

### 1. CoordenadaGPS (com `distanceTo`)

```java
public record CoordenadaGPS(double latitude, double longitude) {

    public CoordenadaGPS {
        if (latitude < -90 || latitude > 90)
            throw new IllegalArgumentException("Latitude entre -90 e +90: " + latitude);
        if (longitude < -180 || longitude > 180)   // slide pede 0–180; cobrimos os 180° full range
            throw new IllegalArgumentException("Longitude entre -180 e +180: " + longitude);
    }

    /** Distância (km) pela fórmula de Haversine — imutável: retorna nova informação, não muda estado. */
    public double distanceTo(CoordenadaGPS outra) {
        final double R = 6371.0;                   // raio médio da Terra km
        double dLat = Math.toRadians(outra.latitude - this.latitude);
        double dLon = Math.toRadians(outra.longitude - this.longitude);
        double a = Math.pow(Math.sin(dLat / 2), 2)
                 + Math.cos(Math.toRadians(this.latitude))
                 * Math.cos(Math.toRadians(outra.latitude))
                 * Math.pow(Math.sin(dLon / 2), 2);
        return 2 * R * Math.asin(Math.sqrt(a));
    }
}
```

### 2. Senha (mínimo 8 chars, guarda só o hash)

```java
public record Senha(String hash) {

    private static final int CUSTO_BCRYPT = 12;

    /** Única forma de criar: a partir da senha em claro, já hasheado. */
    public static Senha criar(String senhaEmClaro) {
        if (senhaEmClaro == null || senhaEmClaro.length() < 8)
            throw new IllegalArgumentException("Senha mínima de 8 caracteres");
        return new Senha(BCrypt.hashpw(senhaEmClaro, BCrypt.gensalt(CUSTO_BCRYPT)));
    }

    /** Confirmação: compara hash com hash. */
    public boolean confere(String tentativa) {
        return BCrypt.checkpw(tentativa, this.hash);
    }

    /** Construtor privado de record — bloqueia criar Senha("<hash qualquer>") por fora. */
    public Senha {                            // compact: valida de novo por segurança
        if (hash == null || hash.isBlank())
            throw new IllegalArgumentException("Hash obrigatório");
    }
}
```

**Insight didático:** a senha-em-claro **nunca vira atributo** — o VO carrega apenas o hash. Imutabilidade aqui é requisito de segurança, não só de design.

### 3. Email (formato `usuario@dominio`, caracteres restritos)

```java
public record Email(String endereco) {

    private static final Pattern PADRAO = Pattern.compile(
        "^[A-Za-z0-9._]+@[A-Za-z0-9._]+$"      // usuário e domínio com letras, números, ponto e sublinhado
    );

    public Email {
        if (endereco == null || !PADRAO.matcher(endereco).matches())
            throw new IllegalArgumentException("E-mail inválido: " + endereco);
        endereco = endereco.toLowerCase();      // normalização (e-mail não diferencia caixa)
    }

    public String usuario() {
        return endereco.substring(0, endereco.indexOf('@'));
    }
    public String dominio() {
        return endereco.substring(endereco.indexOf('@') + 1);
    }
}
```

### 4. Temperatura (zero absoluto + conversão)

```java
public record Temperatura(double celsius) {

    public static final double ZERO_ABSOLUTO = -273.15;

    public Temperatura {
        if (celsius < ZERO_ABSOLUTO)
            throw new IllegalArgumentException(
                "Abaixo do zero absoluto (" + ZERO_ABSOLUTO + " °C): " + celsius);
    }

    public double toFahrenheit() {
        return celsius * 9.0 / 5.0 + 32.0;
    }

    public static Temperatura deFahrenheit(double f) {
        return new Temperatura((f - 32.0) * 5.0 / 9.0);
    }
}
```

---

# PARTE 2 — EntIDADES

## Atividade — Implementando uma Entidade (slide 86)

### Livro p/ biblioteca — ID = ISBN validado no construtor; citação ABNT

```java
public class Livro {

    private final String isbn;                 // IDENTIDADE — imutável!
    private String titulo;                     // atributos mutáveis...
    private String autorPrincipal;
    private int anoPublicacao;
    private String editora;
    private boolean disponivel = true;

    public Livro(String isbn, String titulo, String autorPrincipal,
                 int anoPublicacao, String editora) {
        if (!isIsbnValido(isbn))               // invariante: ISBN-13 válido
            throw new IllegalArgumentException("ISBN inválido: " + isbn);
        this.isbn = normalizaIsbn(isbn);
        this.titulo = requireNonBlank(titulo);
        this.autorPrincipal = requireNonBlank(autorPrincipal);
        this.anoPublicacao = anoPublicacao;    // (poderia validar faixa)
        this.editora = requireNonBlank(editora);
    }

    // ===== comportamento (não classe anêmica!) =====

    /** Citação padrão ABNT NBR 6023: SOBRENOME, Nome. Título. ed. Editora, ano. ISBN. */
    public String citacaoAbnt() {
        String sobrenome = sobrenome(autorPrincipal);
        String nome      = primarios(autorPrincipal);
        return String.format("%s, %s. %s. %s, %d. ISBN %s.",
                sobrenome.toUpperCase(), nome, titulo, editora, anoPublicacao, isbn);
    }

    public void emprestar() {
        if (!disponivel) throw new IllegalStateException("Livro já emprestado");
        this.disponivel = false;
    }

    public void devolver() {
        if (disponivel) throw new IllegalStateException("Livro já está disponível");
        this.disponivel = true;
    }

    // ===== igualdade ENTIDADE: SOMENTE pela identidade (ISBN) =====
    @Override
    public boolean equals(Object o) {
        return o instanceof Livro l && this.isbn.equals(l.isbn);
    }
    @Override
    public int hashCode() { return isbn.hashCode(); }

    // ===== helpers =====
    private static boolean isIsbnValido(String isbn) {
        String s = isbn == null ? "" : isbn.replaceAll("[-\\s]", "");
        if (!(s.matches("\\d{10}") || s.matches("\\d{13}"))) return false;
        String d = s.matches("\\d{10}")
                 ? String.valueOf(dvIsbn10(s)) : String.valueOf(dvIsbn13(s));
        return s.endsWith(d);
    }
    private static int dvIsbn10(String s) {
        int soma = 0;
        for (int i = 0; i < 9; i++) soma += (s.charAt(i)-'0') * (10 - i);
        int r = (11 - soma % 11) % 11;
        return r == 10 ? s.toUpperCase().charAt(9) : r + '0';
    }
    private static int dvIsbn13(String s) {
        int soma = 0;
        for (int i = 0; i < 12; i++)
            soma += (s.charAt(i)-'0') * (i % 2 == 0 ? 1 : 3);
        return (10 - soma % 10) % 10;
    }
    private static String normalizaIsbn(String i) { return i.replaceAll("[-\\s]", ""); }
    private static String requireNonBlank(String s) {
        if (s == null || s.isBlank()) throw new IllegalArgumentException("Texto obrigatório");
        return s.trim();
    }
    private static String sobrenome(String nomeCompleto) {
        String[] p = nomeCompleto.trim().split("\\s+");
        return p[p.length - 1];
    }
    private static String primarios(String nomeCompleto) {
        String[] p = nomeCompleto.trim().split("\\s+");
        return String.join(" ", java.util.Arrays.copyOfRange(p, 0, p.length - 1));
    }

    // getters mutáveis conforme necessidade (ex.: ajuste de título)
    public String isbn() { return isbn; }
    public boolean disponivel() { return disponivel; }
}
```

**Pontos a citar na correção:**
- ID (ISBN) **imutável** e validado **no construtor** (exceção se inválido);
- atributos mutáveis, identidade nunca muda;
- `equals/hashCode` **só pela identidade** — dois Livros com mesmo ISBN são o mesmo livro (comparado por atributos viraria VO);
- comportamento de negócio (citacaoAbnt, emprestar, devolver) → **não é classe anêmica**.

## Atividade — Mais sobre Entidades (slides 93–97)

### 1. ReservaHotel (UUID; não cancela após check-in)

```java
public class ReservaHotel {

    public enum Estado { CRIADA, CONFIRMADA, CHECKIN_REALIZADO, CANCELADA }

    private final UUID id;                     // identidade
    private String cliente;
    private LocalDate entrada, saida;
    private Estado estado = Estado.CRIADA;

    public ReservaHotel(String cliente, LocalDate entrada, LocalDate saida) {
        if (entrada == null || saida == null || !saida.isAfter(entrada))
            throw new IllegalArgumentException("Datas incoerentes");
        if (LocalDate.now().isAfter(entrada))
            throw new IllegalArgumentException("Reserva deve ser futura");
        this.id = UUID.randomUUID();
        this.cliente = cliente;
        this.entrada = entrada;
        this.saida = saida;
    }

    public UUID id() { return id; }
    public Estado estado() { return estado; }

    public void realizarCheckIn() {
        if (estado != Estado.CONFIRMADA)
            throw new IllegalStateException("Check-in exige reserva confirmada");
        estado = Estado.CHECKIN_REALIZADO;
    }

    /** Regra: NÃO pode cancelar após check-in. */
    public void cancelar() {
        if (estado == Estado.CHECKIN_REALIZADO)
            throw new IllegalStateException("Reserva não pode ser cancelada após check-in");
        if (estado == Estado.CANCELADA)
            throw new IllegalStateException("Reserva já cancelada");
        estado = Estado.CANCELADA;
    }
}
```

### 2. Análise ISBN × ISSN × DOI p/ entidades de publicações

| Código | identifica o quê | Propriedades como identificador de Entidade |
|---|---|---|
| **ISBN** (International Standard Book Number) | **Edições/livros** — cada formato/edição tem um ISBN próprio | ✓ único, público, checksum (validável no construtor — ver ex. acima); mutação de conteúdo → *novo* ISBN (nova edição) — ou seja, a IDENTIDADE está na **edição**, não no título. Entidade natural: `Livro` |
| **ISSN** (International Standard Serial Number) | **Publicações seriadas/periódicas** (revistas, jornais, anais contínuos) — identifica o *título* da série, não o número/fascículo | ✓ único e permanente (8 dígitos + checksum); o ISSN **não muda** com volumes → bom identificador persistente da Entidade `Periodico`; os fascículos seriam entidades filhas (identity por ISSN+ano/volume) ou VOs |
| **DOI** (Digital Object Identifier) | **Qualquer objeto digital acadêmico** — artigo, capítulo, dataset — e sua **localização resolvível** (handle → URL) | ✓ único, estável para sempre ("persistente mesmo mudando a URL"); string com formato fixo (`10.xxx/suffix`) e checksum interno do sufixo em alguns registros; Entidade natural: `Artigo` (DOI = chave), com metadados mutáveis (título/autoria podem corrigir-se sem mudar a identidade) |

**Exemplos práticos de implementação:**
- `record Isbn(String codigo)` como **VO de identidade** usado dentro da Entidade `Livro` (a entidade compara por `isbn`, o código é VO com validação própria);
- `Entidade Periodico { private final Issn issn; ... getFasciculos() }` — ISSN no nível da série;
- `Entidade Artigo { private final Doi doi; private String titulo; private List<Autor> autores; }` — DOI identidade; metadados corrigíveis;
- Repositórios semânticos: `artigoRepo.buscarPorDoi(doi)`, `periodicoRepo.buscarPorIssn(issn)`, `livroRepo.buscarPorIsbn(isbn, edicao?)`.

---

# PARTE 3 — AGREGADOS

## Atividade — Implementando um Agregado (slide 140)

### Reserva de passagens (elementos: Reserva, Voo, Passageiro) + invariante "só confirma se o voo não estiver lotado"

```java
/** Objeto de valor: código do voo. */
record CodigoVoo(String valor) {
    CodigoVoo {
        if (valor == null || !valor.matches("[A-Z]{2}\\d{3,4}"))
            throw new IllegalArgumentException("Código de voo inválido");
    }
}

/** Entidade interna do agregado (sem repositório próprio!). */
class Voo {
    private final CodigoVoo codigo;
    private final int capacidade;
    private int reservados = 0;

    Voo(CodigoVoo codigo, int capacidade) {
        this.codigo = codigo; this.capacidade = capacidade;
    }
    boolean possuiVagas()      { return reservados < capacidade; }
    void registrarReservado()  { reservados++; }
    void liberarVaga()         { reservados--; }
}

/** Value Object: passageiro (sem ciclo de vida próprio dentro da reserva). */
record Passageiro(String nome, String documento) {
    Passageiro {
        if (nome == null || nome.isBlank()) throw new IllegalArgumentException("Nome obrigatório");
        if (documento == null || documento.isBlank()) throw new IllegalArgumentException("Documento obrigatório");
    }
}

/** AGREGADO: a Raiz é Reserva. */
public class Reserva {

    private final UUID id;                     // Raiz tem a identidade do agregado
    private final Voo voo;                     // entidade interna
    private final Passageiro passageiro;       // VO
    private boolean confirmada = false;
    private boolean cancelada = false;

    public Reserva(Voo voo, Passageiro passageiro) {
        this.id = UUID.randomUUID();
        this.voo = voo;
        this.passageiro = passageiro;
    }

    /** MÉTODO DA RAIZ que garante a invariante. */
    public void confirmar() {
        if (cancelada) throw new IllegalStateException("Reserva cancelada");
        if (confirmada) throw new IllegalStateException("Reserva já confirmada");
        if (!voo.possuiVagas())                // ★ INVariante: voo não pode estar lotado
            throw new IllegalStateException(
                "Voo " + voo.codigo().valor() + " está lotado");
        voo.registrarReservado();              // efeito colateral controlado pela raiz
        confirmada = true;
    }

    public void cancelar() {
        if (confirmada && !cancelada) voo.liberarVaga();   // devolve a vaga — transação atômica
        cancelada = true; confirmada = false;
    }

    public UUID id() { return id; }
    public boolean confirmada() { return confirmada; }
}
```

**Mapeamento da teoria (guia de correção):**
- **Raiz:** `Reserva` (único ponto de acesso; método de confirmação é dela);
- **Entidade interna:** `Voo` (não tem repositório próprio; vive no agregado);
- **VO:** `CodigoVoo`, `Passageiro`;
- **Invariante:** "reserva só confirma se `voo.possuiVagas()`" — verificada **na Raiz**, antes de qualquer mutação;
- **Transação única:** confirmar/cancelar atualiza reserva **e** vagas do voo atomicamente.

## Atividade — Mais sobre Agregados (slides 148–149)

### 1. Sistema bancário — Raiz ContaBancaria, invariante saldo nunca negativo

```java
public class ContaBancaria {

    private final UUID id;
    private final String numeroConta;
    private BigDecimal saldo = BigDecimal.ZERO;   // invariante: >= 0 SEMPRE

    public ContaBancaria(String numeroConta) {
        if (numeroConta == null || !numeroConta.matches("\\d{5}-\\d")) 
            throw new IllegalArgumentException("Número de conta inválido");
        this.id = UUID.randomUUID();
        this.numeroConta = numeroConta;
    }

    public void depositar(BigDecimal valor) {
        if (valor.signum() <= 0)
            throw new IllegalArgumentException("Depósito deve ser positivo");
        this.saldo = saldo.add(valor);
    }

    public void sacar(BigDecimal valor) {
        if (valor.signum() <= 0)
            throw new IllegalArgumentException("Saque deve ser positivo");
        if (saldo.subtract(valor).signum() < 0)         // ★ invariante
            throw new IllegalStateException("Saldo insuficiente");
        this.saldo = saldo.subtract(valor);
    }

    public BigDecimal saldo() { return saldo; }
    public String numero() { return numeroConta; }

    @Override public boolean equals(Object o) {
        return o instanceof ContaBancaria c && this.id.equals(c.id);   // entidade por ID
    }
    @Override public int hashCode() { return id.hashCode(); }
}
```

### 2. Biblioteca — Raiz Biblioteca, Livro interno empresta só pela raiz, ISBN como VO

```java
/** VO: ISBN (identificador imutável do livro). */
record Isbn(String codigo) {
    Isbn {
        if (codigo == null || !(codigo.replaceAll("[-\\s]", "").matches("\\d{10}|\\d{13}")))
            throw new IllegalArgumentException("ISBN inválido");
        codigo = codigo.replaceAll("[-\\s]", "");
    }
}

/** Entidade interna — NÃO pode ser emprestado diretamente! */
class Exemplar {
    private final Isbn isbn;
    private String titulo;
    private boolean emprestado = false;

    Exemplar(Isbn isbn, String titulo) { this.isbn = isbn; this.titulo = titulo; }
    Isbn isbn() { return isbn; }
    boolean estaEmprestado() { return emprestado; }
    void marcarEmprestado() { this.emprestado = true; }        // package-private: só a Raiz chama
    void marcarDevolvido()  { this.emprestado = false; }
}

/** AGREGADO — Raiz Biblioteca. */
public class Biblioteca {

    private final UUID id;
    private final String nome;
    private final List<Exemplar> acervo = new ArrayList<>();   // entidades internas

    public Biblioteca(String nome) {
        this.id = UUID.randomUUID(); this.nome = nome;
    }

    public void adicionarExemplar(Isbn isbn, String titulo) {
        acervo.add(new Exemplar(isbn, titulo));
    }

    /** Empréstimo: só pela Raiz — controla a invariante do acervo. */
    public void emprestar(Isbn isbn) {
        Exemplar e = acervo.stream()
            .filter(x -> x.isbn().equals(isbn))
            .filter(x -> !x.estaEmprestado())
            .findFirst()
            .orElseThrow(() -> new IllegalStateException(
                "Nenhum exemplar disponível do ISBN " + isbn));
        e.marcarEmprestado();                                   // transição controlada
    }

    public void devolver(Isbn isbn) {
        Exemplar e = acervo.stream()
            .filter(x -> x.isbn().equals(isbn) && x.estaEmprestado())
            .findFirst()
            .orElseThrow(() -> new IllegalStateException("Exemplar não estava emprestado"));
        e.marcarDevolvido();
    }

    public long quantidadeDisponivel(Isbn isbn) {
        return acervo.stream().filter(x -> x.isbn().equals(isbn)
                && !x.estaEmprestado()).count();
    }
}
```

**Detalhe a destacar:** no slide, "Livro" é citado como entidade interna com **ISBN como Value Object** — a implementação acima separa `Exemplar` (o copy físico emprestável) do `Isbn` (VO), exemplificando também a diferença "título/obra × cópia física" discutida na entidade Livro da Parte 2.

---

# Respostas dos QUUIS inline (6.1)

| Quiz (slide) | Alternativa correta | Justificativa |
|---|---|---|
| **Entidade:** Endereço / CarrinhoCompras / DataNascimento — qual é Entidade? | **CarrinhoCompras** | Tem ID e ciclo de vida (criado, itens adicionados/removidos, finalizado). Endereço e DataNascimento são VOs (sem identidade, imutáveis) |
| **Agregado:** Cliente+Endereço × BlogPost+Comentários — qual é um Agregado válido? | **BlogPost + Comentários** | Comentários têm ciclo de vida atrelado ao Post e são modificados pela Raiz (BlogPost). Cliente+Endereço não forma agregado: Endereço é VO do Cliente (não um "grupo de entidades") |

## Referências (para citar na atividade)
- EVANS, E. *Domain-Driven Design*, caps. 5, 6 e 7 (slides 149–150);
- VERNON, V. *DDD Destilado*, caps. 5–6 (Agregados, Eventos);
- KHONONOV, V. *Aprenda DDD*, caps. 5–7 (lógica simples/complexa, dimensão do tempo).