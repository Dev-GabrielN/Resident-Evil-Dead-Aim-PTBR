# Resident Evil: Dead Aim — Tradução PT-BR (PS2)

**[Baixar a RC2 — ZIP portátil](https://github.com/Dev-GabrielN/Resident-Evil-Dead-Aim-PTBR/releases/download/RC2/DeadAim-PTBR-RC2-portatil.zip)** · [Ver a Release RC2](https://github.com/Dev-GabrielN/Resident-Evil-Dead-Aim-PTBR/releases/tag/RC2)

A RC2 traduz menus, opções, mapas, mensagens, inventário, documentos e parte das legendas de Resident Evil: Dead Aim. As vozes são as originais em inglês. A tradução é parcial. Ainda há trechos sem legenda, falas que precisam de revisão e textos de interface em inglês que podem aparecer durante a campanha.

Projeto independente, sem afiliação com a Capcom. Use sua própria cópia do jogo. O ZIP contém o patch diferencial e o aplicador.

## Tutorial de instalação no Windows

### 1. Baixe e extraia o pacote

Na página da Release RC2, abra **Assets** e baixe `DeadAim-PTBR-RC2-portatil.zip`. No Explorador de Arquivos, clique com o botão direito no ZIP e selecione **Extrair Tudo**. Abra a pasta extraída que contém `DeadAim-PTBR-RC2.dap` e a pasta `aplicador`.

### 2. Separe os pré-requisitos

- **Python 3.11 ou superior.** Instale o Python para Windows pelo site oficial. No PowerShell, `python --version` deve mostrar uma versão 3.11 ou mais recente. [Baixar o Python](https://www.python.org/downloads/windows/)
- **Sua ISO americana de PS2.** Use uma imagem limpa criada a partir do seu próprio disco da edição `SLUS-20669`. Ela tem **2.383.151.104 bytes**. O aplicador confere a edição pelo SHA-256 registrado em `manifesto.json`. [Como extrair a ISO do seu disco](https://pcsx2.net/docs/setup/discs/)
- **PCSX2 com sua própria BIOS de PS2.** A RC2 foi verificada no PCSX2 2.8.2. [Baixar o PCSX2](https://pcsx2.net/downloads/) · [Guia oficial para extrair a BIOS do seu console](https://pcsx2.net/docs/setup/bios/)
- **Espaço para uma segunda ISO.** Reserve pelo menos 2.383.151.104 bytes livres no disco de destino.

### 3. Aplique o patch

Abra o PowerShell na pasta extraída. No Explorador de Arquivos, você pode clicar na barra de endereço, digitar `powershell` e pressionar **Enter** para abrir nessa pasta. No exemplo, `Dead Aim USA.iso` é a sua ISO original e `Dead Aim PT-BR.iso` é o arquivo novo que será criado. Troque os dois caminhos pelos seus. As aspas permitem usar nomes e pastas com espaços.

```powershell
python -B aplicador/apply_delta.py 'DeadAim-PTBR-RC2.dap' 'C:\Jogos\Dead Aim USA.iso' --output 'C:\Jogos\Dead Aim PT-BR.iso'
```

Quando aparecer **ISO verificada**, a aplicação terminou. A ISO original continua no seu caminho de origem. Se a verificação falhar, confira se selecionou uma ISO limpa da edição americana. Se o caminho de saída já contiver outro arquivo, escolha um novo nome para a ISO traduzida.

### 4. Abra o jogo e ligue as legendas

1. No PCSX2, abra **Sistema → Iniciar arquivo** (**System → Start File**) e selecione `Dead Aim PT-BR.iso`, criada no passo anterior.
2. No menu de título do jogo, abra **Opções**, selecione **Legendas** e mude para **Lig.**. Saia das opções e escolha **Novo jogo**.
3. Deixe a cena de abertura seguir até as falas. A confirmação é ver uma legenda em português na parte inferior da tela enquanto as vozes continuam em inglês.

### Se uma cena continuar sem legenda

Confira se **Legendas / Lig.** ficou selecionado e se o PCSX2 abriu a ISO de saída. Se a legenda apareceu na abertura e faltou em uma fala mais adiante, esse trecho pode estar entre as lacunas da RC2. Se quiser, envie um relato com o ponto em que isso ocorreu.

As **legendas das falas** ficam na parte inferior da tela. As **inscrições que fazem parte da imagem do vídeo** podem continuar em inglês mesmo com as legendas ligadas. Ao relatar um problema, diga qual dos dois casos você viu.

## Relatar problemas de tradução

Se vir uma fala sem legenda, um texto em inglês ou uma tradução que precise de revisão, informe a cena ou o menu, o que aconteceu e o texto que apareceu, se houver. Uma captura da tela é opcional. Se o relato revelar a história, comece o título com **[SPOILER]** e deixe os detalhes no corpo da Issue. [Abrir um relato](https://github.com/Dev-GabrielN/Resident-Evil-Dead-Aim-PTBR/issues/new?template=traducao.yml)

## SHA-256 do download

O SHA-256 de `DeadAim-PTBR-RC2-portatil.zip` é `fa573a8d9a0c26d0d4a20bf9dba964b4feb7ba8a070b516af77f0809792aa7eb`. Os hashes da ISO americana, do DAP e da ISO traduzida estão no `manifesto.json` dentro do pacote.
