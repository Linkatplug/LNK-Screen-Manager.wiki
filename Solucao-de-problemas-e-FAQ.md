# Solução de problemas e FAQ

## Uma tela não voltou / a disposição está errada
Pressione **Win + P → Estender**: o Windows religa todas as telas. Depois use *Ligar todas* no app para que ele memorize a disposição de novo.

## O HDR continua ativo depois de sair de um jogo
Abra `hdr-auto.log` na pasta de dados (*Configurações → Pasta de dados → Gerenciar → Abrir a pasta*; por padrão `%APPDATA%\LNK Screen Manager`): cada início, fechamento e mudança de HDR fica registrado (ex.: “HDR já ativo no início, mantido”). Desde a versão 1.4.2, se o app foi reiniciado durante um jogo, ele retoma o jogo ou desativa o HDR ao iniciar.

## O HDR não ativa
- O monitor precisa suportar HDR (um traço — na coluna HDR significa que não).
- A tela precisa estar ligada.
- Atualize o driver de vídeo; alguns monitores exigem ativar o HDR no próprio menu.
- Em versões antigas do Windows 10, o app usa automaticamente o método de HDR antigo.

## Um jogo continua em SDR com o HDR automático
Alguns jogos só verificam o HDR ao iniciar. Use o **atalho “Jogar em HDR”** (clique direito no jogo na página Jogos): o HDR é ativado antes de o jogo iniciar.

## Falta um jogo na página Jogos
Clique em **Atualizar** na página Jogos, ou adicione-o com **Adicionar um jogo** (escolha o `.exe`).

## Um jogo mostra “HDR desconhecido”
O PCGamingWiki ainda não tem a informação. Se o jogo suporta HDR, basta ativar o interruptor dele.

## Aviso de segurança (SmartScreen / antivírus)
O exe não é assinado. Veja [Primeiros passos](Primeiros-passos). Você pode verificar o hash SHA-256 ou [compilá-lo você mesmo](Compilar-e-contribuir).

## O app não inicia com o Windows
Verifique [Configurações](Configuracoes) → *Iniciar com o Windows*, e em Gerenciador de Tarefas → *Aplicativos de inicialização* “LNK Screen Manager” deve estar habilitado. Se você moveu o exe, abra-o uma vez: o caminho de inicialização é atualizado sozinho.

## Restaurar tudo
Feche o app (clique direito no ícone perto do relógio → Sair) e apague a pasta de dados (`%APPDATA%\LNK Screen Manager`, ou a escolhida nas Configurações) e a chave de registro `HKCU\Software\LNK Screen Manager`, se existir.

## FAQ
**É seguro com anti-cheat?** Sim. O app nunca mexe nos processos dos jogos; só altera a configuração de tela do Windows, exatamente como o app Configurações.

**Consome recursos em segundo plano?** Cerca de 2–4 MB de RAM e 0 % de CPU em repouso. Sem verificação contínua: o Windows o avisa.

**Notebooks, várias placas de vídeo, docks USB?** Sim — ele usa a API de vídeo padrão do Windows, a mesma do app Configurações.

**Windows 7 / 8?** Não, só Windows 10 ou 11.

**Onde ficam meus dados?** Veja [Privacidade](Privacidade).
