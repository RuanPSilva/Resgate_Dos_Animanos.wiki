# Galeria do Rock 
## Dupla: Leonardo Macêdo - Ruan Pablo

Nessa terceira fase, o Guarda (jogador) tem que ir atrás das araras (5) que o Lobisomen capturou na Galeria Do Rock.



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


###  Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/5).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "Shift Esquerdo" (corrida).
### Distância
Calcula a distância do animal mais próximo do Player e mostra na tela.
![Captura de tela 2024-09-16 100859](https://github.com/user-attachments/assets/74caf952-54e5-4f59-8a6f-12f04058a5c2)



### Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"

![image](https://github.com/user-attachments/assets/3d04eefb-9bad-4fa1-bd09-23677ac5bf9f)

### Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

![image](https://github.com/user-attachments/assets/83a91409-56cb-400c-a1c6-ab3c7a34073a)

### Porta 
Ao chegar na área de colisão e clicar 'F' ela abre.<br>
![image](https://github.com/user-attachments/assets/3ae4bed1-1567-4b02-bda8-66474f885e02)

### Sustos aleatórios
Adicionamos cubos invisíveis pelo mapa, que ao colidir ativa um pequeno susto.
![WhatsApp Image 2024-09-19 at 16 50 37](https://github.com/user-attachments/assets/3cecb192-d375-4fe3-b319-f1d866cc4993)

### Fixed Joint
Usamos o Fixed Joint para grudar a lanterna na câmera principal, para que ao rotacionar a câmera a lanterna vai junto.
![image](https://github.com/user-attachments/assets/7e37e020-fb8b-40d8-b9ef-0d743c501644)

### Trilha Sonora
Adicionamos uma trilha sonora ao fundo para manter um clima de suspense e tensão

## Lobisomem 
![image](https://github.com/user-attachments/assets/7c4ef397-0bd8-4378-8ef9-7fa7e20be642)

### Movimentação 
Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena e colocamos animações dele andando.

### Música de Perseguição 
Um áudio 3D adicionado ao Lobisomen que aumenta quanto mais chega perto, aumentando a tensão do jogo.

### JumpScare
Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde aparece o Lobisomen gritando com uma animação e emitindo um som alto. Feita com a Timeline do Unity (CutScene)






