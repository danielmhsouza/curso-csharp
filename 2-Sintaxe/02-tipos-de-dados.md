# 🔢 Tipos de Dados — Os Ingredientes do Jogo

## Tipos primitivos (value types)

São os tipos mais básicos — armazenados diretamente na memória (stack).

### Números inteiros

```csharp
byte    nivel    = 99;       // 0 a 255         (8 bits)
short   dano     = 9999;     // -32k a 32k      (16 bits)
int     xp       = 150000;   // -2bi a 2bi      (32 bits) ← mais usado
long    score    = 9_999_999_999L; // valores enormes (64 bits)
```

> 💡 Use `_` para separar dígitos e melhorar a leitura: `1_000_000` é igual a `1000000`.

### Números decimais

```csharp
float   velocidade = 1.5f;       // menos precisão, sufixo 'f' obrigatório
double  distancia  = 3.14159;    // precisão dupla ← mais usado
decimal preco      = 9.99m;      // precisão máxima, sufixo 'm' obrigatório
                                 // Use decimal para dinheiro!
```

| Tipo | Precisão | Uso típico |
|------|----------|------------|
| `float` | ~7 dígitos | Posição em jogos 3D, ângulos |
| `double` | ~15 dígitos | Cálculos gerais |
| `decimal` | ~28 dígitos | Dinheiro, economia do jogo |

### Booleano

```csharp
bool estaVivo    = true;
bool temEscudo   = false;
bool podeCasar   = nivel >= 10 && ouro >= 500.0;
```

### Caractere

```csharp
char direcao  = 'N';  // N=Norte, S=Sul, L=Leste, O=Oeste
char simbolo  = '⚔';  // Suporte a Unicode!
char newline  = '\n'; // Caracteres de escape
char tab      = '\t';
```

---

## String — Textos no jogo

```csharp
string nomeHeroi = "Arthas";
string descricao = "O cavaleiro das trevas";

// String vazia
string vazia1 = "";
string vazia2 = string.Empty; // mais expressivo

// String multilinha (verbatim string)
string mapa = @"
+-------+
|       |
|  @    |
|       |
+-------+
";

// String com interpolação
int nivel = 15;
string status = $"{nomeHeroi} está no nível {nivel}!";
// Resultado: "Arthas está no nível 15!"
```

---

## Tipos especiais

### `object` — O tipo raiz de tudo

```csharp
object qualquerCoisa = 42;
qualquerCoisa = "agora sou uma string";
qualquerCoisa = true;
// Evite usar object — perde as vantagens de tipagem forte
```

### `dynamic` — Tipo resolvido em runtime

```csharp
dynamic magia = "Bola de Fogo";
magia = 9999; // sem erro de compilação
// Use com cuidado — erros só aparecem em tempo de execução!
```

---

## Valores padrão (default values)

Quando um campo é declarado sem valor, recebe o default do tipo:

| Tipo | Default |
|------|---------|
| `int`, `long`, etc. | `0` |
| `float`, `double`, `decimal` | `0.0` |
| `bool` | `false` |
| `char` | `'\0'` |
| `string` | `null` |
| `object` | `null` |

```csharp
int dano = default;   // 0
bool ativo = default; // false
```

---

## Conversão entre tipos

### Implícita (sem perda de dados)

```csharp
int hp = 100;
long hpLong = hp;       // int → long: OK, sem perda
double vida = hp;       // int → double: OK
```

### Explícita (cast — pode perder dados!)

```csharp
double xpGanho = 99.9;
int xpInt = (int)xpGanho;  // 99 — o .9 é perdido!

long hpBoss = 999999L;
int hpNormal = (int)hpBoss; // cuidado com overflow!
```

### Convertendo strings para números

```csharp
string entrada = Console.ReadLine()!;

int opcao     = int.Parse(entrada);        // lança exceção se falhar
double preco  = double.Parse(entrada);

// Versão segura (não lança exceção)
bool ok = int.TryParse(entrada, out int valor);
if (ok)
    Console.WriteLine($"Você escolheu: {valor}");
else
    Console.WriteLine("Entrada inválida!");
```

### Convert — Alternativa ao Parse

```csharp
int nivel    = Convert.ToInt32("15");
double ouro  = Convert.ToDouble("49.99");
bool ativo   = Convert.ToBoolean("true");
string texto = Convert.ToString(42);
```

---

## Exemplo prático: Sistema de loja

```csharp
// Preços com decimal (dinheiro real)
decimal precoEspada  = 150.00m;
decimal precoArmadura = 300.50m;
decimal ouroJogador  = 500.00m;

Console.WriteLine($"Espada:   {precoEspada:C}");   // C = formato moeda
Console.WriteLine($"Armadura: {precoArmadura:C}");
Console.WriteLine($"Seu ouro: {ouroJogador:C}");

decimal total = precoEspada + precoArmadura;
bool podaComprar = ouroJogador >= total;
Console.WriteLine($"Pode comprar tudo? {podaComprar}");
```

---

## 🧪 Exercícios

1. Declare variáveis usando os tipos corretos para: nível (1-99), ouro (com centavos), nome, se está venenado, direção atual
2. Escreva um programa que leia dois números do console e exiba a soma, diferença, produto e divisão
3. Teste o que acontece quando você faz `(int)3.9` vs `Math.Round(3.9)` — qual a diferença?
4. Crie um sistema de "troco" usando `decimal` para calcular a mudança ao comprar um item
