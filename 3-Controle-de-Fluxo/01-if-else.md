# 🔀 If / Else — Tomando Decisões no Dungeon

## A estrutura mais fundamental do código

Todo jogo é uma série de decisões: *"Se o herói tem HP baixo, cura. Se o inimigo está morto, vai para o próximo. Se o jogador escolheu a opção 1, ataca."*

```csharp
int hp = 45;

if (hp <= 0)
{
    Console.WriteLine("💀 Game Over!");
}
```

---

## If / Else

```csharp
int hp = 45;
int hpMaximo = 100;

if (hp > hpMaximo * 0.5)
{
    Console.WriteLine("❤️  Status: Saudável");
}
else
{
    Console.WriteLine("🩸 Status: Em perigo — use uma poção!");
}
```

---

## If / Else If / Else — Múltiplas condições

```csharp
int hp = 30;

if (hp > 75)
{
    Console.ForegroundColor = ConsoleColor.Green;
    Console.WriteLine("❤️  HP: Ótimo");
}
else if (hp > 50)
{
    Console.ForegroundColor = ConsoleColor.Yellow;
    Console.WriteLine("💛 HP: Bom");
}
else if (hp > 25)
{
    Console.ForegroundColor = ConsoleColor.DarkYellow;
    Console.WriteLine("🧡 HP: Baixo — cuidado!");
}
else
{
    Console.ForegroundColor = ConsoleColor.Red;
    Console.WriteLine("❤️‍🔥 HP: CRÍTICO — use poção agora!");
}

Console.ResetColor();
```

---

## Condições compostas

```csharp
int nivel     = 8;
int ouro      = 200;
bool temChave = true;

// AND — todas as condições precisam ser verdadeiras
if (nivel >= 10 && ouro >= 100 && temChave)
{
    Console.WriteLine("🚪 Você pode entrar na Dungeon das Sombras!");
}
else if (nivel < 10)
{
    Console.WriteLine($"⚠️  Nível insuficiente! Você é {nivel}/10.");
}
else if (!temChave)
{
    Console.WriteLine("🔑 Você precisa de uma Chave das Sombras.");
}
else
{
    Console.WriteLine("💰 Ouro insuficiente para pagar a entrada.");
}
```

---

## If de linha única (sem chaves)

```csharp
// Permitido quando o corpo tem apenas UMA instrução
if (hp <= 0)
    Console.WriteLine("Game Over!");

// ⚠️ Cuidado — isso é um bug clássico!
if (hp <= 0)
    Console.WriteLine("Game Over!");
    nivel = 0;  // SEMPRE executa, independente do if!
```

> 💡 **Recomendação**: Sempre use chaves `{}`, mesmo para corpos com uma linha. Evita bugs sutis.

---

## Operador ternário — If em uma linha

```csharp
int hp = 45;

// Forma longa
string status;
if (hp > 50)
    status = "Saudável";
else
    status = "Em perigo";

// Forma curta com ternário
string status2 = hp > 50 ? "Saudável" : "Em perigo";

Console.WriteLine($"Status: {status2}");
```

---

## Exemplo completo: Menu do jogo

```csharp
Console.WriteLine("=== MENU ===");
Console.WriteLine("1. Atacar");
Console.WriteLine("2. Usar Poção");
Console.WriteLine("3. Fugir");
Console.Write("Escolha: ");

string entrada = Console.ReadLine()!;

if (entrada == "1")
{
    int dano = 25;
    Console.WriteLine($"⚔️  Você atacou causando {dano} de dano!");
}
else if (entrada == "2")
{
    int cura = 50;
    int hp = 45;
    hp = Math.Min(hp + cura, 100); // não passa do máximo
    Console.WriteLine($"🧪 Você se curou! HP: {hp}/100");
}
else if (entrada == "3")
{
    bool conseguiuFugir = new Random().Next(2) == 0; // 50% de chance
    if (conseguiuFugir)
        Console.WriteLine("💨 Você fugiu com sucesso!");
    else
        Console.WriteLine("❌ Fuga falhou! O monstro bloqueou sua saída.");
}
else
{
    Console.WriteLine("❓ Opção inválida.");
}
```

---

## Null check — Evitando NullReferenceException

```csharp
string? nomeJogador = Console.ReadLine(); // string? = pode ser null

// Verifica antes de usar
if (nomeJogador != null)
{
    Console.WriteLine($"Bem-vindo, {nomeJogador}!");
}

// Forma moderna com is
if (nomeJogador is not null)
{
    Console.WriteLine($"Bem-vindo, {nomeJogador}!");
}

// Operador null-coalescing: ?? (se for null, usa o valor padrão)
string nome = nomeJogador ?? "Herói Anônimo";
Console.WriteLine($"Bem-vindo, {nome}!");
```

---

## 🧪 Exercícios

1. Crie um sistema de classificação de personagem por nível:
   - Nível 1-5: Novato, 6-15: Aventureiro, 16-30: Veterano, 31-50: Lendário, 51+: Mítico

2. Implemente a lógica de "pode atacar com magia?": o personagem precisa ser Mago, ter mana >= 30 e não estar silenciado

3. Crie um "sistema de dano": se o ataque > defesa, o alvo toma dano; se ataque == defesa, é bloqueado; se ataque < defesa, o atacante toma dano de ricochete

4. **Desafio**: Faça um mini quiz com 3 perguntas sobre RPG, contando acertos e exibindo um resultado final
