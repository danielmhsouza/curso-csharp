# 💥 Tratamento de Exceções — Quando o Jogo Dá Errado

## O que são exceções?

Exceções são **erros em tempo de execução** — situações inesperadas que o programa não consegue continuar normalmente. Sem tratamento, o programa crasha.

```csharp
// Sem tratamento — crash imediato!
int[] inventario = { 10, 20, 30 };
Console.WriteLine(inventario[5]); // IndexOutOfRangeException: CRASH!

string entrada = "abc";
int nivel = int.Parse(entrada);   // FormatException: CRASH!
```

---

## try / catch / finally

```csharp
try
{
    // Código que PODE lançar exceção
    Console.Write("Digite seu nível: ");
    string entrada = Console.ReadLine()!;
    int nivel = int.Parse(entrada); // pode lançar FormatException

    Console.WriteLine($"Personagem criado no nível {nivel}!");
}
catch (FormatException ex)
{
    // Executado se int.Parse falhar
    Console.WriteLine($"❌ Entrada inválida: '{ex.Message}'");
    Console.WriteLine("Por favor, digite um número.");
}
catch (OverflowException)
{
    // Número muito grande
    Console.WriteLine("❌ Número fora do intervalo aceito!");
}
catch (Exception ex)
{
    // Qualquer outra exceção (catch genérico — coloque por último!)
    Console.WriteLine($"❌ Erro inesperado: {ex.Message}");
}
finally
{
    // Executado SEMPRE — com ou sem exceção
    Console.WriteLine("(Processo de criação finalizado)");
}
```

---

## Exceções comuns no C#

| Exceção | Quando ocorre |
|---------|---------------|
| `NullReferenceException` | Acessar membro de objeto nulo |
| `IndexOutOfRangeException` | Índice fora dos limites do array |
| `FormatException` | Parse inválido (ex: `int.Parse("abc")`) |
| `DivideByZeroException` | Divisão por zero com inteiros |
| `OverflowException` | Valor excede capacidade do tipo |
| `InvalidOperationException` | Operação inválida no estado atual |
| `ArgumentException` | Argumento inválido para método |
| `ArgumentNullException` | Argumento nulo onde não é permitido |
| `FileNotFoundException` | Arquivo não encontrado |
| `IOException` | Erro de entrada/saída |

---

## Lançando exceções — `throw`

```csharp
class Heroi
{
    private int _nivel;

    public int Nivel
    {
        get => _nivel;
        set
        {
            if (value < 1 || value > 99)
                throw new ArgumentOutOfRangeException(
                    nameof(value),
                    value,
                    $"Nível deve estar entre 1 e 99. Recebido: {value}");
            _nivel = value;
        }
    }

    public void EquiparItem(string item)
    {
        if (string.IsNullOrWhiteSpace(item))
            throw new ArgumentNullException(nameof(item), "Item não pode ser nulo ou vazio");

        if (_nivel < 10)
            throw new InvalidOperationException(
                $"Nível insuficiente para equipar '{item}'. Requer nível 10, você tem {_nivel}");

        Console.WriteLine($"✅ {item} equipado!");
    }
}
```

---

## Exceções customizadas

```csharp
// Crie exceções específicas para o seu domínio
class NivelInsuficienteException : Exception
{
    public int NivelAtual     { get; }
    public int NivelNecessario { get; }

    public NivelInsuficienteException(int nivelAtual, int nivelNecessario)
        : base($"Nível insuficiente: você tem {nivelAtual}, precisa de {nivelNecessario}.")
    {
        NivelAtual      = nivelAtual;
        NivelNecessario = nivelNecessario;
    }
}

class ManaInsuficienteException : Exception
{
    public ManaInsuficienteException(int manaAtual, int custoMagia)
        : base($"Mana insuficiente: você tem {manaAtual}, a magia custa {custoMagia}.") { }
}

// Uso
try
{
    var heroi = new Heroi { Nivel = 5 };
    if (heroi.Nivel < 10)
        throw new NivelInsuficienteException(heroi.Nivel, 10);
}
catch (NivelInsuficienteException ex)
{
    Console.WriteLine($"⚠️  {ex.Message}");
    Console.WriteLine($"Faltam {ex.NivelNecessario - ex.NivelAtual} níveis!");
}
```

---

## Padrão TryXxx — Evitando exceções com retorno booleano

```csharp
// Em vez de lançar exceção, retorna bool + out
static bool TentarEntrarNaDungeon(Heroi heroi, Dungeon dungeon, out string mensagem)
{
    if (heroi.Nivel < dungeon.NivelMinimo)
    {
        mensagem = $"Nível insuficiente: {heroi.Nivel}/{dungeon.NivelMinimo}";
        return false;
    }

    if (!heroi.TemChave && dungeon.RequereChave)
    {
        mensagem = "Você precisa de uma Chave do Dungeon!";
        return false;
    }

    mensagem = "Entrada liberada!";
    return true;
}

// Uso limpo — sem try/catch para fluxo esperado
if (TentarEntrarNaDungeon(heroi, dungeon, out string msg))
    Console.WriteLine($"✅ {msg}");
else
    Console.WriteLine($"❌ {msg}");
```

---

## `when` — Filtro em catch

```csharp
try
{
    int dano = int.Parse(Console.ReadLine()!);
}
catch (FormatException ex) when (ex.Message.Contains("null"))
{
    Console.WriteLine("Entrada nula detectada!");
}
catch (FormatException)
{
    Console.WriteLine("Formato inválido!");
}
```

---

## 🧪 Exercícios

1. Crie um sistema de input seguro: `LerInteiro(string prompt, int min, int max)` que trata FormatException e valida o range
2. Implemente `ComprarItem(Heroi heroi, Item item)` que lança `OuroInsuficienteException` e `InventarioCheioException`
3. Crie um "logger de erros" que captura exceções, as salva em lista, e continua o programa
4. **Desafio**: Implemente um analisador de arquivo de save: trate cada possível problema (arquivo inexistente, formato inválido, dados corrompidos) com mensagens de erro amigáveis
