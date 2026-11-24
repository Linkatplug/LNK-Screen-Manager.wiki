# Compilar e contribuir

## Compilar
Sem Visual Studio, sem SDK, sem NuGet: o projeto é compilado com o compilador C# que vem com o Windows (.NET Framework 4).

```
git clone https://git.linkatplug.be/linkatplug/LNK-Screen-Manager.git
cd LNK-Screen-Manager
build.bat
```
O `build.bat` compila uma primeira vez, gera o ícone e o logo em `assets\` e depois produz `LNK Screen Manager.exe` com o ícone embutido.

> O compilador é C# 5: não use sintaxe mais recente (interpolação `$"..."`, `?.`, membros `=>`, `nameof`, etc.).

## Estrutura do projeto
| Arquivo | Função |
|---|---|
| `src\Core.cs` | API de vídeo do Windows (CCD): lista de telas, ligar/desligar, HDR, disposição memorizada, perfis, nomes, pasta de dados |
| `src\Games.cs` | Detecção de jogos (Steam, Epic, Windows), consulta ao PCGamingWiki, monitoramento do HDR automático, “Jogar em HDR” |
| `src\App.cs` | Ícone perto do relógio, ações, configurações, inicialização, linha de comando, ponto de entrada |
| `src\Pages.cs` | Janela principal, menu lateral, páginas Telas / Jogos / Configurações |
| `src\Ui.cs` | Tema (escuro / claro), animações, logo, controles, menus, diálogos |
| `src\Lang.cs` | Traduções |

## Adicionar ou corrigir um idioma
Todos os textos estão em `src\Lang.cs`. O texto em francês é a chave; cada linha traz as versões em inglês, alemão, espanhol, italiano e português:
```csharp
{ "Écrans", R("Screens", "Bildschirme", "Pantallas", "Schermi", "Telas") },
```
Para adicionar um idioma: inclua o código e o nome no topo (`Codes`, `Native`), adicione uma coluna em `R(...)` e preencha.

## Princípios
- **0 % de CPU em repouso**: nenhum temporizador ou verificação enquanto nada acontece (o temporizador de animação só roda durante um movimento).
- **A janela só existe enquanto está aberta**; fechada, ela é destruída e a memória devolvida ao Windows.
- **Sem dependências**, um único exe pequeno.

## Relatar um bug
Abra uma issue no repositório com sua versão do Windows, seus monitores (modelo, com ou sem HDR) e o que você esperava.
