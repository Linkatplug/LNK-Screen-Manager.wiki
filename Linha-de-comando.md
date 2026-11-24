# Linha de comando

Todas as opções funcionam a partir de um atalho, um script, um botão do Stream Deck, uma tarefa agendada, etc.

| Comando | Efeito |
|---|---|
| `"LNK Screen Manager.exe"` | Abre a janela (ou traz para a frente a que já está aberta). |
| `"LNK Screen Manager.exe" --tray` | Inicia minimizado perto do relógio (usado por *Iniciar com o Windows*). |
| `"LNK Screen Manager.exe" --profile "Jogo"` | Aplica um perfil sem abrir a janela. |
| `"LNK Screen Manager.exe" --play "steam:1091500"` | Ativa o HDR, inicia o jogo e desativa o HDR quando ele fecha. |
| `"LNK Screen Manager.exe" --all-on` | Religa todas as telas. |
| `"LNK Screen Manager.exe" --list > telas.txt` | Grava as telas e seu estado em um arquivo (para scripts). |

## Observações
- Os nomes de perfil não diferenciam maiúsculas e minúsculas.
- As chaves de jogo para `--play` têm a forma `steam:<appid>`, `epic:<AppName>` ou `exe:<caminho>`. O mais fácil: clique direito em um jogo → **atalho “Jogar em HDR”**, e veja o destino do atalho.
- Se o app já estiver perto do relógio, ele se atualiza depois de um comando.
- Se uma tela ficar num estado errado: **Win + P → Estender** religa todas as telas.
