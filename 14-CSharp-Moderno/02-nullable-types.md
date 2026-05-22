# ❓ Nullable Types — Lidando com o Vazio

## O problema do null

```csharp
// null = "sem valor" — fonte de muitos bugs
string nome = null;
Console.WriteLine(nome.Length); // NullReferenceException!

Heroi heroi = BuscarHeroi("X");
heroi.Atacar(); // crash se não encontrado!
```

O sistema de Nullable do C# 8+ ajuda a **prevenir** esses erros em tempo de compilação.

---

## Tipos nullable com `?`

```csharp
// Tipos de valor: int?, double?, bool? — podem ser null
int? nivel    = null;
double? dano  = null;
bool? vitoria = null;

// Verificando antes de usar
if (nivel.HasValue)
    Console.WriteLine($"Nível: {nivel.Value}");
else
    Console.WriteLine("Nível não definido");

// Atalho: GetValueOrDefault
int nivelFinal = nivel.GetValueOrDefault(1); // 1 se null
int nivelFinal2 = nivel ?? 1;               // mesma coisa com ??

// Tipos de referência: string?, Heroi?, etc.
string? nomeOpcional = null;
Heroi? heroi = BuscarHeroi("Arthas"); // pode retornar null
```

---

## Operadores de null safety

### `??` — Null coalescing (se for null, use isso)

```csharp
string nome = jogador.Nome ?? "Aventureiro";       // fallback
int nivel   = heroi?.Nivel ?? 1;                   // fallback com null conditional
List<string> itens = inventario ?? new List<string>(); // lista vazia em vez de null
```

### `??=` — Null coalescing assignment

```csharp
// Atribui somente se for null
heroi.Nome ??= "Sem Nome";        // equivale a: if (heroi.Nome == null) heroi.Nome = "Sem Nome";
cache ??= new Dictionary<int, Heroi>();  // inicializa lazy
```

### `?.` — Null conditional (safe navigation)

```csharp
// Em vez de: if (heroi != null) heroi.Atacar()
heroi?.Atacar(alvo);

// Acesso encadeado
string? nomeArma = heroi?.Equipamento?.Arma?.Nome;

// Com métodos
int? comprimento = nomeOpcional?.Length; // null se nomeOpcional for null

// Com indexadores
string? primeiroItem = inventario?.FirstOrDefault();
```

---

## Null forgiving `!` — "Eu sei que não é null"

```csharp
// Diz ao compilador: "confie em mim, não é null aqui"
string nome = obterNome()!; // sem o !, seria possível null

// Use com cuidado — se for null, vai crashar em runtime!
// Só use quando você TEM CERTEZA que não é null
Heroi heroi = herois.FirstOrDefault(h => h.Nome == "Arthas")!;
// Ok se você sabe que Arthas sempre existe nos dados
```

---

## Análise de fluxo do compilador

```csharp
// O compilador rastreia possíveis nulls
static void ProcessarHeroi(Heroi? heroi)
{
    // heroi pode ser null aqui
    // heroi.Atacar(); ← AVISO de compilação!

    if (heroi == null) return;
    // aqui o compilador SABE que heroi não é null
    heroi.Atacar(alvo); // ✅ sem aviso

    // Alternativa com pattern matching
    if (heroi is not null)
        heroi.Atacar(alvo);

    // Ou com ArgumentNullException (lança se for null)
    ArgumentNullException.ThrowIfNull(heroi);
    heroi.Atacar(alvo); // ✅ compilador sabe que passou da verificação
}
```

---

## Padrões práticos

```csharp
// Busca segura — retorna null se não encontrar
static Heroi? BuscarHeroiPorNome(List<Heroi> lista, string nome)
    => lista.FirstOrDefault(h => h.Nome == nome);

// Uso com null check
var arthas = BuscarHeroiPorNome(herois, "Arthas");
if (arthas is not null)
{
    arthas.Atacar(inimigo);
}

// Throw se não encontrado
var arthas2 = BuscarHeroiPorNome(herois, "Arthas")
    ?? throw new InvalidOperationException("Arthas não encontrado!");

// Pattern var com null check
if (BuscarHeroiPorNome(herois, "Jaina") is { } jaina)
{
    Console.WriteLine($"Jaina encontrada! Nível: {jaina.Nivel}");
}
```

---

## Comparativo: com e sem null safety

```csharp
// ❌ Antes — propenso a NullReferenceException
Heroi heroi = lista.FirstOrDefault();
string nome = heroi.Nome.ToUpper(); // CRASH se null!

// ✅ Depois — null safe
Heroi? heroi  = lista.FirstOrDefault();
string nome   = heroi?.Nome?.ToUpper() ?? "DESCONHECIDO";

// ✅ Com validação explícita
if (heroi is null) throw new InvalidOperationException("Lista vazia");
string nomeUpper = heroi.Nome.ToUpper(); // seguro aqui
```

---

## 🧪 Exercícios

1. Refatore `BuscarItem(string nome)` para retornar `Item?` e use `??` para fornecer um item padrão
2. Crie `ObtarEstatísticas(Heroi? heroi)` que usa `?.` e `??` em vez de if-null-checks verbosos
3. Implemente `CarregarSave(string? caminho)` que valida o caminho e retorna `SaveData?`
4. **Desafio**: Audite um sistema de inventário existente e adicione null safety completo: `?`, `?.`, `??`, `??=`, e `ArgumentNullException.ThrowIfNull` nos lugares certos
