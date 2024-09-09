# Clube de Futebol
## Dupla: Leonardo Macêdo - Ruan Pablo

Nessa primeira fase, o Guarda (jogador) tem que ir atrás das Jiboias (5) que o Lobisomen capturou em um Clube de Futebol.

## Link para o Projeto e GamePlay no Drive
- <a href = "https://drive.google.com/drive/folders/1zNq1Amg7sjMQTQAlvKILR2macPo1DOEz?usp=sharing"> Fase 1 - Clube de Futebol (Projeto e GamePlay no Drive)</a>

## Construção do cenário
No cenário utilizamos assets da loja e modelagens feita no Blender.
![Design sem nome (1)](https://github.com/RuanPSilva/EnredoSp/assets/127630556/9c606439-9042-424d-a804-f6b54890fe5a) <br>


## Movimentação
Usamos a as movimentações "padrões" de qualquer jogo e aplicamos no nosso como:

* Movimentação padrão (W, A, S e D)  
* Pulo (barra de espaço) 
* Corrida (tecla R).

## Raycast

Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud

## Tela de Inicio
Um menu simples, apenas dois botões (iniciar e sair do jogo) e o local da cena como fundo.


![Tela inicial](https://github.com/RuanPSilva/EnredoSp/assets/128431007/a7396677-7c0c-430f-a4a5-7807756c7038)

##  Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/5).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "R" (corrida).

![tELA](https://github.com/RuanPSilva/EnredoSp/assets/128431007/9a90af47-3f1c-4c5e-8016-b16ef3cb6315)



## Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"


![Tela derrota](https://github.com/RuanPSilva/EnredoSp/assets/128431007/971e7473-3be5-4ca6-96a3-a450922e4405)


## Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

![Tela Win](https://github.com/RuanPSilva/EnredoSp/assets/128431007/b88bcae1-d01c-451c-b4c4-fe2ef3406209)



# Lobisomem 

### Movimentação 

Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena.

### Música de Perseguição 

No momento que o jogador entra em uma área de colisão associada ao Lobisomem uma música vai começar a tocar aumentando a tensão do jogo.

### JumpScare

Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde rapidamente o lobisomem vai aparecer na tela acompanhado de um grito.

https://github.com/RuanPSilva/EnredoSp/assets/127630556/d1bc2d3d-f452-483b-a272-0e8490ce10a9




