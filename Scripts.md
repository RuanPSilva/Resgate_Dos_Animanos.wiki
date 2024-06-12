# Movimento

## Variáveis
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/64446b76-38f4-4dd1-83b1-ee775138ddf3)<br>
Nas variáveis, temos a velocidade do movimento, do pulo e de corrida, a energia máxima, um booleano para saber se está correndo e um GameObject para vincular o Slider da energia.<br>

## Andar, pular e correr
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/16c3629c-1867-47d1-9b90-55a5113baf07)
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/b7cfc093-02d5-418f-b526-7b8755f261b2)
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/4e8f4074-14cc-4e89-a5c1-1f53af920bfa)<br>

Um código simples para se movimentar com WASD e pular com a barra de espaço. A função de correr é ativada quando o jogador segura a tecla R e a energia é maior que 0. Portanto, se a tecla R está sendo pressionada, ativa-se o booleano `estaCorrendo` e o método correr. O booleano faz com que a velocidade mude, somando a velocidade de corrida, e o método correr consome 1 ponto de energia enquanto o jogador está correndo e atualiza o valor do slider, que foi vinculado aos atributos `maxValue` e `value` no método start. O método recuperarEnergia verifica se o jogador não está correndo e se a energia é menor que o valor máximo. Caso verdadeiro, ele repete a cada 1 segundo (configurado com `InvokeRepeating` no método `start`), soma 50 à energia e atualiza o valor do slider.<br>

# Funções do Botão

![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/27b8c113-4561-4716-9465-c209f728e45c)<br>
Esse script armazena as funções dos botões:
* QuitGame: Fechar o jogo;
* PlayGame: Inicia o jogo;
* RestartScene: Reinicia a fase;
* VoltarMenu: Volta ao menu inicial.<br>

# JumpScare
## Variáveis

![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/20a5074d-737e-4970-a783-4f1c0bc80d0f)<br>
Temos GameObjects para ativar e desativar objetos. <br>

## Perder e Jumpscare

![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/5313ad20-33a3-4a12-9d39-a127db6d5089)<br>

Quando o lobisomem colide com o jogador, ativa a tela de "perdeu" junto com o JumpScare, que é um susto. Após 2 segundos, desativa com a função `Invoke` que ativa o método `DeactivateObject`.<br>

# LobisomenCaça

## Variáveis
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/8e36f926-76d9-484c-97a5-2b9c0c58e4b2)<br>

Uma variável para definir o alvo (guarda) que o lobisomem vai seguir, o agente anexado ao lobisomem e o `audioMedo` para ativar a música de perseguição.

## Perseguição e ativar a música
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/70509624-0276-46d5-a51f-2f2308508ce3)<br>

Primeiro, pega o componente `NavMeshAgent` que serve para o lobisomem seguir o guarda e define o alvo dele (guarda). Para ele poder andar sozinho no mapa, foi criado um NavMeshSurface que define onde ele pode andar. Quando o guarda entra na colisão do lobisomem, o áudio é ativado, e quando sai, ele desativa. <br>

# RayCast

## Variáveis
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/615845ba-6252-4c5b-8060-d39182f6482a)<br>
Variáveis de GameObject para atribuir câmera, texto "Clique para resgatar", texto "Animais resgatados", tela final, tela de jogo e o lobisomem. Uma string para definir a layer, um float para definir a distância máxima do raycast e a contagem dos animais.<br>

## Ganhar e resgatar animais
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/486fe930-919e-4fd1-be12-d94ed4e4ad7d)
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/a8b59a12-5306-42e3-ac5a-ec25f7827198)<br>

Este código serve para resgatar os animais e ganhar o jogo. Começa bloqueando o cursor no meio da tela e o tornando invisível. No Update, cria um RayCast na direção do cursor. Verifica se está na distância máxima e na layer "TransparentFX". Caso verdadeiro, ativa o texto "Clique para resgatar"; caso contrário, desativa. Se o botão esquerdo do mouse for clicado, ele destrói o animal, adiciona um na contagem de animais pegos e atualiza o texto "Animais resgatados". Se a contagem chegar a 6, o jogador ganha, a tela de vitória é ativada e o cursor do mouse é destravado.

