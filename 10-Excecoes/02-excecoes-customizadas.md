# 🛡️ Exceções Customizadas — Erros com Identidade

## Por que criar exceções próprias?

Exceções customizadas tornam seu código mais **expressivo e debuggável**:

```csharp
// ❌ Genérico — sem contexto
throw new Exception("Não pode fazer isso");

// ✅ Específico — diz exatamente o que aconteceu
throw new NivelInsuficienteException(heroi.Nivel, 20);
throw new DungeonBloqueadaException("Dungeon do Dragão", chaveNecessaria: "Chave de Fogo");
```

---

## Hierarquia de exceções do jogo

```csharp
// Exceção base para todo o domínio do jogo
class JogoException : Exception
{
    public JogoException(string mensagem) : base(mensagem) { }
    public JogoException(string mensagem, Exception inner) : base(mensagem, inner) { }
}

// Exceções de personagem
class PersonagemException : JogoException
{
    public string NomePersonagem { get; }
    public PersonagemException(string nomePersonagem, string mensagem)
        : base(mensagem)
    {
        NomePersonagem = nomePersonagem;
    }
}

class NivelInsuficienteException : PersonagemException
{
    public int NivelAtual      { get; }
    public int NivelNecessario { get; }

    public NivelInsuficienteException(string nomePersonagem, int nivelAtual, int nivelNecessario)
        : base(nomePersonagem, $"{nomePersonagem} precisa do nível {nivelNecessario}, mas está no {nivelAtual}.")
    {
        NivelAtual      = nivelAtual;
        NivelNecessario = nivelNecessario;
    }
}

class ManaInsuficienteException : PersonagemException
{
    public int ManaAtual  { get; }
    public int ManaCusto  { get; }
    public string Magia   { get; }

    public ManaInsuficienteException(string nomePersonagem, string magia, int manaAtual, int manaCusto)
        : base(nomePersonagem, $"{nomePersonagem} não tem mana suficiente para usar '{magia}' ({manaAtual}/{manaCusto}).")
    {
        ManaAtual = manaAtual;
        ManaCusto = manaCusto;
        Magia     = magia;
    }
}
```

---

## Exceções de inventário e itens

```csharp
class InventarioException : JogoException
{
    public InventarioException(string mensagem) : base(mensagem) { }
}

class InventarioCheioException : InventarioException
{
    public int Capacidade { get; }
    public string ItemTentado { get; }

    public InventarioCheioException(string item, int capacidade)
        : base($"Inventário cheio ({capacidade} slots)! Não foi possível adicionar '{item}'.")
    {
        Capacidade  = capacidade;
        ItemTentado = item;
    }
}

class ItemNaoEncontradoException : InventarioException
{
    public string NomeItem { get; }

    public ItemNaoEncontradoException(string nomeItem)
        : base($"Item '{nomeItem}' não encontrado no inventário.")
    {
        NomeItem = nomeItem;
    }
}

class OuroInsuficienteException : InventarioException
{
    public int OuroAtual      { get; }
    public int PrecoItem      { get; }
    public string NomeItem    { get; }

    public OuroInsuficienteException(string item, int preco, int ouroAtual)
        : base($"Ouro insuficiente para comprar '{item}' ({ouroAtual}/{preco} de ouro).")
    {
        NomeItem  = item;
        PrecoItem = preco;
        OuroAtual = ouroAtual;
    }
}
```

---

## Usando a hierarquia na prática

```csharp
class Mago
{
    public string Nome    { get; }
    public int Nivel      { get; private set; }
    public int Mana       { get; private set; }
    public int ManaMaximo { get; }

    public Mago(string nome, int nivel, int mana)
    {
        Nome      = nome;
        Nivel     = nivel;
        ManaMaximo = mana;
        Mana      = mana;
    }

    public void LançarMagia(string magia, int custo, int nivelMinimo)
    {
        if (Nivel < nivelMinimo)
            throw new NivelInsuficienteException(Nome, Nivel, nivelMinimo);

        if (Mana < custo)
            throw new ManaInsuficienteException(Nome, magia, Mana, custo);

        Mana -= custo;
        Console.WriteLine($"✨ {Nome} lançou '{magia}'! Mana: {Mana}/{ManaMaximo}");
    }
}

// Capturando exceções na hierarquia
var jaina = new Mago("Jaina", nivel: 5, mana: 30);

try
{
    jaina.LançarMagia("Bola de Fogo",     custo: 40,  nivelMinimo: 3);
    jaina.LançarMagia("Tormenta Arcana",  custo: 100, nivelMinimo: 10);
}
catch (ManaInsuficienteException ex)
{
    Console.WriteLine($"💧 Mana: {ex.Message}");
    Console.WriteLine($"   Recupere {ex.ManaCusto - ex.ManaAtual} de mana");
}
catch (NivelInsuficienteException ex)
{
    Console.WriteLine($"⬆️  Nível: {ex.Message}");
}
catch (PersonagemException ex)
{
    // Captura qualquer outra exceção do personagem
    Console.WriteLine($"👤 Erro ({ex.NomePersonagem}): {ex.Message}");
}
catch (JogoException ex)
{
    // Captura qualquer exceção do jogo
    Console.WriteLine($"🎮 Erro no jogo: {ex.Message}");
}
```

---

## Relançando exceções (rethrow)

```csharp
static void EntrarNaDungeon(Heroi heroi, string dungeon)
{
    try
    {
        Console.WriteLine($"Entrando em {dungeon}...");
        // operações que podem lançar exceção
        CarregarDadosDungeon(dungeon);
    }
    catch (FileNotFoundException ex)
    {
        // Adiciona contexto e relança
        throw new JogoException($"Dados da dungeon '{dungeon}' não encontrados.", ex);
        // O 'inner exception' preserva a causa original para debugging
    }
    catch (Exception ex) when (LogarErro(ex))
    {
        // when com efeito colateral — o método retorna false,
        // então a exceção continua propagando normalmente
        throw; // rethrow sem perder o stack trace
    }
}

static bool LogarErro(Exception ex)
{
    Console.WriteLine($"[LOG] {DateTime.Now}: {ex.GetType().Name} - {ex.Message}");
    return false; // retorna false para não suprimir a exceção
}
```

---

## 🧪 Exercícios

1. Crie a hierarquia completa `DungeonException` com: `DungeonBloqueadaException`, `DungeonJaConcluídaException`, `InimigosAindaVivosException`
2. Implemente `Mercado` com `Comprar(Heroi h, string item)` e `Vender(Heroi h, string item)` usando exceções customizadas
3. Faça um sistema de log que registra todas as `JogoException` em uma lista e exibe um relatório no final
4. **Desafio**: Crie um sistema de "batalha segura" que captura exceções de cada ação (ataque, magia, fuga) e retorna um `ResultadoBatalha` mesmo em caso de erro
