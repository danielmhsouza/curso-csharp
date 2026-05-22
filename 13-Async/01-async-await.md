# ⚡ Async e Await — O Jogo Não Pode Travar!

## O problema do código síncrono

```csharp
// Código síncrono — trava tudo enquanto espera
Console.WriteLine("Conectando ao servidor...");
Thread.Sleep(3000); // ❌ trava por 3 segundos!
Console.WriteLine("Conectado!");

// Durante esses 3 segundos: nenhuma input é processada,
// a UI trava, nenhum outro trabalho é feito.
```

Async/await resolve isso: o código "pausa" enquanto espera, mas **libera a thread** para fazer outro trabalho.

---

## `async` e `await` — Sintaxe básica

```csharp
// Método assíncrono: async + Task (ou Task<T> para retornar valor)
static async Task CarregarDungeon(string nome)
{
    Console.WriteLine($"Carregando {nome}...");
    await Task.Delay(2000); // simula I/O — não trava!
    Console.WriteLine($"✅ {nome} carregada!");
}

// Chamando o método async
await CarregarDungeon("Caverna do Dragão");

// Com retorno de valor
static async Task<int> CalcularXpServidor(string missao)
{
    await Task.Delay(500); // consulta "servidor"
    return missao.Length * 100; // simulação
}

int xp = await CalcularXpServidor("Matar o Dragão");
Console.WriteLine($"XP recebido: {xp}");
```

---

## Leitura e escrita de arquivo — async real

```csharp
using System.IO;

// Leitura assíncrona de arquivo de save
static async Task<string> CarregarSave(string caminhoArquivo)
{
    if (!File.Exists(caminhoArquivo))
        throw new FileNotFoundException($"Save não encontrado: {caminhoArquivo}");

    string conteudo = await File.ReadAllTextAsync(caminhoArquivo);
    Console.WriteLine($"✅ Save carregado ({conteudo.Length} caracteres)");
    return conteudo;
}

// Escrita assíncrona
static async Task SalvarJogo(string caminho, string dados)
{
    await File.WriteAllTextAsync(caminho, dados);
    Console.WriteLine("💾 Jogo salvo!");
}

// Uso
await SalvarJogo("save.json", "{ \"nivel\": 15, \"heroi\": \"Arthas\" }");
string save = await CarregarSave("save.json");
```

---

## `Task.WhenAll` — Operações paralelas

```csharp
// Carrega múltiplas dungeons ao mesmo tempo
static async Task CarregarTodasAsDungeons()
{
    var tarefas = new[]
    {
        CarregarDungeon("Floresta Sombria"),
        CarregarDungeon("Castelo da Morte"),
        CarregarDungeon("Caverna do Dragão"),
    };

    Console.WriteLine("Carregando todas as dungeons em paralelo...");
    await Task.WhenAll(tarefas); // espera TODAS terminarem
    Console.WriteLine("✅ Todas as dungeons prontas!");
}

// Com resultado — busca dados de múltiplos heróis ao mesmo tempo
static async Task<int[]> BuscarNiveisHerois(string[] nomes)
{
    var buscas = nomes.Select(nome => BuscarNivelHeroi(nome));
    int[] niveis = await Task.WhenAll(buscas);
    return niveis;
}
```

---

## `Task.WhenAny` — O primeiro a terminar

```csharp
// Simula múltiplos servidores — usa o mais rápido
static async Task<string> ConectarServidor()
{
    var servidores = new[]
    {
        ConectarAo("Servidor BR", delayMs: 200),
        ConectarAo("Servidor US", delayMs: 500),
        ConectarAo("Servidor EU", delayMs: 350),
    };

    var primeiro = await Task.WhenAny(servidores);
    return await primeiro; // extrai o resultado
}

static async Task<string> ConectarAo(string nome, int delayMs)
{
    await Task.Delay(delayMs);
    return nome;
}
```

---

## CancellationToken — Cancelando operações

```csharp
static async Task CarregarComTimeout(string dungeon, int timeoutMs = 5000)
{
    using var cts = new CancellationTokenSource(timeoutMs);

    try
    {
        await CarregarDungeonComCancelamento(dungeon, cts.Token);
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine($"⏰ Timeout: {dungeon} demorou demais para carregar");
    }
}

static async Task CarregarDungeonComCancelamento(string nome, CancellationToken ct)
{
    for (int i = 0; i < 10; i++)
    {
        ct.ThrowIfCancellationRequested(); // verifica se foi cancelado

        await Task.Delay(500, ct); // delay cancelável
        Console.WriteLine($"  Carregando {nome}: {(i + 1) * 10}%");
    }
    Console.WriteLine($"✅ {nome} carregada!");
}

// Cancelamento manual (ex: usuário pressionou ESC)
var cts = new CancellationTokenSource();
Console.CancelKeyPress += (s, e) => { cts.Cancel(); e.Cancel = true; };

await CarregarDungeonComCancelamento("Dungeon Final", cts.Token);
```

---

## Boas práticas

```csharp
// ✅ Propague o CancellationToken
static async Task FazerAlgo(CancellationToken ct = default)
{
    await Task.Delay(100, ct);
}

// ✅ ConfigureAwait(false) em bibliotecas (não em apps)
// static async Task<int> BibliotecaMetodo()
// {
//     await Task.Delay(100).ConfigureAwait(false);
//     return 42;
// }

// ❌ Nunca use .Result ou .Wait() — causa deadlock!
// var resultado = MinhaTask().Result; // ERRADO

// ✅ Sempre use await
var resultado = await MinhaTask();
```

---

## Retornos `async`

| Tipo de retorno | Quando usar |
|-----------------|-------------|
| `Task` | Operação async sem resultado (equivale a void) |
| `Task<T>` | Operação async com resultado |
| `async void` | ⚠️ Somente event handlers! Erros não são capturados |
| `ValueTask<T>` | Optimização para hot paths (evita alocação) |

---

## 🧪 Exercícios

1. Crie `SalvarPersonagem(Heroi h)` e `CarregarPersonagem(string arquivo)` como métodos async
2. Simule um "match online": carregue 4 jogadores em paralelo com `Task.WhenAll`, exiba quando todos estiverem prontos
3. Implemente `BuscarItemComTimeout(string nome, int ms)` que cancela se demorar mais que o timeout
4. **Desafio**: Crie um "servidor de jogo" simulado com fila de requisições (`Channel<T>`) onde um producer envia batalhas e um consumer as processa assincronamente
