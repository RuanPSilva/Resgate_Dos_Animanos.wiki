# Galeria do Rock 
## Dupla: Leonardo Macêdo - Ruan Pablo

Nessa terceira fase, o Guarda (jogador) tem que ir atrás das araras (5) que o Lobisomen capturou em um Clube de Futebol.

## Link para o Projeto e GamePlay no Drive
- <a href = "https://drive.google.com/drive/folders/1zNq1Amg7sjMQTQAlvKILR2macPo1DOEz?usp=sharing"> Fase 1 - Clube de Futebol (Projeto e GamePlay no Drive)</a>

## Construção do cenário
No cenário utilizamos assets da loja e modelagens feita no Blender.
![Captura de tela 2024-09-13 080501](https://github.com/user-attachments/assets/74baf140-5d7a-4172-9c3d-e0b8f203076b) <br>


## Movimentação
Usamos a as movimentações "padrões" de qualquer jogo e aplicamos no nosso como:

* Movimentação padrão (W, A, S e D)  
* Pulo (barra de espaço) 
* Corrida (Shift Esquerdo).

## Raycast
Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud

![image](https://github.com/user-attachments/assets/6b5b02c3-893b-49f7-b0f1-aa6ecab3fb96)

### Tela de Inicio
Um menu simples, apenas dois botões (iniciar e sair do jogo) e o local da cena como fundo.
![Tela inicial](https://github.com/RuanPSilva/EnredoSp/assets/128431007/a7396677-7c0c-430f-a4a5-7807756c7038)

###  Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/5).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "Shift Esquerdo" (corrida).

![tELA](https://github.com/RuanPSilva/EnredoSp/assets/128431007/9a90af47-3f1c-4c5e-8016-b16ef3cb6315)

### Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"

![image](https://github.com/user-attachments/assets/3d04eefb-9bad-4fa1-bd09-23677ac5bf9f)

### Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

![image](https://github.com/user-attachments/assets/83a91409-56cb-400c-a1c6-ab3c7a34073a)

## Hinge Joint <br>
Usamos o Hinge Joint para fazer uma porta.<br>
![Captura de tela 2024-09-16 102424](https://github.com/user-attachments/assets/16e6ac36-0a75-4226-92f4-f28e4ff2b1d4)


## Lobisomem 
![image](https://github.com/user-attachments/assets/7c4ef397-0bd8-4378-8ef9-7fa7e20be642)

### Movimentação 
Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena e colocamos animações dele andando.

### Música de Perseguição 
Um áudio 3D adicionado ao Lobisomen que aumenta quanto mais chega perto, aumentando a tensão do jogo.

### JumpScare
Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde aparece o Lobisomen gritando com uma animação e emitindo um som alto. Feita com a Timeline do Unity (CutScene)

https://github.com/RuanPSilva/EnredoSp/assets/127630556/d1bc2d3d-f452-483b-a272-0e8490ce10a9




