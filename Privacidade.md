# Privacidade

## O que é salvo, e onde
Tudo fica no seu PC. Por padrão, a pasta de dados é `%APPDATA%\LNK Screen Manager` (ou seja `C:\Users\<você>\AppData\Roaming\LNK Screen Manager`):

| Arquivo | Conteúdo |
|---|---|
| `settings.ini` | Configurações do app |
| `profiles.txt` | Seus perfis (telas ligadas, telas com HDR) |
| `names.txt` | Nomes personalizados das telas |
| `layout.txt` | Posição, resolução e taxa de atualização memorizadas de cada tela |
| `games.txt` | Suas escolhas por jogo e as informações de HDR em cache |
| `hdr-auto.log` | Registro do HDR automático: jogos detectados, HDR ligado / desligado, busca de informações de HDR |
| `hdr-sessions.txt` | Jogos em andamento (temporário, para desligar o HDR mesmo após um reinício) |

### Alterar o local
*Configurações → Ações → Pasta de dados → Gerenciar*:
- **Abrir a pasta** abre a pasta de dados atual.
- **Alterar local…** move todos os arquivos para a pasta escolhida (uma subpasta `LNK Screen Manager` é criada nela, a menos que a pasta já tenha esse nome). Os arquivos são copiados, verificados e depois removidos da pasta antiga.
- **Voltar ao local padrão** os devolve para `%APPDATA%\LNK Screen Manager`.

Se a pasta escolhida não estiver disponível (unidade desconectada), o app usa o local padrão enquanto isso.

### Registro do Windows
O app grava apenas dois valores no registro, ambos na sua conta de usuário (`HKCU`):
- `HKCU\Software\LNK Screen Manager` → `DataFolder`: a pasta de dados escolhida, só se você a alterou;
- a entrada de inicialização do Windows `HKCU\...\Run`, só se *Iniciar com o Windows* estiver ativado.

## Rede
O app faz **só um tipo** de requisição de rede, e só se *Informações de HDR online* estiver ativado (Configurações → HDR dos jogos):
- para cada jogo ainda não consultado, ele envia para `pcgamingwiki.com` o **ID público da Steam** (jogos da Steam) ou o **título** (outras lojas), e lê o campo “HDR” da página dele;
- cada jogo é consultado **uma única vez**, e o resultado fica salvo em `games.txt`.

Sem conta, sem estatísticas, sem telemetria, sem verificação de atualizações. Desative *Informações de HDR online* e o app nunca se conecta à internet.

## Jogos
O app lê quais programas estão instalados (dados das lojas: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; lista de jogos conhecidos do Windows) e qual janela está na frente, só para trocar o HDR. Ele nunca lê a memória dos jogos nem injeta nada neles.
