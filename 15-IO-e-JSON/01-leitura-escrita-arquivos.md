# 💾 I/O de Arquivos — Salvando o Jogo

## Leitura e escrita básica

```csharp
using System.IO;

// ─── Escrita ────────────────────────────────────────────────
// WriteAllText — cria ou sobrescreve o arquivo
File.WriteAllText("save.txt", "Arthas|15|100|4500");

// WriteAllLines — escreve várias linhas
File.WriteAllLines("inventario.txt", new[] {
    "Espada Flamejante",
    "Poção de HP x3",
    "Chave da Dungeon"
});

// Append — adiciona sem apagar
File.AppendAllText("log.txt", $"[{DateTime.Now}] Goblin derrotado\n");

// ─── Leitura ────────────────────────────────────────────────
string conteudo = File.ReadAllText("save.txt");
string[] linhas = File.ReadAllLines("inventario.txt");

// ─── Verificação ────────────────────────────────────────────
bool existe = File.Exists("save.txt");
long tamanho = new FileInfo("save.txt").Length;
```

---

## Versões assíncronas (preferidas)

```csharp
// Async — não trava a thread durante I/O
await File.WriteAllTextAsync("save.txt", "dados do jogo");
string dados    = await File.ReadAllTextAsync("save.txt");
string[] linhas = await File.ReadAllLinesAsync("log.txt");
```

---

## StreamReader / StreamWriter — Para arquivos grandes

```csharp
// StreamWriter — escrita linha por linha
await using var writer = new StreamWriter("batalha.log", append: true);
await writer.WriteLineAsync($"[Turno 1] Arthas: 35 de dano");
await writer.WriteLineAsync($"[Turno 2] Goblin: 12 de dano");
// writer.Dispose() chamado pelo 'using'

// StreamReader — leitura linha por linha (não carrega tudo na memória)
await using var reader = new StreamReader("batalha.log");
while (!reader.EndOfStream)
{
    string? linha = await reader.ReadLineAsync();
    if (linha is not null)
        Console.WriteLine(linha);
}
```

---

## Trabalhando com caminhos

```csharp
// Path.Combine — monta caminho correto (cross-platform)
string pasta = "saves";
string arquivo = Path.Combine(pasta, "heroi1.json");
// Windows: "saves\heroi1.json"
// Linux/Mac: "saves/heroi1.json"

// Criando diretórios
Directory.CreateDirectory("saves"); // não lança erro se já existir

// Listando arquivos
string[] saves = Directory.GetFiles("saves", "*.json");
foreach (string save in saves)
    Console.WriteLine(Path.GetFileNameWithoutExtension(save));

// Informações de caminho
Console.WriteLine(Path.GetFileName("saves/heroi1.json"));           // heroi1.json
Console.WriteLine(Path.GetExtension("heroi1.json"));                 // .json
Console.WriteLine(Path.GetDirectoryName("saves/heroi1.json"));       // saves
Console.WriteLine(Path.GetFileNameWithoutExtension("heroi1.json"));  // heroi1
```

---

## Sistema de save completo

```csharp
static class SistemaDeSave
{
    private static readonly string PastaSaves =
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "saves");

    static SistemaDeSave()
    {
        Directory.CreateDirectory(PastaSaves);
    }

    public static async Task Salvar(string slot, string nomeHeroi, int nivel, List<string> inventario)
    {
        string caminho = Path.Combine(PastaSaves, $"slot{slot}.txt");

        var linhas = new List<string>
        {
            $"heroi={nomeHeroi}",
            $"nivel={nivel}",
            $"data={DateTime.Now:yyyy-MM-dd HH:mm:ss}",
            "inventario=" + string.Join(",", inventario)
        };

        await File.WriteAllLinesAsync(caminho, linhas);
        Console.WriteLine($"💾 Jogo salvo no slot {slot}!");
    }

    public static async Task<(string heroi, int nivel, List<string> inventario)?> Carregar(string slot)
    {
        string caminho = Path.Combine(PastaSaves, $"slot{slot}.txt");

        if (!File.Exists(caminho))
        {
            Console.WriteLine($"❌ Slot {slot} vazio.");
            return null;
        }

        var dados = new Dictionary<string, string>();
        foreach (var linha in await File.ReadAllLinesAsync(caminho))
        {
            var partes = linha.Split('=', 2);
            if (partes.Length == 2)
                dados[partes[0]] = partes[1];
        }

        string heroi          = dados.GetValueOrDefault("heroi", "Desconhecido");
        int nivel             = int.TryParse(dados.GetValueOrDefault("nivel"), out int n) ? n : 1;
        List<string> inv      = dados.GetValueOrDefault("inventario", "")
                                      .Split(',', StringSplitOptions.RemoveEmptyEntries)
                                      .ToList();

        Console.WriteLine($"✅ Save carregado: {heroi} (Lv.{nivel})");
        return (heroi, nivel, inv);
    }

    public static void ListarSlots()
    {
        var slots = Directory.GetFiles(PastaSaves, "slot*.txt");
        if (slots.Length == 0) { Console.WriteLine("Nenhum save encontrado."); return; }

        Console.WriteLine("=== Saves disponíveis ===");
        foreach (var slot in slots)
        {
            var info = new FileInfo(slot);
            Console.WriteLine($"  {Path.GetFileNameWithoutExtension(slot)} — {info.LastWriteTime:dd/MM/yyyy HH:mm}");
        }
    }
}

// Uso
await SistemaDeSave.Salvar("1", "Arthas", 15, new() { "Espada", "Poção x3" });
var saveData = await SistemaDeSave.Carregar("1");
SistemaDeSave.ListarSlots();
```

---

## 🧪 Exercícios

1. Crie um logger de batalha que grava cada turno em `batalha.log` com timestamp
2. Implemente `ExportarRanking(List<Heroi> herois, string arquivo)` que gera um arquivo de texto formatado
3. Crie um sistema de configuração que lê/escreve `config.ini` com pares `chave=valor`
4. **Desafio**: Sistema de slots de save com backup automático: ao salvar, copie o save anterior para `slot1.bak` antes de sobrescrever
