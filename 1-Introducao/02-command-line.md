# ⌨️ Dominando o Terminal — .NET CLI

## O `dotnet` CLI — Sua Espada Mágica

O `dotnet` é a ferramenta de linha de comando do .NET. Com ela você cria, compila e executa projetos sem precisar da IDE.

Verifique a instalação:
```bash
dotnet --version
# Saída esperada: 10.0.x (ou a versão instalada)
```

---

## Criando um projeto

```bash
# Criar um Console App (nosso tipo favorito — perfeito para jogos de texto!)
dotnet new console -n DungeonGame

# Ver todos os templates disponíveis
dotnet new list
```

### Estrutura criada

```
DungeonGame/
├── DungeonGame.csproj   ← Configurações do projeto
├── Program.cs            ← Seu código entra aqui
└── obj/                  ← Arquivos de build (ignore)
```

---

## Comandos do dia a dia

```bash
cd DungeonGame

dotnet run          # Compila e executa
dotnet build        # Apenas compila (sem executar)
dotnet watch run    # Re-executa automaticamente ao salvar (hot reload!)
dotnet clean        # Remove arquivos de build
```

> 💡 Use `dotnet watch run` enquanto estiver desenvolvendo — cada vez que salvar, o jogo reinicia automaticamente!

---

## O arquivo `.csproj`

É o arquivo de configuração do projeto (como um `package.json` do Node ou `pom.xml` do Java):

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

| Tag | Significado |
|-----|-------------|
| `OutputType>Exe` | Gera um executável |
| `TargetFramework` | Versão do .NET |
| `Nullable>enable` | Ativa verificação rigorosa de nulos |
| `ImplicitUsings>enable` | Importa namespaces comuns automaticamente |

---

## Gerenciando pacotes com NuGet

NuGet é o repositório de pacotes do .NET — como uma loja de power-ups para o seu projeto:

```bash
# Adicionar um pacote
dotnet add package Spectre.Console    # Console com cores e tabelas

# Remover um pacote
dotnet remove package Spectre.Console

# Listar pacotes instalados
dotnet list package
```

### Pacotes úteis para jogos de console

| Pacote | Para que serve |
|--------|----------------|
| `Spectre.Console` | Tabelas, cores, prompts interativos |
| `Newtonsoft.Json` | Serialização JSON (salvar partidas) |
| `System.Text.Json` | JSON nativo do .NET (recomendado) |

---

## Executando com argumentos

```bash
# Passar argumentos para o programa
dotnet run -- --modo=facil --nome=Arthas

# No código, acessar via args
string[] args = args; // disponível automaticamente
```

---

## Estrutura de múltiplos projetos (Soluções)

Para projetos maiores, você pode ter uma **solution** com vários projetos:

```bash
dotnet new sln -n RPGGame
dotnet new console -n RPGGame.Core
dotnet new console -n RPGGame.UI
dotnet sln add RPGGame.Core/RPGGame.Core.csproj
dotnet sln add RPGGame.UI/RPGGame.UI.csproj
```

---

## 🧪 Exercícios

1. Verifique a versão do .NET instalada no seu computador
2. Crie um projeto chamado `DungeonGame`
3. Execute com `dotnet run` e confirme a saída padrão
4. Abra o `.csproj` e entenda cada linha
5. Tente `dotnet watch run` e modifique o `Program.cs` enquanto roda

---

> 💡 **Atalho**: `dotnet run` dentro da pasta do projeto funciona sem precisar especificar o arquivo `.csproj`.
