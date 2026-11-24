# Privacidade

## O que é salvo, e onde
Tudo fica no seu PC, em `%APPDATA%\LNK Screen Manager`:

| Arquivo | Conteúdo |
|---|---|
| `profiles.txt` | Seus perfis (telas ligadas, telas com HDR) |
| `names.txt` | Nomes personalizados das telas |
| `layout.txt` | Posição, resolução e taxa de atualização memorizadas de cada tela |
| `games.txt` | Suas escolhas por jogo e as informações de HDR em cache |
| `settings.ini` | Configurações do app |

A única outra coisa gravada é a entrada de inicialização do Windows (`HKCU\...\Run`), e só se *Iniciar com o Windows* estiver ativado.

## Rede
O app faz **só um tipo** de requisição de rede, e só se *Informações de HDR online* estiver ativado (Configurações → HDR dos jogos):
- para cada jogo da Steam ainda não consultado, ele envia o **ID público da Steam** do jogo para `pcgamingwiki.com` e lê o campo “HDR” da página dele;
- cada jogo é consultado **uma única vez**, e o resultado fica salvo em `games.txt`.

Sem conta, sem estatísticas, sem telemetria, sem verificação de atualizações. Desative *Informações de HDR online* e o app nunca se conecta à internet.

## Jogos
O app lê quais programas estão instalados (manifestos da Steam / Epic, lista de jogos conhecidos do Windows) e qual janela está na frente, só para trocar o HDR. Ele nunca lê a memória dos jogos nem injeta nada neles.
