
## Dupla: Gabriel Faria e Pedro Ferraz

### Essa fase se passa em Paranapiacaba, em uma estação de trem abandonada. Aqui as únicas luzes são da sua lanterna e do luar, resgate o "veado - madeiro" sem ser pego pelo Lobisomem.

### Fotos da tela do jogo 

![Cenario](https://github.com/RuanPSilva/EnredoSp/assets/128431007/3733e5b7-432b-4139-8c69-121e231f8065)

## Movimentação
Usamos a as movimentações "padrões" de qualquer jogo e aplicamos no nosso como:

* Movimentação padrão (W, A, S e D)  
* Pulo (barra de espaço) 
* Corrida (Shift Esquerdo).

## Raycast

Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud

![Tela inicial](https://github.com/RuanPSilva/EnredoSp/assets/128431007/a7396677-7c0c-430f-a4a5-7807756c7038)

##  Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/5).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "Shift Esquerdo" (corrida).

![tELA](https://github.com/RuanPSilva/EnredoSp/assets/128431007/9a90af47-3f1c-4c5e-8016-b16ef3cb6315)



## Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"


![Tela derrota](https://github.com/RuanPSilva/EnredoSp/assets/128431007/971e7473-3be5-4ca6-96a3-a450922e4405)


## Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

![Tela Win](https://github.com/RuanPSilva/EnredoSp/assets/128431007/b88bcae1-d01c-451c-b4c4-fe2ef3406209)



# Lobisomem 

### Movimentação 

Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena e colocamos animações dele andando.

### Música de Perseguição 

Um áudio 3D adicionado ao Lobisomen que aumenta quanto mais chega perto, aumentando a tensão do jogo.

### JumpScare

Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde aparece o Lobisomen gritando com uma animação e emitindo um som alto. Feita com a Timeline do Unity (CutScene)

## Link da GamePlay no youtube

* https://youtu.be/IJKIL2oD7nw

## Link para projeto no drive

* https://drive.google.com/file/d/1rDlCwa2CCvdQqrRERh6qCTRWG3tNDLDz/view?usp=drive_link

