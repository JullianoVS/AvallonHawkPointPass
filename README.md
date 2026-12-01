# Avallon Hawk Point Pass

Visualizador para ajudar a construir a ponte no Hawk Point. Ele lê a tela, identifica os pilares e o porco, calcula a distância até o próximo pilar e mostra por cima do jogo onde soltar a peça.

Ele só observa a tela, como o OBS faz. Não lê a memória do jogo, não envia cliques ou teclas e não joga por você.

## Download

Baixe o `AvallonHawkPointPass.exe` na aba [Releases](../../releases) e execute. Não precisa instalar Python.

## Requisitos

- Windows 10 (versão 2004 ou superior) ou Windows 11
- Jogo em janela sem bordas ou tela cheia sem bordas

## Atenção

- Não funciona com o OBS aberto, porque ambos usam a captura de tela.
- Em tela cheia exclusiva, a guia não aparece.

## Teclas

- **F9:** mostra ou oculta a guia
- **F10:** fecha o programa

## Configurações

No menu inicial você pode ajustar:

- **Monitor do jogo:** a tela onde o jogo está
- **Capturar só uma área:** para jogo em janela, informe X, Y, largura e altura em pixels
- **Atualização:** taxa de leitura da tela (valores menores usam menos processamento)
- **Altura por pixel:** inclinação da régua, caso a linha fique alta ou baixa demais
- **Espessura da guia** e **linha de status:** aparência

As configurações ficam salvas em `settings.json`, ao lado do programa.

## Limitações

A regra de subida da ponte (altura por pixel) ainda está em calibração. Se a linha não bater com o pulo no jogo, ajuste esse valor no menu e avise para ajustarmos o padrão.

## Antivírus

Programas criados com PyInstaller que capturam a tela podem ser marcados como suspeitos pelo Windows Defender. Se acontecer, use "Mais informações" e "Executar assim mesmo".
