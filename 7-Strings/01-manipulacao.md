# 📝 Strings — Textos e Mensagens do Jogo

## Strings são imutáveis!

Em C#, strings **não podem ser modificadas** após criadas. Toda "modificação" cria uma nova string na memória:

```csharp
string nome = "Arthas";
nome = nome + " o Rei Lich"; // cria uma NOVA string — não modifica a original
Console.WriteLine(nome); // "Arthas o Rei Lich"
```

---

## Interpolação de strings — $"..."

A forma mais legível de montar strings com valores:

```csharp
string nomeHeroi = "Arthas";
int nivel = 15;
int hp = 75;
int hpMax = 100;

// Interpolação básica
string status = $"{nomeHeroi} (Nível {nivel}) — HP: {hp}/{hpMax}";

// Formatação dentro da interpolação
double ouro = 1234.56;
string ouroFormatado = $"Ouro: {ouro:N2}";       // "Ouro: 1.234,56"
string pct = $"HP: {(double)hp/hpMax:P0}";        // "HP: 75%"
string alinhado = $"| {nomeHeroi,-15} | {nivel,3} |"; // alinhamento

// Expressão dentro de {}
string alerta = $"Status: {(hp < 30 ? "⚠️  CRÍTICO" : "✅ OK")}";
```

---

## Métodos essenciais de string

```csharp
string texto = "  Arthas, o Rei Lich  ";

// Tamanho
int tamanho = texto.Length; // 22 (conta espaços)

// Limpeza
string limpo = texto.Trim();         // "Arthas, o Rei Lich"
string semEsq = texto.TrimStart();   // "Arthas, o Rei Lich  "
string semDir = texto.TrimEnd();     // "  Arthas, o Rei Lich"

// Maiúsculas/minúsculas
string upper = texto.ToUpper();      // "  ARTHAS, O REI LICH  "
string lower = texto.ToLower();      // "  arthas, o rei lich  "

// Busca
bool contem = texto.Contains("Rei");       // true
bool comeca = texto.TrimStart().StartsWith("Arthas"); // true
bool termina = texto.TrimEnd().EndsWith("Lich");      // true
int posicao = texto.IndexOf("Rei");        // 10

// Substituição
string novo = texto.Replace("Rei Lich", "Cavaleiro");
// "  Arthas, o Cavaleiro  "

// Separação
string csv = "Espada,Escudo,Poção,Mapa";
string[] itens = csv.Split(',');
// ["Espada", "Escudo", "Poção", "Mapa"]
```

---

## Substring e slicing

```csharp
string codigo = "HER-ART-15-100"; // formato: TIPO-NOME-NIVEL-HP

// Substring clássico
string tipo  = codigo.Substring(0, 3);   // "HER"
string nome  = codigo.Substring(4, 3);   // "ART"

// Usando Range/Index (C# 8+) — mais elegante!
string tipo2  = codigo[0..3];    // "HER"
string restante = codigo[4..];   // "ART-15-100"
string ultimos = codigo[^3..];   // "100"
```

---

## String.Format — Formatação numérica

```csharp
// Formatos numéricos
double ouro = 12345.678;

Console.WriteLine($"{ouro:F2}");    // 12345,68  (fixo 2 decimais)
Console.WriteLine($"{ouro:N2}");    // 12.345,68 (separador de milhar)
Console.WriteLine($"{ouro:C}");     // R$ 12.345,68 (moeda, depende do locale)
Console.WriteLine($"{ouro:E2}");    // 1,23E+004 (científico)
Console.WriteLine($"{ouro:P1}");    // precisa de valor 0-1: 0.75 → "75,0%"

// Inteiros
int hp = 75;
Console.WriteLine($"{hp:D5}");      // 00075 (padding com zeros)
Console.WriteLine($"{hp:X}");       // 4B    (hexadecimal)
Console.WriteLine($"{hp:B}");       // 1001011 (binário, C# 8+)
```

---

## Comparando strings

```csharp
string entrada = Console.ReadLine()!;
string classe  = "guerreiro";

// ❌ Sensível a maiúsculas — pode falhar!
bool errado = entrada == "Guerreiro";

// ✅ Comparação case-insensitive
bool correto = entrada.Equals("Guerreiro", StringComparison.OrdinalIgnoreCase);

// ✅ Ainda melhor para menus
bool correto2 = entrada.Trim().ToLower() == "guerreiro";
```

---

## Strings verbatim e raw strings

```csharp
// Verbatim string — ignora escapes, útil para caminhos
string caminho = @"C:\Jogos\DungeonRPG\saves\";
string multiLinha = @"
=== HISTÓRIA ===
Era uma vez um herói
que enfrentou o dragão
e venceu!
";

// Raw string (C# 11+) — sem escape nenhum
string mapa = """
    +------+
    |  @   |
    |      |
    +------+
    """;
```

---

## 🧪 Exercícios

1. Crie uma função `FormatarFicha(string nome, int nivel, int hp, int hpMax)` que retorna uma string formatada como card
2. Implemente um parser de comando: o jogador digita `"atacar goblin"` e você separa o verbo do alvo
3. Crie um sistema de "nome de item com qualidade": `"Espada [Comum]"`, `"Espada Élfica [Raro]"`, `"Espada Lendária [Épico]"` — exiba em cores diferentes
4. **Desafio**: Implemente um cifrador César simples (shift de N letras) para "criptografar" mensagens secretas no jogo
