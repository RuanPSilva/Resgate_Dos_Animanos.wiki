# Paranapiacaba 
## Dupla: Gabriel Faria e Pedro Ferraz

Essa fase se passa em Paranapiacaba, em uma estação de trem abandonada. Aqui as únicas luzes são da sua lanterna e do luar, resgate o "veado - madeiro" sem ser pego pelo Lobisomem.

## Construção do cenário
No cenário utilizamos assets da loja e modelagens feita no Blender.

![Cenario](https://github.com/RuanPSilva/EnredoSp/assets/128431007/3733e5b7-432b-4139-8c69-121e231f8065)
![d8e381bb-f024-4b08-9627-94fb48834feb](https://github.com/user-attachments/assets/7d0c703f-4c85-40fb-a1c9-9c6c73955193)


## Movimentação
Usamos a as movimentações "padrões" de qualquer jogo e aplicamos no nosso como:

* Movimentação padrão (W, A, S e D)  
* Pulo (barra de espaço) 
* Corrida (Shift Esquerdo).


## Raycast
Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud


### Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/5).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "Shift Esquerdo" (corrida).

![image](https://github.com/user-attachments/assets/6b5b02c3-893b-49f7-b0f1-aa6ecab3fb96)

### Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"

![image](https://github.com/user-attachments/assets/3d04eefb-9bad-4fa1-bd09-23677ac5bf9f)

### Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

![image](https://github.com/user-attachments/assets/83a91409-56cb-400c-a1c6-ab3c7a34073a)

### Sustos aleatórios
Adicionamos cubos invisíveis pelo mapa, que ao colidir ativa um pequeno susto.

![WhatsApp Image 2024-09-19 at 16 50 37](https://github.com/user-attachments/assets/3cecb192-d375-4fe3-b319-f1d866cc4993)

### Fixed Joint
Usamos o Fixed Joint para grudar a lanterna na câmera principal, para que ao rotacionar a câmera a lanterna vai junto.

![image](https://github.com/user-attachments/assets/7e37e020-fb8b-40d8-b9ef-0d743c501644)

### Trilha Sonora
Adicionamos uma trilha sonora ao fundo para manter um clima de suspense e tensão.

## Lobisomem 

### Movimentação 
Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena.

### Música de Perseguição 
No momento que o jogador entra em uma área de colisão associada ao Lobisomem uma música vai começar a tocar aumentando a tensão do jogo.

### JumpScare
Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde rapidamente o lobisomem vai aparecer na tela acompanhado de um grito.

## Link da GamePlay no youtube

* https://youtu.be/IJKIL2oD7nw 

## Link para projeto no drive

* https://drive.google.com/file/d/1rDlCwa2CCvdQqrRERh6qCTRWG3tNDLDz/view?usp=drive_link

