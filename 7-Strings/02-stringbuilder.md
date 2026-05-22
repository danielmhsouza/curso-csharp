# 🔧 StringBuilder — Construindo Textos em Alta Performance

## O problema com concatenação em loop

Strings são imutáveis — cada `+` cria uma nova string na memória:

```csharp
// ❌ Lento para muitas concatenações — cria dezenas de strings intermediárias
string log = "";
for (int i = 1; i <= 100; i++)
{
    log += $"Turno {i}: Herói causou {Random.Shared.Next(10, 30)} dano\n";
}
Console.WriteLine(log);
```

`StringBuilder` resolve isso — acumula o texto em um buffer interno e converte para string apenas no final:

```csharp
// ✅ Eficiente
var sb = new StringBuilder();
for (int i = 1; i <= 100; i++)
{
    sb.AppendLine($"Turno {i}: Herói causou {Random.Shared.Next(10, 30)} dano");
}
Console.WriteLine(sb.ToString());
```

---

## Métodos do StringBuilder

```csharp
var sb = new StringBuilder();

// Adicionar texto
sb.Append("Arthas");                     // sem quebra de linha
sb.AppendLine(" — O Rei Lich");          // com \n
sb.AppendLine();                         // só \n (linha em branco)
sb.AppendFormat("Nível: {0}\n", 15);     // formato estilo String.Format

// Inserir no meio
sb.Insert(0, "=== ");                    // insere no início
sb.Insert(sb.Length, " ===");            // insere no final (= Append)

// Substituir
sb.Replace("Lich", "das Trevas");

// Remover
sb.Remove(0, 4);                         // remove 4 chars a partir do índice 0

// Inspecionar
int tamanho = sb.Length;
string resultado = sb.ToString();        // converte para string
```

---

## Gerando relatórios de batalha

```csharp
static string GerarRelatorioBatalha(string nomeHeroi, string nomeInimigo, int turnos)
{
    var sb = new StringBuilder();
    var rng = new Random(42); // seed fixa para reprodução

    int hpHeroi   = 100;
    int hpInimigo = 80;

    sb.AppendLine("╔══════════════════════════════════════╗");
    sb.AppendLine($"║  BATALHA: {nomeHeroi,-10} vs {nomeInimigo,-10} ║");
    sb.AppendLine("╠══════════════════════════════════════╣");

    for (int t = 1; t <= turnos && hpHeroi > 0 && hpInimigo > 0; t++)
    {
        int danoH = rng.Next(10, 25);
        int danoI = rng.Next(8, 18);

        hpInimigo = Math.Max(0, hpInimigo - danoH);
        hpHeroi   = Math.Max(0, hpHeroi - danoI);

        sb.AppendLine($"║ T{t:D2}: {nomeHeroi} -{danoH,3} | {nomeInimigo} -{danoI,3}        ║");
    }

    sb.AppendLine("╠══════════════════════════════════════╣");
    string vencedor = hpInimigo <= 0 ? nomeHeroi : nomeInimigo;
    sb.AppendLine($"║  VENCEDOR: {vencedor,-27} ║");
    sb.AppendLine("╚══════════════════════════════════════╝");

    return sb.ToString();
}

Console.WriteLine(GerarRelatorioBatalha("Arthas", "Goblin Boss", 10));
```

---

## Quando usar StringBuilder vs string?

| Situação | Use |
|----------|-----|
| Poucas concatenações (< ~5) | `string` com `+` ou `$"..."` |
| Loop com muitas concatenações | `StringBuilder` |
| Montar relatório/log grande | `StringBuilder` |
| Texto final imutável | `string` |

> Regra prática: se você concatena dentro de um loop, use `StringBuilder`.

---

## String.Join — Juntar coleções

```csharp
string[] habilidades = { "Golpe", "Bloqueio", "Carga", "Brado" };

// Junta com separador
string lista = string.Join(", ", habilidades);
// "Golpe, Bloqueio, Carga, Brado"

string listaMenu = string.Join("\n  ", habilidades);

// Também funciona com qualquer IEnumerable
var itens = new List<int> { 10, 20, 30 };
Console.WriteLine(string.Join(" + ", itens)); // "10 + 20 + 30"
```

---

## 🧪 Exercícios

1. Use `StringBuilder` para gerar uma tabela de ranking com 10 jogadores (nome, pontos, posição)
2. Implemente `GerarDescricaoPersonagem(...)` que monta uma ficha completa usando `StringBuilder`
3. Compare a performance: concatenar `"x"` 10.000 vezes com `string +=` vs `StringBuilder.Append`
4. **Desafio**: Crie um "gerador de história procedural" que usa `StringBuilder` para montar uma narrativa de dungeon baseada em variáveis (nome do herói, tipo de dungeon, itens encontrados, boss derrotado)
