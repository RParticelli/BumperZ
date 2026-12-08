# BumperZ

Bate-bate arcade para celular, desenvolvido em **Unity e C#**. O jogador enfrenta cinco bots em uma arena suspensa. As partidas giram em torno de posicionamento, colisões e poderes como escudo, giro e furacão.

![BumperZ, bate-bate em arena](https://rodrigoparticelli.com.br/wp-content/plugins/RodrigoParticelli/assets/img/bumperz-game-v10.png)

[Mais imagens no portfólio](https://rodrigoparticelli.com.br/games/)

## Como abrir no Unity

1. Clone o repositório com `git clone https://github.com/RParticelli/BumperZ.git`.
2. No Unity Hub, adicione a pasta `BumperZ` como projeto local. A versão registrada é **Unity 6000.5.6f1**.
3. Abra a cena [`Assets/Scenes/Main.unity`](Assets/Scenes/Main.unity) e pressione **Play**. No Editor, use as setas para dirigir e `Espaço` para usar o poder coletado.

## Onde começar a leitura do código

| Arquivo | O que encontrar |
| --- | --- |
| [`BumperCarMotor.cs`](Assets/Scripts/BumperCarMotor.cs) | Aceleração, direção, aderência e resposta a colisões. |
| [`BumperMobileInput.cs`](Assets/Scripts/BumperMobileInput.cs) | Leitura dos gestos na tela e conversão em comandos de direção. |
| [`BumperBot.cs`](Assets/Scripts/BumperBot.cs) | Seleção de alvos e direção dos oponentes. |
| [`BumperGame.cs`](Assets/Scripts/BumperGame.cs) | Construção da arena e lógica da partida. |

Após certos impactos, o motor suspende a aceleração por um breve período. Isso dá espaço para o impulso da colisão deslocar o carrinho antes que o controle do jogador volte a aplicar força.

## Builds mobile

O [`codemagic.yaml`](codemagic.yaml) configura dois fluxos. O de iOS gera um build assinado para distribuição interna via TestFlight. O de Android gera um Android App Bundle assinado. O [guia do Codemagic](CODEMAGIC_SETUP.md) descreve os pré-requisitos de cada fluxo.
