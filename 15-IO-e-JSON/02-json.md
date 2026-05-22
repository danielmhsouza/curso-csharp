# 🗃️ JSON — Salvando e Carregando Dados Estruturados

## Por que JSON?

JSON é o formato padrão para troca e persistência de dados:
- Legível por humanos
- Suportado nativamente no .NET via `System.Text.Json`
- Ideal para saves de jogo, configurações, e comunicação com APIs

---

## Serializando para JSON

```csharp
using System.Text.Json;

// Records e classes funcionam direto
record Heroi(string Nome, string Classe, int Nivel, int Hp, List<string> Inventario);

var arthas = new Heroi(
    "Arthas", "Guerreiro", 15, 100,
    new() { "Espada Flamejante", "Elmo de Aço", "Poção x3" }
);

// Serializa para string JSON
string json = JsonSerializer.Serialize(arthas);
Console.WriteLine(json);
// {"Nome":"Arthas","Classe":"Guerreiro","Nivel":15,"Hp":100,"Inventario":["Espada Flamejante",...]}

// Formatado (indentado) — mais legível
string jsonFormatado = JsonSerializer.Serialize(arthas, new JsonSerializerOptions
{
    WriteIndented = true
});
Console.WriteLine(jsonFormatado);
```

---

## Deserializando JSON

```csharp
// JSON para objeto
string json = """
{
    "Nome": "Jaina",
    "Classe": "Maga",
    "Nivel": 12,
    "Hp": 80,
    "Inventario": ["Cajado Arcano", "Poção de Mana"]
}
""";

Heroi? jaina = JsonSerializer.Deserialize<Heroi>(json);
Console.WriteLine(jaina?.Nome);  // Jaina
Console.WriteLine(jaina?.Nivel); // 12
```

---

## Opções de serialização

```csharp
var opcoes = new JsonSerializerOptions
{
    WriteIndented         = true,            // JSON formatado
    PropertyNameCaseInsensitive = true,      // aceita "nome" e "Nome"
    PropertyNamingPolicy  = JsonNamingPolicy.CamelCase, // nome → "nome" no JSON
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull, // ignora nulos
    Encoder = System.Text.Encodings.Web.JavaScriptEncoder.UnsafeRelaxedJsonEscaping // sem escape de acentos
};

string json = JsonSerializer.Serialize(arthas, opcoes);
```

---

## Controlando serialização com atributos

```csharp
using System.Text.Json.Serialization;

class SaveGame
{
    [JsonPropertyName("hero_name")]    // nome diferente no JSON
    public string NomeHeroi { get; set; } = "";

    public int Nivel { get; set; }

    [JsonIgnore]                        // não serializa esta propriedade
    public string SenhaSecreta { get; set; } = "";

    [JsonPropertyOrder(1)]              // ordem de serialização
    public DateTime DataSave { get; set; }
}
```

---

## Sistema de save completo com JSON

```csharp
record ItemSave(string Nome, string Raridade, int Valor);
record HeroiSave(
    string Nome,
    string Classe,
    int Nivel,
    int Hp,
    int HpMaximo,
    int Xp,
    List<ItemSave> Inventario,
    Dictionary<string, int> Estatisticas
);

class SaveManager
{
    private static readonly JsonSerializerOptions Opcoes = new()
    {
        WriteIndented = true,
        Encoder = System.Text.Encodings.Web.JavaScriptEncoder.UnsafeRelaxedJsonEscaping
    };

    public static async Task Salvar(string caminho, HeroiSave heroi)
    {
        string json = JsonSerializer.Serialize(heroi, Opcoes);
        await File.WriteAllTextAsync(caminho, json);
        Console.WriteLine($"💾 Save salvo em: {caminho}");
    }

    public static async Task<HeroiSave?> Carregar(string caminho)
    {
        if (!File.Exists(caminho))
        {
            Console.WriteLine("❌ Arquivo de save não encontrado.");
            return null;
        }

        try
        {
            string json   = await File.ReadAllTextAsync(caminho);
            var heroi     = JsonSerializer.Deserialize<HeroiSave>(json, Opcoes);
            Console.WriteLine($"✅ Save carregado: {heroi?.Nome} (Lv.{heroi?.Nivel})");
            return heroi;
        }
        catch (JsonException ex)
        {
            Console.WriteLine($"❌ Erro ao ler save: {ex.Message}");
            return null;
        }
    }
}

// Uso
var save = new HeroiSave(
    Nome:   "Arthas",
    Classe: "Guerreiro",
    Nivel:  15,
    Hp:     85,
    HpMaximo: 100,
    Xp:     4500,
    Inventario: new()
    {
        new("Espada Flamejante", "Épico",   1200),
        new("Poção de HP",       "Comum",     50),
    },
    Estatisticas: new()
    {
        ["goblins_mortos"]  = 47,
        ["dungeons_claras"] = 3,
        ["mortes"]          = 2,
    }
);

await SaveManager.Salvar("save1.json", save);
var carregado = await SaveManager.Carregar("save1.json");
```

---

## Lendo JSON de API (simulação)

```csharp
// Em jogos online, você receberia JSON de uma API
using System.Net.Http;
using System.Net.Http.Json; // extensão para JSON

static async Task<List<Heroi>?> BuscarRankingOnline()
{
    using var client = new HttpClient();

    // GetFromJsonAsync deserializa automaticamente
    var ranking = await client.GetFromJsonAsync<List<Heroi>>(
        "https://api.meujogo.com/ranking"
    );

    return ranking;
}
```

---

## 🧪 Exercícios

1. Serialize uma lista de `Missao` para `missoes.json` e carregue de volta
2. Implemente um sistema de configuração JSON: salva/carrega `{ "volume": 80, "dificuldade": "Normal", "fullscreen": true }`
3. Adicione `[JsonIgnore]` em propriedades calculadas e `[JsonPropertyName]` para mapear nomes em português para inglês no JSON
4. **Desafio**: Crie um sistema de save com múltiplos slots: `save_slot1.json`, `save_slot2.json`, com tela de seleção de save que lista arquivos existentes, mostra data, herói e nível
