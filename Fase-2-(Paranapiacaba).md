https://youtu.be/IJKIL2oD7nw

### Essa fase se passa em Paranapiacaba, em uma estação de trem abandonada. Aqui as únicas luzes são da sua lanterna e do luar, resgate o "veado - madeiro" sem ser pego pelo Lobisomem. 



https://drive.google.com/file/d/1rDlCwa2CCvdQqrRERh6qCTRWG3tNDLDz/view?usp=drive_link
(Pasta da Fase 2)

Programação: Pedro Ferraz e Gabriel Faria

Modelagem: Pedro Ferraz e assets (lobisomem, animais e cenário)

## Movimentação

Nosso jogo possui uma movimentação padrão (W, A, S e D) e com os adicionais de pulo (barra de espaço) e corrida (tecla R).

## Raycast

Utilizamos o Raycast como uma mecânica para salvar os animais, assim completando o objetivo da fase. Quando o animal fica em uma distância especifica e o jogador "mira" nele é possível resgata-lo pressionando o botão esquerdo do mouse.

## Hud

### Tela de Inicio
Um menu simples, apenas dois botões (iniciar e sair do jogo) e o local da cena como fundo.

### Durante o jogo
No canto superior esquerdo da tela termos um contador de quantos animais foram regatados de um total de quantos restam para serem salvos (Animais Resgatados: 1/5).
Ainda nesse canto da tela uma barra da cor verde está embaixo do contador, ela representa a estamina do personagem que é perdida ao pressionar a tecla "R" (corrida).

### Tela de Derrota
Semelhante a tela de inicio, porém com três botões (Reiniciar, Voltar ao Menu e Sair) e uma mensagem que diz "O Lobisomen te pegou"

### Tela de Vitória 
Segue o mesmo conceito das telas de Inicio e Derrota, também com três botões (Próxima Fase, Voltar ao Menu e Sair) e uma mensagem que diz "Parabéns. Você resgatou todos os animais"

## Lobisomem 

### Movimentação 

Definimos um alvo (o jogador) assim o Lobisomem irá persegui-lo durante toda a cena.

### Música de Perseguição 

No momento que o jogador entra em uma área de colisão associada ao Lobisomem uma música vai começar a tocar aumentando a tensão do jogo.

### JumpScare

Assim que o Lobisomen colide com o jogador o JumpScare é ativado, o que significa "Game Over". 
O JumpScare é um susto, onde rapidamente o lobisomem vai aparecer na tela acompanhado de um grito.


