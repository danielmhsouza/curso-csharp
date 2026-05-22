# 🎛️ Switch — O Painel de Controle do Jogo

## O problema do if/else em cascata

Quando você tem muitas opções, o `if/else` fica verboso:

```csharp
// Funciona, mas fica feio com muitas opções...
if (opcao == "1") { ... }
else if (opcao == "2") { ... }
else if (opcao == "3") { ... }
else if (opcao == "4") { ... }
else { ... }
```

O `switch` resolve isso de forma mais limpa.

---

## Switch clássico

```csharp
Console.WriteLine("Escolha sua classe:");
Console.WriteLine("1. Guerreiro  2. Mago  3. Arqueiro  4. Paladino");
string opcao = Console.ReadLine()!;

switch (opcao)
{
    case "1":
        Console.WriteLine("⚔️  Guerreiro! +20 Força, +10 Defesa");
        break;
    case "2":
        Console.WriteLine("🔥 Mago! +20 Magia, +50 Mana");
        break;
    case "3":
        Console.WriteLine("🏹 Arqueiro! +15 Destreza, +10 Velocidade");
        break;
    case "4":
        Console.WriteLine("🛡️  Paladino! +10 Força, +15 Defesa, +10 Sagrado");
        break;
    default:
        Console.WriteLine("❓ Classe desconhecida. Escolhendo Guerreiro...");
        break;
}
```

> ⚠️ O `break` é **obrigatório** ao final de cada `case` no switch clássico (diferente de algumas outras linguagens).

---

## Múltiplos cases para o mesmo bloco

```csharp
string elemento = "Fogo";

switch (elemento)
{
    case "Fogo":
    case "Chama":
    case "Inferno":
        Console.WriteLine("🔥 Elemento de Fogo detectado!");
        break;

    case "Água":
    case "Gelo":
    case "Névoa":
        Console.WriteLine("💧 Elemento de Água/Gelo detectado!");
        break;

    default:
        Console.WriteLine("✨ Elemento neutro");
        break;
}
```

---

## Switch Expression (C# 8+) — A versão moderna

Mais concisa e retorna um valor diretamente:

```csharp
string opcao = "2";

string nomeClasse = opcao switch
{
    "1" => "Guerreiro",
    "2" => "Mago",
    "3" => "Arqueiro",
    "4" => "Paladino",
    _   => "Desconhecido"   // _ é o "default" no switch expression
};

Console.WriteLine($"Você escolheu: {nomeClasse}");
```

---

## Switch com tipos (type pattern)

```csharp
object recompensa = 150; // pode ser int, string, etc.

string descricao = recompensa switch
{
    int ouro       => $"💰 Você ganhou {ouro} de ouro!",
    string item    => $"🗡️  Você encontrou: {item}",
    double xp      => $"⭐ Você ganhou {xp} XP!",
    null           => "🚫 Sem recompensa",
    _              => "❓ Recompensa misteriosa"
};

Console.WriteLine(descricao);
```

---

## Switch com when (guardas/condições)

```csharp
int hp = 30;

string alerta = hp switch
{
    <= 0            => "💀 Morto",
    <= 20           => "❤️‍🔥 CRÍTICO — use poção!",
    <= 50           => "🧡 HP Baixo",
    <= 75           => "💛 HP Moderado",
    _               => "💚 HP Cheio"
};

Console.WriteLine(alerta);
```

### Com `when` explícito para condições complexas:

```csharp
int nivel = 15;
bool temEquipe = true;

string acesso = (nivel, temEquipe) switch
{
    (>= 30, true)  => "✅ Dungeon Final desbloqueada!",
    (>= 30, false) => "⚠️  Nível OK, mas precisa de equipe",
    (>= 10, true)  => "✅ Dungeon Intermediária liberada",
    _ when nivel < 5 => "❌ Nível muito baixo",
    _              => "🔒 Continue treinando"
};

Console.WriteLine(acesso);
```

---

## Exemplo completo: Sistema de batalha com switch

```csharp
int turno = 1;

while (turno <= 3)
{
    Console.Clear();
    Console.WriteLine($"=== TURNO {turno} ===");
    Console.WriteLine("1. Atacar  2. Defender  3. Magia  4. Item");
    Console.Write("Ação: ");
    string acao = Console.ReadLine()!;

    (string mensagem, int efeito) = acao switch
    {
        "1" => ("⚔️  Ataque físico!", 25),
        "2" => ("🛡️  Posição defensiva (+15 defesa)", 0),
        "3" => ("🔥 Bola de Fogo!", 40),
        "4" => ("🧪 Usou Poção (+50 HP)", -50), // negativo = cura
        _   => ("❓ Ação inválida, turno perdido", 0)
    };

    Console.WriteLine(mensagem);
    if (efeito > 0) Console.WriteLine($"Inimigo tomou {efeito} de dano!");
    else if (efeito < 0) Console.WriteLine($"Você se curou em {-efeito} HP!");

    turno++;
    Console.ReadKey();
}
```

---

## 🧪 Exercícios

1. Crie um menu de loja com switch: o jogador pode comprar Espada (100g), Armadura (200g), Poção (30g) ou sair
2. Use switch expression para converter uma letra de classe (`G`, `M`, `A`) no nome completo + stats
3. Implemente um "sistema de fraqueza elemental": Fogo > Planta > Água > Fogo (cada um dobra o dano contra o fraco)
4. **Desafio**: Crie um mini-dungeon com switch onde cada sala tem diferentes saídas (Norte, Sul, Leste, Oeste)
