# Primeiros passos

## Requisitos
- Windows 10 ou Windows 11 (64 ou 32 bits).
- Nada para instalar: o app usa o .NET Framework 4, incluído no Windows.
- Não precisa de direitos de administrador.

## Instalação
1. Baixe `LNK-Screen-Manager-x.y.zip` em **Releases** do repositório.
2. Descompacte onde quiser (ex.: `Documentos\Ferramentas`).
3. Execute `LNK Screen Manager.exe`.

### “O Windows protegeu o computador” (SmartScreen)
O exe não é assinado (certificados de assinatura são pagos e este projeto é gratuito). Na primeira execução, o Windows pode mostrar este aviso:
clique em **Mais informações** e depois em **Executar assim mesmo**. Isso só acontece uma vez por arquivo.

Para verificar se o arquivo é autêntico, compare o hash SHA-256 com o informado na release:
```powershell
Get-FileHash "LNK Screen Manager.exe"
```
Você também pode [compilá-lo você mesmo](Compilar-e-contribuir).

## Primeira execução
- A janela abre na página **Telas**, com todos os monitores detectados.
- O idioma e o tema seguem o Windows automaticamente (altere em [Configurações](Configuracoes)).
- Ao fechar a janela (X), o app fica como **ícone perto do relógio**. Clique direito: perfis, telas e HDR; clique esquerdo: reabre a janela.

## Iniciar com o Windows
[Configurações](Configuracoes) → *Iniciar com o Windows*: o app inicia discretamente perto do relógio, pronto para seus perfis e o HDR automático.

## Desinstalar
1. Clique direito no ícone perto do relógio → **Sair**.
2. Se estiver ativo, desative antes *Iniciar com o Windows* (ou remova “LNK Screen Manager” em Gerenciador de Tarefas → Aplicativos de inicialização).
3. Apague o exe e, para remover perfis e configurações, a pasta de dados (`%APPDATA%\LNK Screen Manager`, ou a escolhida nas Configurações) e a chave de registro `HKCU\Software\LNK Screen Manager`, se existir.
