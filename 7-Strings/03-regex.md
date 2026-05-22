# 🔍 Regex — Padrões de Texto no Jogo

## O que é Regex?

Regex (expressão regular) é uma linguagem para **reconhecer padrões em texto**. Útil para validar entradas, parsear comandos, extrair dados.

```csharp
using System.Text.RegularExpressions;
```

---

## Casos de uso em jogos

### Validar nome de personagem

```csharp
// Nome: apenas letras, espaços e hífens, entre 3 e 20 chars
string padraoNome = @"^[a-zA-ZÀ-ÿ\s\-]{3,20}$";

string[] nomes = { "Arthas", "Rei Lich", "X", "Arthas123", "J-Val" };

foreach (string nome in nomes)
{
    bool valido = Regex.IsMatch(nome, padraoNome);
    Console.WriteLine($"{nome,-15}: {(valido ? "✅ Válido" : "❌ Inválido")}");
}
```

### Parsear comandos do jogador

```csharp
// Comando: "atacar goblin 3" ou "usar poção"
string entrada = "atacar goblin 3";

var match = Regex.Match(entrada, @"^(\w+)\s+(\w+)(?:\s+(\d+))?$");

if (match.Success)
{
    string verbo  = match.Groups[1].Value;     // "atacar"
    string alvo   = match.Groups[2].Value;     // "goblin"
    string numStr = match.Groups[3].Value;     // "3" (pode ser vazio)

    int quantidade = numStr != "" ? int.Parse(numStr) : 1;
    Console.WriteLine($"Ação: {verbo} | Alvo: {alvo} | Qtd: {quantidade}");
}
```

### Extrair coordenadas de um mapa texto

```csharp
string dadosMapa = "heroi:5,3 goblin:2,7 tesouro:8,1";
var matches = Regex.Matches(dadosMapa, @"(\w+):(\d+),(\d+)");

foreach (Match m in matches)
{
    string entidade = m.Groups[1].Value;
    int x = int.Parse(m.Groups[2].Value);
    int y = int.Parse(m.Groups[3].Value);
    Console.WriteLine($"{entidade} em ({x},{y})");
}
```

---

## Símbolos básicos de Regex

| Símbolo | Significa |
|---------|-----------|
| `.` | Qualquer caractere |
| `\d` | Dígito (0-9) |
| `\w` | Palavra (letra, dígito, _) |
| `\s` | Espaço em branco |
| `^` | Início da string |
| `$` | Fim da string |
| `*` | 0 ou mais repetições |
| `+` | 1 ou mais repetições |
| `?` | 0 ou 1 vez (opcional) |
| `{n,m}` | De n a m repetições |
| `[abc]` | Um dos caracteres |
| `[^abc]` | Qualquer EXCETO esses |
| `(grupo)` | Captura grupo |
| `\|` | OU |

---

## Compilar Regex para reutilizar

```csharp
// Se usar a mesma regex muitas vezes, compile ela
var regexNome = new Regex(@"^[a-zA-ZÀ-ÿ\s]{3,20}$",
    RegexOptions.Compiled | RegexOptions.IgnoreCase);

// Agora é mais rápido chamar muitas vezes
Console.WriteLine(regexNome.IsMatch("Arthas"));    // true
Console.WriteLine(regexNome.IsMatch("Arthas123")); // false
```

---

## Substituição com Regex

```csharp
// Censurar palavrões no chat do jogo
string mensagem = "Esse jogo é uma droga!";

// Substitui a palavra por asteriscos
string censurada = Regex.Replace(mensagem, @"\bdroga\b", "****",
    RegexOptions.IgnoreCase);

Console.WriteLine(censurada); // "Esse jogo é uma ****!"
```

---

## 🧪 Exercícios

1. Valide um código de item no formato `"TIPO-NOME-LEVEL"` (ex: `"WPN-ESPADA-10"`)
2. Crie um parser de comando que aceita `"ir norte"`, `"atacar goblin"`, `"usar poção grande"`
3. Extraia todos os números de uma string de log de batalha como `"Dano: 25, Cura: 15, Dano: 33"`
4. **Desafio**: Implemente um sistema de busca no inventário onde o jogador pode digitar padrões como `"espad*"` ou `"poção de *"` usando Regex
