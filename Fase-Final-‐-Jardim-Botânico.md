# Jardim Botânico de São Paulo 
## Desenvolvedor: João Lucas

Fase irá representar o Jardim Botânico de São Paulo, especificamente em um labirinto de arbustos até uma grande cúpula de vidro, onde é protegida uma das maiores floras do Brasil. Aqui as únicas luzes são da sua lanterna. O objetivo da última fase consiste em resgatar dez animais no grande labirinto para resultar em sua conclusão, contudo não pode ser pego pelo Lobisomem.

## Construção do cenário
No cenário utilizamos assets da loja e modelagens feita no Blender.
![Captura de tela 2024-09-13 080800](https://github.com/user-attachments/assets/b6f91209-8829-4ee6-a069-fd7368a9a9df)



## Movimentação
Usamos a as movimentações "padrões" de qualquer jogo e aplicamos no nosso como:

* Movimentação padrão (W, A, S e D)  
* Pulo (barra de espaço) 
* Corrida (Shift Esquerdo).
* Abrir portas do Labirinto (F)
## Raycast

Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud

### Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/10).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "Shift" (corrida).
![Captura de tela 2024-09-16 100859](https://github.com/user-attachments/assets/87baf8ac-5026-4054-8b61-65ad8844720a)
## Distância 
Mostra a distância do animal mais próximo do Player, ao resgatar os 10 animais ao invés de mostrar a distância do animal mais próximo ele passa a mostrar a distância do final do labirinto.

![image](https://github.com/user-attachments/assets/419c37f2-475f-456e-8c68-cda9c9f04f1d)

### Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"

![Captura de tela 2024-09-16 100956](https://github.com/user-attachments/assets/3d6c4409-a24b-40de-ab73-f0b4fc366324)

### Tela de Vitória 
Ao Completar o labirinto e resgatar os animais toca uma cutscene final onde mostra o Lobo triste e os animais resgatados, após o final vem uma cutscene de créditos onde passa todas as fases com os animais no caminhão comemorando o resgate




https://github.com/user-attachments/assets/f9abd70a-e3b3-4030-9132-8be355dc8cd6



## Porta 
Ao chegar na área de colisão e clicar 'F' ela abre<br>
![image](https://github.com/user-attachments/assets/98265315-9ae9-472a-a400-4eb836aab5f0)

## Sustos aleátorios
Adicionamos cubos invisíveis pelo mapa, que ao colidir ativa um pequeno susto.

![WhatsApp Image 2024-09-19 at 16 50 37](https://github.com/user-attachments/assets/700a7ad2-00c0-495b-be4c-ab81661e5465)

## Fixed Joint
Usamos o Fixed Joint para grudar a lanterna na câmera principal, para que ao rotacionar a câmera a lanterna vai junto.
![image](https://github.com/user-attachments/assets/7e37e020-fb8b-40d8-b9ef-0d743c501644)

## Trilha Sonora
Adicionamos uma trilha sonora ao fundo para manter um clima de suspense e tensão

## Lobisomem 
![image](https://github.com/user-attachments/assets/7c4ef397-0bd8-4378-8ef9-7fa7e20be642)

### Movimentação 
Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena.

### Música de Perseguição 
No momento que o jogador entra em uma área de colisão associada ao Lobisomem uma música vai começar a tocar aumentando a tensão do jogo.

### JumpScare
Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". O JumpScare é um susto, onde aparece o Lobisomen gritando com uma animação e emitindo um som alto. Feita com a Timeline do Unity (CutScene)<br>
## Link da GamePlay no youtube

* https://youtu.be/IJKIL2oD7nw



















