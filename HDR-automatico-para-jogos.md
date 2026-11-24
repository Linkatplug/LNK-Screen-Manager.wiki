# HDR automático para jogos

Quando um jogo compatível com HDR é iniciado, a tela dele muda para HDR automaticamente. Quando o jogo fecha, o HDR volta ao estado anterior.

## Como funciona
1. **Os jogos são detectados** automaticamente:
   - suas bibliotecas da **Steam** (todos os discos),
   - os jogos da **Epic Games**, **GOG**, **Xbox / PC Game Pass**, **EA app**, **Ubisoft Connect**, **Battle.net**, **Amazon Games** e **Riot**,
   - os jogos já **reconhecidos pelo Windows** (Game Bar),
   - os jogos **adicionados por você** (*Adicionar um jogo* → escolher o jogo enquanto ele roda, ou o `.exe`).
2. A **informação de HDR** de cada jogo é lida uma única vez no [PCGamingWiki](https://www.pcgamingwiki.com) — pelo ID na Steam, pelo título exato nas outras lojas (*HDR nativo*, *HDR (limitado)*, *sem HDR*, *HDR desconhecido*). Jogos com HDR vêm ativados por padrão.
3. Quando a **janela do jogo vem para a frente**, o LNK ativa o HDR na tela em que ela aparece.
4. Quando o jogo **fecha**, o HDR é desativado — só se foi o LNK que o ativou. Se você mesmo ativou o HDR, ele não mexe.

Launchers são tratados: se um launcher inicia o jogo de verdade e depois fecha, o HDR continua ativo até o próprio jogo fechar (o LNK espera alguns segundos e acompanha o novo processo).

## A página “Jogos”
- Interruptor **HDR automático** (canto superior direito): liga ou desliga toda a função.
- **Filtros**: *Todos*, *HDR auto* (jogos que vão mudar), *A verificar* (jogos sem informação de HDR — você decide).
- Cada jogo tem seu interruptor. Alterá-lo marca o jogo como *manual* (sua escolha prevalece sobre o PCGamingWiki).
- **Clique direito** em um jogo: atalho “Jogar em HDR”, abrir a pasta do jogo, voltar a seguir o PCGamingWiki, remover da lista (jogos adicionados manualmente).
- Botão **Atualizar**: procura jogos recém-instalados.

## Qual tela?
[Configurações](Configuracoes) → *Tela a mudar para HDR*:
- **Tela do jogo** (padrão): a tela em que aparece a janela do jogo,
- ou uma **tela fixa** (ex.: sempre o seu monitor principal de jogos).

## Atalho “Jogar em HDR”
Alguns jogos só verificam o HDR ao iniciar: se o HDR for ativado depois que a janela aparece, eles ficam em SDR até a próxima vez. Para esses, use o **atalho “Jogar em HDR”** (clique direito no jogo). Ele ativa o HDR **primeiro**, depois inicia o jogo (pela Steam / Epic quando necessário) e desativa o HDR quando o jogo fecha.

## Bom saber
- Sem verificação contínua: o Windows avisa o app quando uma janela vem para a frente, então o HDR automático usa **0 % de CPU** enquanto nada acontece.
- **Seguro com anti-cheat**: o app não injeta nada nos jogos nem lê a memória deles; só altera a configuração de tela do Windows.
- A troca de HDR leva cerca de meio segundo.
- O PCGamingWiki é feito pela comunidade: jogos pequenos costumam aparecer como “desconhecido”. Ative-os você mesmo se suportarem HDR.
