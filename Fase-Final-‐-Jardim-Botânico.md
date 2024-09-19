# Jardim Botânico de São Paulo 
## Desenvolcedor: João Lucas

Fase irá representar o Jardim Botânico de São Paulo, especificamente em um labirinto de arbustos até uma grande cúpula de vidro, onde é protegida uma das maiores floras do Brasil. Aqui as únicas luzes são da sua lanterna. O objetivo da última fase consiste em resgatar dez animais no grande labirinto para resultar em sua conclusão, contudo não pode ser pego pelo Lobisomem.

## Construção do cenário
No cenário utilizamos assets da loja e modelagens feita no Blender.

![Cenario](1)
![d8e381bb-f024-4b08-9627-94fb48834feb](2)


## Movimentação
Usamos a as movimentações "padrões" de qualquer jogo e aplicamos no nosso como:

* Movimentação padrão (W, A, S e D)  
* Pulo (barra de espaço) 
* Corrida (Shift Esquerdo).
* Abrir portas do Labirinto (F)


## Raycast
Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud

### Tela de Inicio
Um menu simples, apenas dois botões (iniciar e sair do jogo) e o local da cena como fundo.

![Tela inicial](https://github.com/RuanPSilva/EnredoSp/assets/128431007/a7396677-7c0c-430f-a4a5-7807756c7038)

### Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/10).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "R" (corrida).

![tELA](https://github.com/RuanPSilva/EnredoSp/assets/128431007/9a90af47-3f1c-4c5e-8016-b16ef3cb6315)

### Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"

![image](https://github.com/user-attachments/assets/3d04eefb-9bad-4fa1-bd09-23677ac5bf9f)

### Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

![image](https://github.com/user-attachments/assets/83a91409-56cb-400c-a1c6-ab3c7a34073a)


## Hinge Joint <br>
Usamos o Hinge Joint para fazer as portas que estarão presentes dentro do labirinto<br>
![Captura de tela 2024-09-16 102424](https://github.com/user-attachments/assets/16e6ac36-0a75-4226-92f4-f28e4ff2b1d4)


## Lobisomem 
![image](https://github.com/user-attachments/assets/7c4ef397-0bd8-4378-8ef9-7fa7e20be642)

### Movimentação 
Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena.

### Música de Perseguição 
No momento que o jogador entra em uma área de colisão associada ao Lobisomem uma música vai começar a tocar aumentando a tensão do jogo.

### JumpScare
Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde rapidamente o lobisomem vai aparecer na tela acompanhado de um grito.

## Link da GamePlay no youtube

* https://youtu.be/IJKIL2oD7nw



















